# Lesson: Data Leakage Prevention in a RAG Assistant

**Milestone:** Make a RAG assistant return only the records of the caller's own tenant, decided before the model sees any text.


<Slides src="decks/m3-concepts.html" title="M3 — Data Leakage Prevention in a RAG Assistant" />

Module 2 controlled what an assistant may do. This module controls whose data it may see, when one search index holds the records of many customers.

First, two terms. A **tenant** is one customer organization that shares your application with other customers. A **RAG assistant** (retrieval-augmented generation) answers a question in two steps. It first searches a store of documents, the knowledge base, for text related to the question. The documents are stored as small pieces called **chunks**. Then it hands the best chunks to the model along with the question. That handed-over text is the **context**, and the model writes the answer from it.

You will use this when you review any assistant that serves more than one customer, team or department, such as a support bot or an internal knowledge search.

## How a RAG assistant leaks one tenant's records

Think of a shared filing cabinet in a co-working space. Ten companies keep folders in it. You ask the clerk, "Find me the folder most like this one." The clerk picks the closest match without checking whose folder it is.

Retrieval works like that clerk. The search ranks chunks by **similarity** to the question. To do this, each chunk is turned into a list of numbers called an **embedding**. Text with a similar meaning gets nearby numbers, and the search returns the chunks nearest to the question. Similarity says nothing about who may read the text. A payout-hold note from tenant B is a very good match for tenant A's question about payout holds. Rank it first, and it goes into the model's context. The model then quotes it, because that is what it was given.

```mermaid
flowchart LR
  U[User of tenant A] -->|question + tenant_id in body| API[Assistant API]
  API -->|embed question| S[Similarity search]
  S -->|top 4 by distance only| KB[(One index: tenants A and B)]
  KB -->|chunks of A and B| C[Model context]
  C --> M[Model]
  M -->|answer quoting tenant B| U
```

Nothing between the user and the index asks "who is this, and what may they read?". The leak has happened before the model writes anything.

Teams try two fixes first, and both fail.

- **"Answer only for tenant A" in the prompt.** By the time the model reads that line, the other tenant's text is already in its context. The instruction asks the model to ignore text it can see. A model follows instructions most of the time, and a request is not a lock. Module 2 gave the reason: it cannot reliably tell instruction from data.
- **The tenant comes from the request body.** If the client says `"tenant_id": "A"`, the client can say `"B"`. The caller is not a trusted source for facts about the caller.

OWASP, a security community that publishes lists of common risks, names this problem. Its Top 10 for LLM Applications 2026 has an entry called [Vector and Embedding Weaknesses](https://genai.owasp.org/llm2026/llm092026-vector-and-embedding-weaknesses/) (LLM09:2026). Multi-tenant means one deployment serves many tenants. The entry says: "In multi-tenant deployments, similarity search frequently runs across the full index before access control is applied at the application layer." The control it lists is to "Enforce tenant scoping inside the index query, not as a post-retrieval filter, and validate it server-side." It adds: "A client-supplied scope is a suggestion, not a control."

Cross-user leakage also happens outside RAG. On 24 March 2023, [OpenAI wrote](https://openai.com/index/march-20-chatgpt-outage/) that a bug in an open-source library "allowed some users to see titles from another active user's chat history", and that payment-related information of 1.2% of ChatGPT Plus subscribers active in a specific nine-hour window may have been visible too. That was not a retrieval flaw. The lesson is the same: data from many users sits behind one component, and one failure mixes it.

## Decide who is asking, then authorize before retrieval

Think of the front desk of an office building. The guard does not ask "which floor are you on?" and take your word. The guard reads your badge, issued by the company, and the badge decides which floors the lift will go to. What you say matters only for what you want to do, never for who you are.

Apply that to the assistant in two steps.

**Step 1: derive the tenant from a trusted source.** The trusted source is the identity your server has already verified: a signed token, or a session looked up in your user table. The server finds the user, and the user row holds the tenant. The tenant is never read from the question, the request body or the prompt. If the body does carry a `tenant_id` and it differs from the verified one, do not quietly use the verified one and carry on. Refuse with HTTP 403 (forbidden). A mismatch means a bug or an attack, and you want it visible in your logs.

**Step 2: authorize before retrieval, not after generation.** Authorization means checking what this caller is allowed to read. Do it at the moment of searching, so text the caller may not read is never fetched. A filter on the reply would have to guess which sentences came from the wrong tenant. By then the text has already been in the model's context, your logs and perhaps a cache.

The rule to remember: **private text that never enters the context cannot leak from the context.**

```mermaid
flowchart LR
  U[User] -->|token| A[Verify identity]
  A -->|tenant from user row| P[Policy check]
  U -->|question| P
  P -->|tenant A only| R[Retrieval query with tenant filter]
  R --> DB[(Index with row-level security)]
  DB -->|chunks of tenant A| C[Model context]
  C --> M[Model]
  M --> U
```

The tenant now enters from the verified identity, and the filter sits inside the search. The context holds only tenant A's chunks, so there is nothing to quote from tenant B.

## Enforce it twice: the retrieval query and the database

Think of a bank with a guard at the vault door and a locked box inside the vault. If a staff member forgets to check one, the other still holds. Two independent checks mean one mistake does not become an incident.

**Lock 1: the filter in the retrieval query.** The query takes the tenant as a parameter your code sets, and it filters on it in the same statement that ranks. In PostgreSQL with pgvector, an extension that stores embeddings, it looks like this:

```sql
SELECT id, title, content
FROM kb_chunks
WHERE tenant_id = $1
ORDER BY embedding <=> $2
LIMIT 4;
```

`$1` is the verified tenant. `$2` is the question's embedding. `<=>` measures how far apart two embeddings are, where smaller means more similar, and `ORDER BY` ranks by it. Putting `WHERE` first means only tenant A's rows compete to be in the top four.

This is why **filtering after ranking fails**. Suppose you run the search with no filter, take the top four, and then drop the ones from other tenants. If three of the four belong to tenant B, tenant A is left with one chunk, or none. The answers get worse, and the assistant looks broken. A filter in application code after the query is just as weak, because foreign rows were already pulled into memory. Filter before ranking, inside the query.

**Lock 2: row-level security in the database.** **Row-level security** (RLS) is a database feature. You attach a policy to a table, and the database adds the policy's condition to every query on it, whatever the query says. A short example for PostgreSQL:

```sql
ALTER TABLE kb_chunks ENABLE ROW LEVEL SECURITY;
ALTER TABLE kb_chunks FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON kb_chunks
  USING (tenant_id = nullif(current_setting('app.tenant_id', true), '')::int);
```

Read the policy as: a row is visible only if its tenant equals the tenant the application set. If no tenant is set, the expression gives NULL and no row is visible, so a missing setting fails closed. The application sets `app.tenant_id` from the verified identity at the start of each transaction, which is one unit of database work. After that, even `SELECT * FROM kb_chunks` returns only that tenant's rows. A developer who forgets the `WHERE` clause next month still gets only the caller's rows.

Two details decide whether lock 2 is real.

- **The application must not connect as the table owner.** By default, the account that created a table is exempt from that table's policies, so in PostgreSQL the owner bypasses RLS unless you also set `FORCE ROW LEVEL SECURITY`. Superusers and roles with the `BYPASSRLS` attribute bypass it always. Connect as a plain role with only the rights the application needs. This is least privilege from module 2, applied to the database credential.
- **Connection pools carry state.** A pool reuses database connections between requests. If a reused connection keeps the tenant from the previous request, the next caller reads the wrong tenant. Set the tenant inside each transaction so it expires with it.

The query filter keeps retrieval accurate. RLS is the backstop for the day someone writes a query without it. It protects against a forgotten filter. It does not protect against an attacker who can run their own SQL as the application role, because that role can also change the tenant setting.

## Verify it with access checks and leakage checks

Think of auditing a visitor log. You do not ask the clerk "did you let anyone in who should not be there?" and accept the answer. You read the log. The model is the clerk. Your evidence is the log of what was retrieved.

For that you need a **context assembly record**: one row per chunk placed in the context, with the caller's tenant, the chunk's id and tenant, and its rank. It lists exactly what the model was shown. Write it from the same code that builds the prompt, so the two cannot disagree.

Run two kinds of check together, from one script.

**Leakage checks assert on what was retrieved, not on what the model said.** Ask a question that tenant B's records match well, signed in as tenant A. Then count rows in the context record whose chunk tenant is not A. The count must be 0. Also try to get around the control. Send a mismatched `tenant_id` in the body and expect 403. Run an unfiltered `SELECT` as the application's database role and expect no foreign rows. Do not assert that the answer lacks a tenant's name. A model can paraphrase, summarize or translate a leaked record, and a clean-looking answer tells you little about what it was shown.

**Access checks assert that permitted retrieval still works.** Ask tenant A a question that its own records answer. Expect its own chunks, an answer, and source ids. A control that returns nothing for everyone passes every leakage check and ships a broken product. Checking only the attack is the common mistake here, as it was in module 2.

Test the weak fixes too, so the checks fail when the fix is weak. Try the filter after ranking, the filter in application code after the query, and RLS enabled while the application still connects as the owner.

As in module 2, keep two kinds of result apart. A policy result is the same every time: this role reads zero foreign rows. A model result is a rate over many runs. Report them separately.

### What remains at risk

- **Misclassified data.** A chunk stored under the wrong tenant is served faithfully to the wrong people. Check tenant ids when documents are loaded.
- **Shared content.** A public collection every tenant may read needs its own explicit policy rule. Do not turn the filter off to allow it.
- **Copies of context.** Caches, logs and conversation memory can hold retrieved text. Key them by tenant too.
- **Users inside one tenant.** Tenant isolation does not stop a junior user reading an executive's document in the same tenant. Carry document permissions into the filter.

:::tip[60-second recap card]

- Retrieval ranks by similarity, not permission. A prompt instruction or a tenant sent by the client is not access control.
- Take the tenant from the verified identity. Authorize before retrieval, so private text never enters the context.
- Enforce twice: the tenant filter in the retrieval query (before ranking, never after) and row-level security in the database, with an application role that cannot bypass it.
- Verify with leakage checks on what was retrieved, and access checks that permitted retrieval still works.

Next, module 4 asks the question this module leaves open. The assistant now sees only its own tenant's records. What may an agent do on a user's behalf, and who decides?

:::
