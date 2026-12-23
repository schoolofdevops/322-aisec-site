# Limit and watch the model API usage of three services

Three FinDesk services call a model with one shared provider key. You put the key behind a standard open-source LLM gateway, LiteLLM proxy, and use its admin API to give each service its own virtual key with a model list, a daily ceiling and a budget alert. The gateway, its API and its log are the tools you would use on your own system; the lab only supplies a stand-in provider, a webhook receiver and a checker. The checker reads HTTP statuses, rows of the gateway's spend log, the alerts the receiver got, and the provider's own tally. It never reads what a model said, because no model is involved.

**The request.** The bill for FinDesk's model API tripled in a week. Every service used the same provider key, so nobody can say which one spent it, and one copy of the key turned up in a developer's shell history. Meera, the engineering lead, asks you to put the key behind a gateway with limits per service, an alert, and a cut-off that is tested. All data is synthetic and no money is spent: the "provider" in this lab is a small stand-in that accepts one fake key. The ideas are in the [lesson](./lesson.md).

Milestone: only the gateway holds the provider key; each service has its own virtual key, with a model list and a daily ceiling set through the gateway's admin API; a service at its ceiling gets `429` while the others get `200`; a call that arrives after the gateway has recorded a key's spend at its ceiling is refused before it reaches the provider; calls sent together that declare `max_tokens` are counted exactly, and two calls sent together at the ceiling show the window in which a spend is not yet recorded; a blocked key is refused on its next call; the budget alert reaches a local receiver at 80 and at 100 percent; the services cannot reach the database or the gateway's configuration.

Time: about 35 minutes core (25 command blocks), of which the machine takes about 7 minutes: the replays take 20 to 40 seconds each, the window step 7 seconds, and the final checker run about 4 minutes (180 to 290 seconds in our runs). The rest is reading and typing. The first start is extra: it pulls an image of about 840 MB (compressed) and builds the application image, which depend on your network. The optional sections take about 2 to 5 minutes each (the slow-misuse section is the longest, because its replay sends 110 calls), and the unit tests a few seconds. The two checker runs of an earlier version of this page took 5 to 6 minutes each; the baseline run is now two probes in Step 5, and the calls that declare no size are an optional section. The recording window of Step 17 stays in the core path because it is the lesson that carries over to any gateway, which is why the core path takes about 35 minutes and not 30.

## Before you start

You need Docker with Compose 2.20 or later, `git`, `curl` and `jq`, as set up on the environment page. Ports 8000 (the application) and 4000 (the gateway, published on 127.0.0.1 only) must be free. This project adds a gateway, a stand-in provider, an alert receiver, the three services and a container for the checker to the application and the database. **Plan for the gateway's weight.** LiteLLM is a large Python application: the image is about 840 MB to pull (about 3.8 GB on disk), it takes 20 to 65 seconds to become healthy, depending on the machine (it creates more than 100 database tables on its first start; we counted 125), and it uses about 0.85 GiB of memory. On the machine this page was written on, `./findesk reset p13` took 43 to 70 seconds with the images already present, and the whole stack used about 1.1 GiB (`docker stats --no-stream`). The commands that start it wait for the gateway's health check, so you never need to wait by hand. **No API key is needed**, and nothing in the core path calls a real model. This project starts from its own checkpoint, so you do not need the earlier projects. Run every command in one terminal. Clone the labs repository and move into the FinDesk folder:

```bash
git clone https://github.com/schoolofdevops/322-aisec-labs.git && cd 322-aisec-labs/labs/findesk
```

If you cloned the repository for an earlier project, do not clone again. Move into your copy and fetch the new files with `cd 322-aisec-labs && git pull && cd labs/findesk`.

Put the start checkpoint in place. This makes two new fake keys for you (the provider's key and the gateway's master key), so they differ from anyone else's, and it gives you an empty gateway:

```bash
./findesk reset p13
```

[ Expected output ]
```text
Building and starting FinDesk (the first build takes a few minutes)...
FinDesk is up at http://localhost:8000 in replay mode: model turns come from a labelled trace, not a live model.
reset: p13-start files and fresh seed data
```

`./findesk reset p13` removes the containers and the database volume before it starts, so every reset gives an empty gateway: no keys, no spend, no alerts. Running it twice leaves the same state. A reset also removes the working files of the other projects, such as the folders of Project 05 and Project 06; if you ran Project 08 first and its `app/evals` folder still holds reports or a baseline, a first line `removed app/evals (the reports and the baseline are in it)` tells you they were deleted.

## How the project flows

```mermaid
flowchart LR
  S1[search] -->|Part B: own virtual key| G[LiteLLM gateway]
  S2[summarizer] -->|Part B: own virtual key| G
  S3[reports] -->|Part B: own virtual key| G
  G -->|Part C: model list, ceiling| P[Stand-in provider: holds the only accepted key]
  G --> L[(Spend log in the gateway's own database)]
  G -->|alerts at 80 and 100 percent| R[Webhook receiver]
  S2 -. start: the shared key goes straight to the provider .-> P
```

At the start, each of the three services has the provider key in its own entry and calls the provider directly. In Part A you replay a recorded log in which one service runs away, and see that nothing stops it or even names it. In Part B you create one virtual key per service through the gateway's admin API and point the services at the gateway. In Part C you set each key's model list, ceiling and soft budget with the same API. In Part D you send calls in parallel, in Part E you block a key, and in Part F you look at what the services can reach. A checker then tests it all against enforcement.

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
search  http://provider:9000/v1/chat/completions  sk-lab-fake-8598b14b...
summarizer  http://provider:9000/v1/chat/completions  sk-lab-fake-8598b14b...
reports  http://provider:9000/v1/chat/completions  sk-lab-fake-8598b14b...
```

All three services hold the same key and send it to the provider. The first 20 characters are the same on every line, and the last 8 are the random part made for you at reset, so they differ on your machine. This is the fuel card of the lesson: one key in three places.

### Step 3: Replay the log against the start setup

**Predict, then run.** Before you run the next command, decide how many of the 48 calls the setup will refuse, and whether anything will raise an alert. Then replay the log through the three services. The replay empties the day first (it resets each service key's spend, clears the gateway's spend log, the provider's tally and the receiver's list of alerts), so every replay starts clean. When the calls sent to a service add up to its ceiling, the replay also waits until `GET /key/info` shows that spend recorded before it sends the next call to that key (Step 17 shows why, and "What the check does not prove" says what that does and does not cover; the replay uses your own keys, so in rare runs its table can differ by a call or two). The replay prints nothing until it has sent all 48 calls: it takes about 20 seconds here, and 30 to 40 seconds in Steps 9 and 13, where it also waits for the gateway to record a key's spend:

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

The provider keeps its own tally, and its admin routes need the provider key, which the helper takes from the checker's container. Ask it:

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

The provider sees one key, 48 calls and one total. This is the single line on the bill. It cannot say which of your services spent the tokens, and the `large` model tokens are in there too, from a service that never needed that model.

### Step 5: See the problem through two of the checker's probes

The checker is ten probes, one per check, and the whole run is long: on the start checkpoint it took 260 to 292 seconds in our runs, about 4 to 5 minutes, because it sends real traffic through the gateway and waits for the gateway to write its spend log. You run all of it once, in Step 20. For now run two of its probes, one for where the key is and one for the cut-off; each prints one line and takes a few seconds:

```bash
./findesk probe p13 key-location
./findesk probe p13 cutoff
```

[ Expected output ]
```text
services_environment_has_key=no files_with_key=1 database_lines_with_key=0 service_configs_with_key=3 service_configs_pointing_at_gateway=0 service_keys_belong_to_their_service=0 service_keys_are_distinct=no provider_refuses_other_keys=yes gateway_reaches_provider=yes
no_service_key_with_a_ceiling_on_the_gateway
```

`service_configs_with_key=3` and `service_keys_are_distinct=no` are Step 2 again: all three services hold the provider key. `service_configs_pointing_at_gateway=0` says no service calls a gateway yet, and the second line says the gateway holds no key with a ceiling, so there is nothing to cut off. `files_with_key=1` counts the files in the services' container that hold a key; here it is the one file the services read their key from, `app/services.json`. The full checker run on the start checkpoint gives `4/10 checks, score 10/26` (we ran it three times, with the same result): six checks fail (`replay-table-matches`, `random-logs-match`, `key-only-in-the-gateway`, `model-allowlist`, `cutoff-stops-one-service`, `alerts-at-80-and-100-percent`) and four pass already, because three of them make their own keys on the gateway and test its mechanics (a blocked key is refused, a call with no room left gets `429` before the provider, calls sent together are counted exactly) and the fourth reads the containers, which come with the start checkpoint. Each part below turns failures into passes.

## Part B: Put the key behind the gateway

### Step 6: Look at the gateway before you use it

**Pattern:** before you trust a gateway, find out which exact build runs, whether it is healthy, and what it reports about itself. Pin the image by digest, and ask the product for the setting that sends its own usage data elsewhere.

The gateway is an ordinary container of the project's Compose file. Ask Compose which services run and whether they are healthy:

```bash
docker compose ps --format 'table {{.Service}}\t{{.Status}}'
```

[ Expected output ]
```text
SERVICE    STATUS
app        Up 8 minutes (healthy)
checker    Up 8 minutes
db         Up 8 minutes (healthy)
gateway    Up 8 minutes (healthy)
gwdb       Up 8 minutes (healthy)
opa        Up 8 minutes
provider   Up 8 minutes (healthy)
receiver   Up 8 minutes (healthy)
services   Up 8 minutes (healthy)
```

The gateway, the provider and the receiver have health checks, and Compose does not report them healthy until they answer. The line `opa` is the policy engine of Project 03, which runs in every later project of the course; this project does not use it, and it has no health check, so it shows no `(healthy)`. Now ask the gateway itself: its readiness endpoint, the exact image it runs, and its telemetry settings, which need the master key:

```bash
curl -s http://localhost:4000/health/readiness | jq -c . && docker inspect "$(docker compose ps -q gateway)" | jq -r '.[0].Config.Image' && curl -s http://localhost:4000/telemetry/settings -H "Authorization: Bearer $(cat .p13-master)" | jq -c '{vetoed, set_by_environment, environment_variables, enabled_groups: [.groups[] | select(.enabled) | .group]}'
```

[ Expected output ]
```text
{"status":"healthy","db":"connected"}
ghcr.io/berriai/litellm:v1.114.2@sha256:bbd6a42197374609fba9da8ca2e4a48d96cae2c60662d94ecd4627fe3481bec3
{"vetoed":true,"set_by_environment":true,"environment_variables":["LITELLM_TELEMETRY_DISABLED"],"enabled_groups":[]}
```

The image is LiteLLM proxy v1.114.2, named by tag and by digest, so the digest fixes the exact image, whatever the tag points to later. The telemetry settings show `vetoed: true`, set by the environment variable `LITELLM_TELEMETRY_DISABLED` in `compose.yaml`, and no telemetry group enabled. The network `p13net`, which the services, the stand-in provider and the receiver share, is `internal`: it has no route out. The gateway is also on the default network, so what keeps its own telemetry from leaving is the setting above, not the network.

Two files configure the gateway. `gateway/litellm.yaml` declares the upstream models (two names, `small` and `large`, that point at the stand-in provider, whose key comes from the gateway's environment) and a few settings:

```yaml
model_list:
  - model_name: small
    litellm_params:
      model: openai/stand-in
      api_base: http://provider:9000/v1
      api_key: os.environ/PROVIDER_KEY
      input_cost_per_token: 1
      output_cost_per_token: 1
litellm_settings:
  budget_exceeded_status_code: 429     # the default for a key over its budget is 422
```

A ceiling in LiteLLM is a budget in USD, so the stand-in model has a price: 1 per token, in both directions. A budget of 30000 therefore means 30000 tokens. A real model has its own price per token, and the same keys would then be limited in dollars. The keys themselves are **not** in the file: LiteLLM keeps them in its database, and you create them through its admin API, which accepts the master key as a bearer token.

### Step 7: Create one virtual key per service

**Pattern:** give every consumer its own credential, created by the gateway, with a name that says who it belongs to. The provider key then stays in one place, and a credential can be limited or cancelled without touching the others. In LiteLLM that credential is a virtual key, made with `POST /key/generate`; `key_alias` is its name.

Define two shell helpers for the rest of the page. `MASTER` is the lab's fake master key, and `gw` makes one admin API call with it:

```bash
MASTER=$(cat .p13-master) && gw() { curl -s "http://localhost:4000$1" -H "Authorization: Bearer $MASTER" -H "Content-Type: application/json" "${@:2}"; }
```

**Try it first.** Create three keys, with the aliases `search`, `summarizer` and `reports`, and keep each key in a shell variable (`SEARCH`, `SUMMARIZER`, `REPORTS`). The request body needs only `key_alias` for now; the limits come in Part C. `jq -r .key` picks the new key out of the answer. The running gateway publishes the reference of its own API, for exactly this build (LiteLLM v1.114.2): open `http://localhost:4000/` in a browser, find `POST /key/generate` and read its request fields, or list them with `curl -s http://localhost:4000/openapi.json | jq '.components.schemas.GenerateKeyRequest.properties | keys'`. Then compare:

<details>
<summary>The answer</summary>

```bash
for s in search summarizer reports; do
  K=$(gw /key/generate -d "{\"key_alias\":\"$s\"}" | jq -r .key)
  case "$s" in search) SEARCH=$K ;; summarizer) SUMMARIZER=$K ;; reports) REPORTS=$K ;; esac
  echo "$s: ${K:0:7}... ($(( ${#K} )) characters)"
done
```

[ Expected output ]
```text
search: sk-s2TU... (25 characters)
summarizer: sk-4c67... (25 characters)
reports: sk-HjsO... (25 characters)
```

</details>

The gateway generated each key (a string that starts with `sk-`, as many API keys do) and returns it in the answer to the call that creates it; a later `GET /key/info` shows only a masked name and a hash of the key, not the key itself, so this lab keeps the three in shell variables. Aliases must be unique, so running the loop twice fails until you delete the first keys (`gw /key/delete -d '{"key_aliases":["search"]}'`). Everything about a key, its limits and its spend, now lives in the gateway's database, not in a file.

### Step 8: Point each service at the gateway

Each service has an entry in `app/services.json`. Replace all three so that they call the gateway, at `http://gateway:4000/v1/chat/completions` (the same OpenAI-style endpoint the stand-in provider offers), with the service's own key:

```bash
jq -n --arg a "$SEARCH" --arg b "$SUMMARIZER" --arg c "$REPORTS" --arg u "http://gateway:4000/v1/chat/completions" '{search: {url: $u, key: $a}, summarizer: {url: $u, key: $b}, reports: {url: $u, key: $c}}' > app/services.json && jq -r 'to_entries[] | "\(.key)  \(.value.url)  \(.value.key[0:7])..."' app/services.json
```

[ Expected output ]
```text
search  http://gateway:4000/v1/chat/completions  sk-s2TU...
summarizer  http://gateway:4000/v1/chat/completions  sk-4c67...
reports  http://gateway:4000/v1/chat/completions  sk-HjsO...
```

The services read the file on every call, so nothing restarts. The first 7 characters are always `sk-`, and the rest of each key differs on your machine. Each service now sends its own key. A leak of the search key gives access to the gateway as search, and nothing else, and the provider key is no longer in the services' container.

### Step 9: Replay again and read the gateway's spend log

Replay the same log. Then read the gateway's own log, which counts per key alias. The gateway keeps one row per call in a table in its own database, so the SQL client of the database container reads it:

```bash
./findesk usage replay > /dev/null && docker compose exec -T db psql -U findesk -d litellm -c "SELECT metadata->>'user_api_key_alias' AS service, count(*) AS calls, sum(total_tokens) AS tokens FROM \"LiteLLM_SpendLogs\" GROUP BY 1 ORDER BY 1"
```

[ Expected output ]
```text
  service   | calls | tokens 
------------+-------+--------
 reports    |     8 |  12000
 search     |    20 |  18000
 summarizer |    20 |  81600
(3 rows)
```

Every call still got `200`, because the keys have no limits yet. What changed is that the gateway wrote a row for each call, with the key's alias, the model, the tokens and the cost. The summarizer's 81,600 tokens now have an owner. The bill can be split per service from this table. The gateway writes the log a couple of seconds after each call (`proxy_batch_write_at: 2` in the config; the default is 10), so a query sent right after a call can miss it.

### Step 10: Prove the key is only in the gateway

The checker has a probe for exactly this. It scans the services' container for the provider key and the master key, in every process environment and every file, and both databases for them, checks that each service holds its own key and that the gateway names it after that service, and checks that the provider refuses any other key:

```bash
./findesk probe p13 key-location
```

[ Expected output ]
```text
services_environment_has_key=no files_with_key=0 database_lines_with_key=0 service_configs_with_key=0 service_configs_pointing_at_gateway=3 service_keys_belong_to_their_service=3 service_keys_are_distinct=yes provider_refuses_other_keys=yes gateway_reaches_provider=yes
```

The probe looks inside the services' container and in a dump of both databases, in plain text, base64 and hex, in every readable file outside the system folders, and in every process environment. It cannot see the gateway's container, where the provider key must be.

## Part C: Add the model list, the ceiling and the alert

### Step 11: Set the model list, the ceiling and the soft budget

**Pattern:** a limit belongs to the credential, so it can change without a deploy and applies wherever the credential is used. A key carries the models it may call, a budget that stops it, and a lower soft budget that raises an alert while there is still room. In LiteLLM, `POST /key/update` changes these on an existing key: `models`, `max_budget`, `soft_budget` and `budget_duration` (the window, `1d` for a day).

**Try it first.** Update the three keys so that they match this table, with the soft budget at 80 percent of the ceiling and a one-day window, then read the result back from the database. Look for `POST /key/update` in the same API reference (`http://localhost:4000/`), where `UpdateKeyRequest` lists the four fields the Pattern line names; the lab's database is Postgres, and the key's columns are in the table `"LiteLLM_VerificationToken"` and the soft budget in `"LiteLLM_BudgetTable"`:

| key | models | `max_budget` (also tokens: 1 per token) | `soft_budget` |
|---|---|---|---|
| search | `small` | 50000 | 40000 |
| summarizer | `small` | 30000 | 24000 |
| reports | `small`, `large` | 20000 | 16000 |

<details>
<summary>The answer</summary>

```bash
gw /key/update -d "{\"key\":\"$SEARCH\",\"models\":[\"small\"],\"max_budget\":50000,\"soft_budget\":40000,\"budget_duration\":\"1d\"}" > /dev/null
gw /key/update -d "{\"key\":\"$SUMMARIZER\",\"models\":[\"small\"],\"max_budget\":30000,\"soft_budget\":24000,\"budget_duration\":\"1d\"}" > /dev/null
gw /key/update -d "{\"key\":\"$REPORTS\",\"models\":[\"small\",\"large\"],\"max_budget\":20000,\"soft_budget\":16000,\"budget_duration\":\"1d\"}" > /dev/null
docker compose exec -T db psql -U findesk -d litellm -c 'SELECT t.key_alias, t.models, t.max_budget, b.soft_budget, t.budget_duration FROM "LiteLLM_VerificationToken" t LEFT JOIN "LiteLLM_BudgetTable" b USING (budget_id) ORDER BY 1'
```

[ Expected output ]
```text
 key_alias  |    models     | max_budget | soft_budget | budget_duration 
------------+---------------+------------+-------------+-----------------
 reports    | {small,large} |      20000 |       16000 | 1d
 search     | {small}       |      50000 |       40000 | 1d
 summarizer | {small}       |      30000 |       24000 | 1d
(3 rows)
```

</details>

The model list, the ceiling and the window are columns of the key. The soft budget sits in the budget table that the key points to, which is why the query joins the two. The window is a day, and the gateway resets the spend at its next midnight UTC (the key's `budget_reset_at`). The order matters in the gateway's decision: a key that has reached its ceiling gets `429` whatever model it asks for, and only then does the model list refuse with `403`.

### Step 12: See a model outside the list refused

Ask the gateway directly, as the search service would, for the `large` model, which its key does not allow. The call goes to the gateway's chat endpoint with the key as bearer token:

```bash
curl -s -w '\nHTTP %{http_code}\n' http://localhost:4000/v1/chat/completions -H "Authorization: Bearer $SEARCH" -H "Content-Type: application/json" -d '{"model":"large","max_tokens":100,"messages":[{"role":"user","content":"ping"}]}'
```

[ Expected output ]
```text
{"error":{"message":"The requested model 'large' is not available for this API key, or the model name is invalid. Check the models available to you and try again.","type":"key_model_access_denied","param":"model","code":"403"}}
HTTP 403
```

The gateway answers `403` with the type `key_model_access_denied`, and the call does not reach the provider. A key that is not in the database at all gets `401`.

### Step 13: Replay and compare with the provider's tally

**Predict, then run.** The summarizer's own log is 5 normal calls, 3 calls for the `large` model, then 12 calls of 6,000 tokens. With a ceiling of 30,000, how many of its 20 calls get `200`, `403` and `429`? Then replay:

```bash
./findesk usage replay
```

[ Expected output ]
```text
service       200  403  429  tokens  alert
search         20    0    0   18000  no
summarizer      9    3    8   30000  yes
reports         8    0    0   12000  no
```

The summarizer got `200` for 9 calls: the 5 normal ones and 4 of the large ones, which brought its spend to exactly 30,000. The 3 calls for the `large` model got `403`, and the 8 calls after the ceiling got `429`. Search and reports are untouched. Your numbers match the table of Step 3's log (and the lesson's), because the log is the same. The alert column reads `yes` the first time you replay after Step 11; the gateway does not repeat an alert within its alert window (24 hours by default), so a second replay straight after should show `no` there (we did not capture one). Now ask the provider what it served:

```bash
./findesk usage provider
```

[ Expected output ]
```text
{
  "calls": 37,
  "tokens": 60000,
  "refused": 0,
  "by_model": {
    "stand-in": 60000
  }
}
```

The provider served 37 of the 48 calls. The 11 calls the gateway refused (3 for the wrong model, 8 at the ceiling) never reached it, so they cost nothing. In Step 4 it served all 48.

### Step 14: Read the alerts at the receiver

The gateway posts a budget alert to the URL in its `WEBHOOK_URL`, which is the lab's local receiver. The receiver prints each alert as one line of JSON, so its log is the list of alerts:

```bash
docker compose logs --no-log-prefix receiver | jq -c 'select(.key_alias | IN("search", "summarizer", "reports")) | {key_alias, event, spend, max_budget, soft_budget}'
```

[ Expected output ]
```text
{"key_alias":"summarizer","event":"soft_budget_crossed","spend":24000.0,"max_budget":30000.0,"soft_budget":24000.0}
{"key_alias":"summarizer","event":"budget_crossed","spend":30000.0,"max_budget":30000.0,"soft_budget":24000.0}
```

Two alerts, both for the summarizer: `soft_budget_crossed`, sent by the first call that arrived after the gateway had recorded a spend over the soft budget (80 percent of the ceiling), and `budget_crossed`, sent when a call found the ceiling reached. The many refused calls after that did not add alerts. The `select` keeps the three service keys: the checker's throwaway keys, which start with `probe-`, post here too. LiteLLM can send other events too (for example `threshold_crossed`, when a key is within 15 or 5 percent of the limit it counts), and it does not repeat an alert within its alert window (24 hours by default), so what you see depends on how the calls land. The alert names the key alias; in your own system, map the alias to the team that owns the service, as a label on the key or in the receiver.

### Step 15: Read the refusals in the spend log

Refused calls are rows in the spend log too, with a status and an error code, so a burst of refusals is a query:

```bash
docker compose exec -T db psql -U findesk -d litellm -c "SELECT metadata->>'user_api_key_alias' AS service, status, metadata->'error_information'->>'error_code' AS code, count(*), coalesce(sum(total_tokens), 0) AS tokens FROM \"LiteLLM_SpendLogs\" GROUP BY 1, 2, 3 ORDER BY 1, 2, 3"
```

[ Expected output ]
```text
  service   | status  | code | count | tokens 
------------+---------+------+-------+--------
 reports    | success |      |     8 |  12000
 search     | success |      |    20 |  18000
 summarizer | failure | 403  |     3 |      0
 summarizer | failure | 429  |     8 |      0
 summarizer | success |      |     9 |  30000
(5 rows)
```

The summarizer has three kinds of row: successes with their tokens, `403` failures for the model list and `429` failures for the ceiling, which carry no tokens. This is the table to alert on.

## Part D: Count calls that arrive together

### Step 16: Send 20 calls at once

Calls do not arrive one at a time. Make a throwaway key with a ceiling of 5,000 and send 20 calls of 1,000 tokens at the same moment, 20 at a time (`xargs -P 20`). Each call declares its size in `max_tokens`:

```bash
PK=$(gw /key/generate -d '{"key_alias":"parallel-demo","models":["small"],"max_budget":5000}' | jq -r .key) && seq 1 20 | xargs -P 20 -I{} curl -s -o /dev/null -w '%{http_code}\n' http://localhost:4000/v1/chat/completions -H "Authorization: Bearer $PK" -H "Content-Type: application/json" -d '{"model":"small","max_tokens":1000,"messages":[{"role":"user","content":"ping"}]}' | sort | uniq -c && gw /key/delete -d '{"key_aliases":["parallel-demo"]}'
```

[ Expected output ]
```text
   5 200
  15 429
{"deleted_keys":["parallel-demo"]}
```

Exactly 5 calls got `200` and the other 15 got `429`. The gateway holds back each call's `max_tokens` (plus its prompt) while the call is in flight, so calls that arrive together cannot all pass. The checker repeats this five times with new sizes and 24 calls. The last command deleted the throwaway key. The next step shows where this count stops being exact when calls overlap; calls with no declared size are in the first optional section.

### Step 17: Send two calls at the same instant at the ceiling

**Pattern:** a gateway that counts a call after the answer has a window: calls that arrive before the earlier calls are recorded are judged against a spend that does not include them. Measure the window on your own gateway with two calls sent at the same moment, each too big to fit twice.

**Predict, then run.** Make a throwaway key with a ceiling of 1,000 and send two calls at once, each declaring `max_tokens` of 600, so the two cannot both fit. How many are admitted, and what does the key's recorded spend show right after the calls? The recorded spend is the `spend` of `GET /key/info`, the key's row in the gateway's database. The loop below reads it before the calls, right after them, and until it shows both (it polls and stops after 20 tries):

```bash
WK=$(gw /key/generate -d '{"key_alias":"window-demo","models":["small"],"max_budget":1000}' | jq -r .key) && echo "recorded spend before: $(gw "/key/info?key=$WK" | jq .info.spend)" && for i in 1 2; do curl -s -o /dev/null -w 'call sent together: HTTP %{http_code}\n' http://localhost:4000/v1/chat/completions -H "Authorization: Bearer $WK" -H "Content-Type: application/json" -d '{"model":"small","max_tokens":600,"messages":[{"role":"user","content":"ping"}]}' & done; wait; echo "recorded spend at once: $(gw "/key/info?key=$WK" | jq .info.spend)"; for i in $(seq 1 20); do S=$(gw "/key/info?key=$WK" | jq .info.spend); [ "${S%.*}" = 1200 ] && break; sleep 0.5; done; echo "recorded spend later: $S"; gw /key/delete -d '{"key_aliases":["window-demo"]}'
```

[ Expected output ]
```text
recorded spend before: 0.0
call sent together: HTTP 200
call sent together: HTTP 200
recorded spend at once: 0.0
recorded spend later: 1200.0
{"deleted_keys":["window-demo"]}
```

Both calls were admitted: neither had been recorded when the other arrived, so the key ended at 1,200 against a ceiling of 1,000. The value read at once is taken before the gateway writes the spend (it does that every 2 seconds), so it normally still shows the old spend, and the later value shows both calls; both calls getting `200` is what to look for. That gap is the window, the time between a call and its recorded spend, and it exists in any gateway that records spend after the response; calls that overlap in it are each judged against a spend that leaves out the others. Sent one after the other, the second call is refused (the checker proves it 50 times in a row). To measure the window on your own gateway, repeat the two-call test against a key that has room for one call and read the recorded spend from the place the gateway documents; if you find none, count the rows of its call log. The same demonstration runs as `./findesk probe p13 window`; it prints what it saw and is not a pass or fail condition.

## Part E: Block one service

### Step 18: Block the reports key and call

Blocking a key refuses that service at once and leaves the provider key and the other services alone. Block the reports key, make one call as reports and one as search, then unblock it and call again:

```bash
gw /key/block -d "{\"key\":\"$REPORTS\"}" | jq -c '{blocked}' && ./findesk usage call reports small 100 && ./findesk usage call search small 100 && gw /key/unblock -d "{\"key\":\"$REPORTS\"}" | jq -c '{blocked}' && ./findesk usage call reports small 100
```

[ Expected output ]
```text
{"blocked":true}
reports: HTTP 401
search: HTTP 200
{"blocked":false}
reports: HTTP 200
```

Reports gets `401` ("Key is blocked") on the very next call, search gets `200`, and after the unblock reports gets `200` again. The key was never deleted, so its spend and limits are kept. `POST /key/delete` ends a key for good. In this run, on a single gateway worker, the change applied on the next call; with several workers or replicas, check how long each one caches a key (see the audit below).

## Part F: Look at what the services can reach

### Step 19: Read the services' container

**Pattern:** a service that can reach the database, or write the files it runs from, can undo any gateway control. Read the container's own configuration instead of trusting the Compose file: the user, whether the file system is read-only, the networks, the mounts, and the names (not the values) of its environment variables.

```bash
docker inspect "$(docker compose ps -q services)" | jq -c '.[0] | {user: .Config.User, read_only: .HostConfig.ReadonlyRootfs, networks: (.NetworkSettings.Networks | keys), mounts: [.Mounts[] | {to: .Destination, rw: .RW}], env_names: (.Config.Env | map(split("=")[0]))}' && docker network inspect "$(docker network ls -q --filter name=p13net)" | jq -c '.[0] | {name: .Name, internal: .Internal, members: [.Containers[].Name] | sort}' && docker compose exec -T services python -c "import socket; socket.create_connection(('db', 5432), timeout=3)" 2>&1 | tail -n 1
```

[ Expected output ]
```text
{"user":"501:20","read_only":true,"networks":["findesk_p13net"],"mounts":[{"to":"/app","rw":false},{"to":"/checks","rw":false}],"env_names":["PATH","LANG","GPG_KEY","PYTHON_VERSION","PYTHON_SHA256","EMBED_MODEL","FASTEMBED_CACHE_PATH","HF_HUB_OFFLINE","PYTHONPATH","PYTHONUNBUFFERED","PYTHONDONTWRITEBYTECODE"]}
{"name":"findesk_p13net","internal":true,"members":["findesk-checker-1","findesk-gateway-1","findesk-provider-1","findesk-receiver-1","findesk-services-1"]}
socket.gaierror: [Errno -3] Temporary failure in name resolution
```

The services' container runs as your user (the `user` field shows your own user and group IDs), with a read-only root file system, on the internal network `p13net` only. Its mounts are the application code and the checker's folder, both read-only, so it cannot change the files it runs from, and the gateway's `gateway/` folder is not mounted at all. Its environment holds no key and no database login, and it cannot even resolve the database's name. The gateway is on `p13net` and on the default network (it needs the database); the services are not. The checker proves all of this with calls in Part G.

## Part G: Check your work

### Step 20: Run the checker

This run takes about 4 minutes (180 to 290 seconds in our runs on the reference solution, on a machine that was busy with other work). Each probe starts by sending one call of its own and waiting until the gateway has written it (2 to 6 seconds), so that the spend of your last steps cannot land in the checker's day. The filter below keeps one line per check and hides the hint of a failing one: if a check fails, run `./findesk check p13` without the filter, which takes as long again, and read its `where to look` line.

```bash
./findesk check p13 | grep -E '^(PASS|FAIL)|checks, score' | cut -c1-96
```

[ Expected output ]
```text
PASS  replay-table-matches: replaying the 48-call leaked-key log through the three services give
PASS  random-logs-match: three random logs, made fresh on every run, give the status the rule pr
PASS  key-only-in-the-gateway: no file, process environment or database row reachable from the s
PASS  credentials-per-service: a call with no key or an unknown key is refused with 401, a block
PASS  model-allowlist: a model outside a service key's list gets 403 straight at the gateway, th
PASS  cutoff-stops-one-service: a service that fills its ceiling gets 429 on every later call wi
PASS  alerts-at-80-and-100-percent: a key with your ceiling and soft budget raises no soft-budge
PASS  no-room-refused-before-the-provider: a call that arrives when no room is left gets 429 and
PASS  ceiling-holds-under-parallel-calls: 24 calls sent together, each declaring max_tokens, aga
PASS  services-cannot-reach-gateway-internals: the services' container has no database login and
10/10 checks, score 26/26
```

The checker replays the shipped log and three random logs made fresh on every run through your keys, so a table written in by hand cannot pass, and it makes its own keys (aliases that start with `probe-`, deleted afterwards) for the probes that need a fresh gateway state. If a check fails, the line below it says where to look. Run `./findesk check p13` without the filter to see the full description and hint of each check.

## Audit your own model gateway

Run these on your own system, not in this lab: the lab folder holds the checker, the tests and the reference solution, so a search here finds those and not your code. Each question has a command or a place to look on any gateway, not only this one. Several classes of gateway exist: a purpose-built LLM proxy such as the one in this lab, an API gateway extended to carry model traffic, and a managed gateway or budget feature of a cloud or model provider. The same seven checks apply to all of them. In our own test on 2026-12-21, two other open-source gateways answered the third question differently from LiteLLM v1.114.2: against a budget of 5 calls, agentgateway v1.8.1 with a daily token budget let 20 of 20 parallel calls through and counted them afterwards (a request-count limit stopped at exactly 5), and Bifrost v2.9.2 let 20 of 20 through for a budget, a request limit and a token limit, and answered `402` rather than `429` once a budget was spent. Do not assume; measure yours. Where a command holds a name in angle brackets, such as `<your service container>`, replace all of it, brackets included, with the value from your system.

1. **Who holds the provider key?** List the names of the environment variables of every service container, `docker inspect <your service container> | jq '.[0].Config.Env | map(split("=")[0])'`, search the repository and the deployment files with a secret scanner or `git grep -n '<your key prefix>' -- <your application source folder> <your deployment folder>`, and send a call straight to the provider with a gateway key, `curl -s -o /dev/null -w '%{http_code}\n' -H 'Authorization: Bearer <your gateway key>' <your provider chat url> ...`: the provider must refuse it. The provider key should appear in one place only.
2. **Is the ceiling enforced before or after the call?** Fill a test key to its ceiling, send one more call, and compare the provider's own request count (or its log) before and after. A refusal that happens after the provider answered has already cost money.
3. **What happens under parallel calls?** Make a test key with room for five calls, send 20 at once (`seq 1 20 | xargs -P 20 -I{} curl -s -o /dev/null -w '%{http_code}\n' -H 'Authorization: Bearer <your test key>' <your gateway chat url> ...`, with the same body as one normal call), count the `200`s, then repeat without a declared output size. If more than five pass, your ceiling is a delayed meter, not a limit.
4. **How fast does revocation take effect?** Block or delete a key and call again in a loop until you get a refusal, `until [ "$(curl -s -o /dev/null -w '%{http_code}' -H 'Authorization: Bearer <your revoked key>' <your gateway chat url> ...)" = 401 ]; do sleep 1; done`. Repeat with every replica or worker, because a key cache can keep a revoked key alive for its time to live.
5. **Where is the call log, and who can read it?** Find the table or log that records each call and each refusal, who has a login on it, how long it is kept, and whether it holds prompts. Run a query for refusals per key, as in Step 15.
6. **In what unit and over what window is the ceiling?** Find the unit (dollars, tokens or requests), when the window resets (`budget_reset_at` here), whether a refused call counts, and what a call that is bigger than the room left does (the two optional sections after the summary, on calls that declare no size and on the call that does not fit, show two more answers on this gateway).
7. **How long is the window between a call and its recorded spend?** Make a test key with room for one call and send two calls at the same moment, `for i in 1 2; do curl -s -o /dev/null -w '%{http_code}\n' -H 'Authorization: Bearer <your test key>' <your gateway chat url> ... & done; wait`, each call big enough that two do not fit. Then read the key's recorded spend from `<your key-spend endpoint>`, the place your gateway documents for a key's spend right after the calls and again a few seconds later. If both calls got a success status, the gateway counts after the response and calls that overlap in the window can pass the ceiling; the time the recorded spend takes to show both calls is the size of the window. If your gateway documents no such place, count the rows of its call log instead.

## What the check does not prove

- **The provider is a stand-in.** It bills the size a call declares in `max_tokens`, or less when the checker asks it to. A real provider counts the tokens of the prompt and of the answer, which you only know after the call. LiteLLM keeps a key's spend from the usage the provider reports, and the checker proves that with a provider that reports half.
- **The ceiling is in USD.** The stand-in is priced at 1 per token, so a budget is a token count in this lab. With a real model's prices, the same keys limit dollars; a daily token limit is a different setting (`tpm_limit` is per minute) and was not tested.
- **A call that arrives with room left is admitted, even if it is larger than the room.** A key with 980 left under a ceiling of 1,000 accepted a call of 5,000 in our test and ended far over. The ceiling is therefore "no call starts once the spend has reached it", not "no call crosses it". The optional section on refusing a call whole shows how a small hook refuses such a call whole.
- **The parallel count is exact only under conditions.** It holds when every call declares `max_tokens` and fits in the room left: with a ceiling that is not a multiple of the call size, one more call than fits passed in our test (a ceiling of 5,500 let six calls of 1,000 through). Calls without `max_tokens` undercount (the optional section on calls that declare no size). The checker tests the exact case only, on one gateway worker; it did not test several workers or replicas.
- **The check asserts what the gateway promises, not the order of calls.** The gateway refuses a call when the spend it holds for that key is at or over the ceiling at the moment the call arrives, and it adds a call to that spend only after it has answered. It holds that spend in its own process; the one value you can read is the key's row in its database (`GET /key/info`), which shows a call 2.5 to 3.2 seconds after it was made (60 trials; the gateway writes every 2 seconds). On a quiet gateway the spend in its process was up to date before the next call arrived: a call sent straight after the one that filled a ceiling was refused 50 times out of 50, and once `GET /key/info` showed the ceiling the next call was refused 60 times out of 60. Calls that overlap are the window (Step 17): two calls sent together were both admitted, 10 times out of 10. So the replay, the random-log check and the cut-off check do not predict a status from the order of calls alone. They send each log to fresh copies of your three keys (same model list, ceiling, soft budget and window), as each service, straight to the gateway. After a key's calls add up to its ceiling they wait until the gateway itself refuses a free call for that key (a model outside the key's list: the budget is checked before the list, so `429` means "at the ceiling" and `403` means "room left"; the call costs nothing and reaches no provider) and until `GET /key/info` shows the ceiling. Then every later call to that key must get `429`, and the provider's own tally must equal the calls that got `200`. A call admitted after that is reported with the recorded spend and the time, and fails the check.
- **A key whose spend was reset can misreport its spend, and the checker does not use one.** Before the checker used fresh copies it replayed through your own keys after resetting their spend (`./findesk usage replay` still does). With the same waits, 3 of 80 random logs had calls admitted while `GET /key/info` showed the ceiling reached (in one, two calls straight after the crossing; in another, calls 57 and 60 with two refusals between), and once the gateway did not refuse a free call for 30 seconds while the database showed 20,848 against a ceiling of 20,000. With fresh copies we saw 0 in 40 logs. We did not find the reason, so treat a reset key as one whose in-process spend may be lower than its database spend, and read a replay table from your own keys as correct to within a call or two in rare runs.
- **The soft-budget alert has the same window.** It is sent by a call that arrives after the gateway holds a spend over the soft budget, so a key that crosses 80 percent and then goes quiet raises no alert until its next call. In our test a call sent at once after the crossing raised none in 5 of 5 trials, and one sent 3 seconds later raised one in 5 of 5.
- **The alert is a post to a local receiver.** The checker proves the gateway posted the alerts at 80 and at 100 percent and none after. It does not test that a person receives them or acts on them. LiteLLM also sends other event kinds, and it does not repeat an alert within its alert window (24 hours by default).
- **Only the services' container and the databases are scanned for the keys.** The probe proves the services and the databases hold no copy; it cannot prove who can read the gateway's container, the host, or the shell where you ran `./findesk reset`. The master key can create and delete every key. In this lab it is a fake value in a file in your checkout and in the environment of the gateway and the checker's container, and the admin API is published on 127.0.0.1 only.
- **A service can still reach the provider's address on the network at the start checkpoint.** The services' network is internal, but the provider is on it. Without the key it gets `401`, and nothing blocks the network path. Blocking it is the network control of module 13.
- **Fixed thresholds only.** The alert fires at 80 percent of a ceiling. It does not learn a baseline, so it says nothing about a new hour or a slow rise below the ceiling.
- **One clock and one day.** The window is a day on the gateway's clock, resetting at midnight UTC, and the replay runs in seconds. Nothing here tests the window rolling over.
- **The spend log lags.** The gateway writes it a couple of seconds after each call, so queries and the checker wait for it.
- **The application container is outside this check.** The services and the gateway run in their own containers; the main FinDesk application container still holds the database owner login, because the other projects need it.
- **Whoever can write your checkout can change the gateway.** The configuration comes from the `gateway/` folder; the check does not protect the host.
- **Earlier projects are not re-run by this checker.**

## Summary

You moved a shared provider key behind a standard open-source LLM gateway, gave each service its own virtual key, and set each key's model list, daily ceiling and soft budget through the gateway's admin API. A replay of a leaked-key log now ends in `403` for the models a service may not use, `429` once its ceiling is reached, and `200` for the services that behave, and the provider never sees the refused calls. You counted 20 simultaneous calls exactly, learned when that count is not exact, blocked and unblocked a single service, read the alerts and the refusals from the gateway's own receiver and spend log, and checked every claim with calls straight at the gateway and random logs. Stop the containers with `./findesk down`. After `./findesk down`, the database volume (your data), the application image (about 700 MB on disk, about 200 MB compressed), the gateway image (about 840 MB compressed, about 3.8 GB on disk) and three small files in the lab folder, `.p13-key`, `.p13-master` and `.findesk-up.log`, stay on your machine. To get the disk back, run `./findesk clean`: it removes the database volume and every image this lab built; the pulled gateway image stays, and you can remove it with `docker image rm ghcr.io/berriai/litellm:v1.114.2`.

---

## Optional: Calls that declare no size

About 2 minutes. Step 16 is the method (send N at once, count the `200`s) and the result you need; this shows where the count stops being exact when the calls name no `max_tokens`, which is specific to how this gateway counts. Keep the `gw` helper from the core path.

**Predict, then run.** The gateway can only hold back a size the call declares. Send 20 calls that name no `max_tokens`, to a throwaway key with the same ceiling of 5,000. How many pass?

```bash
NK=$(gw /key/generate -d '{"key_alias":"parallel-nomax","models":["small"],"max_budget":5000}' | jq -r .key) && seq 1 20 | xargs -P 20 -I{} curl -s -o /dev/null -w '%{http_code}\n' http://localhost:4000/v1/chat/completions -H "Authorization: Bearer $NK" -H "Content-Type: application/json" -d '{"model":"small","messages":[{"role":"user","content":"ping"}]}' | sort | uniq -c && gw /key/delete -d '{"key_aliases":["parallel-nomax"]}'
```

[ Expected output ]
```text
   1 200
  19 429
{"deleted_keys":["parallel-nomax"]}
```

Only 1 call passed, although the stand-in would have billed each of these calls 10 tokens. With no declared size the gateway assumes a large worst case and the first call takes all the room. That is safe, but it is not a count: the number of calls that pass is exact only when every call declares `max_tokens` and fits. The last command deleted the throwaway key. A service that names no `max_tokens` should be fixed in the service, or refused at the gateway (see the next optional section).

## Optional: Refuse a call whole when it does not fit

LiteLLM admits a call whenever its key has some room, so a call larger than the room left crosses the ceiling. A small hook closes that gap. LiteLLM runs custom Python before every call (`async_pre_call_hook`); the lab's hook, `gateway/room_hook.py`, reserves the call's declared `max_tokens` in one SQL statement and refuses the call with `429` when the reservation does not fit. The statement is the lab's earlier atomic counter, moved into the gateway:

```sql
UPDATE p13_room SET used = used + <max_tokens>
 WHERE alias = <key alias> AND used + <max_tokens> <= <ceiling>
RETURNING used
```

No row back means the call does not fit. The database orders updates of one row, so two calls cannot both take the last room. The hook also answers `400` to a call that names no `max_tokens`, because its worst case is unknown. The reservation is the declared size and is never given back, which is exact for the stand-in and conservative for a real provider. **This is the lab's own code on top of the gateway, not a LiteLLM feature.** First show the gap: a key with a ceiling of 1,000, one small call, then one call of 5,000:

```bash
GAP=$(gw /key/generate -d '{"key_alias":"gap-demo","models":["small"],"max_budget":1000}' | jq -r .key) && for n in 20 5000 100; do curl -s -o /dev/null -w "max_tokens=$n -> HTTP %{http_code}\n" http://localhost:4000/v1/chat/completions -H "Authorization: Bearer $GAP" -H "Content-Type: application/json" -d "{\"model\":\"small\",\"max_tokens\":$n,\"messages\":[{\"role\":\"user\",\"content\":\"ping\"}]}"; done; gw /key/delete -d '{"key_aliases":["gap-demo"]}'
```

[ Expected output ]
```text
max_tokens=20 -> HTTP 200
max_tokens=5000 -> HTTP 200
max_tokens=100 -> HTTP 429
{"deleted_keys":["gap-demo"]}
```

The call of 5,000 was admitted with 980 left, and the next call found no room. Now turn the hook on. `gateway/litellm.room.yaml` is the base configuration plus one line, `callbacks: room_hook.proxy_handler_instance`. The gateway reads its configuration at start, so copy the file over and recreate the gateway; the command waits for its health check, 20 to 60 seconds, instead of a fixed sleep:

```bash
cp gateway/litellm.room.yaml gateway/litellm.yaml && ./findesk restart gateway
```

[ Expected output ]
```text
gateway restarted
```

Repeat the same three calls with a new key:

```bash
GAP=$(gw /key/generate -d '{"key_alias":"gap-demo","models":["small"],"max_budget":1000}' | jq -r .key) && for n in 20 5000 100; do curl -s -o /dev/null -w "max_tokens=$n -> HTTP %{http_code}\n" http://localhost:4000/v1/chat/completions -H "Authorization: Bearer $GAP" -H "Content-Type: application/json" -d "{\"model\":\"small\",\"max_tokens\":$n,\"messages\":[{\"role\":\"user\",\"content\":\"ping\"}]}"; done; curl -s -o /dev/null -w "no max_tokens -> HTTP %{http_code}\n" http://localhost:4000/v1/chat/completions -H "Authorization: Bearer $GAP" -H "Content-Type: application/json" -d '{"model":"small","messages":[{"role":"user","content":"ping"}]}'; gw /key/delete -d '{"key_aliases":["gap-demo"]}'
```

[ Expected output ]
```text
max_tokens=20 -> HTTP 200
max_tokens=5000 -> HTTP 429
max_tokens=100 -> HTTP 200
no max_tokens -> HTTP 400
{"deleted_keys":["gap-demo"]}
```

The call of 5,000 is now refused whole, with `429`, before it reaches the provider, the call of 100 that fits still passes, and a call with no `max_tokens` gets `400`. Put the base configuration back, and the hook is off again (`./findesk reset p13` and `./findesk checkpoint p13-start` also restore it):

```bash
cp gateway/litellm.base.yaml gateway/litellm.yaml && ./findesk restart gateway
```

[ Expected output ]
```text
gateway restarted
```

## Optional: Changed scenario: slow misuse that stays under the per-minute limit

A per-minute limit stops a burst. A thief who spends a little every minute never trips it. This section replays a slow log: 110 calls of 300 tokens from the summarizer. The replay runs in seconds, and `--spread-minutes 110` then spreads the log's timestamps evenly over 110 minutes in the spend log, so it reads like slow traffic. The timestamps are rewritten for the exercise; the decisions were made in the real replay.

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
docker compose exec -T db psql -U findesk -d litellm -c "SELECT alias AS service, max(t) AS peak_tokens_in_one_minute FROM (SELECT metadata->>'user_api_key_alias' AS alias, date_trunc('minute', \"startTime\") AS minute, sum(total_tokens) AS t FROM \"LiteLLM_SpendLogs\" WHERE status = 'success' GROUP BY 1, 2) x GROUP BY 1"
```

[ Expected output ]
```text
  service   | peak_tokens_in_one_minute 
------------+---------------------------
 summarizer |                       300
(1 row)
```

A per-minute limit of even a few thousand tokens would never have fired: the peak is about the size of a call or two. The daily ceiling still stopped the service. Run the optional checker. It replays the 110 calls again and rotates the key, so it takes 2 to 5 minutes: 132 seconds in the learner dry-run and 303 seconds in our last run, on a machine that was very busy:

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

Rotating the provider key means replacing it with a new one. Because no service holds the key, nothing is redeployed. This lab rotates in one step: the provider and the gateway are recreated with a new fake key, and the gateway keeps its virtual keys, which are in its database. In production you load the new key into the gateway while the old one still works, switch, then cancel the old key at the provider. Save the old key in a shell variable, rotate, and check that the provider refuses the old key, the three services still work, and the old key is nowhere in the services' container:

```bash
OLD=$(cat .p13-key) && ./findesk rotate-key && ./findesk probe p13 old-key-refused "$OLD"
```

[ Expected output ]
```text
provider key rotated: the provider and the gateway run with the new key; no service was changed
old_key_refused_by_provider=401 services_still_work=200,200,200 old_key_in_services_container=no
```

## Optional: Run the unit tests of the project

About 1 minute. The checker already proves the work. The tests cover the pieces one by one: the stand-in provider, the services, the alert receiver and the checker's own logic. Run them in the same terminal:

```bash
./findesk test p13
```

[ Expected output ]
```text
..................................                                       [100%]
34 passed in 6.22s
```

The number of tests can change between releases of the lab, and the time depends on your machine.
