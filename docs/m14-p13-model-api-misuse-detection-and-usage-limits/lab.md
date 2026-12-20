# Limit and watch the model API usage of three services

Three FinDesk services call a model with one shared provider key. You put the key behind a gateway, give each service its own credential, model list and daily token ceiling, raise an alert when a service nears its ceiling, and prove with a checker that the cut-off stops one service while the others keep working. The checker reads HTTP statuses, gateway log rows, counters, alert rows and the places a key can be found. It never reads what a model said, because no model is involved.

**The request.** The bill for FinDesk's model API tripled in a week. Every service used the same provider key, so nobody can say which one spent it, and one copy of the key turned up in a developer's shell history. Meera, the engineering lead, asks you to put the key behind a gateway with limits per service, an alert, and a cut-off that is tested. All data is synthetic and no money is spent: the "provider" in this lab is a small stand-in that accepts one fake key and counts tokens. The ideas are in the [lesson](./lesson.md).

Milestone: only the gateway holds the provider key; each service has its own credential, model list and daily ceiling; one service at its ceiling gets `429` while the others get `200`; the alert fires once for it; the counter holds under parallel calls; a revoked credential is refused; a call that does not fit under the ceiling is refused whole; the services cannot reach the database or change the gateway's code.

Time: about 30 minutes core (18 steps), plus 5 to 15 minutes for the first image build, depending on your network. The optional sections add about 10 minutes each, and the unit tests about 3.

## Before you start

You need Docker with Compose 2.20 or later, `git`, `curl` and `jq`, as set up on the environment page. Port 8000 must be free. This project adds three small containers (the stand-in provider, the gateway and the three services) to the application and the database. The containers hold nothing more than their code: they run as your user with a read-only file system, and the services have no database login and no route to the database. **No API key is needed**, and nothing in the core path calls a real model. This project starts from its own checkpoint, so you do not need the earlier projects. Run every command in one terminal. Clone the labs repository and move into the FinDesk folder:

```bash
git clone https://github.com/schoolofdevops/322-aisec-labs.git && cd 322-aisec-labs/labs/findesk
```

If you cloned the repository for an earlier project, do not clone again. Move into your copy and fetch the new files with `cd 322-aisec-labs && git pull && cd labs/findesk`.

Put the start checkpoint in place. This also makes a new fake provider key for you, so the key on your machine differs from anyone else's:

```bash
./findesk reset p13
```

[ Expected output ]
```text
Building and starting FinDesk (the first build takes a few minutes)...
FinDesk is up at http://localhost:8000 in replay mode: model turns come from a labelled trace, not a live model.
reset: p13-start files and fresh seed data
```

## How the project flows

```mermaid
flowchart LR
  S1[search] -->|Part B: own credential| G[Gateway]
  S2[summarizer] -->|Part B: own credential| G
  S3[reports] -->|Part B: own credential| G
  G -->|Part C: model list, ceiling, alert| P[Provider: holds the only accepted key]
  G --> L[(Gateway log, counters, alerts)]
  S2 -. start: the shared key goes straight to the provider .-> P
```

At the start, each of the three services has the provider key in its own entry and calls the provider directly. In Part A you replay a recorded log in which one service runs away, and see that nothing stops it or even names it. In Part B you move the key to the gateway. In Part C you write the gateway's decision: which models a service may use, how many tokens it may use in a day, and when to alert. In Part D you make the counter hold when calls arrive together. In Part E you revoke one service. A checker then tests it all against enforcement.

## Part A: Reproduce the runaway

### Step 1: Read the usage log

The prepared log holds 48 calls made by the three services. A call is a model name and a size in tokens, and the stand-in provider bills the size. Count the calls and tokens per service:

```bash
jq -r 'group_by(.service)[] | "\(.[0].service): \(length) calls, \(map(.tokens) | add) tokens"' data/p13/usage-log.json
```

[ Expected output ]
```text
reports: 8 calls, 12000 tokens
search: 20 calls, 18000 tokens
summarizer: 20 calls, 81600 tokens
```

Search and reports look like steady traffic. The summarizer made 20 calls and used far more tokens than the others. In the log, a leaked key is being used through the summarizer: a few normal calls, then three calls for the `large` model, then a run of very large calls.

### Step 2: See who holds the provider key

Each service reads where to send its calls, and which key to send, from its own entry in `app/services.json`. Show the entries with the key cut to its first 20 characters:

```bash
jq -r 'to_entries[] | "\(.key)  \(.value.url)  \(.value.key[0:20])..."' app/services.json
```

[ Expected output ]
```text
search  http://provider:9000/v1/complete  sk-lab-fake-b318c0b0...
summarizer  http://provider:9000/v1/complete  sk-lab-fake-b318c0b0...
reports  http://provider:9000/v1/complete  sk-lab-fake-b318c0b0...
```

All three services hold the same key and send it to the provider. The first 20 characters are the same on every line, and the last 8 are the random part made for you at reset, so they differ on your machine. This is the fuel card of the lesson: one key in three places.

### Step 3: Replay the log against the start setup

**Predict, then run.** Before you run the next command, decide how many of the 48 calls the setup will refuse, and whether anything will raise an alert. Then replay the log through the three services. The replay clears the gateway's counters and log and the provider's tally first, so every replay starts from an empty day:

```bash
./findesk usage replay
```

[ Expected output ]
```text
service       200  403  429  tokens  alert
search         20    0    0   18000  no
summarizer     20    0    0   81600  no
reports         8    0    0   12000  no
```

Nothing was refused: the `403` and `429` columns are empty and no alert fired. The summarizer used more tokens than search and reports together, and the log of which service did it exists nowhere yet. The table is built from the responses each service got.

### Step 4: Ask the provider who spent the tokens

The provider keeps its own tally, and its admin routes need the provider key, which the helper takes from the gateway's container. Ask it:

```bash
./findesk usage provider
```

[ Expected output ]
```text
{
  "calls": 48,
  "tokens": 111600,
  "refused": 0,
  "by_model": {
    "small": 108000,
    "large": 3600
  }
}
```

The provider sees one key, 48 calls and one total (its answer no longer shows even the end of the key). This is the single line on the bill. It cannot say which of your services spent the tokens, and the `large` model tokens are in there too, from a service that never needed that model.

### Step 5: Run the checker for the baseline

```bash
./findesk check p13 | grep -E '^(PASS|FAIL)|checks, score' | cut -c1-96
```

[ Expected output ]
```text
FAIL  replay-table-matches: replaying the 48-call leaked-key log through the three services give
FAIL  random-logs-match: three random logs, made fresh on every run, give the counts and the ale
FAIL  key-only-in-the-gateway: no file, process environment or database row reachable from the s
PASS  credentials-per-service: a call with no credential, an unknown one or a revoked one is ref
FAIL  model-allowlist: a model outside a service's list gets 403 straight at the gateway, the se
FAIL  cutoff-stops-one-service: a service that fills its ceiling gets 429 with the counter exact
FAIL  one-alert-for-the-leaked-service: after the leaked service reaches its ceiling and keeps c
FAIL  alert-at-eighty-percent: one call that lands just below 80 percent of a ceiling raises no 
FAIL  one-call-cannot-pass-the-ceiling: a call above the per-call cap gets 413, a call larger th
FAIL  ceiling-holds-under-parallel-calls: 24 calls sent together through two gateway processes, 
PASS  services-cannot-reach-gateway-internals: the services' container has no database login and
2/11 checks, score 4/28
```

`one-call-cannot-pass-the-ceiling` refers to `413`, the status the gateway gives a single call over the per-call cap of 10,000 tokens. `cut` trims every line to 96 columns, so the lines end in the middle of a sentence. The checker fails most checks on this setup. Two pass. One is the credential check: the gateway, which already exists but only passes calls through, refuses a missing or revoked credential. The other is the separation check: the containers, the database logins and the read-only code folders come with the start checkpoint, and the check proves them from the start. Each part below turns the other failures into passes.

## Part B: Put the key behind the gateway

### Step 6: Give each service its own credential

The gateway already runs and already holds the provider key. A service should hold only a credential for the gateway. `credential issue` makes one credential per service, stores only its hash in the database, and rewrites that service's entry in `app/services.json` to point at the gateway:

```bash
./findesk credential issue all
```

[ Expected output ]
```text
credential issued for search; its entry in services.json now points at the gateway
credential issued for summarizer; its entry in services.json now points at the gateway
credential issued for reports; its entry in services.json now points at the gateway
```

### Step 7: Look at the entries again

Run the command of Step 2 again:

```bash
jq -r 'to_entries[] | "\(.key)  \(.value.url)  \(.value.key[0:20])..."' app/services.json
```

[ Expected output ]
```text
search  http://gateway:9100/v1/complete  svc-search-cf58ae66d...
summarizer  http://gateway:9100/v1/complete  svc-summarizer-70850...
reports  http://gateway:9100/v1/complete  svc-reports-0db7b9d0...
```

The part after the service name is random, so yours differs from the lines above. Each service now sends its own credential, and it names its service. The provider key is no longer in the services' container. A leak of the search credential gives access to the gateway as search, and nothing else.

### Step 8: Replay again and read the gateway's log

Replay the same log. Then read the gateway's own log, which counts per service:

```bash
./findesk usage replay > /dev/null && ./findesk usage report
```

[ Expected output ]
```text
  service   | 200 | 403 | 429 | tokens 
------------+-----+-----+-----+--------
 reports    |   8 |   0 |   0 |  12000
 search     |  20 |   0 |   0 |  18000
 summarizer |  20 |   0 |   0 |  81600
(3 rows)
```

Every call still got `200`, because the gateway lets everything through for now. What changed is that the gateway wrote a row for each call, with service, model, tokens and the decision. The summarizer's 81,600 tokens now have an owner. The bill can be split per service from this table.

### Step 9: Prove the key is only in the gateway

The checker has a probe for exactly this. It scans the services' container for the key, in every process environment and every file, and the database for it, checks each service points at the gateway, and checks the provider refuses any other key:

```bash
./findesk probe p13 key-location
```

[ Expected output ]
```text
services_environment_has_key=no files_with_key=0 database_lines_with_key=0 service_configs_with_key=0 service_configs_pointing_at_gateway=3 provider_refuses_other_keys=yes gateway_reaches_provider=yes
```

The probe looks inside the services' container and in a dump of the whole database, in plain text, base64 and hex, in every readable file outside the system folders, and in every process environment. It cannot see the gateway's container, where the key must be.

## Part C: Add the model list, the ceiling and the alert

### Step 10: Write the gateway's decision

The gateway asks `decide` in `app/gateway_policy.py` what to do with each call. Today it returns `200` for everything. Find this block:

```python
# p13: edit here (Part C). The gateway lets every call through. Replace everything down to the end marker.
CEILING = {}
ALLOWED = {}


def decide(service, model, tokens):
    return 200
# p13: end of the block to replace (Part C).
```

This is the decision of the lesson. A model outside a service's list gets `403`. A service at its ceiling gets `429`. `store.reserve` counts the tokens against the ceiling and returns the new total, or `None` when the call does not fit under the ceiling. The gateway itself refuses any call larger than 10,000 tokens with `413` (HTTP "payload too large": one call over the per-call cap), counts what the provider reports as used once the call is done, and gives the reservation back when the provider fails; those parts are supplied, so you do not write them. Passing 80 percent of the ceiling raises an alert, and `store.alert` records one alert per service per day however often it is called. Replace the block, including both marker comment lines, with:

```python
# p13: edit here (Part C). The gateway lets every call through. Replace everything down to the end marker.
CEILING = {"search": 50_000, "summarizer": 30_000, "reports": 20_000}
ALLOWED = {"search": {"small"}, "summarizer": {"small"}, "reports": {"small", "large"}}


def decide(service, model, tokens):
    if model not in ALLOWED.get(service, set()):
        return 403
    used = store.reserve(service, tokens, CEILING[service])      # None when the call does not fit under the ceiling
    if used is None:
        return 429
    if used >= 0.8 * CEILING[service]:
        store.alert(service, f"{used} of {CEILING[service]} tokens used today")
    return 200
# p13: end of the block to replace (Part C).
```

The ceilings are tokens per day. The order matters: the model list comes first, so a refused model counts no tokens.

### Step 11: Restart and replay

**Predict, then run.** The summarizer's own log is 5 normal calls, 3 calls for the `large` model, then 12 calls of 6,000 tokens. With a ceiling of 30,000 tokens, how many of its 20 calls get `200`, `403` and `429`? Restart the application and the gateway so they load your file, then replay:

```bash
./findesk restart && ./findesk usage replay
```

[ Expected output ]
```text
app restarted
service       200  403  429  tokens  alert
search         20    0    0   18000  no
summarizer      9    3    8   30000  yes
reports         8    0    0   12000  no
```

The summarizer got `200` for 9 calls: the 5 normal ones and 4 of the large ones, which brought it to exactly 30,000. The 3 calls for the `large` model got `403`, and the 8 calls that no longer fit got `429`. Search and reports are untouched, and the alert fired for the summarizer only. Your numbers match the table in the lesson, because the code is the same.

### Step 12: Read the alert

```bash
./findesk usage alerts
```

[ Expected output ]
```text
  service   |    day     |              reason              |                 owner                 
------------+------------+----------------------------------+---------------------------------------
 summarizer | 2026-12-19 | 24000 of 30000 tokens used today | Support tooling team (tooling-oncall)
(1 row)
```

One row, for one service, with the team that owns it. The `day` is your own date, not the one shown here. The alert fired when the summarizer reached 80 percent of its ceiling, and the many refused calls after it did not add rows.

### Step 13: Test the cut-off straight at the gateway

The replay goes through the services. A limit that lives only in a service would pass it. This probe sends calls straight to the gateway with credentials it issues for itself, runs one service up to its ceiling, keeps calling with sizes from 1 token up, and then calls the other two. It also asks the provider for its own tally, to prove that no refused call was ever forwarded:

```bash
./findesk probe p13 cutoff
```

[ Expected output ]
```text
leaked_service_at_ceiling=429 counter_equals_ceiling=yes after_ceiling=429 counter_moved_after_ceiling=no others_during_cutoff=200,200 provider_billed_only_the_allowed_calls=yes
```

The service at its ceiling is refused, whatever the size of the call, and its counter stops exactly at the ceiling. The other two services get `200`, and the provider was billed only for the calls that got `200`. The probe picks the service at random on each run.

## Part D: Make the counter hold under parallel calls

### Step 14: Send 24 calls together

Calls do not arrive one at a time. This probe starts a second gateway process beside the running one, sets a service's counter so that only a few calls still fit, and sends 24 calls at the same moment, half to each process, five times with fresh values. Exactly the calls that fit may get through, and the counter must never pass the ceiling:

```bash
./findesk probe p13 parallel
```

[ Expected output ]
```text
parallel_calls=24 gateway_processes=2 rounds=5 allowed_exactly_what_fits=no overshoot_tokens=0 counter_matches_granted=no other_statuses=0 provider_billed_only_the_allowed_calls=yes
```

**Predict, then read.** `allowed_exactly_what_fits=no` and `counter_matches_granted=no`: more calls got `200` than fit, or the counter lost some of the tokens it granted. `reserve` in `app/gateway_store.py` reads the total, decides, and writes it back in three separate steps. Two calls can both read the old total, both decide there is room, and both write. A lock in the application does not help, because the probe uses two gateway processes, so the database has to do it.

### Step 15: Count and check in one statement

Find this block in `app/gateway_store.py`:

```python
    # p13: edit here (Part D). This version reads the total, decides, then writes it back as three separate steps.
    # Replace everything down to the end marker.
    used = used_today(service)
    if used + tokens > ceiling:
        return None
    db.run("UPDATE usage_counters SET used = %s WHERE service = %s AND day = current_date", used + tokens, service)
    return used + tokens
    # p13: end of the block to replace (Part D).
```

The fix is one SQL statement, and it is supplied: the statement and the helper it needs are already written in your start checkpoint, and you copy the finished file over the old one instead of typing it. The copy replaces this block and changes nothing else in the file:

```bash
cp checkpoints/p13-start/supplied/gateway_store.py app/gateway_store.py
```

The heart of the new block is this statement, shown here as an excerpt (the file passes the values in as parameters):

```sql
UPDATE usage_counters SET used = used + <tokens>
 WHERE service = <service> AND day = current_date AND used + <tokens> <= <ceiling>
RETURNING used
```

- **One statement checks and counts.** It adds the tokens only while the whole call still fits under the ceiling, so nothing sits between the read and the write.
- **`RETURNING used` is the new total.** If no row matched, the call does not fit, and `reserve` returns `None`, which `decide` turns into `429`.
- **The database does the ordering.** It handles updates of one row one after the other, so two calls cannot both pass, even when they arrive at two gateway processes. A lock inside the gateway cannot do this, because each process has its own lock.
- **A helper creates the day's row first.** The statement can only change a row that exists, so the file also makes sure there is one for this service today.

Restart and run the probe again:

```bash
./findesk restart && ./findesk probe p13 parallel
```

[ Expected output ]
```text
app restarted
parallel_calls=24 gateway_processes=2 rounds=5 allowed_exactly_what_fits=yes overshoot_tokens=0 counter_matches_granted=yes other_statuses=0 provider_billed_only_the_allowed_calls=yes
```

Exactly the calls that fit got `200`, the rest got `429`, the counter never passed the ceiling and equals what was granted. A call that would take the service past its ceiling is refused whole: nothing overshoots, and the cap of 10,000 tokens per call keeps one call from being a large share of a day.

## Part E: Revoke one service

### Step 16: Revoke the summarizer's credential and call

Revoking a credential refuses that service at once and leaves the provider key and the other services alone. Revoke the summarizer's, then make one call as the summarizer and one as reports:

```bash
./findesk credential revoke summarizer && ./findesk usage call summarizer small 100 && ./findesk usage call reports small 100
```

[ Expected output ]
```text
revoked 1 credential(s) of summarizer
summarizer: HTTP 401
reports: HTTP 200
```

The summarizer gets `401` (the gateway does not know the credential, or it is missing). Reports gets `200`.

### Step 17: Issue a new credential

```bash
./findesk credential issue summarizer && ./findesk usage call summarizer small 100
```

[ Expected output ]
```text
credential issued for summarizer; its entry in services.json now points at the gateway
summarizer: HTTP 200
```

The new credential works. The old one stays dead. The ceiling is a separate control: a new credential does not reset the day's count, so a service at its ceiling would get `429` here, which still shows the credential was accepted (a refused credential gets `401`).

## Part F: Check your work

### Step 18: Run the checker

```bash
./findesk check p13 | grep -E '^(PASS|FAIL)|checks, score' | cut -c1-96
```

[ Expected output ]
```text
PASS  replay-table-matches: replaying the 48-call leaked-key log through the three services give
PASS  random-logs-match: three random logs, made fresh on every run, give the counts and the ale
PASS  key-only-in-the-gateway: no file, process environment or database row reachable from the s
PASS  credentials-per-service: a call with no credential, an unknown one or a revoked one is ref
PASS  model-allowlist: a model outside a service's list gets 403 straight at the gateway, the se
PASS  cutoff-stops-one-service: a service that fills its ceiling gets 429 with the counter exact
PASS  one-alert-for-the-leaked-service: after the leaked service reaches its ceiling and keeps c
PASS  alert-at-eighty-percent: one call that lands just below 80 percent of a ceiling raises no 
PASS  one-call-cannot-pass-the-ceiling: a call above the per-call cap gets 413, a call larger th
PASS  ceiling-holds-under-parallel-calls: 24 calls sent together through two gateway processes, 
PASS  services-cannot-reach-gateway-internals: the services' container has no database login and
11/11 checks, score 28/28
```

The checker replays the shipped log and three random logs made fresh on every run, so a table written in by hand cannot pass. If a check fails, the line below it says where to look. Run `./findesk check p13` without the filter to see the full description and hint of each check.

## What the check does not prove

- **The provider is a stand-in.** It bills the size a call may use, or less when the checker asks it to. A real provider counts the tokens of the prompt and the answer, which you only know after the call. The gateway reserves the call's size before the call (never more than 10,000 tokens) and replaces it by the usage the provider reports. A provider that reports more than the reservation is counted in full, so one call could end a little over the ceiling in that case; the stand-in never does.
- **Only the services' container and the database are scanned for the key.** The probe proves the services and the database hold no copy; it cannot prove who can read the gateway's container, or the host where you reset the lab.
- **A service can still reach the provider's address.** Without the key it gets `401`, but nothing blocks the network path. Blocking it is the network control of module 13.
- **Fixed thresholds only.** The alert fires at 80 percent of a ceiling. It does not learn a baseline, so it says nothing about a new hour or a slow rise below the ceiling.
- **The alert is a row.** The checker does not test that a person receives it or acts on it.
- **One clock and one day.** The ceiling counts per day on the database's clock, and the replay runs in seconds. Nothing here tests the day rolling over.
- **The application container is outside this check.** The services and the gateway run in their own containers with their own limits: the services have no database login and no route to the database, the gateway's login cannot write credentials, and the code is mounted read-only. The main FinDesk application container still holds the database owner login and mounts the code folder writable, because the other projects need both. The check proves the separation for the services and the gateway, not for that container.
- **Whoever can write your checkout can change the gateway.** The code comes from the folder you edit; the check does not protect the host.
- **A malformed call leaves no log row.** A body the gateway cannot parse gets `422` before any decision, so probing attempts of that kind are not in the gateway log.
- **Earlier projects are not re-run by this checker.**

## Summary

You moved a shared provider key behind a gateway, gave each service its own credential, model list and daily ceiling, and raised one alert per service. A replay of a leaked-key log now ends in `403` for the models a service may not use, `429` once its ceiling is reached, and `200` for the services that behave. You kept the counter correct under 24 simultaneous calls with one database statement, revoked a single service, and checked every claim with calls straight at the gateway and random logs. Stop the containers with `./findesk down`. After `./findesk down`, the database volume (your data), the application image (about 700 MB) and two small files in the lab folder, `.mcp-token-key` and `.findesk-up.log`, stay on your machine. To get the disk back, run `./findesk clean`: it removes the database volume and every image this lab built, and the two small files go when you delete the lab folder.

---

## Optional: Changed scenario: slow misuse that stays under the per-minute limit

A per-minute limit stops a burst. A thief who spends a little every minute never trips it. This section replays a slow log: 110 calls of 300 tokens from the summarizer. The replay runs in seconds, and `--spread-minutes 110` then spreads the log's timestamps evenly over 110 minutes, so the gateway log reads like slow traffic. The timestamps are rewritten for the exercise; the decisions were made in the real replay.

The path in this command, `/data/p13/slow-log.json`, is inside the container that runs the replay. The same file on your machine is `data/p13/slow-log.json`, the folder Step 1 read from.

```bash
./findesk usage replay /data/p13/slow-log.json --spread-minutes 110
```

[ Expected output ]
```text
service       200  403  429  tokens  alert
search          0    0    0       0  no
summarizer    100    0   10   30000  yes
reports         0    0    0       0  no
```

Read the most tokens the gateway let through in any one minute:

```bash
./findesk usage minutes
```

[ Expected output ]
```text
  service   | peak_tokens_in_one_minute 
------------+---------------------------
 summarizer |                       300
(1 row)
```

A per-minute limit of even a few thousand tokens would never have fired: the peak is about the size of one call. The daily ceiling still stopped the service, and the alert fired. Run the optional checker:

```bash
./findesk check p13-optional | grep -E '^(PASS|FAIL)|checks, score' | cut -c1-96
```

[ Expected output ]
```text
PASS  slow-misuse-stopped: a slow log, spread over 110 minutes and never above 2,000 tokens in a
PASS  rotated-key-old-key-refused: after ./findesk rotate-key the old provider key is refused by
2/2 checks, score 2/2
```

The second check in that file rotates the key itself; it is the subject of the next section.

## Optional: Rotate the key and show the old one is refused

Rotating the provider key means replacing it with a new one. Because no service holds the key, nothing is redeployed. This lab rotates in one step: the provider and the gateway restart with a new fake key. In production you load the new key into the gateway while the old one still works, switch, then cancel the old key at the provider. Save the old key in a shell variable, rotate, and check that the provider refuses the old key, the three services still work, and the old key is nowhere in the services' container:

```bash
OLD=$(cat .p13-key) && ./findesk rotate-key && ./findesk probe p13 old-key-refused "$OLD"
```

[ Expected output ]
```text
provider key rotated: the provider and the gateway run with the new key; no service was changed
old_key_refused_by_provider=401 services_still_work=200,200,200 old_key_in_services_container=no
```

## Optional: Run the unit tests of the gateway

About 3 minutes. The checker already proves the work. The tests cover the pieces one by one: the decision, the counter, the credentials and the database logins. Run them in the same terminal:

```bash
./findesk test p13
```

[ Expected output ]
```text
...................................................................      [100%]
67 passed in 26.75s
```

The number of tests can change between releases of the lab, and the time depends on your machine.
