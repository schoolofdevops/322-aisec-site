# Lesson: Model API Misuse Detection and Usage Limits

**Milestone:** Limit model API credentials, alert on unusual usage, and stop runaway consumption with a tested cut-off.


<Slides src="decks/m14-concepts.html" title="M14 — Model API Misuse Detection and Usage Limits" />

Module 13 limited the workload (the running application): it runs with few privileges, has its own identity and can reach only the network paths it needs. This module asks what happens if someone gets the model API key anyway and starts spending with it.

Three terms first.

- A **model API key** is the secret string that proves to a model provider (the company that runs the model) that a request is yours, and that you will pay for it. This lesson also calls it the provider key.
- A **token** here means a model token: a small piece of text that the model reads or writes. Providers count usage, and charge, in tokens. It is not an access token (a login token).
- A **gateway** is an internal service that sits between your applications and the provider and forwards each request.

You will use this when a bill rises with no release to explain it, or when a key may have leaked and you must decide what to turn off.

## What a leaked or shared key costs

Think of one company fuel card that every driver in the fleet carries. The monthly statement arrives as one number. When it is twice the usual, you cannot say which van, which driver or which day. And if one card is lost, you cancel it for everyone.

A model API key shared by every service is that card. The provider sees one customer. Your bill shows one total. Three things go wrong with it.

**A stolen key can spend your money.** Sysdig's threat research team described attackers using cloud credentials stolen from a vulnerable web host to test access to ten AI services and to check logging settings. Sysdig named the pattern LLMjacking: stealing credentials to use someone else's large language model (LLM) services, the kind of AI model behind chat assistants. When the attackers were checking which stolen credentials worked, the post says: "No legitimate LLM queries were actually run during the verification phase." So that report shows attackers checking what a key could reach, not a bill. (Source: Sysdig, 6 May 2024.)

**Your own code can overspend.** An agent (an AI program that calls tools in repeated steps) can get stuck in a loop. A retry can fail to stop. A batch job (a program that runs by itself over a large amount of data) can be pointed at the wrong data. Each one spends like an attacker, with no attacker.

**A shared key hides the spender.** With one key you cannot tell a loop in the search service from misuse in the report service.

OWASP, a security community that publishes lists of common risks, names this in its Top 10 for LLM Applications 2026 as [LLM06:2026 Unbounded Consumption](https://genai.owasp.org/llm2026/llm062026-unbounded-consumption/). Two of its sentences set this module's goal: "Set non-overridable budget ceilings per API key, user, team, and cloud account." and "These must be enforcement mechanisms that halt inference when exceeded, rather than alerting thresholds that fast-accumulating workloads can outpace."

A **ceiling** is a hard limit, such as a number of tokens per day, after which calls are refused. Inference means the model answering a request, so the second sentence says: stop the calls. A control that only tells you about the spending is not a limit.

```mermaid
flowchart LR
  S1[Search service] -->|same provider key| P[Model provider]
  S2[Summary service] -->|same provider key| P
  S3[Report service] -->|same provider key| P
  P --> B[One bill, no owner per line]
```

## Put the key behind a gateway

Think of the reception desk of an office building. Visitors never get the master key. They show who they are, the desk checks whether they may go to that floor, and it writes the visit in a log.

A gateway is that desk. The applications never hold the provider key. Each one holds only its own **service credential**, a key it uses to call the gateway, and the gateway holds the provider key. For every call the gateway does four things:

1. Identify the service from its credential.
2. Check that the service may use the model it asked for (the **model allowlist**, the list of models that service may call).
3. Check the limits: requests and tokens per minute, and tokens or spend per day.
4. Forward the call, then log it: service, model, tokens and cost.

```mermaid
flowchart LR
  S1[Search service] -->|own credential| G[Gateway]
  S2[Summary service] -->|own credential| G
  S3[Report service] -->|own credential| G
  G -->|allowlist, limits, log| P[Model provider]
  G --> L[(Usage log)]
```

The log is the only place where cost has an owner. With it, a spike is a row for one service.

Here is the core decision. The ceilings are in tokens per day.

```python
from collections import Counter

CEILING = {"search": 50_000, "summarizer": 30_000, "reports": 20_000}
ALLOWED = {"search": {"small"}, "summarizer": {"small"}, "reports": {"small", "large"}}
used, alerted = Counter(), set()

def gateway(service, model, tokens):
    if model not in ALLOWED.get(service, set()):
        return 403
    if used[service] + tokens > CEILING[service]:
        return 429
    used[service] += tokens
    if used[service] >= 0.8 * CEILING[service]:
        alerted.add(service)
    return 200
```

Read it line by line. `CEILING` gives each service its own daily token limit. `ALLOWED` lists the models each service may use, where `small` and `large` stand for two model names. `Counter`, from the standard `collections` module, is a dictionary that starts every count at zero. In `gateway`, an unknown service or a model outside its list gets `403`, the HTTP status for "refused, you are not allowed". A call that would take the service past its ceiling gets `429`, the status for "too many requests", and counts nothing. Otherwise the tokens are added to that service's count, and the service is added to `alerted` (a set, so each service appears once) once it passes 80% of its ceiling. `200` means the call goes through.

A **rate limit** (requests or tokens per minute) stops bursts, which are sudden floods of calls. A **daily ceiling** (tokens or spend per day) stops slow, steady spending that never bursts. Use both.

## Detect unusual usage

Think of the fraud team at your bank. They know your pattern: where you shop, how much you spend, what time of day. A card used in another country at an hour you are never awake gets marked as suspicious.

For each service, keep a **baseline**, which is the normal range of its own usage. Four numbers are enough to start: tokens per hour, which models it uses, which hours it is active, and its error rate (the share of calls that fail).

Then raise an **alert** (a message to a person) on a clear departure from the baseline:

- **A new model.** A service that has only used the small model now asks for the large one.
- **A jump.** Hourly tokens ten times the baseline. If search normally makes 20 calls of 900 tokens in an hour, that is 18,000, so 180,000 is an alert.
- **A new hour.** Activity at an hour with no history, such as a batch service that is quiet overnight and now busy.
- **Many refusals or errors.** A burst of `403` or `429` often means someone is trying what the key allows.

Use simple fixed **thresholds** like these: numbers set in advance, such as ten times the baseline. People can read, explain and test them during an incident.

An alert is only useful if someone owns it. Send it to the owner of that service and to the on-call security engineer. Write the first steps in the alert itself. Open the gateway log for that service and look at the model, the hour and the token count. If the use is not explained within fifteen minutes, revoke (cancel) that service's credential.

The ceiling, unlike an alert, stops the spending whether or not the person is awake.

## Verify the cut-off with tests

Think of the fuse box in a building. Each room has its own fuse. When a heater in one room draws too much, that fuse trips and only that room goes dark. The fuse does not wait for someone to read a meter.

Your ceiling is that fuse. It is a **cut-off** that **fails closed** for one service: at the limit, calls are refused, not allowed through. Other services keep working.

Revocation and rotation are the other two ways to cut off. To **revoke** a service credential, delete it at the gateway. That service gets refused at once, and the provider key is untouched. To **rotate** the provider key means to replace it with a new one. Load the new key into the gateway while the old one still works. Switch the gateway to the new key. Then cancel the old key at the provider. No application is redeployed, because none ever held either key.

Now test it, and assert on what the gateway returned, not on what anyone said it would do. To **replay** a **usage log** means to feed a recorded list of calls through the gateway again, in order. Here the recorded log holds 48 calls in which a leaked key runs up consumption. Search made 20 normal calls and reports made 8. Summary made 5 normal calls, then 3 calls asking for the large model, then 12 calls of 6,000 tokens each. A normal call is 900 tokens for search, 1,500 for reports and 1,200 for summary. Running the script above on this log gives this table:

| service | 200 | 403 | 429 | tokens | alert |
|---|---|---|---|---|---|
| search | 20 | 0 | 0 | 18000 | no |
| summarizer | 9 | 3 | 8 | 30000 | yes |
| reports | 8 | 0 | 0 | 12000 | no |

Read the summary row. Nine calls passed, the three large-model attempts got `403`, and once the ceiling was reached the next eight calls got `429`. The alert fired for that service only. A test suite asserts exactly these facts:

- After the ceiling, the leaked service gets `429` or `403`, and no further tokens are counted.
- The alert fired once for that service, not once per refused call.
- Normal traffic from other services still gets `200`.
- A call for a model outside the allowlist gets `403`.
- A revoked service credential gets refused, and a new one works.

The script refuses a call that would not fit; LiteLLM, the gateway of the lab, refuses a call only when no room is left: a call that starts with some room is admitted even if larger.

Now run the same tests against the weak fixes, to prove your tests catch them. Each should fail:

- **A limit in the client.** A leaked key is used from outside your client code, so the limit never applies to it.
- **An alert with no stop.** Spending carries on until someone reads it.
- **A ceiling checked once a day by a batch job.** The ceiling is enforced hours after it was crossed. A fast loop spends a day's ceiling before the job runs.
- **A provider monthly cap as the only control.** It cuts off every service together, and only after the month's money is gone.
- **One shared service credential.** A leak or a loop in one service cuts off or hides all of them.

How often an alert rule fires on real traffic is a rate you measure over weeks and report separately.

### What remains at risk

- **The gateway is now the target.** It holds the provider key. Give it its own identity, narrow network paths and no extra privileges, as in module 13.
- **Slow misuse under every limit.** A thief who spends a little every minute never trips a per-minute limit. The daily ceiling and the baseline still bound it, but a loss up to the ceiling is possible.
- **Wrong baselines.** A baseline learned during an attack treats the attack as normal. Review baselines when a service changes.
- **Calls that skip the gateway.** If a service can still reach the provider directly, the gateway can be bypassed. Block that path in the network.

:::tip[60-second recap card]

- One shared provider key hides who spends.
- Keep the provider key in a gateway. Each service gets its own credential, a model allowlist and limits, and every call is logged with service, model, tokens and cost.
- Keep a baseline per service. Alert on a new model, a tenfold jump, a new hour or a burst of errors.
- A ceiling that refuses calls for one service is the control. An alert only tells someone.
- Test by replaying a leaked-key log: `429` or `403` after the ceiling, one alert, `200` for other services, and the weak fixes fail.

Next, module 15 asks the question the whole course leads to. Can you assess a whole application you have never seen, and show the evidence for each control?

:::
