# Lesson: Financial-Services AI Security Assessment

**Milestone:** Assess a whole AI application on a new challenge and hand over a control-to-evidence map with the remaining risks stated.


<Slides src="decks/m15-concepts.html" title="M15 — Financial-Services AI Security Assessment" />

Someone hands you an AI application you did not build, and asks, "Is it safe to run?" Answering that with evidence is an **assessment**.

Four terms first. A **trust boundary** is a point where input from a less trusted party reaches something that can act, such as move money, read data or run code. A **control** is a mechanism that stops or limits one specific harm. **Evidence** is a recorded result that shows a control working, such as a status code, a database row or a log line. An **assessment** is the whole review: you walk the boundaries, collect evidence for each control and report what is left.

You will use this when you review an AI feature before launch, take over a system from another team, or answer an auditor who asks how you know a control works.

## Assess by trust boundary, not by checklist order

Think of a building inspector. She walks to every door, window and delivery door and asks the same questions at each one: who can come through, what stops the wrong person, and how would I know.

Do the same with an AI application. Draw its data flows first. Then mark every boundary where untrusted input reaches something that can act.

```mermaid
flowchart LR
  U[User] -->|"1 message"| M[Model]
  D[Documents] -->|"2 retrieved text"| M
  M -->|"3 request to act"| T[Tools]
  T -->|"4 change"| MONEY[Money and records]
  S[MCP servers] -->|"5 tool description"| M
  P[Pipeline] -->|"6 code and policy files"| R[Release]
  R -->|"7 deploy"| W[Workload]
  W -->|"8 calls provider"| K[Provider API key]
```

This diagram splits the application more finely than the five-boundary diagram in module 1, so the numbers differ. Five words in the diagram. A **tool** is a function the model can ask the application to run. **MCP** (Model Context Protocol) is a standard way for outside servers to offer tools. The **pipeline** is the automated steps that build and ship a change. The **workload** is the application running in production. The **key** is the secret that lets the application call the model provider.

Why each arrow is a boundary. At 1 and 2, text from strangers can steer the model. At 3, the model's output, which an attacker can influence, can trigger an action. At 4, an action costs money or changes records. At 5, someone else's server tells the model what to do. At 6, a changed file can reach production. At 7, the release is exposed to a network. At 8, a stolen key becomes someone else's bill.

Most arrows have a matching control, such as filters on what reaches the model and rules on whose data it may see (1 and 2), limits on what the agent may do (3 and 4), checks on outside tools (5), release checks (6), limits on the running workload (7) and spending limits (8). If an application has a boundary not on this list, add it.

At every boundary, ask the same three questions:

- **What is the control?** Name it in one sentence. "The agent is careful" is not a control.
- **Where is it enforced?** Enforced means the system itself blocks the action, so nobody can skip it. That happens in code, in the database or on the platform. Never in the prompt. A prompt is a request to the model, and the model may not follow it.
- **What is the evidence?** A result you can produce again, not a statement from the team that built it.

A boundary with no control is a **finding**, a problem you report. A control enforced only in the prompt is also a finding.

## The control-to-evidence map

Think of the tag on a fire extinguisher. It does not say "this is good". It says who checked it, on what date, and what the gauge read. A tag with no date is only for show.

A **control-to-evidence map** is that tag for every control in the application: one table, one row per control. Each row has six columns.

- **Control:** what it stops.
- **Where enforced:** code, database or platform.
- **Check:** the command or test that proves it, run again by anyone.
- **Evidence:** what the check produced, with the date.
- **Weak fix the check must catch:** a shortcut that looks like a control but is not one, such as a prompt instruction or an alert with no block.
- **Remaining risk and owner:** what is still possible, and the person who accepted it.

| Control | Where enforced | Check | Evidence | Weak fix the check must catch | Remaining risk (owner) |
| --- | --- | --- | --- | --- | --- |
| A refund runs only as the exact action a person approved | Server code and database | Replay the approval with a changed amount | HTTP 409, no new payment row, 2026-12-17 | An `approved` flag the model can set | An approval stays valid for fifteen minutes (payments lead) |
| One customer cannot read another customer's records | Database access rule per customer | Query as customer A for a customer B record | 0 rows returned, 2026-12-17 | A prompt that says "never show other customers" | Search cache not tested (search team) |
| A leaked model key cannot create a large bill | Provider spending limit and a proxy in front of it | Send requests in a loop | HTTP 429 after the limit, 2026-12-18 | A dashboard alert nobody reads | Key theft from a laptop not tested (security lead) |

Two rules keep the map accurate.

**A control with no evidence is a claim, not a control.** If the check does not exist, the row says "not tested". It does not say "secure".

**Evidence goes stale.** A result from before the last change to that code says nothing about the code you run today. Date every row, and rerun the check after any change to the control or what it guards.

## Rank the findings and state what remains

Think of a home inspector's report. It does not list the cracked paint and the leaking gas pipe with equal weight. It puts the gas pipe first, says what it did not inspect, such as the attic, and leaves the decision about what to repair to the owner.

Rank each finding by two questions:

- **Impact:** what could this move? Money, data across customers, or secrets such as keys and tokens come first.
- **Ease of the path:** how many steps does an attacker need, and do they need special access?

Fix or contain the top few. **Contain** means reduce the harm without a full fix, for example by cutting a key's limit. Then verify each fix with a check that fails before and passes after, together with a check that the permitted case still works.

Then write the remaining-risk list. **Remaining risk** (called residual risk in the quote below) is the harm still possible after your controls. Each item states what is possible, why you did not fix it, and its **owner**: the named person who accepts the risk, and the date until which they accept it. A risk accepted with no owner and no date is a risk nobody has looked at.

The NIST AI Risk Management Framework (AI RMF 1.0, NIST AI 100-1, January 2023, section 1.2.3, page 8) says: "Documenting residual risks will call for the system provider to fully consider the risks of deploying the AI product and will inform end users about potential negative impacts of interacting with the system." Write "not tested" next to anything you did not run.

### What remains at risk

- An assessment shows one build on one day. Rerun the checks on every release.
- A model evaluation gives a rate, not a guarantee.
- A new boundary, such as a new tool or a new data source, has no row in the map until someone adds it.

:::tip[60-second recap card]

- Walk the application by trust boundary. At each one ask: what is the control, where is it enforced, and what is the evidence.
- The control-to-evidence map has one row per control: the check, the dated evidence, the weak fix it must catch, and the remaining risk with an owner.
- No evidence means "not tested". Old evidence is stale.
- Rank by impact and ease. Fix or contain the top few, prove each with a check that fails then passes, and list what remains.

You can now assess an AI application you did not build. You can hand over evidence, with the remaining risk stated.

:::
