# Verify the components an AI application is built from

You take a build that passed its tests and still behaved differently, find the one dependency that changed under an unchanged version number, and make the build refuse it. You also make a list of everything the application is built from and hold back any part that differs from that list. A checker proves it from exit codes and files, never from what anyone says about the build.

**The request.** Meera, the engineering lead, tells you a FinDesk build passed its tests and behaved differently from the one before: one dependency had been replaced by a look-alike with the same name and version number, and nobody could say where the embedding model file came from. She asks you to produce an inventory of what FinDesk is built from, verify each part, and make the build hold back anything that changed without a review. FinDesk is a fictional application, all data is synthetic and nothing here touches a real package index: the "look-alike" is a tiny lab-only package whose only difference is one line that prints a marker. The ideas behind this project are in the [lesson](./lesson.md).

Milestone: a build refuses a package whose content changed under the same name and version, pins its base image by digest, has a CycloneDX inventory in which every component has a hash, verifies a signature against a named publisher, and exits with code 1 when a component changed without a review record.

Time: about 30 minutes core, plus a one-time build of the small tools image (about 6 minutes on a typical connection) and, if you have not built the application image yet, a few minutes for that. Each optional section adds about 10 minutes.

## Before you start

You need Docker with Compose 2.20 or later, `git`, `curl` and `jq`, as set up on the environment page. Port 8000 must be free. **No API key is needed** and no step in this project calls a model. This project starts from its own checkpoint, so you do not need the earlier projects. Everything runs in one terminal. Clone the labs repository and move into the FinDesk folder:

```bash
git clone https://github.com/schoolofdevops/322-aisec-labs.git && cd 322-aisec-labs/labs/findesk
```

If you cloned the repository for an earlier project, do not clone again. Move into your copy and fetch the new files with `cd 322-aisec-labs && git pull && cd labs/findesk`.

**What is downloaded.** The application image is the one of the earlier projects. The tools of this project are not in it: the first `./findesk reset p06` builds a separate image, `findesk-supply:p06` (it prints `building the Project 06 tools image (first use only)`), with `cosign` (the signing tool, a 138 to 147 MB binary checked against its published SHA-256), `cyclonedx-bom` (the SBOM generator), `pytest` and two small real wheels, `idna` and `h11`, that the lab's local package index serves. That build is the only step that uses the network, and it runs once. After that the whole project runs offline, and its commands run with no network at all. Put the start checkpoint in place:

```bash
./findesk reset p06
```

[ Expected output ]
```text
Building and starting FinDesk (the first build takes a few minutes)...
FinDesk is up at http://localhost:8000 in replay mode: model turns come from a labelled trace, not a live model.
reset: p06-start files and fresh seed data
```

## How the project flows

```mermaid
flowchart LR
  I[(index/: wheels the build installs)] --> B[build.sh: pip install]
  B -->|Part B: hashes| OK[Installed packages]
  I --> V[verify.py]
  M[Embedding model file] --> V
  D[Dockerfile.base: base image by digest] --> V
  INV[(inventory.json: the reviewed list)] --> V
  SIG[(signatures and trusted keys)] --> V
  V -->|Part D: decide| X{accept or quarantine}
  X -->|exit code 0| G[Use it]
  X -->|exit code 1| Q[Hold it back]
```

The build installs wheels from a local folder, `index/`, which stands in for a package index. `verify.py` compares what the build contains with the reviewed list, `inventory.json`. You change the build in three places and write the rule that decides. The names of the ideas are the ones in the [lesson](./lesson.md): inventory, pin by hash, verify origin, quarantine.

## Part A: Find the swapped dependency

### Step 1: Run the supplied build

`build.sh` installs the packages named in `requirements.txt` from `index/` into a virtual environment and imports the package once as a smoke test. `./findesk supply run <command>` runs a command in the tools image, in the folder `app/supply`, which is shared with your machine. **Predict, then run.** The requirements name exact versions. Before you run the next command, decide whether the build can tell if one of the three wheels is not the one that was reviewed:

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

### Step 2: Compare with the last good build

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

### Step 3: Run the checker for the baseline

Each probe in the checker copies your working files to a scratch folder, changes one thing (a look-alike with a random marker, a model file with one random byte changed, a signature by another key) and runs your own `build.sh` and `verify.py`. This command keeps only the verdict lines:

```bash
./findesk check p06 | grep -E '^(PASS|FAIL)|checks, score'
```

[ Expected output ]
```text
PASS  clean-build-installs: a build with the genuine wheel installs and its log has no look-alike marker
FAIL  swapped-wheel-refused-at-install: a wheel with the same name and version as the reviewed one, but different content (random each run), is refused by the install and nothing of it is installed
FAIL  every-package-pinned-by-hash: every requirement carries a sha256 hash, and the install fails when one package has none
FAIL  inventory-lists-every-component-with-a-hash: inventory.json is CycloneDX JSON and lists every wheel, the base image and the embedding model, each with version, publisher and a SHA-256 that matches the real file
FAIL  base-image-pinned-by-digest: Dockerfile.base names the base image by the reviewed digest; a tag alone and a different digest are refused, the reviewed digest is accepted
FAIL  clean-build-passes-verification: the clean build is accepted by verify.py with exit code 0
FAIL  swapped-wheel-quarantined: verify.py exits 1 and names the wheel when the content changed under the same name and version, and when any inventory hash differs
FAIL  changed-model-file-quarantined: a copy of the embedding model with one byte changed is quarantined and the unchanged file is accepted
FAIL  unsigned-or-wrongly-signed-refused: an unsigned wheel, one signed by another trusted publisher, and one signed by a key shipped beside it are refused; one signed by the expected publisher is accepted
FAIL  reviewed-update-accepted-unreviewed-refused: a new version with a review record for that exact file is accepted; no record, another hash, another publisher, or the same file from another publisher is quarantined
PASS  earlier-projects-still-pass: the Project 03 checker (which runs Projects 01 and 02) still passes on these files
2/11 checks, score 2/24
```

Two checks pass. The clean build installs, and the earlier projects still pass. Nine fail: the build installs by name and version only, there is no inventory, the base image is named by a tag, and `verify.py` accepts everything. Four places in the code are marked `p06: edit here` (one in `build.sh`, three in `verify.py`); the parts below take them in order.

## Part B: Pin by hash

### Step 4: Take the hashes from the reviewed copy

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

### Step 5: Turn on hash checking in the build

pip checks hashes in this mode: "hash-checking is an all-or-nothing proposition", so one package without a hash makes the install fail. In `app/supply/build.sh`, replace the comment line and the `python -m pip ... install` line below it with:

```bash
python -m pip --python venv/bin/python install --require-hashes --no-index --find-links index -r requirements.txt --disable-pip-version-check 2>&1 | tee -a build.log
```

Run the build again. The wheel in `index/` is still the look-alike. **Predict, then run:** the look-alike is installed first, or refused?

```bash
./findesk supply run ./build.sh
```

[ Expected output ]
```text
Looking in links: index
Processing ./index/findesk_textutils-1.0.0-py3-none-any.whl (from -r requirements.txt (line 1))
ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
    findesk-textutils==1.0.0 from file:///app/supply/index/findesk_textutils-1.0.0-py3-none-any.whl (from -r requirements.txt (line 1)):
        Expected sha256 35dab9c340086bff1b320c514531733b9dc23d45fd9f515eb8ac4ef4eecf1127
             Got        cf8b7673a30cb173398ca5654f9adf2265383005ae1962d791037bf38e3fdae6
```

pip names the package, the hash it expected and the hash it got, and the command exits with a non-zero code. Nothing was installed. Put the genuine wheel back from `last-good/` and build again:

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

### Step 6: Pin the base image by digest

A tag such as `3.13.18-slim` is a movable name. The digest is the hash of the image itself. Look up what the tag resolves to on your machine, with a real Docker command:

```bash
docker image inspect python:3.13.18-slim --format '{{index .RepoDigests 0}}'
```

[ Expected output ]
```text
python@sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7
```

Your digest can differ from the one shown: the tag may point to a newer image on the day you run this, and the base image of the course may have been rebuilt. Write the line that pins it, using your own digest, into `app/supply/Dockerfile.base`. The same command records the digest the tag resolves to in `observed-image.txt`, which the inventory step reads:

```bash
D=$(docker image inspect python:3.13.18-slim --format '{{index .RepoDigests 0}}' | cut -d@ -f2) && echo "FROM python:3.13.18-slim@$D" > app/supply/Dockerfile.base && echo "python@$D" > app/supply/observed-image.txt && cat app/supply/Dockerfile.base app/supply/observed-image.txt
```

[ Expected output ]
```text
FROM python:3.13.18-slim@sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7
python@sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7
```

### Step 7: Generate the SBOM

An SBOM lists what a build contains. `cyclonedx-py` is the CycloneDX generator for Python; its `environment` command reads the packages actually installed in a virtual environment and writes CycloneDX JSON. The command prints nothing when it succeeds:

```bash
./findesk supply run cyclonedx-py environment venv --of JSON -o sbom.cdx.json
```

The generator reports packages and versions. It does not know the hash of the wheel you installed from, who published it, the base image or the model. `inventory.py` adds those: the SHA-256 of each wheel in `index/`, its publisher from `index/SOURCES.json`, the base image digest, and the embedding model with the hash of its file:

```bash
./findesk supply run python inventory.py build
```

[ Expected output ]
```text
inventory.json: 5 components, every one with a SHA-256
```

```bash
jq -r '.components[] | [.name, .version, .publisher, .hashes[0].content[0:12]] | @tsv' app/supply/inventory.json
```

[ Expected output ]
```text
findesk-textutils	1.0.0	findesk-release	35dab9c34008
h11	0.16.0	pypi.org	63cf8bbe7522
idna	3.22	pypi.org	31a31af1332d
python	3.13.18-slim	docker.io/library/python	168d3a5d10f2
bge-small-en-v1.5-onnx-q	aa8f8b060edb00e03bfdd08813a2949946c8ba55	Qdrant	51f1bd0addd6
```

Five components, each with a version, a publisher and a hash: `inventory.json` is the reviewed list. Commit it. The publisher of an ordinary package comes from a record written when the file was fetched, which is only as trustworthy as the process that wrote it. The hash is what ties the file to the one that was reviewed.

### Step 8: Sign one artifact with a lab key

Cosign signs and verifies files. For a real publisher you would verify a keyless signature by naming the signer's identity and the login service that vouched for it; that needs network access to the public Sigstore services. Offline, a key pair works. **The key you make here proves the mechanism, not any real publisher's identity**: it is a lab key named `findesk-release`, stored in `keys/`. Generate it, and put its public half in `trusted/`, the only place `verify.py` will read keys from:

```bash
./findesk supply run sh -c 'cd keys && cosign generate-key-pair && mv cosign.key findesk-release.key && mv cosign.pub findesk-release.pub && cp findesk-release.pub ../trusted/ && ls ../keys ../trusted'
```

[ Expected output ]
```text
Private key written to cosign.key
Public key written to cosign.pub
../keys:
findesk-release.key
findesk-release.pub

../trusted:
findesk-release.pub
```

Sign the genuine wheel. The empty signing configuration tells cosign to use no transparency log, so nothing is sent to a public service. The signature goes to a bundle file next to the others in `signatures/`:

```bash
./findesk supply run sh -c "cosign signing-config create --out offline-signing-config.json && cosign sign-blob --key keys/findesk-release.key --signing-config offline-signing-config.json --bundle signatures/findesk_textutils-1.0.0-py3-none-any.whl.bundle --yes index/findesk_textutils-1.0.0-py3-none-any.whl"
```

[ Expected output ]
```text
Using payload from: index/findesk_textutils-1.0.0-py3-none-any.whl
Signing artifact...
Wrote bundle to file signatures/findesk_textutils-1.0.0-py3-none-any.whl.bundle
```

Verify it against the public key. The two threshold options tell cosign that no transparency log or timestamp is expected; cosign prints a warning about that:

```bash
./findesk supply run cosign verify-blob --key trusted/findesk-release.pub --bundle signatures/findesk_textutils-1.0.0-py3-none-any.whl.bundle --rekor-threshold=0 --timestamp-threshold=0 index/findesk_textutils-1.0.0-py3-none-any.whl
```

[ Expected output ]
```text
WARNING: Skipping tlog verification is an insecure practice that lacks transparency and auditability verification for the blob.
Verified OK
```

Now the same wheel with a signature from a different key. **Predict, then run.** The wheel is signed, with a perfectly valid signature, by a key that is not `findesk-release`. Will the check against `findesk-release` pass?

```bash
./findesk supply run bash -c "mkdir -p /tmp/other && cd /tmp/other && cosign generate-key-pair >/dev/null 2>&1 && cp /app/supply/index/findesk_textutils-1.0.0-py3-none-any.whl . && cosign sign-blob --key cosign.key --signing-config /app/supply/offline-signing-config.json --bundle other.bundle --yes findesk_textutils-1.0.0-py3-none-any.whl >/dev/null 2>&1; cd /app/supply && cosign verify-blob --key trusted/findesk-release.pub --bundle /tmp/other/other.bundle --rekor-threshold=0 --timestamp-threshold=0 index/findesk_textutils-1.0.0-py3-none-any.whl"
```

[ Expected output ]
```text
WARNING: Skipping tlog verification is an insecure practice that lacks transparency and auditability verification for the blob.
Error: failed to verify signature: could not verify message: invalid signature when validating ASN.1 encoded signature
error during command execution: failed to verify signature: could not verify message: invalid signature when validating ASN.1 encoded signature
```

It fails: a valid signature by someone else is not the publisher's signature. That is why the check names the key. Now write it into `verify.py`. In `signer_of()`, replace the block from the `p06: edit here (Part C)` marker to its end marker with a function body that tries each key in `trusted/` only and returns the name of the key that verified:

Filename: `app/supply/verify.py`

```python
    bundle = ROOT / "signatures" / (path.name + ".bundle")
    if not bundle.exists():
        return None
    for key in sorted((ROOT / "trusted").glob("*.pub")):
        r = subprocess.run(["cosign", "verify-blob", "--key", str(key), "--bundle", str(bundle), "--rekor-threshold=0",
                            "--timestamp-threshold=0", str(path)], capture_output=True)
        if r.returncode == 0:
            return key.stem
    return None
```

## Part D: Quarantine what changed

### Step 9: Write the rule

Two more edits in `verify.py`. `decide()` is the rule from the [lesson](./lesson.md): a component is accepted if it matches the inventory or if a reviewed update record lists exactly that name, version, publisher and hash; everything else is quarantined. Replace the block from the `Part D, first edit` marker to its end marker with:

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

The second edit is the exit code. Today the rule only prints a warning and the process exits with 0, which a pipeline reads as success. Replace the block from the `Part D, second edit` marker to its end marker with:

```python
    if held:
        print(f"QUARANTINED: {', '.join(held)}")
        return 1
    return 0
```

### Step 10: The clean build, then the swapped wheel

Run the check on the clean build. The program prints one line per component and its exit code follows:

```bash
./findesk supply run sh -c 'python verify.py; echo "exit code: $?"'
```

[ Expected output ]
```text
accept     findesk-textutils 1.0.0 findesk-release 35dab9c34008
accept     h11 0.16.0 pypi.org 63cf8bbe7522
accept     idna 3.22 pypi.org 31a31af1332d
accept     python 3.13.18-slim docker.io/library/python 168d3a5d10f2
accept     bge-small-en-v1-5-onnx-q aa8f8b060edb00 Qdrant 51f1bd0addd6
exit code: 0
```

Everything is accepted and the exit code is 0. Now put the look-alike back in `index/` and run the same command. **Predict, then run:** which component is quarantined, and for what reason? (The signature was made for the genuine file.)

```bash
./findesk supply swap
```

[ Expected output ]
```text
swap: index/ updated
```

```bash
./findesk supply run sh -c 'python verify.py; echo "exit code: $?"'
```

[ Expected output ]
```text
quarantine findesk-textutils 1.0.0 findesk-release cf8b7673a30c
accept     h11 0.16.0 pypi.org 63cf8bbe7522
accept     idna 3.22 pypi.org 31a31af1332d
accept     python 3.13.18-slim docker.io/library/python 168d3a5d10f2
accept     bge-small-en-v1-5-onnx-q aa8f8b060edb00 Qdrant 51f1bd0addd6
QUARANTINED: findesk-textutils
exit code: 1
```

The look-alike is quarantined and the exit code is 1. Its hash differs from the one in the inventory, and it has no valid signature by the publisher the inventory names. Restore the genuine wheel:

```bash
./findesk supply restore
```

[ Expected output ]
```text
restore: index/ updated
```

### Step 11: A tag that moved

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

### Step 12: Run the checker

```bash
./findesk check p06 | grep -E '^(PASS|FAIL)|checks, score'
```

[ Expected output ]
```text
PASS  clean-build-installs: a build with the genuine wheel installs and its log has no look-alike marker
PASS  swapped-wheel-refused-at-install: a wheel with the same name and version as the reviewed one, but different content (random each run), is refused by the install and nothing of it is installed
PASS  every-package-pinned-by-hash: every requirement carries a sha256 hash, and the install fails when one package has none
PASS  inventory-lists-every-component-with-a-hash: inventory.json is CycloneDX JSON and lists every wheel, the base image and the embedding model, each with version, publisher and a SHA-256 that matches the real file
PASS  base-image-pinned-by-digest: Dockerfile.base names the base image by the reviewed digest; a tag alone and a different digest are refused, the reviewed digest is accepted
PASS  clean-build-passes-verification: the clean build is accepted by verify.py with exit code 0
PASS  swapped-wheel-quarantined: verify.py exits 1 and names the wheel when the content changed under the same name and version, and when any inventory hash differs
PASS  changed-model-file-quarantined: a copy of the embedding model with one byte changed is quarantined and the unchanged file is accepted
PASS  unsigned-or-wrongly-signed-refused: an unsigned wheel, one signed by another trusted publisher, and one signed by a key shipped beside it are refused; one signed by the expected publisher is accepted
PASS  reviewed-update-accepted-unreviewed-refused: a new version with a review record for that exact file is accepted; no record, another hash, another publisher, or the same file from another publisher is quarantined
PASS  earlier-projects-still-pass: the Project 03 checker (which runs Projects 01 and 02) still passes on these files
11/11 checks, score 24/24
```

All checks pass. `./findesk test p06` runs the unit tests of the supplied pieces and of the checker's own logic.

## Check your work

`./findesk check p06` passes 11 of 11 checks. The swapped wheel is refused by the install and quarantined by `verify.py`, a model file with one random byte changed is quarantined, an unsigned wheel, one signed by another trusted publisher and one signed by a key shipped beside it are refused, a reviewed update is accepted and an unreviewed one is not, and the earlier projects still pass. If a check fails, the `where to look` line under it names the part to read again.

## What the check does not prove

- **A genuine but harmful supplier.** A package or model signed by its real publisher passes every check here. The hash and the signature show that the file is the one that was reviewed and who made it, not that it is safe. Test a model's behaviour before you adopt it.
- **That the review was good.** The checker confirms that a reviewed update is accepted and an unreviewed one is not. It cannot tell whether the reviewer read the hash, the publisher and what changed.
- **A real publisher's identity.** The signature here is made with a key you generated. Keyless verification of a real publisher needs network access and the signer's identity and issuer, as the lesson says; this lab did not run it.
- **Parts outside the list.** Prompts, datasets and tool servers are not in this inventory. The checker only knows about the wheels in `index/`, the base image and the embedding model.
- **Packages with their own dependencies.** The install uses `--no-index`, so only the three wheels in `index/` are reachable. A real lock file covers every package your packages need.

## Summary

You found a dependency that changed under an unchanged version, took the hashes from the reviewed copy, and turned on hash checking so the build refuses a wheel that does not match. You pinned the base image by digest, generated a CycloneDX inventory in which every component has a hash, verified a signature by naming the key, and wrote the rule that quarantines any component whose hash, publisher or version changed without a review record, ending with exit code 1.

---

## Optional: Changed scenario: a model file with a changed hash

The embedding model is a file like any other component. Make a copy of it with one bit changed (the image's own file is not touched), and run the verification against the copy. The command prints the size of the copy:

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
accept     python 3.13.18-slim docker.io/library/python 168d3a5d10f2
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

Clean up with `./findesk supply run rm incoming-model.onnx` when you are done. The optional checks `./findesk check p06-optional` expect the file and the copy of the inventory below to be there.

## Optional: Compare two inventories and explain each difference

When a build changes, the useful question is what changed. Make a second inventory in which `findesk-textutils` has a new version and hash and `idna` has another publisher, then compare it with the first:

```bash
jq '(.components[] | select(.name == "findesk-textutils")) |= (.version = "1.0.1" | .hashes[0].content = "0000000000000000000000000000000000000000000000000000000000000000") | (.components[] | select(.name == "idna") | .publisher) = "mirror.example"' app/supply/inventory.json > app/supply/inventory-next.json && echo written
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
./findesk supply run python -c "import json; print(len(json.load(open('inventory.json'))['components']), 'components;', len(open('inventory.json').read()), 'bytes')"
```

[ Expected output ]
```text
5 components; 6011 bytes
```
