# Lesson: MCP Integration Security

**Milestone:** Make an MCP integration accept only tokens issued for it, with scoped access, and run a local MCP process under its own restrictions.

:::note[Scaffolded — not yet authored]

This lesson is a scaffold stub for **M5 · MCP Integration Security**. `course-authoring` (Slice 2) writes the
analogy-first concepts and at least one Mermaid diagram here.

:::

## What you'll learn

- Explain what an MCP server can reach on behalf of the assistant, for a remote server and for a local process
- Scope a remote MCP server's access and check the token audience so a token issued for one service is refused by another
- Restrict a local MCP process separately: files, network and environment
