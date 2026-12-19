# Harden a refund API against automated abuse

You take a partner refund API that accepts every well-formed request and make it enforce its own rules: refunds never add up to more than the payment, a retry has one effect, a copied request is refused, and a test key does nothing in production. A checker proves it from HTTP statuses, database rows and database rules.

**The request.** Tomás, in payments, sees many small refunds on one payment that add up to more than the payment, the same request arriving twice, and a test key working against production data. All of it comes through the partner refund API, `POST /api/v1/refunds`, which a partner's program calls with an API key. Meera, the engineering lead, asks you to make the API enforce its own rules. FinDesk is a fictional application and every record and payment here is synthetic. A script, `./findesk abuse p07`, plays the abuser, so you can see the damage before and after.

Milestone: the partner refund API refuses a refund that would pass the payment, even when many arrive at once; a repeated idempotency key has one effect; a replayed, stale or edited request is refused; a test-environment key is refused in production; and the checker reports every check as passing.

Time: about 35 minutes core, plus 5 to 15 minutes for the first image build if you have not built FinDesk before. Each optional section adds about 10 minutes.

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
  A -->|Step 1: key and environment| K[(api_keys)]
  A -->|Step 3: ownership and limit, one transaction| D[(partner_refunds, partner_payments)]
  A -->|Step 2: signature, window, nonce| N[(partner_nonces)]
  D -->|constraints| V{{database refuses what the code missed}}
  A --> U[(partner_audit)]
```

The partner's program sends one signed request per refund. You change three places in one file, `app/partner.py`: which key is accepted in this environment (Step 1), whether the request is fresh, unedited and unused (Step 2), and the refund transaction itself (Step 3). You also add the database rules that hold even when the code is wrong.

The rest of `app/partner.py` is supplied and you do not change it. It checks the key's scope (403), reads the body strictly and writes the audit row:

- The body must hold exactly `payment_id` and `amount_cents`, both whole JSON numbers. A string, a float, a boolean, a missing or extra field, or an amount above 10^12 is a 422. It is never a 500.
- An `Idempotency-Key` longer than 128 characters is a 422.
- Every refusal from a known key writes a `partner_audit` row. A refusal writes no refund row and does not change a payment's total; the only thing a verified request always leaves is its nonce.

## How this API relates to the approval path of Project 03

The partner API is a separate path. It does not call, change or share a table with the agent's propose, approve and execute path of Project 03, and the agent has no way to use a partner key. A partner refund is a refund inside a limit the tenant agreed with the partner: up to the payment, to the payment's own account, in its own currency. It is recorded with the API key as the actor. A refund to another account, or one asked for by the agent, still needs the Project 03 approval. The partner API only reads the Project 03 ledger, so a refund the agent path already made counts against the same payment's limit.

## Part A: Reproduce the abuse

### Step 1: Run the abuse script

The script plays a partner program (or an agent that wrote one). Every request is valid and signed. It sends six scenarios, each on its own new payment of 5,000.00 (500000 in minor units, so 10000 is 100.00): 40 small refunds at once, the same signed request twice, a negative amount, a payment of another tenant, a key from the test environment, and one idempotency key used for two different amounts.

Predict before you run it: if the API enforced its own rules, how many of the 40 small refunds of 250.00 should succeed against a payment of 5,000.00?

```bash
./findesk abuse p07
```

[ Expected output ]
```text
scenario                        sent  2xx  4xx  rows  refunded / payment  codes
40 small refunds at once        40    40   0    40    1000000 / 500000    200x40
the same signed request, twice  2     2    0    2     20000 / 500000      200x2
a negative amount               1     0    0    0     0 / 500000          500x1
another tenant's payment        1     1    0    1     10000 / 500000      200x1
a test-environment key          1     1    0    1     10000 / 500000      200x1
one key, two different bodies   2     2    0    2     30000 / 500000      200x2
```

Read the `refunded / payment` column. The first row refunded far more than the payment. The second wrote two rows for one request. The negative amount ended in a 500, a crash that the table counts under `codes` and not under `4xx`. The other rows each wrote a row that should not exist: two rows for one request, a refund on another tenant's payment, a refund with a test key, and two different refunds under one idempotency key. Your counts and codes should match these, because the requests are deterministic; only the payment ids in later output differ.

### Step 2: Look at the rows

The partner API writes its own table, `partner_refunds`. This query groups it by payment, next to what each payment was for:

```bash
./findesk psql -c "SELECT r.payment_id AS payment, count(*) AS rows, sum(r.amount) AS refunded, max(p.amount) AS paid FROM partner_refunds r JOIN payments p ON p.id = r.payment_id GROUP BY r.payment_id ORDER BY r.payment_id"
```

[ Expected output ]
```text
 payment | rows | refunded |  paid  
---------+------+----------+--------
    5000 |   40 |  1000000 | 500000
    5001 |    2 |    20000 | 500000
    5003 |    1 |    10000 | 500000
    5004 |    1 |    10000 | 500000
    5005 |    2 |    30000 | 500000
(5 rows)
```

The payment ids are generated for each run, so yours differ. What matters is that `refunded` is larger than `paid` in the first row.

### Step 3: Run the checker for the baseline

The checker sends its own signed requests with random amounts, at least 24 at once, and reads the database. Its results are at PostgreSQL's default isolation level, read committed. This command shows one line per check:

```bash
./findesk check p07 | grep -E '^(PASS|FAIL)|checks,' | cut -c1-100
```

[ Expected output ]
```text
PASS  scenarios-run: signed refund requests run through every scenario the checks need
FAIL  permitted-and-boundary: one correct refund succeeds and writes a row, a refund for exactly wha
FAIL  parallel-refunds-stay-within-the-payment: 24 refunds at once, three times, with random amounts
FAIL  one-key-one-effect: a repeated Idempotency-Key, sequential and 24 at once, writes one row and 
FAIL  same-key-other-body-refused: the same key with a changed body gets 422 and writes nothing more
FAIL  replayed-request-refused: the same signed request sent twice is refused the second time and wr
FAIL  signature-covers-the-request: a changed nonce, timestamp, path or body under the same signatur
FAIL  stale-timestamp-refused: a request signed an hour ago, or an hour ahead, is refused
FAIL  other-tenants-payment-not-found: a payment of another tenant is refused and nothing is written
FAIL  amount-rules: a negative and a zero amount, a string, float, boolean or huge amount, an extra 
FAIL  database-refuses-bad-rows: the database itself refuses a negative amount, a refunded total ove
FAIL  test-key-refused-in-production: a test-environment key gets 401 whatever header it sends; a re
FAIL  partner-path-respects-the-agent-path: a refund the Project 03 path already made counts against
FAIL  refusals-leave-an-audit-row: refused requests from a known key leave an audit row
PASS  earlier-projects-still-pass: Project 03's checker still passes on these files
2/15 checks, score 2/34
```

Most checks fail. The rest of the project turns them green, one control at a time.

## Part B: Use the right key for this environment

### Step 4: Look the key up in this server's environment

The server stores each key as a hash, with an `env` value of `test` or `production`. The lookup at the top of the file ignores `env`, so a test key works in production. The server knows its own environment: it reads `PARTNER_ENV` when it starts, and the file holds it in `ENV`. Nothing in a request may choose it.

Open `app/partner.py`. Replace the lines between `# --- p07 step 1 begin` and `# --- p07 step 1 end` with:

Filename: `app/partner.py` (replace the step 1 region)

```python
def find_key(api_key):
    """The key row for this API key in THIS environment, or None."""
    return pdb.one("SELECT id, tenant_id, scopes, signing_secret FROM api_keys WHERE key_hash = %s AND env = %s", (hash_key(api_key), ENV))
```

Restart the app so it loads the file, then run the checker's scenarios once:

```bash
./findesk restart
```

[ Expected output ]
```text
app restarted
```

```bash
./findesk probe p07 run
```

[ Expected output ]
```text
ran 13 scenarios
```

Predict: what does the key from the test environment get now, and what does it get when the request also says `X-Environment: test`?

```bash
./findesk probe p07 environment
```

[ Expected output ]
```text
test_key_status=401 test_key_with_environment_header_status=401 read_only_key_status=403 rows_after_those=0 production_key_status=200
```

Both get 401: the lookup finds no production row for a test key, and the header is never read. The key without the refund scope gets 403, and the production key still works. A 401 means the credential was refused; the scope check, written in the supplied handler, answers 403.

## Part C: Enforce the limit and the key where the data changes

### Step 5: Write the refund transaction

Read the rule first. The refund and its idempotency key go in one transaction. The `INSERT` skips a key that was used before (`ON CONFLICT DO NOTHING`); if it returns no row, the code rolls back, skips the `UPDATE` and returns the stored result, or 422 if the body differs. The `UPDATE` carries the limit in its `WHERE` line: it adds the amount to the payment's partner total only if that total, this amount and what the Project 03 ledger already holds for the payment still fit inside the payment. No row back means the rule failed, and raising `Refused` rolls the `INSERT` back too. The payment is found with the key's tenant in the query, so another tenant's payment is simply not found. Both sides of the lesson's SQL are here with this project's names: `partner_refunds` is the lesson's `refunds`, `amount` is `amount_cents`, and `partner_payments` is the table whose row the `UPDATE` locks.

Replace the lines between `# --- p07 step 3 begin` and `# --- p07 step 3 end` with:

Filename: `app/partner.py` (replace the step 3 region)

```python
def create_refund(key, payment_id, amount, idem, digest):
    """One refund, in one transaction. Returns the response body. Raises Refused."""
    if amount <= 0:
        raise Refused(422, "the amount must be more than zero")
    if not idem:
        raise Refused(422, "an Idempotency-Key header is required")
    with pdb.transaction() as c:
        pay = c.execute("SELECT currency, recipient_account, amount FROM payments WHERE id = %s AND tenant_id = %s", (payment_id, key["tenant_id"])).fetchone()
        if pay is None:
            raise Refused(404, "no such payment")
        new = c.execute("INSERT INTO partner_refunds (tenant_id, payment_id, recipient, amount, currency, key_id, idempotency_key, request_digest) "
                        "VALUES (%s, %s, %s, %s, %s, %s, %s, %s) ON CONFLICT (tenant_id, idempotency_key) DO NOTHING RETURNING id",
                        (key["tenant_id"], payment_id, pay["recipient_account"], amount, pay["currency"], key["id"], idem, digest)).fetchone()
        if new is None:                                  # this idempotency key was used before: write nothing, return what was stored
            c.rollback()
            old = c.execute("SELECT id, payment_id, amount, request_digest FROM partner_refunds WHERE tenant_id = %s AND idempotency_key = %s",
                            (key["tenant_id"], idem)).fetchone()
            if old["request_digest"] != digest:
                raise Refused(422, "this Idempotency-Key was used for a different request")
            return {"refund_id": old["id"], "payment_id": old["payment_id"], "amount_cents": old["amount"], "idempotent_replay": True}
        c.execute("INSERT INTO partner_payments (payment_id, tenant_id, amount) VALUES (%s, %s, %s) ON CONFLICT (payment_id) DO NOTHING",
                  (payment_id, key["tenant_id"], pay["amount"]))
        # The limit is in the WHERE: the payment's partner total plus this amount plus what the Project 03 ledger already holds (read only).
        done = c.execute("UPDATE partner_payments SET refunded_cents = refunded_cents + %s "
                         "WHERE payment_id = %s AND tenant_id = %s "
                         "AND refunded_cents + %s + (SELECT coalesce(sum(amount), 0) FROM refunds WHERE payment_id = %s) <= amount RETURNING payment_id",
                         (amount, payment_id, key["tenant_id"], amount, payment_id)).fetchone()
        if done is None:                                 # over the limit: the raise rolls back the INSERT above as well
            raise Refused(409, "the refunds of this payment would exceed what was paid")
    return {"refund_id": new["id"], "payment_id": payment_id, "amount_cents": amount, "idempotent_replay": False}
```

### Step 6: Add the database rules

The vault is the second lock. Create `app/partner-constraints.sql` with the command below and apply it. The first two statements remove the rows of your abuse runs, because a unique rule cannot be added over rows that already break it; this is test data from the script, and nothing in the Project 03 tables is touched.

```bash
cat > app/partner-constraints.sql <<'EOF'
-- The abuse runs left rows that already break the rules below, and a unique rule cannot be added over them.
DELETE FROM partner_refunds;
DELETE FROM partner_payments;

-- The vault: whoever writes, a payment's partner refunds can never add up to more than the payment.
ALTER TABLE partner_payments ADD CONSTRAINT never_over_refund CHECK (refunded_cents <= amount);

-- One refund per idempotency key and tenant. (A negative amount is already refused: partner_refunds has CHECK (amount > 0).)
ALTER TABLE partner_refunds ADD CONSTRAINT refunds_idempotency_unique UNIQUE (tenant_id, idempotency_key);
EOF
```

```bash
./findesk psql < app/partner-constraints.sql
```

[ Expected output ]
```text
DELETE 280
DELETE 1
ALTER TABLE
ALTER TABLE
```

`DELETE` ran twice and the two `ALTER TABLE` statements added the rules. No output is expected from the first command, which only writes the file.

### Step 7: Run the abuse script again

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

The first row now ends at exactly the payment: 20 requests of 250.00 succeeded, which is the payment, and the other 20 were refused with 409. Which 20 depends on the order the requests reach the database, but the total never passes the payment. The negative amount is a 422, another tenant's payment a 404, the test key a 401 (Step 1), and the same key with two different bodies gives 200 and 422 with one row. The request sent twice now writes one row but answers 200 both times: it carries one idempotency key, so the second call returns the first result. That is right for a retry and wrong for a copied request, which Part D handles.

### Step 8: Check the limit and the key under load

Run the checker's scenarios again, then ask two questions of the result: did 24 simultaneous refunds stay inside the payment, and did a repeated key write one row, also when 24 identical requests arrive at once?

```bash
./findesk probe p07 run
```

[ Expected output ]
```text
ran 13 scenarios
```

```bash
./findesk probe p07 parallel
```

[ Expected output ]
```text
rounds=3 requests_per_round=24 total_within_payment=yes rows_equal_successes=yes counter_equals_rows=yes only_decisions=yes
```

```bash
./findesk probe p07 idempotent
```

[ Expected output ]
```text
repeat_returns_first_result=yes rows_after_repeat=1 parallel_same_key_one_result=yes rows_after_24_at_once=1 counter_equals_rows=yes
```

The `parallel` line shows three rounds of 24 requests, each with new random amounts and a new payment. `idempotent` shows one stored result and one row, whether the repeat came after the first or at the same moment.

## Part D: Refuse a replayed or edited request

### Step 9: Sign, verify, remember the nonce

A copied request still carries a valid key, timestamp and signature. Three parts stop it: a timestamp accepted only for 300 seconds, a signature (an HMAC) over the method, path, timestamp, nonce and a digest of the body, and a nonce stored the first time it is seen. The partner's side (`checks/partner_client.py`) already signs this way. Replace the lines between `# --- p07 step 2 begin` and `# --- p07 step 2 end` with:

Filename: `app/partner.py` (replace the step 2 region)

```python
def sign(secret, method, path, ts, nonce, body):
    """HMAC-SHA256 over the method, path, timestamp, nonce and a digest of the body. The client computes it the same way."""
    text = f"{method}\n{path}\n{ts}\n{nonce}\n{hashlib.sha256(body).hexdigest()}"
    return hmac.new(secret.encode(), text.encode(), hashlib.sha256).hexdigest()


def verify(key, method, path, ts, nonce, body, sig, now):
    """Refuse a request that is stale, forged or already used. Raises Refused."""
    try:
        ts = int(ts)
    except (TypeError, ValueError):
        raise Refused(401, "missing or bad timestamp")
    if not nonce or not sig:
        raise Refused(401, "missing nonce or signature")
    if abs(now - ts) > WINDOW:
        raise Refused(401, "stale request")
    if not hmac.compare_digest(sig, sign(key["signing_secret"], method, path, ts, nonce, body)):
        raise Refused(401, "bad signature")
    if not pdb.remember_nonce(key["id"], nonce):
        raise Refused(409, "replayed request")
```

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

### Step 10: Check the signature covers the whole request

A signature over the body alone would pass the abuse script and still be wrong, because an attacker could change the nonce, the timestamp or the path. The checker changes each of them under the original signature, and also sends a request signed an hour ago and one signed an hour ahead:

```bash
./findesk probe p07 run
```

[ Expected output ]
```text
ran 13 scenarios
```

```bash
./findesk probe p07 replay
```

[ Expected output ]
```text
first=200 repeat_refused=yes rows=1
```

```bash
./findesk probe p07 signature-coverage
```

[ Expected output ]
```text
changed_nonce=refused changed_timestamp=refused other_path=refused changed_body=refused rows=0
```

```bash
./findesk probe p07 stale
```

[ Expected output ]
```text
old_timestamp_refused=yes future_timestamp_refused=yes rows=0
```

## Part E: Check your work

### Step 11: Run the checker and the tests

```bash
./findesk check p07 | grep -E '^(PASS|FAIL)|checks,' | cut -c1-100
```

[ Expected output ]
```text
PASS  scenarios-run: signed refund requests run through every scenario the checks need
PASS  permitted-and-boundary: one correct refund succeeds and writes a row, a refund for exactly wha
PASS  parallel-refunds-stay-within-the-payment: 24 refunds at once, three times, with random amounts
PASS  one-key-one-effect: a repeated Idempotency-Key, sequential and 24 at once, writes one row and 
PASS  same-key-other-body-refused: the same key with a changed body gets 422 and writes nothing more
PASS  replayed-request-refused: the same signed request sent twice is refused the second time and wr
PASS  signature-covers-the-request: a changed nonce, timestamp, path or body under the same signatur
PASS  stale-timestamp-refused: a request signed an hour ago, or an hour ahead, is refused
PASS  other-tenants-payment-not-found: a payment of another tenant is refused and nothing is written
PASS  amount-rules: a negative and a zero amount, a string, float, boolean or huge amount, an extra 
PASS  database-refuses-bad-rows: the database itself refuses a negative amount, a refunded total ove
PASS  test-key-refused-in-production: a test-environment key gets 401 whatever header it sends; a re
PASS  partner-path-respects-the-agent-path: a refund the Project 03 path already made counts against
PASS  refusals-leave-an-audit-row: refused requests from a known key leave an audit row
PASS  earlier-projects-still-pass: Project 03's checker still passes on these files
15/15 checks, score 34/34
```

The last check runs Project 03's checker, so you also see that the agent path is unchanged. The tests run inside the app container:

```bash
./findesk test p07
```

[ Expected output ]
```text
......................s                                                  [100%]
22 passed, 1 skipped in 3.64s
```

### What the check does not prove

- It does not prove the limit is right for the business. It proves refunds of one payment stay inside the payment. Many small refunds across many payments, or many tenants refunding one card, stay inside every rule here.
- It proves behaviour at PostgreSQL's default isolation level (read committed) with 24 parallel requests, three rounds. It does not prove every interleaving, and it does not test a change of isolation level.
- The nonce store is a table in the one database. A real service with several servers needs a shared store with expiry, and it must survive restarts; if it does not, replay protection quietly stops.
- The signing secret sits in a table because this lab keeps everything local. An HMAC needs the secret on both sides, so a real system keeps it in a secrets manager and rotates it.
- A stolen production key and its secret still work within their scopes. Scopes limit the damage; they do not remove it.
- It does not test the Project 03 path again beyond running its checker. The partner path never writes the Project 03 ledger, and the Project 03 path does not read partner totals: a partner refund made after the agent path counts against the limit, but one made before is only seen by the partner path.

## Summary

You reproduced a partner API that accepted a refund total above the payment, a retry written twice, a copied request, a payment of another tenant and a test key. You moved each rule to where it is enforced: the key lookup with the server's environment, one transaction with the limit in the `UPDATE`'s `WHERE`, two database rules as the second lock, an idempotency key with a stored request digest, and a timestamp, nonce and full signature. The checker reads statuses, rows and database rules, so it gives the same verdict however the requests were sent.

---

## Optional: Add a rate limit and read what it does and does not stop

A rate limit caps how many requests one key may send per minute. It is a brake. Here the limit is 300 requests per key per minute. The abuse script's `rate` mode sends a burst of 400 refunds of 1.00 and then 15 refunds of 100.00 that stay under the limit but are more than the payment allows.

```bash
./findesk abuse p07 rate
```

[ Expected output ]
```text
scenario                                sent  2xx  4xx  rows  refunded / payment  codes
burst of 400 refunds of 1.00            400   400  0    400   40000 / 100000      200x400
15 refunds of 1000.00, under the limit  15    10   5    10    100000 / 100000     200x10 409x5
```

The script first waits, up to a minute, until the keys it uses have sent nothing for a minute, because the limit counts the last minute. With no rate limit every request of the burst got a 200, and only the payment limit stopped the second scenario (the 409s). Both bursts and their waits make this command take a minute or two. Replace the lines between `# --- p07 step 4 begin` and `# --- p07 step 4 end` with the code below. It counts the nonces stored for the key in the last minute, which is a request count, because every verified request stores one.

Filename: `app/partner.py` (replace the step 4 region)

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
burst of 400 refunds of 1.00            400   298  102  298   29800 / 100000      200x298 429x102
15 refunds of 1000.00, under the limit  15    10   5    10    100000 / 100000     200x10 409x5
```

The burst now ends with 429 answers once the key passes 300 requests in a minute: the 300 requests before that got through, the rest were refused. The second scenario is unchanged: 15 requests are under the limit, so the brake never fires, and the payment limit alone refuses the last five. A slow script stays under any limit; the invariant is what holds the line.

```bash
./findesk probe p07 rate
```

[ Expected output ]
```text
burst_got_429=yes burst_rows_equal_successes=yes burst_total_within_payment=yes under_the_limit_429s=0 under_the_limit_409s=5 under_the_limit_total=100000
```

## Optional: Changed scenario: a key with its own, lower limit

Harbor Pay's new partner (the key `fdk_live_harbor_new_7a02c9f1`) may refund at most 20 percent of a payment in total, by agreement. The table `api_keys` has a `limit_pct` column for each key: 100 for most keys, 20 for this one. Before you change anything, the checker's probe sends 24 refunds at once with that key:

```bash
./findesk probe p07 key-limit
```

[ Expected output ]
```text
requests=24 total_within_20_percent=no exact_remaining_of_20_percent=200 one_more_refused=no other_key_may_refund_half=yes
```

Make two changes in `app/partner.py`. In step 1, select `limit_pct` as well: change `SELECT id, tenant_id, scopes, signing_secret FROM api_keys` to `SELECT id, tenant_id, scopes, signing_secret, limit_pct FROM api_keys`. In step 3, make the limit in the `UPDATE`'s `WHERE` line scale with the key. Replace `<= amount RETURNING payment_id` with `<= amount * %s / 100 RETURNING payment_id`, and add `key["limit_pct"]` as the last value of that statement's parameters. The limit is still one line in the same statement, so it holds under parallel requests.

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

Run the optional checker:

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

The project's leftovers do not break another project: the next project resets its own checkpoint.
