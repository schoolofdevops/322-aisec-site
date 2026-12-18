# Lab: Data Leakage Prevention in a RAG Assistant

:::note[Scaffolded — not yet validated]

Scaffold stub for **M3 · Data Leakage Prevention in a RAG Assistant**. `course-authoring` + `lab-validation` fill in the core path
with copy-runnable steps, run it live, and fold in the outputs that teach something. Optional material
goes in sections headed `## Optional: <title>`.

:::

**Your project gains:** Make a RAG assistant return only the records of the caller's own tenant, decided before the model sees any text.

**Time:** about 35 minutes (core path). Optional sections add their own time.

## Lab intent

Reproduce a cross-tenant answer between two synthetic customers; move the tenant from the request body to the verified identity; enforce the tenant filter in the retrieval query and in the database; run the access and leakage checks.

## Part A: _core step_

_One idea per part. Instruction sentence, command, at most one short check._

## Optional: Changed scenario: a third tenant and a shared public knowledge collection

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: Inspect what the context assembly log shows before and after the control

_Optional section, no walkthrough video. Authored and validated like the core path._

## Teardown

_Add this section only when leftovers would break the next module; otherwise end with one sentence._
