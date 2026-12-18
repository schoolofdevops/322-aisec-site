# Lab: Runtime Hardening on Docker and Kubernetes

:::note[Scaffolded — not yet validated]

Scaffold stub for **M13 · Runtime Hardening on Docker and Kubernetes**. `course-authoring` + `lab-validation` fill in the core path
with copy-runnable steps, run it live, and fold in the outputs that teach something. Optional material
goes in sections headed `## Optional: <title>`.

:::

**Your project gains:** Run an AI application with minimized privileges, one identity per workload, and network rules that have been tested.

**Time:** about 40 minutes (core path). Optional sections add their own time.

## Lab intent

From a FinDesk container, reach the database and the model API key that it should not reach; drop privileges and capabilities; give each workload its own identity; add network policies on kind and test an allowed and a blocked path.

## Part A: _core step_

_One idea per part. Instruction sentence, command, at most one short check._

## Optional: Changed scenario: a new sidecar that asks for more than it needs

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: Apply the same hardening to the Docker Compose profile

_Optional section, no walkthrough video. Authored and validated like the core path._

## Teardown

_Add this section only when leftovers would break the next module; otherwise end with one sentence._
