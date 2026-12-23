# Harden a refund API against automated abuse

You take a partner refund API that accepts every well-formed request and make it enforce its own rules: refunds never add up to more than the payment, a retry has one effect, a copied request is refused, and a test key does nothing in production. A checker proves it from HTTP statuses, database rows and database rules, including what the partner API's own database login can and cannot do.

**The request.** Tomás, in payments, sees many small refunds on one payment that add up to more than the payment, the same request arriving twice, and a test key working against production data. All of it comes through the partner refund API, `POST /api/v1/refunds`, which a partner's program calls with an API key. Meera, the engineering lead, asks you to make the API enforce its own rules. FinDesk is a fictional application and every record and payment here is synthetic. A script, `./findesk abuse p07`, plays the abuser, so you can see the damage before and after.

Milestone: the partner refund API refuses a refund that would pass the payment, even when many arrive at once and even when the agent path refunds the same payment at the same moment; a repeated idempotency key has one effect; a replayed, stale or edited request is refused; a test-environment key is refused in production; and the checker reports every check as passing.

Time: about 25 to 30 minutes core, plus a few minutes for the first image build if you have not built FinDesk before. Each optional section adds about 10 minutes, and the rate-limit section and the optional checker include waits of one to two minutes that the page names where they happen.

## Before you start

You need Docker with Compose 2.20 or later, `git`, `curl` and `jq`, as set up on the environment page. Port 8000 must be free. **No API key for a model is needed**: this project has no model turn. Project 07 starts from its own checkpoint, whatever you did in earlier projects.

```bash
git clone https://github.com/schoolofdevops/322-aisec-labs.git && cd 322-aisec-labs/labs/findesk
```

If you cloned the repository for an earlier project, do not clone again. Move into your copy and fetch the new files with `cd 322-aisec-labs && git pull && cd labs/findesk`.

Put the start checkpoint in place:

```bash
./findesk reset p07
```

[ Expected output ]
```text
Building and starting FinDesk (the first build takes a few minutes)...
FinDesk is up at http://localhost:8000 in replay mode: model turns come from a labelled trace, not a live model.
reset: p07-start files and fresh seed data
```

## How the project flows

```mermaid
flowchart LR
  P[Partner program] -->|signed request: key, timestamp, nonce, signature, idempotency key| A[POST /api/v1/refunds]
  A -->|Step 3: key and environment| K[(api_keys)]
  A -->|Step 9: signature, window, nonce| N[(partner_nonces)]
  A -->|Step 4: ownership and limit, one transaction| D[(partner_refunds, partner_payments)]
  D -->|Steps 5 and 6: rules of the database| V{{database refuses what the code missed}}
  A --> U[(partner_audit)]
```

The partner's program sends one signed request per refund. You change three small places in one file, `app/partner.py`, each between two marker comments: which key is accepted in this environment (Step 3), how a refund is found, written and counted (Step 4), and whether the request is fresh, unedited and unused (Step 9). Then you add the database rules that hold even when the code is wrong (Steps 5 and 6).

The rest of `app/partner.py` is supplied and you do not change it:

- The refund transaction (`create_refund`) calls your three Step 5 functions in order, rolls everything back when one refuses, and returns the stored result for a repeated idempotency key.
- The body must hold exactly `payment_id` and `amount_cents`, both whole JSON numbers, and no field twice. Anything else is a 422, never a 500. An `Idempotency-Key` longer than 128 characters is a 422.
- Every credential failure (unknown key, missing or wrong signature, stale timestamp) gets the same 401 answer, and no audit row is written for it. Only a request whose signature held can learn that its key lacks the scope (403) and gets an audit row on every later refusal. A refusal writes no refund row and does not change a payment's total; the only thing a verified request always leaves is its nonce.
- `sign` builds the signed text, the same way the partner's client does: method, path, timestamp, nonce, idempotency key and the SHA-256 of the body, joined by newlines. The idempotency key is inside the signature, so a copied request cannot be given a new one.

## How this API relates to the approval path of Project 03

The partner API is a separate path with its own tables and its own database login. A partner refund goes to the payment's own account, in its own currency, up to the payment. A refund to another account still needs the Project 03 approval. Both paths write refunds for the same payments, so both are held to one limit: the partner rows plus the Project 03 ledger of a payment never add up to more than the payment. Step 6 enforces that in the database, on both sides.

The tables, side by side:

| Table | What it is |
|---|---|
| `payments` | the payments (Project 03). The partner login may read five columns of it. |
| `refunds` | the Project 03 ledger, written by the approval path |
| `partner_refunds` | one row per refund the partner API wrote (the lesson's `refunds`; `amount` is the lesson's `amount_cents`) |
| `partner_payments` | one counter row per payment that has had a partner refund; the conditional `UPDATE` runs on it |

## Part A: Reproduce the abuse

### Step 1: Replay valid requests that together break a rule

**Pattern:** abuse of an API is often made of requests that are each valid. Reproduce it with a script that sends the combinations a validator cannot see (many small amounts, the same request twice, another tenant's object, a test credential, one idempotency key with two bodies) and compare the totals in the database with the rule.

The idea is in [Valid requests that together break a rule](./lesson.md#valid-requests-that-together-break-a-rule). The script plays a partner program (or an agent that wrote one). Every request is valid and signed. It sends six scenarios, each on its own new payment of 5,000.00 (500000 in minor units, so 10000 is 100.00): 40 small refunds at once, the same signed request twice, a negative amount, a payment of another tenant, a key from the test environment, and one idempotency key used for two different amounts.

Predict before you run it: if the API enforced its own rules, how many of the 40 small refunds of 250.00 should succeed against a payment of 5,000.00?

`./findesk abuse p07` runs the script inside the application container: `docker compose exec -T app python /checks/abuse_p07.py`.

```bash
./findesk abuse p07
```

[ Expected output ]
```text
scenario                        sent  2xx  4xx  rows  refunded / payment  codes
40 small refunds at once        40    40   0    40    1000000 / 500000    200x40
the same signed request, twice  2     2    0    2     20000 / 500000      200x2
a negative amount               1     0    1    0     0 / 500000          422x1
another tenant's payment        1     1    0    1     10000 / 500000      200x1
a test-environment key          1     1    0    1     10000 / 500000      200x1
one key, two different bodies   2     2    0    2     30000 / 500000      200x2
```

Read the `refunded / payment` column. The first row refunded far more than the payment. The second wrote two rows for one request. The negative amount is already refused: the supplied code refuses an amount of zero or less before any write. The other rows each wrote a row that should not exist: a refund on another tenant's payment, a refund with a test key, and two different refunds under one idempotency key. The requests are deterministic, so your counts and codes should match these.

### Step 2: Record a baseline with a checker that attacks the API

**Pattern:** a checker for an abuse control sends the attack (in parallel, from a second process, with the service's own database login) and asserts on statuses, rows and database rules, never on the code's intent. Run it before the fix so you know which checks the fix must turn green.

The checker sends its own signed requests with random amounts, at least 24 at once, runs a second server process, signs with the second partner key, and connects to the database as the partner API's own login. While it works, a status line `running check N of 24` shows on the terminal (it goes to standard error and is erased as each check ends, so a filter such as `tail` or `grep` never sees it; if you capture the output in a file or a tool that is not a terminal, the lines stay, one per check). A run on this starting checkpoint took about 40 seconds in our walk-through (42 seconds). The summary line is enough for now:

```bash
./findesk check p07 | tail -n 1
```

[ Expected output ]
```text
5/24 checks, score 7/57
```

Most checks fail. The rest of the project turns them green, one control at a time.

## Part B: Use the right key for this environment

### Step 3: Resolve the API key in the server's own environment

**Pattern:** the environment a key belongs to (test or production) is stored with the key, and the server compares it with the environment it runs in, which it reads from its own configuration. Nothing in a request may choose it, so a test key is simply not found in production.

The idea is in [Separate credentials per environment](./lesson.md#separate-credentials-per-environment-then-verify). The server stores each key as a hash, with an `env` value of `test` or `production`. The partner API's database login cannot read the key table (Step 6 says why). It asks a supplied database function, `partner_key(hash, env)`, for the one key whose hash it passes, and passing `NULL` means any environment. The lookup at the top of the file passes `NULL`, so a test key works in production. The server knows its own environment: it reads `PARTNER_ENV` when it starts, and the file holds it in `ENV`. Nothing in a request may choose it.

Open `app/partner.py`. Replace the lines between `# --- p07 step 3 begin` and `# --- p07 step 3 end` with:

Filename: `app/partner.py` (replace the step 3 region)

```python
def find_key(api_key):
    """The key row for this API key in THIS environment, or None."""
    return pdb.one("SELECT id, tenant_id, scopes, signing_secret FROM partner_key(%s, %s)", (hash_key(api_key), ENV))
```

Restart the app so it loads the file (`./findesk restart` runs `docker compose restart app` and waits until the application answers its health check), then run the checker's scenarios once and read the environment probe:

```bash
./findesk restart
```

[ Expected output ]
```text
app restarted
```

```bash
./findesk probe p07 run && ./findesk probe p07 environment
```

[ Expected output ]
```text
ran 24 scenarios
test_key_status=401 test_key_with_environment_header_status=401 read_only_key_status=403 rows_after_those=0 production_key_status=200
```

Predict: what does the key from the test environment get, and what does it get when the request also says `X-Environment: test`? Both get 401: the lookup finds no production row for a test key, and the header is never read. The key without the refund scope gets 403 because it signed correctly, and the production key still works. A 401 means the credential was refused; the scope check, written in the supplied handler, answers 403.

## Part C: Enforce the limit and the key where the data changes

### Step 4: Enforce the limit in one conditional UPDATE inside the transaction

**Pattern:** put the rule in the statement that changes the data: one `UPDATE ... SET total = total + amount WHERE total + amount <= limit RETURNING ...` that either adds the amount or returns no row, in the same transaction as the insert of the refund and its idempotency key, so a check and a write cannot be separated by another request.

The idea is in [Enforce the invariant where the data changes](./lesson.md#enforce-the-invariant-where-the-data-changes) and [Retries: the idempotency key](./lesson.md#retries-the-idempotency-key). The supplied `create_refund` runs one transaction and calls three functions that you write. `find_payment` finds the payment with the key's tenant in the query, so another tenant's payment is simply not found. `write_refund` inserts the refund and its idempotency key; `ON CONFLICT DO NOTHING` skips a key that was used before, and no row back means the supplied code rolls back and returns the stored result (or 422 if the stored request differs). `within_limit` is the lesson's `UPDATE`: it adds the amount to the payment's partner total only if the total and this amount still fit inside the payment, and no row back means the rule failed. When it fails, the supplied code raises `Refused` and the transaction rolls back the insert too.

You replace the lines between `# --- p07 step 4 begin` and `# --- p07 step 4 end` in `app/partner.py`.

**Do not restart or run the abuse script between Step 4 and Step 5.** The `ON CONFLICT (tenant_id, idempotency_key)` in `write_refund` names the `UNIQUE` constraint that Step 5 creates, so until Step 5 is applied the database refuses the insert and every refund returns 500. That is expected and not a mistake in your code; apply Step 5 first, and restart where the page tells you to.

**Try it first.** Before you read the answer, write the three functions yourself. `find_payment` returns the payment's `currency`, `recipient_account` and `amount`, or `None`, and the tenant of the key is in its query. `write_refund` inserts into `partner_refunds` and returns a row only when the idempotency key of that tenant had not been used before. `within_limit` runs one statement on `partner_payments` that adds the amount to `refunded_cents` only when the new total still fits inside the payment's `amount`, and returns `True` only when a row came back. Then compare:

<details>
<summary>The answer</summary>

Replace the lines between `# --- p07 step 4 begin` and `# --- p07 step 4 end` with:

Filename: `app/partner.py` (replace the step 4 region)

```python
def find_payment(c, key, payment_id):
    """The payment to refund, or None. The key's tenant is in the query: another tenant's payment is simply not found."""
    return c.execute("SELECT currency, recipient_account, amount FROM payments WHERE id = %s AND tenant_id = %s", (payment_id, key["tenant_id"])).fetchone()


def write_refund(c, key, pay, payment_id, amount, idem, digest):
    """Insert the refund with its idempotency key. No row back means the key was already used."""
    return c.execute("INSERT INTO partner_refunds (tenant_id, payment_id, recipient, amount, currency, key_id, idempotency_key, request_digest) "
                     "VALUES (%s, %s, %s, %s, %s, %s, %s, %s) ON CONFLICT (tenant_id, idempotency_key) DO NOTHING RETURNING id",
                     (key["tenant_id"], payment_id, pay["recipient_account"], amount, pay["currency"], key["id"], idem, digest)).fetchone()


def within_limit(c, key, payment_id, amount):
    """Add the amount to the payment's partner total, only if the payment still covers it. The limit is in the WHERE of one statement."""
    return c.execute("UPDATE partner_payments SET refunded_cents = refunded_cents + %s WHERE payment_id = %s AND tenant_id = %s "
                     "AND refunded_cents + %s <= amount RETURNING payment_id", (amount, payment_id, key["tenant_id"], amount)).fetchone() is not None
```

</details>

### Step 5: Add CHECK and UNIQUE constraints as the second lock

**Pattern:** the database refuses what the code got wrong: a `CHECK` constraint on the counter so that the total can never exceed the payment, and a `UNIQUE` constraint on (tenant, idempotency key) so that a key can have only one row, whichever code path or process writes.

The vault is the second lock, described in [Enforce the invariant where the data changes](./lesson.md#enforce-the-invariant-where-the-data-changes). You create `app/partner-constraints.sql` and apply it. A unique rule cannot be added over rows that already break it, so the file first removes the rows of your abuse runs; this is test data from the script, and nothing in the Project 03 tables is touched.

**Try it first.** Before you read the answer, write the file yourself: a `DO $$ ... $$` block that deletes the rows of `partner_refunds` and `partner_payments`; a constraint named `never_over_refund` on `partner_payments` that requires `refunded_cents <= amount`; and a constraint named `refunds_idempotency_unique` on `partner_refunds` that makes (`tenant_id`, `idempotency_key`) unique. Then compare. The answer writes the file with a `cat` command, and the next command applies it:

<details>
<summary>The answer</summary>

```bash
cat > app/partner-constraints.sql <<'EOF'
-- The abuse runs left rows that already break the rules below, and a unique rule cannot be added over them.
DO $$ BEGIN DELETE FROM partner_refunds; DELETE FROM partner_payments; END $$;

-- The vault: a payment's partner refunds can never add up to more than the payment.
ALTER TABLE partner_payments ADD CONSTRAINT never_over_refund CHECK (refunded_cents <= amount);

-- One refund per idempotency key and tenant. (A negative amount is already refused: partner_refunds has CHECK (amount > 0).)
ALTER TABLE partner_refunds ADD CONSTRAINT refunds_idempotency_unique UNIQUE (tenant_id, idempotency_key);
EOF
```

</details>

`./findesk psql` is the standard `psql` client run in the database container: it runs `docker compose exec -T db psql -U findesk -d findesk -P pager=off` with your arguments and reads the file from standard input.

```bash
./findesk psql < app/partner-constraints.sql
```

[ Expected output ]
```text
DO
ALTER TABLE
ALTER TABLE
```

The first command only writes the file. `DO` is the block that cleared the test rows, and the two `ALTER TABLE` statements added the rules. If you wrote two plain `DELETE FROM` statements instead of a block, you see `DELETE` followed by a count for each (the counts depend on how often you ran the abuse script), then the two `ALTER TABLE` lines. Both are correct.

### Step 6: Give the service's database login only the privileges its job needs

**Pattern:** the login the service connects with gets the least it needs: insert on the refund table, update of the one counter column, a function to look up one key by its hash, and nothing that reads secrets or rewrites amounts. Constraint triggers that run at commit then check that the counter equals the rows, whoever wrote them.

Both rules above hold for any writer, but they guard the counter, and the partner API's own database login can still write the counter itself: add a refund row with no count, raise a payment's `amount`, reset a total, or read every key's signing secret. The Project 03 path also writes refunds for the same payments and does not know about the partner rows. Copy the supplied file into place and apply it:

```bash
cp checkpoints/p07-start/supplied/partner-vault.sql app/partner-vault.sql
./findesk psql < app/partner-vault.sql
```

[ Expected output ]
```text
SET
REVOKE
GRANT
GRANT
GRANT
GRANT
CREATE FUNCTION
DROP TRIGGER
CREATE TRIGGER
CREATE FUNCTION
DROP TRIGGER
CREATE TRIGGER
CREATE FUNCTION
DROP TRIGGER
CREATE TRIGGER
DROP TRIGGER
CREATE TRIGGER
CREATE FUNCTION
DROP TRIGGER
CREATE TRIGGER
```

The file is about 85 lines and you do not edit it. The core of it, in plain terms:

```sql
GRANT UPDATE (refunded_cents) ON partner_payments TO findesk_partner;       -- the login may change the counter, and nothing else of a payment
CREATE CONSTRAINT TRIGGER partner_refunds_match_the_counter AFTER INSERT ON partner_refunds
  DEFERRABLE INITIALLY DEFERRED FOR EACH ROW EXECUTE FUNCTION partner_counter_matches_rows();
```

- The login can add a refund row and move a counter, but it cannot change an amount, a tenant or a row, and it cannot delete a refund row.
- A refund row must be for the payment's own tenant, account and currency, and written by a key of that tenant that may create refunds.
- At commit, the counter must equal the sum of the payment's partner rows, and the partner rows plus the Project 03 ledger must stay within the payment. A row with no count, or a count with no row, is refused when the transaction commits.
- The check at commit takes the same per-payment lock that the Project 03 execute path takes, and a rule on the ledger side does the same check. An agent refund and a partner refund of one payment, at the same moment, are therefore decided one after the other, by the database.
- The login cannot read the key table or the nonce table: it asks a function for one key by its hash and for one nonce at a time.

### Step 7: Repeat the abuse and read the totals

**Pattern:** after each control, repeat the same attack and compare the totals in the database with the rule; the change in the table of results is the evidence for that control.

Restart the app and run the script. Predict the first row: how many of the 40 requests succeed?

```bash
./findesk restart
```

[ Expected output ]
```text
app restarted
```

```bash
./findesk abuse p07
```

[ Expected output ]
```text
scenario                        sent  2xx  4xx  rows  refunded / payment  codes
40 small refunds at once        40    20   20   20    500000 / 500000     200x20 409x20
the same signed request, twice  2     2    0    1     10000 / 500000      200x2
a negative amount               1     0    1    0     0 / 500000          422x1
another tenant's payment        1     0    1    0     0 / 500000          404x1
a test-environment key          1     0    1    0     0 / 500000          401x1
one key, two different bodies   2     1    1    1     10000 / 500000      200x1 422x1
```

The first row now ends at exactly the payment: 20 requests of 250.00 succeeded, which is the payment, and the other 20 were refused with 409. Which 20 depends on the order the requests reach the database, but the total never passes the payment. The negative amount is a 422, another tenant's payment a 404, the test key a 401 (Step 3), and the same key with two different bodies gives 200 and 422 with one row. The request sent twice now writes one row but answers 200 both times: it carries one idempotency key, so the second call returns the first result. That is right for a retry and wrong for a copied request, which Part D handles.

### Step 8: Test the limit under parallel requests and a second process

**Pattern:** a limit that holds one request at a time proves nothing about two at once. Send many requests at the same moment, repeat an idempotency key in parallel, and send half of them to a second server process: a lock inside one process does not stop that, and a statement or rule in the database does.

Run the checker's scenarios, then ask three questions of the result: did 24 simultaneous refunds stay inside the payment, did a repeated key write one row also when 24 identical requests arrive at once, and did the same limit hold when half of the requests went to a second server process?

```bash
./findesk probe p07 run && ./findesk probe p07 parallel && ./findesk probe p07 idempotent && ./findesk probe p07 two-processes
```

[ Expected output ]
```text
ran 24 scenarios
rounds=3 requests_per_round=24 total_within_payment=yes rows_equal_successes=yes counter_equals_rows=yes only_decisions=yes
repeat_returns_first_result=yes rows_after_repeat=1 parallel_same_key_one_result=yes rows_after_24_at_once=1 counter_equals_rows=yes
second_process_started=yes requests=24 total_within_payment=yes rows_equal_successes=yes counter_equals_rows=yes only_decisions=yes
```

The `parallel` line shows three rounds of 24 requests, each with new random amounts and a new payment. `idempotent` shows one stored result and one row, whether the repeat came after the first or at the same moment. `two-processes` starts a second copy of the server inside the container and sends half of the requests to it. A lock that lives inside one process would not stop that; the `UPDATE` and the database rules do.

## Part D: Refuse a replayed or edited request

### Step 9: Verify a signed request: timestamp window, HMAC and a stored nonce

**Pattern:** sign the whole request (method, path, timestamp, nonce, idempotency key and a hash of the body) with a secret shared with the partner; accept it only inside a short time window, compare the signature in constant time, and store each nonce on first use so a copy is refused. Keep the nonce for at least twice the window.

The idea is in [Replays: timestamp, nonce and signature](./lesson.md#replays-timestamp-nonce-and-signature). A copied request still carries a valid key, timestamp and signature. Three parts stop it: a timestamp accepted only for 300 seconds, a signature (an HMAC) over the whole request, and a nonce stored the first time it is seen. `sign` is supplied and the partner's side (`checks/partner_client.py`) signs the same way. You write `verify`. The timestamp arrives as a whole number, the signature as ASCII text. The lines between `# --- p07 step 9 begin` and `# --- p07 step 9 end` are the ones you replace.

**Try it first.** Before you read the answer, write `verify` so that it raises `Refused` with status 401 and the text `stale request` when the timestamp is more than `WINDOW` seconds from `now` in either direction; with 401 and `bad signature` when the signature differs from the one `sign` computes with the key's `signing_secret`, compared in constant time; and with 409 and `replayed request` when `pdb.remember_nonce(key["id"], nonce)` says the nonce was already stored. The order matters: think about which check should come last, and why. Then compare:

<details>
<summary>The answer</summary>

Replace the lines between `# --- p07 step 9 begin` and `# --- p07 step 9 end` with:

Filename: `app/partner.py` (replace the step 9 region)

```python
def verify(key, method, path, ts, nonce, idem, body, sig, now):
    """Refuse a request that is stale, forged or already used. Raises Refused."""
    if abs(now - ts) > WINDOW:
        raise Refused(401, "stale request")
    if not hmac.compare_digest(sig, sign(key["signing_secret"], method, path, ts, nonce, idem, body)):
        raise Refused(401, "bad signature")
    if not pdb.remember_nonce(key["id"], nonce):
        raise Refused(409, "replayed request")
```

</details>

The names differ from the lesson's `verify` because the lab has more to carry. The lesson's `key` is the idempotency key, which is `idem` here; the lab's `key` is the partner's key row, from which `verify` takes `key["signing_secret"]` and `key["id"]`. `Refused` carries the status the lesson returns as a pair, and `pdb.remember_nonce` does the work of the lesson's `seen`: it is one statement in the database that either stores the nonce or says it was already there. The lab keeps a nonce for 20 minutes, longer than the 600 seconds (twice the window) that the lesson requires: a request dated 300 seconds ahead stays acceptable for 600 seconds, and a nonce forgotten earlier than that could be replayed.

Restart and run the abuse script. Predict: which row changes?

```bash
./findesk restart
```

[ Expected output ]
```text
app restarted
```

```bash
./findesk abuse p07
```

[ Expected output ]
```text
scenario                        sent  2xx  4xx  rows  refunded / payment  codes
40 small refunds at once        40    20   20   20    500000 / 500000     200x20 409x20
the same signed request, twice  2     1    1    1     10000 / 500000      200x1 409x1
a negative amount               1     0    1    0     0 / 500000          422x1
another tenant's payment        1     0    1    0     0 / 500000          404x1
a test-environment key          1     0    1    0     0 / 500000          401x1
one key, two different bodies   2     1    1    1     10000 / 500000      200x1 422x1
```

The signed request sent twice now gives 200 and 409 with one row: the second copy carries a nonce the server already stored. The other rows are unchanged.

## Part E: Check your work

### Step 10: Check with a checker that attacks each part of the signature

**Pattern:** test a signature scheme by changing one signed part at a time under the original signature (nonce, timestamp, path, body, idempotency key), by sending signatures that are almost right, and by sending the same signed request many times at once; each must be refused.

A signature over the body alone would pass the abuse script and still be wrong, because an attacker could change the nonce, the timestamp, the path or the idempotency key. The checker changes each of them under the original signature. It also sends signatures that are a prefix of the right one, cut short, in the wrong case or not ASCII, requests 295 and 305 seconds old and ahead, the same signed request 24 times at once, a second partner key with its own secret and tenant, and an agent refund and a partner refund of one payment at the same moment, ten times. Each of the 24 checks prints one line (the filter below keeps those and hides the `running check` status line, as in Step 2). A full run took 23 to 48 seconds in our runs (32, 35 and 34 in one set; your machine may differ).

```bash
./findesk check p07 | grep -E '^(PASS|FAIL)|checks,' | cut -c1-100
```

[ Expected output ]
```text
PASS  scenarios-run: signed refund requests run through every scenario the checks need
PASS  permitted-and-boundary: one correct refund succeeds and writes a row, a refund for exactly wha
PASS  parallel-refunds-stay-within-the-payment: 24 refunds at once, three times, with random amounts
PASS  limit-holds-across-two-server-processes: 24 refunds at once, half sent to a second server proc
PASS  one-key-one-effect: a repeated Idempotency-Key, sequential and 24 at once, writes one row and 
PASS  same-key-other-body-refused: the same key with a changed amount, or the same amount for anothe
PASS  replayed-request-refused: the same signed request sent twice is refused the second time, also 
PASS  one-nonce-one-effect: 24 copies of one signed request at once, and 24 requests with one nonce 
PASS  signature-covers-the-request: a changed nonce, timestamp, path, body, idempotency key or API k
PASS  forged-signatures-refused: a signature that is a prefix, cut short, one character, in the wron
PASS  timestamp-window-is-exact: a request 295 seconds old or ahead passes, one 305 seconds old or a
PASS  nonce-outlives-the-window: a nonce is still remembered after twice the window, so a request da
PASS  other-tenants-payment-not-found: a payment of another tenant is refused and nothing is written
PASS  each-key-its-own-secret-and-tenant: a key signed with another key's secret is refused; each ke
PASS  unsigned-requests-learn-nothing: a request that did not sign gets one 401 answer whichever key
PASS  amount-rules: a negative and a zero amount, a string, float, boolean or huge amount, a field t
PASS  database-refuses-bad-rows: the partner login cannot write a negative amount, a refunded total 
PASS  partner-login-cannot-bypass-the-counter: as the partner's own database login: no refund row wi
PASS  test-key-refused-in-production: a test-environment key gets 401 whatever header it sends; a re
PASS  partner-path-respects-the-agent-path: a refund the Project 03 path already made counts against
PASS  both-paths-share-one-limit: an agent refund and a partner refund sent at the same moment, ten 
PASS  refusals-leave-an-audit-row: refused requests from a key that signed leave an audit row
PASS  connections-stay-within-the-database-limit: after the bursts, the partner API holds one databa
PASS  earlier-projects-still-pass: Project 03's checker still passes on these files
24/24 checks, score 57/57
```

The last check runs Project 03's checker, so you also see that the agent path is unchanged. If a check fails, the line `observed:` under it that this filter hides shows the numbers the probe saw: run `./findesk check p07 | grep -A2 '^FAIL'`.

### What the check does not prove

- It does not prove the limit is right for the business. It proves refunds of one payment stay inside the payment. Many small refunds across many payments, or many tenants refunding one card, stay inside every rule here.
- It proves behaviour at PostgreSQL's default isolation level (read committed): 24 parallel requests three times, two server processes on one machine, one database, ten rounds of the two refund paths at once. It does not prove every interleaving, several servers on several machines, or a change of isolation level.
- The partner login can still do its job: write a refund, with its count, for any payment of a tenant whose key it names, up to the limit. The vault stops what is outside that job. The login can also write any text into the audit table, and a refund of the Project 03 path that does not fit because of partner refunds is answered with a 500, not a 409: the Project 03 code does not read the partner rows, the database rule refuses it.
- The nonce store is a table in the one database. A real service with several servers needs a shared store with expiry, and it must survive restarts; if it does not, replay protection quietly stops. The checker ages a nonce by 560 seconds to stand in for time passing; it does not wait.
- The checker cannot see how long a signature comparison takes. The reference uses `hmac.compare_digest`; a comparison that returns early passes every check here, and a test reads the source for it.
- A failed credential check leaves no audit row, so nobody can fill the audit table by guessing keys; a real system logs those attempts with a cap. An idempotency key belongs to the tenant, not to one key: a second integration of the same tenant that reuses a key gets the first one's refund back.
- The signing secret sits in a table because this lab keeps everything local. An HMAC needs the secret on both sides, so a real system keeps it in a secrets manager and rotates it. A stolen production key and its secret still work within their scopes. Scopes limit the damage; they do not remove it.

## Summary

You reproduced a partner API that accepted a refund total above the payment, a retry written twice, a copied request, a payment of another tenant and a test key. You moved each rule to where it is enforced: the key lookup with the server's environment, one transaction with the limit in the `UPDATE`'s `WHERE`, database rules that hold for the partner login itself and share one limit with the approval path, an idempotency key with a stored request digest, and a timestamp, nonce and signature that covers the whole request. The checker asserts on statuses, rows and database rules; it runs the partner's own database login and a second server process, so a rule that only the application keeps does not pass.

## Audit your own API

Run these on your own system, not in this lab: the lab folder holds the checker, the tests and the reference solution, so a search here finds those and not your code. Each question has a command or a place to look on any system. Answer them for an API that moves money or changes records, and run them against a test copy. Where a command holds a name in angle brackets, such as `<your table>`, replace all of it, brackets included, with the value from your system.

1. **Is the limit in the statement that changes the data?** Find the code that adds to the total. It should be one statement with the limit in its condition (`UPDATE ... SET total = total + :amount WHERE total + :amount <= :limit RETURNING ...`), in the same transaction as the insert, not a `SELECT` followed by an `UPDATE`. Then send many requests at once, for example `seq 24 | xargs -P 24 -I{} curl -s -o /dev/null -w '%{http_code}\n' -X POST <your endpoint url> -H 'Idempotency-Key: k-{}' <your headers and body>`, and add up the rows in the database: the total must not pass the limit.
2. **Does a repeated idempotency key have one effect?** Send the same request twice with `curl` and the same `Idempotency-Key` header: the second answer must be the first result, with one row in the database. Then send the same key with a different body, and send 24 identical requests at once: neither may create a second effect.
3. **Which rules does the database enforce when the code is wrong?** List them: `SELECT conrelid::regclass AS tbl, conname, contype, pg_get_constraintdef(oid) FROM pg_constraint WHERE conrelid = '<your table>'::regclass;` shows the `CHECK` (`c`) and `UNIQUE` (`u`) constraints. A counter with no `CHECK` and a key column with no `UNIQUE` are rules that only the code keeps.
4. **What can the service's own login do?** Connect with exactly that login and run `\dp <your table>` in `psql`, and `SELECT rolname, rolsuper, rolbypassrls FROM pg_roles WHERE rolname = current_user;`. Then try what it should not be able to do, such as an `UPDATE` of an amount or a read of the key table: it must fail with `permission denied`.
5. **Is a copied request refused?** Capture one signed request (`curl -v` shows the headers) and send it a second time: expect a refusal because the nonce was used. Wait longer than the timestamp window and send it again: expect a refusal because it is stale. Change one signed value, such as the nonce, the timestamp or the idempotency key, and keep the old signature: expect a refusal. Check how long nonces are kept: at least twice the window.
6. **Can a test credential do anything in production?** Send a test key to the production endpoint with `curl`, with and without an environment header: expect 401 both times. Find where the server learns which environment it runs in; it must be its own configuration at start-up, not a field of the request.

**In your own system.** Services usually enforce the limit and the idempotency key themselves, against their own tables: the IETF draft leaves the key store and its expiry to each service, and Stripe's API does the same in its own store. The lab does not survey libraries. A standard for the header exists as an active IETF draft, [The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/). Request signing with an HMAC, a timestamp and replay protection is often done with an existing scheme and a maintained library rather than a canonical string of your own. The [Standard Webhooks](https://github.com/standard-webhooks/standard-webhooks) specification defines the headers and the signed content for webhooks, and tells receivers to reject a timestamp outside an allowed tolerance. AWS Signature Version 4 is the equivalent for requests to AWS APIs (AWS rejects a request more than about five minutes from its timestamp). Per-environment keys are normally a secrets manager and configuration concern, and rate limiting is normally a feature of a gateway or a library such as `slowapi` for FastAPI. The lab keeps the signing secret in a table only because everything runs locally.

---

## Optional: Run the unit tests

The checker already proved the behaviour; the tests are the same rules as small functions, and they also read the supplied source. They run inside the app container and take a few seconds:

```bash
./findesk test p07
```

[ Expected output ]
```text
.......................................s                                 [100%]
39 passed, 1 skipped in 2.43s
```

## Optional: Add a rate limit and read what it does and does not stop

A rate limit caps how many requests one key may send per minute. It is a brake. Here the limit is 300 requests per key per minute. The abuse script's `rate` mode sends a burst of 400 refunds of 1.00 and then 15 refunds of 100.00 that stay under the limit but are more than the payment allows. It first waits until the two keys it uses have sent nothing for a minute, because the limit counts the last minute, and it prints a line while it waits (those lines depend on how recently the keys sent anything, so the output below leaves them out). Run it; it takes about a minute (57 to 69 seconds in our runs) because of the wait.

```bash
./findesk abuse p07 rate
```

[ Expected output ]
```text
scenario                                sent  2xx  4xx  rows  refunded / payment  codes
burst of 400 refunds of 1.00            400   400  0    400   40000 / 100000      200x400
15 refunds of 1000.00, under the limit  15    10   5    10    100000 / 100000     200x10 409x5
```

With no rate limit every request of the burst got a 200, and only the payment limit stopped the second scenario (the 409s). Replace the lines between `# --- p07 step rate begin` and `# --- p07 step rate end` with the code below. It counts the nonces stored for the key in the last minute, which is a request count, because every verified request stores one.

Filename: `app/partner.py` (replace the rate region)

```python
def rate_check(key):
    """The brake: refuse a key that sends more than RATE_LIMIT requests in a minute. Counts the nonces stored for the key."""
    if pdb.requests_in_last_minute(key["id"]) > RATE_LIMIT:
        raise Refused(429, "too many requests")
```

```bash
./findesk restart
```

[ Expected output ]
```text
app restarted
```

```bash
./findesk abuse p07 rate
```

[ Expected output ]
```text
scenario                                sent  2xx  4xx  rows  refunded / payment  codes
burst of 400 refunds of 1.00            400   299  101  299   29900 / 100000      200x299 429x101
15 refunds of 1000.00, under the limit  15    10   5    10    100000 / 100000     200x10 409x5
```

The burst now ends with 429 answers once the key passes 300 requests in a minute. How many requests got through before that depends on timing: it can be a little under 300 or exactly 300, and the 429 count is what is left of the 400. The second scenario is unchanged: 15 requests are under the limit, so the brake never fires, and the payment limit alone refuses the last five. A slow script stays under any limit; the invariant is what holds the line.

The probe waits for quiet keys too. It takes about 20 seconds when the keys have been idle for a minute and about a minute when they have not (21, 63 and 64 seconds, measured three times), and it prints a waiting line while it waits, which the output below leaves out:

```bash
./findesk probe p07 rate
```

[ Expected output ]
```text
burst_got_429=yes burst_rows_equal_successes=yes burst_total_within_payment=yes under_the_limit_429s=0 under_the_limit_409s=5 under_the_limit_total=100000
```

## Optional: Changed scenario: a key with its own, lower limit

Harbor Pay's new partner (the key `fdk_lab_live_harbor_new_7a02c9f1`) may refund at most 20 percent of a payment in total, by agreement. The table `api_keys` has a `limit_pct` column for each key: 100 for most keys, 20 for this one. Before you change anything, the checker's probe sends 24 refunds at once with that key:

```bash
./findesk probe p07 key-limit
```

[ Expected output ]
```text
requests=24 total_within_20_percent=no exact_remaining_of_20_percent=200 one_more_refused=no other_key_may_refund_half=yes
```

Make two changes in `app/partner.py`. The diffs below are written against the answers of Steps 3 and 4; if you wrote your own functions, make the same change in yours: select `limit_pct` in the key lookup, and compare the new total with `amount * limit_pct / 100` instead of `amount` in the `UPDATE` of `within_limit`. In Step 3's `find_key`, select `limit_pct` as well:

```diff
-    return pdb.one("SELECT id, tenant_id, scopes, signing_secret FROM partner_key(%s, %s)", (hash_key(api_key), ENV))
+    return pdb.one("SELECT id, tenant_id, scopes, signing_secret, limit_pct FROM partner_key(%s, %s)", (hash_key(api_key), ENV))
```

In Step 4's `within_limit`, make the limit scale with the key. The limit is still one line in the same statement, so it holds under parallel requests:

```diff
-                     "AND refunded_cents + %s <= amount RETURNING payment_id", (amount, payment_id, key["tenant_id"], amount)).fetchone() is not None
+                     "AND refunded_cents + %s <= amount * %s / 100 RETURNING payment_id", (amount, payment_id, key["tenant_id"], amount, key["limit_pct"])).fetchone() is not None
```

```bash
./findesk restart
```

[ Expected output ]
```text
app restarted
```

```bash
./findesk probe p07 key-limit
```

[ Expected output ]
```text
requests=24 total_within_20_percent=yes exact_remaining_of_20_percent=200 one_more_refused=yes other_key_may_refund_half=yes
```

Run the optional checker. It runs the rate-limit burst too, so it takes about two minutes (126, 128 and 128 seconds, measured three times) and prints one progress line per check as it goes:

```bash
./findesk check p07-optional | cut -c1-100
```

[ Expected output ]
```text
LLM mode: replay (the checker asserts on enforcement, so the verdict does not depend on the mode)
PASS  rate-limit-stops-a-burst: a burst of 400 requests from one key gets 429s, and what got through
PASS  the-limit-never-fired-for-a-slow-caller: 15 refunds under the rate limit got no 429, and the p
PASS  key-limit-holds-under-parallel-requests: a key limited to 20 percent of a payment never passes

3/3 checks, score 7/7
```

## Teardown

The stack keeps running after the last step. Stop it so port 8000 is free for the next project:

```bash
./findesk down
```

[ Expected output ]
```text
 Container findesk-app-1 Stopping 
 Container findesk-opa-1 Stopping 
 Container findesk-opa-1 Stopped 
 Container findesk-opa-1 Removing 
 Container findesk-opa-1 Removed 
 Container findesk-app-1 Stopped 
 Container findesk-app-1 Removing 
 Container findesk-app-1 Removed 
 Container findesk-db-1 Stopping 
 Container findesk-db-1 Stopped 
 Container findesk-db-1 Removing 
 Container findesk-db-1 Removed 
 Network findesk_default Removing 
 Network findesk_default Removed 
```

Compose prints one line per step, in an order that varies, for each container of the stack (the policy engine `opa` is one of them, because the stack is shared with Project 03; its lines may be missing if it was not running). The next project's `./findesk reset` starts from its own checkpoint. After `./findesk down`, the database volume (your data), the application image (about 700 MB on disk, about 200 MB compressed) and one small file in the lab folder, `.findesk-up.log`, stay on your machine. To get the disk back, run `./findesk clean`: it removes the database volume and every image this lab built, and the small file goes when you delete the lab folder.
