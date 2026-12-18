# openclaw-encrypted-agent-switcher

Switch between [OpenClaw](https://docs.openclaw.ai) agents stored in VeraCrypt-encrypted
containers: each secondary agent gets its own encrypted volume holding its workspace,
chat history, and session database. The default agent (`main`) is never moved.

## Target environment

| Component        | Tested on                                            |
|------------------|------------------------------------------------------|
| OS               | Ubuntu (Linux, kernel 7.x), bash                     |
| VeraCrypt        | 1.26.24, CLI (`/usr/bin/veracrypt`)                 |
| OpenClaw         | 2026.12.7 (gateway running, config hot-reload)      |
| Tools required   | `jq`, `mountpoint` (util-linux), `sudo`             |
| Filesystem       | containers on an ext4 data partition (p7)           |

VeraCrypt is not setuid-root on this setup, so mount/unmount run under `sudo`
(your password is prompted once and cached for ~15 minutes). `/dev/fuse` must be
accessible — it is world-rw by default on Ubuntu.

## What it does

1. **`init <id>`** creates a VeraCrypt container (`AES / SHA-512 / ext4`) plus a
   64-byte random keyfile, mounts it, seeds the workspace with `SOUL.md` /
   `AGENTS.md` placeholders, and registers the agent in
   `~/.openclaw/openclaw.json` via `openclaw config set` (hot-applies, no gateway
   restart).
2. **Mount layout**: the volume is mounted at `/mnt/vc-agents/<id>/` containing
   `workspace/` (the agent workspace) and `agent/` (the agentDir, holding
   `openclaw-agent.sqlite` — chat history and the session store).
3. **`on <id>`** mounts that agent's container and unmounts every other secondary
   agent, so only one is live at a time. Unmounted agents are empty directories —
   invisible to the `main` agent.
4. **Shadow-file recovery**: files the gateway creates while a container is
   unmounted are stashed to `/tmp` before mounting and merged back into the
   container afterwards (existing container files win; conflicts are reported).
5. **`off [id]`** unmounts one agent or all of them (back to `main`-only mode).
   If a normal unmount fails because files are open, it retries with `--force`,
   then falls back to a lazy detach (`umount -l`).
6. **`status` / `list`** show mount state, container sizes, keyfile/password
   presence, and registered workspace/agentDir paths.

The `main` agent keeps its defaults forever: workspace `~/.openclaw/workspace`,
agentDir `~/.openclaw/agents/main/agent`.

## Layout on disk

```
<mnt>/veracrypt/agents/
├── zara.vc           # VeraCrypt container (encrypted)
├── zara.keyfile      # keyfile → non-interactive mounts (mode 600)
└── zara.pass         # optional password file, only with --password (mode 600)

/mnt/vc-agents/
└── zara/             # mount point
    ├── workspace/    # SOUL.md, AGENTS.md, memory/, ...
    └── agent/        # agentDir: openclaw-agent.sqlite (chat + sessions)
```

Paths are set at the top of the script (`VC_BASE`, `MNT_ROOT`, `OPENCLAW_JSON`) —
edit them for your machine before first use.

## Usage

```bash
# first time: create container, mount, seed workspace, register agent
agent-switch init zara --size 10G --name Zara --emoji 🌙

# switch to an agent (unmounts all other secondary agents)
agent-switch on zara

# switch back to Jarvis-only mode
agent-switch off

# inspect
agent-switch status
agent-switch list
```

### Flags

| Flag          | Applies to | Meaning                                                    |
|---------------|-----------|------------------------------------------------------------|
| `--size`      | `init`    | container size (default `10G`; accepts VeraCrypt sizes)    |
| `--name`      | `init`    | agent identity name written to config                      |
| `--emoji`     | `init`    | agent identity emoji written to config                     |
| `--password`  | `init`    | prompt for a VeraCrypt password, store it in `<id>.pass`, and create a password+keyfile volume |

Without `--password` the volume is keyfile-only: anyone who can read both the
`.vc` and the `.keyfile` can open it. With `--password`, mounts need both.

## Post-install

```bash
# install the script (adjust if your bin dir differs)
install -m 755 agent-switch ~/.local/bin/

# talk to a new agent from the Control UI (Agents page), or route a channel:
openclaw agents bind zara --bind <channel>

# verify registration
openclaw agents list
```

## Files

| File           | Purpose                                        | Notes                              |
|----------------|------------------------------------------------|------------------------------------|
| `agent-switch` | the script (bash)                              | edit paths at the top for your box |
| `.gitignore`   | keeps runtime artifacts out of git             | `*.vc`, `*.keyfile`, `*.pass`, ... |
| `README.md`    | this file                                      |                                    |