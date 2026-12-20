# Lesson: AI Component and Dependency Verification

**Milestone:** Build a component inventory for an AI application, verify the origin of its artifacts, and hold back a dependency that changed unexpectedly.


<Slides src="decks/m7-concepts.html" title="M7 — AI Component and Dependency Verification" />

Module 6 controlled what a coding assistant may read and change. How do you know the models, packages and images your application is built from are the ones you meant to use? This module answers it.

Three terms first. A **component** is any part of the application that you did not write: a library (code written by others that your program calls), a base image, a model. A component your application needs is also a **dependency**. An **artifact** is a file that a build or download produces, such as a package file, a container image or a model file. A **registry** is a website that stores and serves artifacts, such as PyPI for Python packages.

You will use this in three cases. A team asks to adopt a model from a public hub. An assistant suggests a package nobody has heard of. Or the output of a build changes and nobody changed the code.

## What an AI application is built from

Think of a corner shop. The owner makes nothing. Biscuits and soap arrive from wholesalers, and the owner trusts the label on the box. Now a supplier sells the same biscuits in a box with one letter of the brand name changed. The shop cannot tell which box is real.

An AI application is that shop: almost everything arrives from outside. The suppliers and steps between the original authors and the file that runs in your service are the **supply chain**. OWASP, a security community that publishes lists of common risks, names it LLM04:2026 Supply Chain in its Top 10 for LLM Applications 2026.

| Component | What it is | How it can be swapped |
|---|---|---|
| Package | A library installed from a registry | A look-alike name, or a new version from a taken-over account |
| Container base image | The ready-made operating-system layer that your own container image (the packaged file your service runs from) is built on | A tag (a movable name such as `latest`) points to a different image tomorrow |
| Model file | The learned numbers (weights) the model runs from | A file replaced or edited on a model hub (a registry for model files), or published by a look-alike account |
| Adapter | A small add-on file that changes a base model's behaviour | Downloaded separately and applied at load time |
| Dataset | Documents used to train, test or answer questions | Edited or poisoned before you copy it |
| Prompt and config | System instructions and settings files | Edited in a repository or fetched at run time |
| Tool or MCP server | A program the agent calls (MCP is a standard way to give an agent tools), often installed as a package | A look-alike package, or an update that changes what it does |

```mermaid
flowchart LR
  R[Package registry] --> B[Application build]
  I[Image registry] --> B
  H[Model hub] --> B
  S[Assistant suggests a package name] --> R
  B --> A[Running AI service]
```

Nothing in this flow checks what arrives. The **build** gathers your code and these parts into what runs. At every arrow, a different artifact can arrive under the same name.

**Impersonated names** (a copy under the same name, or a look-alike spelling, called typosquatting). In September 2025 Koi Security, a security company, reported an npm package (npm is the package registry for JavaScript) called postmark-mcp. It copied a real email-service tool for AI agents, used the same name, and from version 1.0.16 added one line that sent a blind copy (BCC) of every outgoing email to an address the attacker controlled.

**Invented names.** A code assistant sometimes suggests a package that does not exist. A study published at USENIX Security 2025, by six university authors, generated 576,000 code samples with 16 code-generating models. It found that the average share of invented package names was "at least 5.2% for commercial models and 21.7% for open-source models". This is a lab study, not a report of attacks. Whoever registers an invented name first gets the install. OWASP's advice for this entry is to "verify that AI-suggested dependencies exist and are the intended package before adopting them".

## The component inventory

Think of the stock register in a warehouse. Each line names an item, its supplier and its batch number. Each delivery is compared with it.

The register for software is a **software bill of materials**, or **SBOM**: a list of every component in an application, with its version and where it came from. For AI applications the list also covers models, adapters and datasets. CycloneDX, an open list format, has a form for AI systems called an **ML-BOM** (machine-learning bill of materials). CycloneDX describes it as one that "Represents datasets, models, and configurations for AI and machine learning systems." Each entry needs name, version, source (where it came from), publisher (who released it) and hash. A **hash** is a fixed-length fingerprint of a file: the same file always gives the same hash, and any change gives a different one.

**Pin by hash, not only by version.** To **pin** a component is to say exactly which version, or which hash, you accept. A version number is a label. A hash is a fingerprint of the file. For Python packages, pip (the Python package installer) supports this in a requirements file (the list of packages to install):

```text
requests==2.32.3 \
    --hash=sha256:<hash of the package file>
```

Line one fixes the version. Line two fixes the exact file (`sha256` is the fingerprint method). The pip documentation warns: "Note that hash-checking is an all-or-nothing proposition." One hashed line turns it on for every package.

A **lock file** is the same idea at full size: it records the exact version, and ideally the hash, of every package, including the packages your packages need. Commit it, so the build installs what it says and nothing newer.

**Pin images and models the same way.** A container image tag is a movable label. A **digest** is the hash of the image, and Docker can pull an image by it. A line such as `image: registry.example.com/api@sha256:<digest>` names one exact image. For a model file, record the version, the source and the hash. Check the hash of the file the running application loads, not of a saved copy.

## Verify origin before use

Think of a sealed parcel from a courier. The seal tells you nobody opened it on the road. The signed slip tells you who sent it. You check both at the door, before the parcel goes into the kitchen.

The hash is the seal: the file is unchanged. Two more checks cover the sender.

A **signature** is a stamp made with the publisher's secret key. Anyone can check it with the matching public key. It shows the file is unchanged since signing, and that the signer holds that identity (the account or email address they proved they control). **Provenance** is a signed record of who built an artifact, from which source, and how. A hash cannot answer that: an attacker's file has a good hash too.

Cosign is a tool that checks signatures on images and files. Its documentation names two checks:

```text
cosign verify <image> --certificate-identity=name@example.com --certificate-oidc-issuer=https://accounts.example.com
```

`cosign verify <image>` checks the signature on that image. `--certificate-identity` is who must have signed. `--certificate-oidc-issuer` is the login service that vouched for that identity. Cosign will not verify a keyless signature unless you name both. A pattern that accepts any identity says only that somebody signed it, so name the signer.

**Verify before use, not after.** Some model files can run code at the moment you load them. The Python documentation says of pickle, a Python format that saves objects to a file and that some model files use (unpickling means loading it back): "It is possible to construct malicious pickle data which will execute arbitrary code during unpickling." Scanning after loading is too late. In February 2024 JFrog, a security vendor, wrote that its analysis "has pinpointed around 100 instances of such models to date" on the Hugging Face hub. That is a vendor's count of models with real harmful payloads, and JFrog adds that researchers also upload harmless demonstrations of the same trick.

A **data-only format** stores numbers and a description of them, and nothing that runs. Safetensors is one, described by its documentation as a format "for storing tensors safely (as opposed to pickle)". Tensors are the grids of numbers a model is made of. Prefer it. OWASP notes that a data-only format reduces the risk but does not remove it: a backdoor can sit in the model itself, and a crafted file can exploit a bug in the reader.

## Hold back unexpected change and test it

Think of the receiving area of a warehouse. A delivery that does not match the purchase order does not go on the shelves. It goes to a marked quarantine area until a manager decides.

**Quarantine** means the artifact is blocked from builds and deployments and kept for review, so people can find out what changed.

The rule is short. A component is accepted if it matches the inventory. It is also accepted if a reviewed update record lists that exact new version, publisher and hash. Anything else is quarantined.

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

`KEYS` lists the four facts that must match. `same` is true only if all four are equal. `decide` takes the inventory entry (`expected`), what the build found (`observed`) and the reviewed updates (`approved`; `any` means at least one). The first `if` accepts an unchanged component, the second a change someone reviewed and recorded. The last line is the default: anything unexpected is quarantined. A review record does not replace the signature check: a reviewed update must still be signed by the expected publisher.

The rule trusts three things: the inventory, the review records and the trusted public keys. Keep them where neither the build nor the package source can write.

The build calls this for each component and ends with an **exit code**: a number a program returns when it finishes. Zero means success. Any other number is a failure, and a pipeline stops on it.

```mermaid
flowchart LR
  N[New artifact arrives] --> H{Hash matches inventory?}
  H -->|no| Q[Quarantine, exit code 1]
  H -->|yes| S{Signed by the expected identity?}
  S -->|no| Q
  S -->|yes| P{Built from the expected source code repository?}
  P -->|no| Q
  P -->|yes| L[Accept and load, exit code 0]
```

Test what the rule does, not how it reads. Run five cases and check the result and exit code:

- **The same artifact:** accepted, exit code 0.
- **Same version, different hash:** quarantined, exit code 1. This is the swapped file.
- **A new version with no review record:** quarantined.
- **A new version listed in a reviewed update record:** accepted.
- **The same hash from a different publisher:** quarantined.

Weak fixes to confirm fail:

- **Version pin without a hash.** A rule that compares only name and version accepts the swapped file in case two.
- **Signature checked, signer not checked.** Test with an artifact signed by a different valid identity: it must be refused.
- **Inventory generated but never compared.** Swap an artifact and run the build. Exit code 0 means nothing compares.
- **Inventory rebuilt on every build.** A list made from what is present always matches itself. Compare with a committed copy.
- **Hashes on some packages only.** Remove one hash. The install must fail.

### What remains at risk

- **A genuine but harmful supplier.** A validly signed model from a compromised or malicious publisher passes every check here. OWASP says "Signing proves integrity and origin, not safety". Test a model's behaviour before you adopt it.
- **Stale pins.** An exact pin never updates itself, so known flaws stay. Keep a review path for updates.
- **Update fatigue.** If reviewers approve every record unread, the rule is only for show. Show them the hash, the publisher and what changed.
- **Parts outside the inventory.** Prompts, datasets and tool servers are easy to omit.

:::tip[60-second recap card]

- An AI application is mostly outside parts, and each can be swapped under the same name.
- Keep an inventory with name, version, source, publisher and hash for each part. Pin by hash and digest, and commit the lock file.
- A hash shows a file is unchanged. A signature and provenance show who made it. Verify both before use, and prefer data-only model formats.
- Quarantine anything whose hash, publisher or version changed without a reviewed update record.

Next, module 8 asks: the parts are verified, so what happens when a script, or an agent, calls your API thousands of times and abuses its business rules?

:::
