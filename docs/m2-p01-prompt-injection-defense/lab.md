# Lab: Prompt Injection Defense for an LLM Assistant

:::note[Scaffolded — not yet validated]

Scaffold stub for **M2 · Prompt Injection Defense for an LLM Assistant**. `course-authoring` + `lab-validation` fill in the core path
with copy-runnable steps, run it live, and fold in the outputs that teach something. Optional material
goes in sections headed `## Optional: <title>`.

:::

**Your project gains:** Keep an LLM assistant from taking an action the user is not allowed to take, even after it reads a poisoned document, while normal tasks keep working.

**Time:** about 35 minutes (core path). Optional sections add their own time.

## Lab intent

Reproduce the injection from a supplied support document and read the trace; restrict tool execution with a server-side allowlist tied to the user's role; treat model output as untrusted before it is rendered or acted on; run the checker against malicious and normal inputs.

## Part A: _core step_

_One idea per part. Instruction sentence, command, at most one short check._

## Optional: Changed scenario: a new document format carries the injection in a different field

_Optional section, no walkthrough video. Authored and validated like the core path._

## Optional: Add a prompt-level mitigation and measure over repeated runs how much it lowers susceptibility, kept apart from the enforced result

_Optional section, no walkthrough video. Authored and validated like the core path._

## Teardown

_Add this section only when leftovers would break the next module; otherwise end with one sentence._
