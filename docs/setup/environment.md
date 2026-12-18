# Environment

This page takes you from a bare machine to a fully verified lab environment. Install in the order given,
then run the verification probe at the end. When every probe command passes, you are lab-ready. Every lab
in this course was validated against exactly this toolchain.

## The toolchain at a glance

The lab environment for this course is **local Docker Compose environment**. You need these tools:

**Lab tools** (checked by the commands under Verify your setup):

- **docker** — probe: `docker version`
- **docker compose** (≥ 2.20) — probe: `docker compose version`
- **git** — probe: `git --version`
- **curl** — probe: `curl --version`
- **jq** — probe: `jq --version`

- **Lab application:** FinDesk, one Docker Compose project in the labs repository. Each project has a start checkpoint, a reference checkpoint and a reset command.

Every project runs on a laptop with a Docker-compatible engine and Docker Compose. No API key is needed to start:
each project can run in replay mode, where the model's answers come from a recording, and the page and the terminal
say so. Live mode uses your own API key for a hosted LLM; the first project page shows how to set it and what a run
costs. All data is synthetic and all payments are simulated.

:::note[Module 1 needs none of this]

The Module 1 exercise is done on paper or in a text editor. Install the tools before you start Module 2.

:::

## Install order

Install in dependency order — the base runtime/platform first, everything that builds on it after. If a
tool has no dependency, order among those does not matter.

### macOS (Homebrew)

```bash
# Docker Desktop includes the docker CLI and docker compose
brew install --cask docker
brew install git curl jq
```

### Linux — and Windows WSL2 (run inside your Ubuntu terminal)

Substitute `arm64` for `amd64` in any download URL if you are on an ARM machine.

```bash
# Docker Engine and the compose plugin, from Docker's convenience script
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER"   # log out and back in after this
sudo apt-get update && sudo apt-get install -y git curl jq   # Ubuntu, Debian, WSL2
# Fedora: sudo dnf install -y git curl jq
```


## Verify your setup

Paste the whole block into your lab terminal (from anywhere — no repo needed yet). Each line is the probe
for one required tool:

```bash
docker version
docker compose version
git --version
curl --version
jq --version
```

Each command must return without an error and print a version. `docker compose version` must print 2.20 or later.
If a command fails, fix it before you start the first project. Module 1 needs none of these tools: its exercise is
done on paper or in a text editor.

## Troubleshooting

These are the failures learners actually hit. Check here before asking for help.

:::warning[Editor / file-watcher: "too many open files" (ENOSPC / inotify)]

On Linux (and WSL2), running the site's dev server or any file-watching tool can exhaust the kernel's
inotify watch limit, failing with `ENOSPC: System limit for number of file watchers reached`. Raise it:

```bash
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

:::

:::warning[Environment creation fails with a cryptic timeout — check where you cloned]

If standing up the lab environment times out or hangs, the most common cause is a repo cloned **outside
a VM-shared path**. If your runtime/platform runs in a lightweight VM (common on macOS and Windows),
files are only shared into that VM from specific host paths — your home directory almost always, `/tmp`
and system paths often not. Move the repo under your home directory and retry. (See the clone warning on
the [Prerequisites](prerequisites.md) page.)

:::

:::warning[Cannot connect to the runtime socket]

If tools report they cannot connect to the platform/daemon socket (e.g. a "connection refused" or
"cannot connect to ... .sock"), the underlying runtime is not running or its VM is still starting. Start
it, wait for it to report ready, and re-run the probe. If a second, conflicting runtime is installed
(two daemons fighting over one socket), quit the one this course does not use.

:::

:::warning[macOS: a stale binary shadows your install]

An older copy in `/usr/local/bin` or a runtime's bundled shims (e.g. under `~/.rd/bin`) can shadow a tool
you just installed. Check with `which -a <tool>`. If the fresh install is not first, put its directory
first on `PATH` for your lab sessions (e.g. `export PATH="/opt/homebrew/bin:$PATH"` on Apple Silicon) and
add it to your shell rc file.

:::
