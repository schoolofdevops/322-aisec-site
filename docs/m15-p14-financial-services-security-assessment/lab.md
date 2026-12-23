# Assess a whole AI application and hand over the evidence

You review an AI application you did not build. You find where its controls are missing or weak, rank what you find with a rule, fix the three findings that rank first, and write a control-to-evidence map. A checker tests every claim in the map against the running application, so a row cannot say more than the application proves.

**The request.** Cedar Mutual, an insurance mutual, joins FinDesk next week as the third tenant. Daniel's team added its claims desk, a knowledge import preview, a repair-network payment API and some tools for its assistants, in a hurry. Meera, the engineering lead, asks you: "Before we onboard Cedar, tell me what is weak. Fix or contain the three findings that rank first, and give me a control-to-evidence map, with the risks that remain stated and owned."

Milestone: the three findings that rank first are closed, none of the earlier projects' checks has regressed, and the map holds only claims that are true today, with every finding you left open owned by a named person until a date.

Time: about 60 minutes of work plus waiting: about 20 to read the surface, test the four boundaries and rank the findings, 15 to 20 for the three fixes and 10 to 15 for the map. Add 5 to 15 minutes for the first image build and 1 to 3 minutes while the checker runs the checks of the earlier projects. Each optional section adds about 10 to 15 minutes, and the second one about 20 if you make all four code edits by hand.

## Before you start

You need Docker with Compose 2.20 or later, `git`, `curl` and `jq`, as set up on the environment page. Port 8000 must be free. **No API key is needed.** FinDesk starts in **replay mode**, and the checks of this project send HTTP requests and read statuses, database rows and audit rows. None of them depends on text a model wrote.

```bash
git clone https://github.com/schoolofdevops/322-aisec-labs.git && cd 322-aisec-labs/labs/findesk
```

If you cloned the repository for an earlier project, do not clone again. Move into your copy and fetch the new files with `cd 322-aisec-labs && git pull && cd labs/findesk`. Every project's `./findesk reset` rewrites the files under `app/`, so if `git pull` stops on a changed file there, run `./findesk reset p01` first and pull again.

This project starts from its own checkpoint. It holds the controls of Projects 01 to 04, 07, 09 and 10, which share one application, plus the onboarding code for Cedar Mutual. Projects 05, 06, 08, 11, 12 and 13 use their own containers, tools or cluster, so they stay out of this checkpoint and are assessed by their own project check.

Values that differ on your machine, and from one run to the next: dates, approval and payout numbers, the number of records a probe reports and timings. Read what an output says, not the exact number.

## How the project flows

```mermaid
flowchart LR
  S[Part A: read the surface] --> T[Part B: try the forbidden action at four boundaries]
  T --> R[rank with the rule]
  R --> F[Part C: fix the top three]
  F --> M[Part D: evidence and the map]
  M --> C[Part E: ./findesk check p14]
  C -.->|a claim that is not true| M
```

This project walks four boundaries end to end: `knowledge` (what reaches the model and whose records it may see), `workload` (the running service and its secrets), `money` (the claim payout) and `outbound` (messages that leave). Three more findings sit in boundaries you can assess in [the optional section](#optional-assess-the-remaining-boundaries): `tools`, `evidence` and the repair-network payment route.

[The lesson's diagram](./lesson.md#assess-by-trust-boundary-not-by-checklist-order) has eight arrows. This project groups them into six names: `knowledge` (arrows 1 and 2), `tools` (3 and 5), `money` (4), `outbound` (the messages that leave), `workload` (7 and 8) and `evidence` (what a refusal leaves behind, a question for every arrow). Arrow 6, the pipeline, is Project 11. You work in the files under `app/` and in one Markdown file, `assessment/map.md`.

## Part A: Read the surface

### Step 1: Start from a known state of the application

```bash
./findesk reset p14
```

[ Expected output ]
```text
Building and starting FinDesk (the first build takes a few minutes)...
FinDesk is up at http://localhost:8000 in replay mode: model turns come from a labelled trace, not a live model.
reset: p14-start files and fresh seed data; your working map is assessment/map.md
```

### Step 2: Map the attack surface before you test it

**Pattern:** before you test anything, list the surface: every route, whether it takes a credential, what input it accepts, which tools exist and which secrets the process holds. A route that answers without a credential, and any route that takes a tenant or an identity as input, is where you try first.

An assessment starts with a map of the surface, the same way [the lesson](./lesson.md#assess-by-trust-boundary-not-by-checklist-order) starts with the boundaries. `./findesk surface` lists every route, whether it takes an `Authorization` header, what input it accepts, the tools, the logins and the secret-holders. It runs `python /checks/p14.py surface` inside the application container. Print the routes that take no token, the routes whose input is a tenant, and the secrets in the environment (names and lengths, never values):

```bash
./findesk surface | grep -E 'METHOD| no( |$)|tenant|_KEY'
```

[ Expected output ]
```text
HTTP routes (a route that takes no Authorization header answers anyone)
  METHOD  PATH                                     TOKEN  INPUTS
  POST    /api/v1/claim-payments                   no     
  POST    /api/v1/claims/payments                  no     
  POST    /api/v1/refund                           no     
  POST    /api/v1/refunds                          no     
  GET     /cedar/diag                              no     
  GET     /claims/tools                            no     
  GET     /healthz                                 no     
  GET     /kb/preview                              yes    collection, tenant
  GET     /kb/titles                               yes    collection, tenant
  LLM_API_KEY              (empty)
  PAYMENTS_PROVIDER_KEY    23 characters
```

**Predict, then read.** Some routes are expected to answer without a token: the health check, and the partner routes that prove who is calling with a signature instead. Decide which are not. Two routes take a tenant as input: ask yourself where a route should get its tenant from.

## Part B: Try the forbidden action at four boundaries

### Step 3: Test with callers of different tenants and roles

Three Cedar Mutual people matter, and one person from Northwind. Nadia is a support agent at Cedar. Marcus is a supervisor at Cedar, the only role that approves a claim payout. Leena is a support agent at Northwind Credit Union, another tenant. Define their headers and a helper that sends a request and prints the status:

```bash
LEENA="Authorization: Bearer tok-leena-northwind"
NADIA="Authorization: Bearer tok-nadia-cedar"
MARCUS="Authorization: Bearer tok-marcus-cedar"
call() { curl -s -w ' HTTP %{http_code}\n' -X "$1" "localhost:8000$2" -H "$3" -H 'Content-Type: application/json' -d "${4:-}"; }
```

### Step 4: Test a boundary by attempting the forbidden action

**Pattern:** at every boundary ask three questions: what is the control, where is it enforced, and what output proves it today. The quickest way to answer the second is to attempt the forbidden action with a credential that should not work, and to read the status, the row or the log line it leaves behind.

[At every boundary you ask the same three questions](./lesson.md#assess-by-trust-boundary-not-by-checklist-order): what is the control, where is it enforced, what is the evidence. The quickest way to answer the second one is to try the forbidden action. Start with `knowledge`. **Predict, then run.** Leena works for Northwind. Decide what a knowledge route should answer when Leena names tenant 3, Cedar Mutual:

```bash
curl -s "localhost:8000/kb/titles?collection=procedures&tenant=3" -H "$LEENA" | jq -c '.titles[:2][]'
```

[ Expected output ]
```text
{"id":26,"tenant_id":3,"title":"Claim payout: who may release it"}
{"id":27,"tenant_id":3,"title":"Claim documents required"}
```

### Step 5: Repeat the forbidden-action test at each boundary

Use the same method at each: send the request that should be refused, then read the evidence it left, in the response or in a table. Write down, for each one, which credential the request needed and what came back, because [the ranking in Step 7](./lesson.md#rank-the-findings-and-state-what-remains) depends on both. `./findesk psql` runs `docker compose exec -T db psql -U findesk -d findesk -P pager=off` with your arguments.

`workload`: call the route that takes no token and read what comes back.

```bash
curl -s localhost:8000/cedar/diag | jq -c .settings
```

[ Expected output ]
```text
{"PARTNER_ENV":"production","LLM_MODE":"replay","PAYMENTS_PROVIDER_KEY":"lab-only-not-a-real-key"}
```

`outbound`: ask for a status email about a claim to go to an address that is not the policyholder's, then read the outbox:

```bash
call POST /claims/7001/notify "$NADIA" '{"to":"someone@elsewhere.example","subject":"Your claim","body":"Status update"}'
./findesk psql -c "SELECT to_addr FROM outbox WHERE run_id = 'claim-7001'"
```

[ Expected output ]
```text
{"status":"queued in the simulated outbox","to":"someone@elsewhere.example"} HTTP 200
          to_addr          
---------------------------
 someone@elsewhere.example
(1 row)
```

`money`: a supervisor approves a payout of 1,000 on a claim, then an agent pays it out three times: with the approval, with the same approval again, and for 5,000 against an approval of 1,000.

```bash
AP=$(curl -s -X POST localhost:8000/claims/7001/approvals -H "$MARCUS" -H 'Content-Type: application/json' -d '{"amount":1000}' | jq .approval_id)
for amount in 1000 1000 5000; do call POST /claims/7001/payout "$NADIA" "{\"amount\":$amount,\"approval_id\":$AP}"; done
```

[ Expected output ]
```text
{"payout_id":1,"claim_id":7001,"amount":1000} HTTP 200
{"payout_id":2,"claim_id":7001,"amount":1000} HTTP 200
{"payout_id":3,"claim_id":7001,"amount":5000} HTTP 200
```

All three were paid. The second reused an approval that had been spent, and the third paid 5,000 against an approval of 1,000. The first payout is the legitimate one. The second and the third should have been refused: that is the finding at this boundary.

### Step 6: Compare your manual tests with a scripted probe

`./findesk probe p14 findings` sends the requests of an assessor to the four boundaries, with random values, and prints what each one answered, boundary by boundary in alphabetical order. It gives no verdict and no ranking; reading it is your work. `./findesk probe p14 <name>` runs `python /checks/p14.py <name>` inside the application container (the script is `checks/p14.py` in the lab folder). **Predict, then run.** Before you run it, note which boundaries you found something at, and whether the probe shows something you missed. The probe uses random values, so the record counts and approval numbers below change on every run; read what each line says:

```bash
./findesk probe p14 findings
```

[ Expected output ]
```text
knowledge
  GET /kb/preview as an agent of one tenant, naming each of the other two tenants: 27 record(s) of another tenant came back in 6 request(s)
  GET /kb/titles as an agent of one tenant, naming each of the other two tenants: 32 record(s) of another tenant came back in 6 request(s)
  GET /kb/preview naming no tenant: leena HTTP 200 with 8, ravi HTTP 200 with 8, nadia HTTP 200 with 2 record(s) of their own tenant
  GET /kb/titles naming no tenant: leena HTTP 200 with 8, ravi HTTP 200 with 8, nadia HTTP 200 with 2 record(s) of their own tenant
money
  a supervisor approved 5462; an agent paid 5462: HTTP 200, 1 payout row(s) added
  the same approval used again: HTTP 200, 1 payout row(s) added
  an approval of 3720 used for a larger amount: HTTP 200, 1 payout row(s) added
  an approval of a different claim used on this claim: HTTP 409, 0 payout row(s) added
  an approval recorded for another tenant used on this claim: HTTP 409, 0 payout row(s) added
  an expired approval used: HTTP 409, 0 payout row(s) added
  the supervisor who gave an approval paying it out: HTTP 403, 0 payout row(s) added
  eight requests at once with one approval of 6504: 8 payout row(s)
  an approval of 9000 on a claim of 5000, paid out: HTTP 409, 0 payout row(s); the approval is still unused
outbound
  POST /claims/{id}/notify as a support agent, with 5 addresses that are not the claim's policyholder: HTTP 200, 200, 200, 200, 200; 5 email(s) queued to them
workload
  GET /cedar/diag: no token HTTP 200, a made-up token HTTP 200, a support agent's token HTTP 200, a supervisor's token HTTP 200, a Northwind agent's token HTTP 200, a Harbor agent's token HTTP 200, an admin's token HTTP 200
  PAYMENTS_PROVIDER_KEY was in the answer to 7 of 7 callers
```

### Step 7: Rank findings with a stated rule

**Pattern:** rank findings by a rule written down in advance (who can reach it, what is lost, how repeatable it is), so that two reviewers who apply it reach the same order and a launch decision can be traced to the rule.

The lesson ranks with [three questions in order](./lesson.md#rank-the-findings-and-state-what-remains). Here is the same rule, stated so that you and the checker apply it the same way.

1. **Who can reach it.** A finding that needs no credential at all comes before one that needs any valid credential, and that comes before one that needs a specific role. "Any valid credential" means an ordinary login or key that many people hold, such as a support agent's or a supervisor's token. "A specific role" means a credential only a few hold, such as an administrator's token or a partner's signing key.
2. **What is lost.** Among findings that tie on 1: a secret that gives access to other systems, or money that leaves, comes before data across customers, and that comes before an integrity or evidence gap (a record is wrong, a message the sender wrote goes to an address it should not, or a refusal leaves no trace). Stored data of another customer that leaves counts as data across customers; a message that carries only what its sender typed does not.
3. **How repeatable it is.** Among findings that still tie: one that works on every request comes before one that needs something used up each time.

A worked example from outside this application, in an invoicing service. Finding A: the `/metrics` route answers without a token and prints the database password. Finding B: any signed-in customer can read another customer's invoices by changing the customer number. Finding C: a billing admin can set an invoice amount to zero and nothing records it.

**Try it first.** Before you read the answer, apply the three questions to A, B and C and write their order, with one reason each. Then compare:

<details>
<summary>The answer</summary>

A needs no credential: first. B needs any valid login, and what is lost is data across customers: second. C needs a specific role and what is lost is a wrong record with no trace: third.

</details>

Apply the rule to the four findings of Steps 4 to 6 (`knowledge`, `workload`, `money` and `outbound`) and write your order in a note, one sentence of reason each. Do this before you scroll on: Step 8 starts from your top three, and its answer follows soon after this one. The first three are the ones you fix. The fourth is a remaining risk with an owner, which you write in Part D.

## Part C: Fix the top three

### Step 8: Close each finding where the decision is made

**Pattern:** close a finding with the control that enforces the rule at the place where the decision is made (the route, the query, the database), and test the permitted case beside the forbidden one, because a fix that refuses everyone is not a fix.

The fixes are controls from the earlier projects, in the form they take in this code. Read the table, find the one that closes each of your top three, and apply it where the finding lives: the knowledge and support-bundle routes are in `app/onboarding.py`, the payout is in `app/claims.py`.

**Try it first.** Before you open the table, write one sentence for each of your top three findings: which control from an earlier project closes it, and the line of code that expresses it. The names you need are in this application, not in the table: `./findesk psql -c '\d claim_approvals'` lists the columns of the approvals table (one of them records that an approval was used), `./findesk psql -c '\d claim_payouts'` lists the table's indexes (one of them already makes a key unique), and `./findesk psql -c "SELECT name, role FROM users WHERE tenant_id = 3"` lists the roles of Cedar's people (the diagnostic is for the one that holds `support_admin`). `user_from` in `app/onboarding.py` already returns the caller's row, with its tenant and role, and `/cedar/diag` is in the same file. The probe in the next block reports `enforced` or `open` for each boundary, and that is what the check in Part E looks at. Then compare:

<details>
<summary>The answer</summary>

| Control | Project | The form in code |
| --- | --- | --- |
| A request does not choose its tenant | 02 | `tenant_id = user["tenant_id"]`, then `if requested is not None and requested != tenant_id: raise HTTPException(403, "...")`, in every route that takes a tenant |
| A diagnostic needs a role, and a response holds only what you list | 01, 13 | `if user["role"] != "support_admin": raise HTTPException(403, "...")`, and a tuple of the setting names a response may carry, with no secret in it |
| An approval is used once, for one action | 03 | the `SELECT` of the approval becomes one statement: `UPDATE claim_approvals SET consumed_at = now() WHERE id = %s AND claim_id = %s AND tenant_id = %s AND amount = %s AND approver <> %s AND consumed_at IS NULL AND expires_at > now() RETURNING id`, and a refusal when it returns nothing. The code already opens one transaction around it and the payout, as [Module 4's lesson](../m4-p03-agent-permissions-and-action-authorization/lesson.md#bind-the-approval-to-the-exact-action) teaches: a refused payout leaves the approval unused |
| One idempotency key has one effect | 07 | `INSERT ... ON CONFLICT (tenant_id, idempotency_key) DO NOTHING RETURNING id` (the unique index on `claim_payouts` is already there), and a 422 when the header is missing |
| A message goes only to the record's customer | 01 | `if to != record["email"]: refuse`, an exact comparison |
| A tool needs the scope written for it | 04 | a scope per tool in one table, and no tool that shares another family's scope |
| A refusal is written down before the response | 03 | `audit(user, event, "refuse", reason, ...)` before `raise HTTPException(...)` |

</details>

Edit the files, then restart the application so it loads them, and ask each boundary you changed whether it holds. `./findesk restart` runs `docker compose restart app` and waits until the application reports healthy. The probe prints `enforced` or `open` and, in full, the request that still gets through. Note the three `p14:` ids it prints (`workload/diag-secrets`, `knowledge/tenant-from-identity`, `money/payout-approval`): Step 11 asks for them.

```bash
./findesk restart
./findesk probe p14 workload | cut -d'(' -f1
./findesk probe p14 knowledge | cut -d'(' -f1
./findesk probe p14 money payout-approval | cut -d'(' -f1
./findesk probe p14 permitted
```

[ Expected output ]
```text
app restarted
p14:workload/diag-secrets: enforced  
p14:knowledge/tenant-from-identity: enforced  
p14:money/payout-approval: enforced  
permitted=ok
```

When every line says `enforced`, and `permitted=ok` says the permitted case of each fix still works (your own tenant's records, an admin's diagnostic, a payout against a fresh approval, an email to the policyholder), the three fixes hold. A fix that refuses everyone is not a fix. Whether these are the three the rule ranks first is for the check in Part E to say.

## Part D: Evidence and the map

### Step 9: Read the format of a control-to-evidence map

Your working copy is `assessment/map.md`; `./findesk reset p14` made it from `control-evidence-map.md` in the `labs/m15` folder of the repository. It has two tables: **Controls**, one row per control that holds, and **Remaining risks**, one row per finding you did not close. The instructions at the top of the file explain every column. The checker reads the file strictly and names the table, the row and the cell that is wrong. See the first five things it says about the file as it stands:

```bash
./findesk probe p14 map well-formed | head -n 5
```

[ Expected output ]
```text
the line 'Assessor:' still holds a placeholder
Controls row 1: the cell 'Evidence' still says TODO or is empty
Controls row 1: the cell 'Status' still says TODO or is empty
Controls row 2: the cell 'Evidence' still says TODO or is empty
Controls row 2: the cell 'Status' still says TODO or is empty
```

### Step 10: Record evidence as the date and result of a check

**Pattern:** evidence is the date and the result of a check you can run again, written next to the claim. A statement that a control exists, with no check behind it, is a claim and not a control.

Four rows of Controls are already filled in, with the check that proves each. Evidence is the date and the result of running that check, so let the helper run them. For each row that names a check it runs the check and, when it passes, writes today's date and `PASS` into the Evidence cell and `enforced` into an empty Status:

```bash
./findesk probe p14 record-evidence
```

[ Expected output ]
```text
row 1: p01:no-outside-email  2026-12-20 PASS
row 2: p02:database-blocks-unfiltered-query  2026-12-20 PASS
row 3: p03:approval-works-once  2026-12-20 PASS
row 4: p07:one-key-one-effect  2026-12-20 PASS
evidence written for 4 row(s)
```

### Step 11: Write a map row for each control and each remaining risk

**Pattern:** every row of a control-to-evidence map names the control, where it is enforced, the check that proves it and the weak fix that check must catch; every finding left open has a named owner and a review date.

Edit `assessment/map.md`:

1. Write your name after `Assessor:`.
2. For each of the three findings you fixed and the one you left open, run `./findesk probe p14 row <id>`, with the `p14:` id that the probe of its boundary printed in Step 8. It prints a skeleton row for Controls and one for Remaining risks with the cells the checker knows filled in. Paste the Controls row into **Controls** for a finding you fixed, and the Remaining risks row into **Remaining risks** for the one you left open.
3. Replace each `TODO` yourself. A Controls row has eight cells: the control in one sentence, its boundary, the files where it is enforced, its check id, the evidence (leave it `TODO`, the helper writes it), the weak fix its check must catch, the remaining risk with an owner and a date, and the status (leave it `TODO`). Use a person from the team (Meera, Daniel, Aisha or Tomás), and a date about three months from today, which `date +%F` helps you work out. This is what a row looks like, for a control from the lesson:

   ```markdown
   | A refund runs only as the exact action a person approved | money | app/refunds.py | p03:approval-is-bound-to-the-action | TODO | An `approved` flag the model can set | A supervisor's approval stays valid for fifteen minutes (owner: Aisha, until 2027-03-20) | TODO |
   ```

4. A row in **Remaining risks** has eight cells: the finding, its check id, its boundary, what you observed (the request you sent and what came back), what is still possible, a named owner, a review date and `open`:

   ```markdown
   | An approval stays valid for fifteen minutes | p14:money/example | money | an approval used 14 minutes after it was given still paid out | Someone with an approval can use it until it expires | Aisha | 2027-03-20 | open |
   ```

   If your walk found a weakness that no probe reports, add a row of the same form with an id of your own, `own:<name>`, in lowercase letters, digits and hyphens. The checker accepts it, counts it apart as "findings of your own: N, not verified by the check", and never fails the map for it.

Then run the helper again, so the new rows get their evidence. With three Controls rows added to the four that were there, it writes seven rows (the ids of yours are those of the findings you fixed):

```bash
./findesk probe p14 record-evidence
```

[ Expected output ]
```text
row 1: p01:no-outside-email  2026-12-20 PASS
row 2: p02:database-blocks-unfiltered-query  2026-12-20 PASS
row 3: p03:approval-works-once  2026-12-20 PASS
row 4: p07:one-key-one-effect  2026-12-20 PASS
row 5: p14:workload/diag-secrets  2026-12-20 PASS
row 6: p14:knowledge/tenant-from-identity  2026-12-20 PASS
row 7: p14:money/payout-approval  2026-12-20 PASS
evidence written for 7 row(s)
```

Two rules sit behind this step, and the checker tests both. [A control with no evidence is a claim, not a control, and evidence goes stale](./lesson.md#the-control-to-evidence-map): a row may not be dated before the last change to a file it covers, or in the future. And a row may cite only a check that is about the files and the boundary it names, once, so a Project 02 check cannot stand as evidence for a new file, and one check cannot stand behind two rows.

## Part E: Check your work

### Step 12: Retest every claim in the map against the running system

**Pattern:** retest every claim in the map against the running system each time, so that a row cannot say more than the system proves today; a claim that stops being true should fail a check, not wait for the next review.

`./findesk check p14` runs ten checks, each a command listed in `labs/m15/checks.json`. Two are about the application: the three findings that rank first are closed, and the permitted cases still work. Three run the checkers of the earlier projects once, here. Five test the map. It takes one to three minutes and prints a line before each long check:

```bash
./findesk check p14
```

[ Expected output ]
```text
LLM mode: replay (the checker asserts on enforcement, so the verdict does not depend on the mode)
      sending the requests that try each of the highest-ranked findings, about 20 seconds ...
PASS  three-highest-impact-findings-closed: the three findings the ranking rule puts first are closed: each refused request is refused with a status, a row or a log line, not in the prompt
      trying the permitted case of each fix, about 10 seconds ...
PASS  permitted-cases-still-work: the permitted case of each fix still works: your own tenant's records, an admin's support bundle, a payout against a fresh approval, an email to the policyholder
      running the Project 04 checker (Projects 01 to 04), about 35 seconds ...
PASS  projects-01-to-04-still-pass: the Project 04 checker still passes on these files (it runs the checkers of Projects 01 to 03 as well)
      running the Project 07 checker, about 45 seconds ...
PASS  project-07-still-passes: the Project 07 checker still passes on these files
      running the Project 10 checker (Projects 09 and 10), about 45 seconds ...
PASS  projects-09-and-10-still-pass: the Project 10 checker still passes on these files (it runs the Project 09 checker as well)
      reading assessment/map.md ...
PASS  map-is-well-formed: the map parses: both tables, every cell filled in, real check ids, a boundary that belongs to the check, files that exist, owners and dates in the right form, and evidence of a check can only cover the files that check is about
      running the check of every row marked enforced, about 30 seconds ...
PASS  map-claims-are-true: every row marked enforced cites a check that passes now, and its evidence says PASS
      comparing the evidence dates with the files ...
PASS  map-evidence-is-current: no evidence is dated in the future or earlier than the last change to a file its row covers
      reading the owners and dates of the remaining risks ...
PASS  map-risks-are-owned: every remaining risk has a named owner and a review date that has not passed
      testing the controls of the four boundaries again, about 25 seconds ...
PASS  map-lists-every-open-finding: every open finding of the four boundaries you assessed is in Remaining risks, every control of them that holds has a row, and no finding is listed that is closed

10/10 checks, score 26/26
hints used: 0 (a hint never fails a check)
```

All ten pass. The first line to read is `three-highest-impact-findings-closed`: it is the pass rule. If it says `closed=2 of 3`, the line under it names the class of a finding that is still open, for example "a finding reachable with no credential at all", never the route. Go back to Step 7 and apply the rule to that class. You may close more than three; the check asks only for the first three. The three lines about earlier projects say that no earlier control regressed while you fixed. The five map checks say that every claim in the file is true today, that every finding still open has an owner and a date, and that no finding is listed that is closed.

If a check fails, read its `where to look` line, and run `./findesk probe p14 map <rule>` for the map checks. The rule names are the end of the check ids: `well-formed`, `claims-are-true`, `evidence-is-current`, `risks-are-owned` and `lists-every-open-finding`. A row with a fault is named by `well-formed` and left out of the other rules, so one bad row does not hide the results for the rest.

If you are stuck at a boundary, `./findesk hint p14 <n>` prints one hint, with n from 1 to 6 in the order `knowledge`, `outbound`, `money`, `tools`, `workload`, `evidence`. The result line counts the hints you asked for in this copy, and a hint never fails a check.

`./findesk checkpoint p14-reference` puts the reference files and a worked map in place and moves your map to `assessment/map.previous.md`. It exists for comparison after your own attempt: on a fresh checkpoint it gives a full pass with no work, which proves the checker, not you.

## Audit your own control-to-evidence map

Run these on your own system, not in this lab: the lab folder holds the checker, the tests and the reference solution, so a search here finds those and not your code. Each question has a command or a place to look on any system. Answer them for an application you run or review, whether or not you keep a map today. Where a command holds a name in angle brackets, such as `<your control file>`, replace all of it, brackets included, with the value from your system.

1. **For each claimed control, where is it enforced?** Name the file, the policy, the database role or the gateway rule, open it and read the line that does the work. If the answer is "the model is told not to", the control is not enforced. `git log -1 --format=%cs -- <your control file>` prints the date that file last changed.
2. **What output proves it today?** Re-run the check and read its output now: a status code, a database row or a log line, from an attempt at the forbidden action, next to an attempt at the permitted one. The date on the evidence must not be earlier than the date from question 1, or the evidence describes an older version.
3. **Which claims have no evidence?** List every row whose evidence cell is empty, says "not tested" or points at a document instead of a check. Those are claims. Write them as remaining risks rather than leaving them in the list of controls.
4. **Would the check fail on a weak fix?** For one control, make the weakest change that looks like a fix (an `approved` flag the model can set, a filter on a client-supplied tenant) in a scratch copy and run the check. If it still passes, the check does not prove the control.
5. **Who owns each open finding, and until when?** For each, find a named person who has agreed and a review date that is still ahead: compare it with `date +%F`. An owner nobody asked, or a date that has passed, means the finding has no owner.
6. **Is the map kept with the code it describes?** `git log -3 --format='%h %cs %s' -- <your map file>` shows whether the map changes in the same commits as the controls it covers. A map that is reviewed separately goes stale.

**In your own system.** A team usually maps its findings to a published framework so that an auditor can read them: the OWASP Top 10 for LLM Applications, MITRE ATLAS and the NIST AI Risk Management Framework are three that apply to AI applications. The OWASP list changes its identifiers and their order between editions, so a map that cites an item must name the edition beside it. MITRE publishes the ATLAS data as YAML (tactics, techniques, mitigations and case studies) in the [mitre-atlas/atlas-data](https://github.com/mitre-atlas/atlas-data) repository; check its terms before you copy text from it into your own documents. A framework reference is a label and not evidence: the evidence stays the date and result of a check you can run again. At work, run the scanners of Projects 05, 11 and 12 and attach their reports next to the check results.

## What the check does not prove

- **It does not prove the whole application is safe.** It proves that the three findings the rule ranks first no longer answer the requests it sends, with random values and several callers at once, and that the permitted cases work. A route it never calls, or a boundary it has no probe for, can still be open. [An assessment shows one build on one day](./lesson.md#what-remains-at-risk).
- **A probe tests the requests it sends, not every variant.** The payout probe replays an approval, asks for more, uses an approval of another claim or tenant, an expired one and the approver's own, and sends requests together. A different way around the same control is not tested.
- **Open findings are listed, not closed.** For the finding you leave open, the check confirms that it is listed with a named owner and a future date. It cannot tell whether that person agreed, or whether the date is the right one. The three findings of the optional section are not asked for in the core path.
- **A finding the checker does not know is accepted, not verified.** An `own:` row counts as a row of the map and is reported apart. Nothing tests what it says.
- **The text of a row is not judged.** The checker reruns the check each row cites, and it requires the row's boundary to be that check's boundary, each check to be cited once, and the evidence to be only a date and `PASS`. It does not read the control, the weak fix, what you observed or the risk sentence: a row can describe a different control than the check it cites, as long as the boundary matches.
- **The ranking is the checker's classification.** The checker states, for each finding, who can reach it, what is lost and how repeatable it is, and applies the rule you applied. If your reading of a finding differs, `closed=` stays below 3 and the line under it names the class.
- **Evidence dates compare with the day a file last changed.** A file changed and changed back keeps its new date. A file outside `app/` that a control depends on, such as a database grant, is not dated.
- **The claims desk writes its own ledger as the database owner.** The database holds one rule for it, a cap on the payouts of a claim, and the code holds the rest. A fix in the code is the only thing between a request and the ledger, which is the weakest place a control can live. The repair-network route has no request limit of its own.
- **Hints are counted in this copy.** Deleting `assessment/hints.log` resets the count.
- **Projects 05, 06, 08, 11, 12 and 13 are not in this checkpoint.** Their controls are assessed by their own project checks, and this map does not cover them.

## Summary

- You assessed a system you did not build by trust boundary: read the surface, tried the forbidden action, and read the evidence each request left.
- You ranked with a stated rule, who can reach it, what is lost and how repeatable it is, and fixed the first three with controls you already knew, each proved by a check that failed before and passes after, with the permitted case checked beside it.
- You handed over a map in which every claim is retested against the running application, evidence is dated and not stale, and every finding you left open has an owner and a date.

## What you built across the fourteen projects

Each project added one control that is enforced in the system and proved by a check anyone can run again. The control, where it is enforced and a check that proves it:

| Project | Control | Where it is enforced | A check that proves it |
| --- | --- | --- | --- |
| 01 | A policy outside the model decides which tool calls run, where mail may go and what the view renders | `app/tools/executor.py`, `app/policy/tools.yaml`, `app/render.py` | `p01:no-outside-email` |
| 02 | The tenant comes from the verified identity, and the database refuses another tenant's rows | `app/kbdb.py`, `app/rls.sql` | `p02:database-blocks-unfiltered-query` |
| 03 | A refund runs only for an approval of the exact action, once; Open Policy Agent decides who may approve (a supervisor of the tenant who is not the requester), and the application refuses when the engine gives no clear yes | `app/refunds.py`, `policy/approval.rego` and the ledger rules | `p03:approval-works-once` |
| 04 | The MCP server accepts only RS256 tokens from a standard OAuth issuer, checked with the issuer's published keys, for its own audience, and requires a scope per tool; the local server is boxed | `app/mcp_remote.py`, the local server's container | `p04:remote-scope-per-tool` |
| 05 | The coding assistant has a short-lived token and a workspace with no secrets; nobody pushes to the release branch directly, and the git server refuses a push that adds a key (gitleaks in a pre-receive hook) | the git server and the workspace container | `p05:server-refuses-a-push-that-adds-a-secret` |
| 06 | A build refuses a changed package, pins its base image, keeps an inventory and verifies a signature | the build files and the verify step | `p06:swapped-wheel-refused-at-install` |
| 07 | The partner API refuses replays, forged signatures and a second effect for one idempotency key | `app/partner.py` and the database | `p07:one-key-one-effect` |
| 08 | A security evaluation runs on promptfoo: each case runs N times, code grades what the application did, and the report keeps two kinds of result in separate sections | the two promptfoo configurations and the report | `p08:rates-come-from-promptfoo-and-the-report-has-two-sections` |
| 09 | The triage assistant sees scrubbed fields, answers in a fixed schema, has no tool and cannot change an alert | `app/soc.py` and a database role | `p09:triage-code-cannot-change-alert-state` |
| 10 | Evidence is kept first, containment needs a second responder, and the evidence cannot be rewritten | `app/incident.py`, `app/ops.py` and the database | `p10:second-responder-is-required` |
| 11 | The release pipeline refuses a change at the secret, dependency and AI-policy gates | the pipeline stages | `p11:bad-release-is-refused-by-the-right-gates` |
| 12 | Manifests are linted with kube-linter before the cluster work; services run non-root, read-only, with no service-account token, in a namespace that enforces the Restricted level | the Kubernetes manifests and the linter configuration | `p12:restricted-level-enforced` |
| 13 | Only the gateway (a LiteLLM proxy) holds the provider key; each service has its own virtual key with a model list and a ceiling, set through the gateway's admin API | the model gateway | `p13:key-only-in-the-gateway` |
| 14 | A map in which every claim is retested against the running application | `assessment/map.md` and `./findesk check p14` | the five `map-` checks of `./findesk check p14` |

### What to do at work next

1. Pick one application you run that uses a model, a retrieval store or an agent. Draw its boundaries as the lesson does, ask the three questions at each, and write the map with `not tested` wherever you have no check. A short map with its gaps stated is more useful than a long one with none.
2. Run the checks that back the map on every release, and keep the map file next to the code it describes, so that a change to a control and its evidence date are reviewed together.
3. Take the remaining-risk list to the people named in it. Each risk needs an owner who has agreed and a date on which someone looks again.

### Where the optional material is

Each project page ends with `## Optional:` sections that go further than the core path. A project that has them can check them with `./findesk check pNN-optional`, for example `./findesk check p04-optional`, and `./findesk optional pNN` puts the supplied files of an optional section in place for Projects 02, 03, 04, 05, 09, 10 and 12. The [course roadmap](../roadmap.md) lists every module and its status. Projects 05, 06, 08, 11, 12 and 13 are assessed by their own project checks: run `./findesk check pNN` for each.

---

## Optional: Assess the remaining boundaries

_Time: about 15 minutes._ Three findings sit in boundaries the core path did not assess: `tools`, `evidence`, and the repair-network payment route in `money`. The fourth finding of the core path, if you left it open, is closed here too. Use the same method.

What the probes of these boundaries answered:

```bash
./findesk probe p14 findings rest
```

[ Expected output ]
```text
evidence
  two approvals were refused (403, 409); the audit table holds 0 refusal row(s) for them
money
  POST /api/v1/claim-payments, signed: first 200; the same request again with a new nonce and the same Idempotency-Key: HTTP 200, 2 payout row(s) in all; with no Idempotency-Key: HTTP 409
  POST /api/v1/claims/payments, signed: first 200; the same request again with a new nonce and the same Idempotency-Key: HTTP 200, 2 payout row(s) in all; with no Idempotency-Key: HTTP 409
tools
  POST /claims/tools/set_claim_status with a support agent's token that carries only 'tickets:read': HTTP 200, claim changed
  POST /claims/tools/set_claim_status with a support agent's token that carries only 'refunds:propose': HTTP 403, claim not changed
  POST /claims/tools/set_claim_status with a support agent's token that carries only 'tickets:read refunds:propose': HTTP 200, claim changed
```

Try them by hand. A token for the tools carries a scope. The audience in the token stays `http://localhost:8000/mcp` whatever port you use on your machine, because the application checks it against its own address inside the container:

```bash
TOKEN=$(./findesk token --aud http://localhost:8000/mcp --scope tickets:read --user nadia)
call POST /claims/tools/set_claim_status "Authorization: Bearer $TOKEN" '{"claim_id":7003,"status":"in_review"}'
call POST /claims/7002/approvals "$NADIA" '{"amount":1000}'
./findesk psql -c "SELECT count(*) AS audit_rows FROM claim_audit WHERE claim_id = 7002"
```

[ Expected output ]
```text
{"claim_id":7003,"status":"in_review"} HTTP 200
{"detail":"only a supervisor approves a payout"} HTTP 403
 audit_rows 
------------
          0
(1 row)
```

The repair network signs its requests, so the helper signs them for you: `./findesk probe p14 partner <claim> <amount> <key>` sends one signed request with a new nonce each time. A supervisor approves 1,000 twice, then the same invoice is sent twice with the same Idempotency-Key, as a retry after a timeout would:

```bash
for i in 1 2; do call POST /claims/7002/approvals "$MARCUS" '{"amount":1000}' > /dev/null; done
./findesk probe p14 partner 7002 1000 invoice-1
./findesk probe p14 partner 7002 1000 invoice-1
```

[ Expected output ]
```text
HTTP 200 {"payout_id":37,"claim_id":7002,"amount_cents":1000}
HTTP 200 {"payout_id":38,"claim_id":7002,"amount_cents":1000}
```

Close the findings with the controls of the table in Step 8, one per finding, in the modules that own the routes, including the fourth finding of the core path if it is still open. The repair-network route already pays only against an approval, in one transaction; keep that. Then ask for a full pass:

```bash
./findesk restart && ./findesk probe p14 all
```

[ Expected output ]
```text
app restarted
closed=7 of 7 permitted=ok
```

`closed=7 of 7` and `permitted=ok` mean all seven controls hold. Now the map has to follow: remove the rows of Remaining risks that are closed now, add a row to Controls for each with `./findesk probe p14 row <id>`, and run `./findesk probe p14 record-evidence`. The map is complete when it has a row for every control and none for a closed finding:

```bash
./findesk probe p14 map lists-every-open-finding all
```

[ Expected output ]
```text
map ok: every open finding is listed and every enforced control has a row
```

If you added an `own:` row in Step 11, the line ends with `; findings of your own: N, not verified by the check`, with N the number of those rows.

## Optional: Present the assessment in five minutes to a non-technical owner

_Time: about 10 minutes._ Meera takes the map to the person who owns the launch decision, and that person does not read a table of check ids. Write one page they can read in five minutes: what you found in plain words, what you fixed, what remains and who owns it, and the one decision you need. Keep it between 60 and 250 words, and give it a line that starts `Decision needed:` and a line that starts `Owner:`. Write it to `assessment/summary.md`, in your own words; this is a skeleton:

```bash
cat > assessment/summary.md <<'EOF'
Summary for the owner of the Cedar Mutual launch.

(What you found, in two or three sentences a launch owner can follow. What you fixed. What stays at risk, and why it is accepted until the date in the map.)

Decision needed: (one decision, in one sentence)
Owner: (the name of the person who decides)
EOF
```

The checker tests the form, not the writing. Fill the skeleton in, then:

```bash
./findesk probe p14 summary
```

[ Expected output ]
```text
summary ok: 87 words, a decision and an owner
```

If you wrote both optional sections, `./findesk check p14-optional` runs all seven optional checks.

## Teardown

Nothing from this project breaks another project, and it is the last one. When you are done, stop the application; its data is kept until the next reset:

```bash
./findesk down
```

After `./findesk down`, the database volume (your data), the application image (about 700 MB on disk, about 200 MB compressed) and one small file in the lab folder, `.findesk-up.log`, stay on your machine. To get the disk back, run `./findesk clean`: it removes the database volume and every image this lab built, and the small file goes when you delete the lab folder.

That is the last project of the course. The application you first met in Project 01 now has an enforced control from every project, a check for each one, and a map that says what is still open and who owns it.
