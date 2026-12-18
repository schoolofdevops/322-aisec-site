# Lesson: Data Leakage Prevention in a RAG Assistant

**Milestone:** Make a RAG assistant return only the records of the caller's own tenant, decided before the model sees any text.

:::note[Scaffolded — not yet authored]

This lesson is a scaffold stub for **M3 · Data Leakage Prevention in a RAG Assistant**. `course-authoring` (Slice 2) writes the
analogy-first concepts and at least one Mermaid diagram here.

:::

## What you'll learn

- Show how retrieval mixes the records of two tenants when access is decided by the prompt or by the client
- Derive tenant identity from a trusted source and authorize retrieval before any private text reaches the model context
- Verify that cross-tenant requests fail and permitted retrieval succeeds, with data access checks and leakage checks
