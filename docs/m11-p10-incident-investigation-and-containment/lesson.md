# Lesson: Incident Investigation and Containment

**Milestone:** Take an incident from first alert to a verified timeline, reviewed containment and recovery evidence.


<Slides src="decks/m11-concepts.html" title="M11 — Incident Investigation and Containment" />

An **alert** is a monitoring warning that something may be wrong. Module 10 built an assistant that does **triage**: it sorts alerts by importance and summarizes each with links to log lines, and takes no action. This module covers the first hour after an alert turns out to be real.

Four terms first.

- **Incident:** an event that harms, or may harm, your systems or your customers' data, and needs a coordinated response.
- **Evidence:** records that show what happened, such as logs, saved settings and database rows.
- **Timeline:** the events of the incident in time order, each one tied to the record that proves it.
- **Containment:** the actions that stop the harm from spreading, taken before you fix the cause.

You will use this when an alert is real and someone asks within the hour what happened and what you stopped.

## From alert to incident: preserve evidence first

Think of a road accident. The first officer on the scene does not tow the cars away. They photograph the positions, note the skid marks, and only then clear the road.

An alert becomes an incident when someone confirms that the harm is real. Then someone becomes **incident lead**, the one person who decides, and owns the **incident record**, the written account of the response (see the end of this lesson). And before anyone changes anything, you **preserve** the evidence, which means you keep an untouched copy.

The urge is to fix at once: restart the service, delete the bad file, replace the key. Each destroys something. A restart clears memory and may overwrite logs. Deleting a document removes what the attacker planted. So copy first, then change. Copy the logs to a place the responders can read but not edit. The copy must be write-once for the system under investigation, and you keep its **digest** (a fingerprint of the data) where that system cannot rewrite it, so you can show the copy was not altered. Save the state of the system: which version of each prompt (the instructions given to the model) and policy file (the settings that say what the assistant may do) is running, which tools are enabled, and which passwords, tokens and keys are active.

NIST, the US standards body, publishes incident response guidance as SP 800-61. Revision 3 (April 2025) says that following its recommendations "can help organizations prepare for incident responses, reduce the number and impact of incidents that occur, and improve the efficiency and effectiveness of their incident detection, response, and recovery activities."

An AI application leaves more evidence than a normal one, and you must save it too:

- **The prompt and the retrieved context** for each model call: what the model was actually shown, including documents it fetched.
- **Tool calls:** which tool, with which arguments, for which tenant. A **tenant** is one customer organization sharing the system with others.
- **Approvals:** who approved which action, as in module 4.
- **Versions:** the model name and the version of the prompt and policy files at the time.

```mermaid
flowchart LR
  A[Alert is real] --> R[Restart and delete]
  R --> L[Logs and files gone]
  L --> G[Cause unknown]
```

```mermaid
flowchart LR
  A[Alert is real] --> S[Copy logs, record state]
  S --> T[Build timeline]
  T --> C[Propose containment]
  C --> V[Verify recovery]
```

"Record state" means saving the versions and settings listed above, before anything changes.

## Build and verify the timeline

Imagine two witnesses to one event, one keeping a diary in Mumbai time and the other in London time. To write one account, you convert both to a single clock, put the entries in order, and attach the diary page each came from. An entry with no page cannot be trusted.

A timeline works the same way. Every entry has a time, a statement, and a pointer to a log line. Use **UTC**, the world standard clock that does not change with time zones or daylight saving.

The triage assistant from module 10 can draft the timeline from the evidence you copied. It does not decide that entries are true. Code and a person check every entry, as in module 10: the cited line must exist, and it must say what the entry claims. Here is a small function that does the code part.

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

Here `logs` maps each **log source** (one system's log) to a list of `(time, text)` pairs, one per log line. `claims` is the list of entries to check, each naming a log source and a line number. `to_utc` reads a time such as `2026-12-01T10:02:11+05:30` and converts it to UTC. The `+05:30` at the end is the **time zone offset**: this clock is 5 hours 30 minutes ahead of UTC, so the time becomes 04:32:11 UTC. Without an offset the function returns nothing, because the time cannot be placed. In `build_timeline`, `found` is true only when the cited line exists (line numbers start at 1, hence `n - 1`). Otherwise `status` says so. The last line sorts by UTC time, unverified rows last.

On two log sources and six claims, it gives the table below. `idp` is the log of the identity provider, the system that signs people and programs in and issues tokens. `gateway` is the log of the API gateway, the front door that records every request. A **service token** is a password-like key that a program, not a person, uses to call another system. One log uses +05:30 and the other UTC.

| Time (UTC) | Source and line | Entry | Status |
|---|---|---|---|
| 04:30:05 | idp 1 | Service token used from a new address | ok |
| 04:32:11 | gateway 1 | First export call by the assistant | ok |
| 04:34:40 | gateway 2 | Export of 4200 rows | ok |
| 04:39:02 | gateway 3 | Policy file changed by a bot | ok |
| 04:41:20 | idp 2 | Token revoked | ok |
| not placed | gateway 9 | Attacker also read the audit table | CHECK: no such line or no zone |

The last entry cites line 9 of a log with three lines. It is a guess, and the code caught it.

This code checks only that a line exists, so a person reads each cited line for what it means. Mark anything unproven as a **gap** (nothing in the logs covers this period) or an **assumption** (we think this happened, with no line to show it). An entry is **supported** only when its quoted text appears in every log line it cites. Otherwise mark it unsupported and keep it out of the summary, but leave it on the timeline. A timeline that admits its gaps is more useful than a smooth one.

## Contain with reviewed actions

Think of a fire brigade at a building. They close the fire doors and shut the gas valve first, and do not start repairs while the fire is moving. On a big site, one person turns the valve while a second confirms it is the right one.

Containment has the same order: **contain first, then eradicate and recover.** To **eradicate** is to remove the cause, such as the planted document. To **recover** is to return to normal service. Containment stops the spread now and should be **reversible** (easy to undo).

For an AI application, the usual containment options are:

- **Revoke or rotate a credential** (a password, token or key). To revoke is to cancel it; to rotate is to replace it and cancel the old one.
- **Disable a tool or an integration,** such as the export tool.
- **Block a tenant or a token** that is sending the harmful requests.
- **Switch the assistant to read-only,** so it can still answer but cannot change anything.
- **Roll back a prompt or policy file:** return to the last version that was known to work well.

Each option can hurt: disabling a tool breaks every customer who uses it, so a second person checks the decision. When several incidents are open at once, collect evidence for each of them first, before any containment that changes shared state.

Use the pattern from module 4, applied to responders. One person **proposes** the action, a different person **reviews** it, and code **executes** it and writes the **audit record**: a log entry that says who did what, when, and who approved it. The responder never runs the command directly.

```json
{
  "action": "revoke_token",
  "target": "svc-export",
  "proposed_by": "responder-1",
  "reviewed_by": "responder-2",
  "executed_by": "containment-script",
  "executed_at": "2026-12-01T04:41:20Z",
  "undo": "reissue_token svc-export"
}
```

`action` and `target` say what is done and to what; `svc-export` is the service token used by the export feature. `proposed_by` and `reviewed_by` must be two different people, and code refuses the action if they match. `executed_by` names the script, which shows a person did not type it. `executed_at` is in UTC (the `Z` means UTC), so it fits the timeline. `undo` says how to reverse it; if an action cannot be undone, say so and require a stronger review.

An action suggested by the AI assistant is a proposal like any other: a reviewer checks it and code runs it. The assistant never holds the revoke command, for the same reason the agent in module 4 did not hold the refund tool.

## Prove recovery and write the incident record

Think of a mechanic handing a car back. They test-drive it and give you a job card of what they changed.

Recovery evidence has two halves: the path is closed, and normal use works. Tests assert on what code can see: an HTTP status, a database row, a log line.

- **The path is closed.** Send the same request the attacker used. Expect a refusal, such as HTTP 401 (the token is not valid) for the revoked token. Test the leaked credential on every path it could use, not only the one the attacker used, and take that credential from the incident record, not from whoever asks. Revoking it is what ends the access; disabling one tool or one setting does not.
- **Normal use works.** Send a legitimate request with the new credential and expect HTTP 200 ("success"). A fix that blocks everyone passes the first test and fails the second.
- **The actions were recorded.** One audit row per containment action, with a reviewer who differs from the proposer.
- **The change is visible.** The policy file now running matches the rolled-back version, checked by a hash (a fingerprint of the file).

Test the weak fixes too. Each should fail your checks: deleting the planted document while the stolen token still works; revoking one token and missing a second one the same service holds; disabling the tool in the interface while the API still accepts the call; writing "rotated" in the notes while the old key is still accepted. If one passes, the check is too weak.

The **incident record** is the product of the whole exercise. It holds the verified timeline, each action with its proposer, reviewer and time, the recovery evidence, and the open risks. Someone who joins next week must be able to follow it, and an auditor must be able to check it.

### What remains at risk

- **Evidence destroyed by an early restart.**
- **An unverified AI-written timeline.** One invented entry in a fluent draft can mislead the whole response.
- **Containment that warns an attacker or breaks customers.** Choose the least visible action that stops the harm, and say what it breaks.
- **Credentials missed in rotation.** One forgotten token or key lets the attacker back in.
- **Lessons never turned into a check.** If the fix lives only in the record, the weakness can return.

:::tip[60-second recap card]

- Copy logs to a write-once place and record state before you change anything. Keep the copy's digest where the system cannot rewrite it.
- Put every timeline entry on one UTC clock with a pointer to a log line. Code checks the line exists, and a person checks it says what the entry claims. A supported entry has its quoted text in every cited line; otherwise mark it unsupported.
- Contain first, then eradicate and recover. One person proposes, another reviews, code executes and writes the audit record. Keep each action reversible where possible.
- With several incidents open, evidence first for each, then containment that changes shared state.
- Prove recovery on every path the leaked credential could use. Revoking it ends the access. Weak fixes must fail the tests.

Next, module 12 asks what this module leaves open: how do you turn each lesson into a check that runs on every change, before release?

:::
