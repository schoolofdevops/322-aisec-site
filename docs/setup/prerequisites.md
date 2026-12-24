# Prerequisites

Before you start **AI Security Engineering: LLMs, Agents, MCP & DevSecOps**, make sure both **you** and **your machine** are ready. This page
covers what you should already know, what hardware you need, and how to get the course repository. The
next page — [Environment](environment.md) — covers installing and verifying every tool.

## What you should already know

This course is written for **DevOps, platform, cloud and security engineers, and software engineers who build or operate applications that use LLMs, RAG or AI agents, and who now have to secure them. Also SOC analysts and DevSecOps engineers who want to use AI in security work without trusting it blindly.**. Concretely, you should be comfortable with:

- Basic Linux command line
- Basic containers (run Docker Compose, read a Compose file)
- Can read Python and YAML; writing code from scratch is not required on the core path
- Basic HTTP and REST (curl a JSON API)
- Has used an LLM chat assistant; no machine learning background needed
- Not assumed: a security background, model training, or Kubernetes (Project 12 states its own prerequisites)


## System requirements

Every lab in this course runs **locally** unless a module states otherwise — see the Environment page for
the exact per-tool requirements.

| Requirement | Minimum | Recommended |
|---|---|---|
| RAM | 8 GB | 16 GB |
| CPU | 4 cores | 8 cores |
| Free disk | 10 GB | 20 GB |
| OS | macOS 13+, Windows 10/11 with WSL2, or a recent Linux (Ubuntu 22.04+, Fedora 39+) | — |

**Where the labs were validated.** Every project was written and run on one machine: macOS on Apple Silicon (arm64), with a
Docker-compatible engine (Docker 29.5.2 and Docker Compose v5.1.4, in a Rancher Desktop VM with 7.7 GiB of memory). Linux
and Windows with WSL 2 are expected to work with the same commands, because the labs use only Docker, Compose, `git`, `curl`
and `jq`, but they were **not validated**. Neither was an Intel/AMD (amd64) machine. On Windows, run the labs **inside
WSL 2** (Ubuntu recommended); a native PowerShell shell is not a lab shell. If something differs on your platform, the
[Troubleshooting](environment.md#troubleshooting) section on the Environment page lists the failures we know.

:::note[Project 12 only: two more tools and more free memory]

Project 12 (Runtime Hardening, module 13) runs a small Kubernetes cluster on your machine, so it needs two tools that no other project uses and more free memory:

- **kind** (runs a Kubernetes cluster inside a Docker container) and **kubectl** (the Kubernetes command line). The project was validated with kind v0.33.0 and kubectl v1.37.0. Install steps and the version check are on the [Environment](environment.md#project-12-only-kind-and-kubectl) page.
- **About 4 GB of free memory for your Docker engine.** The cluster itself adds about 1 GB while the project runs. If Docker Desktop or your VM is limited to a smaller share of your RAM, raise the limit before you start module 13.
- **About 2 GB of extra free disk** for the cluster's node image (1.3 GB) and the small image the project builds.

You do not need them for any other project, and you can skip this until you reach module 13.

:::

## Get the course repo

All labs live in one repository. Clone it now:

```bash
git clone https://github.com/schoolofdevops/322-aisec-labs.git
cd 322-aisec-labs
```

:::warning[Each project page names its working directory]

Commands run from the folder the page names. The Module 2 project, and the projects after it, run from
`322-aisec-labs/labs/findesk`: its first command is a `cd` into that folder, and `./findesk` works only there. If
a command fails with "No such file or directory", you are probably in the wrong directory. Open a new terminal
tab, and you land in the wrong place again, so `cd` back first.

:::

:::warning[Clone under your home directory]

Clone the repo under your **home directory**, not `/tmp` or a system path. If any part of the lab
environment shares host files into a VM (for example a container runtime running in a lightweight VM, or
WSL2), only certain host paths are shared into that VM — your home directory almost always, `/tmp` and
system paths often not. A repo outside the shared paths can fail environment creation with a cryptic
timeout because a mounted file silently becomes an empty directory inside the VM.

:::

## Repo layout — where you'll live

```text
322-aisec-labs/
└── labs/
    ├── findesk/   # the FinDesk application, its checkpoints and checks; used by every project from Module 2 on
    ├── m1/        # Module 1: the architecture, the worksheet and the reference threat model
    ├── m2/ ...    # Modules 2 to 15: the checks of Projects 01 to 14 (checks.json, optional.checks.json)
    └── skills/    # one agent skill per module (see INDEX.md)
```

The repository holds every module, folders `m1` to `m15` and `findesk`. The [course roadmap](../roadmap.md) lists them.

## Next step

Module 1 needs no tools, so you can start it now. Before Module 2, go to [Environment](environment.md), install
the tools and run the checks there.
