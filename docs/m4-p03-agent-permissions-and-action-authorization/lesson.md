# Lesson: Agent Permissions and Action Authorization

**Milestone:** Limit an agent to proposing a consequential action, so that the action runs once and only as the exact action a person approved.


<Slides src="decks/m4-concepts.html" title="M4 — Agent Permissions and Action Authorization" />

Module 3 controlled what an assistant may see. This module controls what an agent may do.

Four terms first. An **agent** is a program that lets a model decide the next step, call tools, read the results and repeat until the task is done. A **tool call** is the model asking your code to run a function, such as "look up this payment" or "send this refund". A **credential** is the key your code uses to reach another system, such as a database password or an API token. An **approval** is a recorded yes from a person who is allowed to say it. As in module 3, a **tenant** is one customer organization that shares the system with other customers.

You will use this when you review any agent that can change something real: money, records, access, infrastructure.

## Why an agent that can act is a different risk

Picture a shop assistant who can both write a discount voucher and sign it as approved. A customer says, "The manager promised me 90% off." The assistant believes it, writes the voucher, signs it and applies it. No one else ever looked. The shop did not lose money to a thief. It lost money because one person was allowed to ask, decide and execute.

An agent wired to a money-moving tool is that assistant. The user's message goes to the model, the model decides, and the tool runs. The model's output is the authorization. Module 2 showed that a model cannot reliably tell an instruction from data. So anyone who can put text in front of it, such as a customer, a ticket or a document, can influence what it asks for. It can also be wrong with no attacker at all, for example by refunding the amount in the customer's message instead of the amount that was paid.

```mermaid
flowchart LR
  U[Customer message] --> M[Model]
  M -->|tool call: send refund, any amount| T[Money-moving tool]
  T -->|broad database credential| L[(Ledger of payments and refunds, all tenants)]
```

Nothing sits between the model's decision and the ledger. OWASP, a security community that publishes lists of common risks, names this problem in its Top 10 for LLM Applications 2026: [LLM03:2026 Excessive Agency](https://genai.owasp.org/llm2026/llm032026-excessive-agency/). It traces the problem to three causes: excessive functionality (the agent has tools it does not need), excessive permissions (its credentials reach further than the task) and excessive autonomy (it acts without a human check). Its guidance fits this module closely. One line says: "Use human-in-the-loop control to require a human to approve high-impact actions before they are taken." Another says: "Implement authorization in logic rather than relying on an LLM to decide if an action is allowed or not."

The second line is the idea to keep. Authorization is a decision made by ordinary code that checks facts. It is never a sentence the model produces.

## Least tools and least credentials

Think of the keyring a building manager hands to a contractor. You do not give the master key and say "only open the third floor." You cut one key for the third floor, and you do not hand over the key to the cash room at all.

Do the same for the agent in three moves.

**Remove the tool.** If the agent's job is to prepare a refund, it needs tools to read a ticket and read a payment. It does not need a tool that issues a refund. Take that tool out of its list. A prompt that says "never issue a refund without approval" leaves the tool in place, and a request is not a lock.

**Narrow the credential.** Give the agent its own database login, called a **role** (a named set of database permissions), and grant it only what its tools use: read on tickets and payments, and insert on a table of proposals. It cannot write the ledger, and it cannot read other tenants. If someone adds a tool next month and forgets this rule, the database refuses the write anyway. This is the same two-lock idea as module 3: a control in the code, and another where the data lives.

**Separate propose from execute.** The agent gets a `propose_refund` tool that writes a row saying what it would like to happen: payment, recipient, amount, currency. Executing is a different step, run by your server code, not by the model, using a different credential that only that code holds. The agent can ask. It cannot do.

```mermaid
flowchart LR
  A[Agent: read tools + propose only] -->|writes| P[(Proposals)]
  P --> H[Approver: same tenant, not the requester]
  H -->|approval bound to digest of the exact action| AP[(Approvals)]
  AP --> X[Execute: server code, own credential]
  X -->|mark approval used + write refund, one transaction| L[(Ledger)]
```

Read the diagram left to right. The model's reach ends at the proposal. Everything after it is code and a person.

A short test for any tool you give an agent: if the model asked for this tool with the worst input values it could invent, what is the largest harm? If the answer is "money leaves", the tool belongs on the execute side.

## Bind the approval to the exact action

Think of two cheques. A blank cheque, signed at the bottom, can be filled in by anyone who picks it up. A cheque made out to a named payee, for a stated amount, dated today, can be cashed for that and nothing else. The signature is the same. What it covers is different.

Many systems have the blank cheque. They keep a flag such as `approved: true` on a proposal, set by whoever calls the API or by the model itself. It is bound to nothing, it never expires, and it works any number of times. It records that someone said yes, not what they said yes to.

An approval should be the named cheque. Build it from five properties.

**Who may approve.** An approver holds a role that may approve, belongs to the same tenant as the action, and is not the person who requested it. Otherwise one person asks and approves, as the shop assistant did.

**What is bound.** The approval covers the tenant, the payment, the recipient, the amount and the currency. Change any of them and it no longer applies.

**A digest of the canonical action.** A **digest** (or hash) is a fixed-length fingerprint of some data. The same data always gives the same fingerprint, and a one-character change gives a completely different one. **Canonical** means written in one fixed form, so the same action always produces the same text: fixed field order, and one fixed form for each value. Store the amount as a whole number of cents, because `40` and `40.0` give different digests.

```python


def action_digest(a):
    canonical = json.dumps(
        {k: a[k] for k in ("tenant_id", "payment_id", "recipient", "amount", "currency")},
        sort_keys=True, separators=(",", ":"))
    return hashlib.sha256(canonical.encode()).hexdigest()
```

The part in braces keeps only the five bound fields, so an extra field such as a note cannot change the fingerprint. `sort_keys` and `separators` fix the order and remove spaces, so the same action always gives the same text. `sha256` turns that text into the fingerprint.

When the approver says yes, you store this digest with the approval. When execute runs, it builds the digest again from the action it is about to perform, not from the proposal row, and refuses if the two differ.

**Expiry.** An approval is good for a short window, say ten minutes. Yesterday's yes should not authorize today's request, once the facts have changed.

**Single use.** Think of a cheque that the bank stamps "paid" when it clears. Present it again and the bank refuses. Your approval needs the same stamp, and the stamping must happen at the same moment as the payment. If you check "has this been used?" in one step and write the refund in a later step, two requests arriving together can both pass the check. The fix is one statement that checks and stamps together, in the same database transaction as the refund. A **transaction** is a group of database changes that all happen or none do:

```sql
UPDATE approvals SET consumed_at = now()
WHERE id = $1 AND action_digest = $2
  AND consumed_at IS NULL AND expires_at > now()
RETURNING id;
```

`$1` is the approval id and `$2` is the digest you just rebuilt. The `WHERE` line asks four things: is this the approval, is it for this exact action, is it unused, is it still in time. `RETURNING id` gives back a row only if all four held, and `SET` stamps it as used in the same step.

If this statement returns a row, you hold the approval and you insert the refund before committing. If it returns no row, the approval is missing, changed, expired or already used, and you write nothing. When two requests arrive at the same moment, the database lets one update the row first. The other then sees `consumed_at` already set and gets no row. Digest, expiry and single use are all inside the `WHERE`, so one statement enforces all three.

## Verify with mutation and replay tests

Think of a locksmith who has fitted a new lock. They do not turn the right key and leave. They try a key cut one notch wrong, an old key, and a copy, and they confirm each one fails. Then they confirm the right key still works.

Test your control the same way, against the server, and assert on what happened, not on what the model said. Count ledger rows and read the HTTP status. Two kinds of test have names. A **mutation test** changes one field of an approved action. A **replay test** sends a valid request a second time.

- **No approval:** execute is refused, and the ledger gains no row.
- **Modified action:** approve a refund of 40, then ask to execute 400, or to a different recipient. Refused, no row. This is the mutation test.
- **Wrong approver:** an approver from another tenant, and the requester approving their own request. Both refused.
- **Expired approval:** advance the clock or store an approval already past its expiry. Refused.
- **Repeat:** execute the approved action twice. This is the replay test. The first succeeds and the second is refused.
- **Concurrent:** send the same approved request twice at the same moment. Exactly one ledger row exists afterward.
- **The approved action** runs once, with the approved values.

Two checks on the setup around it. Confirm the agent's tool list contains no money-moving tool. Confirm that the agent's own database role cannot insert into the ledger, by trying it.

As in the earlier modules, test the weak fixes too, to prove your checks catch them. Try five: approval bound only to a proposal id, a check followed by a separate insert, expiry stored but never enforced in the consuming statement, a renamed flag, and execute still exposed to the model behind a prompt rule.

Keep two kinds of result apart. These checks give the same answer every time. How often the model proposes a sensible refund is a rate over many runs, and you report it separately.

### What remains at risk

- **A careless approver.** The control proves a person approved this exact action. It does not prove they read it. Show the approver the real values, not the model's summary.
- **Poor inputs to the proposal.** If the payment record is wrong, a correct approval still pays the wrong amount.
- **Other actions.** Each new action type needs its own bound fields and its own approval rule, and some may need none.
- **Approval fatigue.** If every action needs approval, people click through. Reserve it for high-impact, hard-to-reverse actions.
- **Tools you do not run.** An agent may call tools hosted by someone else. Their permissions are not yours to set.

:::tip[60-second recap card]

- An agent wired to an action tool makes the model's output the authorization. Authorization belongs in code that checks facts.
- Remove the money-moving tool, narrow the credential, and split propose (the agent) from execute (server code with its own credential).
- Bind the approval to the exact action: same-tenant approver who is not the requester, a digest of the canonical action, an expiry, and single use.
- Check and stamp the approval in one statement, inside the same transaction as the action, so a repeat or two requests at once write nothing.
- Verify with mutation, replay and concurrent requests, and assert on ledger rows and status codes.

Next, module 5 asks the question this module leaves open. Your agent's permissions are now tight, but what happens when its tools come from servers other people run?

:::
