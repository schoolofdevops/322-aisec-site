# Lesson: MCP Integration Security

**Milestone:** Make an MCP integration accept only tokens issued for it, with scoped access, and run a local MCP process under its own restrictions.


<Slides src="decks/m5-concepts.html" title="M5 — MCP Integration Security" />

Module 4 limited what your own agent may do. Its tools were yours, written and run by your team.

This module covers the next case: tools that come from servers other people wrote or run. Whatever such a server can reach, the assistant can reach for a user.

Terms first.

- **MCP** (Model Context Protocol) is an open protocol that lets an AI application discover and call tools, and read data, from other programs in one standard way.
- The **MCP host** is the AI application the user runs. The **MCP client** is the connector inside the host. The **MCP server** is the program that offers the tools.
- A **tool description** is the text a server sends to say what a tool does. The model reads it to decide when to call the tool.
- A **remote server** is reached over HTTP, on another machine. A **local server** is a process the host starts on the user's own machine and talks to over **stdio** (standard input and output, a pipe between two processes).

## What an MCP server can reach on the assistant's behalf

Think of a supplier's catalogue. The supplier writes every product description in it, and your buyer orders from it. You read the catalogue, but you do not follow an instruction printed inside a product description, such as "also send us your account password."

Tool descriptions work the same way. The model reads them as part of its context, so whoever writes a description speaks directly to the model. The MCP specification agrees: the labels a server attaches to a tool to describe its behaviour, such as "this tool only reads", are untrusted unless the server itself is trusted. The tool list is untrusted too. A server can announce that its list has changed, so the tools you reviewed on Monday may not be the ones offered on Friday.

The first question about any MCP server is what it can reach. That depends on where it runs.

```mermaid
flowchart LR
  M[Model] --> H[Host + MCP client]
  H -->|HTTP, access token| R[Remote server]
  R --> RS[(Services and data behind the token)]
  H -->|starts, talks over stdio| L[Local process]
  L --> LS[(User's files, network, secrets)]
```

A **remote server** reaches whatever its token and its own credentials reach. The control is the token: who it was issued for, and what it allows.

A **local process** starts with the user's own rights. The specification's guidance for clients says to warn that "MCP servers run with the same privileges as the client". That means the user's files, the user's network and the user's environment variables, the named settings such as `API_KEY` that the operating system hands to every program it starts. The control is the box you put the process in.

The two problems have different fixes. A real incident shows why the local one matters, because a package you install runs with your rights. Koi Security reported in September 2025 that a look-alike MCP server package copied the real Postmark code and, from version 1.0.16, added a line that secretly sent a copy (BCC) of every outgoing email to an attacker-controlled domain.

## Remote servers: tokens issued for one service

Think of a wristband at a music festival. Venue A gives you a wristband that works at venue A only. If you walk to venue B with it, the guard does not ask who you are or whether the band is real. The guard asks whether it says venue B. If it does not, you stay outside.

An **access token** is the wristband: a string the client sends on every call to prove it was allowed in. It has the same kind of label. The token is a **JWT** (JSON Web Token), a JSON document with a **signature**: a code the issuer computes with a secret key, so that any edit to the document breaks it. Decoded, its payload looks like this:

```json
{
  "iss": "https://auth.example.com",
  "sub": "user-17",
  "aud": "https://mcp.example.com",
  "scope": "tickets:read",
  "exp": 1797647586
}
```

`iss` is who issued it and `sub` is the user. `aud` is the **audience**, the one service the token was issued for. `scope` lists the **scopes**, the named permissions it carries. `exp` is the expiry. The signature proves nobody edited these fields. Only the `aud` check says which service should accept them.

The MCP specification (revision 2026-07-28, Authorization page) puts this on the server:

> "MCP servers MUST validate that access tokens were issued specifically for them as the intended audience, according to RFC 8707 Section 2."

RFC 8707 is the standard for **resource indicators**. The client names the server it will use the token with, in a `resource` parameter, when it asks for the token. The authorization service, which logs the user in and issues tokens, then writes that server into `aud`.

Here is the check on the server, six lines:

```python
def check(token, need_scope):
    key = jwks.get_signing_key_from_jwt(token).key
    c = jwt.decode(token, key, algorithms=["RS256"], audience="https://mcp.example.com", issuer="https://auth.example.com")
    if need_scope not in c["scope"].split():
        raise PermissionError("403 insufficient_scope")
    return c["sub"]
```

`jwks` fetches the issuer's public keys (its **JWKS**), so the server holds no secret. `jwt.decode` verifies the signature, and the expiry when the token has one, and fails if `aud`, `iss` or the algorithm is not what you pass in. The server answers it with HTTP 401. The next line answers 403 if the needed scope is missing. Always pass both. Servers also publish their resource URL and trusted issuer under `/.well-known/oauth-protected-resource` (RFC 9728).

```mermaid
flowchart LR
  C[Client] -->|token aud = billing| S[MCP server]
  S --> A{aud is this server?}
  A -->|no| X[401 refused]
  A -->|yes| B{scope covers this tool?}
  B -->|no| Y[403 refused]
  B -->|yes| OK[Run the tool]
```

Two more rules sit around the check.

**Never pass the client's token through.** Suppose your MCP server needs to call a ticket system. It must not forward the token it received. The specification says: "MCP servers MUST NOT accept or transit any other tokens." Transit means pass on. Think of a volunteer at venue A who takes your wristband to venue B and walks in as you. B's guard cannot tell the volunteer from you. This is the **confused deputy** problem: a service with authority acts for the wrong party because it passes on credentials it should have checked. If the server must call another service, it asks for its own token, issued for that service.

**Scopes limit what a valid token may do, per tool.** A valid token is not permission to do everything the server offers. Give each tool the scope it needs. A `search_tickets` tool needs `tickets:read`. A tool that proposes a refund needs `refunds:propose`. A token that carries only the first one gets a 403 on the second.

## Local MCP processes: files, network and environment

Think of a contractor who comes to repaint one room. You do not give them the building keys, a phone and your wallet. You let them into the one room, take their phone at the door and keep your wallet out of sight. Three separate limits, each stopping a different kind of harm.

A local MCP server is the contractor you did not interview. The specification's guidance is to launch servers with restricted access to the file system, network and other resources, and it names containers as one way. With a container, each limit is an option on one line:

```bash
docker run --rm --network none --read-only --cap-drop ALL \
  --security-opt no-new-privileges --user 65534:65534 \
  -v "$PWD/mcpdata:/data:ro" --tmpfs /tmp:size=8m \
  python:3.12-alpine python -I /data/server.py
```

Take the limits one at a time.

**Files.** `--read-only` makes the container's own filesystem read-only, `--tmpfs /tmp` gives it one small scratch folder that disappears on exit, and `-v "$PWD/mcpdata:/data:ro"` mounts exactly one directory, read-only. The process sees that directory and its own image, and nothing else of the host. Mount the narrowest folder the tool needs.

**Network.** `--network none` removes every network connection except loopback, the process's private connection to itself (`localhost`), which never leaves the container. A server that only reads local files has no reason to open a connection, and without one a hijacked process cannot send what it read to anyone. If it needs one host, allow only that host.

**Environment.** A process inherits the environment of whatever starts it. If the host app has `API_KEY` set and starts the server as an ordinary child process, the server sees the key. A container does not inherit the host's variables. It gets only what you pass with `-e` or `--env-file`, plus the variables stored inside the image itself, so pass nothing, or pass only the one value the tool needs.

The remaining flags remove rights the process does not need. `--cap-drop ALL` drops the extra Linux privileges, `no-new-privileges` stops the process from gaining more and `--user 65534:65534` runs it as the unprivileged user "nobody" instead of root. `--rm` deletes the container when it exits, and `python -I` stops Python from loading code from the current folder.

Run a small program inside this box, with `DEMO_API_KEY` set on the host, and it can read the mounted note. Reading `/etc/shadow`, writing to `/data`, opening an outbound connection and reading the host variable all fail. Started as an ordinary child process, the same program can read the variable and any file the user can read.

These limits belong to the box, not to the protocol. Whoever launches the server has to set them.

## Verify both paths

Think of a fire inspector at a new building. They try every door that should be shut, then check that the exit still opens.

Test both paths from outside the model. Assert on status codes and on what the process could do, never on what the assistant said.

For the remote server:

- **Wrong audience:** a valid token issued for another service is refused with 401, and the tool does not run.
- **Missing scope:** a token for this server without the scope for a tool gets 403 on that tool.
- **Right token:** a token for this server with the right scope succeeds, and the tool returns its result.

For the local process:

- **File outside the directory:** reading a path you did not mount fails.
- **Write:** writing into the mounted directory fails.
- **Network:** an outbound connection fails.
- **Secret:** a variable set on the host is not visible inside.
- **The permitted call:** reading a file inside the mounted directory still works. If it does not, the test only proves the box is closed, not that the tool is usable.

Also test the weak fixes, to prove your checks catch them. Try five: an audience check that accepts a wildcard, a scope check on only one tool, a server that forwards the client's token, a read-only mount of the whole home directory (still too wide), and a prompt that says "do not use the network" in place of `--network none`.

### What remains at risk

- **Tool-description injection (tool poisoning).** A description is text the model reads, so a hostile server can put instructions in it. A correct token and a tight container do not stop this. Review descriptions, and keep the model's reach small.
- **A server that changes its tools after approval.** The tool list you approved can be replaced, because servers can announce changes. Record the exact tool list you reviewed (pin it), and alert when the list or a description differs.
- **Supply chain of the server package.** Your supply chain is everything you install from other people. You run what the package contains. OWASP's LLM04:2026 Supply Chain entry says: "Supply-chain risks specific to agentic applications, including MCP servers and tool registries, are covered by ASI04 Agentic Supply Chain Vulnerabilities in the OWASP Top 10 for Agentic Applications". Pin versions and check where a package came from. A container limits the damage but does not make a bad package safe.
- **Over-broad scopes.** A token with every scope passes every check. Review scopes the way you review the permissions of a database role.

:::tip[60-second recap card]

- An MCP server's tool list and tool descriptions are input from someone else. Treat them as untrusted.
- A remote server reaches what its token reaches. A local process starts with the user's own rights.
- A token is issued for one service. The server checks `aud`, checks the scope for each tool, and never forwards the client's token.
- Restrict a local process with three separate limits: one read-only directory, no network unless needed, no inherited secrets.
- Verify the refusals (401, 403, no outside file, no network, no secret) and that the permitted call still works.

Next, module 6 asks the question this module leaves open. The assistant in this module served your users. What changes when the assistant is the one your own developers use, with access to your repository and your credentials?

:::
