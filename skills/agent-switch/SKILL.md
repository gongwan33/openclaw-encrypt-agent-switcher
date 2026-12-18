---
name: agent-switch
description: Operate OpenClaw agents whose workspaces and session DBs live in VeraCrypt-encrypted containers via ~/.local/bin/agent-switch (init/on/off/status/list). Covers the loop→FUSE→dm-crypt→ext4 device chain, busy-unmount and "already mounted" recovery, stale fd/mmap cleanup with gdb, jbd2 teardown, dm name handling, and gateway config registration.
---

# agent-switch — OpenClaw agents on VeraCrypt-encrypted containers

Use when managing OpenClaw agents whose workspaces/session DBs live in VeraCrypt
containers, via `~/.local/bin/agent-switch` (commands: `init|on|off|status|list|help`).
Repo copy: `~/Documents/openclaw-encrypted-agent-switcher`.

## Layout

- Containers: `/mnt/e8957c05-7d20-4846-961c-583e8dd5dee2/veracrypt/agents/<id>.vc`,
  plus `<id>.keyfile` (always) and `<id>.pass` (only with `init --password`).
- Mount point: `/mnt/vc-agents/<id>/` containing `workspace/` (SOUL.md, AGENTS.md, memory/...)
  and `agent/` (agentDir: `openclaw-agent.sqlite` + `-wal` + `-shm`).
- main/Jarvis never moves: workspace `~/.openclaw/workspace`, agentDir `~/.openclaw/agents/main/agent`.
- Only one secondary agent is mounted at a time: `on <id>` unmounts all others first.
- Keyfile-only volumes mount fully non-interactive: pass `--keyfiles=` (plural). Password
  files stay mode 600.

## Device chain behind a mount

`<id>.vc` → `/dev/loopN` → VeraCrypt FUSE layer (`/tmp/.veracrypt_aux_mntN`, containing
`control` + `volume` files) → dm-crypt target named `veracrypt1` (`/dev/mapper/veracrypt1`,
minor varies by generation: dm-0 or dm-1) → ext4 at `/mnt/vc-agents/<id>`.

- Two root `veracrypt` procs per mount, reparented to `systemd --user`: one controller (S)
  and one holding `/dev/fuse` (Ssl). Keep both while mounted.
- `dmsetup table veracrypt1` shows the backing loop device (e.g. `... crypt aes-xts-plain64
  ... 256 7:29 256` — 7:29 = loop29). `dmsetup info -c` shows Maj/Min/Open/Targ.
- Verified with VeraCrypt 1.26.24 on Linux 7.0.0-48-generic.

## Diagnostics one-liners

```bash
agent-switch status
grep -E "vc-agents|veracrypt" /proc/mounts
losetup -a | grep veracrypt
pkexec bash -c 'dmsetup info -c; dmsetup table veracrypt1; ls /sys/block/dm-*/slaves/'
ls -l /sys/block/dm-N/slaves/ /sys/block/dm-N/holders/   # loop <-> dm links
ps -o pid,ppid,stat,etime,args -C veracrypt
```

## Troubleshooting

### 1. "The volume you are trying to mount is already mounted" after `off`

Cause: `umount -l` lazy-detach left the old generation behind — dm mapping, aux FUSE mount,
veracrypt procs, attached loop — and veracrypt's mount-time check sees it. Fix in order:

1. Close stale fds on the dm device (§2), munmap the gateway's `-shm` VMA (§3).
2. Wait for `[jbd2/dm-N-8]` to exit, then `dmsetup remove veracrypt1` (rc=0).
3. `kill <veracrypt pids>` — the loop auto-detaches; verify with `losetup -a`.
4. `fusermount3 -u /tmp/.veracrypt_aux_mntN` (harmless "No such file" if already gone).
5. `agent-switch on <id>` → mounts cleanly; verify with `agent-switch status` (MOUNTED)
   and `agents_list` (main + <id>).

### 2. Finding who holds a busy dm device

- `stat -c %d` on a device node returns the *container* fs st_dev (devtmpfs), NOT the node's
  rdev — useless for matching. Instead compare each ref's `os.stat(path).st_dev` against
  `os.stat('/dev/dm-N').st_rdev` in python; decode with `os.major()/os.minor()`.
- The gateway (OpenClaw node process) commonly holds stale sqlite fds:
  `/agent/openclaw-agent.sqlite`, `-wal`, `-shm` — readlink artifacts of detached dentries
  from an older mount generation (the `/agent` path no longer exists).
- Close them with gdb (safe: node/sqlite fds are not libuv-epoll registered; attach pauses
  the gateway ~2s):

```bash
gdb -p <gateway_pid> -batch -ex "call (int)close(<fd>)" -ex detach
# or a script file with several `call (int)close(N)` lines + detach + quit
```

### 3. Parked jbd2 keeps dm Open > 0 → `dmsetup remove` busy

After umount, `[jbd2/dm-N-8]` may stay parked (wchan `kjournald2`) and hold the dm superblock.

- Find the shared-memory VMA backing the agent sqlite: `grep sqlite-shm /proc/<gateway_pid>/maps`
  (lines like `7d2370046000-7d237004e000 rw-s 00000000 <dev> <inode> /path...sqlite-shm`);
  match device+inode to pick the right one.
- `gdb -p <pid> -batch -ex "call (int)munmap((void*)<start>, <len>)"` → jbd2 exits shortly
  after → `dmsetup remove veracrypt1` succeeds.
- A leftover `/proc/fs/ext4/dm-N` dir disappears with the superblock teardown.

### 4. Stale dm names block new mappings

A dead `veracrypt1` mapping (e.g. `error` target table from an older generation) can occupy
the name: `dmsetup rename veracrypt1 veracrypt_old1` frees it; remove the old one once its
holders are cleared (see §2/§3).

### 5. Registration and config

- `openclaw agents add` is offline-only and blocked while the gateway runs → use
  `openclaw config set agents.entries.<id>.{workspace,agentDir}` (hot-applies);
  `config unset agents.entries.<id>` hides the agent again.
- config.patch may report "persisted and updated the active Gateway, but a recovery restart
  is required" — values ARE persisted and live; confirm with
  `openclaw config get agents.entries.<id>`. If the UI shows stale agent state, a gateway
  restart settles it.
- Cross-agent subagent visibility needs `agents.defaults.subagents.allowAgents` set (e.g.
  `["*"]`), otherwise `agents_list`/spawn only show the requester's agent.

### 6. Privileges and sqlite

- `sudo -n` is unavailable in this environment (no NOPASSWD rules) and exec sessions have no
  TTY → use `pkexec bash -c '...'` for root work; the polkit cache warms per-subject after
  successful auth.
- External `sqlite3` cannot open DBs under an active OpenClaw state directory; use OpenClaw
  commands or a private backup copy outside `OPENCLAW_STATE_DIR`.

### 7. Stash / lazy-umount semantics

- `mount_vol` stashes files sitting in the empty mount point while the container was
  unmounted (e.g. created by the gateway) into `/tmp/vc-stash.<id>.XXXXXX` and merges them
  back on mount; conflicts stay in the stash with a warning.
- After a lazy umount, open file handles keep writing to the OLD instance until it is fully
  torn down — finish §1–§3 cleanup before trusting the next mount.
