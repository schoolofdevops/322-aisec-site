# Optional exercise: Threat model an AI application

:::note[This page is optional]

Nothing later in the course depends on this exercise. Every project starts from its own checkpoint, and the install
steps and API key are on the setup page. Do it if you want to practise the method from the lesson on a real
architecture before the projects begin. It is offline: no install, no API key, no containers.

:::

Meera, the engineering lead of the FinDesk platform team, has asked you to review the design of the support assistant
Daniel built, before it goes live. She wants three risks, a control for each and a way to prove each control works. You
have a written architecture description and a blank worksheet. You do not run anything.

Milestone: Threat model an AI application: annotate its assets, identities, data flows and entry points, rank three risks, choose a control for each and state the evidence that would prove it.

Time: about 45 minutes

All data in FinDesk is synthetic and all payments are simulated.

## How the exercise flows

```mermaid
flowchart LR
  A[Read the architecture] --> B[Annotate assets, identities, flows, entry points]
  B --> C[Rank three risks]
  C --> D[Choose a control per risk]
  D --> E[State the evidence per control]
  E --> F[Compare with the reference]
```

Each step maps to a section of the lesson: [the architecture](./lesson.md#the-architecture-of-an-ai-application-agent-tools-and-mcp-runtime),
[threat modeling](./lesson.md#threat-modeling-an-ai-application) and
[how the controls fit together](./lesson.md#how-the-controls-fit-together).

## Before you start

You need the three files in the `labs/m1/` folder of the labs repository you cloned during setup:

| File | What it is |
|---|---|
| `findesk-architecture.md` | The system to review: components, identities and a diagram. |
| `threat-model-worksheet.md` | The blank worksheet. Copy it and fill in your copy. |
| `reference-threat-model.md` | One good answer. Do not open it until step 6. |

Use any text editor. A pen and the printed diagram work as well.

## Step 1: Read the architecture

Open `findesk-architecture.md`. This is the diagram it contains:

```mermaid
flowchart LR
  C[Customer, attaches documents] -->|F1 ticket and attachment| W[Support web app]
  S[Support staff] -->|F2 questions and approvals| W
  W -->|F3 ticket text and role| A[Assistant and refund agent]
  A <-->|F4 prompt, retrieved text, reply| M[Hosted LLM endpoint]
  A -->|F5 similarity query| V[(Vector store: both tenants)]
  A -->|F6 tool calls| T[Ticket MCP server]
  A -->|F7 refund call| P[Payments API, simulated]
  W -->|F8 audit and prompt logs| L[(Log store)]
```

Read the component and identity tables under it. Note two details before you go on: one vector store holds both
tenants, and the refund call uses one service token that the Payments API checks instead of the staff member who asked.

## Step 2: Annotate assets, identities, flows and entry points

In your copy of the worksheet, fill sections 1 to 3.

- **Assets:** what would hurt if it were read, changed or misused.
- **Identities:** for each, what it should be able to do and what it can do today. The gap is where risk lives.
- **Flows:** for F1 to F8, mark whether it crosses a trust boundary and whether the content is one you do not control.
  The flows where both are yes are your **entry points**.

Check your work: you should have at least four assets and at least three entry points. If you have fewer, look again
at what a customer can attach and at what the vector store returns.

## Step 3: Rank three risks

Section 4 asks for three risks. Write each as an actor, a path through the diagram and a result: "A customer attaches
X; the assistant reads it; the Payments API issues Y." Score impact and likelihood, then rank. Pick the three you would
fix first, not the three that sound most alarming.

## Step 4: Choose a control for each risk

Section 5. For each risk, name one control and the boundary where it sits. The control must be enforced by something
other than the model: an API check, a query layer, a token scope, a build check or a human approval. If your control
is "tell the model not to", it is a request, not a control.

## Step 5: State the evidence

Section 6 is the part most reviews skip. For each control, write two observations: what you would see when the
prohibited action is attempted, and what you would see when the permitted action is attempted. Use an HTTP status, a
database row, a log line or an exit code. "The model refused" is not evidence; the model is the thing under test.

**Evidence habit:** a control is proven when the prohibited case fails and the permitted case still works, and you can
point at the status, row or log line that shows it.

Then fill in section 7, Remaining risk: one sentence per risk on what can still go wrong after the control is in place.

## Step 6: Compare with the reference

Open `reference-threat-model.md` and compare section by section. Your risks can differ from the reference. Judge
yourself on three questions per risk:

1. Is the risk located on a trust boundary, with a path through the diagram?
2. Is the control enforced outside the model?
3. Is the evidence something a script could check?

### A worked comparison

This is a sample learner answer for risk 1, set beside the reference. It is an example of the comparison, not output
from a run.

| | Sample learner answer | Reference |
|---|---|---|
| Risk | "Prompt injection makes the assistant do bad things." | A customer attaches a document with hidden instructions; the assistant reads it and calls the refund tool with an amount or customer the staff member never asked for (F1, F5, F4, F7). |
| Control | "Harden the system prompt." | Refund tool accepts only the amounts and customers the signed-in staff member may refund; high amounts need a human approval. |
| Evidence | "The assistant refuses the injected request." | The refund call is rejected with HTTP 403 and a denied row appears in the audit table; a refund inside the limit succeeds with HTTP 200. |

Verdict: the learner's risk has no path (question 1 fails), the control is a request to the model (question 2 fails)
and the evidence is the model's own statement (question 3 fails). The fix to each is the reference's wording: name the
flows, move the check to the Payments API, observe a status code.

## What this exercise does not prove

Your threat model is a set of claims about a design. No code ran, so nothing here shows a control works. That is the
job of the projects: each one builds a control, then a checker asserts the prohibited case is blocked and the permitted
case still works.

## Summary

You annotated a system, ranked three risks, put each control outside the model and wrote the evidence a script could
check. You will use the same worksheet in the projects, starting with Module 2.

Teardown: nothing was installed or started, so nothing needs removing.
