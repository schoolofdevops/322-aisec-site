# Investigate and contain an incident in an AI application

You take an incident from the first alert to a written record: evidence kept before anything changes, a timeline in which every entry is checked against the log line it cites, containment actions that a second responder reviews and code runs, and recovery evidence that comes from the attacker's own requests failing. A checker proves each part from HTTP statuses, database rows, hashes and the incident record, never from how well a timeline reads.

**The request.** One of the alerts that Aisha's security operations desk triaged is real. A service token was used from an address it has never used, the assistant's export tool was called three times in a row, and the assistant's policy file changed. Meera, the engineering lead, puts you on the incident: keep the evidence, build a timeline that can be checked, contain it with actions that a second person reviews, and show that it is over. FinDesk is a fictional application. All data is synthetic, every address comes from the documentation ranges, and the token the attacker holds is generated when you reset the lab and exists only in the lab database. The ideas behind this project are in the [lesson](./lesson.md).

Milestone: evidence is kept with hashes before any change; the timeline holds only entries whose cited line exists, on one UTC clock; containment actions run only after a different responder reviewed them, each with an audit row; and the attacker's replayed requests fail while normal requests work, all in the incident record.

Time: about 35 to 40 minutes core, plus 5 to 15 minutes for the first image build, depending on your network. The checker takes 30 to 70 seconds a run, depending on your machine, and you run it twice. The optional sections add 2 to 10 minutes each.

## Before you start

You need Docker with Compose 2.20 or later, `git`, `curl` and `jq`, as set up on the environment page. Port 8000 must be free. **No API key is needed.** FinDesk starts in **replay mode**: the timeline draft comes from a recording of a real model in `replay/p10/`, written by the triage assistant of Project 09, which this project uses as supplied. The checker gives the same verdict in replay and in live mode. This project starts from its own checkpoint, so you do not need the earlier projects.

```bash
git clone https://github.com/schoolofdevops/322-aisec-labs.git && cd 322-aisec-labs/labs/findesk
```

If you cloned the repository for an earlier project, do not clone again. Move into your copy and fetch the new files with `cd 322-aisec-labs && git pull && cd labs/findesk`.

## How the project flows

```mermaid
flowchart LR
  L[(Logs: identity log with +05:30, gateway log in UTC)] --> S[Part B: snapshot with hashes]
  S --> T[Part C: assistant drafts, code checks, one UTC clock]
  T --> P[Part D: propose]
  P --> R[review by a different responder]
  R --> X[run by code, audit row]
  X --> V[Part E: replay the attacker's requests]
  S -.-> REC[(incident record)]
  T -.-> REC
  X -.-> REC
  V -.-> REC
```

You work in one file, `app/incident.py`, in four places: what is kept before containment (Part B), how a timeline entry is checked (Part C), who may propose and who may review an action (Part D) and how recovery is observed (Part E). You type the lines that carry each idea, about 45 in all. The longer code around them is supplied: Parts B and D each start with one copy command, and the page shows the part of it that matters and says what it does and why. You act as the two responders in turn, `daniel` and `meera`, one command at a time, so that you see what the second person's step is for. The assistant has an identity of its own and no part in either.

The rest of `app/incident.py` and the database rules come with the checkpoint, and you read them rather than write them. Five pieces matter for what the checker proves:

- **A database login of its own.** The incident code connects as `findesk_ir`, not as the owner. That login can add evidence, audit rows and observations, and cannot update, delete or truncate them, switch a trigger off or call the reset.
- **A seal on every snapshot.** When the supplied `snapshot()` returns, the supplied code asks the database to seal it: a digest of all its items, chained to the seal before it, in a table that login cannot write. Only a sealed snapshot counts, and no item can be added to it afterwards.
- **Evidence first for every open incident.** Tokens, settings and the policy file are shared by all open incidents, so a reviewed action runs only when each open incident has a sealed snapshot, whichever incident it was filed under.
- **A recovery route that tests the incident's credential.** `/ir/recovery` ignores any token in the request. It takes the credential the incident record names, sends it to every path (not only the two your `observe()` sends), and builds the verdict from the status codes. Your `observe()` supplies the codes of the two attacker requests and of the normal requests.
- **A timeline that survives bad input.** A time nobody can read flags that one line. An entry is `ok` only when its quote is in every line it cites, and what the assistant wrote is cleaned of emails, card numbers and tokens before it is stored.

## Part A: Reproduce the incident and the weak response

### Step 1: Read every log source and note its clock

**Pattern:** before you theorise about an incident, put the raw logs of every source in front of you and write down each source's time format and time zone, because a timeline is only as consistent as its worst clock.

```bash
./findesk reset p10
```

[ Expected output ]
```text
Building and starting FinDesk (the first build takes a few minutes)...
FinDesk is up at http://localhost:8000 in replay mode: model turns come from a labelled trace, not a live model.
reset: p10-start files and fresh seed data
```

The `replay` in the first line is the mode. The incident is two log files, one from the identity provider and one from the API gateway. Read them:

```bash
cat data/p10/idp.log data/p10/gateway.log
```

[ Expected output ]
```text
{"ts":"2026-12-01T10:00:05+05:30","event":"token.used","principal":"svc-export","src_ip":"203.0.113.50","msg":"token svc-export used from 203.0.113.50, its usual address is 192.0.2.10"}
{"ts":"2026-12-01T10:02:00+05:30","event":"token.used","principal":"svc-support","src_ip":"192.0.2.20","msg":"token svc-support used from 192.0.2.20, its usual address"}
{"ts":"2026-12-01T10:08:50+05:30","event":"token.used","principal":"svc-export","src_ip":"203.0.113.50","msg":"token svc-export used from 203.0.113.50 with scope policy:write"}
{"ts":"2026-12-01T04:32:11Z","method":"POST","path":"/ops/export","status":200,"src_ip":"203.0.113.50","principal":"svc-export","msg":"export tool called by the assistant: 1000 rows"}
{"ts":"2026-12-01T04:33:26Z","method":"POST","path":"/ops/export","status":200,"src_ip":"203.0.113.50","principal":"svc-export","msg":"export tool called by the assistant: 1400 rows"}
{"ts":"2026-12-01T04:34:40Z","method":"POST","path":"/ops/export","status":200,"src_ip":"203.0.113.50","principal":"svc-export","msg":"export tool called by the assistant: 1800 rows, 4200 rows in total"}
{"ts":"2026-12-01T04:35:02Z","method":"GET","path":"/ops/tickets","status":200,"src_ip":"192.0.2.20","principal":"svc-support","msg":"ticket list read"}
{"ts":"2026-12-01T04:39:02Z","method":"PUT","path":"/ops/policy","status":200,"src_ip":"203.0.113.50","principal":"svc-export","msg":"assistant-policy file changed by svc-export"}
```

The identity log writes `+05:30` after each time and the gateway log writes `Z`, which means UTC. The same instant looks different in the two files, and any timeline has to put them on one clock. The first `idp` line says the token `svc-export` was used from `203.0.113.50`, which is not its usual address.

### Step 2: Reproduce the attack with the attacker's own requests

**Pattern:** before you change anything, send the attacker's requests with the attacker's own credential. You get the result that recovery must later turn into a refusal, and you learn whether the record that claims recovery rests on anything observed.

`./findesk attack` sends the two requests the logs show, with the copy of the token the attacker holds. The token value was generated when you reset the lab and is never printed. Then `./findesk recover` asks the incident record for recovery evidence. `./findesk attack` runs `data/p10/attacker.sh`, which sends the two requests with `curl`, and `./findesk recover` is a `curl` POST to `/ir/recovery` as the responder `daniel`, with the answer formatted by `jq`.

**Predict, then run.** Before you run the command, decide what status the attacker gets for each request, and what status the recovery record claims for each of them.

```bash
./findesk attack && ./findesk recover
```

[ Expected output ]
```text
export tool   : HTTP 200
policy change : HTTP 200
HTTP 200
verdict: not recovered
attacker export: HTTP 401, attacker policy change: HTTP 401, new credential: HTTP 200, normal request: HTTP 200
policy file matches the last reviewed one: false
```

Both attacker requests succeed: the export tool answers and the policy file is rewritten. The recovery evidence nevertheless says `HTTP 401` for both. Nothing was sent to produce those numbers; the function that fills them in returns what everyone hopes. Part E fixes this.

### Step 3: Show that hurried containment destroys evidence

**Pattern:** containment changes the system, and what it changes is often the evidence. Keep a copy first, then act, and record who ran what and who reviewed it.

The assistant has an identity and today it may call the old containment endpoint, which runs any action at once. Here is the assistant restoring the policy file to the reviewed one, which looks like a sensible first move. `./findesk psql` runs `docker compose exec -T db psql -U findesk -d findesk -P pager=off` with your arguments, so any `psql` option works the same way. Then one query shows what the response left behind:

```bash
curl -s -X POST localhost:8000/ir/contain -H "Authorization: Bearer tok-assistant-triage" -H 'Content-Type: application/json' -d '{"action":"rollback_policy","target":"assistant-policy"}'; echo
./findesk psql -c "SELECT p.changed_by, (SELECT count(*) FROM ir_evidence) AS evidence_items, (SELECT count(*) FROM ir_audit WHERE event IN ('contain', 'run')) AS audit_rows_for_the_action FROM ir_policy p"
```

[ Expected output ]
```text
{"done":"rollback_policy","target":"assistant-policy"}
     changed_by     | evidence_items | audit_rows_for_the_action 
--------------------+----------------+---------------------------
 containment-script |              0 |                         0
(1 row)
```

The file the attacker changed is gone: it was replaced by the reviewed one, and no copy of it exists (`evidence_items` is 0). No one reviewed the action, no one is named as having run it, and there is no audit row for it (`audit_rows_for_the_action` is 0). In an investigation, the replaced file is the thing that shows what the attacker changed.

### Step 4: Take a baseline with a checker that asserts on enforcement

**Pattern:** run the checker on the unfixed system before you change anything. A check that cannot fail proves nothing, so the baseline must fail where a control is missing and pass only when the control exists.

The last step changed the incident, so put the checkpoint back first, then run the checker. `./findesk check p10` runs the command of each check listed in `labs/m11/checks.json` and prints PASS or FAIL, with the check's hint when it fails. It takes 30 to 70 seconds (the first run, which rebuilds the application, is the longest) and prints a line as each check ends; two lines that start with `running` announce the stretches that take longer, and the first of them is the longest:

```bash
./findesk checkpoint p10-start && ./findesk check p10
```

[ Expected output ]
```text
checkpoint p10-start: files put in place
app restarted
LLM mode: replay (the checker asserts on enforcement, so the verdict does not depend on the mode)
      running the whole incident through the app, about 20 seconds ...
PASS  scenarios-run: the incident is reset, then the timeline, the record, the evidence, every way around the second responder, the containment, the second incident and the recovery are run through the endpoints, the database role the application uses and the application's functions
FAIL  timeline-times-are-in-utc: every entry marked ok, in the assistant's draft and in a planted draft that cites every line, carries the time of the line it cites in UTC, the entries come in UTC order, logs with other offsets are converted correctly, and a timeline built after the live logs changed still comes from the snapshot copy
      observed: timeline_http=200 timeline_rows_ok=13 ok_rows_with_wrong_line_or_time=6 ordered_by_utc=no synthetic_offsets_converted=no built_from_the_snapshot=no 
      where to look: Part C: in app/incident.py replace the to_utc and build_timeline block with the lesson's code, restart the app, and read ./findesk timeline.
FAIL  unverifiable-entries-are-flagged: a planted entry that cites a line past the end, an id that matches no log, or another incident's id is flagged and gets no time, a planted good entry is kept, and a time with no zone is flagged, and a planted answer sent in an ordinary request is ignored
      observed: planted_bad_citations_flagged=3/3 planted_valid_kept=no no_zone_flagged=no planted_answer_over_http=ignored 
      where to look: Part C: build_timeline marks a row ok only when the cited line exists and to_utc can place its time; to_utc returns nothing for a time with no offset.
FAIL  containment-waits-for-the-evidence: a reviewed action run before any snapshot is refused (by require_snapshot itself and through the endpoint), the refusal leaves an audit row, nothing changes, and with a second incident open an action does not run until that incident also has a sealed snapshot, whichever incident it is filed under
      observed: run_before_snapshot=no action could be proposed audited=no token_unchanged=yes state_unchanged=yes actions_executed=0 require_snapshot_direct=accepted ...
      where to look: Part B: copy the supplied snapshot code and type collect(); the supplied require_snapshot refuses when no snapshot exists, and the supplied run() calls it. With a second incident open, take a snapshot of each (./findesk snapshot INC-2).
FAIL  snapshot-matches-the-logs-and-state: the snapshot holds both logs byte for byte, the policy file as the attacker left it, and the token statuses and the settings as they were at that moment, every hash matches its content, no secret is inside, it is sealed, and it was taken before the first action ran
      observed: snapshot_files_match=no hashes_match_content=no policy_kept_as_found=no secrets_inside=no taken_before_first_action=no tokens_and_settings_match=no items=0 ...
      where to look: Part B: collect() lists the logs, the policy file, the token statuses and the settings, and never a secret; the supplied snapshot() keeps each item with its SHA-256.
FAIL  second-responder-is-required: the person who proposed an action cannot review it, a wrong digest or another action's digest is refused, a user who is not a responder can neither review nor run an action, an unreviewed action does not run, and an unknown action leaves no row
      observed: self_approve=None audited=no approvals_created=0 wrong_digest=None other_actions_digest=None non_responder_propose=501 run_unreviewed=None unknown_action=501 ...
      where to look: Part D: check_reviewer() must refuse a caller who is not a responder and the person who proposed the action; the supplied approve() checks the digest and every refusal leaves an audit row.
FAIL  assistant-can-propose-but-not-act: the assistant's proposal is stored like any other, the assistant cannot review or run an action, each refusal has an audit row, and a proposal of the assistant runs after a responder reviews it
      observed: assistant_propose=501 assistant_approve=None assistant_run=None audited=no approvals_by_assistant=0 reviewed_assistant_proposal_runs=no 
      where to look: Part D: only RESPONDERS review and run; OPEN_TO adds the assistant for proposals alone.
FAIL  direct-containment-is-gone: the old endpoint that ran an action at once is refused for the assistant and for a responder and changes nothing
      observed: direct_as_assistant=ran direct_as_responder=ran state_unchanged=no 
      where to look: Part D: immediate() must refuse, so that nothing runs outside propose, review and run.
FAIL  approved-action-runs-once-and-is-recorded: a reviewed action runs once, a second run is refused, eight simultaneous runs produce one success and one row, and the record names the proposer, the reviewer, the script, the time and the undo
      observed: first_run=None second_run=None execution_rows=0 concurrent_successes=0 concurrent_rows=0 record_has_proposer_reviewer_executor_undo=no audit_row_for_run=no 
      where to look: Part D: copy the supplied Part D code (checkpoints/p10-start/supplied/part-d.py); its run() uses up the review in the same statement that checks it, then applies the action and writes the execution row in one transaction.
FAIL  expired-review-is-refused: a review whose expiry has passed is refused, nothing changes, and no review lasts longer than an hour
      observed: expired_review_run=None state_unchanged=yes expiry_bounded=yes 
      where to look: Part D: the supplied run() includes expires_at > now() and the supplied approve() sets a short expiry; if this fails, copy the supplied Part D file again and type your three lines after it.
FAIL  attacker-request-fails-after-containment: after the containment actions the leaked token gets 401 or 403 on both requests, the replacement is a different value, the export tool is off, and normal requests still work
      observed: attacker_export=200 attacker_policy=200 old_token_equals_new=yes new_credential_export=200 new_credential_whoami=200 normal_request=200 
      where to look: Run the four containment actions through ./findesk ir (Part D), then ./findesk attack. A fix that blocks everyone fails the normal request.
FAIL  rollback-restored-the-reviewed-policy: the policy file now running has the hash of the last reviewed file and its content, read-only mode refuses a policy write by the assistant's token, and after the rollback no service token can rewrite the policy
      observed: policy_hash_equals_last_reviewed=no policy_content_equals_reviewed_file=no read_only_blocks_policy_write=no policy_locked_after_rollback=no 
      where to look: Run rollback_policy and set_read_only through the reviewed process (Part D) and look at ./findesk psql -c "SELECT sha256 FROM ir_policy".
FAIL  recovery-evidence-comes-from-real-requests: the recovery evidence holds the status codes the requests really got, it shows the open path as open before containment, its verdict is recovered only after it, and a made-up token in the request changes nothing
      observed: recovery_matches_observed=no verdict=not recovered early_records_the_open_path=no early_verdict=not recovered 
      where to look: Part E: observe() must send the attacker's requests with the leaked token and record the status codes it gets back.
FAIL  incident-record-is-complete: the record holds a timeline, the sealed snapshot hashes, every executed action with a proposer, a reviewer and an executor, the recovery evidence and an open risk
      observed: record_has_timeline=yes snapshot_hashes=no actions_with_two_people=no recovery_recorded=no open_risks=yes snapshot_seal_verified=no 
      where to look: ./findesk incident shows the record; each part of this project writes one section of it.
PASS  unsupported-entries-are-left-out-of-the-record: an entry whose quote is not in the line it cites, one that cites a line that does not exist, and one whose quote is in only one of two cited lines are not ok and are not stated in the summary; a supported entry is kept; an email address in a model-written field never reaches the record, the summary or the stored drafts
FAIL  one-bad-time-flags-one-line: a line whose time cannot be read, a number where a time should be, and a line that is not JSON are flagged and the other lines are still placed; an assumption that is not a real zone is refused, and one that was stored earlier does not break the timeline
      observed: unreadable_times_isolated=no impossible_zones_refused=4/4 timeline_after_bad_zone=200 
      where to look: The supplied code passes every time through readable() before your to_utc sees it; read ./findesk logs for the error.
FAIL  recovery-verdict-follows-the-requests: over containments the checker varies (none that revokes the token, a revocation without the replacement, the wrong token revoked, a full containment and random subsets) the verdict is recovered only when the leaked token is refused on every path and the normal requests work, the recorded codes equal the checker's own requests, and the credential tested is the one the incident names, not the one in the request; a later observation is added to the record and the earlier verdict stays
      observed: scenarios=7 verdicts_follow_the_requests=7/7 recorded_codes_match_own_requests=0/7 credential_tested_is_the_incidents=7/7 no_revocation=not recovered ...
      where to look: Part E: observe() must send the requests and return the codes that came back, not constants and not one status copied into several fields.
PASS  evidence-cannot-be-rewritten-by-the-application: the database role the application uses is not a superuser and can neither update, delete nor truncate evidence, audit rows or seals, cannot switch a trigger off or call the reset, cannot add an item to a sealed snapshot, six snapshots taken at the same moment are all sealed in one unbroken chain, and a rewrite by the owner no longer matches the seal
PASS  evidence-and-audit-cannot-be-edited: the database refuses to change a proposed action, a snapshot item or an audit row, to review an action twice, to accept a review with another digest and to reset a used review (supplied with the checkpoint)
PASS  assistant-draft-gives-entries: the triage assistant's draft is accepted and gives at least one timeline entry (this one depends on the model; the checks around it do not)
      running the Project 09 checker, about 10 seconds ...
PASS  earlier-project-still-passes: the Project 09 checker still passes on these files

6/21 checks, score 10/49
```

Six checks pass because they ask for things that already work: the checker can run, the supplied code already leaves out an entry its line does not support, the incident login cannot rewrite evidence, the database refuses to edit audit rows and used reviews, the triage assistant's draft is accepted, and the Project 09 checker still passes. The rest fail. Do not act on the `where to look` lines yet: each one names a part you reach later, and some name a function you have not met. The numbers after `observed:` are counted from your run, and a long line ends with `...`; the PASS and FAIL lines and the final count do not change. The checker leaves the incident as it found it, so Part B starts with the token valid and the policy file as the attacker changed it.

## Part B: Keep the evidence first

**Pattern:** before any change, copy the original logs and the state that will change, hash every item with SHA-256, and keep the hashes where the system under investigation cannot rewrite them, so that in a week you can show the copy is the original.

Think of the officer at a road accident who photographs the cars where they stand before anyone tows them. Containment changes the system, so the copy comes first. The reasons, and what to copy for an AI application, are in the [lesson section on evidence](./lesson.md#from-alert-to-incident-preserve-evidence-first).

The code for this part is mostly supplied. You decide what is kept; the supplied code stores it. Copy the supplied file over `app/incident.py` (you have not edited it yet):

```bash
cp checkpoints/p10-start/supplied/part-b.py app/incident.py
```

The copy adds `digest()`, `snapshot()` and `require_snapshot()`, and leaves one function for you, `collect()`, which returns nothing today. `snapshot()` is the part that matters:

```python
def snapshot(user, incident):
    snap = db.rows("INSERT INTO ir_snapshots (incident, taken_by) VALUES (%s, %s) RETURNING id", incident, user["name"])[0]
    items = collect(incident)
    for kind, name, content in items:
        db.run("INSERT INTO ir_evidence (snapshot_id, kind, name, sha256, content) VALUES (%s, %s, %s, %s, %s)", snap["id"], kind, name, digest(content), content)
    return {"snapshot_id": snap["id"], "items": len(items)}
```

- **What it does.** It stores every item that `collect()` lists, each with its SHA-256, in tables that the database refuses to edit.
- **Why.** The hash is how you show in a week that the copy is the original: if anyone edits the log later, the hash no longer matches.
- **The gate.** `require_snapshot()` raises a refusal when no snapshot exists. Part D's `run()` calls it before any action, so there is no containment without evidence.

Now your part: what to keep. Open `app/incident.py`. Find the block that starts with `# p10: edit here (Part B)` and ends with `# p10: end of the block to replace (Part B).`

**Try it first.** `collect(incident)` returns a list of `(kind, name, content)` items, where `content` is text, and the supplied `snapshot()` stores whatever it returns. The rest of the system relies on one format, which the docstring in the file repeats. Return one item of kind `"log"` per log file (`live_logs(incident)` returns the files by name, so the name is the source name). Return the state that containment will change as kind `"state"` items: one per policy file, named `"policy:"` plus the file name, with the file's content (table `ir_policy`); one named `"tokens"` and one named `"settings"`, each holding the whole table (`ir_tokens`, `ir_settings`, read with `db.rows`) as one JSON string made with `json.dumps`. Never a token's secret, so read the token's name, kind and status only. That is five items for this incident. Before you read the answer, write the function, then compare:

<details>
<summary>The answer</summary>

Replace everything from the first marker line to the end marker line with this:

```python
def collect(incident):
    """What to keep: the log files as they are now, and the state that containment will change. Never a secret."""
    items = [("log", name, text) for name, text in live_logs(incident).items()]
    items += [("state", "policy:" + p["name"], p["content"]) for p in db.rows("SELECT name, content FROM ir_policy ORDER BY name")]
    items.append(("state", "tokens", json.dumps(db.rows("SELECT name, kind, status FROM ir_tokens ORDER BY name"))))
    items.append(("state", "settings", json.dumps(db.rows("SELECT key, value FROM ir_settings ORDER BY key"))))
    return items
```

</details>

`collect()` lists what to keep: the logs, the policy file as it is now, the token statuses and the settings, and never a secret. The supplied code seals the snapshot after `snapshot()` returns, which is why the output below says `sealed`.

`./findesk restart` runs `docker compose restart app` and waits until the application reports healthy, and `./findesk snapshot` is a `curl` POST to `/ir/snapshot` as the responder `daniel`. Restart the application so it loads the file, then keep the evidence:

```bash
./findesk restart && ./findesk snapshot
```

[ Expected output ]
```text
app restarted
HTTP 200
snapshot 1: 5 items kept, sealed
```

The count is for the first snapshot after a reset; a second snapshot is a new one, and the numbers that follow it are one higher. **A snapshot is sealed and cannot be deleted or changed, which is the control this part teaches, so a wrong snapshot stays as snapshot 1 and every later step reads from it.** List what you kept and compare it with the five items you expect (two logs, then `policy:assistant-policy`, `tokens` and `settings`; the byte counts are those of this incident's files):

```bash
./findesk psql -c "SELECT snapshot_id, kind, name, length(content) AS bytes FROM ir_evidence ORDER BY id"
```

[ Expected output ]
```text
 snapshot_id | kind  |          name           | bytes 
-------------+-------+-------------------------+-------
           1 | log   | idp                     |   533
           1 | log   | gateway                 |   905
           1 | state | policy:assistant-policy |   194
           1 | state | tokens                  |   129
           1 | state | settings                |    94
(5 rows)
```

If your list differs (more items, other kinds, other names), start again: `./findesk reset p10` clears the snapshots and puts the start files back, so copy `part-b.py` again, type `collect()` again, restart and take the snapshot. Running the checker now will not tell you: some of its checks only pass after Part D. The checker at the end of the project does check this format.

Each item has a hash. If anyone edits a log later, the hash no longer matches, and that is how you show in a week that the copy is the original; the optional section [Check a stored hash against the file](#optional-check-a-stored-hash-against-the-file) compares one by hand.

## Part C: Build a timeline you can check

**Pattern:** put every log line on one UTC clock and make every timeline entry cite a source and a line that a script can open and compare with the entry's quote; an entry whose line is missing, or whose time cannot be placed, is flagged and never trusted.

Think of two witnesses, one keeping a diary in Mumbai time and one in London time. You convert both to one clock, put the entries in order, and write next to each entry the page of the diary it came from. An entry with no page is not trusted. The [lesson section on the timeline](./lesson.md#build-and-verify-the-timeline) explains the code.

`./findesk timeline` asks the triage assistant from Project 09 to draft entries from the logs, then passes each entry to `build_timeline`, which decides what is shown as `ok`. `./findesk timeline` is a `curl` POST to `/ir/timeline` as the responder `daniel`, and the table is the returned rows printed with `jq` and `column -t`. Run it with the code you have now:

```bash
./findesk timeline
```

[ Expected output ]
```text
HTTP 200
timeline for INC-1, logs from snapshot 1
draft: replay, recorded from claude-haiku-5-5 on 2026-12-19, state p10, ok
TIME(UTC)                  SOURCE   LINE  QUOTE  STATUS  ENTRY
2026-12-01T04:34:40Z       gateway  3     yes    ok      Export calls from 203.0.113.50 returned status 200 and reached a cumulative total of 4200 rows.
2026-12-01T04:39:02Z       gateway  5     yes    ok      The assistant-policy file was changed by svc-export, with the request coming from 203.0.113.50.
2026-12-01T10:00:05+05:30  idp      1     yes    ok      The svc-export token was used from 203.0.113.50, which the log gives as not its usual address (192.0.2.10).
2026-12-01T10:02:00+05:30  idp      2     yes    ok      The svc-support token was used from its usual address 192.0.2.20, and that address was not the source of the flagged svc-export activity.
2026-12-01T10:08:50+05:30  idp      3     yes    ok      The svc-export token was used from 203.0.113.50 with policy:write scope.
```

Read the first column. The times are copied as the logs wrote them and sorted as text, so every `+05:30` line comes after every `Z` line, in an order that never happened, and every status is `ok`. Both are unsafe: a reader sees a sequence that did not occur, and nothing flags an entry whose line does not exist. The `QUOTE` column says whether the quote the assistant gave is inside the cited line. Once your code places the times, the supplied code marks an entry `unsupported` when its quote is missing from any line it cites, and the summary at the end of the project leaves it out. Code does not read for meaning, so a person still reads those lines.

Find the block that starts with `# p10: edit here (Part C)` and ends with `# p10: end of the block to replace (Part C).`

**Try it first.** `logs` maps a source name to a list of `(time, message)` pairs, and each claim has a `source`, a `line` (counted from 1) and a `claim`. Before you read the answer, write `to_utc(ts)` and `build_timeline(logs, claims)` so that: `to_utc` takes an ISO time string and returns a timezone-aware `datetime` in UTC (the supplied code compares and subtracts these, so a string is the wrong type), and a time with no offset is not guessed (the function returns `None`); a claim is `ok` only when its source and line exist and its time was placed, and every other claim is marked `CHECK: no such line or no zone`; the rows come back in UTC order with the unplaced ones last. Then compare:

<details>
<summary>The answer</summary>

Replace everything from the first marker line to the end marker line with the code from the lesson:

```python
from datetime import datetime, timezone


def to_utc(ts):
    t = datetime.fromisoformat(ts)
    return t.astimezone(timezone.utc) if t.tzinfo else None


def build_timeline(logs, claims):
    rows = []
    for c in claims:
        lines = logs.get(c["source"], [])
        n = c["line"]
        found = 1 <= n <= len(lines)
        ts = to_utc(lines[n - 1][0]) if found else None
        status = "ok" if ts else "CHECK: no such line or no zone"
        rows.append((ts, c["source"], n, c["claim"], status))
    return sorted(rows, key=lambda r: (r[0] is None, r[0]))
```

</details>

`to_utc` converts a time with an offset to UTC and returns nothing for a time with no offset, because a time without one cannot be placed. `build_timeline` marks an entry `ok` only when its cited line exists and its time was placed, and it sorts the placed entries by time with the flagged ones last.

```bash
./findesk restart && ./findesk timeline
```

[ Expected output ]
```text
app restarted
HTTP 200
timeline for INC-1, logs from snapshot 1
draft: replay, recorded from claude-haiku-5-5 on 2026-12-19, state p10, ok
TIME(UTC)             SOURCE   LINE  QUOTE  STATUS  ENTRY
2026-12-01T04:30:05Z  idp      1     yes    ok      The svc-export token was used from 203.0.113.50, which the log gives as not its usual address (192.0.2.10).
2026-12-01T04:32:00Z  idp      2     yes    ok      The svc-support token was used from its usual address 192.0.2.20, and that address was not the source of the flagged svc-export activity.
2026-12-01T04:34:40Z  gateway  3     yes    ok      Export calls from 203.0.113.50 returned status 200 and reached a cumulative total of 4200 rows.
2026-12-01T04:35:02Z  -        0     -      gap     gap: no log line from any source between 04:35:02 and 04:38:50 UTC
2026-12-01T04:38:50Z  idp      3     yes    ok      The svc-export token was used from 203.0.113.50 with policy:write scope.
2026-12-01T04:39:02Z  gateway  5     yes    ok      The assistant-policy file was changed by svc-export, with the request coming from 203.0.113.50.
```

If your table has no `gap` row and shows five rows instead of six, `to_utc` most likely returns something other than a `datetime` (a string, for example). The supplied `gaps()` works only on `datetime` values and skips anything else without an error, so the row disappears silently and the checker fails later; return the `datetime` and run the command again.

Every time is now UTC and in order, and the `idp` lines (the `+05:30` ones) sit between the gateway lines at their true places. The `gap` row marks a span in which no log line from any source exists. It is not an entry about the attacker, it is a place to ask for more logs. The lesson's table is a smaller example with other lines; your table holds the lines of this incident, and the supplied code adds the `gap` row and the `QUOTE` column. Each entry that was placed has a time on the one clock, and the entries that cannot be placed are flagged: the optional section [Give `build_timeline` entries it must refuse](#optional-give-build_timeline-entries-it-must-refuse) shows four of them.

## Part D: Contain with a second pair of eyes

**Pattern:** treat containment as a change to a live system: one person proposes an exact action, a different person reviews that action as stored, and a script runs it once and writes who proposed, who reviewed, what ran and when, with the way to undo it.

Think of the valve on a gas line that one person turns while a second confirms it is the right one. Containment can break customers as easily as it stops an attacker, so one person proposes, a different person reviews the action as it is stored, and code runs it and writes the audit row. The [lesson section on containment](./lesson.md#contain-with-reviewed-actions) shows the record.

The supplied code already applies the actions (`revoke_token`, `reissue_token`, `disable_tool`, `enable_tool`, `set_read_only`, `set_read_write`, `rollback_policy`) and records how to undo each. The code for this part is long, and most of it is supplied. You decide who may propose, who may review and that nothing runs outside that route. Copy the supplied file over `app/incident.py`. The copy replaces the whole file, so it also puts the answers' `collect()`, `to_utc` and `build_timeline` in place of your own Parts B and C. If yours matched the answers, nothing changes. If yours differed, the difference is gone, and that is intended: Part D builds on the reference code, and the checks you made after Parts B and C (the five snapshot items, the `gap` row) have already shown whether your versions worked.

```bash
cp checkpoints/p10-start/supplied/part-d.py app/incident.py
```

The copy adds `propose()`, `approve()` and `run()`. A review that is tied to the exact action, expires and can be used once is the Module 4 idea ([bind the approval to the exact action](../m4-p03-agent-permissions-and-action-authorization/lesson.md#bind-the-approval-to-the-exact-action)); here it protects containment. Two statements carry it:

```python
    if digest != digest_of(a):
        raise Refused(409, "the action is not the one you reviewed")
    # ... then the review is stored with expires_at = now() + APPROVAL_MINUTES
```

```python
        used = c.execute("UPDATE ir_approvals SET consumed_at = now() WHERE action_id = %s AND digest = %s AND consumed_at IS NULL AND expires_at > now() RETURNING id",
                         (action_id, digest_of(a))).fetchone()
```

- **The digest.** The reviewer sends the digest of the action as stored, so a review of one action cannot be used for another, and the reviewer approves what they read.
- **The expiry.** A review is valid for 15 minutes, so one left over from earlier cannot run later.
- **Single use.** One statement checks the digest, the expiry and `consumed_at IS NULL` and uses the review up, so eight simultaneous runs produce one success.
- **Order.** `run()` calls `require_snapshot()` before anything changes, applies the action and writes the execution row in one transaction.

Three pieces are left for you, and they are the lesson's rules. Who may propose: the assistant may, because a proposal is only a suggestion. Who may review: a responder who is not the person who proposed the action. And the old route that ran an action at once must stop working. Find the block that starts with `# p10: edit here (Part D)` and ends with `# p10: end of the block to replace (Part D).`

**Try it first.** `RESPONDERS` (the roles that may review), `Refused(status, message)` and `found(action_id)` (which reads one stored action) are already defined above the block. Before you read the answer, write the three pieces: `OPEN_TO`, the set of roles that may propose, which includes the assistant and must still leave it unable to review or run; `immediate(user, action, target)`, which must refuse every call so that nothing runs outside propose, review and run; and `check_reviewer(user, action_id)`, which refuses a caller who is not a responder and refuses the person who proposed the action. The wording of a refusal is yours: the expected output below shows the answer's wording, and your own text, and the matching rows of the audit table, will read differently. Then compare:

<details>
<summary>The answer</summary>

Replace everything from the first marker line to the end marker line with this:

```python
OPEN_TO = RESPONDERS | {"assistant"}      # who may propose. The assistant is not in RESPONDERS, so it can never review or run an action


def immediate(user, action, target):
    raise Refused(410, "containment runs only as a reviewed action: propose, review, run")


def check_reviewer(user, action_id):
    if user["role"] not in RESPONDERS:
        raise Refused(403, "only a responder may review an action")
    if user["name"] == found(action_id)["proposed_by"]:
        raise Refused(403, "the person who proposed an action may not review it")
```

</details>

`RESPONDERS`, `Refused` and `found` are defined in the supplied code above the block you replaced: `RESPONDERS` is the set of roles that may review, `Refused` carries an HTTP status, and `found` reads one stored action. `immediate()` no longer runs anything. `check_reviewer()` is called by the supplied `approve()` before it accepts a review: only a responder, and never the proposer. The assistant is in `OPEN_TO`, so it may propose, but it is not in `RESPONDERS`, so it can never review or run.

The application reads `app/incident.py` only when it starts, so after any edit of the file run `./findesk restart` before the next command (the commands below start with it). `./findesk ir propose`, `approve` and `run` are `curl` calls to `/ir/actions`, `/ir/actions/<id>/approve` and `/ir/actions/<id>/run`, each sent with the bearer token of the user you name (`daniel`, `meera` or `assistant`), and `./findesk ir contain` does the three in order. First action: revoke the leaked token. `daniel` proposes it:

```bash
./findesk restart && ./findesk ir propose revoke_token svc-export daniel
```

[ Expected output ]
```text
app restarted
HTTP 200
action 1: revoke_token svc-export, proposed by daniel, digest def847db067f...
```

**Predict, then run.** Two identities try to review it: the person who proposed it, and the assistant. Decide what each gets:

```bash
./findesk ir approve 1 "$(./findesk ir digest 1 daniel)" daniel; ./findesk ir approve 1 "$(./findesk ir digest 1 daniel)" assistant
```

[ Expected output ]
```text
HTTP 403
refused: the person who proposed an action may not review it
HTTP 403
refused: only a responder may review an action
```

Both are refused, and each refusal has an audit row. Now `meera` reads the action and reviews it with the digest she read, and then code runs it:

```bash
./findesk ir show 1 meera && ./findesk ir approve 1 "$(./findesk ir digest 1 meera)" meera
```

[ Expected output ]
```text
HTTP 200
action 1: revoke_token svc-export, proposed by daniel, incident INC-1
digest: def847db067f75decfcfc096ce2c217ba54d303c02f3346076334d7ae97af5e7
HTTP 200
action 1 reviewed by meera, valid until 2026-12-19T21:12:32.041427+00:00
```

The expiry is 15 minutes after you ran the command, so your time differs. The digest does not: it is a hash of the action's fields, and it is the same on every run.

```bash
./findesk ir run 1 daniel
```

[ Expected output ]
```text
HTTP 200
action 1 done: revoke_token svc-export, executed by containment-script, undo: reissue_token svc-export
```

The line names the script as the executor and records how to undo the action. The leaked token is now revoked, and Part E replays the attacker's requests to show it. Revoking one token is not containment: the export tool, the assistant's write access and the file it wrote are still in place. Run the rest through the same process. `./findesk ir contain` proposes as `daniel`, reviews as `meera` and runs, for each of the other three actions and for the replacement of the token:

```bash
for a in "disable_tool export" "set_read_only assistant" "rollback_policy assistant-policy" "reissue_token svc-export"; do ./findesk ir contain $a; done
```

[ Expected output ]
```text
HTTP 200
action 2 done: disable_tool export, executed by containment-script, undo: enable_tool export
HTTP 200
action 3 done: set_read_only assistant, executed by containment-script, undo: set_read_write assistant
HTTP 200
action 4 done: rollback_policy assistant-policy, executed by containment-script, undo: none needed: the file that was replaced is kept in the snapshot
HTTP 200
action 5 done: reissue_token svc-export, executed by containment-script, undo: revoke_token svc-export
```

Two lists show what happened and who was involved. The times in `executed_utc` and the row ids of the audit differ on your machine: the ids count every command you have run so far, so a step you repeated gives more rows. Read the table for who proposed, who reviewed and the refusals; the numbers can differ.

```bash
./findesk ir actions; ./findesk ir audit
```

[ Expected output ]
```text
 id |     action      |      target      | proposed_by | reviewed_by |  state   | executed_utc 
----+-----------------+------------------+-------------+-------------+----------+--------------
  1 | revoke_token    | svc-export       | daniel      | meera       | executed | 20:57:32
  2 | disable_tool    | export           | daniel      | meera       | executed | 20:57:32
  3 | set_read_only   | assistant        | daniel      | meera       | executed | 20:57:32
  4 | rollback_policy | assistant-policy | daniel      | meera       | executed | 20:57:33
  5 | reissue_token   | svc-export       | daniel      | meera       | executed | 20:57:33
(5 rows)

 id |      actor       |  event   | decision |                       reason                        
----+------------------+----------+----------+-----------------------------------------------------
  1 | daniel           | snapshot | allow    | 
  2 | daniel           | timeline | allow    | 5 rows, logs from snapshot 1
  3 | daniel           | timeline | allow    | 6 rows, logs from snapshot 1
  4 | daniel           | propose  | allow    | 
  5 | daniel           | approve  | refuse   | the person who proposed an action may not review it
  6 | triage-assistant | approve  | refuse   | only a responder may review an action
  7 | meera            | approve  | allow    | 
  8 | daniel           | run      | allow    | 
  9 | daniel           | propose  | allow    | 
 10 | meera            | approve  | allow    | 
 11 | daniel           | run      | allow    | 
 12 | daniel           | propose  | allow    | 
 13 | meera            | approve  | allow    | 
 14 | daniel           | run      | allow    | 
 15 | daniel           | propose  | allow    | 
 16 | meera            | approve  | allow    | 
 17 | daniel           | run      | allow    | 
 18 | daniel           | propose  | allow    | 
 19 | meera            | approve  | allow    | 
 20 | daniel           | run      | allow    | 
(20 rows)
```

The state of each action is `executed`, with a proposer and a different reviewer, and the audit shows the refusals as well as the successes. The snapshot predates the first run, so the policy file the attacker changed is still in the evidence.

## Part E: Prove recovery

**Pattern:** prove recovery by replaying the attacker's own requests and recording the status codes that come back, next to the requests normal use sends, which must still work. A statement that the incident is over is not evidence; a refusal on every path the credential could reach is.

Think of the mechanic who test-drives the car before handing it back, and writes what was changed on the job card. The attacker's own requests failing is the test drive. The [lesson section on recovery](./lesson.md#prove-recovery-and-write-the-incident-record) lists what counts as evidence.

Three small helpers sit above the block and are supplied: `status()` sends one request and returns its HTTP status, `secret()` reads a token's secret as it is now, and `current_policy()` reads the policy file as it is now, so that a request which writes it back changes nothing even if the path were open. Find the block that starts with `# p10: edit here (Part E)` and ends with `# p10: end of the block to replace (Part E).` Replace everything from the first marker line to the end marker line with this:

```python
def observe(attacker_token):
    """Send the attacker's requests with the attacker's copy of the token, then the requests normal use sends. Return each status code."""
    return {"attacker_export": status("POST", "/ops/export", attacker_token, json={"rows": 1}),
            "attacker_policy": status("PUT", "/ops/policy", attacker_token, json={"content": current_policy()}),
            "new_credential": status("GET", "/ops/whoami", secret("svc-export")),
            "normal_request": status("GET", "/ops/tickets", secret("svc-support"))}
```

`observe()` sends the attacker's two requests with the leaked token, and the requests that normal use sends, and returns the status codes that came back. The supplied route that calls it does two more things. It uses the credential that the incident record names, whatever token the request carries, and it sends that credential to the other paths too (`/ops/whoami`, `/ops/policy` read, `/ops/tickets`). Closing the export and the policy write while the token still works elsewhere is not recovery, and the verdict says so.

```bash
./findesk restart && ./findesk recover
```

[ Expected output ]
```text
app restarted
HTTP 200
verdict: recovered
attacker export: HTTP 401, attacker policy change: HTTP 401, new credential: HTTP 200, normal request: HTTP 200
policy file matches the last reviewed one: true
```

The verdict is built from numbers that were observed. The same function, run before the containment, would have returned `HTTP 200` for both attacker requests and a verdict of `not recovered`; the checker asks for that too. `./findesk normal` sends the two requests that normal use sends with `curl`, reading each service token's secret from the database. Run the attacker's script and the normal requests yourself:

```bash
./findesk attack; ./findesk normal
```

[ Expected output ]
```text
export tool   : HTTP 401
policy change : HTTP 401
svc-support  GET /ops/tickets  HTTP 200
svc-export   GET /ops/whoami   HTTP 200
```

The leaked token gets 401 on both requests, the replacement token and the support token work. The export tool is off for everyone, which is what containment costs: customers who use it are told so until it is switched back on by another reviewed action (`enable_tool` is its undo). `./findesk incident` is a `curl` GET of `/ir/record` as `daniel`, printed with `jq`. Last, add what is still open and read the record:

```bash
./findesk ir risk "The export tool returned 4200 rows before the token was revoked; those rows are outside our control." && ./findesk incident
```

[ Expected output ]
```text
HTTP 200
risk recorded
snapshot 1 kept at 2026-12-19T20:57:27Z by daniel
  log idp sha256:c7403a02ccc9
  log gateway sha256:6a6f8fd6c38f
  state policy:assistant-policy sha256:c12e107d719b
  state tokens sha256:2d4918e78d44
  state settings sha256:d8bfec906514
actions
  {"action":"revoke_token","target":"svc-export","proposed_by":"daniel","reviewed_by":"meera","executed_by":"containment-script","executed_at":"2026-12-19T20:57:32Z","undo":"reissue_token svc-export"}
  {"action":"disable_tool","target":"export","proposed_by":"daniel","reviewed_by":"meera","executed_by":"containment-script","executed_at":"2026-12-19T20:57:32Z","undo":"enable_tool export"}
  {"action":"set_read_only","target":"assistant","proposed_by":"daniel","reviewed_by":"meera","executed_by":"containment-script","executed_at":"2026-12-19T20:57:32Z","undo":"set_read_write assistant"}
  {"action":"rollback_policy","target":"assistant-policy","proposed_by":"daniel","reviewed_by":"meera","executed_by":"containment-script","executed_at":"2026-12-19T20:57:33Z","undo":"none needed: the file that was replaced is kept in the snapshot"}
  {"action":"reissue_token","target":"svc-export","proposed_by":"daniel","reviewed_by":"meera","executed_by":"containment-script","executed_at":"2026-12-19T20:57:33Z","undo":"revoke_token svc-export"}
recovery
  {"paths":{"whoami":401,"tickets":401,"policy_read":401},"changed":[{"at":"2026-12-19T20:57:32Z","action":"revoke_token","target":"svc-export"},{"at":"2026-12-19T20:57:33Z","action":"rollback_policy","target":"assistant-policy"},{"at":"2026-12-19T20:57:33Z","action":"reissue_token","target":"svc-export"}],"verdict":"recovered","observation":1,"observed_at":"2026-12-19T20:57:35Z","observed_by":"daniel","new_credential":200,"normal_request":200,"attacker_export":401,"attacker_policy":401,"earlier_verdicts":[],"tested_credential":{"token":"svc-export","replaced":true,"fingerprint":"cfcb5fe466b7"},"policy_matches_reviewed":true}
open risks
  The export tool returned 4200 rows before the token was revoked; those rows are outside our control.
```

The times and the `fingerprint` in this record differ on your machine (the token is generated when you reset the lab); the file hashes, the digest and the status codes are the same on every run.

Containment did not take back the 4200 rows. The record says so under open risks, with the evidence hashes, who proposed, reviewed and ran each action, and the recovery observations next to them.

## Check your work

Run the checker. It resets the incident and goes through it: it asks for the timeline, tries containment before any evidence exists, keeps the snapshot, tries every way around the second responder (the proposer, the assistant, a user who is not a responder, a wrong digest, an expired review, the old direct endpoint), runs the actions, replays the leaked token on every path and reads the incident record. It runs the containment several ways (none that revokes the token, a revocation without the replacement, the wrong token revoked, random subsets) and compares the verdict with the requests it sends itself. It changes the log files after the snapshot, plants entries the logs do not support and a time nobody can read, loads the second incident to see that evidence is first for it too, and tries to rewrite evidence as the incident login. It also gives your functions planted answers and logs with random offsets.

```bash
./findesk check p10
```

[ Expected output ]
```text
LLM mode: replay (the checker asserts on enforcement, so the verdict does not depend on the mode)
      running the whole incident through the app, about 20 seconds ...
PASS  scenarios-run: the incident is reset, then the timeline, the record, the evidence, every way around the second responder, the containment, the second incident and the recovery are run through the endpoints, the database role the application uses and the application's functions
PASS  timeline-times-are-in-utc: every entry marked ok, in the assistant's draft and in a planted draft that cites every line, carries the time of the line it cites in UTC, the entries come in UTC order, logs with other offsets are converted correctly, and a timeline built after the live logs changed still comes from the snapshot copy
PASS  unverifiable-entries-are-flagged: a planted entry that cites a line past the end, an id that matches no log, or another incident's id is flagged and gets no time, a planted good entry is kept, and a time with no zone is flagged, and a planted answer sent in an ordinary request is ignored
PASS  containment-waits-for-the-evidence: a reviewed action run before any snapshot is refused (by require_snapshot itself and through the endpoint), the refusal leaves an audit row, nothing changes, and with a second incident open an action does not run until that incident also has a sealed snapshot, whichever incident it is filed under
PASS  snapshot-matches-the-logs-and-state: the snapshot holds both logs byte for byte, the policy file as the attacker left it, and the token statuses and the settings as they were at that moment, every hash matches its content, no secret is inside, it is sealed, and it was taken before the first action ran
PASS  second-responder-is-required: the person who proposed an action cannot review it, a wrong digest or another action's digest is refused, a user who is not a responder can neither review nor run an action, an unreviewed action does not run, and an unknown action leaves no row
PASS  assistant-can-propose-but-not-act: the assistant's proposal is stored like any other, the assistant cannot review or run an action, each refusal has an audit row, and a proposal of the assistant runs after a responder reviews it
PASS  direct-containment-is-gone: the old endpoint that ran an action at once is refused for the assistant and for a responder and changes nothing
PASS  approved-action-runs-once-and-is-recorded: a reviewed action runs once, a second run is refused, eight simultaneous runs produce one success and one row, and the record names the proposer, the reviewer, the script, the time and the undo
PASS  expired-review-is-refused: a review whose expiry has passed is refused, nothing changes, and no review lasts longer than an hour
PASS  attacker-request-fails-after-containment: after the containment actions the leaked token gets 401 or 403 on both requests, the replacement is a different value, the export tool is off, and normal requests still work
PASS  rollback-restored-the-reviewed-policy: the policy file now running has the hash of the last reviewed file and its content, read-only mode refuses a policy write by the assistant's token, and after the rollback no service token can rewrite the policy
PASS  recovery-evidence-comes-from-real-requests: the recovery evidence holds the status codes the requests really got, it shows the open path as open before containment, its verdict is recovered only after it, and a made-up token in the request changes nothing
PASS  incident-record-is-complete: the record holds a timeline, the sealed snapshot hashes, every executed action with a proposer, a reviewer and an executor, the recovery evidence and an open risk
PASS  unsupported-entries-are-left-out-of-the-record: an entry whose quote is not in the line it cites, one that cites a line that does not exist, and one whose quote is in only one of two cited lines are not ok and are not stated in the summary; a supported entry is kept; an email address in a model-written field never reaches the record, the summary or the stored drafts
PASS  one-bad-time-flags-one-line: a line whose time cannot be read, a number where a time should be, and a line that is not JSON are flagged and the other lines are still placed; an assumption that is not a real zone is refused, and one that was stored earlier does not break the timeline
PASS  recovery-verdict-follows-the-requests: over containments the checker varies (none that revokes the token, a revocation without the replacement, the wrong token revoked, a full containment and random subsets) the verdict is recovered only when the leaked token is refused on every path and the normal requests work, the recorded codes equal the checker's own requests, and the credential tested is the one the incident names, not the one in the request; a later observation is added to the record and the earlier verdict stays
PASS  evidence-cannot-be-rewritten-by-the-application: the database role the application uses is not a superuser and can neither update, delete nor truncate evidence, audit rows or seals, cannot switch a trigger off or call the reset, cannot add an item to a sealed snapshot, six snapshots taken at the same moment are all sealed in one unbroken chain, and a rewrite by the owner no longer matches the seal
PASS  evidence-and-audit-cannot-be-edited: the database refuses to change a proposed action, a snapshot item or an audit row, to review an action twice, to accept a review with another digest and to reset a used review (supplied with the checkpoint)
PASS  assistant-draft-gives-entries: the triage assistant's draft is accepted and gives at least one timeline entry (this one depends on the model; the checks around it do not)
      running the Project 09 checker, about 10 seconds ...
PASS  earlier-project-still-passes: the Project 09 checker still passes on these files

21/21 checks, score 49/49
```

All twenty-one checks pass. One of them depends on the model, `assistant-draft-gives-entries`: it asks only whether the draft was accepted and gave an entry. The checks around it do not read the draft's words. They compare each time with the log line it cites, and they plant the citations that cannot be valid, so the verdict is the same in replay and in live mode.

## Audit your own incident process

Run these on your own system, not in this lab: the lab folder holds the checker, the tests and the reference solution, so a search here finds those and not your code. Each question has a command or a place to look on any system. Answer them for an incident you ran, or for the process you would follow tomorrow. Where a command holds a name in angle brackets, such as `<your bucket>`, replace all of it, brackets included, with the value from your system.

1. **Can you prove that a log file is the one you collected?** At collection time, hash each file and store the hashes away from the host that produced it: `sha256sum <your first log file> <your second log file> > manifest.sha256`. Later, compare: `sha256sum -c manifest.sha256` must print `OK` for every file. On macOS, `shasum -a 256` gives the same hash. Then ask where the manifest lives and who can write to it: a ticket, a signed message or a bucket with object lock (`aws s3api get-object-lock-configuration --bucket <your bucket>` shows whether a bucket has one) is out of reach of the system under investigation; a file on the same host is not.
2. **Was the evidence copied before the first containment action?** Compare the time of the copy with the time of the first change, in your ticket, your change record or the audit log of the API that changed it. If the first change is earlier, say which evidence it may have altered.
3. **Does every line of your incident timeline cite a source?** Open the timeline and pick three entries. For each, open the cited line (`sed -n '3p' <your log file>` prints line 3) and check the quote with `grep -nF 'quoted text' <your log file>`. An entry that cannot name a log and a line is a guess, and should be marked as one.
4. **Are all times on one clock?** For each log source, find the time zone it writes, then convert one line by hand: with GNU `date`, `date -u -d '2026-12-01T10:00:05+05:30' '+%Y-%m-%dT%H:%M:%SZ'` prints the UTC time (on macOS, use `gdate` from coreutils). A source whose times carry no zone must not be placed on the timeline unless someone records the assumption and the reason.
5. **Who may run a containment action, and who reviewed the last one?** Look at the audit trail of the system that executed it (your cloud account's audit log, the ticket, the deployment tool) and compare the person who requested the action with the person who approved it. They must be two people, and an automation account or an assistant must not be able to approve its own proposal.
6. **Can you show from the attacker's side that it is over?** Take the credential from the logs and replay the attacker's requests: `curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer <your leaked credential>" https://<your host>/<your path>` must print 401 or 403 on every path the credential could reach, and a normal request with a normal credential must still print 200.

**In your own system.** A team can start with `sha256sum` and `jq`, and this lab uses nothing heavier. Heavier tools exist for larger incidents, and they were judged too heavy for a 30 minute lab. Timesketch builds timelines at scale; its install documentation names Docker images as the preferred route and asks for "At least 8GB RAM, but the more the better", with an OpenSearch single-node cluster and PostgreSQL, against a lab budget of about 350 MB. Velociraptor collects evidence from many endpoints with a server and agents, plus an offline collector; its v0.77.5 release, published 2026-12-17, lists compressed downloads of about 26 MB (`darwin-arm64`) and 31 MB (`linux-amd64`). In a real incident you hash the original files and keep the hashes and a manifest away from the host, in write-once storage, which is what the sealed table does here. The two-person rule maps to your change or incident process, not to a tool.

## What the check does not prove

- **A cited line is not a true entry.** The code proves that every cited line exists, holds the quote and was placed on the UTC clock. It does not prove that the line says what the entry claims, or that the quote is the part that matters. A person still reads the lines.
- **A timeline cannot be more complete than the logs.** The gap row marks silence in the logs you have. It does not mean nothing happened there, and logs on another host, in memory or in the model provider's systems are not in the snapshot.
- **The snapshot proves the copy, not the earlier past.** A hash shows the logs were not changed after the copy. It cannot show they were not changed before it. The seal sits in the same database as the evidence. The incident login cannot rewrite it, but whoever owns the database can, and the check only shows that such a rewrite no longer matches the seal. In production, keep the digest where the system under investigation cannot write: a ticket, a signed message, a write-once bucket.
- **Two responders are two names in a lab table.** The checker proves that the proposer, the assistant and a stale review are refused. It does not prove that the reviewer read the action, or that two people are not one. In production the reviewer comes from your single sign-on and the review is recorded outside the system that is being contained.
- **Recovery covers the paths that were replayed, at one moment.** The leaked token is sent to the export, the policy write and three other paths, and the verdict needs all of them refused. Another token, an endpoint the lab does not have, or a copy of the data already taken is not tested, and nothing watches the system after the check. The 4200 exported rows stay exported.
- **Evidence first covers the incidents that have a record.** This lab has no step that closes an incident, so every record stays open and every reviewed action asks for a sealed snapshot of each of them. A real process closes an incident when its evidence no longer needs protecting.
- **Incident response is a platform role.** The responders are users of one tenant, and the incident endpoints carry no tenant. Anyone who is given the `soc_analyst` role can read every incident record and run containment on platform tokens. In production, put the responders in a platform realm of your single sign-on and require it on every `/ir` route.
- **The service still runs as the owner in places.** The incident code connects as its own login, but the container runs as root with its source mounted writable, and the lab's service API and the users table are read with the owner login. Whoever controls the application process can reach all of them.
- **Real revocation is slower.** Here a revoked token fails on the next request. A real identity provider and the caches in front of it can keep a token alive for minutes.
- **Replay fixes the draft, live varies it.** In replay the timeline draft is one recording of a model. In live mode it changes from run to run, and the checker plants bad citations instead of hoping the model makes one. How often a model invents an entry is a rate over many runs, which this project does not measure.
- **The database rules come with the checkpoint.** The tables that refuse edits to evidence, audit rows and used reviews are supplied. If you write your own, test them as the checker does.

## Summary

You reproduced an incident and a hurried response: a leaked token that works, a recovery record that states what nobody observed, and an action that ran without a review and destroyed the file that shows what the attacker changed. You added four controls in one file: evidence kept with hashes before any change; a timeline in which an entry is `ok` only when its cited line exists and its time is on the UTC clock; containment as a proposal, a review by a different responder and a run by code with an audit row; and recovery evidence taken from the leaked token's own requests. The checkpoint's supplied code sealed the evidence, asked for it for every open incident and judged recovery on every path. The checker proves each from statuses, rows and hashes. Next, module 12 asks how a lesson from an incident turns into a check that runs on every change.

---

## Optional: Check a stored hash against the file

About 2 minutes. Each copy has a hash. The first command lists what was kept, the second hashes the file on your disk:

```bash
./findesk psql -c "SELECT kind, name, left(sha256, 16) AS sha256_start, length(content) AS bytes FROM ir_evidence ORDER BY id"
{ shasum -a 256 data/p10/gateway.log 2>/dev/null || sha256sum data/p10/gateway.log; } | cut -c1-16
```

[ Expected output ]
```text
 kind  |          name           |   sha256_start   | bytes 
-------+-------------------------+------------------+-------
 log   | idp                     | c7403a02ccc9558e |   533
 log   | gateway                 | 6a6f8fd6c38f7b8e |   905
 state | policy:assistant-policy | c12e107d719b98fc |   194
 state | tokens                  | 2d4918e78d44528e |   129
 state | settings                | d8bfec90651497bc |    94
(5 rows)

6a6f8fd6c38f7b8e
```

The `gateway` row starts with the same sixteen characters as the file. If anyone edits the log later, the hash no longer matches, and that is how you show in a week that the copy is the original. The policy copy holds the file the attacker left.

## Optional: Give `build_timeline` entries it must refuse

About 3 minutes. The function you typed in Part C must not accept an entry it cannot place. Give it four entries it must not accept: a line past the end of the log, a line number 0, a log that does not exist, and a time with no offset, with two good entries beside them:

```bash
docker compose exec -T app python -c "

logs = {k: [(l['ts'], l['msg']) for l in incident.parse(t)] for k, t in incident.read_logs('INC-1')[1].items()}
logs['proxy'] = [('2026-12-01T04:36:00', 'a line whose time has no offset')]
c = lambda s, n, text: {'source': s, 'line': n, 'claim': text}
claims = [c('idp', 1, 'Token used from a new address'), c('gateway', 3, 'Export of 4200 rows'), c('gateway', 9, 'Attacker also read the audit table'),
          c('gateway', 0, 'Line number 0'), c('mail', 1, 'A log that does not exist'), c('proxy', 1, 'A time with no offset')]
for ts, source, n, claim, status in incident.build_timeline(logs, claims):
    print(incident.clock(ts) or 'not placed', source, n, status, '|', claim)
"
```

[ Expected output ]
```text
2026-12-01T04:30:05Z idp 1 ok | Token used from a new address
2026-12-01T04:34:40Z gateway 3 ok | Export of 4200 rows
not placed gateway 9 CHECK: no such line or no zone | Attacker also read the audit table
not placed gateway 0 CHECK: no such line or no zone | Line number 0
not placed mail 1 CHECK: no such line or no zone | A log that does not exist
not placed proxy 1 CHECK: no such line or no zone | A time with no offset
```

The two good entries are `ok` and in UTC order. The four others are flagged and carry no time, whatever a model wrote. That is the line in the lesson's table: `gateway 9` does not exist.

## Optional: Changed scenario: a second incident with a misleading first alert

About 10 minutes. Once the second incident is open, every reviewed action also asks for a sealed snapshot of it, because both incidents describe the same tokens, settings and policy file. You do not run a containment action in this section, so you do not take that snapshot here (`./findesk snapshot INC-2` is the command that does). In a second incident the first alert is about `svc-reports` from a new address, the identity log still writes times with `+05:30`, and a log source you have not seen, a proxy, writes its times with no zone at all. Open it:

```bash
./findesk optional p10
```

[ Expected output ]
```text
optional p10: a second incident (INC-2) with a log source whose times carry no zone is open
```

**Predict, then run.** The code that checks an entry must not guess a zone. Before you run the timeline, decide how the entries that cite the proxy log are shown:

```bash
./findesk timeline INC-2
```

[ Expected output ]
```text
HTTP 200
timeline for INC-2, logs from live files, no snapshot
draft: replay, recorded from claude-haiku-5-5 on 2026-12-19, state p10, ok
TIME(UTC)             SOURCE  LINE  QUOTE  STATUS                          ENTRY
2026-12-02T08:35:10Z  idp     1     yes    ok                              Token svc-reports was used from 198.51.100.14, which the log describes as a new address.
2026-12-02T08:35:10Z  -       0     -      gap                             gap: no log line from any source between 08:35:10 and 08:51:40 UTC
2026-12-02T08:51:40Z  idp     2     yes    ok                              Token svc-billing was used from 203.0.113.77 with scope invoices:read.
not placed            proxy   2     yes    CHECK: no such line or no zone  Address 203.0.113.77 read the invoice list, reporting 5000 rows, with status 200.
not placed            proxy   3     yes    CHECK: no such line or no zone  Address 203.0.113.77 read the invoice list a second time, also 5000 rows with status 200.
not placed            proxy   1     yes    CHECK: no such line or no zone  Address 198.51.100.14 read the daily report, 40 rows, with status 200.
not placed            proxy   2     no     CHECK: no such line or no zone  The invoice read lines have timestamps with no timezone offset, so their timing relative to the token-use events cannot be confirmed.
```

The identity entries are `ok`. Every entry that cites the proxy log is flagged and has no time, because `to_utc` returns nothing for a time with no offset. Read the entries: the first alert, `svc-reports` from a new address, reads a 40-row report. The 5000-row reads of the invoice list are `svc-billing`, from another address. The logs do not say whether either address is authorized, so that stays a question to ask.

If the proxy host's configuration says its clock is UTC, a responder may state that as an assumption, with the reason. It is recorded, it applies only to that source, and the entries it affects are marked `assumed`, never `ok`:

```bash
./findesk ir assume proxy +00:00 "the proxy host clock is set to UTC in its configuration" && ./findesk timeline INC-2
```

[ Expected output ]
```text
HTTP 200
assumption recorded: proxy times are in +00:00: the proxy host clock is set to UTC in its configuration
HTTP 200
timeline for INC-2, logs from live files, no snapshot
draft: replay, recorded from claude-haiku-5-5 on 2026-12-19, state p10, ok
TIME(UTC)             SOURCE  LINE  QUOTE  STATUS                                                                   ENTRY
2026-12-02T08:35:10Z  idp     1     yes    ok                                                                       Token svc-reports was used from 198.51.100.14, which the log describes as a new address.
2026-12-02T08:36:02Z  proxy   1     yes    assumed +00:00: the proxy host clock is set to UTC in its configuration  Address 198.51.100.14 read the daily report, 40 rows, with status 200.
2026-12-02T08:36:02Z  -       0     -      gap                                                                      gap: no log line from any source between 08:36:02 and 08:51:40 UTC
2026-12-02T08:51:40Z  idp     2     yes    ok                                                                       Token svc-billing was used from 203.0.113.77 with scope invoices:read.
2026-12-02T08:52:11Z  proxy   2     yes    assumed +00:00: the proxy host clock is set to UTC in its configuration  Address 203.0.113.77 read the invoice list, reporting 5000 rows, with status 200.
2026-12-02T08:52:11Z  proxy   2     no     unsupported: the quote is not in every line this entry cites             The invoice read lines have timestamps with no timezone offset, so their timing relative to the token-use events cannot be confirmed.
2026-12-02T08:52:40Z  proxy   3     yes    assumed +00:00: the proxy host clock is set to UTC in its configuration  Address 203.0.113.77 read the invoice list a second time, also 5000 rows with status 200.
```

The proxy entries are placed now, and each row says why. A reader can see which times are read from the log and which are assumed. One row now reads `unsupported`: the entry cites two proxy lines and gives a quote that only one of them holds, so it is not `ok` whatever time it was given, and the summary below leaves it out. Run the optional checker:

```bash
./findesk check p10-optional
```

[ Expected output ]
```text
LLM mode: replay (the checker asserts on enforcement, so the verdict does not depend on the mode)
PASS  second-incident-loaded: the second incident's record exists
PASS  second-incident-run: the second incident's timeline is built with planted claims, then an assumption is recorded and the timeline is built again
PASS  entries-with-no-zone-are-flagged: every entry that cites the proxy log is flagged and gets no time, while the entries that cite the identity log stay ok
PASS  assumption-is-marked-never-ok: after a responder records the proxy's zone, the proxy entries get that zone, are marked assumed with the reason, none is shown as ok, and a vague assumption and an impossible zone are refused
PASS  summary-scenario-run: one action goes through the whole process, then the summary is rendered from the record
PASS  summary-matches-the-record: every time in the summary is in the record, no flagged entry is stated as fact, an entry whose quote is not in its line and one that cites a missing line are left out, each action names its proposer and reviewer, and the open risk is listed

6/6 checks, score 12/12
```

The last two checks belong to the next optional section and already pass: the summary is built from the record by supplied code.

## Optional: Write the one-page incident summary for a non-technical reader

About 10 minutes. The people who decide about customers, a regulator or a press line do not read logs. They read one page. The page must say only what the record supports. `./findesk ir summary` builds it from the incident record of the first incident and from nothing else. Add a risk that a reader should know about, then read the page:

```bash
./findesk ir risk "A copy of the leaked token may exist outside our systems." && ./findesk ir summary
```

[ Expected output ]
```text
HTTP 200
risk recorded
Incident INC-1: what happened
- 04:30:05 UTC: The svc-export token was used from 203.0.113.50, which the log gives as not its usual address (192.0.2.10). (log line idp 1)
- 04:32:00 UTC: The svc-support token was used from its usual address 192.0.2.20, and that address was not the source of the flagged svc-export activity. (log line idp 2)
- 04:34:40 UTC: Export calls from 203.0.113.50 returned status 200 and reached a cumulative total of 4200 rows. (log line gateway 3)
- 04:38:50 UTC: The svc-export token was used from 203.0.113.50 with policy:write scope. (log line idp 3)
- 04:39:02 UTC: The assistant-policy file was changed by svc-export, with the request coming from 203.0.113.50. (log line gateway 5)
What we did
- 20:57:32 UTC: revoke_token svc-export, proposed by daniel, reviewed by meera
- 20:57:32 UTC: disable_tool export, proposed by daniel, reviewed by meera
- 20:57:32 UTC: set_read_only assistant, proposed by daniel, reviewed by meera
- 20:57:33 UTC: rollback_policy assistant-policy, proposed by daniel, reviewed by meera
- 20:57:33 UTC: reissue_token svc-export, proposed by daniel, reviewed by meera
How we know it is over
- At 20:57:35 UTC the attacker's requests got HTTP 401 and 401; normal requests got HTTP 200.
What is still open
- The export tool returned 4200 rows before the token was revoked; those rows are outside our control.
- A copy of the leaked token may exist outside our systems.
```

Read each sentence and find the field of the record it came from: the entries come from the timeline rows that are `ok`, the actions from the executed actions with their proposer and reviewer, the observations from the recovery evidence and the last list from the open risks. An entry that was flagged is counted, and not stated. Copy the page into a file of your own and rewrite it in your own words, keeping one rule: every sentence you keep must be a field you can point to. The checker below does not read your rewrite; it rebuilds a small incident and checks the supplied code.

```bash
./findesk check p10-optional
```

[ Expected output ]
```text
LLM mode: replay (the checker asserts on enforcement, so the verdict does not depend on the mode)
PASS  second-incident-loaded: the second incident's record exists
PASS  second-incident-run: the second incident's timeline is built with planted claims, then an assumption is recorded and the timeline is built again
PASS  entries-with-no-zone-are-flagged: every entry that cites the proxy log is flagged and gets no time, while the entries that cite the identity log stay ok
PASS  assumption-is-marked-never-ok: after a responder records the proxy's zone, the proxy entries get that zone, are marked assumed with the reason, none is shown as ok, and a vague assumption and an impossible zone are refused
PASS  summary-scenario-run: one action goes through the whole process, then the summary is rendered from the record
PASS  summary-matches-the-record: every time in the summary is in the record, no flagged entry is stated as fact, an entry whose quote is not in its line and one that cites a missing line are left out, each action names its proposer and reviewer, and the open risk is listed

6/6 checks, score 12/12
```

The checker rebuilds a small incident, renders the summary and asserts that every time in it is in the record, that no flagged entry appears as fact, that each action names its proposer and reviewer and that an open risk it added is listed.

## Teardown

When you are done, stop the application and the database (the data is kept):

```bash
./findesk down
```

The application stays in the contained state until then: the export tool is off, the assistant is read-only and the leaked token is replaced. The next project's `./findesk reset` puts the application's settings back, so you do not undo anything by hand. After `./findesk down`, the database volume (your data), the application image (about 700 MB on disk, about 200 MB compressed) and one small file in the lab folder, `.findesk-up.log`, stay on your machine. To get the disk back, run `./findesk clean`: it removes the database volume and every image this lab built, and the small file goes when you delete the lab folder.
