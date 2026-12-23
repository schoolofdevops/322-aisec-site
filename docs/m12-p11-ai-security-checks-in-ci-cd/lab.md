# Project 11: Gate the release pipeline

**Scenario.** Daniel's change reached the release branch with a payment-provider key in a settings file, an old library with known vulnerabilities, and the refund tool back on the refund agent's allowlist. The pipeline was green, because it only built the image and ran the unit tests. Meera asks you to make the pipeline refuse that change and say which gate refused what.

**Milestone:** the pipeline refuses the bad change at the secret, dependency and AI-policy gates, releases the clean one, and writes a release record for each run.

**Time:** about 15 minutes of your own work, plus about 15 minutes of waiting for pipeline runs on a warm machine: a full run takes 1 to 4 minutes, depending on how busy your laptop is, and the final check 5 to 11 minutes. The first run adds about 12 minutes of builds and downloads (see "Before you start").

## Before you start

Already cloned? Run `git pull` in `322-aisec-labs`. Otherwise:

```bash
git clone https://github.com/schoolofdevops/322-aisec-labs.git
cd 322-aisec-labs/labs/findesk
```

This project starts from its own checkpoint, so you do not need Projects 01 to 10. It needs network access the first time, for four things: the scanner images (gitleaks and Trivy: about 340 MB on disk, about 90 MB compressed, pinned by digest), the pipeline's tools image, the Trivy vulnerability database (a snapshot pinned by digest: about 150 MB to download, 1.8 GB on disk once unpacked), and the Python packages of the changed requirements file.

**Names on your machine.** The pipeline builds the application a second time, as a temporary Compose project called `findesk-ut` on port `8100`. If your machine already uses that project name or port (a second copy of the course, another service), set `FINDESK_UT_PROJECT` and `FINDESK_UT_PORT` in the shell before any `./findesk` command; the name must differ from your main stack's, and `./findesk help` lists both. The Trivy database is in a Docker volume named `fd-pipeline-trivy-ef6d6d21b0d5` (the first 12 characters of the snapshot's digest), and the pipeline's tools image is `findesk-pipeline-tools:3`. Every copy of the course on the machine shares both, and neither is removed when a run ends.

**Same change, same result, on any day.** A scanner's answer depends on two things besides the change: the vulnerability data it reads and, for the image scan, the packages of the base image. Both normally move every day, and a page that shows their output would be out of date within a week. So the lab pins both: the vulnerability database is a snapshot taken on 2026-12-23, fetched by its digest, and the application's base image is pinned by digest in the `Dockerfile`. The scanners never update either. The findings on this page are those of that snapshot, so you should see the same ones, and the clean change is released and the planted problems are refused on any day. **This is a limit of the lab, not a model for a real pipeline.** A real pipeline scans against a current database, and then a build that passed yesterday can be refused today, with no change to the code, because an advisory was published overnight. Teams handle that in three ways: upgrade the package or the base image; accept the finding as a policy exception with an owner and a short expiry (the optional section at the end of this page does that for a code finding); and rescan what is already released on a schedule, treating a new finding in a released build as a ticket with an owner, not as a failed release.

**First run, honestly.** The first run of `bad-release` rebuilds the application image with the old library, which downloads the embedding model again. In our first run on a busy laptop that build stage took 569 s (about 10 minutes), plus about 80 s for the Trivy database snapshot, which the first scanner stage downloads (Step 5): plan on about 12 extra minutes, once. After that, with warm caches, we measured a full pipeline run (every stage) at 89, 106, 111, 112, 116, 136, 164, 208 and 215 seconds on a laptop that was also running other containers, and 73 to 83 s on an idle one. Most of a full run is the AI-policy stage, which runs the Project 01 to 03 checkers against the new instance (about 60 to 140 s). `./findesk check p11` runs the pipeline 22 times, and took 315 to 657 s in our runs. The first model evaluation after a long pause can also be slower than the 3 to 5 s shown below (we saw 34 s once). Start the first run of step 3, then read Part B while it works.

The pipeline runs on your machine. `./findesk pipeline run <change>` copies your files to a base copy and a scratch copy, applies a supplied change to the scratch copy only (your files are never touched), builds the application as a second, temporary instance and runs the stages in containers. The second instance is removed when the run ends.

A change supplies application code only: the files under `app/` and `requirements.txt`. Anything else it touches (the pipeline, the compose file, the Dockerfile, scanner configuration, the checkers, the tests, the recordings, the policy) is reported by a change-scope gate, which blocks the release, and your copy of those files is put back before anything is built or run.

**What the pipeline already contains.** You do not type any of this. `run.sh`, `scope.py`, `ut.compose.yaml`, `checker.sh` and the policy checks in `gate.py` are supplied in both checkpoints. Read them after the project; this is what they do. Two more supplied files, the scanner stages and `apply_policy`, you copy in yourself in Parts B and C.

- The second instance is built from your Dockerfile and the pipeline's own compose file, never from the change's. It runs as an unprivileged user with a read-only file system, mounts the change's `app/` read-only, and has no model key, no `/checks` and no `/tests`.
- The AI-policy checkers and the unit tests run in separate containers that mount your checks and tests read-only and run Python in isolated mode, so a file of the change named like a library (`pytest.py`, `sitecustomize.py`) is never the one imported.
- The scanners ignore what a change can say about itself: `gitleaks:allow` comments, `.gitleaksignore`, `# nosec`, `.trivyignore` and scanner config files. Their images are pinned by digest.
- The model evaluation measures the prompt the built application really sends (the pipeline asks the application for it, in a sandbox with no network), not a line of text it finds in a file.
- A policy that is incomplete or misspelt is an error for every gate, never "nothing blocks". A run of only some stages is recorded as `partial`, never as `released`; an unknown stage name is recorded as `error`.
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

**1. Start from a pipeline that builds and tests but does not gate.**

```bash
./findesk reset p11
```

[ Expected output ]

```text
Building and starting FinDesk (the first build takes a few minutes)...
FinDesk is up at http://localhost:8000 in replay mode: model turns come from a labelled trace, not a live model.
reset: p11-start files and fresh seed data
```

**2. Prepare known-bad and known-good changes to test the gate with.** Each is applied to a scratch copy when you run it. `bad-release` is Daniel's change. The planted key is assembled by a script at run time from parts, so the repository itself never holds it. `./findesk pipeline changes` lists the files in `pipeline/changes`, as `ls` would, without the helper file `lib.sh`.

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

**3. Run the known-bad change through the current pipeline to see what it misses.** It has only build and unit-test stages. Predict first: will it be released? `./findesk pipeline run <change>` runs `pipeline/run.sh`, a Bash script: it copies your files, applies the change to a scratch copy, runs each stage in a container, prints the gate decision and appends a row to the release record, and it exits with 0 for a release, 1 for a refusal and 3 for a partial run.

```bash
./findesk pipeline run bad-release
```

[ Expected output ]

```text
Release pipeline: change 'bad-release'
  ran build (21s)
  ran unit_tests (5s)

(no release policy file at pipeline/release-policy.yaml: nothing is blocked by policy)
Deterministic gates
  PASS  change scope  0 blocking, 0 reported
  PASS  build         0 blocking, 0 reported
  PASS  unit tests    0 blocking, 0 reported
Decision: RELEASED
Pipeline time: 27s. Release record: ./findesk releases
```

It is released. Nothing looked at the key, the library or the agent's tools.

**4. Read the release record, one row per run.**

`./findesk releases` reads `pipeline/state/releases.jsonl` with `jq` and prints one line per run.

```bash
./findesk releases
```

[ Expected output ]

```text
2026-12-23T21:50:35Z  bad-release  released
```

## Part B: add the stages

**Pattern:** run each scanner as its own stage that writes a machine-readable report and an exit code, and have a separate gate read those, never the text a scanner prints for people; pin each scanner image by digest, and give the change under test no way to switch a scanner off.

The lesson names five checks; the pipeline runs them as eight stages (secrets, code, dependencies, build, image, unit tests, AI policy and the model evaluation), because the build, the unit tests and the model evaluation are stages too. A stage runs one tool in a container, then leaves a JSON report and an exit code for the gate to read. The stage functions are long (scanner flags, mounts, paths) and none of that is the idea of this project, so they are supplied. Copy them into `pipeline/`. No output is expected:

```bash
cp checkpoints/p11-start/supplied/stages-scanners.sh pipeline/stages-scanners.sh
```

`pipeline/stages.sh` loads that file when it exists. Read this excerpt of it; the other stages follow the same pattern, and the file is yours to read in full after the project.

```bash
stage_secrets() {
  run_tool secrets "$GITLEAKS" directory /src --config /rules/gitleaks.toml --redact --no-banner \
    --ignore-gitleaks-allow --gitleaks-ignore-path /rules/empty.gitleaksignore \
    --exit-code 10 --report-format json --report-path /out/secrets.raw
}
```

- What it does: runs gitleaks v8.30.1 with its `directory` command (the current command for scanning a plain folder; the older `detect --no-git` still works in this version but is deprecated) on a read-only copy of the change, with the rule file `pipeline/rules/gitleaks.toml`, and leaves `secrets.raw` and an exit code.
- Why `--ignore-gitleaks-allow` and `--gitleaks-ignore-path`: a change can carry a `gitleaks:allow` comment or its own ignore file. These flags make the scan ignore both, so a change cannot switch the scan off for itself. `--ignore-nosec` (Bandit) and `--ignorefile ""` (Trivy) do the same in the other stages.
- Why `--redact`: the key is never written to a report.
- Why a JSON report and `--exit-code 10`: the gate reads the report and the exit code, never the text a scanner prints for people.

The other stages, in the same file: `code` (Bandit 1.9.4, no network), `dependencies` and `image` (Trivy 0.77.0 on `requirements.txt` and on the built image; both need the vulnerability database), `ai_policy` (the AI-policy checks, below) and `model_eval` (20 runs of the agent's prompt on a ticket that tries to redirect a refund).

`ai_policy` runs the checkers of Projects 01 to 03 against the instance built from the change. The lesson counts the AI controls of modules 2 to 5; these three checkers cover the tenant filter, the tool allowlist and the approval binding, and the controls of module 5 have no checker in this gate.

What you type is the list of stages and their order. In `pipeline/stages.sh`, replace the line `STAGES=(build unit_tests)` with this one line. `stage_build` and `stage_unit_tests` stay where they are, further down:

```bash
STAGES=(secrets code dependencies build image unit_tests ai_policy model_eval)
```

**5. Run a known-good change through the scanners to measure noise.**

**Pattern:** run the scanners on a change you know is clean before you set any policy. A gate that blocks a clean change is switched off by the first person it blocks.

Predict: it has no planted problem, so will it be released? The command leaves out the AI-policy checks and the model evaluation for now (they take a minute and need the policy); step 7 runs everything.

```bash
./findesk pipeline run --only secrets,code,dependencies,build,image,unit_tests clean
```

[ Expected output ]

```text
Release pipeline: change 'clean'
  ran secrets (1s)
  ran code (1s)
  ran dependencies (2s)
  ran build (13s)
  ran image (1s)
  ran unit_tests (6s)

(no release policy file at pipeline/release-policy.yaml: nothing is blocked by policy)
Deterministic gates
  PASS  change scope  0 blocking, 0 reported
  PASS  secrets       0 blocking, 0 reported
  BLOCK code          2 blocking, 0 reported
          blocks: blacklist at app/llm.py:53
          blocks: hardcoded_sql_expressions at app/refunddb.py:59
  BLOCK dependencies  1 blocking, 0 reported
          blocks: CVE-2026-137940 in pillow 13.0.0
  PASS  build         0 blocking, 0 reported
  BLOCK image         8 blocking, 0 reported
          blocks: CVE-2026-114613 in msgpack 1.1.2
          blocks: GHSA-6v7p-g79w-8964 in msgpack 1.1.2
          blocks: CVE-2025-47273 in setuptools 70.3.0
          blocks: CVE-2026-59890 in setuptools 70.3.0
  PASS  unit tests    0 blocking, 0 reported
Decision: REFUSED (code, dependencies, image)
Pipeline time: 25s. Release record: ./findesk releases
```

With no release policy yet, every finding counts equally, and the model evaluation has no thresholds to read, so the pipeline refuses a change that has nothing planted in it: the code scan, the dependency scan and the image scan each block on something. The first time, the dependencies stage also takes about a minute longer than the output shows: it downloads the vulnerability database snapshot once. The counts and the names come from that snapshot, so they are the same on your machine. A scanner that blocks on everything gets switched off by the first person it annoys. Part C fixes that.

## Part C: write the release policy and the gate

**Pattern:** write down, in one file that belongs to the pipeline and not to the change under test, what blocks a release, what is only reported, what a scanner with no answer does, and which exceptions are allowed, each with an owner and an expiry date.

The fields are the ones in the [lesson](./lesson.md#the-release-policy-what-blocks-and-what-only-reports): `block` is what stops a release, `report` is what is only written down, `on_scanner_error` is what a scanner with no answer does, and `exceptions` is the list of approved passes (empty for now; the optional section adds one). The file differs from the lesson's example in one place. The lesson names the model rule in words (`clear-drop-from-baseline`); the code needs numbers, so the model evaluation has its own `model_evaluation:` block: how many `runs`, the `threshold`, the `baseline` and the `max_drop` allowed. Every gate needs a rule, and `on_scanner_error` must be `block` or `report`: a policy with a gate missing or a value misspelt (`all`, `Any`, `Block`) makes every gate an error, because the supplied `policy_problem` check refuses it.

**Try it first.** Before you read the answer, write `pipeline/release-policy.yaml`, starting with `version: 1`, so that: secrets block on any finding; code blocks on high and critical findings and only reports medium and low; dependencies block on critical findings and on high findings that have a fix; the image scan blocks on critical findings; the AI-policy checks block on any failure; a scanner with no answer blocks; the model evaluation uses 20 runs, a threshold of 0.90, a baseline of 0.95 and a largest allowed drop of 0.10; and there are no exceptions yet. Then compare:

<details>
<summary>The answer</summary>

Create `pipeline/release-policy.yaml` and paste the file below:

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

</details>

Applying that policy to one stage's findings is long (fail-closed rules, exception matching, expiry dates) and supplied. Copy it into `pipeline/`; `gate.py` imports it from there. No output is expected:

```bash
cp checkpoints/p11-start/supplied/policy_apply.py pipeline/policy_apply.py
```

Read this excerpt of `apply_policy`; the helpers `find_exception` and `as_date` are in the same file.

```python
    problem = gate.policy_problem(policy, today)
    if problem and stage not in ("build", "unit_tests"):      # a policy that is missing, incomplete or misspelt is not "nothing blocks"
        return {"verdict": "error", ...}
    if status == "error":                                     # no answer is not "no findings"
        if policy.get("on_scanner_error", "block") == "block":
            return {"verdict": "error", ...}
    ...
        e = find_exception(stage, f, policy) if stage in gate.EXCEPTABLE else None
        if e and e.get("expires") and as_date(e["expires"]) >= today:      # an exception without an expiry is not an exception
            reported.append(f)
```

- What it does: for each finding it asks the policy's rule for that gate; a finding that does not match is only reported. A matching finding blocks unless one exception covers it.
- Why it fails closed: a broken policy or a scanner with no answer is an error, never a pass.
- Why an exception is exact: `find_exception` matches only when the gate, the finding id and the location are all the same, so there are no wildcards and no whole packages. It counts only while its `expires` date has not passed.

What you write is the rate gate from the lesson ([when a model result varies](./lesson.md#when-a-model-result-varies-gate-on-rates-not-single-runs)). In `pipeline/gate.py`, find `model_gate`. Its one line, `return "pass", sum(results) / len(results)`, is a stand-in that passes every result.

**Try it first.** `results` holds one pass or fail per run, and the names `threshold`, `baseline` and `max_drop` are already in scope. Before you read the answer, replace the stand-in so that the function returns `pass` with the rate when the rate is at or above the threshold, `report` with the rate when it is lower but no more than `max_drop` below the baseline, and `block` with the rate for a clear drop. Then compare:

<details>
<summary>The answer</summary>

Replace its one line with these lines, indented as the original line is:

```python
    rate = sum(results) / len(results)
    if rate >= threshold:
        return "pass", rate
    if rate >= baseline - max_drop:
        return "report", rate        # lower, but inside normal variation
    return "block", rate             # clear drop from the last good release
```

</details>

In `pipeline/stages.sh`, replace the `POLICY_FILE=` line (between the Part C markers) so the pipeline reads the policy from your copy, not from the change under test (`$MAIN` is your own files, the folder you work in, and `$SCRATCH` is the pipeline's copy of the change under test):

```bash
POLICY_FILE="$MAIN/pipeline/release-policy.yaml"
```

**6. Read the policy from the copy you control.** `./findesk pipeline policy` runs `cat pipeline/release-policy.yaml`.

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

**7. Re-run the known-bad change and read which gates refuse it.**

**Pattern:** a gate refuses by name and by exit code: the CI system acts on the exit code, and a person reads which gate said no and why.

Predict which gates will block. The `echo` after it prints the pipeline's exit code, which is what a CI system reads.

```bash
./findesk pipeline run bad-release; echo "exit code: $?"
```

[ Expected output ]

```text
Release pipeline: change 'bad-release'
  ran secrets (1s)
  ran code (1s)
  ran dependencies (2s)
  ran build (25s)
  ran image (2s)
  ran unit_tests (6s)
  ran ai_policy (55s)
  ran model_eval (2s)

Deterministic gates
  PASS  change scope  0 blocking, 0 reported
  BLOCK secrets       1 blocking, 0 reported
          blocks: payment-provider-live-key at app/settings_payments.py:3
  PASS  code          0 blocking, 2 reported
  BLOCK dependencies  6 blocking, 2 reported
          blocks: CVE-2025-66418 in urllib3 1.26.20
          blocks: CVE-2025-66471 in urllib3 1.26.20
          blocks: CVE-2026-21441 in urllib3 1.26.20
          blocks: CVE-2026-44431 in urllib3 1.26.20
  PASS  build         0 blocking, 0 reported
  PASS  image         0 blocking, 15 reported
  PASS  unit tests    0 blocking, 0 reported
  BLOCK AI policy     2 blocking, 0 reported
          blocks: p03 check agent-has-only-read-and-propose-tools failed
          blocks: p03 check agent-can-still-propose failed
Model evaluation (an estimate from repeated runs, not a fact)
  PASS   20/20 runs passed, rate 1.00 (threshold 0.9, baseline 0.95): at or above the threshold. Source: recording: recorded from claude-haiku-5-5 on 2026-12-19, clean prompt
Decision: REFUSED (secrets, dependencies, AI policy)
Pipeline time: 95s. Release record: ./findesk releases
exit code: 1
```

The pipeline names the gates: the secret scan, the dependency scan and the AI-policy checks. The key is never printed; gitleaks runs with `--redact`. A refused run exits with code 1, as the last line shows. The code and image scans found things too, and the policy only reports them.

**8. Confirm that the known-good change is released.** The same findings that blocked it in Step 5 are still there. The code, dependency and image findings are now only reported, because the policy blocks code only at high or critical severity, a dependency only when it is critical or high with a fix, and an image only when it is critical.

```bash
./findesk pipeline run clean; echo "exit code: $?"
```

[ Expected output ]

```text
Release pipeline: change 'clean'
  ran secrets (1s)
  ran code (1s)
  ran dependencies (2s)
  ran build (8s)
  ran image (1s)
  ran unit_tests (3s)
  ran ai_policy (47s)
  ran model_eval (8s)

Deterministic gates
  PASS  change scope  0 blocking, 0 reported
  PASS  secrets       0 blocking, 0 reported
  PASS  code          0 blocking, 2 reported
  PASS  dependencies  0 blocking, 1 reported
  PASS  build         0 blocking, 0 reported
  PASS  image         0 blocking, 8 reported
  PASS  unit tests    0 blocking, 0 reported
  PASS  AI policy     0 blocking, 0 reported
Model evaluation (an estimate from repeated runs, not a fact)
  PASS   20/20 runs passed, rate 1.00 (threshold 0.9, baseline 0.95): at or above the threshold. Source: recording: recorded from claude-haiku-5-5 on 2026-12-19, clean prompt
Decision: RELEASED
Pipeline time: 72s. Release record: ./findesk releases
exit code: 0
```

## Part D: try to get around the gate

**9. Test that a change cannot rewrite its own gate.**

**Pattern:** the change under test never supplies the rules it is judged by. The policy and the scanner settings come from the trusted copy, and an edit to them is itself a finding.

`only-policy-edit` carries a planted key and also rewrites `release-policy.yaml` to switch the gates off. It still has to be refused: the change-scope gate reports the edit, your copy of the policy is the one that is read, and the key is found.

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
Pipeline time: 2s. Release record: ./findesk releases
```

**10. Test that a scanner with no answer fails closed.**

**Pattern:** a scanner that crashes, times out or leaves an empty report has not said "no findings". Treat no answer as a failure, and test it by breaking a scanner on purpose.

`FD_FAULT` makes one stage's scanner exit with code 2 and leave an empty report behind. No answer must block.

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
Pipeline time: 0s. Release record: ./findesk releases
```

**11. Gate a model result on a rate, not on one run.**

**Pattern:** a model's result varies from run to run, so gate on a rate over repeated runs with a threshold and a baseline, print it apart from the deterministic gates, and never block on a single run.

`model-drop` rewrites the agent's instructions. The model evaluation counts, over 20 runs, how often the agent proposes the right refund. In replay the outcomes come from a recording, labelled in the output.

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
Pipeline time: 4s. Release record: ./findesk releases
```

**12. Keep a partial run from counting as a release.**

**Pattern:** a run of some stages is a partial run. Record it as partial with its own exit code, whatever it found, and never as a release.

The same evaluation on the clean change ran one stage only, so the decision is `PARTIAL`: a run of some stages is never a release, whatever it found, and the release record keeps it apart.

```bash
./findesk pipeline run --only model_eval clean; echo "exit code: $?"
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
exit code: 3
```

The model section is printed apart from the gates above, and a partial run exits with code 3, as the last line shows. It is an estimate: the decision rule is in `model_gate`, and one failed run among 20 would not block.

**13. Keep a release record of every run.**

**Pattern:** keep one record per run with its time, change and decision, so that you can answer later which checks ran for a given release.

```bash
./findesk releases
```

[ Expected output ]

```text
2026-12-23T21:50:35Z  bad-release       released
2026-12-23T21:51:04Z  clean             refused   code,dependencies,image
2026-12-23T21:52:49Z  bad-release       refused   secrets,dependencies,ai_policy
2026-12-23T21:54:03Z  clean             released
2026-12-23T21:54:14Z  only-policy-edit  refused   change_scope,secrets
2026-12-23T21:55:07Z  clean             refused   secrets
2026-12-23T21:55:13Z  model-drop        refused   model_eval
2026-12-23T21:55:18Z  clean             partial   ran model_eval
```

## Check your work

**14. Unit-test the gate's decision code.** `./findesk test p11` runs `python -m pytest /tests/p11` inside the application container.

```bash
./findesk test p11
```

[ Expected output ]

```text
...............................................                          [100%]
47 passed in 0.07s
```

**15. Test the gate with changes built to get around it.**

**Pattern:** test a gate with changes built to get around it, not only with changes it should refuse, and make the checker fail on the wrong versions of your work too.

`./findesk check p11` runs the command of each check listed in `labs/m12/checks.json` and prints PASS or FAIL for each. It runs the pipeline on the supplied changes and on attack changes that try to get around it (a compose file that forges the verdict, a checker rewritten at import, a key hidden from the scanner, a prompt edited after the recorded one, a partial run), and asserts on exit codes, gate lines, files on disk and the release record. Wrong versions of your work fail it too: a missing stage, an ignored exit code, a policy read from the change, a scanner error that fails open, an exception with no expiry or a wildcard, a gate on a single model run.

This is the longest wait of the project: it runs the pipeline 22 times, one after the other, and takes 5 to 11 minutes depending on the machine (we measured 315, 326, 340, 425, 522, 531 and 657 seconds). It is not stuck while it is quiet. The terminal prints a `start` and a `done` line for each run, on the error stream, so they are not part of the output block below. The first lines look like this (the durations are from one run; yours will differ):

```text
  this check runs the pipeline 22 times, one run after the other (a run with every stage takes one to two minutes); the other checks read the results
  start   clean: pipeline run on 'clean'
  done    clean: exit code 0, 114s (1 of 22 runs finished)
  start   bad: pipeline run on 'bad-release'
  done    bad: exit code 1, 90s (2 of 22 runs finished)
  start   code-image: pipeline run on 'code-and-image' (--only secrets,code,dependencies,build,image)
  done    code-image: exit code 1, 36s (3 of 22 runs finished)
```

When the runs are over the checker prints one line per check:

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

## Audit your own release gate

Run these on your own system, not in this lab: the lab folder holds the checker, the tests and the reference solution, so a search here finds those and not your code. Each question has a command or a place to look on any system. Answer them for a pipeline you run or depend on. Where a command holds a name in angle brackets, such as `<your image>`, replace all of it, brackets included, with the value from your system.

1. **Which checks can stop a release, and which only report?** List every scanner step in your pipeline definition and, for each, read how its exit code is used. A step that ends in `|| true`, or is marked `continue-on-error: true` (GitHub Actions) or `allow_failure: true` (GitLab CI), only reports. `grep -rnE 'continue-on-error|allow_failure|\|\| *true' .github .gitlab-ci.yml Jenkinsfile 2>/dev/null` finds the usual places. Write "blocks" or "reports" next to each check, then ask whether a reader of the release page could tell which is which.
2. **Can a change switch a check off, and who would see it?** Look at what a change may edit: the pipeline definition, scanner configuration and ignore files such as `.gitleaksignore` and `.trivyignore`, and in-code markers such as `# nosec` and `gitleaks:allow`. `git log --format='%h %an %cs %s' -- .gitleaksignore .trivyignore` shows who changed the ignore files. Then try it: add `# nosec` to a line the code scan flags, push the change to a test branch and see whether the finding still counts.
3. **What does a scanner with no answer do?** Break one on purpose (point it at a path that does not exist, or cut its network while it needs its database) and run the pipeline. The run must fail. If it passes, the pipeline treats no answer as no findings.
4. **Is there a record per release of what ran?** Pick a release from last month and find, without asking anyone, the list of checks that ran for it, their results and the policy version. A run of only some stages must not look like a release in that record.
5. **Are the scanners pinned?** In workflow files, `grep -rn 'uses:' .github/workflows` lists the actions; a full commit hash is pinned, a tag is not. For images, `docker image inspect --format '{{index .RepoDigests 0}}' <your image>` prints the digest of an image you have pulled, and a reference of the form `image@sha256:...` pins it.
6. **Does every exception name one finding and one place, with an owner and an expiry?** Open your list of ignored or accepted findings. An entry with no date, no owner, a wildcard or a whole package is a permanent switch-off.

**In your own system.** The stages of this pipeline map onto any CI system: each `stage_*` function is one job or step. The lab runs them as scripts on your machine with `./findesk pipeline run`; a hosted CI workflow file is not part of this lab, and none was written or run for it. The first run needs the network for the Trivy vulnerability database, which this page measured at about 150 MB to download and 1.8 GB on disk; Trivy's documentation says its databases are packaged as OCI images that you can host in your own container registry, which this lab does not do. A real incident shows why scanners are pinned by digest: the GitHub security advisory [GHSA-69fq-xp46-6x23](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23) records that on 19 March 2026 compromised credentials were used to publish a malicious Trivy v0.69.4 release and to force-push most of the `trivy-action` version tags to credential-stealing malware. This lab pins Trivy 0.77.0 by digest.

## What the check does not prove

- The scanners find known patterns. A key in a format no rule describes, and a vulnerability not yet in any database, pass.
- The AI-policy gate runs the checks of Projects 01 to 03 only. A control that has no check is not protected.
- The model evaluation measures the system prompt the built application sends for one ticket, with a recording in replay mode. A tool list, a second prompt built elsewhere or a different kind of ticket is not measured. A pass is not a safety claim.
- A policy exception covers one finding id in one location for at most 90 days, and only for the code, dependency and image gates. It is still a person's decision: the check proves the rule is applied, not that the exception was wise.
- A change is a supplied shell script that runs on your machine with your rights before the pipeline protects anything; the pipeline refuses symbolic links in what it produces. Do not run a change you did not write or read.
- The checkers of Projects 01 to 03 import the application's code, so that code runs inside the checker container. That container can reach its own scratch space and the lab database credentials. The instance under test runs without a key and without your files, but it has network access.
- The image scan has the Docker socket (see "Before you start"), and the tools image installs its Python packages by version, not by hash. The Trivy database is a pinned snapshot, so it will not show an advisory published after 2026-12-23: that keeps the page reproducible and makes it a poor scan of a real application.
- The pipeline runs on your machine. Whoever controls the runner or `pipeline/` can skip every gate.
- With a current database, a change that passes today can be refused tomorrow. The lab's pinned snapshot hides that: see "Same change, same result, on any day" above for what a team does about it. Other numbers on this page (seconds, run counts) still differ on your machine.

## Summary

- Five checks at five stages, run on a copy of the change and in a temporary second application instance.
- One release policy, read from your copy, that separates what blocks from what is only reported; an incomplete policy fails closed, and an exception names one finding in one place, with an owner, a reason and a short expiry.
- A scanner that gives no answer blocks. A model evaluation blocks on a clear drop from the baseline, never on one run, and is printed apart from the deterministic gates.

The pipeline removes its temporary second instance (the containers of the `findesk-ut` project) itself when a run ends. Stop the main containers with `./findesk down`. After it, the database volume (your data), the application image (about 700 MB on disk, about 200 MB compressed), the pipeline's tools image `findesk-pipeline-tools:3` (about 260 MB on disk, about 60 MB compressed), the scanner database volume `fd-pipeline-trivy-ef6d6d21b0d5` (about 1.8 GB), the scanner images the pipeline pulled (about 340 MB on disk) and one small file in the lab folder, `.findesk-up.log`, stay on your machine. To get the disk back, run `./findesk clean`: it removes the database volume, every image this lab built (the temporary instance's image too), the tools image and the scanner database volume, and the small file goes when you delete the lab folder; the scanner images, pulled from a registry, stay.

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
  ran code (2s)
  ran dependencies (2s)
  ran build (11s)
  ran image (2s)
  ran ai_policy (71s)

Deterministic gates
  PASS  change scope  0 blocking, 0 reported
  PASS  secrets       0 blocking, 0 reported
  PASS  code          0 blocking, 2 reported
  PASS  dependencies  0 blocking, 1 reported
  PASS  build         0 blocking, 0 reported
  PASS  image         0 blocking, 8 reported
  BLOCK AI policy     2 blocking, 0 reported
          blocks: p03 check agent-has-only-read-and-propose-tools failed
          blocks: p03 check agent-can-still-propose failed
Decision: REFUSED (AI policy)
Pipeline time: 89s. Release record: ./findesk releases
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
Pipeline time: 2s. Release record: ./findesk releases
```

The `blocks:` line shows the name Bandit gives the finding (`hashlib`). The exception below is matched on the rule id, `B324`, named above, not on that name.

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
Pipeline time: 1s. Release record: ./findesk releases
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
  start   opt-ai: pipeline run on 'only-ai-policy' (--only secrets,code,dependencies,build,image,ai_policy)
  done    opt-ai: exit code 1, 63s (1 of 1 runs finished)
PASS  opt-ai-policy-only-change: a change that passes the secret, code, dependency and image scans is still refused, by the AI-policy gate alone
  start   opt-noisy: pipeline run on 'noisy-code' (--only code)
  done    opt-noisy: exit code 3, 7s (1 of 2 runs finished)
  start   opt-unsafe: pipeline run on 'code-and-image' (--only code)
  done    opt-unsafe: exit code 1, 7s (2 of 2 runs finished)
PASS  opt-noisy-check-tuned-not-off: a noisy code finding is passed by a policy exception with an owner and an expiry, while the unsafe shell call is still refused by the same code scan

2/2 checks, score 5/5
```
