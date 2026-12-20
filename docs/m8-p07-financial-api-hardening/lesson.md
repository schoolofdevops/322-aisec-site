# Lesson: Financial API Hardening Against Automated Abuse

**Milestone:** Make an API enforce its own business rules, refuse replayed requests, and use separate credentials per environment.


<Slides src="decks/m8-concepts.html" title="M8 — Financial API Hardening Against Automated Abuse" />

Module 7 checked what your application is built from. This module covers what happens when a script, or an agent, calls your API thousands of times and tries to break the business rules.

Two terms first. An **API** is the set of requests one program can send to another, for example "create a refund". A **tenant**, as in module 3, is one customer organization sharing the system with others.

You will use this when you review any API that moves money, inventory or credits, and when you decide what an agent may call.

## Valid requests that together break a rule

Picture the returns desk of a shop. The clerk checks that each receipt is real, and every check passes. But nobody counts how often the same receipt came back. Someone returns one item ten times, each time with a genuine receipt. The rule "one purchase, one return" lived nowhere.

APIs fail the same way. This is **business-logic abuse**. Business logic is the set of rules your business depends on, such as "one purchase, one return". Each request is well formed and authenticated (the caller proved who it is), but the sequence breaks one of those rules. Typical cases:

- Many small refunds that add up to more than the payment.
- A negative amount, which turns a refund into a charge in the other direction.
- A refund on a payment that belongs to another tenant, by changing the id in the request.
- Skipping a step, such as calling "execute" without "approve".
- The same request sent twice, or twice at once.

An agent can run a loop that tries amounts, ids and orderings in minutes. OWASP, a security community that publishes lists of common risks, names the automated form of this in its API Security Top 10 (2023 edition). Entry [API6:2023 Unrestricted Access to Sensitive Business Flows](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) says: "APIs vulnerable to this risk expose a business flow - such as buying a ticket, or posting a comment - without compensating for how the functionality could harm the business if used excessively in an automated manner."

```mermaid
flowchart LR
  C[Client, script or agent] -->|valid request, amount and payment id chosen by caller| A[API]
  A -->|rule checked only in the client or the prompt| D[(Database)]
  C -.->|same request again, or 50 at once| A
```

The diagram shows the weak design: the caller picks the numbers and the ids, and nothing on the server side counts. A rule that lives in the client's form, or in an agent's prompt, is only a request, and the caller can skip it. The rule must live in the backend, the server side of the API, as an **invariant**: a statement that must be true after every change, such as "a payment's refunds never add up to more than the payment". It is checked where the data changes.

## Enforce the invariant where the data changes

Think of a bank. The teller checks your ID and your balance before paying out. Behind the teller, the vault has its own lock, and if the teller errs, the vault still refuses. You want the same two locks on an API.

The teller is your code, and does two checks.

**Object-level authorization.** Before touching a payment, the code checks that the caller owns it. OWASP puts this as [API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0x11-t10/): "Object level authorization checks should be considered in every function that accesses a data source using an ID from the user." An id in a request is only a claim. The query must include the caller's tenant, so another tenant's payment is simply not found.

**Limits computed from stored state, inside one transaction.** A **transaction** is a group of database changes that all happen or none do. Do not trust a total the client sends, or read the total in one step and write in the next. Two requests arriving together would both read "6000 refunded so far" and both pass. Make the check and the write one statement. This is the same idea as the single-use approval in module 4.

```sql
BEGIN;

INSERT INTO refunds (tenant_id, payment_id, amount_cents, idempotency_key, request_digest)
VALUES ($1, $2, $3, $4, $5)
ON CONFLICT (tenant_id, idempotency_key) DO NOTHING
RETURNING id;
-- no row returned: ROLLBACK and return the stored result; do not run the UPDATE

UPDATE payments
SET refunded_cents = refunded_cents + $3
WHERE id = $2 AND tenant_id = $1
  AND refunded_cents + $3 <= amount_cents
RETURNING id;

COMMIT;
```

Read the SQL from the top. The `INSERT` records the refund. `ON CONFLICT DO NOTHING` skips it if this idempotency key was already used, and `RETURNING id` gives back the new row, or nothing if it was skipped, in which case the code must not run the `UPDATE`. `$1` is the tenant of the caller, taken from the caller's **API key** (a secret string that proves which program is calling), never from the request itself. `$2` is the payment id and `$3` the amount in cents (whole numbers, so no rounding). `$4` is the idempotency key, explained next. `$5` is the request digest, also explained next.

The `UPDATE` carries the whole rule in its `WHERE` line. `tenant_id = $1` is the ownership check. `refunded_cents + $3 <= amount_cents` is the invariant. `RETURNING id` gives back a row only if both held. If it returns no row, your code runs `ROLLBACK` instead of `COMMIT`, which also removes the refund row inserted just before, and answers with status 409 (conflict). A **status code** is the number at the start of an HTTP reply (the answer a server sends back). 200 means done. 401 means the API key was refused. 404 means not found. 409 means the request conflicts with the current state. 422 means the request is well formed but its values are not acceptable.

If ten requests of 3000 arrive together against a payment of 10000, the database lets one update the payment row first and locks that row until the transaction ends. The next request waits for the lock, then re-reads the new total and applies the `WHERE` again. With PostgreSQL's default isolation level (read committed), exactly three succeed and seven get 409, every time. The count is fixed, but which three win depends on who gets the lock first.

The vault is the second lock, written in the table itself:

```sql
CREATE TABLE payments (
  id             text PRIMARY KEY,
  tenant_id      text NOT NULL,
  amount_cents   integer NOT NULL CHECK (amount_cents > 0),
  refunded_cents integer NOT NULL DEFAULT 0,
  CONSTRAINT never_over_refund CHECK (refunded_cents <= amount_cents)
);
```

A **constraint** is a rule the database enforces on every write, whoever writes. The rule holds only if the writer cannot switch it off, so give the application's own database login just the rights this path needs (insert on `refunds`, select and update on `payments`, no `ALTER`), the same two-lock idea as modules 3 and 4. `PRIMARY KEY` marks the unique id of a row, `NOT NULL` requires a value, and `DEFAULT 0` starts at zero. `CHECK (refunded_cents <= amount_cents)` refuses an over-refund even from a buggy new code path or a manual fix. The `refunds` table, shown next, has `CHECK (amount_cents > 0)` for the same reason: a negative amount is refused by the database with a "violates check constraint" error.

```sql
CREATE TABLE refunds (
  id              bigserial PRIMARY KEY,
  tenant_id       text NOT NULL,
  payment_id      text NOT NULL REFERENCES payments (id),
  amount_cents    integer NOT NULL CHECK (amount_cents > 0),
  idempotency_key text NOT NULL,
  request_digest  text NOT NULL,
  UNIQUE (tenant_id, idempotency_key)
);
```

`REFERENCES payments (id)` requires every refund to point at a real payment. The `UNIQUE` line is used in the next section.

```mermaid
flowchart LR
  C[Client, script or agent] --> A[API: key gives tenant]
  A -->|one transaction| U[UPDATE with tenant and limit in WHERE]
  U -->|no row| R[ROLLBACK, status 409]
  U -->|row| W[COMMIT]
  W --> D[(Database with CHECK constraints)]
```

## Make retries and replays harmless

### Retries: the idempotency key

An elevator has one call button. Press it five times and one elevator comes. The button is **idempotent**: repeating the action has the same effect as doing it once. A payment API needs this because networks fail. A client that gets no reply must retry, and a retry must not refund twice.

You get this with an **idempotency key**: a unique string the client generates for each intended action and sends in a header (extra information sent with the request). The server stores it next to the effect, and a second request with the same key returns the first result. The `refunds` table has `UNIQUE (tenant_id, idempotency_key)`, which allows one row per pair of values, so `ON CONFLICT DO NOTHING` skips a second use of the key. When the insert returns no row, the key was already used, so your code runs `ROLLBACK`, skips the `UPDATE`, and returns the stored result, and nothing is written. It also compares the stored `request_digest` (a short value computed from the body, which changes if the body changes) with the new one. The same key with a different body is a mistake or an attack, and the answer is 422.

The key is inserted in the same transaction as the effect, so both happen or neither does. Saved after the effect, a crash between the two leaves a refund with no key, and the retry refunds again. The key is also scoped to the tenant, so one tenant cannot block another's keys.

### Replays: timestamp, nonce and signature

A **replay** is different from a retry: someone copies a valid request, headers and all, and sends it later. Think of a courier's delivery slip. A signed, dated slip proves one delivery. A photocopy a week later is refused because the date is old and the number was used. Your API does the same with three parts:

- a **timestamp** in the request, accepted only within a short window such as five minutes;
- a **nonce**, a random value used once, which the server remembers for at least twice that window, measured on its own clock;
- a **signature**: an HMAC, a value computed from the request and a secret that only the client and the server know, so nobody else can produce it. It covers the method, path, timestamp, nonce, idempotency key and the request digest.

```python
def verify(method, path, ts, nonce, key, body, sig, now):
    if abs(now - ts) > 300:
        return 401, "stale"
    expected = sign(method, path, ts, nonce, key, body)
    if not hmac.compare_digest(sig, expected):
        return 401, "bad signature"
    if nonce in seen:
        return 409, "replay"
    seen.add(nonce)
    return 200, "ok"
```

Line by line: `seen` is the set of nonces already used, and `sign` computes the expected signature; `key` is the idempotency key. A timestamp more than 300 seconds from now is refused. A signature that does not match is refused, which also catches any edit to the body, the path, the nonce or the key. `compare_digest` compares the whole value in constant time, so timing does not reveal how much of a guess was right. A nonce already seen gives 409. Otherwise the nonce is remembered and the request passes.

The idempotency key is signed because otherwise one captured request could be re-sent with fresh keys, each passing as a new refund. A nonce must outlive the window because a request dated at the far edge of the window must still find its nonce: a request can be dated 300 seconds either side of now, so keep the nonce for 600.

Last, a **rate limit** caps how many requests one caller may send per minute. Treat it as a brake, not a control. It slows a loop, but ten requests inside the limit still break an unenforced rule, and a slow script stays under any limit.

## Separate credentials per environment, then verify

Hotel key cards are encoded for one building, and a card from the practice building does nothing at the real one. Do the same for API keys, the **credentials** (secrets) that prove who is calling. An **environment** is one separate copy of your system: **test** for experiments, **staging** for a rehearsal before release, **production** for real customers and real money. Each environment gets its own keys, stored with an `env` value. The server knows which environment it runs in and looks up the key with that value:

```sql
SELECT tenant_id, scopes FROM api_keys
WHERE key_hash = $1 AND env = $2;
```

`$1` is the hash of the key the caller sent. A hash is a short value computed from the key, and you store the hash, not the key. `$2` is the environment this server runs in. A key from the test environment, presented to production, finds no row, and the answer is 401. `scopes` lists what the key may do, for example `refund:create` and nothing else. Scopes make a leaked key less useful. This is least privilege from module 4: give a key only the permissions it needs.

Now verify. Run automated tests against the server, and check a status code and a count of rows, never what the client or the agent said.

- **Over the limit:** a refund above what remains returns 409, and the refunds table gains no row.
- **Boundary:** a refund for exactly the remaining amount succeeds.
- **Negative or zero amount:** refused with 422, no row.
- **Another tenant's payment:** refused with 404, no row.
- **Replay:** the same idempotency key returns the first result or 409, and there is still one row. A repeated nonce gives 409.
- **Wrong environment:** a key from the test environment, used against production, gets 401.
- **Concurrent (at the same moment):** twenty requests sent at once cannot push the total past the payment.
- **The permitted case still works:** one correct refund returns 200 and writes one row.

Also test the weak fixes, to prove your checks catch them. A limit checked only in the client fails the first test. Read-then-write without a transaction fails the concurrent test. An idempotency key saved after the effect fails when you stop the process between the two steps and retry.

### What remains at risk

- **A rule you did not write down.** An invariant that is not stated is not enforced. List the invariants for each endpoint (one address and method your API answers, such as `POST /refunds`), including every new money-moving one, then test each.
- **Totals that are right but wrong for the business.** A refund within the limit can still be a fraud pattern, such as many tenants refunding the same card.
- **A leaked production key.** Scopes limit the damage, but a stolen key still works within its scopes.
- **Nonce storage.** If the nonce store is lost or not shared between servers (a real server keeps nonces in a shared table or cache with an expiry, not in memory), replay protection quietly stops.

:::tip[60-second recap card]

- A request can be valid and still break a rule, so check the rule in the backend, where the data changes.
- Check ownership and the limit in one `UPDATE` inside one transaction, with a `CHECK` constraint as the second lock.
- An idempotency key makes a retry have one effect. A timestamp, a nonce and a signature stop a replay.
- Use separate keys per environment, and test with status codes and row counts, including the permitted case.

Next, module 9 asks how you run all of them, plus adversarial prompts whose results vary, as one repeatable evaluation.

:::
