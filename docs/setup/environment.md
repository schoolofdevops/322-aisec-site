# Environment

This page takes you from a bare machine to a fully verified lab environment. Install in the order given,
then run the verification probe at the end. When every probe command passes, you are lab-ready. Every lab
in this course was validated against exactly this toolchain, on macOS with Apple Silicon. Linux and Windows (WSL 2) are expected to work with the same commands but were not validated (see [Troubleshooting](#troubleshooting)).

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

These are the failures this lab environment can produce, taken from the validation runs and from the messages `./findesk` itself prints. Check here before asking for help.

:::note[Platform the labs were validated on]

All lab evidence comes from one machine: macOS on Apple Silicon (arm64), Docker 29.5.2 and Docker Compose v5.1.4 in a Rancher Desktop VM with 7.7 GiB of memory. Linux and Windows with WSL 2 are expected to work with the same commands. They were not validated, and neither was an Intel/AMD machine.

:::

:::warning[Port 8000 (or another lab port) is already in use]

**Symptom.** `./findesk up` or `./findesk reset` stops with `findesk: docker compose could not start FinDesk`, after printing the last lines of Compose's log (the full log is `.findesk-up.log` in the lab folder). Or it stops with `findesk: the app did not become healthy; run ./findesk logs` because another program answers on port 8000.

**Cause.** The application publishes host port 8000. Some projects use more ports on your machine, all on `127.0.0.1`: 8120 (the token issuer, Projects 04 and 14), 8181 (the policy engine, from Project 03), 4000 (the gateway, Project 13) and 8100 (the pipeline's temporary second copy, Project 11).

**Fix.** Stop the program that holds the port, or an earlier copy of the lab (`./findesk down`), and run the command again. If you must keep the other program, the helper reads `FINDESK_PORT`, `FINDESK_IDP_PORT`, `FINDESK_OPA_PORT`, `FINDESK_GATEWAY_PORT` and, for Project 11, `FINDESK_UT_PORT` and `FINDESK_UT_PROJECT`. Set them in the shell before every `./findesk` command. The project pages write `localhost:8000` in their commands, so you replace the port there too. Project 04 is the exception: the token and server names in it are fixed as `localhost:8000` and `localhost:8120`, and a token for another name is refused with 401.

:::

:::warning[The first start takes a long time]

**Symptom.** The first `./findesk up` (or the first `./findesk reset pNN` of a project) prints `Building and starting FinDesk (the first build takes a few minutes)...` and then nothing for a while.

**Cause.** The first run builds the application image and pulls the images it needs. Sizes the project pages state: the application image is about 700 MB on disk (about 200 MB compressed); the Project 04 token issuer image is about 150 MB to download; the Project 08 promptfoo image is about 220 MB compressed; the Project 11 scanner images are about 340 MB on disk and the pinned vulnerability database is about 150 MB to download (1.8 GB unpacked); the Project 13 LiteLLM gateway image is about 840 MB compressed (about 3.8 GB on disk); the Project 12 kind node image is 1.3 GB on disk. Each page says what it downloads under its first step. The time depends on your network. The validation runs used machines with the images already present, so we did not measure a cold start.

**Fix.** Wait. To watch the progress, open a second terminal in the lab folder and run `tail -f .findesk-up.log`. If the command ends with an error, for example because the connection dropped, run it again. Later runs reuse what was built and take seconds.

:::

:::warning[Not enough memory for the Docker engine]

**Symptom.** Project 13 or Project 12 starts slowly or does not become healthy. For Project 13 the gateway is the slow part.

**Cause.** Docker runs inside a VM on macOS and on Windows, and that VM has a fixed share of your RAM. Projects 01 to 11 are small (FinDesk and its database use about 70 to 350 MB). In Project 13 the LiteLLM gateway uses about 1 GB of memory by itself, and the whole stack used about 1.1 GiB when the page was written. It takes 20 to 65 seconds to become healthy. Project 12 adds a Kubernetes cluster of about 1 GB and asks for about 4 GB free.

**Fix.** Raise the memory limit of the Docker engine (Docker Desktop: Settings, Resources; Rancher Desktop: Preferences, Virtual Machine), then run the command again. Stop other stacks first with `./findesk down`.

:::

:::warning[Docker Compose is older than 2.20]

**Symptom.** `docker compose version` prints a version below 2.20, or `docker: 'compose' is not a docker command`.

**Cause.** The course uses the `docker compose` plugin, not the older `docker-compose` program, and the project pages state 2.20 as the minimum. The labs were validated with Compose v5.1.4.

**Fix.** Update Docker Desktop, or install the Compose plugin as shown in [Install order](#install-order), then run the probe under [Verify your setup](#verify-your-setup) again.

:::

:::warning[Project 12: kind or kubectl is missing, or a cluster already exists]

**Symptom.** A Project 12 command stops with `findesk: kind is not installed (see the Before you start section of the Project 12 page)`, or the same for `kubectl`. Or it prints `findesk: a kind cluster named findesk exists, and this lab did not create it ... Nothing was changed.`

**Cause.** Project 12 is the only project that needs kind and kubectl. The second message means you already have a kind cluster called `findesk` that the lab did not make, so the lab leaves it alone.

**Fix.** Install the two tools from [Project 12 only: kind and kubectl](#project-12-only-kind-and-kubectl). For the second message, run `export FINDESK_K8S_NAME=findesk-p12` and the command again.

:::

:::warning[A stale stack from another project]

**Symptom.** A command or a checker fails in a way the page does not describe, right after you moved to a new project. Or the application answers with the files or data of the project you did before.

**Cause.** The containers, the database volume and the edited files of the earlier project are still in place. Each project starts from its own checkpoint, but only when you put that checkpoint in place.

**Fix.** Run `./findesk down`, then `./findesk reset pNN` with the number of the project you are starting (the page's first steps give the exact command). To remove everything the labs built, including images and volumes, run `./findesk clean`.

:::

:::warning[Environment creation fails with a cryptic timeout: check where you cloned]

**Symptom.** Starting the lab hangs or times out, or a file the stack needs looks empty inside the container.

**Cause.** If your Docker engine runs in a lightweight VM (common on macOS and Windows), only certain host folders are shared into that VM: your home directory almost always, `/tmp` and system paths often not. A repository cloned outside the shared folders can show a mounted file as an empty directory.

**Fix.** Clone the repository under your home directory (see the clone warning on the [Prerequisites](prerequisites.md) page) and start again. We did not hit this in the validation runs; it follows from how these VMs share folders.

:::
