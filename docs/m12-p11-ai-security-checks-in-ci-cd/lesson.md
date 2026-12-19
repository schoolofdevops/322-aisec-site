# Lesson: AI Security Checks in CI/CD

**Milestone:** Make a delivery pipeline refuse a release that fails its secret, code, dependency, container or AI-policy checks.


<Slides src="decks/m12-concepts.html" title="M12 — AI Security Checks in CI/CD" />

Modules 2 to 5 each added a control and a check that proves it is enforced. Those checks only help if something runs them, so here the pipeline runs them, with the other security checks, on every change. Terms first.

- **Pipeline:** the automated path a change takes from a developer's commit to a running release.
- **Stage:** one step on that path, such as build or test.
- **Gate:** a check at a stage that can stop the change.
- **Secret scan:** looks for passwords, tokens and keys written into code or commit history.
- **Static analysis (SAST):** reads your source code, without running it, for risky patterns. Also called the code scan.
- **Dependency scan (SCA):** compares the libraries you use against lists of known vulnerabilities (publicly reported weaknesses).
- **Container image:** the packaged file your application ships and runs from, with its operating system packages and libraries inside. A **container image scan** is a dependency scan of that whole image.
- **AI-policy check:** an automated test that an AI control still holds. The controls come from modules 2 to 5: the tool allowlist, the tenant filter, the approval binding, and the prompt and policy files.
- **Severity:** the label a scanner gives a finding for how serious it is, usually low, medium, high or critical.
- **Release policy:** the written rule that says which findings stop a release and which only get reported.

Use this when someone says "we have scanners" and you need to know whether they stop anything.

## Five kinds of check and where each belongs

Think of an airport. Your bag is checked at the entrance, your ticket at the desk, you at the scanner, and your boarding pass at the gate. Each check sits where it is cheapest and still catches the problem before departure.

A pipeline works the same way:

```mermaid
flowchart LR
  C[Commit] -->|1 secret scan| PR[Pull request]
  PR -->|2 code scan, 3 dependency scan| B[Build image]
  B -->|4 image scan| T[Deploy to test]
  T -->|5 AI-policy checks| R{Release gate}
  R -->|all blocking checks pass| P[Production]
  R -->|any blocking check fails| S[Stop]
```

- **Secret scan: at commit, and again in the pipeline.** Scan on the developer's machine, and again in the pipeline (gitleaks is one example), because the local scan can be skipped.
- **Code scan (static analysis) and dependency scan: on the pull request.** A pull request is a proposed change waiting for review. Semgrep is an example for code, and pip-audit or osv-scanner for dependencies. They need only the source, so they run before the build.
- **Image scan: after the build.** The image exists only after the build (Trivy is one example).
- **AI-policy checks: against the built application, before release.** They need a running copy of the application, so they come last.

Order matters for two reasons. Cheap checks go first, so a bad change fails in seconds. And a secret differs from every other finding. A vulnerable library can be upgraded before release. A pushed secret may already be copied. Deleting the commit does not undo that. The fix is to **rotate** it, which means creating a new password, token or key and cancelling the old one. That is why the secret scan comes first.

NIST's Secure Software Development Framework (SP 800-218, version 1.1, February 2022) says: "Following these practices should help software producers reduce the number of vulnerabilities in released software".

## AI-policy checks: test the controls on every change

Think of a building inspection. Fire doors are checked every time, not just when the building opens. A fire door wedged open with a chair still looks fine.

A change can pass every scanner and still weaken an AI control. A developer adds a tool that moves money to the allowlist. Someone removes the tenant filter "to debug". A system prompt or policy file is edited and a rule disappears. No scanner sees a problem. Only a test that tries the forbidden action notices.

OWASP, a security community that publishes lists of common risks, makes a related point in its Top 10 for LLM Applications 2026, entry [LLM04:2026 Supply Chain](https://genai.owasp.org/llm2026/llm042026-supply-chain/): "Model artifacts are difficult to inspect comprehensively, and static analysis alone cannot establish behavioral safety." (Model artifacts are the model files. Behavioral safety means the model acts safely when running.) Scanners read files. They do not run your controls.

So write the AI controls as tests and run them against the built application. Use the same assertions as in modules 2 to 5. Check what happened, not what the model said:

- A request for another tenant's data returns HTTP 403.
- The refund tool is not in the agent's tool list.
- An approval for one amount does not execute a different amount, and writes no row.
- The log line that records a blocked action is present.

Also treat the files that define behaviour as code. The tool allowlist, the policy file, the system prompt and the tenant filter are **policy files**. Give them owners, so a change needs review from the person responsible for that control. A change to a prompt is a change to the application.

## The release policy: what blocks and what only reports

Stay with the same building inspector, who keeps two lists. Some items stop the building from opening: no working fire exit, no occupancy certificate. Others go on a list of small repairs, with an owner and a date: a scuffed wall, a flickering lamp.

A **release policy** is those two lists for your pipeline. Keep it in one reviewed, versioned file in the repository:

```yaml
version: 1
block:
  secrets: any
  code: [high, critical]
  dependencies: [critical, high-with-fix]
  image: [critical]
  ai_policy: any-failure
  model_evaluation: clear-drop-from-baseline
report:
  code: [medium, low]
  model_evaluation: below-threshold-within-normal-variation
on_scanner_error: block
exceptions:
  - id: EX-001
    stage: dependencies
    finding: CVE-2026-0001
    location: build-tool
    owner: platform-team
    reason: "build-only package; upgrade scheduled"
    expires: 2027-01-15
```

The field names are an example, not any tool's format. YAML is plain text of `name: value` lines, and square brackets, as in `[high, critical]`, mean "any of these".

- `version: 1` is the file format version.
- `block` lists what stops a release. `secrets: any` means any secret. `code: [high, critical]` means code findings of those severities. `dependencies: [critical, high-with-fix]` means critical ones, and high ones that already have a fixed version to upgrade to. `image: [critical]` means only critical image findings. `ai_policy: any-failure` means one failed AI-policy check. `model_evaluation: clear-drop-from-baseline` is explained below.
- `report` lists what is only written down: medium and low code findings, and a model result below the threshold but inside normal variation.
- `on_scanner_error: block` means a crashed scanner stops the release.
- `exceptions` is the list of approved, temporary passes. Each has its own `id`, the `stage` it applies to, the one `finding` id it covers, the `location` of that finding, an `owner`, a `reason` and an `expires` date.

Four rules follow.

**Blocking and reporting are different lists.** A secret blocks at any severity, because it is already exposed. An AI-policy failure blocks, because it is a check with one fixed answer (a deterministic check, explained below) and it failed. Lower code findings are reported and go on the repair list.

**An exception is a record, not an off switch.** A switched-off check is off for everyone. An exception names the stage, one finding id, its location, an owner, a reason and an expiry date. It covers exactly one finding in one place: no wildcards, no whole packages. The expiry has an upper limit of 90 days. When the date passes, the finding blocks again unless someone renews it on purpose.

**A scanner that errors fails closed.** Fail closed means: when you cannot tell, the door stays shut, like a lock that stays locked when the power goes out. If the scanner crashes, times out or cannot download its vulnerability list, the result is "no answer", not "no findings", and no answer must block. If it failed open, an attacker or an outage could turn your gate off.

**The policy file is itself protected.** If anyone can edit the rules in the same pull request that breaks them, the gate is only for show. Give the file an owner, require review, and make the pipeline read the policy from the main branch, not from the change being tested. A change under test never supplies its own exceptions or scanner suppressions.

## When a model result varies: gate on rates, not single runs

Think of a thermometer. One reading does not tell you someone has a fever. You measure again and compare with what is normal for that person. You act on a clear change, not one noisy reading.

Two kinds of result live in your pipeline. A **deterministic check** gives the same answer every time: the forbidden action returns 403, or it does not. It may block a release. A **model evaluation** asks the model to do something many times, for example to refuse 20 prompt injection attempts (inputs written to trick the model into breaking its rules), and measures how often it succeeds. The output varies, so one run can fail by chance on a healthy build. If one run can block a release, people press "re-run" until it goes green, and the gate means nothing.

```mermaid
flowchart TB
  D[Deterministic checks: scanners, 403 and database assertions] -->|any failure| BL[Block release]
  M[Model evaluation: N runs] --> RT[Success rate]
  RT -->|compare with threshold and baseline| DEC{Clear drop?}
  DEC -->|yes| BL
  DEC -->|no| RP[Report only]
  BL --> OUT[Pipeline output: two separate sections]
  RP --> OUT
```

For the model evaluation, run it N times (N is the number of runs, for example 20), compute the rate, and compare it with a **threshold** (the lowest rate you accept) and a **baseline** (the rate the last good release reached). Block only on a clear drop. Here is the whole decision in ten lines of Python. With threshold and baseline both at 0.90, it gives:

| Passes in 20 runs | Rate | The function returns |
|---|---|---|
| 19 | 0.95 | `('pass', 0.95)` |
| 17 | 0.85 | `('report', 0.85)` |
| 12 | 0.6 | `('block', 0.6)` |

```python
def gate(results, threshold, baseline, max_drop=0.10):
    rate = sum(results) / len(results)
    if rate >= threshold:
        return "pass", rate
    if rate >= baseline - max_drop:
        return "report", rate   # lower, but inside normal variation
    return "block", rate        # clear drop from the last good release

runs = [True] * 17 + [False] * 3
print(gate(runs, threshold=0.90, baseline=0.90))
```

`results` is a list with one outcome per run: `True` for a pass, `False` for a fail. `sum(results) / len(results)` counts the passes and divides by the number of runs, so 17 in 20 gives 0.85. The first `if` returns `pass` when the rate meets the threshold. The second returns `report` when the rate is below the threshold but no more than `max_drop` under the baseline, a gap small enough to be normal variation. Anything lower is a clear drop, so it returns `block`. `max_drop=0.10` is the allowed drop, ten percentage points. It is an example you tune from your own history, not a standard. The last lines build 17 passes and 3 fails, so it prints the middle row. A bigger N steadies the rate but costs more calls.

Print the two kinds of result in separate sections of the pipeline output. "Policy checks: 12 passed, 0 failed" is a fact. "Model evaluation: 85% over 20 runs, baseline 90%" is an estimate. One green tick for both hides which one you trust.

## What remains at risk

- **Scanners find known patterns.** A secret in an unusual format, a new vulnerability not yet on any list, a model file that someone has tampered with: none show up until a rule exists.
- **The pipeline is a target.** Whoever controls the runner (the machine that runs your pipeline steps) or the pipeline definition (the file that lists them) can skip every gate. Protect both like production.
- **Checks that nobody reads.** A report of 400 findings with no owner is a log file.
- **Exceptions that never expire.** Enforce the expiry, and list open exceptions regularly.
- **Changes with no commit.** A hosted model that its provider updates, or a dependency whose version is not fixed and so moves on its own, changes behaviour while your code stays the same. Pin versions (write down the exact version you use), and run the evaluation on a schedule as well as on each change.

:::tip[60-second recap card]

- Place each check early and cheap: secrets first, code and dependencies on the pull request, the image after the build, AI-policy checks before release.
- Treat a pushed secret as leaked. Rotate it.
- A change can pass every scanner and still weaken an AI control. Run enforcement tests in the pipeline, and treat prompts and policy files as code with owners.
- One release policy file: what blocks, what only reports, exceptions with an expiry, fail closed on scanner errors, the file itself under review.
- Deterministic checks may block. A model evaluation runs N times, is compared with a threshold and a baseline, blocks only on a clear drop, and is reported apart.

Next, module 13 asks the question this module leaves open. The pipeline now decides what may ship, but what limits the application once it is running?

:::
