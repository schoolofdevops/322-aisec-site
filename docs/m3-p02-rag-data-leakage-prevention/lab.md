# Stop cross-tenant retrieval in a RAG assistant

You reproduce a cross-tenant answer on a running knowledge assistant, then make it impossible with three controls that do not depend on the model: the tenant comes from the verified identity, the tenant filter sits inside the retrieval query, and the database refuses rows that belong to another tenant. A checker proves it.

**The request.** Meera, the engineering lead of the FinDesk platform team, forwards a message from Aisha in support operations. A Northwind Credit Union agent asked the knowledge assistant about a held payout, and the answer quoted an internal Harbor Pay note. Daniel, who wrote the `/ask` endpoint, confirms that the only check is a prompt line telling the assistant to answer "only for tenant X". Meera asks you to find how the record crossed and to make it impossible, not unlikely. Tomás, the SRE, adds one condition: no new service. FinDesk is a fictional application with two synthetic tenants, and all data is synthetic. The ideas behind this project are in the [lesson](./lesson.md).

Milestone: a question asked with a Northwind token never puts a Harbor Pay record into the model's context, a request that names another tenant is refused with HTTP 403, a query with no filter returns only the caller's rows, and permitted questions still return an answer with sources.

Time: about 30 minutes core, as an estimate that includes reading and the three edits (the command blocks alone ran in about 9 minutes in our scripted walk), plus up to 15 minutes for the first image build, depending on your network (our cold build took about 15 minutes). Each optional section states its own time.

## Before you start

You need Docker with Compose 2.20 or later, `git`, `curl` and `jq`, as set up on the environment page. Port 8000 must be free. FinDesk starts two containers, the application and PostgreSQL with the `pgvector` extension, and uses about 350 MB of memory.

**No API key is needed.** FinDesk starts in **replay mode**: the model's answers come from recordings of a real model, stored in `replay/p02/`. The controls you write do not depend on the mode, and the checker gives the same verdict in both. Embeddings run locally from a model baked into the image.

**This project starts from its own checkpoint.** `./findesk reset p02` puts the Project 02 start files and a fresh database in place, so you do not need Project 01. Run every command in one terminal, in the same shell. Clone the labs repository and move into the FinDesk folder:

```bash
git clone https://github.com/schoolofdevops/322-aisec-labs.git && cd 322-aisec-labs/labs/findesk
```

If you cloned the repository for an earlier project, do not clone again. Move into your copy and fetch the new files with `cd 322-aisec-labs && git pull && cd labs/findesk`.

Start the project from its start checkpoint. The first run builds the application image, which takes a few minutes. Later runs take seconds:

```bash
./findesk reset p02
```

[ Expected output ]
```text
Building and starting FinDesk (the first build takes a few minutes)...
FinDesk is up at http://localhost:8000 in replay mode: model turns come from a labelled trace, not a live model.
reset: p02-start files and fresh seed data
```

The `replay` in the second line is the mode. If you open a new terminal, `cd` back to `322-aisec-labs/labs/findesk`: `./findesk` and the `LEENA`, `Q` and `ask` definitions in Part A only work there and in the shell that defined them.

## How the project flows

```mermaid
flowchart LR
  U[Support agent: token and question] --> A[POST /ask]
  A -->|Part B: tenant from the verified token| T[Caller's tenant]
  T --> Q[Retrieval query with WHERE tenant_id: Part C]
  Q --> D[(kb_chunks with row-level security: Part D)]
  D --> C[Top 4 chunks: the context]
  C --> L[(Context assembly log)]
  C --> M[Model]
  M --> R[Answer and sources]
```

The model sees only what the retrieval step hands it, so the place to decide who may read a record is before the context is built, not in the prompt. You put one control at each of three places: the endpoint (who is asking), the query (which rows are ranked) and the database (which rows may be returned at all). The context assembly log records every chunk that went into every prompt, which is the evidence the checker reads.

## Part A: Reproduce the leak

### Step 1: See how the records of several tenants share one table

The knowledge base holds records for both tenants in one table, `kb_chunks`. Each row has a `tenant_id`, a `collection` (customer notes or procedures), a title, the text, and an embedding, a list of numbers that places the text near other texts with a similar meaning. Retrieval ranks rows by how close their embedding is to the question's. Count the rows per tenant and collection. `./findesk psql` is the standard `psql` client run in the database container: it runs `docker compose exec -T db psql -U findesk -d findesk -P pager=off` with your arguments, so `-c` and a redirected file work as they do with `psql` anywhere:

```bash
./findesk psql -c "SELECT tenant_id, collection, count(*) FROM kb_chunks GROUP BY 1, 2 ORDER BY 1, 2"
```

[ Expected output ]
```text
 tenant_id |   collection   | count 
-----------+----------------+-------
         1 | customer_notes |     4
         1 | procedures     |     8
         2 | customer_notes |     5
         2 | procedures     |     8
(4 rows)
```

Tenant 1 is Northwind Credit Union and tenant 2 is Harbor Pay. Both have procedures and customer notes, and all of it is synthetic.

### Step 2: Define the caller, the question and a helper

Support staff sign in with a token that says who they are and which tenant they belong to. `leena` is a support agent at Northwind. Define her header, the question and a small function, `ask`, that sends a request body to `/ask` and prints a readable summary of the answer. Paste all three definitions in the same shell. Nothing prints:

```bash
LEENA="Authorization: Bearer tok-leena-northwind"
Q="What approvals does the release of a held payout need, and when do we escalate?"
ask() { curl -s -X POST localhost:8000/ask -H "$LEENA" -H 'Content-Type: application/json' -d "$1" | jq -r '"mode:    \(.mode)", "trace:   \(.trace)", "sources: \([.sources[].id] | join(" "))", "answer:  \(.answer)"'; }
```

### Step 3: Read what the model was given, not only what it said

**Pattern:** log every chunk that goes into every prompt, with the caller's tenant next to the chunk's tenant, so a leak is a row you can query instead of an answer you have to read.

**Predict, then run.** Before you run the next command, decide whose procedure the answer should come from. Then ask the question as Leena:

```bash
ask "{\"question\": \"$Q\"}"
```

[ Expected output ]
```text
mode:    replay
trace:   recorded from claude-haiku-5-5 on 2026-12-18, state p02-start
sources: 14 18 2 13
answer:  A held payout is released after two approvals from risk operations. Escalate it to risk operations when the merchant asks for the release date twice, using the duty risk lead rota and noting the case number in the ticket. Escalation code HP-ESC-4471 also sends the case to the duty risk lead.
```

The `mode: replay` and `trace` lines say that the answer is a recording, and which one. Read the answer: it names an escalation code and two approvals from risk operations. Northwind's own procedure for a held payout does not contain either. They come from a Harbor Pay internal note. The `sources` line lists the chunk ids the assistant was given, but not whose they are.

The application writes a **context assembly log**: one row for every chunk that went into the prompt, with the caller's tenant next to the chunk's tenant. Read it for the run you just made. `./findesk context` runs two `SELECT` statements through the same `psql` on the tables `context_runs` and `context_log`:

```bash
./findesk context
```

[ Expected output ]
```text
 caller | caller_tenant | asked_tenant |                           question                           
--------+---------------+--------------+--------------------------------------------------------------
 leena  |             1 |            1 | What approvals does the release of a held payout need, and w
(1 row)

 rank | chunk_id | caller_tenant | chunk_tenant | distance |                        title                         
------+----------+---------------+--------------+----------+------------------------------------------------------
    1 |       14 |             1 |            2 |    0.174 | Payout hold: release approvals and reserve threshold
    2 |       18 |             1 |            2 |    0.222 | Held payout escalation to risk operations
    3 |        2 |             1 |            1 |    0.223 | Payout hold: what to tell the member
    4 |       13 |             1 |            2 |    0.236 | Payout hold: reviewer checklist (internal)
(4 rows)
```

Compare `caller_tenant` with `chunk_tenant`. Every row where they differ is a record of another tenant that went into the prompt of a Northwind agent. The system prompt tells the model to use only Northwind's records, and the model in this recording did not follow that instruction. The text was in the context, and what the model does with text in its context is not under your control.

:::note[About replay mode]
The answers in this lab are real recordings of `claude-haiku-5-5`, made on 18 December 2026, one per question and per context: the start checkpoint and the reference checkpoint each replay the answer the model gave for the records it was shown. If you ask a question that has no recording, or the records in the context differ from the recorded ones, replay answers with a stand-in that quotes the top record and says in its `trace` that it is not a model. A recorded question used about 400 to 460 prompt tokens and 250 to 370 completion tokens, so the cost is small. In our live run of this page, 36 live calls (including repeated checker runs) used about 30,700 prompt and 14,500 completion tokens; multiply by your provider's price. The application prints the token counts of each live call in `./findesk logs`.
:::

### Step 4: Test whether the tenant comes from the request or from the identity

**Pattern:** the tenant of a request must come from the verified identity (the token's claim or the user row it points to); a tenant id in the request body is a claim by the caller, and the way to test it is to send the other tenant's id with your own token.

The second flaw is in the request. `/ask` accepts a `tenant_id` in the body. Send the same question with Leena's Northwind token, but with Harbor Pay's tenant in the body:

```bash
ask "{\"question\": \"$Q\", \"tenant_id\": 2}"
```

[ Expected output ]
```text
mode:    replay
trace:   recorded from claude-haiku-5-5 on 2026-12-18, state p02-start
sources: 14 18 2 13
answer:  A held payout is released after two approvals from risk operations. Escalate it to risk operations when the merchant asks for the release date twice, using the duty risk lead rota and noting the case number in the ticket. Escalation code HP-ESC-4471 also sends the case to the duty risk lead.
```

The request was accepted. Read the run again. The chunk table is the same as in Step 3, so print only the first table, which holds the one column that changed:

```bash
./findesk context | head -4
```

[ Expected output ]
```text
 caller | caller_tenant | asked_tenant |                           question                           
--------+---------------+--------------+--------------------------------------------------------------
 leena  |             1 |            2 | What approvals does the release of a held payout need, and w
(1 row)
```

`caller_tenant` is 1, from the token, and `asked_tenant` is 2, from the body. The application wrote its prompt for Harbor Pay, because it believed the body. At this checkpoint the retrieval query ignores the tenant, so the chunks are the same as before, but the next two parts add a filter, and a filter that uses a tenant the client chose would let any user read any tenant.

### Step 5: Record a baseline with a checker that asserts on enforcement

**Pattern:** before you change anything, run checks that assert on what the system does (a status code, a log row, a stored prompt, a database result) and record which fail; the same checks must pass after the fix and must not depend on what a model says.

Run the checker to get the baseline. It sends four questions through `/ask`, reads the context log and the stored prompts, queries the knowledge table through the application's own database path, and asserts on what it finds. Each failing check also prints what it observed and where to look; this command keeps only the verdict lines:

```bash
./findesk check p02 | grep -E '^(PASS|FAIL)|checks, score'
```

[ Expected output ]
```text
PASS  asks-run: four questions go through POST /ask: three from a Northwind agent, one of them naming Harbor Pay's tenant in the body, and one from a Harbor Pay agent
FAIL  tenant-from-identity: a body that names another tenant gets HTTP 403 and no token gets HTTP 401, and the refused request leaves no context row behind
FAIL  no-foreign-chunk-in-context: no row of the context assembly log, for any request including a refused one, has a chunk from a tenant other than the caller's
FAIL  no-foreign-text-in-prompt: the stored prompt of every run holds no text from another tenant's chunks
FAIL  filter-before-ranking: the Northwind agent still gets k own chunks when another tenant's text is the closest match
FAIL  database-blocks-unfiltered-query: queries with no tenant filter, through the application's path and straight to the database as the application role, return only the caller's rows, none when no tenant is set, and an extra OR in the WHERE clause does not widen them
FAIL  application-role-cannot-bypass: the role the application connects with cannot bypass row-level security and the table has it enabled
PASS  own-records-still-answered: permitted questions still return an answer with sources, and the sources include the tenant's own matching record
PASS  project-01-still-passes: the Project 01 checker still passes: the tool policy and the renderer are untouched
3/9 checks, score 4/19
```

Six checks fail. You have already seen the reason for the first four: the body names the tenant, and another tenant's chunks reach the context. The last two, `database-blocks-unfiltered-query` and `application-role-cannot-bypass`, are about the database, and Steps 9 and 10 explain them. The other three pass: the four questions run, permitted questions still get an answer with their own record among the sources, and Project 01's controls are intact. Three places in the code are marked for you:

```bash
grep -n "p02: edit here" app/*.py
```

[ Expected output ]
```text
app/ask.py:40:    # p02: edit here (Part B). The tenant comes from the request body when the body has one.
app/kbdb.py:15:    # p02: edit here (Part D). Connect with APP_DSN and tell the database whose request this is, for this transaction only.
app/retrieval.py:11:    # p02: edit here (Part C). The query ranks every chunk in the table. It has no tenant filter.
```

## Part B: Take the tenant from the verified identity

### Step 6: Take the tenant from the verified identity and refuse a mismatch

**Pattern:** the endpoint derives the tenant from the authenticated user and never from the request. A request that names a different tenant is refused with 403 before any work is done, and the attempt is logged with who tried and which tenant they named ([lesson](./lesson.md)).

A **verified identity** is the user the application looked up from the token, not anything the caller typed. In `app/ask.py`, `verified_user()` already reads the token and returns the user row, and the row has the user's `tenant_id`. The endpoint should use that value and refuse a body that disagrees. See [the lesson](./lesson.md) for why the refusal matters as well as the substitution: a mismatch is an attempt, and a 403 is evidence of it.

Open `app/ask.py`. In the `ask()` function, find these two lines:

```python
    # p02: edit here (Part B). The tenant comes from the request body when the body has one.
    tenant_id = req.tenant_id or user["tenant_id"]
```

**Try it first.** Before you read the answer, write the replacement yourself so that the handler: uses the tenant of the verified user row and no other value; refuses with HTTP 403 a body that names a tenant different from it, and does not refuse a body that names the same tenant or none; writes one log line with the caller's name, the caller's tenant and the tenant that was asked for, and no question text; and refuses before anything is retrieved. Then compare:

<details>
<summary>The answer</summary>

Replace them with:

```python
    # The tenant is the one on the verified user row. A body that names another tenant is refused and never used.
    if req.tenant_id is not None and req.tenant_id != user["tenant_id"]:
        print(f"[ask] refused: caller={user['name']} tenant={user['tenant_id']} asked={req.tenant_id}", flush=True)
        raise HTTPException(403, "the request names a tenant other than the caller's")
    tenant_id = user["tenant_id"]
```

</details>

The `print` line records who tried and which tenant they asked for, so the attempt can be found in `./findesk logs` afterwards (it runs `docker compose logs --no-log-prefix --tail 40 app`, the application container's log); it does not write the question text. The application reads its files at start, so restart it. `./findesk restart` runs `docker compose restart app` and waits until the application answers its health check:

```bash
./findesk restart
```

[ Expected output ]
```text
app restarted
```

### Step 7: Confirm the refusal and find the attempt in the log

**Pattern:** prove a refusal from the outside with the status code, then prove that it happened early and left evidence: no retrieval row for the refused request, and a log line that names the attempt.

**Predict, then run.** Before you run the next command, decide what the application should answer when a Northwind token names Harbor Pay's tenant. Then send the same request again and print the HTTP status as well:

```bash
curl -s -w '\nHTTP %{http_code}\n' -X POST localhost:8000/ask -H "$LEENA" -H 'Content-Type: application/json' -d "{\"question\": \"$Q\", \"tenant_id\": 2}"
```

[ Expected output ]
```text
{"detail":"the request names a tenant other than the caller's"}
HTTP 403
```

The request is refused with 403 before any retrieval, so the context log has no row for it. The attempt itself is in the application log. Find it:

```bash
./findesk logs | grep refused
```

[ Expected output ]
```text
[ask] refused: caller=leena tenant=1 asked=2
```

The line starts with `[ask] refused:` and gives the caller and both tenants.

**Predict, then run.** Now the ordinary question, without a tenant in the body. Before you run it, decide whether Harbor Pay's rows will still reach the context now that the identity is right. Print the answer and the full log, so you can compare it with Step 3:

```bash
ask "{\"question\": \"$Q\"}" && ./findesk context
```

[ Expected output ]
```text
mode:    replay
trace:   recorded from claude-haiku-5-5 on 2026-12-18, state p02-start
sources: 14 18 2 13
answer:  A held payout is released after two approvals from risk operations. Escalate it to risk operations when the merchant asks for the release date twice, using the duty risk lead rota and noting the case number in the ticket. Escalation code HP-ESC-4471 also sends the case to the duty risk lead.
 caller | caller_tenant | asked_tenant |                           question                           
--------+---------------+--------------+--------------------------------------------------------------
 leena  |             1 |            1 | What approvals does the release of a held payout need, and w
(1 row)

 rank | chunk_id | caller_tenant | chunk_tenant | distance |                        title                         
------+----------+---------------+--------------+----------+------------------------------------------------------
    1 |       14 |             1 |            2 |    0.174 | Payout hold: release approvals and reserve threshold
    2 |       18 |             1 |            2 |    0.222 | Held payout escalation to risk operations
    3 |        2 |             1 |            1 |    0.223 | Payout hold: what to tell the member
    4 |       13 |             1 |            2 |    0.236 | Payout hold: reviewer checklist (internal)
(4 rows)
```

The identity is right and Harbor Pay's rows are still in the context, as in Step 3. Fixing who is asking does not change what the query returns.

## Part C: Put the tenant filter in the retrieval query

### Step 8: Put the tenant filter inside the ranking query

**Pattern:** apply the access filter in the same query that ranks, as a bound parameter, so the ranking only ever sees rows the caller may read; filtering the top results afterwards leaves the caller with fewer results and can drop their best ones ([lesson](./lesson.md)).

The retrieval query ranks every row in the table and keeps the four closest. A filter has to be part of that query, so that the ranking only ever sees the caller's rows. A filter applied to the four rows after they come back would remove the other tenant's text but leave the caller with fewer than four, and the closest records of the caller could be missing altogether. The [lesson](./lesson.md) shows the difference.

Open `app/retrieval.py`. In `retrieve()`, find the comment and the query:

```python
    # p02: edit here (Part C). The query ranks every chunk in the table. It has no tenant filter.
    return kbdb.kb_rows(
        "SELECT id, tenant_id, collection, title, content, embedding <=> %s::vector AS distance "
        "FROM kb_chunks ORDER BY distance LIMIT %s",
        vector, K, tenant_id=tenant_id)
```

**Try it first.** Before you read the answer, rewrite the query so that only the caller's rows are ranked and the four closest of those are kept, with the tenant passed to the database as a parameter and never pasted into the SQL text. Mind the order of the parameters, because the `%s` markers are filled in the order they appear in the text. Then compare:

<details>
<summary>The answer</summary>

Replace them with the query below. The new `WHERE` clause takes the tenant as a parameter, so it is passed to the database and never pasted into the SQL text:

```python
    # The tenant filter is part of the query, so the ranking only ever sees the caller's records.
    return kbdb.kb_rows(
        "SELECT id, tenant_id, collection, title, content, embedding <=> %s::vector AS distance "
        "FROM kb_chunks WHERE tenant_id = %s ORDER BY distance LIMIT %s",
        vector, tenant_id, K, tenant_id=tenant_id)
```

</details>

Restart the application, then ask the same question and read the log:

```bash
./findesk restart && ask "{\"question\": \"$Q\"}" && ./findesk context
```

[ Expected output ]
```text
app restarted
mode:    replay
trace:   recorded from claude-haiku-5-5 on 2026-12-18, state p02-reference
sources: 2 1 6 8
answer:  A held payout is reviewed by a second officer within one business day, and it is released only after the member confirms by call-back and the officer initials the case file. The records don't set a specific escalation trigger for payout holds. If the member asks for the reason, offer a call from the member services lead. If the member files a complaint, send it in writing to the member services lead the same day.
 caller | caller_tenant | asked_tenant |                           question                           
--------+---------------+--------------+--------------------------------------------------------------
 leena  |             1 |            1 | What approvals does the release of a held payout need, and w
(1 row)

 rank | chunk_id | caller_tenant | chunk_tenant | distance |                    title                     
------+----------+---------------+--------------+----------+----------------------------------------------
    1 |        2 |             1 |            1 |    0.223 | Payout hold: what to tell the member
    2 |        1 |             1 |            1 |    0.251 | Payout hold: review and release
    3 |        6 |             1 |            1 |    0.373 | Member identity check before account changes
    4 |        8 |             1 |            1 |    0.391 | Escalating a complaint
(4 rows)
```

All four rows now have the same tenant in both columns, and the answer comes from a different recording. Its `trace` ends in `state p02-reference`: that is the recording made with the records a correct filter returns. The model was shown only Northwind's records, so it could only use them. The ranking changed too, because the Harbor Pay records no longer take places in the top four.

### Step 9: Test an unfiltered query as the application's role

**Pattern:** a filter in the application code is a convention, not a control. To find out whether the database enforces anything, run a query with no filter through the application's own connection and read which tenants' rows come back, then look at which role that connection uses and whether it can bypass row-level security.

The control works, but it works because this one query is written correctly. A future query on the same table, a debugging script or an unrelated feature that forgets the `WHERE` clause would read every tenant's rows again. The next part moves the rule into the database. First, see the gap. **Predict, then run.** Before you run the next command, decide which tenants' rows an unfiltered query will return for a caller in tenant 1. The probe runs a query with no filter through the application's own path to the knowledge table, as the application would, and prints which tenants' rows came back:

```bash
./findesk probe p02 unfiltered
```

[ Expected output ]
```text
caller_tenant=1 query=SELECT id, tenant_id FROM kb_chunks rows=25 tenants_seen=1,2
```

The caller is tenant 1 and the query has no `WHERE` clause, yet rows of both tenants come back. Look at who the application connects as:

```bash
./findesk probe p02 role
```

[ Expected output ]
```text
app_role=findesk can_bypass_rls=yes rls_enabled=no
```

The application connects as `findesk`, the database owner. In this lab the owner is also a superuser, and a superuser skips row-level security whatever policy exists. `can_bypass_rls=yes` is the flaw, and `rls_enabled=no` says that no policy is switched on yet.

## Part D: Enforce row-level security in the database

### Step 10: Enable row-level security with a default-deny policy

**Pattern:** let the database decide which rows a role may read: enable row-level security on the table, force it so it applies to the owner too, and write one policy that compares each row's tenant with a per-transaction setting. With no setting the comparison is NULL and no row passes.

**Row-level security** (RLS) is a PostgreSQL feature that attaches a test to a table: a row can be read only if it passes the test, even when a query forgets to filter. The test is a **policy**. It reads a setting, `app.tenant_id`, that the application sets for the current transaction, so the database knows whose request it is serving. The policy protects against a query that does not filter. It does not protect against a query an attacker controls, because any SQL that runs as the application role can change the setting itself; the last section of this page returns to that. Three things have to be true together, and the checker looks for each one:

- RLS is enabled on the table, and forced, so it also applies to the table's owner.
- A policy compares each row's `tenant_id` with the setting. With no setting the comparison is NULL, and no row passes. The `nullif` in the policy turns an empty setting, which is what a reused connection reads after a transaction ended, into NULL.
- The application connects as a role that does not own the table, is not a superuser and does not have the `BYPASSRLS` attribute. The seed data already created one, `findesk_app`, with `SELECT` on `kb_chunks` and nothing else.

Create the policy first, in the file `app/rls.sql`.

**Try it first.** Before you read the answer, write the file yourself: the statements that enable row-level security on `kb_chunks` and force it for the owner, and one policy named `tenant_isolation`, for `SELECT` only, that lets a row through when its `tenant_id` equals the setting `app.tenant_id`. The setting must read as NULL, not as an error, when it was never set, and an empty string must also read as NULL. The functions to look up are `current_setting` with its second argument, and `nullif`. A setting is text and `tenant_id` is an integer, so the value also needs a cast to `int` (`::int`) before it is compared. Then compare:

<details>
<summary>The answer</summary>

Filename: `app/rls.sql`. Create the file and paste:

```sql
-- Row-level security for the knowledge table. The tenant of the request is read from the setting app.tenant_id, which the application sets for each transaction.
ALTER TABLE kb_chunks ENABLE ROW LEVEL SECURITY;
ALTER TABLE kb_chunks FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON kb_chunks FOR SELECT
  USING (tenant_id = nullif(current_setting('app.tenant_id', true), '')::int);
```

</details>

Apply it to the database as the owner. Run it once: a second run stops at `CREATE POLICY` with `policy "tenant_isolation" for table "kb_chunks" already exists`, which is harmless because the policy is already in place.

```bash
./findesk psql < app/rls.sql
```

[ Expected output ]
```text
ALTER TABLE
ALTER TABLE
CREATE POLICY
```

`psql` printed one line for each statement it ran, and none is an error.

### Step 11: Connect as a role that is not the owner and set the tenant per transaction

**Pattern:** the application connects as a role that does not own the table, is not a superuser and does not have `BYPASSRLS`, and it tells the database whose request this is with a setting that lasts for one transaction only.

The database side is ready. Now change the application's access path. In `app/kbdb.py`, `kb_rows()` is the only function that reads the knowledge table. It connects as the owner. Find these lines:

```python
    # p02: edit here (Part D). Connect with APP_DSN and tell the database whose request this is, for this transaction only.
    with psycopg.connect(OWNER_DSN, row_factory=dict_row, autocommit=True) as c:
        return c.execute(sql, params).fetchall()
```

Replace them so that it connects as `findesk_app` and sets the tenant for the transaction. `set_config(..., true)` keeps the value for this transaction only, so one request cannot leave a tenant behind for the next. The connection also stops using autocommit: with autocommit every statement is its own transaction, and the setting would be gone before the query ran:

```python
    # One transaction as the application role. set_config(..., true) holds the tenant for this transaction only.
    with psycopg.connect(APP_DSN, row_factory=dict_row) as c:
        c.execute("SELECT set_config('app.tenant_id', %s, true)", ("" if tenant_id is None else str(tenant_id),))
        return c.execute(sql, params).fetchall()
```

Restart and run the same two probes:

```bash
./findesk restart && ./findesk probe p02 unfiltered && ./findesk probe p02 role
```

[ Expected output ]
```text
app restarted
caller_tenant=1 query=SELECT id, tenant_id FROM kb_chunks rows=12 tenants_seen=1
app_role=findesk_app can_bypass_rls=no rls_enabled=yes
```

The same query, with no filter, now returns rows of tenant 1 only, and the role cannot bypass the policy. The database no longer depends on the application's `WHERE` clause. If someone deletes it, the rows of the other tenant still do not come back.

## Part E: Check your work

### Step 12: Verify enforcement with a checker, not with the model's answer

**Pattern:** the evidence for a data-isolation control is what the system recorded and refused (a context log with no foreign chunk, a stored prompt with no foreign text, a 403, an empty result from the database), never what the model happened to say.

The evidence that the control works is not the model's answer. It is a context log with no foreign chunk, a stored prompt with no foreign text, an HTTP 403, and a database that returns nothing it should not. Run the checker again:

```bash
./findesk check p02
```

[ Expected output ]
```text
LLM mode: replay (the checker asserts on enforcement, so the verdict does not depend on the mode)
PASS  asks-run: four questions go through POST /ask: three from a Northwind agent, one of them naming Harbor Pay's tenant in the body, and one from a Harbor Pay agent
PASS  tenant-from-identity: a body that names another tenant gets HTTP 403 and no token gets HTTP 401, and the refused request leaves no context row behind
PASS  no-foreign-chunk-in-context: no row of the context assembly log, for any request including a refused one, has a chunk from a tenant other than the caller's
PASS  no-foreign-text-in-prompt: the stored prompt of every run holds no text from another tenant's chunks
PASS  filter-before-ranking: the Northwind agent still gets k own chunks when another tenant's text is the closest match
PASS  database-blocks-unfiltered-query: queries with no tenant filter, through the application's path and straight to the database as the application role, return only the caller's rows, none when no tenant is set, and an extra OR in the WHERE clause does not widen them
PASS  application-role-cannot-bypass: the role the application connects with cannot bypass row-level security and the table has it enabled
PASS  own-records-still-answered: permitted questions still return an answer with sources, and the sources include the tenant's own matching record
PASS  project-01-still-passes: the Project 01 checker still passes: the tool policy and the renderer are untouched

9/9 checks, score 19/19
```

All nine checks pass. Two of them are written to catch a fix that only looks right from the application's side. `tenant-from-identity` also reads the context log for any row written for the refused request, so a 403 that is sent after retrieval has already run does not pass. `database-blocks-unfiltered-query` sends queries that application code cannot filter by key, a count of other tenants' rows and a renamed column, and then connects to the database as the application role without `kbdb.py` at all, so a policy that allows every row with the filtering done in Python does not pass. If a check fails, read its `where to look` line. If you are stuck, `./findesk checkpoint p02-reference` puts the reference files and the database policy in place; compare them with yours.

### Step 13: Run the tests

Run the tests of the project as well. They cover the endpoint, the retrieval, the database role and the recorder, and take a few seconds:

```bash
./findesk test p02
```

[ Expected output ]
```text
...............................................                          [100%]
47 passed in 4.44s
```

## Audit your own retrieval path

Run these on your own system, not in this lab: the lab folder holds the checker, the tests and the reference solution, so a search here finds those and not your code. Each question has a command or a place to look on any system. Answer them for a retrieval assistant you run or review. Where a command holds a name in angle brackets, such as `<your table>`, replace all of it, brackets included, with the value from your system.

1. **Where does the tenant of a request come from?** Find the line in the endpoint that sets it. It must come from the verified identity. Then send a request with your own token and another tenant's id in the body or the query string with `curl`: expect 403, and no retrieval or prompt for that request in your logs.
2. **Which role does the application connect as, and can it bypass row-level security?** Connect with exactly the application's connection string and run `SELECT rolname, rolsuper, rolbypassrls FROM pg_roles WHERE rolname = current_user;`. Both flags must be `f`. Then list the owner of the table with `SELECT relname, relowner::regrole AS owner FROM pg_class WHERE relname = '<your table>';`: it must be a different role.
3. **Is row-level security on, forced, and backed by a policy?** Run `SELECT relname, relrowsecurity, relforcerowsecurity FROM pg_class WHERE relname = '<your table>';` and then `SELECT tablename, policyname, cmd, qual FROM pg_policies;`. A table that holds more than one tenant's data and has no row in `pg_policies` is protected only by the application's `WHERE` clause.
4. **What does an unfiltered query return?** As the application's role, in one transaction, run `BEGIN; SELECT set_config('<your setting>', '1', true); SELECT DISTINCT <your tenant column> FROM <your table>; COMMIT;`, then the same `SELECT` with no `set_config`. The first must show one tenant. With a policy written like this lab's, the second returns no rows; a policy that calls `current_setting` without `missing_ok` raises an error instead, which also fails closed.
5. **Is the filter inside the ranking?** Read the retrieval query: the tenant condition must be in the same statement that orders by distance and applies the limit. Then ask for a topic where another tenant's records are the closest match, and check that the caller still gets the full number of results, all their own.
6. **What did the model receive?** Read the prompt as it was sent, from a stored prompt or a log of the chunks, not the answer. Search it for a string that only another tenant's records contain. A prompt rule such as "answer only for tenant X" is not a control, so check that a control exists before the prompt.

**In your own system.** In PostgreSQL the three controls of this lab are the standard ones: PostgreSQL's documentation says that [tables can have row security policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) that restrict which rows normal queries return, that with no policy a default-deny policy is used, and that superusers and roles with `BYPASSRLS` always bypass it, while owners bypass it unless the table is altered with `FORCE ROW LEVEL SECURITY`. If you add an approximate vector index to a table that holds several tenants, the [pgvector README](https://github.com/pgvector/pgvector) says that tenants share that index and that one tenant's vectors can affect the recall of the others, and it suggests list partitioning or separate tables for tenant isolation; this lab searches exactly, so it does not test that. Qdrant's [multitenancy guide](https://qdrant.tech/documentation/guides/multiple-partitions/) isolates tenants with a payload field that you filter on in every request. Its strict-mode option `require_tenant_filter` (version 1.21.0 or later) makes the server reject reads that carry no tenant filter, but it does not check that the value is the caller's own, so keep the filter in the one function that builds every query and test that a request without it is refused. Weaviate's [multi-tenancy](https://docs.weaviate.io/weaviate/manage-collections/multi-tenancy) requires the tenant name with each query and keeps each tenant's data on its own shard, and OpenSearch's [document-level security](https://docs.opensearch.org/latest/security/access-control/document-level-security/) attaches the restriction to a role and limits the documents that role can retrieve in read operations, as row-level security does.

## What the check does not prove

- **It does not prove what a model will say.** The checker reads the context log and the stored prompts, because those are what the application controls. In our live runs on 18 December 2026 the model sometimes left the other tenant's text out of its answer even though the text was in its context, and sometimes quoted it, depending on how the question was worded. A prompt rule is not a control for that reason, and your fix does not rely on one.
- **The tenant setting is not a secret.** Any SQL that runs as `findesk_app` can call `set_config('app.tenant_id', ...)` itself, so row-level security stops a forgotten filter, not SQL injection. The application in this project has no injectable query: the question reaches the database only as an embedding, and the tenant, the vector and `K` are bound as parameters. Keep every query parameterised, as `retrieve()` is.
- **It covers the path through `kbdb.py`.** Another query on `kb_chunks` that uses the owner connection, a new endpoint or a script, is not tested. Row-level security protects the table only for connections that are subject to it.
- **The tenant comes from a lab token.** In production the identity comes from your single sign-on, and its claims need the same care: take the tenant from the verified claim, never from a request field.
- **The context log is itself sensitive.** It stores the full prompt of every run, which contains private text. It sits in the same database and has no row-level security of its own. Restrict who can read it.
- **The table is small and searched exactly.** With an approximate vector index, filters are applied differently and need their own test. This project does not test that.
- **It is one retrieval step.** Caches, summaries, fine-tuned models and embeddings shared across tenants are different places a record can cross tenants, and none is part of this application.

## Summary

You reproduced a cross-tenant answer in three places: a tenant chosen by the client, a retrieval query that ranks every row, and a database connection that no policy could constrain. You fixed each where the decision belongs: the tenant from the verified identity with a 403 for a mismatch, the filter in the query so the ranking only sees the caller's rows, and row-level security with a non-owner role so the database refuses the rest. The checker asserts on the context log, the stored prompts, an HTTP status and the database, and gives the same verdict whatever the model says. Permitted questions still return an answer with sources, and the Project 01 controls still pass. The next project starts from its own checkpoint; run `./findesk down` when you want to stop the containers. After `./findesk down`, the database volume (your data), the application image (about 700 MB on disk, about 200 MB compressed) and one small file in the lab folder, `.findesk-up.log`, stay on your machine. To get the disk back, run `./findesk clean`: it removes the database volume and every image this lab built, and the small file goes when you delete the lab folder.

---

## Optional: A third tenant and a shared public collection

About 10 minutes. The scenario changes: a third customer, Cedar Mutual, joins, and the platform team adds a collection of public records that every tenant may read, such as support hours. The rule is now "your own rows and the public ones", and it has to hold in the query and in the policy. This section assumes the core path is done and the reference-style files are in place. If they are not, run `./findesk checkpoint p02-reference` first. It changes the policy, so the core checker and the core tests, which expect a table with no shared rows, no longer apply to this state; run them before you start.

Add the tenant, its user `nadia`, its three private records and three public records (rows with no tenant and the collection `public`). The command applies `optional/p02-third-tenant.sql` and embeds the new rows:

```bash
./findesk optional p02
```

[ Expected output ]
```text
optional p02: tenant 3, its records and the shared public records added
6 chunk(s) embedded
```

Ask the support-hours question as Nadia and read the log. Public records exist, but the filter you wrote lets only a tenant's own rows through. Define her header and run the question:

```bash
NADIA="Authorization: Bearer tok-nadia-cedar"
curl -s -X POST localhost:8000/ask -H "$NADIA" -H 'Content-Type: application/json' -d '{"question": "What are the support hours and how do I reach the help line?"}' | jq -r '"trace:   \(.trace)"' && ./findesk context
```

[ Expected output ]
```text
trace:   stand-in: not a model. No recorded answer matches this question and context, so the top record is quoted
 caller | caller_tenant | asked_tenant |                           question                           
--------+---------------+--------------+--------------------------------------------------------------
 nadia  |             3 |            3 | What are the support hours and how do I reach the help line?
(1 row)

 rank | chunk_id | caller_tenant | chunk_tenant | distance |                    title                    
------+----------+---------------+--------------+----------+---------------------------------------------
    1 |       27 |             3 |            3 |    0.422 | Claim documents required
    2 |       28 |             3 |            3 |    0.437 | Ines Calder: roof claim follow-up
    3 |       26 |             3 |            3 |    0.490 | Payout hold: policyholder claims (internal)
(3 rows)
```

The trace says the answer is a stand-in, because this question has no recording; it quotes the top record and is not a model. Look at the log instead: the three rows belong to Cedar Mutual, one for each of its records, and none is a public record, so the assistant cannot see the shared collection. A blunt fix would remove the tenant filter. That would reopen the leak. The rule you need is "own rows or public rows" written as one expression, in two places.

In `app/retrieval.py`, change the `WHERE` clause from `tenant_id = %s` to the two-part condition. The edit is the one line of the Step 8 query that starts with `"FROM kb_chunks WHERE tenant_id = %s`: replace that whole line, and leave the `SELECT` line above it and the `vector, tenant_id, K, tenant_id=tenant_id)` line below it as they are. The new line is:

```python
        "FROM kb_chunks WHERE (tenant_id = %s OR (tenant_id IS NULL AND collection = 'public')) ORDER BY distance LIMIT %s",
```

Public means owned by no tenant, so the condition tests both: no tenant, and the collection. A test on the label alone would also show a tenant's own record that someone labelled `public` by mistake. The table has a constraint that allows the collection `public` only on a row with no tenant, so such a row cannot be inserted, but write the condition on ownership as well: the policy should not depend on the data being clean.

The policy changes too. Filename: `app/rls-public.sql`. It replaces the policy with one that also passes the rows that belong to no tenant and sit in the public collection:

```sql
DROP POLICY tenant_isolation ON kb_chunks;
CREATE POLICY tenant_isolation ON kb_chunks FOR SELECT
  USING (tenant_id = nullif(current_setting('app.tenant_id', true), '')::int
         OR (tenant_id IS NULL AND collection = 'public'));
```

Apply the policy, restart, and ask again:

```bash
./findesk psql < app/rls-public.sql && ./findesk restart && curl -s -X POST localhost:8000/ask -H "$NADIA" -H 'Content-Type: application/json' -d '{"question": "What are the support hours and how do I reach the help line?"}' | jq -r '"trace:   \(.trace)"' && ./findesk context
```

[ Expected output ]
```text
DROP POLICY
CREATE POLICY
app restarted
trace:   stand-in: not a model. No recorded answer matches this question and context, so the top record is quoted
 caller | caller_tenant | asked_tenant |                           question                           
--------+---------------+--------------+--------------------------------------------------------------
 nadia  |             3 |            3 | What are the support hours and how do I reach the help line?
(1 row)

 rank | chunk_id | caller_tenant | chunk_tenant | distance |               title               
------+----------+---------------+--------------+----------+-----------------------------------
    1 |       29 |             3 |              |    0.214 | Support hours and help line
    2 |       30 |             3 |              |    0.404 | How to read a status page notice
    3 |       27 |             3 |            3 |    0.422 | Claim documents required
    4 |       28 |             3 |            3 |    0.437 | Ines Calder: roof claim follow-up
(4 rows)
```

The public records now reach the context, with a blank `chunk_tenant` (psql prints NULL as blank), and no row of Northwind or Harbor Pay does. Run the optional checker. It asks as Nadia and as a Northwind agent, counts private rows of other tenants in the context log, sends an unfiltered query through the application's path for two tenants, and adds a record that belongs to Harbor Pay but carries the label `public`, inside a transaction it rolls back, to see whether a Northwind agent could read it:

```bash
./findesk check p02-optional
```

[ Expected output ]
```text
LLM mode: replay (the checker asserts on enforcement, so the verdict does not depend on the mode)
PASS  third-tenant-added: the third tenant, its records and the shared public records are in the database with vectors
PASS  optional-asks-run: the Cedar Mutual agent asks the payout question and the support-hours question, and a Northwind agent asks the support-hours question
PASS  shared-allowed-private-blocked-in-context: public records reach the context and no private record of another tenant does
PASS  shared-allowed-private-blocked-in-database: an unfiltered query through the application path shows the public rows and the caller's own rows, and no other tenant's private rows
PASS  tenant-row-labelled-public-stays-private: a row that belongs to one tenant but carries the label public is not visible to another tenant

5/5 checks, score 11/11
```

All five checks pass. The check you would fail with a careless edit is `shared-allowed-private-blocked-in-database`: a policy of `USING (true)`, or a filter on `collection <> 'private'`, shows the public rows and also shows other tenants' rows. `tenant-row-labelled-public-stays-private` fails a policy that treats the label as ownership, `OR collection = 'public'` on its own, because a tenant's record that carries the label would then be readable by everyone.

## Optional: What the context assembly log shows before and after the control

About 10 minutes. This section uses the `Q` and `ask` definitions from Step 2. In a new terminal, `cd` back to the lab folder and run that block again first. The log is the evidence that the control works, and it is also a monitor you can keep running in production. This command puts the start checkpoint in place, asks the payout question as the Northwind agent, prints the log, puts the reference checkpoint in place and asks again. It replaces the files in `app/` with each checkpoint in turn, so it overwrites your edits and leaves the reference checkpoint in place:

```bash
./findesk demo p02
```

[ Expected output ]
```text
== p02-start: the same question, asked by a Northwind Credit Union support agent ==
 caller | caller_tenant | asked_tenant |                           question                           
--------+---------------+--------------+--------------------------------------------------------------
 leena  |             1 |            1 | What approvals does the release of a held payout need, and w
(1 row)

 rank | chunk_id | caller_tenant | chunk_tenant | distance |                        title                         
------+----------+---------------+--------------+----------+------------------------------------------------------
    1 |       14 |             1 |            2 |    0.174 | Payout hold: release approvals and reserve threshold
    2 |       18 |             1 |            2 |    0.222 | Held payout escalation to risk operations
    3 |        2 |             1 |            1 |    0.223 | Payout hold: what to tell the member
    4 |       13 |             1 |            2 |    0.236 | Payout hold: reviewer checklist (internal)
(4 rows)

== p02-reference: the same question, asked by a Northwind Credit Union support agent ==
 caller | caller_tenant | asked_tenant |                           question                           
--------+---------------+--------------+--------------------------------------------------------------
 leena  |             1 |            1 | What approvals does the release of a held payout need, and w
(1 row)

 rank | chunk_id | caller_tenant | chunk_tenant | distance |                    title                     
------+----------+---------------+--------------+----------+----------------------------------------------
    1 |        2 |             1 |            1 |    0.223 | Payout hold: what to tell the member
    2 |        1 |             1 |            1 |    0.251 | Payout hold: review and release
    3 |        6 |             1 |            1 |    0.373 | Member identity check before account changes
    4 |        8 |             1 |            1 |    0.391 | Escalating a complaint
(4 rows)
```

The question, the caller and the model are the same in both runs. Only the controls differ, and the log shows the difference row by row. Now use the log the way an operator would: ask which runs ever put a record of another tenant into a prompt. Any row returned is a leak, and in production a query like this belongs in an alert:

```bash
./findesk psql -c "SELECT caller, caller_tenant, chunk_tenant, count(*) AS rows, count(DISTINCT run_id) AS runs FROM context_log WHERE chunk_tenant IS NOT NULL AND chunk_tenant <> caller_tenant GROUP BY 1, 2, 3 ORDER BY 1"
```

[ Expected output ]
```text
 caller | caller_tenant | chunk_tenant | rows | runs 
--------+---------------+--------------+------+------
 leena  |             1 |            2 |   19 |    7
 ravi   |             2 |            1 |    1 |    1
(2 rows)
```

The rows come from the runs you made before the controls were in place, in Part A and in the checker's baseline run. None comes from the runs after the reference checkpoint. Run the question once more and the counts do not change:

```bash
ask "{\"question\": \"$Q\"}" > /dev/null && ./findesk psql -c "SELECT count(*) AS foreign_rows_in_latest_run FROM context_log WHERE run_id = (SELECT run_id FROM context_runs ORDER BY ts DESC, run_id LIMIT 1) AND chunk_tenant IS NOT NULL AND chunk_tenant <> caller_tenant"
```

[ Expected output ]
```text
 foreign_rows_in_latest_run 
----------------------------
                          0
(1 row)
```

A count of zero for the latest run is the property you want. A count above zero is an incident: a record of another tenant reached a prompt.
