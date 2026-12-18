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

{/*
  AUTHORING: replace prereq_knowledge_md with a short bulleted list of concrete, verifiable skills the
  learner must already have (framed as "you can X without a reference"), plus a one-line pointer to a
  foundational course if they don't. Keep it domain-specific to this course — do NOT re-teach it here.
*/}

## System requirements

Every lab in this course runs **locally** unless a module states otherwise — see the Environment page for
the exact per-tool requirements.

| Requirement | Minimum | Recommended |
|---|---|---|
| RAM | 8 GB | 16 GB |
| CPU | 4 cores | 8 cores |
| Free disk | 10 GB | 20 GB |
| OS | macOS 13+, Windows 10/11 with WSL2, or a recent Linux (Ubuntu 22.04+, Fedora 39+) | — |

Supported architectures: Apple Silicon (arm64) and Intel/AMD (amd64). On Windows, labs run **inside
WSL2** (Ubuntu recommended) — a native PowerShell shell is not a supported lab shell.

## Get the course repo

All labs live in one repository. Clone it now:

```bash
git clone https://github.com/schoolofdevops/322-aisec-labs.git
cd 322-aisec-labs
```

:::warning[Every lab command runs from the repo root]

Unless a lab explicitly says otherwise, **every command in every lab assumes your current directory is
the root of this repo** (the `322-aisec-labs/` directory you just entered). If a command fails with "No
such file or directory", you are probably in the wrong directory — `cd` back to the repo root.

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
├── labs/
│   ├── clusters/     # environment-profile library (if this course uses shared environments)
│   ├── tools/        # any live domain tooling shipped with the course
│   └── mN/           # per-module materials: manifests/configs + checks.json
└── ...               # (site source + planning docs live in the private src repo, not here)
```

{/*
  AUTHORING: adjust this tree to the actual labs/ layout this course scaffolds. Keep it to the two or
  three directories a learner actually touches. Never reference the private src repo here.
*/}

## Next step

Head to [Environment](environment.md) to install the toolchain and run the verification probe. Do not
start Module 1 until every probe command passes.
