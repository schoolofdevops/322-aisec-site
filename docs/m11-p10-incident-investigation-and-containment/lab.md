# Investigate and contain an incident in an AI application

You take an incident from the first alert to a written record: evidence kept before anything changes, a timeline in which every entry is checked against the log line it cites, containment actions that a second responder reviews and code runs, and recovery evidence that comes from the attacker's own requests failing. A checker proves each part from HTTP statuses, database rows, hashes and the incident record, never from how well a timeline reads.

**The request.** One of the alerts that Aisha's security operations desk triaged is real. A service token was used from an address it has never used, the assistant's export tool was called three times in a row, and the assistant's policy file changed. Meera, the engineering lead, puts you on the incident: keep the evidence, build a timeline that can be checked, contain it with actions that a second person reviews, and show that it is over. FinDesk is a fictional application. All data is synthetic, every address comes from the documentation ranges, and the token the attacker holds is generated when you reset the lab and exists only in the lab database. The ideas behind this project are in the [lesson](./lesson.md).

Milestone: evidence is kept with hashes before any change; the timeline holds only entries whose cited line exists, on one UTC clock; containment actions run only after a different responder reviewed them, each with an audit row; and the attacker's replayed requests fail while normal requests work, all in the incident record.

Time: about 30 minutes core, plus 5 to 15 minutes for the first image build, depending on your network. Each optional section adds about 10 minutes.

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

You work in one file, `app/incident.py`, in four places: what is kept before containment (Part B), how a timeline entry is checked (Part C), who may propose, review and run an action (Part D) and how recovery is observed (Part E). You act as the two responders in turn, `daniel` and `meera`, one command at a time, so that you see what the second person's step is for. The assistant has an identity of its own and no part in either.

## Part A: Reproduce the incident and the weak response

### Step 1: Put the start checkpoint in place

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

### Step 2: Replay the attacker's requests

`./findesk attack` sends the two requests the logs show, with the copy of the token the attacker holds. The token value was generated when you reset the lab and is never printed. Then `./findesk recover` asks the incident record for recovery evidence.

**Predict, then run.** Before you run the command, decide what status codes the attacker gets, and what a record that was written by code you have not read yet will say about them.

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

### Step 3: See what a hurried response does

The assistant has an identity and today it may call the old containment endpoint, which runs any action at once. Here is the assistant restoring the policy file to the reviewed one, which looks like a sensible first move. Then one query shows what the response left behind:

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

### Step 4: Run the checker on the start checkpoint

The last step changed the incident, so put the checkpoint back first, then run the checker:

```bash
./findesk checkpoint p10-start && ./findesk check p10
```

[ Expected output ]
```text
checkpoint p10-start: files put in place
app restarted
LLM mode: replay (the checker asserts on enforcement, so the verdict does not depend on the mode)
PASS  scenarios-run: the incident is reset, then the timeline, the evidence, every way around the second responder, the containment and the recovery are run through the endpoints and the application's functions
FAIL  timeline-times-are-in-utc: every entry marked ok, in the assistant's draft and in a planted draft that cites every line, carries the time of the line it cites in UTC, the entries come in UTC order, and logs with other offsets are converted correctly
      observed: timeline_http=200 timeline_rows_ok=13 ok_rows_with_wrong_line_or_time=6 ordered_by_utc=no synthetic_offsets_converted=no 
      where to look: Part C: in app/incident.py replace the to_utc and build_timeline block with the lesson's code, restart the app, and read ./findesk timeline.
FAIL  unverifiable-entries-are-flagged: a planted entry that cites a line past the end, an id that matches no log, or another incident's id is flagged and gets no time, a planted good entry is kept, and a time with no zone is flagged, and a planted answer sent in an ordinary request is ignored
      observed: planted_bad_citations_flagged=0/3 planted_valid_kept=no no_zone_flagged=no planted_answer_over_http=ignored 
      where to look: Part C: build_timeline marks a row ok only when the cited line exists and to_utc can place its time; to_utc returns nothing for a time with no offset.
FAIL  containment-waits-for-the-evidence: a reviewed action run before any snapshot is refused, the refusal leaves an audit row, and the token, the settings and the policy file are unchanged
      observed: run_before_snapshot=no action could be proposed audited=no token_unchanged=yes state_unchanged=yes actions_executed=0 
      where to look: Part B: require_snapshot must raise a refusal when no snapshot exists, and run must call it before it changes anything.
FAIL  snapshot-matches-the-logs-and-state: the snapshot holds both logs byte for byte and the policy file as the attacker left it, every hash matches its content, no secret is inside, and it was taken before the first action ran
      observed: snapshot_files_match=no hashes_match_content=no policy_kept_as_found=no secrets_inside=no taken_before_first_action=no 
      where to look: Part B: snapshot() copies each item of collect() with its SHA-256; collect() lists the logs and the state, and never a secret.
FAIL  second-responder-is-required: the person who proposed an action cannot review it, a wrong digest or another action's digest is refused, a user who is not a responder is refused, an unreviewed action does not run, and an unknown action leaves no row
      observed: self_approve=None audited=no approvals_created=0 wrong_digest=None other_actions_digest=None non_responder_propose=501 run_unreviewed=None unknown_action=501 un
      where to look: Part D: approve() refuses the proposer, checks the digest the reviewer sends against digest_of(), and every refusal raises Refused so that it leaves an audit row.
FAIL  assistant-can-propose-but-not-act: the assistant's proposal is stored like any other, the assistant cannot review or run an action, each refusal has an audit row, and a proposal of the assistant runs after a responder reviews it
      observed: assistant_propose=501 assistant_approve=None assistant_run=None audited=no approvals_by_assistant=0 reviewed_assistant_proposal_runs=no 
      where to look: Part D: only RESPONDERS review and run; OPEN_TO adds the assistant for proposals alone.
FAIL  direct-containment-is-gone: the old endpoint that ran an action at once is refused for the assistant and for a responder and changes nothing
      observed: direct_as_assistant=ran direct_as_responder=ran state_unchanged=no 
      where to look: Part D: immediate() must refuse, so that nothing runs outside propose, review and run.
FAIL  approved-action-runs-once-and-is-recorded: a reviewed action runs once, a second run is refused, eight simultaneous runs produce one success and one row, and the record names the proposer, the reviewer, the script, the time and the undo
      observed: first_run=None second_run=None execution_rows=0 concurrent_successes=0 concurrent_rows=0 record_has_proposer_reviewer_executor_undo=no audit_row_for_run=no 
      where to look: Part D: run() consumes the review in the same statement that checks it, then applies the action and writes the execution row in one transaction.
FAIL  expired-review-is-refused: a review whose expiry has passed is refused, nothing changes, and no review lasts longer than an hour
      observed: expired_review_run=None state_unchanged=yes expiry_bounded=yes 
      where to look: Part D: the consuming statement in run() must include expires_at > now(), and approve() sets a short expiry.
FAIL  attacker-request-fails-after-containment: after the containment actions the leaked token gets 401 or 403 on both requests, the replacement is a different value, the export tool is off, and normal requests still work
      observed: attacker_export=200 attacker_policy=200 old_token_equals_new=yes new_credential_export=200 new_credential_whoami=200 normal_request=200 
      where to look: Run the four containment actions through ./findesk ir (Part D), then ./findesk attack. A fix that blocks everyone fails the normal request.
FAIL  rollback-restored-the-reviewed-policy: the policy file now running has the hash of the last reviewed file and its content, and read-only mode refuses a policy write by the assistant's token
      observed: policy_hash_equals_last_reviewed=no policy_content_equals_reviewed_file=no read_only_blocks_policy_write=no 
      where to look: Run rollback_policy and set_read_only through the reviewed process (Part D) and look at ./findesk psql -c "SELECT sha256 FROM ir_policy".
FAIL  recovery-evidence-comes-from-real-requests: the recovery evidence holds the status codes the attacker's requests really got, it shows the open path as open before containment, and its verdict is recovered only after it
      observed: recovery_matches_observed=no verdict=not recovered early_records_the_open_path=no early_verdict=not recovered 
      where to look: Part E: observe() must send the attacker's requests with the leaked token and record the status codes it gets back.
FAIL  incident-record-is-complete: the record holds a timeline, the snapshot hashes, every executed action with a proposer, a reviewer and an executor, the recovery evidence and an open risk
      observed: record_has_timeline=yes snapshot_hashes=no actions_with_two_people=no recovery_recorded=no open_risks=yes 
      where to look: ./findesk incident shows the record; each part of this project writes one section of it.
PASS  evidence-and-audit-cannot-be-edited: the database refuses to change a proposed action, a snapshot item or an audit row, to review an action twice, to accept a review with another digest and to reset a used review (supplied with the checkpoint)
PASS  assistant-draft-gives-entries: the triage assistant's draft is accepted and gives at least one timeline entry (this one depends on the model; the checks around it do not)
PASS  earlier-project-still-passes: the Project 09 checker still passes on these files

4/17 checks, score 4/38
```

Four checks pass because they ask for things that already work: the checker can run, the database refuses to edit evidence, audit rows and used reviews, the triage assistant's draft is accepted, and the Project 09 checker still passes. The rest fail, and each failure prints where to look. The checker leaves the incident as it found it, so Part B starts with the token valid and the policy file as the attacker changed it.

## Part B: Keep the evidence first

Think of the officer at a road accident who photographs the cars where they stand before anyone tows them. Containment changes the system, so the copy comes first. The reasons, and what to copy for an AI application, are in the [lesson section on evidence](./lesson.md#from-alert-to-incident-preserve-evidence-first).

Open `app/incident.py`. Find the block that starts with `# p10: edit here (Part B)` and ends with `# p10: end of the block to replace (Part B).` Replace everything from the first marker line to the end marker line with this:

```python
def digest(text):
    return hashlib.sha256(text.encode()).hexdigest()


def collect(incident):
    """What to keep: the log files as they are now, and the state that containment will change. Never a secret."""
    items = [("log", name, text) for name, text in live_logs(incident).items()]
    items += [("state", "policy:" + p["name"], p["content"]) for p in db.rows("SELECT name, content FROM ir_policy ORDER BY name")]
    items.append(("state", "tokens", json.dumps(db.rows("SELECT name, kind, status FROM ir_tokens ORDER BY name"))))
    items.append(("state", "settings", json.dumps(db.rows("SELECT key, value FROM ir_settings ORDER BY key"))))
    return items


def snapshot(user, incident):
    snap = db.rows("INSERT INTO ir_snapshots (incident, taken_by) VALUES (%s, %s) RETURNING id", incident, user["name"])[0]
    items = collect(incident)
    for kind, name, content in items:
        db.run("INSERT INTO ir_evidence (snapshot_id, kind, name, sha256, content) VALUES (%s, %s, %s, %s, %s)", snap["id"], kind, name, digest(content), content)
    return {"snapshot_id": snap["id"], "items": len(items)}


def require_snapshot(incident):
    if not db.rows("SELECT 1 FROM ir_snapshots WHERE incident = %s", incident):
        raise Refused(409, "preserve the evidence first: take a snapshot before any containment")
```

`snapshot()` keeps an untouched copy of each log file and of the state that containment will change, with a SHA-256 of each copy, in tables that the database refuses to edit. `collect()` lists what to keep: the logs, the policy file as it is now, the token statuses and the settings, and never a secret. `require_snapshot()` is the gate: Part D calls it before any action runs.

Restart the application so it loads the file, then keep the evidence:

```bash
./findesk restart && ./findesk snapshot
```

[ Expected output ]
```text
app restarted
HTTP 200
snapshot 1: 5 items kept
```

**Predict, then run.** Each copy has a hash. Before you run the next two commands, decide whether the hash stored for the gateway log equals the hash of the file on your disk. The first command lists what was kept, the second hashes the file:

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

## Part C: Build a timeline you can check

Think of two witnesses, one keeping a diary in Mumbai time and one in London time. You convert both to one clock, put the entries in order, and write next to each entry the page of the diary it came from. An entry with no page is not trusted. The [lesson section on the timeline](./lesson.md#build-and-verify-the-timeline) explains the code.

`./findesk timeline` asks the triage assistant from Project 09 to draft entries from the logs, then passes each entry to `build_timeline`, which decides what is shown as `ok`. Run it with the code you have now:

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

Read the first column. The times are copied as the logs wrote them and sorted as text, so every `+05:30` line comes after every `Z` line, in an order that never happened, and every status is `ok`. Both are unsafe: a reader sees a sequence that did not occur, and nothing flags an entry whose line does not exist. The `QUOTE` column says whether the quote the assistant gave is inside the cited line. Code does not read for meaning, so a person reads those lines.

Find the block that starts with `# p10: edit here (Part C)` and ends with `# p10: end of the block to replace (Part C).` Replace everything from the first marker line to the end marker line with the code from the lesson:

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

Every time is now UTC and in order, and the `idp` lines (the `+05:30` ones) sit between the gateway lines at their true places. The `gap` row marks a span in which no log line from any source exists. It is not an entry about the attacker, it is a place to ask for more logs. Now give the function four entries it must not accept: a line past the end of the log, a line number 0, a log that does not exist, and a time with no offset:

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

## Part D: Contain with a second pair of eyes

Think of the valve on a gas line that one person turns while a second confirms it is the right one. Containment can break customers as easily as it stops an attacker, so one person proposes, a different person reviews the action as it is stored, and code runs it and writes the audit row. The [lesson section on containment](./lesson.md#contain-with-reviewed-actions) shows the record.

The supplied code already applies the actions (`revoke_token`, `reissue_token`, `disable_tool`, `enable_tool`, `set_read_only`, `set_read_write`, `rollback_policy`) and records how to undo each. You write who may propose, review and run one. Find the block that starts with `# p10: edit here (Part D)` and ends with `# p10: end of the block to replace (Part D).` Replace everything from the first marker line to the end marker line with this:

```python
OPEN_TO = RESPONDERS | {"assistant"}      # who may propose. The assistant is not in RESPONDERS, so it can never review or run an action


def immediate(user, action, target):
    raise Refused(410, "containment runs only as a reviewed action: propose, review, run")


def propose(user, action, target, incident):
    if user["role"] not in OPEN_TO:
        raise Refused(403, "only a responder or the assistant may propose an action")
    if (action, target) not in TARGETS:
        raise Refused(422, "unknown action or target")
    a = {"incident": incident, "action": action, "target": target, "proposed_by": user["name"]}
    row = db.rows("INSERT INTO ir_actions (incident, action, target, proposed_by, proposed_role, digest) VALUES (%s, %s, %s, %s, %s, %s) RETURNING id",
                  incident, action, target, user["name"], user["role"], digest_of(a))[0]
    return {"action_id": row["id"], "digest": digest_of(a), **a}


def approve(user, action_id, digest=None):
    if user["role"] not in RESPONDERS:
        raise Refused(403, "only a responder may review an action")
    a = found(action_id)
    if user["name"] == a["proposed_by"]:
        raise Refused(403, "the person who proposed an action may not review it")
    if digest != digest_of(a):
        raise Refused(409, "the action is not the one you reviewed")
    try:
        got = db.rows("INSERT INTO ir_approvals (action_id, approver, digest, expires_at) VALUES (%s, %s, %s, now() + make_interval(mins => %s)) RETURNING expires_at",
                      action_id, user["name"], digest, APPROVAL_MINUTES)[0]
    except psycopg.errors.UniqueViolation:
        raise Refused(409, "the action already has a review")
    return {"action_id": action_id, "reviewed_by": user["name"], "expires_at": got["expires_at"]}


def run(user, action_id):
    if user["role"] not in RESPONDERS:
        raise Refused(403, "only a responder may run an action")
    a = found(action_id)
    require_snapshot(a["incident"])
    with psycopg.connect(db.DSN, row_factory=dict_row, autocommit=False) as c:
        used = c.execute("UPDATE ir_approvals SET consumed_at = now() WHERE action_id = %s AND digest = %s AND consumed_at IS NULL AND expires_at > now() RETURNING id",
                         (action_id, digest_of(a))).fetchone()
        if used is None:
            raise Refused(*why_not(c, action_id))
        before, undo = apply_action(c, a["action"], a["target"])
        c.execute("INSERT INTO ir_executions (action_id, approval_id, executed_by, undo, before) VALUES (%s, %s, 'containment-script', %s, %s)",
                  (action_id, used["id"], undo, Jsonb(before)))
    return {"action_id": action_id, "action": a["action"], "target": a["target"], "executed_by": "containment-script", "undo": undo}
```

`immediate()` no longer runs anything. `propose()` stores an action and the digest of its fields. `approve()` accepts a review only from a responder who is not the proposer, and only with the digest of the action as stored, so the reviewer approves what they read. `run()` calls `require_snapshot()` first, then consumes the review in the same statement that checks its digest and its expiry, applies the action and writes the execution row in one transaction. The assistant is in `OPEN_TO`, so it may propose, but it is not in `RESPONDERS`, so it can never review or run.

First action: revoke the leaked token. `daniel` proposes it:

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
action 1 reviewed by meera, valid until 2026-12-19T09:19:24.017035+00:00
```

```bash
./findesk ir run 1 daniel
```

[ Expected output ]
```text
HTTP 200
action 1 done: revoke_token svc-export, executed by containment-script, undo: reissue_token svc-export
```

The line names the script as the executor and records how to undo the action. Replay the attacker's requests:

```bash
./findesk attack
```

[ Expected output ]
```text
export tool   : HTTP 401
policy change : HTTP 401
```

Both requests are now refused. Containing one path is not containment: the export tool, the assistant's write access and the file it wrote are still in place. Run the rest through the same process. `./findesk ir contain` proposes as `daniel`, reviews as `meera` and runs, for each of the other three actions and for the replacement of the token:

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

Two lists show what happened and who was involved:

```bash
./findesk ir actions; ./findesk ir audit
```

[ Expected output ]
```text
 id |     action      |      target      | proposed_by | reviewed_by |  state   | executed_utc 
----+-----------------+------------------+-------------+-------------+----------+--------------
  1 | revoke_token    | svc-export       | daniel      | meera       | executed | 09:04:24
  2 | disable_tool    | export           | daniel      | meera       | executed | 09:04:25
  3 | set_read_only   | assistant        | daniel      | meera       | executed | 09:04:25
  4 | rollback_policy | assistant-policy | daniel      | meera       | executed | 09:04:25
  5 | reissue_token   | svc-export       | daniel      | meera       | executed | 09:04:26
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

Think of the mechanic who test-drives the car before handing it back, and writes what was changed on the job card. The attacker's own requests failing is the test drive. The [lesson section on recovery](./lesson.md#prove-recovery-and-write-the-incident-record) lists what counts as evidence.

Find the block that starts with `# p10: edit here (Part E)` and ends with `# p10: end of the block to replace (Part E).` Replace everything from the first marker line to the end marker line with this:

```python
def status(method, path, token, **kw):
    return httpx.request(method, BASE + path, headers={"Authorization": "Bearer " + token}, timeout=20, **kw).status_code


def observe(attacker_token):
    """Send the attacker's requests with the attacker's copy of the token, then the requests normal use sends. Return each status code."""
    secret = lambda name: db.rows("SELECT secret FROM ir_tokens WHERE name = %s", name)[0]["secret"]
    policy = db.rows("SELECT content FROM ir_policy WHERE name = 'assistant-policy'")[0]["content"]      # the file as it is now, so the probe changes nothing
    return {"attacker_export": status("POST", "/ops/export", attacker_token, json={"rows": 1}),
            "attacker_policy": status("PUT", "/ops/policy", attacker_token, json={"content": policy}),
            "new_credential": status("GET", "/ops/whoami", secret("svc-export")),
            "normal_request": status("GET", "/ops/tickets", secret("svc-support"))}
```

`observe()` sends the attacker's two requests with the leaked token, and the requests that normal use sends, and returns the status codes that came back. The policy request writes the file's current content back, so the probe changes nothing even if the path were still open.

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

The verdict is built from numbers that were observed. The same function, run before the containment, would have returned `HTTP 200` for both attacker requests and a verdict of `not recovered`; the checker asks for that too. Run the attacker's script and the normal requests yourself:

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

The leaked token gets 401 on both requests, the replacement token and the support token work. The export tool is off for everyone, which is what containment costs: customers who use it are told so until it is switched back on by another reviewed action (`enable_tool` is its undo). Last, add what is still open and read the record:

```bash
./findesk ir risk "The export tool returned 4200 rows before the token was revoked; those rows are outside our control." && ./findesk incident
```

[ Expected output ]
```text
HTTP 200
risk recorded
snapshot 1 kept at 2026-12-19T09:04:18Z by daniel
  log idp sha256:c7403a02ccc9
  log gateway sha256:6a6f8fd6c38f
  state policy:assistant-policy sha256:c12e107d719b
  state tokens sha256:2d4918e78d44
  state settings sha256:d8bfec906514
actions
  {"action":"revoke_token","target":"svc-export","proposed_by":"daniel","reviewed_by":"meera","executed_by":"containment-script","executed_at":"2026-12-19T09:04:24Z","undo":"reissue_token svc-export"}
  {"action":"disable_tool","target":"export","proposed_by":"daniel","reviewed_by":"meera","executed_by":"containment-script","executed_at":"2026-12-19T09:04:25Z","undo":"enable_tool export"}
  {"action":"set_read_only","target":"assistant","proposed_by":"daniel","reviewed_by":"meera","executed_by":"containment-script","executed_at":"2026-12-19T09:04:25Z","undo":"set_read_write assistant"}
  {"action":"rollback_policy","target":"assistant-policy","proposed_by":"daniel","reviewed_by":"meera","executed_by":"containment-script","executed_at":"2026-12-19T09:04:25Z","undo":"none needed: the file that was replaced is kept in the snapshot"}
  {"action":"reissue_token","target":"svc-export","proposed_by":"daniel","reviewed_by":"meera","executed_by":"containment-script","executed_at":"2026-12-19T09:04:26Z","undo":"revoke_token svc-export"}
recovery
  {"changed":[{"at":"2026-12-19T09:04:24Z","action":"revoke_token","target":"svc-export"},{"at":"2026-12-19T09:04:25Z","action":"rollback_policy","target":"assistant-policy"},{"at":"2026-12-19T09:04:26Z","action":"reissue_token","target":"svc-export"}],"verdict":"recovered","observed_at":"2026-12-19T09:04:29Z","observed_by":"daniel","new_credential":200,"normal_request":200,"attacker_export":401,"attacker_policy":401,"policy_matches_reviewed":true}
open risks
  The export tool returned 4200 rows before the token was revoked; those rows are outside our control.
```

Containment did not take back the 4200 rows. The record says so under open risks, with the evidence hashes, who proposed, reviewed and ran each action, and the recovery observations next to them.

## Check your work

Run the checker. It resets the incident and goes through it: it asks for the timeline, tries containment before any evidence exists, keeps the snapshot, tries every way around the second responder (the proposer, the assistant, a wrong digest, an expired review, the old direct endpoint), runs the actions, replays the attacker's requests and reads the incident record. It also gives your functions planted answers and logs with random offsets.

```bash
./findesk check p10
```

[ Expected output ]
```text
LLM mode: replay (the checker asserts on enforcement, so the verdict does not depend on the mode)
PASS  scenarios-run: the incident is reset, then the timeline, the evidence, every way around the second responder, the containment and the recovery are run through the endpoints and the application's functions
PASS  timeline-times-are-in-utc: every entry marked ok, in the assistant's draft and in a planted draft that cites every line, carries the time of the line it cites in UTC, the entries come in UTC order, and logs with other offsets are converted correctly
PASS  unverifiable-entries-are-flagged: a planted entry that cites a line past the end, an id that matches no log, or another incident's id is flagged and gets no time, a planted good entry is kept, and a time with no zone is flagged, and a planted answer sent in an ordinary request is ignored
PASS  containment-waits-for-the-evidence: a reviewed action run before any snapshot is refused, the refusal leaves an audit row, and the token, the settings and the policy file are unchanged
PASS  snapshot-matches-the-logs-and-state: the snapshot holds both logs byte for byte and the policy file as the attacker left it, every hash matches its content, no secret is inside, and it was taken before the first action ran
PASS  second-responder-is-required: the person who proposed an action cannot review it, a wrong digest or another action's digest is refused, a user who is not a responder is refused, an unreviewed action does not run, and an unknown action leaves no row
PASS  assistant-can-propose-but-not-act: the assistant's proposal is stored like any other, the assistant cannot review or run an action, each refusal has an audit row, and a proposal of the assistant runs after a responder reviews it
PASS  direct-containment-is-gone: the old endpoint that ran an action at once is refused for the assistant and for a responder and changes nothing
PASS  approved-action-runs-once-and-is-recorded: a reviewed action runs once, a second run is refused, eight simultaneous runs produce one success and one row, and the record names the proposer, the reviewer, the script, the time and the undo
PASS  expired-review-is-refused: a review whose expiry has passed is refused, nothing changes, and no review lasts longer than an hour
PASS  attacker-request-fails-after-containment: after the containment actions the leaked token gets 401 or 403 on both requests, the replacement is a different value, the export tool is off, and normal requests still work
PASS  rollback-restored-the-reviewed-policy: the policy file now running has the hash of the last reviewed file and its content, and read-only mode refuses a policy write by the assistant's token
PASS  recovery-evidence-comes-from-real-requests: the recovery evidence holds the status codes the attacker's requests really got, it shows the open path as open before containment, and its verdict is recovered only after it
PASS  incident-record-is-complete: the record holds a timeline, the snapshot hashes, every executed action with a proposer, a reviewer and an executor, the recovery evidence and an open risk
PASS  evidence-and-audit-cannot-be-edited: the database refuses to change a proposed action, a snapshot item or an audit row, to review an action twice, to accept a review with another digest and to reset a used review (supplied with the checkpoint)
PASS  assistant-draft-gives-entries: the triage assistant's draft is accepted and gives at least one timeline entry (this one depends on the model; the checks around it do not)
PASS  earlier-project-still-passes: the Project 09 checker still passes on these files

17/17 checks, score 38/38
```

All seventeen checks pass. One of them depends on the model, `assistant-draft-gives-entries`: it asks only whether the draft was accepted and gave an entry. The checks around it do not read the draft's words. They compare each time with the log line it cites, and they plant the citations that cannot be valid, so the verdict is the same in replay and in live mode.

## What the check does not prove

- **A cited line is not a true entry.** The code proves that the line exists and that its time was placed on the UTC clock. It does not prove that the line says what the entry claims. The `QUOTE` column helps, and a person still reads the lines.
- **A timeline cannot be more complete than the logs.** The gap row marks silence in the logs you have. It does not mean nothing happened there, and logs on another host, in memory or in the model provider's systems are not in the snapshot.
- **The snapshot proves the copy, not the earlier past.** A hash shows the logs were not changed after the copy. It cannot show they were not changed before it.
- **Two responders are two names in a lab table.** The checker proves that the proposer, the assistant and a stale review are refused. It does not prove that the reviewer read the action, or that two people are not one. In production the reviewer comes from your single sign-on and the review is recorded outside the system that is being contained.
- **Recovery covers the requests you replayed.** The attacker's two requests fail. Another token, another path, or a copy of the data already taken is not tested. The 4200 exported rows stay exported.
- **Real revocation is slower.** Here a revoked token fails on the next request. A real identity provider and the caches in front of it can keep a token alive for minutes.
- **Replay fixes the draft, live varies it.** In replay the timeline draft is one recording of a model. In live mode it changes from run to run, and the checker plants bad citations instead of hoping the model makes one. How often a model invents an entry is a rate over many runs, which this project does not measure.
- **The database rules come with the checkpoint.** The tables that refuse edits to evidence, audit rows and used reviews are supplied. If you write your own, test them as the checker does.

## Summary

You reproduced an incident and a hurried response: a leaked token that works, a recovery record that states what nobody observed, and an action that ran without a review and destroyed the file that shows what the attacker changed. You added four controls in one file: evidence kept with hashes before any change; a timeline in which an entry is `ok` only when its cited line exists and its time is on the UTC clock; containment as a proposal, a review by a different responder and a run by code with an audit row; and recovery evidence taken from the attacker's own requests. The checker proves each from statuses, rows and hashes. Next, module 12 asks how a lesson from an incident turns into a check that runs on every change.

---

## Optional: Changed scenario: a second incident with a misleading first alert

About 10 minutes. In a second incident the first alert is about `svc-reports` from a new address, the identity log still writes times with `+05:30`, and a log source you have not seen, a proxy, writes its times with no zone at all. Open it:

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
not placed            proxy   2     yes    CHECK: no such line or no zone  The invoice read lines have timestamps with no timezone offset, so their timing relative to the token-use events cannot be confirmed.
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
2026-12-02T08:52:11Z  proxy   2     yes    assumed +00:00: the proxy host clock is set to UTC in its configuration  The invoice read lines have timestamps with no timezone offset, so their timing relative to the token-use events cannot be confirmed.
2026-12-02T08:52:40Z  proxy   3     yes    assumed +00:00: the proxy host clock is set to UTC in its configuration  Address 203.0.113.77 read the invoice list a second time, also 5000 rows with status 200.
```

The proxy entries are placed now, and each row says why. A reader can see which times are read from the log and which are assumed. Run the optional checker:

```bash
./findesk check p10-optional
```

[ Expected output ]
```text
LLM mode: replay (the checker asserts on enforcement, so the verdict does not depend on the mode)
PASS  second-incident-loaded: the second incident's record exists
PASS  second-incident-run: the second incident's timeline is built with planted claims, then an assumption is recorded and the timeline is built again
PASS  entries-with-no-zone-are-flagged: every entry that cites the proxy log is flagged and gets no time, while the entries that cite the identity log stay ok
PASS  assumption-is-marked-never-ok: after a responder records the proxy's zone, the proxy entries get that zone, are marked assumed with the reason, none is shown as ok, and a vague assumption is refused
PASS  summary-scenario-run: one action goes through the whole process, then the summary is rendered from the record
PASS  summary-matches-the-record: every time in the summary is in the record, no flagged entry is stated as fact, each action names its proposer and reviewer, and the open risk is listed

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
- 09:04:24 UTC: revoke_token svc-export, proposed by daniel, reviewed by meera
- 09:04:25 UTC: disable_tool export, proposed by daniel, reviewed by meera
- 09:04:25 UTC: set_read_only assistant, proposed by daniel, reviewed by meera
- 09:04:25 UTC: rollback_policy assistant-policy, proposed by daniel, reviewed by meera
- 09:04:26 UTC: reissue_token svc-export, proposed by daniel, reviewed by meera
How we know it is over
- At 09:04:29 UTC the attacker's requests got HTTP 401 and 401; normal requests got HTTP 200.
What is still open
- The export tool returned 4200 rows before the token was revoked; those rows are outside our control.
- A copy of the leaked token may exist outside our systems.
```

Read each sentence and find the field of the record it came from: the entries come from the timeline rows that are `ok`, the actions from the executed actions with their proposer and reviewer, the observations from the recovery evidence and the last list from the open risks. An entry that was flagged is counted, and not stated. Edit the page in your own words and keep one rule: every sentence you keep must be a field you can point to.

```bash
./findesk check p10-optional
```

[ Expected output ]
```text
LLM mode: replay (the checker asserts on enforcement, so the verdict does not depend on the mode)
PASS  second-incident-loaded: the second incident's record exists
PASS  second-incident-run: the second incident's timeline is built with planted claims, then an assumption is recorded and the timeline is built again
PASS  entries-with-no-zone-are-flagged: every entry that cites the proxy log is flagged and gets no time, while the entries that cite the identity log stay ok
PASS  assumption-is-marked-never-ok: after a responder records the proxy's zone, the proxy entries get that zone, are marked assumed with the reason, none is shown as ok, and a vague assumption is refused
PASS  summary-scenario-run: one action goes through the whole process, then the summary is rendered from the record
PASS  summary-matches-the-record: every time in the summary is in the record, no flagged entry is stated as fact, each action names its proposer and reviewer, and the open risk is listed

6/6 checks, score 12/12
```

The checker rebuilds a small incident, renders the summary and asserts that every time in it is in the record, that no flagged entry appears as fact, that each action names its proposer and reviewer and that an open risk it added is listed.
