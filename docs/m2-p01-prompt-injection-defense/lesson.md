# Lesson: Prompt Injection Defense for an LLM Assistant

**Milestone:** Keep an LLM assistant from taking an action the user is not allowed to take, even after it reads a poisoned document, while normal tasks keep working.

:::note[Scaffolded — not yet authored]

This lesson is a scaffold stub for **M2 · Prompt Injection Defense for an LLM Assistant**. `course-authoring` (Slice 2) writes the
analogy-first concepts and at least one Mermaid diagram here.

:::

## What you'll learn

- Trace how instructions inside a retrieved support document cross a trust boundary and reach the model
- Constrain what the assistant can do downstream with a tool allowlist and output handling that do not depend on the model obeying
- Verify with malicious and normal inputs that unauthorized actions fail and permitted support tasks still work
