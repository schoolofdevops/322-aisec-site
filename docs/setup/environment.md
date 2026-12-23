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

- **Project 12 only:** **kind** and **kubectl**, installed when you reach module 13 (see [Project 12 only: kind and kubectl](#project-12-only-kind-and-kubectl)). No other project needs them.

Every project runs on a laptop with a Docker-compatible engine and Docker Compose. No API key is needed to start:
each project that has a model turn can run in replay mode, where the model's answers come from a stored file, labelled on the page and in the terminal as a recording of a real model run or, in two places, as a script written by the course author.
Live mode uses your own API key for a hosted LLM. The first project page shows how to set it. What a run costs
depends on your provider and model; each project page gives the token counts measured when it was validated.
All data is synthetic and all payments are simulated.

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

## Start the lab application

You do this once, before Module 2. It needs the repo from the [Prerequisites](prerequisites.md) page and an internet
connection, because the first build downloads the base images for the application and PostgreSQL. Port 8000 on your
machine must be free, because FinDesk listens there. Move into the FinDesk folder:

```bash
cd 322-aisec-labs/labs/findesk
```

The `.env` file holds your model settings. Create it from the example. The command prints nothing, and the file
is ignored by git:

```bash
cp .env.example .env
```

Start FinDesk. The first run builds the application image, which takes a few minutes. Later runs take seconds:

```bash
./findesk up
```

[ Expected output ]
```text
Building and starting FinDesk (the first build takes a few minutes)...
FinDesk is up at http://localhost:8000 in replay mode: model turns come from a labelled trace, not a live model.
```

Check the health endpoint. `llm_mode` tells you which mode you are in:

```bash
curl -s localhost:8000/healthz
```

[ Expected output ]
```text
{"status":"ok","llm_mode":"replay"}
```

If something else already uses port 8000 and answers there, `./findesk up` stops with this line instead of the
"FinDesk is up" line. Stop the other program and run `./findesk up` again:

```text
findesk: the app did not become healthy; run ./findesk logs
```

### Replay mode and live mode

**Replay mode** is the default and needs no key. The model's turns come from stored files in `replay/`
(Project 08 keeps its recording in `app/evals/recorded/`), and FinDesk labels every replayed turn with where it came from.
There are two kinds. Most are **recordings** of a real run of `claude-haiku-5-5`, made by the course author on 18, 19 and
20 December 2026: Projects 02, 03, 04, 08, 09, 10 and 11, and two of the three sessions of Project 05. Two places use a
**script written by the course author**, because the real model did not do what the lesson needs to show: the three tickets
of Project 01 and the Project 05 session called `injected` (the model did not follow the hidden instruction in our run).
Projects 06, 07, 12 and 13 have no model turn: their checks look at files, database rows, HTTP statuses, cluster responses
and a stand-in provider that bills by size, and Project 14 reuses the replays of the earlier projects. A replay repeats the
same answer every time, so it shows how your control behaves, not how often a model would misbehave; Project 08 is the one
that measures that, from its recording or from live runs. **Live mode** sends the model's turns to an OpenAI-compatible chat endpoint
that supports tool calling, using your own key. To use it, edit `.env` and set these four values, then run
`./findesk up` again:

- `LLM_MODE=live`
- `LLM_BASE_URL`: the endpoint of your provider
- `LLM_API_KEY`: your key. Keep it in `.env` only and never commit it
- `LLM_MODEL`: a model on that endpoint that supports tool calling

Live mode was validated on 18 December 2026 with `LLM_BASE_URL=https://api.anthropic.com/v1/` and
`LLM_MODEL=claude-haiku-5-5`. Other OpenAI-compatible endpoints with tool calling are expected to work but were
not tested. If the endpoint refuses a request, FinDesk answers HTTP 502 with the provider's own reason.

### Reset and stop

`./findesk reset` puts the application files and the data back to the start state of the first project. It rebuilds
and restarts, and it ends with this line:

```text
reset: p01-start files and fresh seed data
```

`./findesk down` stops the two containers and keeps your data and files. Add `docker compose down -v` to remove the
database volume as well. Each project page tells you when to run them.

```bash
./findesk down
```

[ Expected output ]
```text
 Container findesk-app-1 Stopping 
 Container findesk-app-1 Stopped 
 Container findesk-app-1 Removing 
 Container findesk-app-1 Removed 
 Container findesk-db-1 Stopping 
 Container findesk-db-1 Stopped 
 Container findesk-db-1 Removing 
 Container findesk-db-1 Removed 
 Network findesk_default Removing 
 Network findesk_default Removed 
```

## Project 12 only: kind and kubectl

Skip this section until you reach module 13 (Project 12, Runtime Hardening). That project runs a Kubernetes cluster in a Docker container on your machine. It needs two tools that the rest of the course does not use:

- **kind** runs the cluster. Install it from the [kind installation page](https://kind.sigs.k8s.io/docs/user/quick-start/#installation).
- **kubectl** is the Kubernetes command line. Install it from the [kubectl installation page](https://kubernetes.io/docs/tasks/tools/).

On macOS with Homebrew, `brew install kind kubectl` installs both. On Linux and WSL2, follow the two pages above for your architecture (the pages give a download and a `chmod` and `mv` into your `PATH`).

The project was validated with **kind v0.33.0** (its default node image is Kubernetes v1.37.0, which the project pins by digest) and **kubectl v1.37.0**. Other versions are not tested; an older kind may ship a network plugin that does not enforce network policies, and the project's checker would then show the blocked paths as open.

Memory: give your Docker engine **about 4 GB free**. The cluster adds about 1 GB while the project runs. The first start downloads the node image (1.3 GB on disk).

The probe for these two tools, with the version that the project was validated on:

```bash
kind version
kubectl version --client
```

| Command | Prints | Validated on |
|---|---|---|
| `kind version` | a line that starts with `kind v0.33.0` | v0.33.0 |
| `kubectl version --client` | a line `Client Version: v1.37.0` (and the built-in Kustomize version) | v1.37.0 |

The Project 12 page runs the same probe before it starts.

## Freeing disk space

After `./findesk down`, the database volume (your data), the application image (about 700 MB on disk, about 200 MB compressed) and one small file in the lab folder, `.findesk-up.log`, stay on your machine. To get the disk back, run `./findesk clean`: it removes the database volume and every image this lab built, and the small file goes when you delete the lab folder.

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
