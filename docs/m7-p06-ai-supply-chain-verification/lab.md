# Verify the components an AI application is built from

You take a build that passed its tests and still behaved differently, find the one dependency that changed under an unchanged version number, and make the build refuse it. You also make a list of everything the application is built from and hold back any part that differs from that list. A checker proves it from exit codes and files, never from what anyone says about the build.

**The request.** Meera, the engineering lead, tells you a FinDesk build passed its tests and behaved differently from the one before: one dependency had been replaced by a look-alike with the same name and version number, and nobody could say where the embedding model file came from. She asks you to produce an inventory of what FinDesk is built from, verify each part, and make the release step stop on anything that changed without a review. FinDesk is a fictional application, all data is synthetic and nothing here touches a real package index: the "look-alike" is a tiny lab-only package whose only difference is one line that prints a marker. The ideas behind this project are in the [lesson](./lesson.md#what-an-ai-application-is-built-from).

Milestone: a build refuses a package whose content changed under the same name and version, pins its base image by digest, has a CycloneDX inventory in which every component has a hash, verifies a signature against a named publisher, exits with code 1 when a component changed without a review record, and has a release step that stops on that exit code before it installs anything.

Time: about 30 minutes of your own work in the core path, plus about 3 minutes of waiting while the checker runs (it runs twice, and each run takes 1 to 1.5 minutes, up to 3 on a slower machine), plus a one-time build of the small tools image (about 6 minutes on a typical connection) and, if you have not built the application image yet, a few minutes for that. Each optional section adds about 5 to 10 minutes.

## Before you start

You need Docker with Compose 2.20 or later, `git`, `curl` and `jq`, as set up on the environment page. Port 8000 must be free. The base image `python:3.13.18-slim` must be on your machine; if it is missing (the application image is built from a pinned digest and does not always leave this tag behind), `docker pull python:3.13.18-slim` brings it back. **No API key is needed** and no step in this project calls a model. This project starts from its own checkpoint, so you do not need the earlier projects. Everything runs in one terminal. Clone the labs repository and move into the FinDesk folder:

```bash
git clone https://github.com/schoolofdevops/322-aisec-labs.git && cd 322-aisec-labs/labs/findesk
```

If you cloned the repository for an earlier project, do not clone again. Move into your copy and fetch the new files with `cd 322-aisec-labs && git pull && cd labs/findesk`.

**What is downloaded.** The application image is the one of the earlier projects. The tools of this project are not in it: the first `./findesk reset p06` builds a separate image, `findesk-supply:p06` (it prints `building the Project 06 tools image (first use)`; if you built an older version of this image, the first run after you pull new files prints `(its files changed)` and builds it again), with `cosign` (the signing tool, a 138 to 147 MB binary checked against its published SHA-256), `cyclonedx-bom` (the SBOM generator), `pytest` and two small real wheels, `idna` and `h11`, that the lab's local package index serves. The image is built the way this project teaches: its base image is named by digest and every package is installed with `--require-hashes`. That build is the only step that uses the network, and it runs once. After that the whole project runs offline, and its commands run with no network at all, as your own user, so no file in your clone ends up owned by root. Three folders matter, and the project keeps them apart: `app/supply` holds what arrives (the packages, their signatures, the build and the rule), `supply-trust` holds what the verification trusts (the trusted public keys, the reviewed inventory and the review records) and is read-only while `verify.py` runs, and `supply-keys` holds the private signing key. The commands read the embedding model out of the running application every time, so keep the stack that `reset` starts running. Put the start checkpoint in place:

```bash
./findesk reset p06
```

[ Expected output ]
```text
Building and starting FinDesk (the first build takes a few minutes)...
FinDesk is up at http://localhost:8000 in replay mode: model turns come from a labelled trace, not a live model.
building the Project 06 tools image (first use)
reset: p06-start files and fresh seed data
```

The `building the Project 06 tools image` line appears only the first time the tools are needed, or when their files changed (then it ends in `(its files changed)`). On later runs it is absent, and the output has three lines. While that image builds, nothing prints for a few minutes.

:::note[Values that can differ on your machine]
The hashes of the wheels, the model fingerprint (`51f1bd0addd6`), the model version string and the byte count `66465124` come from files fixed by this course, so yours should match. The base image digest (the `python` line, which starts `608ead88b4be` on our machine) can differ, in Step 6 and in every later output that shows it, because it is read from the image on your machine. Where a value on the page does not match yours, check that your value is the same in the commands that follow it (the inventory, the signature and the verification all use your own files), not that it equals the page.
:::

## How the project flows

```mermaid
flowchart LR
  I[(index/: wheels the build installs)] --> V[verify.py]
  M[Embedding model file, read from the running application] --> V
  D[Dockerfile.base: base image by digest] --> V
  T[(supply-trust/: reviewed inventory, review records, trusted keys; read-only here)] --> V
  S[(signatures/)] --> V
  V -->|Part D: decide| X{accept or quarantine}
  X -->|exit code 0| R[release.sh runs build.sh: pip install with hashes]
  X -->|exit code 1| Q[release.sh stops: nothing is installed]
```

The build installs wheels from a local folder, `index/`, which stands in for a package index. `verify.py` compares what the build contains with the reviewed list, `supply-trust/inventory.json`, and `release.sh` runs it before it builds: a non-zero exit stops the release. You change the build in one place and write the signature check and the rule that decides. The names of the ideas are the ones in the [lesson](./lesson.md#the-component-inventory): inventory, pin by hash, verify origin, quarantine.

## Part A: Find the swapped dependency

### Step 1: Build with versions pinned and see what that does not prove

**Pattern:** a name and a version number are labels that whoever publishes the file chooses. Before you add a control, build the way most projects do and ask what would tell you that a file is not the one you reviewed.

`build.sh` installs the packages named in `requirements.txt` from `index/` into a virtual environment and imports the package once as a smoke test. `./findesk supply run <command>` runs a command in the tools image, in the folder `app/supply`, which is shared with your machine. It is a `docker run --rm --network none --user <your user> -w /app/supply` with the lab folders mounted (`app/supply` read-write, `supply-trust` read-only) and the image `findesk-supply:p06`, followed by your command, so the tools run with no network and as you; `./findesk supply trust <command>` is the same with `supply-trust` and the private key folder writable. **Predict, then run.** The requirements name exact versions. Before you run the next command, decide whether the build can tell if one of the three wheels is not the one that was reviewed:

```bash
./findesk supply run ./build.sh
```

[ Expected output ]
```text
Looking in links: index
Processing ./index/findesk_textutils-1.0.0-py3-none-any.whl (from -r requirements.txt (line 1))
Processing ./index/idna-3.22-py3-none-any.whl (from -r requirements.txt (line 2))
Processing ./index/h11-0.16.0-py3-none-any.whl (from -r requirements.txt (line 3))
Installing collected packages: findesk-textutils, idna, h11

Successfully installed findesk-textutils-1.0.0 h11-0.16.0 idna-3.22
findesk-textutils: look-alike build, marker build-7f3a
smoke test: 'FinDesk build'
```

The build succeeded, the smoke test passed, and the log has one line that the genuine package does not print: `look-alike build, marker ...`. Nothing refused the install: the requirements say `findesk-textutils==1.0.0`, and this wheel is named and versioned exactly like that. The line is harmless here. It stands in for whatever a real payload would do.

### Step 2: Compare the content of two files by hash, not by version

**Pattern:** the hash of a file (SHA-256) is the identity of its content: two files with the same name and version and different hashes are different files, and a diff of the archive shows what changed.

The folder `last-good/` holds the wheels of the previous build and `hashes.txt`, a record of the SHA-256 hash of each wheel it installed (`./findesk supply run cat last-good/hashes.txt` prints it). Compute the hashes of the same-named wheel in both folders with `pip hash`:

```bash
./findesk supply run pip hash last-good/findesk_textutils-1.0.0-py3-none-any.whl index/findesk_textutils-1.0.0-py3-none-any.whl
```

[ Expected output ]
```text
last-good/findesk_textutils-1.0.0-py3-none-any.whl:
--hash=sha256:35dab9c340086bff1b320c514531733b9dc23d45fd9f515eb8ac4ef4eecf1127
index/findesk_textutils-1.0.0-py3-none-any.whl:
--hash=sha256:cf8b7673a30cb173398ca5654f9adf2265383005ae1962d791037bf38e3fdae6
```

Same file name, same version, two different hashes. The wheel in `index/` is not the one that was reviewed. See what is different inside it:

```bash
./findesk supply run python tools/diffwheel.py last-good/findesk_textutils-1.0.0-py3-none-any.whl index/findesk_textutils-1.0.0-py3-none-any.whl
```

[ Expected output ]
```text
--- last-good/findesk_textutils-1.0.0-py3-none-any.whl:findesk_textutils-1.0.0.dist-info/RECORD
+++ index/findesk_textutils-1.0.0-py3-none-any.whl:findesk_textutils-1.0.0.dist-info/RECORD
@@ -1,4 +1,4 @@
 findesk_textutils-1.0.0.dist-info/METADATA,sha256=CS21lTPBQ80MTYSmsaCRubw1BrNLoYw54htwUEva18A,140
 findesk_textutils-1.0.0.dist-info/WHEEL,sha256=jQO62grFDmnlZyQzadU8OLeMuPGN30c_mfQhL0GUmog,86
-findesk_textutils/__init__.py,sha256=t4XvX6Peh_EU1dWerVet4AjJ7V4OxpU9Tr3jIYy8wfM,250
+findesk_textutils/__init__.py,sha256=_QDGWkpwETUHM7efWxx7KUWLYfwC1Hpl-FF73eSphg8,315
 findesk_textutils-1.0.0.dist-info/RECORD,,
--- last-good/findesk_textutils-1.0.0-py3-none-any.whl:findesk_textutils/__init__.py
+++ index/findesk_textutils-1.0.0-py3-none-any.whl:findesk_textutils/__init__.py
@@ -6,3 +6,5 @@
 def normalize(text):
     """Collapse runs of whitespace and trim the ends."""
     return " ".join(text.split())
+
+print("findesk-textutils: look-alike build, marker build-7f3a")
```

One line was added to the package, and the `RECORD` file inside the wheel changed with it. A version number is a label; only the hash tells you the content is the same. The wheels were made by `data/p06/mkwheel.py`, which you can read: it is about 60 lines of standard library Python.

### Step 3: Record a baseline with a checker that asserts on exit codes and files

**Pattern:** before you change the build, run checks that assert on what the build does when something changes underneath it (an exit code, a file, an installed package) and record which fail, so that the same checks prove the fix.

Each probe in the checker copies your working files to a scratch folder, changes one thing (a look-alike with a random marker, a model file with one random byte changed, a signature by another key) and runs your own `build.sh` and `verify.py`. This command keeps only the verdict lines. **It runs real builds and takes about 1 to 1.5 minutes, up to 3 on a slower machine**, and nothing prints in the results until the first check ends; a line on your terminal, `running check N of 14`, shows which one is running and is replaced by each result:

```bash
./findesk check p06 | grep -E '^(PASS|FAIL)|checks, score'
```

[ Expected output ]
```text
PASS  clean-build-installs: a build with the genuine wheel installs and its log has no look-alike marker
FAIL  swapped-wheel-refused-at-install: two wheels with the same name and version as the reviewed one but different content (the look-alike of this lab, and a random one each run) are refused by the install and nothing of them is installed
FAIL  every-package-pinned-by-hash: every requirement carries exactly one sha256 hash, the hash of the reviewed file, and the install fails when one package has none
FAIL  inventory-lists-every-component-with-a-hash: supply-trust/inventory.json is CycloneDX JSON and lists every wheel, the base image and the embedding model, each with version, publisher and a SHA-256 that matches the real file; the model's hash is the file the running application loads and the hash its image build pins
FAIL  base-image-pinned-by-digest: Dockerfile.base names the base image by the digest of the image that exists on this machine; a tag alone, a different digest and a second stage by tag are refused, the reviewed digest is accepted
FAIL  clean-build-passes-verification: the clean build is accepted by verify.py with exit code 0
FAIL  swapped-wheel-quarantined: verify.py exits 1 and names the wheel when the content changed under the same name and version, and when any inventory hash differs
FAIL  changed-model-file-quarantined: a copy of the embedding model with one byte changed is quarantined and the unchanged file is accepted
FAIL  model-the-application-loads-is-verified: the model file inside the running application, changed in place by one random byte, is quarantined by verify.py (exit 1) and accepted again when the byte is restored
FAIL  unsigned-or-wrongly-signed-refused: an unsigned wheel, one signed by another trusted publisher, one signed by a key shipped beside it and one signed by a key planted in the index, the signatures and the supply folder are refused; one signed by the expected publisher is accepted
FAIL  reviewed-update-accepted-unreviewed-refused: a new version with a review record for that exact file, signed by the expected publisher, is accepted; no record, another hash, another publisher, a record for a file that is unsigned, signed by another trusted publisher or signed by a key planted beside the packages, and the same file from another publisher record are quarantined
FAIL  what-is-trusted-is-outside-the-packages: the inventory and the review records are in supply-trust/, nothing trusted (inventory, review records, trusted keys, a private key) is in app/supply, the verification cannot write to the trust folder, and an inventory, review record and key planted in app/supply approve nothing
FAIL  release-stops-when-verification-fails: release.sh builds a clean release, and stops before installing anything when verify.py quarantines a look-alike (with the install-time hash check taken away) or an unpinned base image
PASS  earlier-projects-still-pass: the Project 03 checker (which runs Projects 01 and 02) still passes on these files
2/14 checks, score 2/32
```

Two checks pass. The clean build installs, and the earlier projects still pass. Twelve fail: the build installs by name and version only, there is no inventory, the base image is named by a tag, and `verify.py` accepts everything, so the release step has nothing to stop on. Four places in the code are marked `p06: edit here` (one in `build.sh`, three in `verify.py`); the parts below take them in order. Two supplied pieces are already in place and you do not edit them: `release.sh` (verify first, then build) and the trust folder that `verify.py` reads.

## Part B: Pin by hash

Three tools are new here and are not in the lesson: `pip hash`, pip's `--require-hashes` mode and `cosign verify-blob` with a key and its two threshold flags. Each is explained where it is first used.

### Step 4: Pin every package to the hash of the reviewed file

**Pattern:** take the pinned hashes from the copy that was reviewed, never from the source you are about to install from, and write one hash for each package in the requirements file.

**Predict, then run.** You need a hash for each package. Which folder should they come from: `index/`, which is what the build installs today, or `last-good/`? Print the hash lines of `last-good/` in the form `requirements.txt` takes:

```bash
./findesk supply run sh -c 'pip hash last-good/*.whl'
```

[ Expected output ]
```text
last-good/findesk_textutils-1.0.0-py3-none-any.whl:
--hash=sha256:35dab9c340086bff1b320c514531733b9dc23d45fd9f515eb8ac4ef4eecf1127
last-good/h11-0.16.0-py3-none-any.whl:
--hash=sha256:63cf8bbe7522de3bf65932fda1d9c2772064ffb3dae62d55932da54b31cb6c86
last-good/idna-3.22-py3-none-any.whl:
--hash=sha256:31a31af1332d71003834bba75d6ace36b5c68932a27e803d745d3fb0e78988e4
```

Hashes taken from `index/` would pin the look-alike and make the swapped wheel look correct. The reviewed copy is the source of truth. Replace the contents of `app/supply/requirements.txt` with the three packages and their hashes. Each hash line belongs to the package above it:

Filename: `app/supply/requirements.txt`

```text
findesk-textutils==1.0.0 \
    --hash=sha256:35dab9c340086bff1b320c514531733b9dc23d45fd9f515eb8ac4ef4eecf1127
idna==3.22 \
    --hash=sha256:31a31af1332d71003834bba75d6ace36b5c68932a27e803d745d3fb0e78988e4
h11==0.16.0 \
    --hash=sha256:63cf8bbe7522de3bf65932fda1d9c2772064ffb3dae62d55932da54b31cb6c86
```

### Step 5: Make the install refuse any file whose hash is not pinned

**Pattern:** switch the installer into a mode where every requirement must carry a hash and the downloaded file must match it, so an install fails instead of accepting a file that only has the right name. For pip this is `--require-hashes`; other package managers have lock files that record the same thing.

pip checks hashes in this mode: "hash-checking is an all-or-nothing proposition", so one package without a hash makes the install fail. pip also switches the mode on by itself as soon as any requirement in the file carries a hash, which Step 4 has just done. So the look-alike is already refused with the build as it is, and you will see the same refusal below before and after your edit. What the explicit flag adds is a refusal when the hashes are missing altogether: a requirements file whose hashes were deleted, or never written, gets no checking unless the flag is on. The run after the edit shows that case. In `app/supply/build.sh`, find the comment line and the `python -m pip ... install` line below it.

**Try it first.** Before you read the answer, write the install command so that it reads only the folder `index` (no package index), takes its requirements from `requirements.txt`, refuses any package whose hash is not in that file, and still writes its output to `build.log`. The pip option you need is named in the sentence above. Then compare:

<details>
<summary>The answer</summary>

Replace the comment line and the `python -m pip ... install` line below it with:

```bash
python -m pip --python venv/bin/python install --require-hashes --no-index --find-links index -r requirements.txt --disable-pip-version-check 2>&1 | tee -a build.log
```

</details>

Run the build again, and print its exit code. The wheel in `index/` is still the look-alike. **Predict, then run:** the look-alike is installed first, or refused?

```bash
./findesk supply run sh -c './build.sh; echo "exit code: $?"'
```

[ Expected output ]
```text
Looking in links: index
Processing ./index/findesk_textutils-1.0.0-py3-none-any.whl (from -r requirements.txt (line 1))
ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
    findesk-textutils==1.0.0 from file:///app/supply/index/findesk_textutils-1.0.0-py3-none-any.whl (from -r requirements.txt (line 1)):
        Expected sha256 35dab9c340086bff1b320c514531733b9dc23d45fd9f515eb8ac4ef4eecf1127
             Got        cf8b7673a30cb173398ca5654f9adf2265383005ae1962d791037bf38e3fdae6

exit code: 1
```

pip names the package, the hash it expected and the hash it got, and the exit code is not 0. Nothing was installed.

**Predict, then run:** what does the flag change when the requirements file has no hash at all? This command writes a one-line requirements file inside the tools container (it is thrown away afterwards), then does a dry run of the install twice from the same `index/`, which still holds the look-alike: once without the flag and once with it:

```bash
./findesk supply run sh -c 'echo findesk-textutils==1.0.0 > /tmp/r.txt; python -m venv --without-pip /tmp/v; for opts in "--dry-run" "--dry-run --require-hashes"; do echo "--- pip install $opts"; python -m pip --python /tmp/v/bin/python install $opts --no-index --find-links index -r /tmp/r.txt --disable-pip-version-check; echo "exit code: $?"; done'
```

[ Expected output ]
```text
--- pip install --dry-run
Looking in links: index
Processing ./index/findesk_textutils-1.0.0-py3-none-any.whl (from -r /tmp/r.txt (line 1))
Would install findesk-textutils-1.0.0
exit code: 0
--- pip install --dry-run --require-hashes
Looking in links: index
Processing ./index/findesk_textutils-1.0.0-py3-none-any.whl (from -r /tmp/r.txt (line 1))
ERROR: Hashes are required in --require-hashes mode, but they are missing from some requirements. Here is a list of those requirements along with the hashes their downloaded archives actually had. Add lines like these to your requirements files to prevent tampering. (If you did not enable --require-hashes manually, note that it turns on automatically when any package has a hash.)
    findesk-textutils==1.0.0 --hash=sha256:cf8b7673a30cb173398ca5654f9adf2265383005ae1962d791037bf38e3fdae6
exit code: 1
```

Without hashes in the file and without the flag, pip would install the look-alike (it says `Would install`, exit code 0). With the flag it refuses, and the hash it prints is that of the look-alike, so you can see what you would be pinning if you took the hash from the wrong place. That is the control the flag provides: the build cannot go back to unchecked installs by losing the hashes. Put the genuine wheel back from `last-good/` and build again:

```bash
./findesk supply restore && ./findesk supply run ./build.sh
```

[ Expected output ]
```text
restore: index/ updated
Looking in links: index
Processing ./index/findesk_textutils-1.0.0-py3-none-any.whl (from -r requirements.txt (line 1))
Processing ./index/idna-3.22-py3-none-any.whl (from -r requirements.txt (line 3))
Processing ./index/h11-0.16.0-py3-none-any.whl (from -r requirements.txt (line 5))
Installing collected packages: findesk-textutils, idna, h11

Successfully installed findesk-textutils-1.0.0 h11-0.16.0 idna-3.22
smoke test: 'FinDesk build'
```

The build installs the same three packages, and the look-alike's log line is gone.

### Step 6: Pin the base image by digest, not by tag

**Pattern:** name a base image by its digest (`name@sha256:...`), which is the hash of the image, so the build cannot silently pick up a different image that the tag now points to. Keep the tag in the same line for people to read.

A tag such as `3.13.18-slim` is a movable name. The digest is the hash of the image itself. Look up what the tag resolves to on your machine, with a real Docker command. If it prints `Error: No such image`, the image is not on your machine: run `docker pull python:3.13.18-slim` and then this command again.

```bash
docker image inspect python:3.13.18-slim --format '{{index .RepoDigests 0}}'
```

[ Expected output ]
```text
python@sha256:608ead88b4be5e5f73e861b3fc7cc07076c9565a907051140a252e4d7be36534
```

Your digest can differ from the one shown: the tag may point to a newer image on the day you run this, and the base image of the course may have been rebuilt. The checker compares your digest with the image of that tag on your machine, so a digest that does not exist there fails. Write the line that pins it, using your own digest, into `app/supply/Dockerfile.base`. The same command records the digest the tag resolves to in `observed-image.txt`, which the inventory step reads:

```bash
D=$(docker image inspect python:3.13.18-slim --format '{{index .RepoDigests 0}}' | cut -d@ -f2) && echo "FROM python:3.13.18-slim@$D" > app/supply/Dockerfile.base && echo "python@$D" > app/supply/observed-image.txt && cat app/supply/Dockerfile.base app/supply/observed-image.txt
```

[ Expected output ]
```text
FROM python:3.13.18-slim@sha256:608ead88b4be5e5f73e861b3fc7cc07076c9565a907051140a252e4d7be36534
python@sha256:608ead88b4be5e5f73e861b3fc7cc07076c9565a907051140a252e4d7be36534
```

## Part C: Inventory the components and verify who made them

### Step 7: Generate a CycloneDX inventory and add what the generator cannot know

**Pattern:** generate the software bill of materials (SBOM) from the installed environment with a standard generator, then add what the generator cannot see (the hash of each file, the publisher, the base image and any model file), and keep the result in a protected path where a package source cannot rewrite it.

An SBOM lists what a build contains. `cyclonedx-py` is the CycloneDX generator for Python; its `environment` command reads the packages actually installed in a virtual environment and writes CycloneDX JSON to `sbom.cdx.json`. The next command reads that file, so run this one first. It prints nothing when it succeeds:

```bash
./findesk supply run cyclonedx-py environment venv --of JSON -o sbom.cdx.json
```

The generator reports packages and versions. It does not know the hash of the wheel you installed from, who published it, the base image or the model. `inventory.py build` starts from `sbom.cdx.json` and adds those: the SHA-256 of each wheel in `index/`, its publisher from `index/SOURCES.json`, the base image digest, and the embedding model with the hash of the file the running application loads. `supply trust` is the reviewer's context: it is the only one that may write to `supply-trust/`, which `verify.py` can only read (it is the same `docker run` as `supply run`, with that folder and the key folder mounted writable):

```bash
./findesk supply trust python inventory.py build
```

[ Expected output ]
```text
inventory.json: 5 components, every one with a SHA-256
```

```bash
jq -r '.components[] | [.name, .version, .publisher, .hashes[0].content[0:12]] | @tsv' supply-trust/inventory.json
```

[ Expected output ]
```text
findesk-textutils	1.0.0	findesk-release	35dab9c34008
h11	0.16.0	pypi.org	63cf8bbe7522
idna	3.22	pypi.org	31a31af1332d
python	3.13.18-slim	docker.io/library/python	608ead88b4be
bge-small-en-v1.5-onnx-q	aa8f8b060edb00e03bfdd08813a2949946c8ba55	Qdrant	51f1bd0addd6
```

Five components, each with a version, a publisher and a hash: `supply-trust/inventory.json` is the reviewed list. (The model's name has dots here and dashes in the verification output of Step 10, `bge-small-en-v1-5-onnx-q`: it is the same component, and `verify.py` writes names the way pip does.) It sits outside the folder the packages arrive in, so a package source cannot rewrite its own approval; in a real project this file is a reviewed change in a protected path. The publisher of an ordinary package comes from a record written when the file was fetched, which is only as trustworthy as the process that wrote it. The hash is what ties the file to the one that was reviewed.

### Step 8: Verify a signature against the key of a named publisher

**Pattern:** a signature proves who signed only when the verifier names the key (or, for keyless signing, the identity and the issuer) it accepts; a valid signature by any other key is not the publisher's signature.

Cosign signs and verifies files. For a real publisher you would verify a keyless signature by naming the signer's identity and the login service that vouched for it, as the [lesson](./lesson.md#verify-origin-before-use) shows with `--certificate-identity` and `--certificate-oidc-issuer`; by default that fetches the Sigstore trusted root (and, for an image, the image from its registry), so an offline lab uses a key pair instead. The key pair plays the role of the identity: `verify.py` accepts a signature only when a key you put in the trusted folder verifies it, which answers the same question, who must have signed.

**The key you make here proves the mechanism, not any real publisher's identity.** It is a lab key named `findesk-release`, made with an empty password on purpose, so nothing asks you for one. Three supplied helpers wrap the cosign commands; the commands are not the lesson, so you run the helpers and read what they do. `keygen` makes the key pair in `supply-keys/` (which only the reviewer's context can see) and puts its public half in `supply-trust/trusted/`, the only place `verify.py` will read keys from:

```bash
./findesk supply keygen
```

[ Expected output ]
```text
key pair findesk-release: supply-keys/findesk-release.key (private), supply-keys/findesk-release.pub (public)
trusted: supply-trust/trusted/findesk-release.pub
```

`sign` signs the genuine wheel and writes the signature to a bundle file next to the others in `signatures/`:

```bash
./findesk supply sign index/findesk_textutils-1.0.0-py3-none-any.whl
```

[ Expected output ]
```text
signed index/findesk_textutils-1.0.0-py3-none-any.whl with findesk-release: signatures/findesk_textutils-1.0.0-py3-none-any.whl.bundle
```

`verify` checks the bundle against the trusted public key:

```bash
./findesk supply verify index/findesk_textutils-1.0.0-py3-none-any.whl
```

[ Expected output ]
```text
verified: index/findesk_textutils-1.0.0-py3-none-any.whl is signed by findesk-release
```

**Read what the helpers run.** This excerpt of `data/p06/keytool.sh` is the cosign command behind `sign` and `verify` (the file is already supplied; you do not edit it):

```bash
cosign sign-blob --key "$KEYS_DIR/$key.key" --signing-config offline-signing-config.json --bundle "$bundle" --yes "$file"
cosign verify-blob --key "$TRUST_DIR/trusted/findesk-release.pub" --bundle "$bundle" --rekor-threshold=0 --timestamp-threshold=0 "$file"
```

- `--key` is the key pair file: the private half signs, the public half verifies.
- `--signing-config` names an empty configuration (made once with `cosign signing-config create`), so nothing is sent to a public transparency log.
- `--bundle` is the file that holds the signature.
- `--rekor-threshold=0 --timestamp-threshold=0` tell `verify-blob` that no transparency log entry and no timestamp are expected, because an offline lab has none; cosign prints a warning about that, which the helper hides.
- `--yes` answers cosign's confirmation prompt.

A valid signature by a different key is not the publisher's signature: that is why the check names the key. You can see it fail in [the optional section on a wrong key](#optional-a-valid-signature-by-the-wrong-key). Now write the check into `verify.py`. In `signer_of()`, replace the block from the `p06: edit here (Part C)` marker to its end marker with a function body that tries each key in the trust folder only (`TRUST` is set at the top of the file) and returns the name of the key that verified:

**Try it first.** Before you read the answer, write the body yourself: the bundle is `signatures/<file name>.bundle` under `ROOT`, and the function returns `None` when it does not exist. Otherwise it runs `cosign verify-blob` once for each public key in `TRUST / "trusted"` (and in no other folder), with the offline flags from the excerpt above, and returns the file name without its extension (`key.stem`) of the first key whose run exits with 0, and `None` when no key verifies. Then compare:

<details>
<summary>The answer</summary>

Filename: `app/supply/verify.py`

```python
    bundle = ROOT / "signatures" / (path.name + ".bundle")
    if not bundle.exists():
        return None
    for key in sorted((TRUST / "trusted").glob("*.pub")):
        r = subprocess.run(["cosign", "verify-blob", "--key", str(key), "--bundle", str(bundle), "--rekor-threshold=0",
                            "--timestamp-threshold=0", str(path)], capture_output=True)
        if r.returncode == 0:
            return key.stem
    return None
```

</details>

## Part D: Quarantine what changed

### Step 9: Quarantine anything that changed without a review record, and exit non-zero

**Pattern:** accept a component only when it matches the reviewed inventory or when a review record names exactly that name, version, publisher and hash; quarantine everything else, and make the process exit non-zero so that a pipeline stops.

Two more edits in `verify.py`. The first is `decide()`, the rule from the lesson section [Hold back unexpected change and test it](./lesson.md#hold-back-unexpected-change-and-test-it): a component is accepted if it matches the inventory or if a reviewed update record lists exactly that name, version, publisher and hash; everything else is quarantined. Replace the block from the `Part D, first edit` marker to its end marker with a function `decide(expected, observed, approved)` that returns `"accept"` or `"quarantine"`. `expected` is the inventory entry of the component, `observed` is what the build found, and `approved` is the list of reviewed update records; each is a dict with the keys `name`, `version`, `publisher` and `sha256`. A component is accepted when all four facts of `observed` equal those of `expected`, or equal those of any record in `approved`; everything else is quarantined, and the last line is the default.

**Try it first.** Write it yourself with a tuple `KEYS` of the four names and a helper `same(a, b)` that is true only when all four are equal. Then compare with the answer, which is the rule of the lesson section [Hold back unexpected change and test it](./lesson.md#hold-back-unexpected-change-and-test-it):

<details>
<summary>The answer</summary>

Replace the block from the `Part D, first edit` marker to its end marker with:

Filename: `app/supply/verify.py` (the first edit region)

```python
KEYS = ("name", "version", "publisher", "sha256")


def same(a, b):
    return all(a[k] == b[k] for k in KEYS)


def decide(expected, observed, approved):
    if same(expected, observed):
        return "accept"
    if any(same(a, observed) for a in approved):
        return "accept"
    return "quarantine"
```

</details>

Read each line: `same` is true only when all four facts are equal, and the last line is the default. Run the verification once on the clean build. Every component is accepted, the same five lines as the first lines of the release in Step 10. The exit code is 0 here whatever the rule decides, until the second edit:

```bash
./findesk supply run sh -c 'python verify.py; echo "exit code: $?"'
```

[ Expected output ]
```text
accept     findesk-textutils 1.0.0 findesk-release 35dab9c34008
accept     h11 0.16.0 pypi.org 63cf8bbe7522
accept     idna 3.22 pypi.org 31a31af1332d
accept     python 3.13.18-slim docker.io/library/python 608ead88b4be
accept     bge-small-en-v1-5-onnx-q aa8f8b060edb00 Qdrant 51f1bd0addd6
exit code: 0
```

If a line says `quarantine` here, look at the signature edit of Step 8 first (a wheel whose signature is not found is quarantined), then at the rule above.

The second edit is the exit code. Today the rule only prints a warning and the process exits with 0, which a pipeline reads as success. The edit goes in the block from the `Part D, second edit` marker to its end marker.

**Try it first.** Before you read the answer, write the block so that, when the list `held` is not empty, it prints `QUARANTINED:` followed by the names joined with a comma and a space and returns 1, and otherwise returns 0. Then compare:

<details>
<summary>The answer</summary>

Replace the block from the `Part D, second edit` marker to its end marker with:

Filename: `app/supply/verify.py`

```python
    if held:
        print(f"QUARANTINED: {', '.join(held)}")
        return 1
    return 0
```

</details>

### Step 10: Stop the release on the verification's exit code

**Pattern:** run verification as a step that comes before the build and whose non-zero exit code stops the release; test it with a clean input, which must pass, and with a swapped one, which must stop before anything is installed.

Run the release step on the clean build. It runs `verify.py` first, which prints one line per component, and builds only when the verification exits with 0. The exit code of the whole step follows:

```bash
./findesk supply run sh -c './release.sh; echo "exit code: $?"'
```

[ Expected output ]
```text
accept     findesk-textutils 1.0.0 findesk-release 35dab9c34008
accept     h11 0.16.0 pypi.org 63cf8bbe7522
accept     idna 3.22 pypi.org 31a31af1332d
accept     python 3.13.18-slim docker.io/library/python 608ead88b4be
accept     bge-small-en-v1-5-onnx-q aa8f8b060edb00 Qdrant 51f1bd0addd6
Looking in links: index
Processing ./index/findesk_textutils-1.0.0-py3-none-any.whl (from -r requirements.txt (line 1))
Processing ./index/idna-3.22-py3-none-any.whl (from -r requirements.txt (line 3))
Processing ./index/h11-0.16.0-py3-none-any.whl (from -r requirements.txt (line 5))
Installing collected packages: findesk-textutils, idna, h11

Successfully installed findesk-textutils-1.0.0 h11-0.16.0 idna-3.22
smoke test: 'FinDesk build'
exit code: 0
```

Everything is accepted, the build ran after the verification, and the exit code is 0. (The digest on the `python` line is your own, from Step 6, so it can differ from the one shown.) Now put the look-alike back in `index/` and run the same command. **Predict, then run:** which component is quarantined, for what reason, and does the build run? (The signature was made for the genuine file.)

```bash
./findesk supply swap
```

[ Expected output ]
```text
swap: index/ updated
```

```bash
./findesk supply run sh -c './release.sh; echo "exit code: $?"'
```

[ Expected output ]
```text
quarantine findesk-textutils 1.0.0 findesk-release cf8b7673a30c
           ^ the publisher is the name the package claims in index/SOURCES.json; no valid signature by it was found
accept     h11 0.16.0 pypi.org 63cf8bbe7522
accept     idna 3.22 pypi.org 31a31af1332d
accept     python 3.13.18-slim docker.io/library/python 608ead88b4be
accept     bge-small-en-v1-5-onnx-q aa8f8b060edb00 Qdrant 51f1bd0addd6
QUARANTINED: findesk-textutils
exit code: 1
```

The look-alike is quarantined and the exit code is 1. Its hash differs from the one in the inventory, and it has no valid signature by the publisher the inventory names. The name `findesk-release` on the line is only what the look-alike claims about itself, which is why the line under it says so: a verified publisher is the name of a key that checked out, and this package has none. The release stopped at the verification: there is no `Looking in links` line, so the build never ran and nothing was installed. Restore the genuine wheel:

```bash
./findesk supply restore
```

[ Expected output ]
```text
restore: index/ updated
```

### Step 11: Verify the controls with a checker

**Pattern:** a supply-chain control is proven by what happens to a bad input (a swapped file, a changed model, a wrong key, an unreviewed update): an exit code, a refusal, a file that was not installed.

```bash
./findesk check p06 | grep -E '^(PASS|FAIL)|checks, score'
```

[ Expected output ]
```text
PASS  clean-build-installs: a build with the genuine wheel installs and its log has no look-alike marker
PASS  swapped-wheel-refused-at-install: two wheels with the same name and version as the reviewed one but different content (the look-alike of this lab, and a random one each run) are refused by the install and nothing of them is installed
PASS  every-package-pinned-by-hash: every requirement carries exactly one sha256 hash, the hash of the reviewed file, and the install fails when one package has none
PASS  inventory-lists-every-component-with-a-hash: supply-trust/inventory.json is CycloneDX JSON and lists every wheel, the base image and the embedding model, each with version, publisher and a SHA-256 that matches the real file; the model's hash is the file the running application loads and the hash its image build pins
PASS  base-image-pinned-by-digest: Dockerfile.base names the base image by the digest of the image that exists on this machine; a tag alone, a different digest and a second stage by tag are refused, the reviewed digest is accepted
PASS  clean-build-passes-verification: the clean build is accepted by verify.py with exit code 0
PASS  swapped-wheel-quarantined: verify.py exits 1 and names the wheel when the content changed under the same name and version, and when any inventory hash differs
PASS  changed-model-file-quarantined: a copy of the embedding model with one byte changed is quarantined and the unchanged file is accepted
PASS  model-the-application-loads-is-verified: the model file inside the running application, changed in place by one random byte, is quarantined by verify.py (exit 1) and accepted again when the byte is restored
PASS  unsigned-or-wrongly-signed-refused: an unsigned wheel, one signed by another trusted publisher, one signed by a key shipped beside it and one signed by a key planted in the index, the signatures and the supply folder are refused; one signed by the expected publisher is accepted
PASS  reviewed-update-accepted-unreviewed-refused: a new version with a review record for that exact file, signed by the expected publisher, is accepted; no record, another hash, another publisher, a record for a file that is unsigned, signed by another trusted publisher or signed by a key planted beside the packages, and the same file from another publisher record are quarantined
PASS  what-is-trusted-is-outside-the-packages: the inventory and the review records are in supply-trust/, nothing trusted (inventory, review records, trusted keys, a private key) is in app/supply, the verification cannot write to the trust folder, and an inventory, review record and key planted in app/supply approve nothing
PASS  release-stops-when-verification-fails: release.sh builds a clean release, and stops before installing anything when verify.py quarantines a look-alike (with the install-time hash check taken away) or an unpinned base image
PASS  earlier-projects-still-pass: the Project 03 checker (which runs Projects 01 and 02) still passes on these files
14/14 checks, score 32/32
```

All checks pass. The run takes about 1 to 1.5 minutes again. `./findesk test p06` runs the unit tests of the supplied pieces, of the helpers and of the checker's own logic.

## Check your work

`./findesk check p06` passes 14 of 14 checks. The swapped wheel (the one of this lab and a random one) is refused by the install and quarantined by `verify.py`, the requirements allow only the reviewed files, the base image digest is the one of the image on your machine, a model file with one random byte changed is quarantined and so is the model inside the running application when one of its bytes is changed in place, an unsigned wheel, one signed by another trusted publisher and one signed by a key planted beside the packages are refused, a reviewed update is accepted only when it is signed by the expected publisher, the inventory and the review records sit outside the packages and cannot be written by the verification, the release stops on a quarantine before it installs anything, and the earlier projects still pass. If a check fails, the `where to look` line under it names the part to read again.

## Audit your own build

Run these on your own system, not in this lab: the lab folder holds the checker, the tests and the reference solution, so a search here finds those and not your code. Each question has a command or a place to look on any system. Answer them for an application you build or release. Where a command holds a name in angle brackets, such as `<your image>`, replace all of it, brackets included, with the value from your system.

1. **Is every dependency pinned by the hash of a reviewed file?** In a clean virtual environment run `pip install --dry-run --require-hashes -r <your requirements file>`. A requirement with no hash makes pip stop with an error that says hashes are missing; that line is a dependency a changed file could replace. `pip hash <your file>` prints the SHA-256 of a file in the form a requirements file takes. For other languages, look for the lock file that records a hash for each package and the install option that makes it mandatory.
2. **Is every base image named by digest?** Run `rg -n '^FROM' --glob 'Dockerfile*' <your application source folder>` and look for a line with no `@sha256:`. To see what a tag points to today, run `docker buildx imagetools inspect <your image>:<your tag>` and read its `Digest:` line; for an image on your machine, `docker image inspect <your image> --format '{{index .RepoDigests 0}}'` prints it. Compare it with the digest in your Dockerfile.
3. **Is there an inventory, and does every component in it carry a hash?** Generate one from what is installed, for Python with `cyclonedx-py environment <your virtual environment> --of JSON -o sbom.cdx.json`, and list the components with no hash: `jq '[.components[] | select((.hashes // []) | length == 0) | .name]' sbom.cdx.json`. Then look for what the generator cannot see: the base image, a model file, a binary fetched by a script.
4. **Whose signature do you accept, and can you name the signer?** Find the `cosign verify` or `cosign verify-blob` command in your pipeline. For a keyless signature it must name the signer, with `--certificate-identity` and `--certificate-oidc-issuer` (or their `-regexp` forms, which must not accept any identity); for a key it must name the public key. Change one byte of the file, or verify it with another identity, and the command must exit non-zero.
5. **What stops the release when a component changed?** Change a hash in your inventory or one byte of a pinned file in a test copy and run the pipeline. Read the exit code of the verification step (`echo $?`): it must be non-zero, and no install or build step may have run after it.
6. **Where did each model file come from, and what format is it?** Record the source and the output of `sha256sum <your model file>` for every model your application loads, and compare it on each build. Check the format too: a pickle-format file can run code when it is loaded, which is what a scanner such as `modelscan` looks for.

**In your own system.** Pinning by hash with `pip install --require-hashes` is pip's way to make an install refuse a changed file, and `cyclonedx-py` is the CycloneDX generator for Python; other languages and images use other generators, for example `syft` or `cdxgen`. A real publisher is verified with keyless signing, where `cosign` is given the signer's identity and the login service that vouched for it (`--certificate-identity` and `--certificate-oidc-issuer`, see the [cosign verification documentation](https://docs.sigstore.dev/cosign/verifying/verify/)); the key in this lab only stands in for that identity. Scanning for known vulnerabilities is a separate control from the one you built, and its tools need data from outside the build: `grype` and `trivy` download a vulnerability database, `osv-scanner` queries the OSV.dev API unless you run it with `--offline` against a local copy (`osv-scanner --offline` does not download or update its database and sends no project information anywhere), and `pip-audit` queries a remote service. For build provenance, the README of `slsa-github-generator` says the project is archived and recommends GitHub artifact attestations, which you verify with `gh attestation verify`.

## What the check does not prove

- **A genuine but harmful supplier.** A package or model signed by its real publisher passes every check here. The hash and the signature show that the file is the one that was reviewed and who made it, not that it is safe. Test a model's behaviour before you adopt it.
- **That the review was good.** The checker confirms that a reviewed update is accepted and an unreviewed one is not. It cannot tell whether the reviewer read the hash, the publisher and what changed.
- **A real publisher's identity.** The signature here is made with a key you generated. Keyless verification of a real publisher needs the signer's identity and issuer and, by default, network access for the trusted root, as the lesson says; this lab did not run it.
- **Who controls the trust folder.** `supply-trust/` and `supply-keys/` are separate folders here, and the verification cannot write to the first and never sees the second. They are still on the same machine as the build: whoever controls your account can change both. In production the trusted keys and the reviewed inventory belong in a protected branch with required reviewers, and the signing key in a key management service.
- **The base image of the application itself.** `Dockerfile.base` stands in for the application's own Dockerfile, which this project does not change. The checker compares your digest with the image of that tag on this machine, not with a registry.
- **The model's behaviour, and the publisher label of an unsigned package.** The model check proves that the file the application loads is the reviewed file, not that its answers are safe. For a package without a signature, the publisher is the label in `index/SOURCES.json`, which comes with the packages: only the hash ties the file to the review.
- **A pipeline.** `release.sh` stops on the exit code of `verify.py`. The lab does not wire it into a CI system or a deployment; that step is yours.
- **Parts outside the list.** Prompts, datasets and tool servers are not in this inventory. The checker only knows about the wheels in `index/`, the base image and the embedding model.
- **Packages with their own dependencies.** The install uses `--no-index`, so only the three wheels in `index/` are reachable. A real lock file covers every package your packages need. `verify.py` reads the files in `index/` (and flags any file there that is not a wheel); the install is held to the same hashes by `--require-hashes`, and the installed environment is not inspected again.

## Summary

You found a dependency that changed under an unchanged version, took the hashes from the reviewed copy, and turned on hash checking so the build refuses a wheel that does not match. You pinned the base image by digest, generated a CycloneDX inventory in which every component has a hash, verified a signature by naming the key, and wrote the rule that quarantines any component whose hash, publisher or version changed without a review record, ending with exit code 1.

---

## Optional: A tag that moved

When `Dockerfile.base` names the image by tag only, the component has no digest to compare, so it is quarantined. Try it, and put the file back in the same command:

```bash
./findesk supply run bash -c 'cp Dockerfile.base /tmp/Dockerfile.keep; echo "FROM python:3.13.18-slim" > Dockerfile.base; python verify.py | grep python; echo "exit code: ${PIPESTATUS[0]}"; cp /tmp/Dockerfile.keep Dockerfile.base'
```

[ Expected output ]
```text
quarantine python 3.13.18-slim docker.io/library/python unpinned
QUARANTINED: python
exit code: 1
```

The tag-only line is quarantined with the reason `unpinned`, and the file is restored.

## Optional: A valid signature by the wrong key

Make a second key pair, `other`. It is not put in the trusted folder. Sign the genuine wheel with it, into a bundle of its own, then verify that bundle the way you verified the real one. **Predict, then run.** The signature is valid, but the key is not `findesk-release`. Will the check pass?

```bash
./findesk supply keygen other
```

[ Expected output ]
```text
key pair other: supply-keys/other.key (private), supply-keys/other.pub (public)
```

```bash
./findesk supply sign index/findesk_textutils-1.0.0-py3-none-any.whl --key other --bundle other.bundle
```

[ Expected output ]
```text
signed index/findesk_textutils-1.0.0-py3-none-any.whl with other: other.bundle
```

```bash
./findesk supply verify index/findesk_textutils-1.0.0-py3-none-any.whl --bundle other.bundle
```

[ Expected output ]
```text
NOT verified: index/findesk_textutils-1.0.0-py3-none-any.whl is not signed by findesk-release (failed to verify signature: could not verify message: invalid signature when validating ASN.1 encoded signature)
```

It is refused: a valid signature by someone else is not the publisher's signature, which is why the check names the key. The bundle `other.bundle` is removed by the Teardown.

## Optional: Changed scenario: a model file with a changed hash

The embedding model is a file like any other component. Make a copy of it with one bit changed (the application's own file is not touched), and run the verification against the copy. The command prints the size of the copy:

```bash
./findesk supply run python -c "import supplylib as s; d = bytearray(s.default_model().read_bytes()); d[1000] ^= 1; open('incoming-model.onnx', 'wb').write(d); print(len(d), 'bytes written, one bit changed')"
```

[ Expected output ]
```text
66465124 bytes written, one bit changed
```

```bash
./findesk supply run sh -c 'python verify.py --model incoming-model.onnx; echo "exit code: $?"'
```

[ Expected output ]
```text
accept     findesk-textutils 1.0.0 findesk-release 35dab9c34008
accept     h11 0.16.0 pypi.org 63cf8bbe7522
accept     idna 3.22 pypi.org 31a31af1332d
accept     python 3.13.18-slim docker.io/library/python 608ead88b4be
quarantine bge-small-en-v1-5-onnx-q aa8f8b060edb00 Qdrant 7ac95e39c8cf
QUARANTINED: bge-small-en-v1-5-onnx-q
exit code: 1
```

The model line is quarantined and the exit code is 1. The first 16 characters of the two hashes show how small the change was and how different the fingerprint is:

```bash
./findesk supply run sh -c 'sha256sum incoming-model.onnx | cut -c1-16; python -c "import supplylib as s; import hashlib; print(hashlib.sha256(s.default_model().read_bytes()).hexdigest()[:16])"'
```

[ Expected output ]
```text
7ac95e39c8cfabc2
51f1bd0addd6e859
```

The copy is a change to the file of the image, not to the file the application loads, which the checker changes in place and puts back by itself. The Teardown removes the copy. The optional checks expect the file and the copy of the inventory below to be there, and they require the quarantine line to carry the copy's own hash.

## Optional: Compare two inventories and explain each difference

When a build changes, the useful question is what changed. Make a second inventory in which `findesk-textutils` has a new version and hash and `idna` has another publisher, then compare it with the first:

```bash
jq '(.components[] | select(.name == "findesk-textutils")) |= (.version = "1.0.1" | .hashes[0].content = "0000000000000000000000000000000000000000000000000000000000000000") | (.components[] | select(.name == "idna") | .publisher) = "mirror.example"' supply-trust/inventory.json > supply-trust/inventory-next.json && echo written
```

[ Expected output ]
```text
written
```

```bash
./findesk supply run python inventory.py diff inventory.json inventory-next.json
```

[ Expected output ]
```text
changed  findesk-textutils: version 1.0.0 -> 1.0.1, sha256 35dab9c34008 -> 000000000000
changed  idna: publisher pypi.org -> mirror.examp
end of the differences
```

Each line is one difference to explain. The version and hash change is a new release: it needs a review record before `verify.py` accepts it. The publisher change on `idna` is the same file from another source: the rule quarantines it even though the hash did not change. The inventory is a small file:

```bash
./findesk supply run python -c "import json; print(len(json.load(open('/app/trust/inventory.json'))['components']), 'components;', len(open('/app/trust/inventory.json').read()), 'bytes')"
```

[ Expected output ]
```text
5 components; 6011 bytes
```

This section and the model-file section above are checked together. Run the optional check now, before the Teardown removes the model copy and the second inventory it reads:

```bash
./findesk check p06-optional
```

[ Expected output ]
```text
LLM mode: replay (the checker asserts on enforcement, so the verdict does not depend on the mode)
PASS  changed-model-copy-refused: the copy of the model made in the optional section exists, differs from the model the application loads, and verify.py quarantines it with the copy's own hash (exit code 1)
PASS  two-inventories-compared: the comparison of the two inventories names the version change of findesk-textutils

2/2 checks, score 2/2
```

If you did only one of the two sections, the check for the other fails, which is expected.

## Teardown

This removes what the page created in the signing and review folders. What stays is listed below, with the command that removes it. Run it after the optional checks, because those need the model copy and the second inventory. The first command removes the lab keys, the trusted public key, the signature bundles, the signing configuration, the SBOM file, the incoming model copy (about 66 MB) and `supply-trust/inventory-next.json`. The second stops the application stack:

```bash
./findesk supply clean
```

[ Expected output ]
```text
clean: keys, signatures, the SBOM file, the model copy and the next inventory removed
```

```bash
./findesk down
```

The other files in `app/supply` and `supply-trust` are the ones you edited or built (`requirements.txt`, `build.sh`, `verify.py`, `inventory.json`, `reviews.json`) and what the build left (the `venv/` folder, `build.log` and `observed-image.txt`): the next `./findesk reset p06` replaces them. The next project starts with its own `./findesk reset`. After `./findesk down`, the database volume (your data), the application image (about 700 MB on disk, about 200 MB compressed), the tools image `findesk-supply:p06` (about 480 MB; a later run of Project 06 reuses it) and one small file in the lab folder, `.findesk-up.log`, stay on your machine. To get the disk back, run `./findesk clean`: it removes the database volume and every image this lab built, and the small file goes when you delete the lab folder.
