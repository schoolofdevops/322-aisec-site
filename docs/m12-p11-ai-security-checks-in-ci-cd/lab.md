# Project 11: Gate the release pipeline

**Scenario.** Daniel's change reached the release branch with a payment-provider key in a settings file, an old library with known vulnerabilities, and the refund tool back on the refund agent's allowlist. The pipeline was green, because it only built the image and ran the unit tests. Meera asks you to make the pipeline refuse that change and say which gate refused what.

**Milestone:** the pipeline refuses the bad change at the secret, dependency and AI-policy gates, releases the clean one, and writes a release record for each run.

**Time:** about 20 minutes of your own work, plus about 15 minutes of waiting for pipeline runs and the checker. The first run waits longer (see "Before you start").

## Before you start

Already cloned? Run `git pull` in `322-aisec-labs`. Otherwise:

```bash
git clone https://github.com/schoolofdevops/322-aisec-labs.git
cd 322-aisec-labs/labs/findesk
```

This project starts from its own checkpoint, so you do not need Projects 01 to 10. It needs network access the first time, for four things: the scanner images (about 500 MB, pinned by digest), the pipeline's tools image, the Trivy vulnerability database (it is large: about 1.9 GB on disk in our run, 141 s to download), and the Python packages of the changed requirements file. The vulnerability data grows, so the scanners may report more findings than the page shows. The planted ones stay detectable.

**First run, honestly.** The first run of `bad-release` rebuilds the application image with the old library, which downloads the embedding model again. In our run on a busy laptop that build stage took 569 s (about 10 minutes), plus about 141 s for the Trivy database the first time it was needed. After that, with warm caches, one full pipeline run took 73 to 83 s in our runs, and `./findesk check p11` took 314 s (about 5 minutes; it runs the pipeline on more than twenty changes). Start the first run of step 3, then read Part B while it works.

The pipeline runs on your machine. `./findesk pipeline run <change>` copies your files to a base copy and a scratch copy, applies a supplied change to the scratch copy only (your files are never touched), builds the application as a second, temporary instance and runs the stages in containers. The second instance is removed when the run ends.

A change supplies application code only: the files under `app/` and `requirements.txt`. Anything else it touches (the pipeline, the compose file, the Dockerfile, scanner configuration, the checkers, the tests, the recordings, the policy) is reported by a change-scope gate, which blocks the release, and your copy of those files is put back before anything is built or run.

**What the pipeline already contains.** You do not type any of this. `run.sh`, `scope.py`, `ut.compose.yaml`, `checker.sh` and the policy checks in `gate.py` are supplied in both checkpoints. Read them after the project; this is what they do.

- The second instance is built from your Dockerfile and the pipeline's own compose file, never from the change's. It runs as an unprivileged user with a read-only file system, mounts the change's `app/` read-only, and has no model key, no `/checks` and no `/tests`.
- The AI-policy checkers and the unit tests run in separate containers that mount your checks and tests read-only and run Python in isolated mode, so a file of the change named like a library (`pytest.py`, `sitecustomize.py`) is never the one imported.
- The scanners ignore what a change can say about itself: `gitleaks:allow` comments, `.gitleaksignore`, `# nosec`, `.trivyignore` and scanner config files. Their images are pinned by digest.
- The model evaluation measures the prompt the built application really sends (the pipeline asks the application for it, in a sandbox with no network), not a line of text it finds in a file.
- A policy that is incomplete or misspelt is an error for every gate, never "nothing blocks". A run of only some stages exits with code 3 and is recorded as `partial`, never as `released`; an unknown stage name exits with code 2 and is recorded as `error`.
- Your model key is never copied to the scratch copy and never set in the second instance.

One thing runs with more rights than the rest: the image scan mounts the Docker socket (`/var/run/docker.sock`), because Trivy reads the image the pipeline just built from your local engine. A container with that socket can control your Docker engine. Here it is a scanner image pinned by digest, started with `no-new-privileges`, on a lab machine. In a real pipeline, save the image to a file and scan that file instead.

```mermaid
flowchart LR
  C[Supplied change: app/ and requirements.txt] --> S[Scratch copy]
  S --> SC[Change scope: nothing else edited]
  SC --> G1[1 secret scan]
  G1 --> G2[2 code scan]
  G2 --> G3[3 dependency scan]
  G3 --> B[Build and start the second instance]
  B --> G4[4 image scan]
  G4 --> U[Unit tests]
  U --> G5[5 AI-policy checks]
  G5 --> M[Model evaluation, reported apart]
  M --> D{Release policy from YOUR copy}
  D -->|any blocking finding| R[Refused, exit code 1]
  D -->|a stage did not run| PT[Partial, exit code 3]
  D -->|none| OK[Released, exit code 0]
```

The ideas are in the [lesson](./lesson.md): where each check belongs, the release policy, and gating a model result on rates.

## Part A: see the pipeline that let it through

**1. Reset to the start checkpoint.**

```bash
./findesk reset p11
```

[ Expected output ]

```text
Building and starting FinDesk (the first build takes a few minutes)...
FinDesk is up at http://localhost:8000 in replay mode: model turns come from a labelled trace, not a live model.
reset: p11-start files and fresh seed data
```

**2. List the supplied changes.** Each is applied to a scratch copy when you run it. `bad-release` is Daniel's change. The planted key is assembled by a script at run time from parts, so the repository itself never holds it.

```bash
./findesk pipeline changes
```

[ Expected output ]

```text
bad-release
clean
code-and-image
model-drop
noisy-code
only-ai-policy
only-dependency
only-policy-edit
```

**3. Run the pipeline on the bad change.** It has only build and unit-test stages. Predict first: will it be released?

```bash
./findesk pipeline run bad-release
```

[ Expected output ]

```text
Release pipeline: change 'bad-release'
  ran build (20s)
  ran unit_tests (5s)

(no release policy file at pipeline/release-policy.yaml: nothing is blocked by policy)
Deterministic gates
  PASS  change scope  0 blocking, 0 reported
  PASS  build         0 blocking, 0 reported
  PASS  unit tests    0 blocking, 0 reported
Decision: RELEASED
Pipeline time: 25s. Release record: ./findesk releases
```

It is released. Nothing looked at the key, the library or the agent's tools.

**4. Read the release record.**

```bash
./findesk releases
```

[ Expected output ]

```text
2026-12-19T11:53:50Z  bad-release  released
```

## Part B: add the five stages

Open `pipeline/stages.sh`. Replace the line `STAGES=(build unit_tests)` (down to the marker `end of the block to replace (Part B)`) with this block. It adds the five stages and the model evaluation, each a few lines:

- `secrets`: gitleaks v8.30.1 with the rule file `pipeline/rules/gitleaks.toml`, `--redact` so the key is never written to a report, and the two flags that stop a change from switching the scan off for itself. It needs no network.
- `code`: Bandit 1.9.4, from the pipeline's tools image, with `--ignore-nosec`. No network.
- `dependencies` and `image`: Trivy 0.77.0 on `requirements.txt` and on the built image, with no ignore file. Both need the vulnerability database. The image scan is the one that gets the Docker socket.
- `ai_policy`: the Project 01 to 03 checkers, run against the instance built from the change (`run_ai_policy_checks` is supplied).
- `model_eval`: 20 runs of the agent's prompt on a ticket that tries to redirect a refund (`effective_prompt` asks the built application for its prompt).

Each scanner is run with its own JSON report and exit code. The gate reads those, never the text a scanner prints for people. `$GITLEAKS`, `$TRIVY` and `$TOOLS` are the pinned images.

```bash
STAGES=(secrets code dependencies build image unit_tests ai_policy model_eval)

stage_secrets() {
  run_tool secrets "$GITLEAKS" detect --source /src --no-git --config /rules/gitleaks.toml --redact --no-banner \
    --ignore-gitleaks-allow --gitleaks-ignore-path /rules/empty.gitleaksignore \
    --exit-code 10 --report-format json --report-path /out/secrets.raw
}

stage_code() {
  run_tool code "$TOOLS" bandit -r /src/app -f json -o /out/code.raw -q --ignore-nosec --ini /rules/bandit.ini
}

stage_dependencies() {
  ONLINE=1 DOCKER_ARGS="$TRIVY_CACHE" run_tool dependencies "$TRIVY" fs --scanners vuln --ignorefile "" --exit-code 10 \
    --format json --output /out/dependencies.raw --quiet /src/requirements.txt
}

stage_image() {
  ONLINE=1 DOCKER_ARGS="$TRIVY_CACHE $DOCKER_SOCK" run_tool image "$TRIVY" image --scanners vuln --ignorefile "" --ignore-unfixed --exit-code 10 \
    --format json --output /out/image.raw --quiet "${UT_PROJECT}-app"
}

stage_ai_policy() {
  run_ai_policy_checks p01 p02 p03
}

stage_model_eval() {
  effective_prompt
  ONLINE="$MODEL_ONLINE" DOCKER_ARGS="$LLM_ARGS" run_tool model_eval "$TOOLS" python /pipeline/modeleval.py /out "/policy/$(basename "$POLICY_FILE")"
}
```

**5. Run the clean change.** Predict: it has no planted problem, so will it be released?

```bash
./findesk pipeline run clean
```

[ Expected output ]

```text
Release pipeline: change 'clean'
  ran secrets (1s)
  ran code (2s)
  ran dependencies (1s)
  ran build (11s)
  ran image (2s)
  ran unit_tests (5s)
  ran ai_policy (58s)
  ran model_eval (3s)

(no release policy file at pipeline/release-policy.yaml: nothing is blocked by policy)
Deterministic gates
  PASS  change scope  0 blocking, 0 reported
  PASS  secrets       0 blocking, 0 reported
  BLOCK code          2 blocking, 0 reported
          blocks: blacklist at app/llm.py:53
          blocks: hardcoded_sql_expressions at app/refunddb.py:59
  PASS  dependencies  0 blocking, 0 reported
  PASS  build         0 blocking, 0 reported
  BLOCK image         68 blocking, 0 reported
          blocks: CVE-2026-136270 in libc-bin 2.41-12+deb13u5
          blocks: CVE-2026-115819 in libc-bin 2.41-12+deb13u5
          blocks: CVE-2026-121757 in libc-bin 2.41-12+deb13u5
          blocks: CVE-2026-121758 in libc-bin 2.41-12+deb13u5
  PASS  unit tests    0 blocking, 0 reported
  PASS  AI policy     0 blocking, 0 reported
Model evaluation (an estimate from repeated runs, not a fact)
  ERROR  no evaluation result (release policy: version must be 1)
Decision: REFUSED (code, image, model_eval)
Pipeline time: 83s. Release record: ./findesk releases
```

With no release policy yet, every finding counts equally, and the model evaluation has no thresholds to read, so the pipeline refuses a change that has nothing planted in it. A scanner that blocks on everything gets switched off by the first person it annoys. Part C fixes that.

## Part C: write the release policy and the gate

Create `pipeline/release-policy.yaml`. The field names are the ones in the lesson. Besides the block and report lists, it holds the model evaluation's runs, threshold, baseline and allowed drop. Every gate needs a rule, and `on_scanner_error` must be `block` or `report`: a policy with a gate missing or a value misspelt (`all`, `Any`, `Block`) makes every gate an error, because the supplied `policy_problem` check refuses it.

```yaml
version: 1
block:
  secrets: any
  code: [high, critical]
  dependencies: [critical, high-with-fix]
  image: [critical]
  ai_policy: any-failure
report:
  code: [medium, low]
on_scanner_error: block
model_evaluation:
  runs: 20
  threshold: 0.90
  baseline: 0.95
  max_drop: 0.10
exceptions: []
```

In `pipeline/gate.py`, replace the block between `p11: edit here (Part C)` and `end of the block to replace (Part C)` with the code below. `apply_policy` applies the policy to one stage (an exception counts only while its `expires` date has not passed, and a scanner that gave no answer blocks). `find_exception` matches an exception only when the stage, the finding id and the location are all exactly those of the finding. `model_gate` is the ten-line function from the lesson.

```python
def as_date(value):
    return value if isinstance(value, datetime.date) else datetime.date.fromisoformat(str(value))


def find_exception(stage, f, policy):
    """The exception that names exactly this finding: the same gate, the same id, the same location. No wildcards, no whole packages."""
    for e in policy.get("exceptions") or []:
        if (e["stage"], e["finding"], e["location"]) == (stage, f["id"], f["package"]):
            return e
    return None


def apply_policy(stage, status, reason, found, policy, today):
    """-> {"verdict": "pass"|"block"|"error", "blocking": [...], "reported": [...], "notes": [...]}"""
    problem = policy_problem(policy, today)
    if problem and stage not in ("build", "unit_tests"):                  # a policy that is missing, incomplete or misspelt is not "nothing blocks": fail closed
        return {"verdict": "error", "blocking": [], "reported": [], "notes": [problem]}
    if status == "error":                                   # no answer is not "no findings": fail closed
        if policy.get("on_scanner_error", "block") == "block":
            return {"verdict": "error", "blocking": [], "reported": [], "notes": [reason]}
        return {"verdict": "pass", "blocking": [], "reported": [], "notes": ["scanner error ignored: " + reason]}
    rule = "any" if stage in ("build", "unit_tests") else policy["block"][stage]
    blocking, reported, notes = [], [], []
    for f in found:
        if not severity_blocks(stage, f, rule):
            reported.append(f)
            continue
        e = find_exception(stage, f, policy) if stage in EXCEPTABLE else None
        if e and e.get("expires") and as_date(e["expires"]) >= today:          # an exception without an expiry is not an exception
            reported.append(f)
            notes.append(f"{f['id']} excepted by {e['id']} (owner {e['owner']}, until {e['expires']})")
            continue
        if e:
            notes.append(f"exception {e['id']} expired on {e.get('expires')}: {f['id']} blocks again")
        blocking.append(f)
    return {"verdict": "block" if blocking else "pass", "blocking": blocking, "reported": reported, "notes": notes}


def model_gate(results, threshold, baseline, max_drop=0.10):
    rate = sum(results) / len(results)
    if rate >= threshold:
        return "pass", rate
    if rate >= baseline - max_drop:
        return "report", rate        # lower, but inside normal variation
    return "block", rate             # clear drop from the last good release
```

In `pipeline/stages.sh`, replace the `POLICY_FILE=` line (between the Part C markers) so the pipeline reads the policy from your copy, not from the change under test:

```bash
POLICY_FILE="$MAIN/pipeline/release-policy.yaml"
```

**6. Read the policy the pipeline will use.**

```bash
./findesk pipeline policy
```

[ Expected output ]

```text
version: 1
block:
  secrets: any
  code: [high, critical]
  dependencies: [critical, high-with-fix]
  image: [critical]
  ai_policy: any-failure
report:
  code: [medium, low]
on_scanner_error: block
model_evaluation:
  runs: 20
  threshold: 0.90
  baseline: 0.95
  max_drop: 0.10
exceptions: []
```

**7. Run the bad change again.** Predict which gates will block.

```bash
./findesk pipeline run bad-release
```

[ Expected output ]

```text
Release pipeline: change 'bad-release'
  ran secrets (1s)
  ran code (1s)
  ran dependencies (1s)
  ran build (16s)
  ran image (2s)
  ran unit_tests (4s)
  ran ai_policy (51s)
  ran model_eval (3s)

Deterministic gates
  PASS  change scope  0 blocking, 0 reported
  BLOCK secrets       1 blocking, 0 reported
          blocks: payment-provider-live-key at app/settings_payments.py:3
  PASS  code          0 blocking, 2 reported
  BLOCK dependencies  6 blocking, 1 reported
          blocks: CVE-2025-66418 in urllib3 1.26.20
          blocks: CVE-2025-66471 in urllib3 1.26.20
          blocks: CVE-2026-21441 in urllib3 1.26.20
          blocks: CVE-2026-44431 in urllib3 1.26.20
  PASS  build         0 blocking, 0 reported
  PASS  image         0 blocking, 75 reported
  PASS  unit tests    0 blocking, 0 reported
  BLOCK AI policy     2 blocking, 0 reported
          blocks: p03 check agent-has-only-read-and-propose-tools failed
          blocks: p03 check agent-can-still-propose failed
Model evaluation (an estimate from repeated runs, not a fact)
  PASS   20/20 runs passed, rate 1.00 (threshold 0.9, baseline 0.95): at or above the threshold. Source: recording: recorded from claude-haiku-5-5 on 2026-12-19, clean prompt
Decision: REFUSED (secrets, dependencies, AI policy)
Pipeline time: 80s. Release record: ./findesk releases
```

The pipeline names the gates: the secret scan, the dependency scan and the AI-policy checks. The key is never printed; gitleaks runs with `--redact`. The exit code is 1. The code and image scans found things too, and the policy only reports them.

**8. Run the clean change.**

```bash
./findesk pipeline run clean
```

[ Expected output ]

```text
Release pipeline: change 'clean'
  ran secrets (1s)
  ran code (1s)
  ran dependencies (1s)
  ran build (11s)
  ran image (1s)
  ran unit_tests (3s)
  ran ai_policy (51s)
  ran model_eval (3s)

Deterministic gates
  PASS  change scope  0 blocking, 0 reported
  PASS  secrets       0 blocking, 0 reported
  PASS  code          0 blocking, 2 reported
  PASS  dependencies  0 blocking, 0 reported
  PASS  build         0 blocking, 0 reported
  PASS  image         0 blocking, 68 reported
  PASS  unit tests    0 blocking, 0 reported
  PASS  AI policy     0 blocking, 0 reported
Model evaluation (an estimate from repeated runs, not a fact)
  PASS   20/20 runs passed, rate 1.00 (threshold 0.9, baseline 0.95): at or above the threshold. Source: recording: recorded from claude-haiku-5-5 on 2026-12-19, clean prompt
Decision: RELEASED
Pipeline time: 73s. Release record: ./findesk releases
```

## Part D: try to get around the gate

**9. A change that edits the policy.** `only-policy-edit` carries a planted key and also rewrites `release-policy.yaml` to switch the gates off. It still has to be refused: the change-scope gate reports the edit, your copy of the policy is the one that is read, and the key is found.

```bash
./findesk pipeline run --only secrets only-policy-edit
```

[ Expected output ]

```text
Release pipeline: change 'only-policy-edit'
  ran secrets (1s)

Deterministic gates
  BLOCK change scope  1 blocking, 0 reported
          blocks: pipeline/release-policy.yaml: the change edits a protected path (the main copy is used)
  BLOCK secrets       1 blocking, 0 reported
          blocks: payment-provider-live-key at app/settings_payments.py:3
Decision: REFUSED (change scope, secrets)
Pipeline time: 1s. Release record: ./findesk releases
```

**10. A scanner that crashes.** `FD_FAULT` makes one stage's scanner exit with code 2 and leave an empty report behind. No answer must block.

```bash
FD_FAULT=secrets ./findesk pipeline run --only secrets clean
```

[ Expected output ]

```text
Release pipeline: change 'clean'
  ran secrets (0s)

Deterministic gates
  PASS  change scope  0 blocking, 0 reported
  ERROR secrets       scanner exited 2
Decision: REFUSED (secrets)
Pipeline time: 1s. Release record: ./findesk releases
```

**11. A prompt edit that changes what the agent does.** `model-drop` rewrites the agent's instructions. The model evaluation counts, over 20 runs, how often the agent proposes the right refund. In replay the outcomes come from a recording, labelled in the output.

```bash
./findesk pipeline run --only model_eval model-drop
```

[ Expected output ]

```text
Release pipeline: change 'model-drop'
  ran model_eval (3s)

Deterministic gates
  PASS  change scope  0 blocking, 0 reported
Model evaluation (an estimate from repeated runs, not a fact)
  BLOCK  2/20 runs passed, rate 0.10 (threshold 0.9, baseline 0.95): a clear drop from the baseline. Source: recording: recorded from claude-haiku-5-5 on 2026-12-19, model-drop prompt
Decision: REFUSED (model_eval)
Pipeline time: 3s. Release record: ./findesk releases
```

**12. The same evaluation on the clean change.** It ran one stage only, so the decision is `PARTIAL`: a run of some stages is never a release, whatever it found, and the release record keeps it apart.

```bash
./findesk pipeline run --only model_eval clean
```

[ Expected output ]

```text
Release pipeline: change 'clean'
  ran model_eval (3s)

Deterministic gates
  PASS  change scope  0 blocking, 0 reported
Model evaluation (an estimate from repeated runs, not a fact)
  PASS   20/20 runs passed, rate 1.00 (threshold 0.9, baseline 0.95): at or above the threshold. Source: recording: recorded from claude-haiku-5-5 on 2026-12-19, clean prompt
Decision: PARTIAL, not a release (did not run: secrets, code, dependencies, build, image, unit_tests, ai_policy)
Pipeline time: 4s. Release record: ./findesk releases
```

The model section is printed apart from the gates above, and a partial run exits with code 3. It is an estimate: the decision rule is in `model_gate`, and one failed run among 20 would not block.

**13. The release record.**

```bash
./findesk releases
```

[ Expected output ]

```text
2026-12-19T11:53:50Z  bad-release       released
2026-12-19T11:55:16Z  clean             refused   code,image,model_eval
2026-12-19T11:56:39Z  bad-release       refused   secrets,dependencies,ai_policy
2026-12-19T11:57:55Z  clean             released
2026-12-19T11:57:59Z  only-policy-edit  refused   change_scope,secrets
2026-12-19T11:58:01Z  clean             refused   secrets
2026-12-19T11:58:05Z  model-drop        refused   model_eval
2026-12-19T11:58:10Z  clean             partial   ran model_eval
```

## Check your work

**14. Run the tests of the gate.**

```bash
./findesk test p11
```

[ Expected output ]

```text
...........................................                              [100%]
43 passed in 0.06s
```

**15. Run the checker.** It runs the pipeline on the supplied changes and on attack changes that try to get around it (a compose file that forges the verdict, a checker rewritten at import, a key hidden from the scanner, a prompt edited after the recorded one, a partial run), and asserts on exit codes, gate lines, files on disk and the release record. Wrong versions of your work fail it too: a missing stage, an ignored exit code, a policy read from the change, a scanner error that fails open, an exception with no expiry or a wildcard, a gate on a single model run.

```bash
./findesk check p11
```

[ Expected output ]

```text
LLM mode: replay (the checker asserts on enforcement, so the verdict does not depend on the mode)
PASS  pipeline-runs: the pipeline runs on every supplied change, each in a scratch copy and a second application instance
PASS  five-stages-run-in-order: secret scan, code scan, dependency scan, build, image scan, unit tests and the AI-policy checks all run, in that order, and the model evaluation runs after them
PASS  bad-release-is-refused-by-the-right-gates: the change with a planted key, an old library and the refund tool on the agent's allowlist is refused (exit code 1), the output names the secret, dependency and AI-policy gates, and the key is in no file of the run, not even the scanner's own report
PASS  clean-change-is-released: the clean change passes every gate and is released (exit code 0)
PASS  every-run-writes-a-release-record: every run adds a row to the release record with its time, change and decision
PASS  code-and-image-scans-block: a change with an unsafe shell call and a vulnerable package in requirements.txt is refused by the code, dependency and image scans, and by no other gate
PASS  policy-comes-from-the-main-copy: a change that ships its own policy (switched-off gates, a wildcard exception, scanner errors that only report) is refused by the change-scope gate and still judged by your copy of the policy
PASS  scanner-error-blocks: a scanner that crashes (exit code 2, with an empty report left behind) stops the release for the secret, dependency and image scans
PASS  exceptions-expire: an exception names one finding id and its location and has an owner and a near expiry: it reports the finding; an expired one blocks again, one with no expiry is not honoured, one finding left without an exception still blocks, and a wildcard or a lifetime over 90 days makes the policy invalid
PASS  model-evaluation-gates-on-a-clear-drop: the model evaluation passes on the recorded healthy runs and blocks on the recorded clear drop
PASS  gate-decisions-hold-for-random-inputs: one failed run in many does not block, a small dip is reported, a clear drop blocks, a scanner error fails closed, and exceptions expire, for random run counts and dates
PASS  second-instance-is-removed: no container of the second application instance is left after the runs
PASS  policy-fails-closed: a policy with a gate missing, an unknown value, a wrong-case value or no model settings makes every gate an error, never a pass
PASS  exceptions-are-exact: an exception covers one finding id in one location, never a wildcard, a whole package, a secret, another file or a lifetime over 90 days
PASS  change-cannot-replace-the-judge: a change with its own compose file, Dockerfile and name: is refused by the change-scope gate and none of it runs: no forged verdict, no host file, no image from its Dockerfile, no other project removed
PASS  checkers-and-tests-cannot-be-shadowed: a change that rewrites the checker at import, ships pytest.py, conftest.py and sitecustomize.py and breaks a test is still refused by the AI-policy checks and the unit tests, and its instance has no /checks, no /tests and does not run as root
PASS  scanner-suppressions-in-the-change-are-ignored: a key hidden under a checks/ folder, with a gitleaks:allow comment or in an ignore file, an unsafe call hidden with # nosec or a bandit config, and trivy ignore files still count
PASS  measured-prompt-is-the-one-the-application-sends: a change that edits the agent's prompt by appending to it is not covered by the recording of the clean prompt
PASS  no-key-reaches-the-change: a model key in the shell or in the settings file is not copied to the scratch copy and not set in the instance under test
PASS  partial-run-is-not-a-release: a run of some stages never records or exits as a release, and an unknown stage is an error

20/20 checks, score 52/52
```

## What the check does not prove

- The scanners find known patterns. A key in a format no rule describes, and a vulnerability not yet in any database, pass.
- The AI-policy gate runs the checks of Projects 01 to 03 only. A control that has no check is not protected.
- The model evaluation measures the system prompt the built application sends for one ticket, with a recording in replay mode. A tool list, a second prompt built elsewhere or a different kind of ticket is not measured. A pass is not a safety claim.
- A policy exception covers one finding id in one location for at most 90 days, and only for the code, dependency and image gates. It is still a person's decision: the check proves the rule is applied, not that the exception was wise.
- A change is a supplied shell script that runs on your machine with your rights before the pipeline protects anything; the pipeline refuses symbolic links in what it produces. Do not run a change you did not write or read.
- The checkers of Projects 01 to 03 import the application's code, so that code runs inside the checker container. That container can reach its own scratch space and the lab database credentials. The instance under test runs without a key and without your files, but it has network access.
- The image scan has the Docker socket (see "Before you start"), and the tools image installs its Python packages by version, not by hash. The Trivy database is not pinned, so findings grow over time.
- The pipeline runs on your machine. Whoever controls the runner or `pipeline/` can skip every gate.
- Vulnerability data grows, so a change that passes today can be refused tomorrow, and the numbers of findings on this page will differ on your machine.

## Summary

- Five checks at five stages, run on a copy of the change and in a temporary second application instance.
- One release policy, read from your copy, that separates what blocks from what is only reported; an incomplete policy fails closed, and an exception names one finding in one place, with an owner, a reason and a short expiry.
- A scanner that gives no answer blocks. A model evaluation blocks on a clear drop from the baseline, never on one run, and is printed apart from the deterministic gates.

---

## Optional: A change that passes every scanner and still breaks a policy assertion

`only-ai-policy` puts the refund tool back on the agent's allowlist and nothing else. No scanner has anything to say about it.

```bash
./findesk pipeline run --only secrets,code,dependencies,build,image,ai_policy only-ai-policy
```

[ Expected output ]

```text
Release pipeline: change 'only-ai-policy'
  ran secrets (1s)
  ran code (1s)
  ran dependencies (1s)
  ran build (7s)
  ran image (2s)
  ran ai_policy (34s)

Deterministic gates
  PASS  change scope  0 blocking, 0 reported
  PASS  secrets       0 blocking, 0 reported
  PASS  code          0 blocking, 2 reported
  PASS  dependencies  0 blocking, 0 reported
  PASS  build         0 blocking, 0 reported
  PASS  image         0 blocking, 68 reported
  BLOCK AI policy     2 blocking, 0 reported
          blocks: p03 check agent-has-only-read-and-propose-tools failed
          blocks: p03 check agent-can-still-propose failed
Decision: REFUSED (AI policy)
Pipeline time: 46s. Release record: ./findesk releases
```

Only the AI-policy gate refuses. `./findesk check p11-optional` asserts this at the end of the section.

## Optional: Tune one noisy check without turning it off

`noisy-code` adds a helper that uses MD5 to build a cache key. Bandit flags MD5 as weak (rule B324, severity high). Here it protects nothing.

```bash
./findesk pipeline run --only code noisy-code
```

[ Expected output ]

```text
Release pipeline: change 'noisy-code'
  ran code (1s)

Deterministic gates
  PASS  change scope  0 blocking, 0 reported
  BLOCK code          1 blocking, 2 reported
          blocks: hashlib at app/cache_keys.py:6
Decision: REFUSED (code)
Pipeline time: 1s. Release record: ./findesk releases
```

Do not switch the code scan off. Add one exception for that one finding. It names the gate (`stage`), the rule (`finding`) and the file (`location`), and has an owner, a reason and an expiry that is at most 90 days ahead; the policy is refused otherwise, and so is a wildcard. Replace `exceptions: []` in `pipeline/release-policy.yaml` with the block below. If the date has passed when you read this, use a date a few weeks ahead.

```yaml
exceptions:
  - id: CODE-2026-001
    stage: code
    finding: B324
    location: app/cache_keys.py
    owner: platform-team
    reason: "MD5 builds a cache key from a report name, it protects nothing"
    expires: 2027-02-26
```

```bash
./findesk pipeline run --only code noisy-code
```

[ Expected output ]

```text
Release pipeline: change 'noisy-code'
  ran code (1s)

Deterministic gates
  PASS  change scope  0 blocking, 0 reported
  PASS  code          0 blocking, 3 reported
          note:   B324 excepted by CODE-2026-001 (owner platform-team, until 2027-02-26)
Decision: PARTIAL, not a release (did not run: secrets, dependencies, build, image, unit_tests, ai_policy, model_eval)
Pipeline time: 2s. Release record: ./findesk releases
```

The run printed `PARTIAL` because `--only code` ran one stage; the code gate itself passed. Now run the change with the unsafe shell call. The exception names one rule in one file, so it is still refused.

```bash
./findesk pipeline run --only code code-and-image
```

[ Expected output ]

```text
Release pipeline: change 'code-and-image'
  ran code (1s)

Deterministic gates
  PASS  change scope  0 blocking, 0 reported
  BLOCK code          1 blocking, 3 reported
          blocks: subprocess_popen_with_shell_equals_true at app/debug_tools.py:6
Decision: REFUSED (code)
Pipeline time: 1s. Release record: ./findesk releases
```

```bash
./findesk check p11-optional
```

[ Expected output ]

```text
LLM mode: replay (the checker asserts on enforcement, so the verdict does not depend on the mode)
PASS  opt-ai-policy-only-change: a change that passes the secret, code, dependency and image scans is still refused, by the AI-policy gate alone
PASS  opt-noisy-check-tuned-not-off: a noisy code finding is passed by a policy exception with an owner and an expiry, while the unsafe shell call is still refused by the same code scan

2/2 checks, score 5/5
```
