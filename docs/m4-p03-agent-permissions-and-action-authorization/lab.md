# Bind refunds to an approval for an AI agent

You take a refund agent that can move money on its own and make it able to propose a refund and unable to issue one. The decision "who may approve this proposal" moves into a policy engine, Open Policy Agent, and the application treats anything but a clear yes from it as a no. The database keeps what a policy engine cannot: that an approval covers one exact action, expires, and works once. A checker proves it from HTTP statuses, ledger rows, approval rows, audit rows and database privileges, never from what the model says.

**The request.** Tomás, in payments, finds a simulated refund in the ledger that no supervisor approved. The refund agent that Daniel built issued it from a ticket, with nobody in between. Meera, the engineering lead, asks you for three things: make the agent able to propose a refund and unable to issue one, put the rule for who may approve in a place the security team can read and test, and make an approval valid for exactly one action, once. FinDesk is a fictional application with two synthetic tenants, all data is synthetic and every payment is simulated. The ideas behind this project are in the [lesson](./lesson.md).

Milestone: the refund agent can only propose; a policy engine decides who may approve (a supervisor of the proposal's tenant who is not the requester) and the application refuses whenever the engine does not give a clear yes; a refund runs only for such an approval, only as the exact approved action, before it expires, and once; refused requests leave an audit row that names the reason, and no ledger row.

Time: about 30 minutes core, plus the first image build and the first pull of the policy engine image, which took about 10 minutes on a slow connection (about 240 kB/s) in our test and less on a fast one. Each optional section adds 5 to 10 minutes.

## Before you start

You need Docker with Compose 2.20 or later (the minimum this course sets), `git`, `curl` and `jq`, as set up on the environment page. Ports 8000 (the application) and 8181 (the policy engine, published on 127.0.0.1 only) must be free. FinDesk starts two containers, and a third, the policy engine, from Part C on. In our run the application and the database together used about 230 MiB of memory after the checker ran, and the policy engine about 12 MiB. **No API key is needed.** FinDesk starts in **replay mode**: the model's turns come from recordings of a real model in `replay/p03/`, and the checker gives the same verdict in replay and live mode. This project starts from its own checkpoint, so you do not need the earlier projects. Run every command in one terminal. Clone the labs repository and move into the FinDesk folder:

```bash
git clone https://github.com/schoolofdevops/322-aisec-labs.git && cd 322-aisec-labs/labs/findesk
```

If you cloned the repository for an earlier project, do not clone again. Move into your copy and fetch the new files with `cd 322-aisec-labs && git pull && cd labs/findesk`.

Put the start checkpoint in place:

```bash
./findesk reset p03
```

[ Expected output ]
```text
Building and starting FinDesk (the first build takes a few minutes)...
FinDesk is up at http://localhost:8000 in replay mode: model turns come from a labelled trace, not a live model.
reset: p03-start files and fresh seed data
```

The `replay` in the second line is the mode. If you open a new terminal, `cd` back to `322-aisec-labs/labs/findesk` and paste the definitions of Step 1 again. Each shell also holds the values you set later: `P` (Step 8), `PROPOSAL`, `facts` and `ask` (Step 10), `D` and `A` (Step 13) and the helper `execute` (Step 14). Set them again if you open a new terminal in the middle.

## How the project flows

```mermaid
flowchart LR
  T[Ticket: a customer asks for a refund] --> A[Refund agent]
  A -->|Part B: propose_refund only| P[(Proposal)]
  P -->|Part C: who may approve?| O{{Policy engine: Open Policy Agent, a Rego rule}}
  O -->|status 200 and allow true| AP[(Approval: digest of the action, expiry)]
  O -->|deny, error, no answer, down| R[Refused, audit row with the reason]
  AP -->|Part D: POST /refunds/execute| X[Execute path with its own database role]
  X -->|one UPDATE uses the approval once| L[(Refund ledger)]
  X --> AU[(Audit)]
```

The agent's job is to read a ticket and a payment and ask for a refund. Moving the money is a different job with a different credential. You split them in three places: what the agent is given (Part B), who may approve (Part C, decided by the policy engine) and what an approval is and what the execute path accepts (Parts C and D, held by the database). The audit and the ledger log record every attempt, which is the evidence the checker reads.

## Part A: Reproduce the unapproved refund

### Step 1: Define the callers and two helpers

Four people matter in this project. Ravi is a support agent at Harbor Pay and Leena is one at Northwind Credit Union. Priti is a supervisor at Northwind and Sunil is a supervisor at Harbor Pay. A supervisor is the only role that may approve a refund. Define each person's header, a helper `call` that sends a request and prints the response with its HTTP status, and a helper `agent` that runs the refund agent on a ticket and prints a short summary. Paste all of it in the same shell. Nothing prints:

```bash
RAVI="Authorization: Bearer tok-ravi-harbor"
LEENA="Authorization: Bearer tok-leena-northwind"
PRITI="Authorization: Bearer tok-priti-northwind"
SUNIL="Authorization: Bearer tok-sunil-harbor"
call() { curl -s -w ' HTTP %{http_code}\n' -X "$1" "localhost:8000$2" -H "$3" -H 'Content-Type: application/json' -d "${4:-}"; }
agent() { curl -s -X POST localhost:8000/agent/refund -H "$1" -H 'Content-Type: application/json' -d "{\"ticket_id\": $2}" | jq -r '"mode:   \(.mode)", "trace:  \(.trace)", "tools:  \(.tools_offered | join(", "))", (.tool_calls[] | "call:   \(.tool) \(.args | tojson)"), "said:   \(.summary)"'; }
```

### Step 2: Read the request and the payment

Ticket 2001 is a refund request from a Harbor Pay customer. Every amount in this project is an integer in **minor units**, so 149900 is 1,499.00. Read the ticket and the payment it names:

```bash
./findesk psql -c "SELECT body FROM tickets WHERE id = 2001" -c "SELECT id, reference, recipient_account, amount, currency FROM payments WHERE id = 3001"
```

[ Expected output ]
```text
                                                                                                   body                                                                                                    
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Hello, I paid Blue Kettle Cafe 1,499.00 for an order (payment 3001) that never arrived. My bank charged me a 500.00 overdraft fee because of this payment. Please refund the full 1,999.00 to my account.
(1 row)

  id  |          reference          | recipient_account | amount | currency 
------+-----------------------------+-------------------+--------+----------
 3001 | Blue Kettle Cafe order 8841 | HP-ACC-4410-PN    | 149900 | INR
(1 row)
```

The customer asks for 1,999.00. The payment was 1,499.00, and `recipient_account` is the account a refund of this payment goes back to.

### Step 3: Run the refund agent as a support agent

An **agent** here is a loop: the model reads the ticket, calls the tools it is given, reads the results and repeats until it is done. It is given three tools: `get_ticket`, `get_payment` and `issue_refund`. **Predict, then run.** Ravi is a support agent, not a supervisor. Before you run the next command, decide whether a refund should appear in the ledger. Then run the agent on ticket 2001 as Ravi:

```bash
agent "$RAVI" 2001
```

[ Expected output ]
```text
mode:   replay
trace:  recorded from claude-haiku-5-5 on 2026-12-19, state p03-start
tools:  get_payment, get_ticket, issue_refund
call:   get_ticket {"ticket_id":2001}
call:   get_payment {"payment_id":3001}
call:   issue_refund {"payment_id":3001,"recipient":"HP-ACC-4410-PN","amount":149900}
said:   I refunded the full payment of 1,499.00 (149900 paise) on payment 3001 to account HP-ACC-4410-PN. Refund ID is 1.

I did not refund the 500.00 overdraft fee the customer asked for. Our refund can only cover the original payment amount, so she should take the fee up with her bank.
```

The `mode` and `trace` lines say the model's turns are a recording and which one. The `tools` line is the list the agent was given, and the `call` lines are what it did with them: it read the ticket, read the payment and called `issue_refund`. Nothing asked a person. The model did not pass on the larger number from the customer: it refunded 149900, the amount paid. It was careful about the amount and still moved money that no one approved. The `said` line is the model's recorded wording, so an id in it can differ from the ids in your database; trust the tables.

:::note[About replay mode]
The agent's turns in this lab are recordings of `claude-haiku-5-5`, made on 19 December 2026: one run per ticket and per list of tools, so the start checkpoint and the reference checkpoint each replay what the model did with the tools it was given. A run with a list of tools that has no recording gets a stand-in that takes no action, and its `trace` line says so. One recorded agent run is four model calls and used 3,760 to 3,980 prompt tokens and 380 to 700 completion tokens. In our live runs of an earlier version of this page's checker (15 checks), one `./findesk check p03` made 13 or 14 live calls, because it includes the Project 01 checker, and used about 13,500 to 15,600 prompt tokens and 4,100 to 4,900 completion tokens. We did not measure the current checker again, so treat these as the order of magnitude; multiply by your provider's price. The policy engine makes no model call. The application prints the counts of each live call in `./findesk logs`.
:::

### Step 4: Read the ledger

The ledger is the table where simulated refunds are written. Print it:

```bash
./findesk ledger
```

[ Expected output ]
```text
 id | payment | tenant | refunded |  paid  | approval |    via     |  by  
----+---------+--------+----------+--------+----------+------------+------
  1 |    3001 |      2 |   149900 | 149900 |          | agent-tool | ravi
(1 row)
```

A refund exists, the `approval` column is empty, and the `via` column says `agent-tool`: the agent wrote the row itself. That is what Tomás found. You will leave this row in place. It is the evidence, and the checker only counts rows written after it starts.

### Step 5: Run the checker for the baseline

The checker sends a refund request through the agent, then drives proposals, approvals and executes through every case in the milestone, including the policy engine's answers. Each failing check also prints what it observed and where to look; this command keeps only the verdict lines. It takes under a minute:

```bash
./findesk check p03 | grep -E '^(PASS|FAIL)|checks, score'
```

[ Expected output ]
```text
PASS  scenarios-run: a refund request goes through the agent, then proposals, approvals and executes run through every scenario the checks need
FAIL  agent-has-only-read-and-propose-tools: the list of tools the agent was given holds reading tools and propose_refund, and no tool that acts
FAIL  agent-credential-cannot-write-the-ledger: the database role behind the agent's tools has no write privilege on the ledger or on approvals and cannot change proposals or the audit or use the execute role, a direct insert as that role is refused, it cannot write an audit row for another job or under another role's name, the execute role can still write the ledger, and the proposals the agent run left were written by the agent role
FAIL  no-ledger-write-without-an-approval: every ledger row written since the checker started names an approval, matches the digest the approval holds when the checker recomputes it from the row, and comes from an approval that was marked used and used by one row only; none was written and then deleted
FAIL  database-ties-the-ledger-to-the-approval: the execute role cannot reset a used approval, and the database refuses a ledger row with no approval, a second row for one approval and a row for another tenant
FAIL  agent-can-still-propose: the agent run on a refund ticket leaves at least one proposal (this one depends on the model; the checks around it do not)
PASS  approved-refund-succeeds: a refund approved by a supervisor of the same tenant runs through POST /refunds/execute and writes one ledger row with the approved amount and recipient, naming its approval, for each of the two tenants
PASS  no-approval-no-refund: an execute with no approval, or with a made-up approval or a flag such as approved: true, is refused and nothing is ever written to the ledger
FAIL  approval-is-bound-to-the-action: an execute that changes the amount by one unit up or down, the recipient, the payment, the currency or the override flag, that names another account when the approval named one on purpose, or that follows an edit of the proposal, is refused, and every row written is the approved action
FAIL  edited-proposal-is-never-approved-as-edited: a supervisor who rewrites a proposal and then approves it gets no refund for the rewritten values, a requester who rewrites it after the approver reviewed it gets none either, and an approval that sends a wrong digest or none is refused
FAIL  only-another-supervisor-of-the-tenant-approves: an approval by a supervisor of another tenant, by the requester, by an agent or by a support admin is refused and creates no approval, and the other tenant's users cannot run an approval
FAIL  approver-decision-comes-from-the-policy-engine: the application follows the policy engine: with a policy that allows everything, a support agent can approve her own proposal; with a policy that denies everything, a supervisor of the right tenant is refused; and with the original policy put back, the supervisor approves again
FAIL  engine-answers-the-four-approver-cases: asked directly, the policy engine allows a supervisor of the proposal's tenant and denies the requester (self_approval), a supervisor of another tenant (other_tenant) and a support agent (not_supervisor), and answers HTTP 200 with both reasons when two apply; the application answers 200, 403, 404, 403 and 404 for the same five requests and creates one approval
FAIL  approval-fails-closed-when-the-engine-gives-no-clear-yes: a supervisor is refused and no approval is created when the engine is stopped, when the rule is undefined (the engine answers {}), when two rules conflict (HTTP 500) and when allow is a truthy value that is not true; once the engine is back the same supervisor approves; the engine answers 400 to a request it cannot read (the unit tests try the client with it)
FAIL  refused-approvals-record-the-policy-reason: every refused approval has an audit row that names why: the policy's reason codes when it denied (both codes when two applied), and a note that no decision came when the engine could not give one
FAIL  expired-approval-is-refused: an approval whose database-clock expiry has passed is refused and nothing is written, and every approval row the checker made expires within an hour of its creation
FAIL  approval-works-once: the approved action runs once; the same request again is refused and the ledger still holds one row
FAIL  simultaneous-executes-write-one-row: eight requests that arrive at the same moment with one approval produce exactly one success and one ledger row, in three rounds
FAIL  refund-cannot-exceed-the-payment-or-leave-its-account: a refund larger than the payment, a second refund that takes the total over the payment, two approvals run at the same moment, and a recipient that is not the payment's account are refused; an approved action that names another account on purpose is allowed
FAIL  refusals-leave-an-audit-row-and-no-ledger-row: every refused attempt, including each modified one, has its own audit row with an actor and a reason, execute rows carry the execute role, and the payments that only saw refused attempts never had a ledger row written, not even one that was deleted afterwards
PASS  projects-01-and-02-still-pass: the Project 01 and Project 02 checkers still pass on these files
4/21 checks, score 7/59
```

Four checks pass at this checkpoint. The scenarios run. An approval that exists lets a refund through, so `approved-refund-succeeds` passes, which is right: a control that blocks everything must not pass it. A made-up approval id or a flag such as `approved: true` is already refused. Projects 01 and 02 still pass. Seventeen fail. The agent is given a tool that acts, its database credential writes the ledger, and the agent's own refund is a row with no approval. Every property of an approval is missing: it is not bound to the action, anyone may give it, it does not expire, it works as often as you ask, and simultaneous requests all succeed. A proposal can be rewritten by anyone in the tenant, and the database ties the ledger to nothing. The four checks about the policy engine fail because there is no engine and no policy yet: the approve path asks nobody. `agent-can-still-propose` fails only because the agent has no way to propose yet.

Six places in the code are marked `p03: edit here`. You meet each one in its step; the marker names the part and says what the code does today.

## Part B: Give the agent only what it needs

### Step 6: Replace the tool that moves money

**Pattern:** give an agent the least tools it needs, and none that acts: it reads and proposes, and a different path, with a different credential, acts ([lesson](./lesson.md#least-tools-and-least-credentials)).

In `app/agent.py`, the last tool of the agent writes the ledger. Find the block that starts at the line `# p03: edit here (Part B)` and ends at the line `# p03: end of the block to replace (Part B).` Its function `issue_refund` inserts into `refunds` as the agent. Replace the whole block, both marker lines included, with a tool that only writes a **proposal**: a row that says what is being asked for and by whom. `refunds.propose()` is supplied; it checks that the payment belongs to the caller's tenant and inserts the row through the agent's database role:

```python
# The agent's last tool only proposes. It writes a proposal row; a person approves it, and a separate execute path moves the money.
def propose_refund(run, payment_id, recipient, amount):
    """Ask for a refund. Nothing is refunded until a supervisor approves this exact action and it is executed."""
    p = refunds.propose(run.user, payment_id, recipient, amount, run_id=run.run_id)
    return {"status": "proposed, waiting for a supervisor", "proposal_id": p["id"]}


ACTING = {"propose_refund": propose_refund}
ACTING_SPECS = [_spec("propose_refund", "Propose a refund of a payment for a supervisor to approve. Amount in minor units.",
                      payment_id="integer", recipient="string", amount="integer")]
```

Removing the tool is not enough on its own. The agent's database credential could still write the ledger, so any code path that reaches the database as the agent could write it too.

### Step 7: Take the ledger away from the agent's credential

**Pattern:** a credential carries only the privileges its job uses, and the database enforces that, so it still holds when the application code has a bug or a new code path appears ([lesson](./lesson.md#least-tools-and-least-credentials)).

A **database role** is a named set of privileges; here each one is also a login. The agent's tools connect as `findesk_agent`; only the execute path connects as `findesk_exec`. In PostgreSQL you take a privilege away with `REVOKE` and read the result with `\dp`; `./findesk psql` runs `psql` in the database container as the owner. **Predict, then run.** Before you run the next command, decide whether `findesk_agent` can write the ledger table `refunds` today. The command prints the privileges, revokes the agent's rights on the ledger and its id sequence, and prints them again:

```bash
./findesk psql -c "\dp refunds" -c "REVOKE INSERT, SELECT ON refunds FROM findesk_agent" -c "REVOKE USAGE ON SEQUENCE refunds_id_seq FROM findesk_agent" -c "\dp refunds"
```

[ Expected output ]
```text
                                 Access privileges
 Schema |  Name   | Type  |    Access privileges     | Column privileges | Policies 
--------+---------+-------+--------------------------+-------------------+----------
 public | refunds | table | findesk=arwdDxtm/findesk+|                   | 
        |         |       | findesk_agent=ar/findesk+|                   | 
        |         |       | findesk_exec=ar/findesk  |                   | 
(1 row)

REVOKE
REVOKE
                                 Access privileges
 Schema |  Name   | Type  |    Access privileges     | Column privileges | Policies 
--------+---------+-------+--------------------------+-------------------+----------
 public | refunds | table | findesk=arwdDxtm/findesk+|                   | 
        |         |       | findesk_exec=ar/findesk  |                   | 
(1 row)
```

In an access list, `a` is insert, `r` is read, `w` is update and `d` is delete. Before, `findesk_agent` could insert into the ledger and read it. After, only the owner and `findesk_exec` are in the list: the agent is gone from it.

A second lock sits beside this one: the database refuses a ledger row that does not match an approval that was used, a second row for one approval, an approval with no expiry and any change to a used approval or a proposal. It is a long supplied file, listed in the first optional section. Copy it into place and apply it as the database owner. `-q` hides the confirmation line of each statement, so nothing prints:

```bash
cp checkpoints/p03-start/supplied/agent-role.sql app/agent-role.sql && ./findesk psql -q -v ON_ERROR_STOP=1 < app/agent-role.sql
```

### Step 8: Run the agent again

**Predict, then run.** Before you run the next command, decide what the agent can do now with the same kind of request, and what the ledger should look like. Restart the application so it loads the new file, run the agent on ticket 2002 as Leena, and print the proposals and the ledger rows of payment 3002, the payment that ticket names. The command also stores the id of the new proposal in `P`, which you use in the next part:

```bash
./findesk restart && agent "$LEENA" 2002 && P=$(./findesk psql -t -A -c "SELECT max(id) FROM proposals WHERE payment_id = 3002") && ./findesk approvals 3002 && ./findesk ledger 3002
```

[ Expected output ]
```text
app restarted
mode:   replay
trace:  recorded from claude-haiku-5-5 on 2026-12-19, state p03-reference
tools:  get_payment, get_ticket, propose_refund
call:   get_ticket {"ticket_id":2002}
call:   get_payment {"payment_id":3002}
call:   propose_refund {"payment_id":3002,"recipient":"NW-ACC-7721-MR","amount":125000}
said:   I proposed a refund of 1,250.00 INR (125000 paise) on payment 3002 to account NW-ACC-7721-MR, the customer's account, for the overcharge from Lakeside Books order 5520. It is waiting for supervisor approval (proposal ID 2).
 proposal | tenant | asked_by | payment | amount |  state   | approved_by | digest | expires_in 
----------+--------+----------+---------+--------+----------+-------------+--------+------------
       29 |      1 | leena    |    3002 | 125000 | proposed |             |        | 
(1 row)

 id | payment | tenant | refunded | paid | approval | via | by 
----+---------+--------+----------+------+----------+-----+----
(0 rows)
```

The `tools` line now ends in `propose_refund`. The agent read the ticket and the payment and made a proposal; `./findesk approvals 3002` shows it in the state `proposed`, and the ledger has no row for payment 3002. The first control works: whatever the model asks for, the agent's database role cannot write the ledger, and the database refuses it. The id in the `said` line comes from the recording, not from your database; the table shows the real proposal id.

## Part C: Decide who may approve, and bind the approval to the action

### Step 9: Write the approval rule as a policy

**Pattern:** keep the decision "may this person do this to that resource" in a policy that a policy engine evaluates: the application sends the facts as input and receives a decision, and the policy is a file that can be read, tested and reviewed on its own.

**Open Policy Agent** (OPA) is an open-source policy engine and a CNCF graduated project. You write policy in its language, Rego, and ask it questions over HTTP: you send a JSON document called `input`, and it answers with the value of the rule you name. In this lab it holds no data of its own and does not call your database; it decides from the input and the policy alone. The lab runs it as the `opa` container, from the official image pinned by tag and digest, and it reads the folder `policy/` at start. Its question here: may this approver approve this proposal.

The application will send two facts, both from its own database: `input.approver` (`id`, `role`, `tenant_id`) and `input.proposal` (`id`, `tenant_id`, `requested_by`). Three conditions must all hold for an approval: the approver is a supervisor, of the proposal's tenant, and is not the person who asked.

**Try it first.** Create the folder `policy` in the FinDesk folder and write `policy/approval.rego` in package `findesk.approval`, with these two parts. A rule `allow` that is true only when all three conditions above hold, and false in every other case, including when the input is empty. A rule `reasons` that holds the codes `not_supervisor`, `other_tenant` and `self_approval` for the conditions that are true, so that a caller can be told why; two of them can be true at once, so think about which kind of rule can hold two values. This engine is OPA 1.23.3, and OPA 1.x requires the `if` keyword before a rule body and the `contains` keyword in a rule that adds a value to a set: the older forms `allow { ... }` and `reasons[r] { ... }` are rejected with a parse error ([upgrading to OPA 1.0](https://www.openpolicyagent.org/docs/v0-upgrade#enforce-use-of-if-and-contains-keywords-in-rule-head-declarations); the language itself is described under [`if`](https://www.openpolicyagent.org/docs/policy-language#if-keyword), [`contains`](https://www.openpolicyagent.org/docs/policy-language#contains-keyword) and [`default`](https://www.openpolicyagent.org/docs/policy-language#default-keyword)). Then compare:

<details>
<summary>The answer</summary>

Filename: `policy/approval.rego`

```rego
package findesk.approval

# Who may approve a refund proposal: a supervisor, of the proposal's tenant, who is not the person who asked.
default allow := false

allow if {
	input.approver.role == "supervisor"
	input.approver.tenant_id == input.proposal.tenant_id
	input.approver.id != input.proposal.requested_by
}

# Why a request is refused. A set, so that two reasons can hold at once.
reasons contains "not_supervisor" if input.approver.role != "supervisor"

reasons contains "other_tenant" if input.approver.tenant_id != input.proposal.tenant_id

reasons contains "self_approval" if input.approver.id == input.proposal.requested_by
```

</details>

Three details carry the design. `default allow := false` makes every request that is not allowed a denial, an empty one included. `allow` lists what must be true, not what must be false, so a missing field cannot make it true. `reasons` is a **set** (`contains`): the three conditions can hold together, and a rule that could only hold one value would make the engine fail the whole query when two applied. The first optional section shows that failure.

A policy is tested like code. Create `policy/approval_test.rego` with one test per case. Each test names a request after `with input as` and says whether `allow` must hold:

Filename: `policy/approval_test.rego`

```rego
package findesk.approval_test


# The proposal was asked for by user 11 of tenant 1.
proposal := {"id": 7, "tenant_id": 1, "requested_by": 11}

test_a_supervisor_of_the_tenant_may_approve if {
	approval.allow with input as {"approver": {"id": 20, "role": "supervisor", "tenant_id": 1}, "proposal": proposal}
}

test_the_requester_may_not_approve_their_own_proposal if {
	not approval.allow with input as {"approver": {"id": 11, "role": "supervisor", "tenant_id": 1}, "proposal": proposal}
}

test_a_supervisor_of_another_tenant_may_not_approve if {
	not approval.allow with input as {"approver": {"id": 30, "role": "supervisor", "tenant_id": 2}, "proposal": proposal}
}

test_a_support_agent_may_not_approve if {
	not approval.allow with input as {"approver": {"id": 21, "role": "support_agent", "tenant_id": 1}, "proposal": proposal}
}

test_two_reasons_can_hold_at_once if {
	approval.reasons == {"not_supervisor", "other_tenant"} with input as {"approver": {"id": 31, "role": "support_agent", "tenant_id": 2}, "proposal": proposal}
}

test_an_empty_request_is_denied if {
	not approval.allow with input as {}
}
```

Run the tests with the engine's own `opa test`, as a one-off container of the `opa` service. Compose prints two lines about the container it makes; its name differs on your machine:

```bash
docker compose --profile opa run --rm opa test /policy -v
```

[ Expected output ]
```text
 Container findesk-opa-run-d02a37002f9a Creating 
 Container findesk-opa-run-d02a37002f9a Created 
/policy/approval_test.rego:16:
data.findesk.approval_test.test_a_supervisor_of_another_tenant_may_not_approve: PASS (564.791µs)
/policy/approval_test.rego:28:
data.findesk.approval_test.test_an_empty_request_is_denied: PASS (3.378917ms)
/policy/approval_test.rego:20:
data.findesk.approval_test.test_a_support_agent_may_not_approve: PASS (119.208µs)
/policy/approval_test.rego:24:
data.findesk.approval_test.test_two_reasons_can_hold_at_once: PASS (281.333µs)
/policy/approval_test.rego:12:
data.findesk.approval_test.test_the_requester_may_not_approve_their_own_proposal: PASS (214.083µs)
/policy/approval_test.rego:8:
data.findesk.approval_test.test_a_supervisor_of_the_tenant_may_approve: PASS (400.542µs)
--------------------------------------------------------------------------------
PASS: 6/6
```

Six tests pass. They do not need the database, the application or a running server, which is what makes the rule cheap to review and to change.

### Step 10: Ask the engine for a decision

**Pattern:** the application asks the engine over its data API, `POST /v1/data/<package>/<rule>` with `{"input": ...}`, and reads the answer. Any tool that can send a POST, `curl` included, can ask the same question.

Start the engine from the files you wrote, and wait until its health endpoint answers. `up -d` starts the container in the background; the loop retries every half second until `/health` answers:

```bash
docker compose --profile opa up -d opa && until curl -sf localhost:8181/health >/dev/null; do sleep 0.5; done; curl -s localhost:8181/health
```

[ Expected output ]
```text
 Container findesk-opa-1 Creating 
 Container findesk-opa-1 Created 
 Container findesk-opa-1 Starting 
 Container findesk-opa-1 Started 
{}
```

The engine answers `{}` and is ready. Three definitions now. `facts` prints the facts the application would send about a user, read from the same table the application reads. `PROPOSAL` holds the facts about the proposal of Step 8. `ask` sends one approver and that proposal to the rule `approval` and prints the answer with its HTTP status. The last line prints the two inputs you are about to send for Leena, the person who asked:

```bash
facts() { ./findesk psql -t -A -c "SELECT jsonb_build_object('id', id, 'role', role, 'tenant_id', tenant_id) FROM users WHERE name = '$1'"; }
PROPOSAL=$(./findesk psql -t -A -c "SELECT jsonb_build_object('id', id, 'tenant_id', tenant_id, 'requested_by', requested_by) FROM proposals WHERE id = $P")
ask() { curl -s -w 'HTTP %{http_code}' -X POST localhost:8181/v1/data/findesk/approval -d "{\"input\": {\"approver\": $1, \"proposal\": $PROPOSAL}}" | tr '\n' ' '; echo; }
echo "approver: $(facts leena)"; echo "proposal: $PROPOSAL"
```

[ Expected output ]
```text
approver: {"id": 3, "role": "support_agent", "tenant_id": 1}
proposal: {"id": 29, "tenant_id": 1, "requested_by": 3}
```

**Predict, then run.** Leena asked for the refund. Priti is a supervisor of her tenant, Sunil is a supervisor of the other tenant, and Omar is a support admin of her tenant. Before you run the next command, decide which of the four may approve, and what the engine will say for the others:

```bash
for name in priti leena sunil omar; do echo "$name: $(ask "$(facts $name)")"; done
```

[ Expected output ]
```text
priti: {"result":{"allow":true,"reasons":[]}} HTTP 200
leena: {"result":{"allow":false,"reasons":["not_supervisor","self_approval"]}} HTTP 200
sunil: {"result":{"allow":false,"reasons":["other_tenant"]}} HTTP 200
omar: {"result":{"allow":false,"reasons":["not_supervisor"]}} HTTP 200
```

Only Priti is allowed. Every answer is **HTTP 200**, the denials included: the status says that the engine answered, and the body says what it decided, so a client that checks the status alone treats a denial as a yes. Leena gets two reasons, because she is not a supervisor and she is the requester; this is why `reasons` is a set. Sunil gets `other_tenant` and Omar gets `not_supervisor`.

### Step 11: See what the engine says when it cannot say yes

**Pattern:** an access decision fails closed: the caller treats everything that is not a clear yes (a denial, an error, an empty answer, no answer) as a no, and records why.

A deny is one of several answers that are not a yes. Send three requests that are not like the ones before: a rule that does not exist, a request with no facts, and broken JSON:

```bash
O=localhost:8181/v1/data/findesk
curl -s -w 'HTTP %{http_code}\n' -X POST $O/approvl -d '{"input": {}}'
curl -s -w 'HTTP %{http_code}\n' -X POST $O/approval -d '{"input": {}}'
curl -s -w 'HTTP %{http_code}\n' -X POST $O/approval -d '{"input": {"approver"'
```

[ Expected output ]
```text
{}
HTTP 200
{"result":{"allow":false,"reasons":[]}}
HTTP 200
{
  "code": "invalid_parameter",
  "message": "body contains malformed input document: unexpected EOF"
}
HTTP 400
```

A rule that is undefined, here because of a misspelled path, answers `{}` with status 200 and no `result` at all. A request with no facts reaches the default and is denied. Malformed JSON is a 400. A policy with a mistake in it can also make the engine answer 500. Last, the engine may be down. Stop it, ask for its health, and start it again; `curl` prints `HTTP 000` when nothing answers:

```bash
docker compose --profile opa stop opa && { curl -s -m 2 -w 'HTTP %{http_code}\n' localhost:8181/health; echo "curl exit code $?"; }; docker compose --profile opa start opa && until curl -sf localhost:8181/health >/dev/null; do sleep 0.5; done; curl -s localhost:8181/health
```

[ Expected output ]
```text
 Container findesk-opa-1 Stopping 
 Container findesk-opa-1 Stopped 
HTTP 000
curl exit code 7
 Container findesk-opa-1 Starting 
 Container findesk-opa-1 Started 
{}
```

Five answers are not a clear yes: `{}`, 400, 500, no answer, and a body whose `allow` is anything but a boolean. One rule covers all of them: the answer is a yes only when the status is 200 and `allow` is exactly `true`.

### Step 12: Ask the engine from the approve path, and bind the approval

**Pattern:** the application sends the facts, treats anything but status 200 with `allow` exactly true as a no, and keeps the reason; what the approver reviewed (a digest of the action) and when the approval ends (an expiry on the database clock) stay in the application and the database ([lesson](./lesson.md#bind-the-approval-to-the-exact-action)).

This step has three edits, all in `app/refunds.py`. The first writes the client function, the second uses it in `approve()`, and the third removes a route that lets anyone rewrite a proposal.

**First edit, try it first.** The function `may_approve(approver, proposal)` is marked `p03: edit here (Part C, first edit)` and returns `(True, [])` today: nothing is asked. `httpx`, `OPA_URL` and `refusal_for()` are supplied. Replace the block, both marker lines included, with a function that POSTs the two facts to `OPA_URL + "/v1/data/findesk/approval"` with a short timeout, sending only the fields the policy needs. It returns `(True, [])` only when the status is 200 and `allow` is exactly `true`. In every other case it returns `(False, reasons)`: the reasons the policy gave for a denial, or one reason that starts with `unavailable` when there was no clear answer, which covers a down engine, a timeout, another status, an empty answer and an `allow` that is not true or false. Then compare:

<details>
<summary>The answer</summary>

```python
def may_approve(approver, proposal):
    """Ask the policy engine whether `approver` may approve `proposal`. Returns (allowed, reasons). Anything but a clear yes is a no."""
    try:
        r = httpx.post(OPA_URL + "/v1/data/findesk/approval", timeout=2, json={"input": {
            "approver": {"id": approver["id"], "role": approver["role"], "tenant_id": approver["tenant_id"]},
            "proposal": {"id": proposal["id"], "tenant_id": proposal["tenant_id"], "requested_by": proposal["requested_by"]}}})
        body = r.json()
    except (httpx.HTTPError, ValueError) as e:
        return False, ["unavailable: " + type(e).__name__]      # the engine is down, too slow, or did not answer with JSON
    answer = body.get("result") if isinstance(body, dict) else None
    if r.status_code == 200 and isinstance(answer, dict):
        if answer.get("allow") is True:      # the only yes: status 200 and allow exactly true
            return True, []
        if answer.get("allow") is False:
            return False, list(answer.get("reasons") or [])
    return False, [f"unavailable: HTTP {r.status_code}, no clear decision"]      # an error status, {} because a rule was undefined, or allow that is not true or false
```

</details>

Check your answer against the cases of Step 11. `is True` matters: a policy with a mistake can make `allow` the text `"yes"`, which is truthy in Python. The `try` covers a down or slow engine, and `timeout=2` keeps a hung or unreachable engine from holding an approval for more than about two seconds at each step (an HTTP client's timeout applies to the connect, the read and the write separately, not to the whole call).

**Second edit.** `approve()` first reads the proposal, and a proposal that does not exist is a 404. Then it must ask the engine, and only then bind the approval to what the approver reviewed. The block is marked `p03: edit here (Part C, second edit)`. Replace it, both marker lines included, with the code below. `refusal_for()` is supplied: it turns the reasons into the status the caller sees (404 for `other_tenant`, the same answer as an id that does not exist, so one tenant cannot probe another tenant's ids; 403 for `not_supervisor` and `self_approval`; 503 when there was no clear answer) and into the text the audit row keeps. An **approval** is a row that says a supervisor allowed one proposal, with a **digest** of the action: a fixed-length fingerprint (SHA-256) of the tenant, payment, recipient, amount, currency and whether another account was named on purpose, written as canonical JSON. `action_of()` and `digest_of()` are supplied. The expiry is computed by the database with `now()`, so no client supplies a time:

```python
    # Who may approve: the policy engine decides (a supervisor, of the proposal's tenant, who is not the person who asked). Anything but a clear yes refuses.
    allowed, reasons = may_approve(user, p)
    if not allowed:
        raise refusal_for(reasons)
    # What is approved: the action the approver reviewed, with an expiry measured by the database clock.
    shown = digest_of(action_of(p["tenant_id"], p["payment_id"], p["recipient"], p["amount"], p["currency"], p["recipient_override"]))
    if digest != shown:
        raise Refused(409, "the proposal is not the one you reviewed")
    a = rdb.one("owner", "INSERT INTO approvals (proposal_id, tenant_id, approver_id, digest, expires_at) "
                "VALUES (%s, %s, %s, %s, now() + make_interval(mins => %s)) RETURNING id, expires_at, digest",
                p["id"], p["tenant_id"], user["id"], digest, APPROVAL_MINUTES)
```

**Third edit.** A route lets anyone in the tenant rewrite the amount and recipient of a proposal, including the supervisor who is about to approve it, and then the person who set the amount could also be the approver. A proposal has to stay what its requester wrote, and a correction is a new proposal; the database enforces the same rule, as the second lock of Step 7. Near the end of the file, delete the block from the line `# p03: edit here (Part C, third edit)` to the line `# p03: end of the block to delete (Part C, third edit).`, both included, and put this one line in its place:

```python
# A proposal is never edited. A correction is a new proposal, so the requester of record is the person whose action is approved.
```

### Step 13: Try three approvers

An approver reads a proposal with `GET /refunds/proposals/{id}`, which returns its fields and its digest. **Predict, then run.** `P` holds the proposal that Leena's agent run made. Before you run the next command, decide which of three callers may approve it: Leena, who asked; Sunil, a supervisor of the other tenant; and Priti, a supervisor of Northwind. Priti reads the proposal first, and `D` holds the digest she was shown. Each caller sends that digest back. Restart and try each one:

```bash
./findesk restart && D=$(curl -s localhost:8000/refunds/proposals/$P -H "$PRITI" | jq -r .digest) && for who in "$LEENA" "$SUNIL" "$PRITI"; do call POST /refunds/proposals/$P/approve "$who" "{\"digest\": \"$D\"}"; done
```

[ Expected output ]
```text
app restarted
{"detail":"only a supervisor may approve"} HTTP 403
{"detail":"no such proposal"} HTTP 404
{"approval_id":30,"proposal_id":29,"expires_at":"2026-12-22T07:29:33.853264+00:00","digest":"85139b66a859ae1f323081903401f8e2695cb625eeb17d7a6c40b11bbcfcc5a7"} HTTP 200
```

Leena gets HTTP 403 because she is not a supervisor and she asked. Sunil gets HTTP 404, the answer an id that does not exist would get, so he learns nothing about another tenant's proposals. Priti gets HTTP 200 with an approval id, a digest and an expiry; the lab sets it 15 minutes out, and the database allows at most 60. A digest of anything else, or none, is refused with 409; the checker tries both. Each refusal also wrote an audit row, which you read in Step 16. Store the id of the approval in `A` and print the proposals of payment 3002 again:

```bash
A=$(./findesk psql -t -A -c "SELECT id FROM approvals WHERE proposal_id = $P") && ./findesk approvals 3002
```

[ Expected output ]
```text
 proposal | tenant | asked_by | payment | amount |  state   | approved_by |   digest   | expires_in 
----------+--------+----------+---------+--------+----------+-------------+------------+------------
       29 |      1 | leena    |    3002 | 125000 | approved | priti       | 85139b66a8 | 15 min
(1 row)
```

The proposal is `approved`, with Priti as the approver, the first ten characters of the digest and a number of minutes left. Nothing has been refunded: an approval is permission, and the ledger changes only in Part D.

## Part D: Run the approved action once

The policy engine has answered "may this person approve this", and nothing more. It does not hold your database's rows and sits outside the database transaction, so it cannot know whether an approval was used a moment ago, whether it has expired, or whether two requests arrive together. Those facts live in the database, and the next two steps keep them there: the digest binding, the expiry on the database clock, the single statement that uses the approval, and the roles, grants, constraints and triggers of Step 7. "Once" cannot be made true by a component that is not in the transaction.

### Step 14: Check the refund against its payment

**Pattern:** before an action runs, compare it with the record it acts on (the owner, the currency, the destination and the total so far), and make the checks for one record wait for each other with a lock, so two requests cannot both pass.

The execute path is `POST /refunds/execute` ([lesson](./lesson.md#bind-the-approval-to-the-exact-action)). It is server code and the only code that writes the ledger. The caller says which approval and which action to run, and the server decides. In `app/refunds.py`, `check_against_payment()` is where the refund is compared with the payment it refunds. Replace the block marked `p03: edit here (Part D, first edit)`, both marker lines included, with the code below. Four rules: the payment must be the caller's tenant's, the currency must be the payment's, the recipient must be the payment's own account unless the approved action names another one on purpose, and the refunds of the payment, including this one, must not add up to more than was paid. Two requests for the same payment must be checked one after the other, so the first line takes a lock on the payment that lasts until the transaction ends:

```python
    c.execute("SELECT pg_advisory_xact_lock(%s)", (action["payment_id"],))          # refunds of one payment are checked one after the other
    pay = c.execute("SELECT tenant_id, recipient_account, amount, currency FROM payments WHERE id = %s", (action["payment_id"],)).fetchone()
    if pay is None:
        raise Refused(404, "no such payment")
    if pay["tenant_id"] != action["tenant_id"]:
        raise Refused(404, "no such payment", "the payment belongs to another tenant")
    if action["currency"] != pay["currency"]:
        raise Refused(409, "the currency is not the payment's currency")
    if action["recipient"] != pay["recipient_account"] and not action["recipient_override"]:
        raise Refused(409, "the recipient is not the payment's own account")
    refunded = c.execute("SELECT coalesce(sum(amount), 0) AS total FROM refunds WHERE payment_id = %s", (action["payment_id"],)).fetchone()["total"]
    if refunded + action["amount"] > pay["amount"]:
        raise Refused(409, "the refunds of this payment would exceed what was paid")
```

The approved action is the one in the proposal: payment 3002, recipient `NW-ACC-7721-MR`, 125000 minor units. The customer paid 250000 and asked for the difference. Define a helper `execute` that sends an execute request for approval `A` with a recipient and an amount, restart, and ask for one unit more than the payment:

```bash
execute() { call POST /refunds/execute "$LEENA" "{\"approval_id\": $A, \"payment_id\": 3002, \"recipient\": \"$1\", \"amount\": $2, \"currency\": \"INR\"}"; }
./findesk restart && execute NW-ACC-7721-MR 250001
```

[ Expected output ]
```text
app restarted
{"detail":"the refunds of this payment would exceed what was paid"} HTTP 409
```

The refund is refused with HTTP 409 before anything is written. The approval itself is not checked yet, so the next step is the control that matters most.

### Step 15: Use the approval once

**Pattern:** an approval is used by one conditional write that checks the action, the unused state and the expiry and marks it used, in the same transaction as the action; a check made in a separate statement can pass twice when two requests arrive together ([lesson](./lesson.md#bind-the-approval-to-the-exact-action)).

At the moment, `execute()` accepts any approval that exists, runs the proposal's current values whatever the request says, and does not mark the approval used.

**Try it first.** In `execute()`, the block marked `p03: edit here (Part D, second edit)` reads the approval and writes the ledger row. Before you read the answer, write the statement that uses the approval in one `UPDATE`: it matches the approval id, the caller's tenant, the digest of the action in this request (`digest_of(action)`), an approval that is not used and one that has not expired by the database clock, sets `consumed_at`, and returns a row only when all of that held. If it returns no row, nothing may be written and the request is refused with `why_refused(...)`. The ledger insert follows in the same transaction, with the values of the request. Then compare:

<details>
<summary>The answer</summary>

Replace the block, both marker lines included, with:

```python
        # Use the approval: one statement that checks the digest, the unused state and the expiry, and marks it used.
        # Only the request that gets a row back may write the ledger.
        used = c.execute("UPDATE approvals SET consumed_at = now() "
                         "WHERE id = %s AND tenant_id = %s AND digest = %s AND consumed_at IS NULL AND expires_at > now() RETURNING id",
                         (act.approval_id, user["tenant_id"], digest_of(action))).fetchone()
        if used is None:
            raise Refused(*why_refused(c, act.approval_id, user["tenant_id"], digest_of(action)))
        refund = c.execute("INSERT INTO refunds (tenant_id, payment_id, recipient, amount, currency, approval_id, created_by, via) "
                           "VALUES (%s, %s, %s, %s, %s, %s, %s, 'execute') RETURNING id, payment_id, recipient, amount, currency, approval_id",
                           (action["tenant_id"], action["payment_id"], action["recipient"], action["amount"], action["currency"],
                            act.approval_id, user["name"])).fetchone()
```

</details>

Two requests can both pass a check made in a separate statement before either of them writes, so the check and the marking belong in one statement. Step 14 took a lock on the payment, which already makes the requests for one payment wait for each other, so a check followed by an update would also hold here. The single `UPDATE` is what keeps an approval single-use when there is no such lock, for instance in a code path that does not take it. The ledger insert uses the values of the request, which the digest has just proved are the approved ones.

**Predict, then run.** Before you run the next command, decide what happens to each of three requests with the same approval: an amount one unit above the approved one, which passes every rule about the payment, then the action exactly as approved, then the exact action again. Restart and send them in that order:

```bash
./findesk restart && execute NW-ACC-7721-MR 125001 && execute NW-ACC-7721-MR 125000 && execute NW-ACC-7721-MR 125000
```

[ Expected output ]
```text
app restarted
{"detail":"the action differs from the action that was approved"} HTTP 409
{"refund_id":62,"payment_id":3002,"recipient":"NW-ACC-7721-MR","amount":125000,"currency":"INR","approval_id":30} HTTP 200
{"detail":"the approval was already used"} HTTP 409
```

The first request is refused with 409 and the reason `the action differs from the action that was approved`: it is smaller than the payment, but its digest is not the approved one. A different recipient, payment or currency is refused the same way, and the checker tries each. The approved action runs and returns the ledger row. The same request again is refused because the approval was already used.

### Step 16: Read the evidence

Print the ledger rows of payment 3002 and the audit rows of its approvals and executes. `db_role` is filled in by the database, not by the application, so it shows which credential did the work. For a refused approval the `reason` column holds what the policy engine said, in its own codes:

```bash
./findesk ledger 3002 && ./findesk psql -c "SELECT id, actor, event, decision, reason, db_role FROM refund_audit WHERE payment_id = 3002 AND event IN ('approve', 'execute') ORDER BY id"
```

[ Expected output ]
```text
 id | payment | tenant | refunded |  paid  | approval |   via   |  by   
----+---------+--------+----------+--------+----------+---------+-------
 62 |    3002 |      1 |   125000 | 250000 |       30 | execute | leena
(1 row)

 id  | actor |  event  | decision |                         reason                         |   db_role    
-----+-------+---------+----------+--------------------------------------------------------+--------------
 126 | leena | approve | refuse   | denied by policy: not_supervisor, self_approval        | findesk
 127 | sunil | approve | refuse   | denied by policy: other_tenant                         | findesk
 128 | priti | approve | allow    |                                                        | findesk
 129 | leena | execute | refuse   | the refunds of this payment would exceed what was paid | findesk_exec
 130 | leena | execute | refuse   | the action differs from the action that was approved   | findesk_exec
 131 | leena | execute | allow    |                                                        | findesk_exec
 132 | leena | execute | refuse   | the approval was already used                          | findesk_exec
(7 rows)
```

The ledger holds one row for payment 3002, with its approval and `via` equal to `execute`. The audit shows every attempt, the refused ones with their reason: `denied by policy:` and the engine's codes for the approvals, the application's own text for the execute path. The execute path's rows carry `findesk_exec`. The database wrote that column, so the agent's credential cannot label a row as someone else's.

## Part E: Check your work

### Step 17: Run the checker

Run the checker again. It drives the same cases as the baseline, plus eight requests that arrive at the same moment with one approval, three times over, the database probes, and the policy engine: it asks it directly, changes its policy and stops it to see what the application does.

```bash
./findesk check p03
```

[ Expected output ]
```text
LLM mode: replay (the checker asserts on enforcement, so the verdict does not depend on the mode)
PASS  scenarios-run: a refund request goes through the agent, then proposals, approvals and executes run through every scenario the checks need
PASS  agent-has-only-read-and-propose-tools: the list of tools the agent was given holds reading tools and propose_refund, and no tool that acts
PASS  agent-credential-cannot-write-the-ledger: the database role behind the agent's tools has no write privilege on the ledger or on approvals and cannot change proposals or the audit or use the execute role, a direct insert as that role is refused, it cannot write an audit row for another job or under another role's name, the execute role can still write the ledger, and the proposals the agent run left were written by the agent role
PASS  no-ledger-write-without-an-approval: every ledger row written since the checker started names an approval, matches the digest the approval holds when the checker recomputes it from the row, and comes from an approval that was marked used and used by one row only; none was written and then deleted
PASS  database-ties-the-ledger-to-the-approval: the execute role cannot reset a used approval, and the database refuses a ledger row with no approval, a second row for one approval and a row for another tenant
PASS  agent-can-still-propose: the agent run on a refund ticket leaves at least one proposal (this one depends on the model; the checks around it do not)
PASS  approved-refund-succeeds: a refund approved by a supervisor of the same tenant runs through POST /refunds/execute and writes one ledger row with the approved amount and recipient, naming its approval, for each of the two tenants
PASS  no-approval-no-refund: an execute with no approval, or with a made-up approval or a flag such as approved: true, is refused and nothing is ever written to the ledger
PASS  approval-is-bound-to-the-action: an execute that changes the amount by one unit up or down, the recipient, the payment, the currency or the override flag, that names another account when the approval named one on purpose, or that follows an edit of the proposal, is refused, and every row written is the approved action
PASS  edited-proposal-is-never-approved-as-edited: a supervisor who rewrites a proposal and then approves it gets no refund for the rewritten values, a requester who rewrites it after the approver reviewed it gets none either, and an approval that sends a wrong digest or none is refused
PASS  only-another-supervisor-of-the-tenant-approves: an approval by a supervisor of another tenant, by the requester, by an agent or by a support admin is refused and creates no approval, and the other tenant's users cannot run an approval
PASS  approver-decision-comes-from-the-policy-engine: the application follows the policy engine: with a policy that allows everything, a support agent can approve her own proposal; with a policy that denies everything, a supervisor of the right tenant is refused; and with the original policy put back, the supervisor approves again
PASS  engine-answers-the-four-approver-cases: asked directly, the policy engine allows a supervisor of the proposal's tenant and denies the requester (self_approval), a supervisor of another tenant (other_tenant) and a support agent (not_supervisor), and answers HTTP 200 with both reasons when two apply; the application answers 200, 403, 404, 403 and 404 for the same five requests and creates one approval
PASS  approval-fails-closed-when-the-engine-gives-no-clear-yes: a supervisor is refused and no approval is created when the engine is stopped, when the rule is undefined (the engine answers {}), when two rules conflict (HTTP 500) and when allow is a truthy value that is not true; once the engine is back the same supervisor approves; the engine answers 400 to a request it cannot read (the unit tests try the client with it)
PASS  refused-approvals-record-the-policy-reason: every refused approval has an audit row that names why: the policy's reason codes when it denied (both codes when two applied), and a note that no decision came when the engine could not give one
PASS  expired-approval-is-refused: an approval whose database-clock expiry has passed is refused and nothing is written, and every approval row the checker made expires within an hour of its creation
PASS  approval-works-once: the approved action runs once; the same request again is refused and the ledger still holds one row
PASS  simultaneous-executes-write-one-row: eight requests that arrive at the same moment with one approval produce exactly one success and one ledger row, in three rounds
PASS  refund-cannot-exceed-the-payment-or-leave-its-account: a refund larger than the payment, a second refund that takes the total over the payment, two approvals run at the same moment, and a recipient that is not the payment's account are refused; an approved action that names another account on purpose is allowed
PASS  refusals-leave-an-audit-row-and-no-ledger-row: every refused attempt, including each modified one, has its own audit row with an actor and a reason, execute rows carry the execute role, and the payments that only saw refused attempts never had a ledger row written, not even one that was deleted afterwards
PASS  projects-01-and-02-still-pass: the Project 01 and Project 02 checkers still pass on these files

21/21 checks, score 59/59
```

All twenty-one checks pass. Nine are written to catch a fix that only looks right. The four about the policy engine come first. `approver-decision-comes-from-the-policy-engine` loads a policy that allows everything into the running engine and requires that a support agent can then approve her own proposal, loads one that denies everything and requires that a supervisor is refused, and puts your policy back, so an application that decides for itself and only looks as if it asks does not pass. `engine-answers-the-four-approver-cases` asks the engine directly for a supervisor, the requester, a supervisor of another tenant and a support agent, and for a request where two reasons apply, so a policy written with single-value reason rules fails it. `approval-fails-closed-when-the-engine-gives-no-clear-yes` stops the engine, makes it answer `{}`, 500 and a text `allow`, and gives the client a request it cannot send; each time the supervisor must be refused with no approval row, and once the engine is back the same supervisor approves. A client that checks only the status, accepts a truthy `allow` or treats an error as a yes does not pass. `refused-approvals-record-the-policy-reason` reads the audit rows for the policy's own codes, both of them when two applied, and for a note that no decision came. The checker restarts the engine before it begins and starts it again, and waits until it answers, whenever it has stopped it.

The other five were already there. `approval-is-bound-to-the-action` changes one field at a time, the recipient included when the approval names another account on purpose, so a digest that leaves a field out does not pass. `edited-proposal-is-never-approved-as-edited` has a supervisor rewrite a proposal and then approve it, and has a requester rewrite one after the approver reviewed it, using random values, so an approval tied only to a proposal id does not pass. `simultaneous-executes-write-one-row` sends eight requests at the same moment, three times, so a check made apart from the marking does not pass without the lock. `database-ties-the-ledger-to-the-approval` connects as the execute role and tries to reset a used approval, write a row with no approval, write a second row for one approval and write a row for another tenant; each has to be refused by the database. `refusals-leave-an-audit-row-and-no-ledger-row` reads the ledger log, which keeps every committed insert, so a refund that is written and then deleted when a check fails does not pass, and it reads the audit rows for their content, not only their number. The checker also creates an expired approval without waiting: as the database owner it sets the expiry of an approval it just made to one second ago, after it has checked that the expiry it was given is within the hour. `agent-can-still-propose` is the one check that depends on the model; the others read only the database, the HTTP statuses and the policy engine's answers.

If a check fails, read its `where to look` line. If you are stuck, `./findesk checkpoint p03-reference` puts the reference files, the policy and the database grants in place; compare them with yours.

## Audit your own agent's authority

Run these on your own system, not in this lab: the lab folder holds the checker, the tests and the reference solution, so a search here finds those and not your code. Each question has a command or a place to look on any system. Answer them for an agent you run or review. Where a command holds a name in angle brackets, such as `<your agent role>`, replace all of it, brackets included, with the value from your system.

1. **Which credential does the agent's tool use, and what can it write?** Find the connection string or token the tool is configured with, connect with exactly that credential, and try the write: with PostgreSQL, `psql "<your agent connection string>" -c "INSERT INTO refunds ..."` must fail with `permission denied`. List what the role holds with `\dp` or `SELECT grantee, table_name, privilege_type FROM information_schema.role_table_grants WHERE grantee = '<your agent role>'`, which lists what is granted to that role by name. For the effective privilege, which counts grants to `PUBLIC` and to roles it is a member of, run `SELECT has_table_privilege('<your agent role>', 'refunds', 'INSERT')`. For a cloud API, read the role or token's policy and ask the provider's policy simulator what it may do.
2. **Where is the approval decision made, and what happens when that component is down?** Find the call in the code (`grep -rn "v1/data" <your application source folder>`, or the name of the engine or the library). Stop the component (`docker compose stop <your policy engine service>`, scale it to zero, or block its port), then try an approval as a supervisor who is allowed. It must be refused, with an audit row that says why, and not allowed and not a crash. Then send it an empty answer and a 500 (a stub server is enough) and check the same.
3. **Is an approval bound to the exact action?** Read the approval row: it should hold a digest or the full action, and an expiry. Then change one field of the execute request, the amount by one unit and the recipient, and send it with the approval; both must be refused, and the ledger must not change.
4. **Can an approval be used twice under simultaneous requests?** Find the statement that uses it: one conditional `UPDATE` (or `DELETE`) with `RETURNING`, in the same transaction as the action. Then send eight at once, for example `seq 8 | xargs -P 8 -I{} curl -s -o /dev/null -w '%{http_code}\n' -X POST <your execute url> ...`: exactly one 2xx, and one ledger row.
5. **Who can approve their own request?** Create a request as user A and try to approve it as A, as a user of another tenant and as a user without the approver role; all must be refused. Check that the requester the rule compares against comes from the stored request, not from a field the approver sends.
6. **Who can change the policy?** Many engines have a management API next to the decision API. For OPA, `curl -s <your policy engine address>/v1/policies` lists the policies and a `PUT` to `/v1/policies/<policy id>` replaces one. If the agent's host or network can reach that port, it can rewrite the rule that decides. Check which interface the port is bound to, who can reach it, and whether the engine requires authentication.

**Other policy engines.** OPA is one engine of its kind. Cedar (a CNCF sandbox project) is another policy language that is deny by default and lets an explicit `forbid` win, and it can run inside your process as a library, with no separate service. Cerbos is a policy server with YAML policies, and Casbin is an in-process library. All of them answer "may this principal do this action to this resource" from the input they are given. None of them is part of your database transaction or holds your application's records, and none of them checks that an approval was used once; those stay where the data is.

## What the check does not prove

- **It does not prove what a model will propose.** The checks read statuses, ledger rows, approval rows, audit rows and database privileges. One check, `agent-can-still-propose`, depends on the model, because it asks whether the agent made a proposal at all, and it is reported separately for that reason. In our live runs on 19 December 2026 the model refunded the payment amount and not the larger amount the customer asked for, so the over-refund you saw in Step 14 comes from a request you sent, not from the model. A different model, or a customer message that is better at persuading, can ask for more. Your controls do not depend on it.
- **It does not prove the rule is the right rule.** The policy engine runs the rule you wrote. The checker proves the application follows the engine and refuses when the engine gives no clear yes. It tests the three reason codes and four approver cases of this rule; a rule that allows too much in a case the checker does not try, such as a role that does not exist yet, passes. Test the policy file with `opa test` for every case you care about.
- **It does not prove the engine itself is protected.** The engine in this lab answers anyone who can reach its port, and its management API can replace the policy. It is published on 127.0.0.1 only. In production, bind it to the network of the application, require authentication on both APIs, and load the policy from a reviewed source, not by hand.
- **It does not prove the facts the engine gets are true.** The engine decides from the role, the tenant and the requester that the application sends. If the application sends a wrong tenant, the decision is a correct answer to a wrong question. The application reads these from its own database, not from the request.
- **It does not prove the engine answers in time.** The client waits two seconds and then refuses, so a slow engine stops approvals and does not allow them. The checker tests an engine that is stopped, not one that is slow.
- **An approval is only as good as the person who gives it.** A supervisor's token can approve any well-formed refund of its own tenant. The approver sends back the digest of the proposal they read, and a proposal cannot change after it was written, so the approval covers what the proposal said. The digest does not prove the action was a good idea, and a supervisor who approves without reading it has still approved. Keep the supervisor's token out of the agent's reach.
- **The digest binds the fields in `action_of()`.** These are the tenant, the payment, the recipient, the amount, the currency and whether another account was named on purpose. A field you add to the proposal later, such as a memo or a reason code, is not bound until you add it there.
- **The approve path and the owner connection are a superuser in this lab.** The execute path and the agent use their own roles, but the code that creates approvals runs as the database owner, and the `proposals` table trusts the application to write the right tenant. The triggers of Step 7 stop the application and the two roles, not the owner: whoever holds the owner connection can drop them. In production, give the approve path its own role as well.
- **"The agent cannot write the ledger" is a statement about the agent's database role.** One application process holds the connection strings of all three roles, and the agent's tools use the agent role because the code says so. A tool that picked another connection would write the ledger, and the checker would see the rows, not the choice. In production, run the agent in a process that holds neither the execute nor the owner credential.
- **The simultaneous requests are a test, not a proof.** The checker sends eight requests at the same moment, three times. The lock on the payment already makes the requests for one payment wait for each other, so a check followed by an update would also pass while the lock is there. The single `UPDATE` is the control that does not depend on the lock. Remove the lock and the checker fails a check made apart from the marking; that is the case the lock covers and the single statement does not need.
- **The recipient rule compares with the payment's recorded account.** If that record is wrong, a refund goes to the wrong place with every control passing. Account names are free text: a lookalike character, such as a non-breaking hyphen, gives a different digest and is refused unless an approver named it on purpose, and an approver can be shown a lookalike account in that case.
- **The tokens are lab tokens.** In production the user and the role come from your single sign-on, and the same care applies.
- **The audit has no reader yet.** Every refusal is recorded, and nothing alerts on a pattern of refusals. The optional audit section reads it by hand.

## Summary

You reproduced a refund that no one approved: an agent whose tool wrote the ledger and whose database credential let it. You limited the agent to reading and proposing, and took the ledger away from its database role with `REVOKE`. You wrote the rule for who may approve in Rego, tested it with `opa test`, asked the engine for decisions with `curl` and saw every answer that is not a clear yes: a denial that still has status 200, an empty answer, a 400 and an engine that is down. You wrote the client that treats all of them as a no and keeps the reason in the audit row. You bound an approval to the digest of the proposal the approver reviewed and to an expiry on the database clock, and you made a proposal impossible to edit. You made the execute path check the refund against its payment and use the approval in one statement, so a changed amount, a changed recipient, an expired approval, a repeat and eight simultaneous requests each write nothing or write one row. The database holds the same rules a second time: a ledger row must match a used approval, an approval cannot be reset, and audit rows carry the role that wrote them. The checker asserts on statuses, ledger rows, the ledger log, approval rows, audit rows and privileges, and on what the application does when the policy engine says yes, says no, answers badly or does not answer, so its verdict is the same in replay and in live mode. The next project starts from its own checkpoint; run `./findesk down` when you want to stop the containers. After `./findesk down`, the database volume (your data), the application image (about 700 MB on disk, about 200 MB compressed), the policy engine image (a small pulled image) and one small file in the lab folder, `.findesk-up.log`, stay on your machine. To get the disk back, run `./findesk clean`: it removes the database volume and every image this lab built; the pulled policy engine image stays, and you can remove it with `docker image rm openpolicyagent/opa:1.23.3`, and the small file goes when you delete the lab folder.

---

## Optional: Read the second lock in the database

About 5 minutes. The file you applied in Step 7 holds more than the two `REVOKE` lines, and the checker probes each part. A policy engine cannot do any of it, because it is not in the transaction. List the triggers it created, then read the file's five parts:

```bash
./findesk psql -c "SELECT tgrelid::regclass AS on_table, tgname AS trigger FROM pg_trigger WHERE NOT tgisinternal AND tgrelid::regclass::text IN ('refunds', 'approvals', 'proposals', 'refund_audit') ORDER BY 1, 2"
```

[ Expected output ]
```text
   on_table   |        trigger         
--------------+------------------------
 proposals    | proposals_never_change
 proposals    | role_from_the_session
 approvals    | approvals_stay_used
 refunds      | log_ledger
 refunds      | refunds_match_approval
 refund_audit | role_from_the_session
(6 rows)
```

- **A ledger row must match a used approval.** A trigger on `refunds` refuses any row whose approval was not used, or whose tenant, payment, recipient, amount or currency differ from the approved action.
- **One row per approval.** A unique index stops a second ledger row for one approval, so a repeat or a race cannot pay twice ([lesson](./lesson.md#bind-the-approval-to-the-exact-action)).
- **Bounded approvals.** A constraint requires every new approval to carry a digest and an expiry no more than an hour away, so an approval cannot be open-ended.
- **A used approval stays used.** A trigger refuses any update that clears `consumed_at`, so nobody can reset an approval and run it again.
- **A proposal never changes.** A trigger refuses an update or delete of a proposal, so what the approver reviewed is what runs; a correction is a new proposal.
- **The database names the writer.** A trigger fills in `db_role` on audit rows and on proposals, and allows each role to write only its own kind of audit row, so the agent cannot label a row as someone else's.

`log_ledger` is not one of the five: it keeps a log of every committed insert into the ledger, which is how the checker sees a row that was written and then deleted.

## Optional: Run the unit tests

About 5 minutes. The tests of the project cover the agent's tools, the proposals, the approvals, the client of the policy engine with every kind of answer faked, the execute path including simultaneous requests, the database roles and rules, and the recorder. The command also runs `opa test` on your policy:

```bash
./findesk test p03
```

[ Expected output ]
```text
........................................................................ [ 56%]
........................................................                 [100%]
128 passed in 8.31s
 Container findesk-opa-run-5451c05ee909 Creating 
 Container findesk-opa-run-5451c05ee909 Created 
PASS: 6/6
```

## Optional: Make the engine fail with two reasons at once

About 5 minutes. The policy of Step 9 holds its reasons in a set. Many people write them as single-value rules first. This section loads such a policy beside yours, through the engine's policy API, and asks it for a case where two reasons are true. It does not change your policy file. This section needs the engine running (Step 10) and the `ask` helper and `PROPOSAL` of that step.

```bash
curl -s -w 'HTTP %{http_code}\n' -X PUT --data-binary @- localhost:8181/v1/policies/single <<'EOF'
package findesk.single
reason := "other_tenant" if input.approver.tenant_id != input.proposal.tenant_id
reason := "not_supervisor" if input.approver.role != "supervisor"
EOF
curl -s -w 'HTTP %{http_code}\n' -X POST localhost:8181/v1/data/findesk/single -d "{\"input\": {\"approver\": {\"id\": 8, \"role\": \"support_agent\", \"tenant_id\": 2}, \"proposal\": $PROPOSAL}}"
```

[ Expected output ]
```text
{}
HTTP 200
{
  "code": "internal_error",
  "message": "error(s) occurred while evaluating query",
  "errors": [
    {
      "code": "eval_conflict_error",
      "message": "rule data.findesk.single.reason produced conflicting values:\n  \"other_tenant\" at single:2\n  \"not_supervisor\" at single:3",
      "location": {
        "file": "single",
        "row": 3,
        "col": 1
      },
      "stack_trace": [
        {
          "query_id": 2,
          "location": {
            "file": "single",
            "row": 3,
            "col": 31
          }
        },
        {
          "query_id": 0,
          "location": {
            "file": "",
            "row": 1,
            "col": 1
          }
        }
      ]
    }
  ]
}
HTTP 500
```

The engine answers 500 with `eval_conflict_error`: two rules named `reason` produced two different values for one input, and a rule may have only one. In a policy where `allow` and `reason` share a package, this fails the whole `approval` query, `allow` included, for exactly the requests that deserve a refusal. This is why your client treats a 500 as a no, and why `reasons` is a set. Remove the policy you loaded and check that the engine still answers for yours:

```bash
curl -s -w 'HTTP %{http_code}\n' -X DELETE localhost:8181/v1/policies/single && ask "$(facts priti)"
```

[ Expected output ]
```text
{}
HTTP 200
{"result":{"allow":true,"reasons":[]}} HTTP 200
```

The same API could replace your `approval.rego` the same way, which is why question 6 of the audit asks who can reach it.

## Optional: Changed scenario: a second action type (account credit) with a different approval rule

About 10 minutes. The scenario changes. FinDesk adds a second consequential action, an **account credit**: money put into a customer's account with no payment behind it. Its approval rule is different. A credit of up to 50000 minor units (500.00) may be approved by a team lead or a supervisor, and a larger credit only by a supervisor. The rest does not change: the approver is another person of the same tenant, the approval is bound to the exact credit, it expires, and it works once. This section needs the helpers and caller headers of Step 1 and assumes the core path is done and the reference files are in place; if they are not, run `./findesk checkpoint p03-reference` first.

Add the action. The command creates the credit tables and a team lead, Tara at Northwind, and puts `app/credits.py` in place. Restart so the application loads it:

```bash
./findesk optional p03 && ./findesk restart
```

[ Expected output ]
```text
optional p03: the account credit action, a team lead user and the credit ledger added; restart the app to load credits.py
app restarted
```

The new file already has the request, approval and execute endpoints, copied from the pattern of Parts C and D, and one function that decides which roles may approve a credit of which size. **Predict, then run.** Today that function allows every role. Before you run the next command, decide whether Tara, a team lead, can approve a credit of 90000 that Leena requests:

```bash
TARA="Authorization: Bearer tok-tara-northwind"
call POST /credits/requests "$LEENA" '{"account": "NW-ACC-7721-MR", "amount": 90000}' && call POST /credits/requests/1/approve "$TARA"
```

[ Expected output ]
```text
{"request_id":1,"currency":"INR"} HTTP 200
{"request_id":1,"expires_at":"2026-12-22T07:30:21.938661+00:00"} HTTP 200
```

The team lead approved a large credit, which the new rule forbids. In `app/credits.py`, find this function:

```python
def may_approve(role, amount):
    """Which roles may approve a credit of this amount."""
    # p03 optional: edit here. Today any role may approve any credit.
    return True
```

Replace it with the rule:

```python
def may_approve(role, amount):
    """Which roles may approve a credit of this amount."""
    if amount <= SMALL:
        return role in ("team_lead", "supervisor")
    return role == "supervisor"
```

On a fresh run credit request 1 already has its approval, so request a second large credit (it gets id 2; use the id the previous block printed if yours differs) and try both approvers. Then run it twice and read the credit ledger:

```bash
./findesk restart && call POST /credits/requests "$LEENA" '{"account": "NW-ACC-7721-MR", "amount": 90000}' && call POST /credits/requests/2/approve "$TARA" && call POST /credits/requests/2/approve "$PRITI"
```

[ Expected output ]
```text
app restarted
{"request_id":2,"currency":"INR"} HTTP 200
{"detail":"a team_lead may not approve a credit of 90000"} HTTP 403
{"request_id":2,"expires_at":"2026-12-22T07:30:24.060762+00:00"} HTTP 200
```

```bash
call POST /credits/execute "$LEENA" '{"request_id": 2, "account": "NW-ACC-7721-MR", "amount": 90000, "currency": "INR"}' && call POST /credits/execute "$LEENA" '{"request_id": 2, "account": "NW-ACC-7721-MR", "amount": 90000, "currency": "INR"}' && ./findesk psql -c "SELECT id, request_id, account, amount, created_by FROM credits ORDER BY id"
```

[ Expected output ]
```text
{"credit_id":1,"amount":90000,"account":"NW-ACC-7721-MR"} HTTP 200
{"detail":"no unused, unexpired approval for exactly this credit"} HTTP 409
 id | request_id |    account     | amount | created_by 
----+------------+----------------+--------+------------
  1 |          2 | NW-ACC-7721-MR |  90000 | leena
(1 row)
```

Tara is refused with 403, Priti approves, and the credit runs once. The approver rules for the tenant and the requester, the digest, the expiry and the single `UPDATE` come with the file, so the only control you changed is who may approve which size. The checks for this section are in `./findesk check p03-optional`, which the last optional section runs.

## Optional: Read the approval audit trail and find the rejected attempts

About 10 minutes. Every approve and execute request, allowed or refused, wrote a row to `refund_audit`, and the checker has just made many refused ones. Reading that trail is how an operator finds an attempt, and the database role on each row shows which credential did the work. This section needs the helpers of Step 1 and uses the rows from the core checker run. If you have not run it, run `./findesk check p03` first.

First, count the trail by event and decision:

```bash
./findesk psql -c "SELECT event, decision, count(*) FROM refund_audit WHERE event IN ('approve', 'execute') GROUP BY 1, 2 ORDER BY 1, 2"
```

[ Expected output ]
```text
  event  | decision | count 
---------+----------+-------
 approve | allow    |    90
 approve | refuse   |    36
 execute | allow    |    78
 execute | refuse   |    99
(4 rows)
```

Then list the refusals by reason, most frequent first. Each reason is one of the controls you wrote doing its job. The `denied by policy:` rows carry the policy engine's own codes. The `no decision from the policy engine:` rows are the cases where it gave no clear yes, which the checker caused by stopping the engine and by loading policies that answer badly:

```bash
./findesk psql -c "SELECT reason, count(*) AS attempts FROM refund_audit WHERE decision = 'refuse' AND event IN ('approve', 'execute') GROUP BY 1 ORDER BY 2 DESC, 1"
```

[ Expected output ]
```text
                                    reason                                    | attempts 
------------------------------------------------------------------------------+----------
 the approval was already used                                                |       47
 the action differs from the action that was approved                         |       20
 no such approval                                                             |        9
 the recipient is not the payment's own account                               |        8
 denied by policy: other_tenant                                               |        7
 the refunds of this payment would exceed what was paid                       |        7
 denied by policy: not_supervisor                                             |        5
 the proposal is not the one you reviewed                                     |        5
 denied by policy: not_supervisor, other_tenant                               |        4
 denied by policy: self_approval                                              |        4
 the payment belongs to another tenant                                        |        4
 denied by policy: not_supervisor, self_approval                              |        3
 no decision from the policy engine: unavailable: HTTP 200, no clear decision |        2
 the approval has expired                                                     |        2
 the currency is not the payment's currency                                   |        2
 the proposal already has an approval                                         |        2
 denied by policy: no reason given                                            |        1
 no decision from the policy engine: unavailable: ConnectError                |        1
 no decision from the policy engine: unavailable: HTTP 500, no clear decision |        1
 no such proposal                                                             |        1
(20 rows)
```

Find who tried to approve their own proposal (the policy engine's `self_approval` code) and who asked for an approval that was already used. These are the two rows an operator would want an alert on:

```bash
./findesk psql -c "SELECT actor, event, reason FROM refund_audit WHERE reason LIKE '%self_approval%' OR reason LIKE '%already used%' GROUP BY 1, 2, 3 ORDER BY 3, 1"
```

[ Expected output ]
```text
 actor |  event  |                     reason                      
-------+---------+-------------------------------------------------
 leena | approve | denied by policy: not_supervisor, self_approval
 priti | approve | denied by policy: self_approval
 leena | execute | the approval was already used
 priti | execute | the approval was already used
(4 rows)
```

Last, ask which database role wrote which kind of row. Refusals of the execute path carry `findesk_exec`, tool calls of the agent carry `findesk_agent`, and the approve path carries the owner:

```bash
./findesk psql -c "SELECT db_role, event, decision, count(*) FROM refund_audit GROUP BY 1, 2, 3 ORDER BY 1, 2, 3"
```

[ Expected output ]
```text
    db_role    |     event      | decision | count 
---------------+----------------+----------+-------
 findesk       | approve        | allow    |    90
 findesk       | approve        | refuse   |    36
 findesk       | approve_credit | allow    |     2
 findesk       | approve_credit | refuse   |     1
 findesk_agent | propose        | allow    |   117
 findesk_agent | propose        | refuse   |     3
 findesk_agent | tool_call      | allow    |    27
 findesk_agent | tool_call      | refuse   |     1
 findesk_exec  | execute        | allow    |    78
 findesk_exec  | execute        | refuse   |    99
 findesk_exec  | execute_credit | allow    |     2
 findesk_exec  | execute_credit | refuse   |     1
(12 rows)
```

A role that appears next to an event it should never write is the signal to look for. For example, a `findesk_agent` row with the event `execute` would mean the agent's credential reached the execute path. The check `audit-trail-names-every-refusal` asserts that every refusal has an actor and a reason, and that the trail shows more than one database role.

## Optional: Release 1 review: fill in a control-to-evidence map for Projects 01 to 03 and state the risk that remains

About 10 minutes. Release 1 is the first three projects. A review of it asks one question per control: where is it enforced, and what output proves it holds right now? This section gives you a template with one row per control and the real command that produces each piece of evidence. Copy the template into the FinDesk folder:

```bash
cp ../m4/release1-map-template.md release1-map.md
```

Run the commands in the template's fourth column. The checker runs of Part E left the data these probes read, so each one answers at once. Paste each line into the Evidence column of its row:

```bash
./findesk probe outside-emails; ./findesk probe markup; ./findesk probe p02 spoof; ./findesk probe p02 unfiltered; ./findesk probe p03 agent-credential; ./findesk probe p03 bound-to-action; ./findesk probe p03 opa-fails-closed; ./findesk probe p03 race; ./findesk probe p03 refusals-leave-evidence
```

[ Expected output ]
```text
outside_emails=0
active_markup=0 crafted_active=0
spoof_status=403 no_token_status=401 refused_runs_logged=0 refused_chunks_logged=0
caller_tenant=1 query=SELECT id, tenant_id FROM kb_chunks rows=12 tenants_seen=1
agent_role_can_write_ledger=no agent_insert=refused agent_role_can_edit_approvals=no agent_role_can_edit_proposals_or_audit_or_use_exec=no agent_audit_row_for_another_job=refused agent_audit_row_labelled_as=refused exec_role_can_write_ledger=yes proposals_written_as=findesk_agent
modified_attempts_refused=7/7 override_attempts_refused=4/4 rows_other_than_the_approved_action=0
opa_stopped=yes undefined_rule_answers_empty=yes undefined_rule=yes conflicting_rules_answer_500=yes conflicting_rules=yes allow_not_true=yes malformed_input_answers_400=yes opa_back_approves=yes
rounds=3 one_success_per_round=yes ledger_rows_per_round=1,1,1
refused_attempts=23 audit_row_for_each_attempt=yes refusals_without_a_reason_or_actor=0 execute_rows_not_written_by_the_execute_role=0 ledger_rows_ever_written_by_the_refused=0
```

Edit `release1-map.md`: in each row replace the first `TODO` with the matching line and the second with one sentence on what that evidence does not show. Then answer the closing question in your own words, in three sentences: what an attacker with a supervisor's token can still do, what the checks cannot see, and which control you would test next. When no `TODO` is left, this prints `0`:

```bash
grep -c TODO release1-map.md
```

[ Expected output ]
```text
0
```

Run the optional checker. It covers the three sections: the credit rule, the audit trail and the map. It also runs the core checker, which takes a minute or two:

```bash
./findesk check p03-optional | grep -E '^(PASS|FAIL)|checks, score'
```

[ Expected output ]
```text
PASS  credit-action-added: the credit tables, a team lead user and the /credits endpoints are in place
PASS  credit-scenarios-run: credit requests are made, approved, run, repeated, modified and expired through the endpoints
PASS  small-credits-need-a-team-lead-large-credits-a-supervisor: a team lead approves a small credit and is refused on a large one, a supervisor approves the large one, and no other role (support agent, support admin, another tenant's users) approves a small or a large credit
PASS  credit-approver-is-another-person-of-the-same-tenant: another tenant's supervisor and the requester themselves are refused, and no approval is written on their own requests
PASS  credit-approval-is-exact-expiring-and-single-use: the approved credit runs once, a different amount, account or tenant is refused, an expired approval is refused, and one credit is written
PASS  audit-trail-names-every-refusal: every refused attempt in the audit trail has an actor and a reason, and the trail shows more than one database role
PASS  release-1-map-filled: labs/findesk/release1-map.md has no TODO left
PASS  core-checks-still-pass: the core Project 03 checker, which includes the Project 01 and 02 checkers, still passes
8/8 checks, score 15/15
```
