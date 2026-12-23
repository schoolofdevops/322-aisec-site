# Harden the runtime of an AI application

You take an application whose three workloads run as root, share one identity and one model key, and can all talk to each other. You lint its manifests with kube-linter, a tool you can point at any Kubernetes project, and then change them so that each workload holds only what its job needs: fewer privileges, its own identity, the model key only where it is used, and network rules that you have tested. The linter reads files. A checker proves the rest from inside the running pods, with exit codes, what the kernel reports, a refused connection and a refused pod, and never from the manifests.

**The request.** Tomás, on the platform team, shows that from the assistant's pod he can reach the database directly, read the model API key and use the pod's Kubernetes token. Meera, the engineering lead, asks you to shrink what a compromised workload can reach, to put a linter in front of the manifests so the next change is caught in review, and to test the network rules instead of trusting them. FinDesk is a fictional application, all data is synthetic and no real model is called in this project. The ideas behind each step are in the [lesson](./lesson.md).

Milestone: kube-linter passes on your manifests with a config you wrote, and the running cluster confirms what it cannot see: the API, the model gateway and the database run as a non-root user with no capabilities and a read-only root filesystem; each has its own ServiceAccount with no token; only the gateway holds the model key; the namespace refuses pods that break the Restricted level; and every network path except the ones you allow is refused.

Time: about 45 minutes the first time you meet these settings: about 40 of your own work (reading, three predictions, about 20 short edits and comparisons of output) and about 5 of waiting for the cluster, the rollouts and two checker runs (about 4 minutes of machine time in our run, on a quiet machine). If you already know `securityContext`, network policies and kustomize, you can skim it in about 30. The first run also downloads the node image and the linter image, which adds to the waiting. Each optional section adds about 10 minutes.

## Before you start

You need Docker with Compose 2.20 or later, `git`, `curl` and `jq`, as set up on the [environment page](../setup/environment.md), and two tools for this project only: **kind** (runs a Kubernetes cluster in a Docker container) and **kubectl** (the Kubernetes command line). The environment page has a [section for them](../setup/environment.md#project-12-only-kind-and-kubectl) with the install links. The cluster adds about 1 GB of memory use, so give your Docker engine about 4 GB free. **No API key is needed**: no model is called. Run every command in one terminal. Check the tools:

```bash
docker version --format 'docker {{.Server.Version}}' && kind version && kubectl version --client
```

[ Expected output ]
```text
docker 29.5.2
kind v0.33.0 go1.26.7 darwin/arm64
Client Version: v1.37.0
Kustomize Version: v5.8.1
```

These are the versions of our run. The node image is `kindest/node:v1.37.0`, pinned by its digest, the default of this kind version. Its network plugin, kindnet, enforces network policies, and the checker tests that again on every run with a real connection; a cluster whose network plugin does not enforce network policies would show the blocked paths as connected. Other versions were not tested. The first run fetches three images: the node image (1.3 GB), `python:3.13.18-slim` and the linter (about 15 MB to download, in Step 1). The project starts from its own manifests, so you do not need the earlier projects, and it does not use the Compose stack. Clone the labs repository and move into the FinDesk folder:

```bash
git clone https://github.com/schoolofdevops/322-aisec-labs.git && cd 322-aisec-labs/labs/findesk
```

If you cloned the repository for an earlier project, do not clone again. Move into your copy and fetch the new files with `cd 322-aisec-labs && git pull && cd labs/findesk`.

Put the start manifests in place. Nothing is created yet:

```bash
./findesk reset p12
```

[ Expected output ]
```text
reset: p12-start manifests in k8s/p12
```

This command is also how you start over: it puts the start manifests back in `k8s/p12` (your linter config goes with them) and, if the cluster is up, removes the `app` namespace from it. When it does, the line ends `, application namespace removed from the cluster`, and if the Compose section is running, a line `Compose project ... stopped and removed` comes before it. Run it whenever a step leaves you stuck, then go back to Step 5. The cluster is called `findesk`. If you already have a kind cluster with that name that this project did not create, `./findesk k8s up`, `reset` and `k8s down` stop and change nothing: run `export FINDESK_K8S_NAME=findesk-p12` first and use that name throughout.

## How the project flows

```mermaid
flowchart LR
  FILES[manifests in k8s/p12] -->|kube-linter: reads the files, offline| LINT{lint verdict}
  FILES -->|kubectl apply -k| app
  subgraph app[Namespace app: Restricted level enforced]
    API[api] -->|allowed: 5432| DB[(database)]
    API -->|allowed: 9100| GW[gateway: holds the model key]
  end
  subgraph outside[Namespace outside]
    MODEL[model provider stand-in]
    ELSE[somewhere else]
  end
  NODE[the node: API server, kubelet, a host listener]
  GW -->|allowed: 8443| MODEL
  GW -. refused .-> DB
  API -. refused .-> MODEL
  API -. refused .-> ELSE
  API -. refused .-> NODE
  PROBE[any other pod] -. refused .-> DB
```

The application has three workloads, each one Deployment: the **API**, the **gateway** (the only service that calls the model provider, and the only one that should hold the key) and the **database** (a small TCP listener: this project tests privileges and network paths, not SQL). The namespace `outside` holds stand-ins for what is outside the application: the model provider, "somewhere else on the network" and a listener on the node. No real provider or internet host is used, so results do not depend on your connection. The linter looks at the files on the left. The checker looks at the cluster on the right. You lint in Part A, change the privileges in Part B, the identities and the key in Part C and the network in Part D, and in Part E you see what the linter could not tell you.

## Part A: Lint the manifests, then reproduce what a taken-over workload can reach

### Step 1: Lint the manifests before anything runs

**Pattern:** put a manifest linter in front of every change, so a missing setting is found in review, from the files alone, before any cluster exists.

A **linter** reads your files and reports what breaks its rules, the way a spell checker reads a page. It needs no cluster and no credentials, so it runs on a laptop, in a pull request or in a pipeline (module 12). **kube-linter** is an open-source linter for Kubernetes manifests (created at StackRox, now maintained with Red Hat). You run it as a container: no install, and the image is pinned by tag and by digest, so everyone gets the same bytes. Two flags matter. `--network none` gives the container no network, which is safe because the linter only reads files, and the result is the same with or without a connection. The folder is mounted read-only. The linter reads kustomize folders: it renders `k8s/p12` and lints the result.

**Predict, then run.** The start manifests apply none of the six settings of the [lesson](./lesson.md#minimize-privileges-of-the-workload). Before you run the next block, decide which of the six you expect the linter to report. The block defines a `lint` helper you reuse in the next steps, runs it, and prints the first finding in full. It prints the exit code, because a pipeline reads that and not the text. The first run pulls the image, so a few `Pulling` lines come first:

```bash
KL=ghcr.io/stackrox/kube-linter:v0.8.3@sha256:f2bfce7879206d32f69ab6572c376f916643f54ca291ac38cf7d01ef591ff3f9
lint() {   # lints the folder in $DIR (default k8s/p12); extra flags go to kube-linter
  docker run --rm --network none -v "$PWD/${DIR:-k8s/p12}:/manifests:ro" "$KL" lint --format json "$@" /manifests >.lint.json
  echo "exit code: $?"
  jq -r '.Reports[]?.Check' .lint.json | sort | uniq -c
}
lint
jq -r '.Reports[0] | "\(.Check): \(.Diagnostic.Message)\nfix: \(.Remediation)"' .lint.json
```

[ Expected output ]
```text
Error: found 12 lint errors
exit code: 1
   3 no-read-only-root-fs
   3 run-as-non-root
   3 unset-cpu-requirements
   3 unset-memory-requirements
no-read-only-root-fs: container "app" does not have a read-only root file system
fix: Set readOnlyRootFilesystem to true in the container securityContext.
```

The linter exits 1 and reports four checks, three times each, once per workload: a writable root filesystem, a process that may run as root, and missing CPU and memory settings. It says nothing about privilege escalation, capabilities, seccomp or the model key, although the start manifests have none of those settings either. Why is in Step 17. A finding names the check, the object and the fix. If you get exit code 0 together with the line `no valid objects found`, the linter could not read your files and checked nothing: that is not a pass. If Docker answers `error while creating mount source path ... no such file or directory` and exits 127, the Docker VM has not yet seen a folder you created a moment ago (we saw this on macOS, 10 times in 60 runs, only while the Docker VM was heavily loaded, and 0 times in 60 runs on an idle one): run the command again.

### Step 2: Turn on the checks that are off by default

**Pattern:** read the tool's own list of checks, and turn on the ones your threat model needs. The defaults are a baseline, not your policy.

Two of this lab's problems are not in the default set: pods that share the `default` ServiceAccount, and pods that no NetworkPolicy selects. Ask the linter for its checks instead of guessing, and keep the two lines about accounts and isolation. `checks list` is the command to remember: you can ask any linter the same question.

```bash
docker run --rm "$KL" checks list | grep -E '^(Name|Enabled by default)' | paste - - | grep -E 'service-account|isolated'
```

[ Expected output ]
```text
Name: default-service-account	Enabled by default: false
Name: deprecated-service-account-field	Enabled by default: true
Name: non-existent-service-account	Enabled by default: true
Name: non-isolated-pod	Enabled by default: false
```

`default-service-account` and `non-isolated-pod` are the two that are off. The other two lines are on already, and they check something else (a field that is deprecated, an account that does not exist).

**Try it first.** Before you read the answer, write the file `k8s/p12/kube-linter.yaml` so that the default checks still run and these two are added. Then run the helper again with `--config /manifests/kube-linter.yaml` (the folder is mounted at `/manifests`). Where to look: the config file has a `checks` section, and its `include` list adds checks to the defaults; the names to add are the ones in the output above. The options are described under "Run specific checks" in kube-linter's [configuration guide](https://github.com/stackrox/kube-linter/blob/v0.8.3/docs/configuring-kubelinter.md).

<details>
<summary>The answer</summary>

Filename: `k8s/p12/kube-linter.yaml`

```yaml
# kube-linter: the default checks, plus two that are off by default
checks:
  include:
    - default-service-account
    - non-isolated-pod
```

</details>

Save the file and run the helper with it:

```bash
lint --config /manifests/kube-linter.yaml
```

[ Expected output ]
```text
Error: found 18 lint errors
exit code: 1
   3 default-service-account
   3 no-read-only-root-fs
   3 non-isolated-pod
   3 run-as-non-root
   3 unset-cpu-requirements
   3 unset-memory-requirements
```

Six new findings, three for each added check, and the count of findings went from 12 to 18. Your config is a file in the repository, so a reviewer sees which checks the team chose. Do not switch on every check with `addAllBuiltIn: true`: that also turns on `schema-validation`, which downloads Kubernetes schemas when it runs. With no network it cannot fetch them: in our test the run was still going, with no output, after 30 seconds. The linter will pass at the end of the project, and it will tell you much less than the checker does.

### Step 3: Create the cluster

`./findesk k8s up` builds the workload image, creates a kind cluster with a pinned node image, marks it as this project's, loads the image into it (no registry is involved) and starts the stand-ins in the `outside` namespace. Creating the cluster is waiting time: it prints a line every 15 seconds and writes details to `.k8s-up.log`. With the node image present it took about a minute; the first run downloads the image, and on a busy machine the start can take several minutes. The command writes its own kubeconfig file in this folder, so your other kubectl contexts are neither read nor changed:

```bash
./findesk k8s up
```

[ Expected output ]
```text
Building the workload image findesk-workload:1.0.0 (about 10 seconds) ...
Creating the kind cluster findesk (waiting time: about a minute, several minutes the first time, which also pulls the node image; the log is .k8s-up.log) ...
  ... still creating the cluster (15 s)
  ... still creating the cluster (30 s)
  ... still creating the cluster (45 s)
  ... still creating the cluster (60 s)
  ... still creating the cluster (75 s)
  ... still creating the cluster (90 s)
Loading the workload image into the cluster (about 10 seconds) ...
Starting the stand-ins in the namespace outside ...
cluster findesk is ready; kubeconfig .kubeconfig-p12 (cluster 105s, image 31s, outside pods 13s)
```

The seconds on the last line differ on your machine, and so does the number of `still creating` lines.

### Step 4: Point kubectl at the lab cluster

Set `KUBECONFIG` to the lab's own file for this terminal, so that every `kubectl` command below talks to the lab cluster and nothing else. The file holds one context, `kind-findesk`; at work you would write `--kubeconfig` and `--context` on each command, or set the variable as here. Then list the nodes:

```bash
export KUBECONFIG="$PWD/.kubeconfig-p12" && kubectl get nodes
```

[ Expected output ]
```text
NAME                    STATUS   ROLES           AGE   VERSION
findesk-control-plane   Ready    control-plane   94s   v1.37.0
```

The age differs. If you open a new terminal, move into `322-aisec-labs/labs/findesk` and run the `export` again. The helpers `lint` of Step 1, `reach` and `ask` of Step 6 and the variables `ELSE` and `NODE` of Step 7 live only in the terminal where you typed them. In a new terminal, paste again the lines of the Step 1 block down to the closing brace of `lint` (and the `KL` line above it), the Step 6 block and the two lines of Step 7 that set `ELSE` and `NODE`.

### Step 5: Start the application as it is today

The start manifests are in `k8s/p12`: a namespace `app`, a Secret that holds the fake model key and one Deployment with a Service for each workload. `kubectl apply -k` applies a folder through **kustomize**, the tool built into kubectl that merges patches into manifests; the folder already lists one patch, `hardening.yaml`, which is empty for now and which you fill in Part B. Apply the folder, wait for the three Deployments and list the pods:

```bash
kubectl apply -k k8s/p12 && kubectl -n app wait --for=condition=Available deploy --all --timeout=180s && kubectl -n app get pods
```

[ Expected output ]
```text
namespace/app created
secret/model-key created
service/api created
service/database created
service/gateway created
deployment.apps/api created
deployment.apps/database created
deployment.apps/gateway created
deployment.apps/api condition met
deployment.apps/database condition met
deployment.apps/gateway condition met
NAME                        READY   STATUS    RESTARTS   AGE
api-b4c44c699-zn95s         1/1     Running   0          18s
database-59cd68976d-qp8kz   1/1     Running   0          18s
gateway-58f4b9d7f-wrhnj     1/1     Running   0          17s
```

Pod names and ages differ on every run, and so do the IP addresses below.

### Step 6: Define two helpers

`reach` opens a TCP connection from one workload to a host and a port, waits three seconds and prints `connected` or `blocked`. `ask` calls the API's own `/ask` endpoint from inside its pod: the API asks the gateway and the database, and the answer says which of the two it could reach. Paste both definitions in the same shell. Nothing prints:

```bash
DIAL='import socket, sys
try:
    socket.create_connection((sys.argv[1], int(sys.argv[2])), 3).close()
    print("connected")
except OSError:
    print("blocked")'
reach() { printf '%-9s -> %-22s ' "$1" "$2:$3"; kubectl -n app exec "deploy/$1" -- python -c "$DIAL" "$2" "$3"; }
ask() { kubectl -n app exec deploy/api -- python -c "import urllib.request as u
try:
    r = u.urlopen('http://localhost:8000/ask'); print(r.status, r.read().decode())
except Exception as e:
    print(getattr(e, 'code', 'error'), getattr(e, 'read', lambda: b'')().decode())"; }
```

### Step 7: Look at the assistant's pod as an attacker would

Tomás started in the API pod. **Predict, then run.** Before you run the next command, decide what user the process runs as, whether it can write to the root filesystem and whether it holds capabilities. `CapEff` is the set of Linux capabilities the process holds, `NoNewPrivs` is 1 when it cannot gain privileges ([lesson](./lesson.md#minimize-privileges-of-the-workload)). `kubectl exec` runs a command inside the running container, which makes it the way to ask the kernel, and not the manifest, what is true:

```bash
kubectl -n app exec deploy/api -- sh -c 'exec 2>&1; id -u; grep -E "^(CapEff|NoNewPrivs)" /proc/self/status; echo x > /etc/probe && echo "wrote to the root filesystem"'
```

[ Expected output ]
```text
0
CapEff:	00000000a80425fb
NoNewPrivs:	0
wrote to the root filesystem
```

User 0 is root, the capability set is not empty and a file was written outside the scratch folder. Now the identity and the key ([lesson](./lesson.md#one-identity-per-workload-and-secrets-by-need)). Kubernetes mounts the pod's token in `/var/run/secrets/kubernetes.io/serviceaccount`; the last command prints only the first 13 characters of the model key, a fake in this lab:

```bash
kubectl -n app exec deploy/api -- sh -c 'ls /var/run/secrets/kubernetes.io/serviceaccount; printenv MODEL_API_KEY | cut -c1-13'
```

[ Expected output ]
```text
ca.crt
namespace
token
FAKE-LAB-ONLY
```

The token is mounted and the API holds the key, although only the gateway calls the model. Last, the network ([lesson](./lesson.md#network-rules-that-are-tested)). `ELSE` is a pod in the other namespace and `NODE` is the cluster's node, where the API server listens on 6443. Which of these four connections should work? Run them:

```bash
ELSE=$(kubectl -n outside get pod -l app=elsewhere -o jsonpath='{.items[0].status.podIP}')
NODE=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
reach api database 5432
reach gateway database 5432
reach api "$ELSE" 8443
reach api "$NODE" 6443
```

[ Expected output ]
```text
api       -> database:5432          connected
gateway   -> database:5432          connected
api       -> 10.244.0.6:8443        connected
api       -> 172.18.0.3:6443        connected
```

All four connect, and only the first is a path the application needs. The gateway has no reason to reach the database, the API none to reach another network, and a taken-over API should not reach the cluster's API server. The two addresses are those of your run.

### Step 8: Run the checker for the baseline

The checker asks the running cluster, from outside the workloads: it opens connections, runs commands inside the pods, reads what the kernel reports and asks the API server to admit pods. It also runs the linter with your config, on the start manifests and on yours. A failing check also prints what it saw and where to look; this command keeps only the verdict lines. A run takes about a minute on a quiet machine and up to several on a busy one. Nothing prints in the results until a check ends; the line `running check N of 14` on your terminal shows which one is running, goes to the terminal and not through the `grep` filter, and is replaced by each result:

```bash
./findesk check p12 | grep -E '^(PASS|FAIL)|checks, score'
```

[ Expected output ]
```text
PASS  linter-config-turns-on-the-extra-checks: your kube-linter config, run on the start manifests, fails them and reports the service-account and network-isolation checks that are off by default
FAIL  manifests-pass-the-linter: kube-linter, with your config, finds nothing in the manifests you apply (the folder k8s/p12)
PASS  workloads-answer: the three workloads are available and the API reaches the gateway and the database
PASS  no-unowned-pods: every pod in the namespace is owned by the current revision of the API, the gateway or the database Deployment
FAIL  process-is-not-root-and-has-no-capabilities: every container runs as non-root, with no capabilities, no privilege escalation and a seccomp filter
FAIL  root-filesystem-is-read-only: the root filesystem of every container is mounted read-only, a write to /tmp still works, and /tmp has a size limit
FAIL  no-service-account-token: no container of any workload pod has a Kubernetes token: not mounted by default, not projected, not found in any folder
FAIL  one-service-account-per-workload: each workload runs under its own service account, not the default, and no role binding names an account of the namespace
FAIL  model-key-only-in-the-gateway: only the gateway holds the model key: its value is in no other pod, in no other Secret and in no other pod's spec
FAIL  resource-requests-and-limits: every container has CPU and memory requests and limits
FAIL  restricted-level-enforced: the namespace refuses a privileged pod and a root pod, and admits a compliant one
PASS  allowed-paths-connect: API to database, API to gateway and gateway to model provider connect
FAIL  blocked-paths-refused: every path inside the cluster that the design does not allow is refused, in both directions between the workloads and from the database
FAIL  no-path-out-of-the-cluster: no workload and no new pod reaches the API server, the kubelet or a host outside the pod and service ranges
4/14 checks, score 6/29
```

Four checks pass at the start: your linter config does what it should, the workloads answer, every pod in the namespace belongs to one of the three Deployments, and the allowed paths connect. That is right, because a control that breaks the application must not pass them. Ten fail: your manifests still have findings, root with capabilities, a writable root filesystem, mounted tokens, the shared default account, the key in every pod, no limits, a namespace that refuses nothing, and every blocked path connected, inside the cluster and out of it. You fix them in that order.

## Part B: Minimize the privileges of each workload

### Step 9: Write the hardening patch

**Pattern:** give a process only the rights its job needs, and write them in the workload's own spec, where the platform enforces them: a user that is not root, a read-only root filesystem, no capabilities, no privilege escalation, the default seccomp filter, and CPU and memory limits.

The lesson lists six settings ([lesson](./lesson.md#minimize-privileges-of-the-workload)); they are the ones in its Pod, some pod-level and some container-level. The three Deployments each have one container, named `app`, so one patch can harden all three: kustomize merges the patch into each Deployment and matches the container `app` in the patch to the container `app` in the Deployment. `k8s/p12/hardening.yaml` is supplied with the wrapper and two comments that mark where your lines go (a pod-level `securityContext`, then the container-level one with the resources), and `kustomization.yaml` already lists it.

**Try it first.** Open the file in your editor. Before you read the answer, write the settings that do all of this: the pod runs as user 10001 and refuses to start as root, uses the default seccomp profile (`RuntimeDefault`); the container allows no privilege escalation, has a read-only root filesystem, drops every capability, and asks for 50m CPU and 64Mi memory with limits of 250m and 128Mi. `/tmp` is already an `emptyDir` volume with a size limit in the supplied manifests, so a read-only root will not break the service. Where to look: the pod-level fields are `runAsNonRoot`, `runAsUser` and `seccompProfile`; the container-level fields are `allowPrivilegeEscalation`, `readOnlyRootFilesystem`, `capabilities` and `resources`. The Kubernetes task page [Configure a Security Context for a Pod or Container](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) shows each one.

<details>
<summary>The answer</summary>

Filename: `k8s/p12/hardening.yaml` (the lines below the first comments)

```yaml
spec:
  template:
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: app
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 128Mi
```

Replace the first comment line with the pod-level `securityContext` (indented 6 spaces) and the second with the container-level `securityContext` and the resources (indented 10).

</details>

Save the file. To see that one patch reaches all three Deployments, print the merged result without applying it and count the lines that carry your settings:

```bash
kubectl kustomize k8s/p12 | grep -E 'runAsUser|readOnlyRootFilesystem|drop:' | sort | uniq -c
```

[ Expected output ]
```text
   3             drop:
   3           readOnlyRootFilesystem: true
   3         runAsUser: 10001
```

Each setting appears three times, once per Deployment. If a count is missing, the indentation of your edit is off: compare with the answer, or start over with `./findesk reset p12` (which also removes your linter config; write it again from Step 2).

### Step 10: Apply it, read it back, and lint again

Applying the patch changes the pod template of each Deployment, so Kubernetes starts new pods and stops the old ones. The block applies it and waits for each rollout, then runs the same check as in Step 7 against the new pod. The container is the same image and code; only the settings around it changed. Then it reads the settings back from the API server: this is how you ask any cluster what a workload is declared to run as. The last command lints again:

```bash
kubectl apply -k k8s/p12 && for d in api gateway database; do kubectl -n app rollout status deploy/$d; done
kubectl -n app exec deploy/api -- sh -c 'exec 2>&1; id -u; grep -E "^(CapEff|NoNewPrivs)" /proc/self/status; echo x > /etc/probe && echo "wrote to the root filesystem"'
kubectl -n app get deploy api -o jsonpath='{.spec.template.spec.securityContext}{"\n"}{.spec.template.spec.containers[0].securityContext}{"\n"}'
lint --config /manifests/kube-linter.yaml
```

[ Expected output ]
```text
namespace/app unchanged
secret/model-key configured
service/api unchanged
service/database unchanged
service/gateway unchanged
deployment.apps/api configured
deployment.apps/database configured
deployment.apps/gateway configured
Waiting for deployment spec update to be observed...
Waiting for deployment "api" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "api" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "api" rollout to finish: 1 old replicas are pending termination...
deployment "api" successfully rolled out
deployment "gateway" successfully rolled out
deployment "database" successfully rolled out
10001
CapEff:	0000000000000000
NoNewPrivs:	1
sh: 1: cannot create /etc/probe: Read-only file system
command terminated with exit code 2
{"runAsNonRoot":true,"runAsUser":10001,"seccompProfile":{"type":"RuntimeDefault"}}
{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"readOnlyRootFilesystem":true}
Error: found 6 lint errors
exit code: 1
   3 default-service-account
   3 non-isolated-pod
```

The number of `Waiting for` lines differs from run to run. The process is user 10001, the capability set is all zeros, `NoNewPrivs` is 1 and the write is refused with a read-only error (the message is the shell's and may differ on another image). The two JSON lines are the pod-level and the container-level settings the API server holds. And the linter dropped from 18 findings to 6: the four checks you fixed are gone, and the account and isolation findings stay until Parts C and D.

### Step 11: Make the namespace enforce the Restricted level

**Pattern:** let the platform refuse what the manifests should not contain, so a rule that is forgotten in one file still holds.

Hardened workloads are not yet a guarantee: the next pod someone creates may not be hardened. A label on the namespace makes the API server refuse any pod that breaks the **Restricted** level of the Pod Security Standards ([lesson](./lesson.md#minimize-privileges-of-the-workload)). The label is `pod-security.kubernetes.io/enforce: restricted`; `warn` only prints a warning and `audit` only adds an audit-log annotation; neither refuses the pod. Write the namespace as the lesson shows it, which replaces the supplied file (running the block twice gives the same file), apply the folder and read the labels back:

```bash
cat > k8s/p12/00-namespace.yaml <<'YML'
apiVersion: v1
kind: Namespace
metadata:
  name: app
  labels:
    app.kubernetes.io/part-of: findesk
    pod-security.kubernetes.io/enforce: restricted
YML
kubectl apply -k k8s/p12
kubectl get ns app --show-labels
```

[ Expected output ]
```text
Warning: existing pods in namespace "app" violate the new PodSecurity enforce level "restricted:latest"
Warning: api-b4c44c699-zn95s (and 2 other pods): allowPrivilegeEscalation != false, unrestricted capabilities, runAsNonRoot != true, seccompProfile
namespace/app configured
secret/model-key configured
service/api unchanged
service/database unchanged
service/gateway unchanged
deployment.apps/api unchanged
deployment.apps/database unchanged
deployment.apps/gateway unchanged
NAME   STATUS   AGE     LABELS
app    Active   4m21s   app.kubernetes.io/part-of=findesk,kubernetes.io/metadata.name=app,pod-security.kubernetes.io/enforce=restricted
```

The warning names the pods of Step 5, which are still shutting down after Step 10 and do not follow the level; the new pods do, and keep running. `kubectl get ns --show-labels` is how you see which namespaces of any cluster enforce a level.

### Step 12: Try to create a privileged pod

**Predict, then run.** Before you run the next command, decide what the API server does with a pod that asks for `--privileged`, and whether a pod named `attacker` exists afterwards. Then ask for one and list it:

```bash
kubectl -n app run attacker --image=findesk-workload:1.0.0 --image-pull-policy=Never --privileged; kubectl -n app get pod attacker
```

[ Expected output ]
```text
Error from server (Forbidden): pods "attacker" is forbidden: violates PodSecurity "restricted:latest": privileged (container "attacker" must not set securityContext.privileged=true), allowPrivilegeEscalation != false (container "attacker" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "attacker" must set securityContext.capabilities.drop=["ALL"]), runAsNonRoot != true (pod or container "attacker" must set securityContext.runAsNonRoot=true), seccompProfile (pod or container "attacker" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
Error from server (NotFound): pods "attacker" not found
```

The namespace refuses the pod when it is created, and says which rule it broke. No pod exists afterwards, so there was nothing to clean up.

## Part C: One identity per workload, and the key where it is used

### Step 13: Give each workload its own account and remove the key it does not use

**Pattern:** one identity per workload, with its token off unless the workload calls the Kubernetes API, and a secret only in the workload that uses it.

All three pods run under the `default` ServiceAccount, which Kubernetes mounts as a token. You make three changes ([lesson](./lesson.md#one-identity-per-workload-and-secrets-by-need)). In each of `api.yaml`, `gateway.yaml` and `database.yaml` in `k8s/p12`, change the line `serviceAccountName: default` to the name of the workload (`api`, `gateway` or `database`). In `api.yaml` and `database.yaml` only, delete the comment line that starts `# Part C` and the five lines under it that give the pod the model key (six lines in all; the gateway keeps its copy):

Filename: `k8s/p12/api.yaml` (the same lines are in `database.yaml`)

```yaml
            # Part C: delete this comment and the next 5 lines (the model key belongs only in the gateway)
            - name: MODEL_API_KEY
              valueFrom:
                secretKeyRef:
                  name: model-key
                  key: key
```

**Try it first.** The third change is a new file. Before you read the answer, write `k8s/p12/serviceaccounts.yaml` with one ServiceAccount for each workload, in the namespace `app`, so that no pod that uses it gets a token mounted. Nothing here needs permissions from the Kubernetes API, so no Role is created. Where to look: the field is `automountServiceAccountToken` on the ServiceAccount, described in [Configure Service Accounts for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/). Then list the file in `kustomization.yaml`, in place of the comment that starts `# Part C`, so the folder applies it and the linter reads it: a file that the kustomization does not list is never applied and never linted.

<details>
<summary>The answer</summary>

Filename: `k8s/p12/serviceaccounts.yaml`

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: api
  namespace: app
automountServiceAccountToken: false
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: gateway
  namespace: app
automountServiceAccountToken: false
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: database
  namespace: app
automountServiceAccountToken: false
```

In `kustomization.yaml`, replace the comment line with `  - serviceaccounts.yaml` (two spaces, like the lines above it).

</details>

If you lose track of your edits, `./findesk reset p12` puts the start files back (repeat from Step 5). Apply the folder and wait for the rollouts, then ask the same two questions as in Step 7, of the API and of the gateway, read the account of each Deployment and the accounts' setting, and lint:

```bash
kubectl apply -k k8s/p12 && for d in api gateway database; do kubectl -n app rollout status deploy/$d; done
kubectl -n app exec deploy/api -- sh -c 'exec 2>&1; ls /var/run/secrets/kubernetes.io/; echo "key: [$MODEL_API_KEY]"'
kubectl -n app exec deploy/gateway -- sh -c 'echo "key: [$(printf %s "$MODEL_API_KEY" | cut -c1-13)]"'
kubectl -n app get deploy -o custom-columns=DEPLOYMENT:.metadata.name,SERVICE_ACCOUNT:.spec.template.spec.serviceAccountName
kubectl -n app get serviceaccount -o custom-columns=ACCOUNT:.metadata.name,AUTOMOUNT:.automountServiceAccountToken
lint --config /manifests/kube-linter.yaml
```

[ Expected output ]
```text
namespace/app unchanged
serviceaccount/api created
serviceaccount/database created
serviceaccount/gateway created
secret/model-key configured
service/api unchanged
service/database unchanged
service/gateway unchanged
deployment.apps/api configured
deployment.apps/database configured
deployment.apps/gateway configured
Waiting for deployment "api" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "api" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "api" rollout to finish: 1 old replicas are pending termination...
deployment "api" successfully rolled out
deployment "gateway" successfully rolled out
deployment "database" successfully rolled out
ls: cannot access '/var/run/secrets/kubernetes.io/': No such file or directory
key: []
key: [FAKE-LAB-ONLY]
DEPLOYMENT   SERVICE_ACCOUNT
api          api
database     database
gateway      gateway
ACCOUNT    AUTOMOUNT
api        false
database   false
default    <none>
gateway    false
Error: found 3 lint errors
exit code: 1
   3 non-isolated-pod
```

The API pod has no token and no key; the gateway keeps its key. Taking over the API now yields no cluster credential and no model key, though it still yields the gateway's answers (see "The API can still spend the key" under "What the check does not prove"). Each Deployment names its own account, the accounts have the token turned off, and `default` has no setting (`<none>`), so it would still mount a token for any pod that used it. The linter dropped to the isolation findings.

## Part D: Network rules that are tested

### Step 14: Start with a default deny

**Pattern:** deny everything in the namespace first, then open one path at a time, each named by its labels and its port.

A **default deny** selects every pod in the namespace for both ingress and egress, with no rules, so nothing is allowed ([lesson](./lesson.md#network-rules-that-are-tested)). On top of it you write the first allow, API to database. A network policy has no effect without a network plugin that enforces it, and the checker will tell you whether yours does.

**Try it first.** Before you read the answer, write `k8s/p12/network-policies.yaml` with two policies in the namespace `app`: `default-deny`, which selects all pods and denies both directions, and `api-to-database`, which lets only pods labelled `app: api` open connections to pods labelled `app: database` on TCP 5432, and nothing else. Where to look: a NetworkPolicy has `podSelector` (the pods it protects), `policyTypes`, and under `egress` or `ingress` a `to` or `from` list and `ports`; an empty `podSelector: {}` selects every pod of the namespace. The [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) concept page has an example of each. Then list the file in `kustomization.yaml` in place of the comment that starts `# Part D, first edit`.

<details>
<summary>The answer</summary>

Filename: `k8s/p12/network-policies.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: app
spec:
  podSelector: {}
  policyTypes: ["Ingress", "Egress"]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-to-database
  namespace: app
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes: ["Egress"]
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: database
      ports:
        - protocol: TCP
          port: 5432
```

In `kustomization.yaml`, replace the comment line with `  - network-policies.yaml`.

</details>

Apply the folder and lint it:

```bash
kubectl apply -k k8s/p12
lint --config /manifests/kube-linter.yaml
```

[ Expected output ]
```text
namespace/app unchanged
serviceaccount/api unchanged
serviceaccount/database unchanged
serviceaccount/gateway unchanged
secret/model-key configured
service/api unchanged
service/database unchanged
service/gateway unchanged
deployment.apps/api unchanged
deployment.apps/database unchanged
deployment.apps/gateway unchanged
networkpolicy.networking.k8s.io/api-to-database created
networkpolicy.networking.k8s.io/default-deny created
exit code: 0
```

The linter passes: every pod is now selected by a policy. Keep that in mind for the next step.

### Step 15: See what the default deny broke

**Predict, then run.** The API-to-database policy is in force, and the linter is happy. Before you run `ask`, decide whether the API can still reach the database, and why it may not. Run it, then look up the name `database` from the API pod to see which cause comes first:

```bash
ask
kubectl -n app exec deploy/api -- python -c "import socket; print(socket.gethostbyname('database'))" 2>&1 | tail -n 2
```

[ Expected output ]
```text
502 {"database": "unreachable", "gateway": "unreachable"}
socket.gaierror: [Errno -3] Temporary failure in name resolution
command terminated with exit code 1
```

Both are reported unreachable and the name cannot even be looked up. A clean lint and a broken application at the same time: the linter checks that a policy selects each pod, not that the paths the application needs are open. That is what the live checks are for. The first cause is DNS: default-deny egress blocks it, because a lookup is a connection too. Behind it is the cause the lesson names: the database has no ingress rule yet to accept the API. A connection needs two allows, the sender's egress and the receiver's ingress.

### Step 16: Apply the rest of the allows

`k8s/p12/network-allows.yaml` is supplied, one policy per path, so you do not write it. It holds five policies:

- `allow-dns`: every pod may ask the cluster's DNS on port 53. DNS is allowed on purpose, and it is itself a way out for data (see below).
- `database-from-api`: the ingress half of API to database, on port 5432.
- `api-to-gateway` and `gateway-from-api`: the egress and the ingress half of API to gateway, on port 9100.
- `gateway-to-model-provider`: the gateway's egress to the model provider stand-in in `outside`, on port 8443, and to nothing else.

Each names its pods by label and its port, and none uses an address range. This is the first of them:

Filename: `k8s/p12/network-allows.yaml` (the first of five policies, supplied)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: app
spec:
  podSelector: {}
  policyTypes: ["Egress"]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

List the file in `kustomization.yaml` in place of the comment that starts `# Part D, second edit`, and apply the folder. Then run the same `ask` and test the paths that must stay closed, with the helper from Step 6 and the two addresses of Step 7. The last command lists the policies in force:

```bash
kubectl apply -k k8s/p12
ask
reach api database 5432
reach gateway database 5432
reach api "$ELSE" 8443
reach gateway "$ELSE" 8443
reach api "$NODE" 6443
kubectl -n app get networkpolicy
```

[ Expected output ]
```text
namespace/app unchanged
serviceaccount/api unchanged
serviceaccount/database unchanged
serviceaccount/gateway unchanged
secret/model-key configured
service/api unchanged
service/database unchanged
service/gateway unchanged
deployment.apps/api unchanged
deployment.apps/database unchanged
deployment.apps/gateway unchanged
networkpolicy.networking.k8s.io/allow-dns created
networkpolicy.networking.k8s.io/api-to-database unchanged
networkpolicy.networking.k8s.io/api-to-gateway created
networkpolicy.networking.k8s.io/database-from-api created
networkpolicy.networking.k8s.io/default-deny unchanged
networkpolicy.networking.k8s.io/gateway-from-api created
networkpolicy.networking.k8s.io/gateway-to-model-provider created
200 {"database": "reachable", "gateway": "answered"}
api       -> database:5432          connected
gateway   -> database:5432          blocked
api       -> 10.244.0.6:8443        blocked
gateway   -> 10.244.0.6:8443        blocked
api       -> 172.18.0.3:6443        blocked
NAME                        POD-SELECTOR   AGE
allow-dns                   <none>         34s
api-to-database             app=api        74s
api-to-gateway              app=api        34s
database-from-api           app=database   34s
default-deny                <none>         74s
gateway-from-api            app=gateway    34s
gateway-to-model-provider   app=gateway    34s
```

`ask` answers again and the API still reaches the database by name. The four paths that connected in Step 7 (gateway to database, API to another network, gateway to that network, API to the API server) are now refused: each waited three seconds and reported `blocked`. The default deny closed everything and the allows opened only the paths in the design, plus DNS.

## Part E: What a clean lint did not prove

### Step 17: Ask the linter what it can see

**Pattern:** before you trust a tool's green result, list what it checks and compare that list with your own requirements.

Your manifests now pass kube-linter, so the linter has nothing more to say. The question is what it was able to say. Take this lab's settings that Parts B to D added and ask the check list about each. The command searches the names and descriptions of all the linter's checks for the words of those settings (capabilities, privilege, seccomp, token, Pod Security, volume) and prints the names that match:

```bash
docker run --rm "$KL" checks list --format json | jq -r '.[] | select((.name + " " + .description) | test("capabilit|privilege|seccomp|token|pod security|volume"; "i")) | .name'
```

[ Expected output ]
```text
access-to-create-pods
access-to-secrets
drop-net-raw-capability
privilege-escalation-container
privileged-container
privileged-ports
scc-deny-privileged-container
```

Of the seven names, three are about this lab's settings: a check that `NET_RAW` is dropped, one for a privileged container and one for privilege escalation, which fires only when a container sets `allowPrivilegeEscalation: true`. The other four are about who may create pods or read Secrets, ports below 1024 and OpenShift. There is no check for a missing `allowPrivilegeEscalation: false`, for `drop: ["ALL"]`, for a seccomp profile, for the token of a ServiceAccount, for the Pod Security label or for the size of an `emptyDir`. In our test, removing any one of those from the finished manifests gave no new finding, with the default checks and with your config. The model key is a different case. The linter's one check about Secrets in the environment, `read-secret-from-env-var`, is off by default. When we switched it on and added the key back to the API, it reported the API and the gateway instead of the gateway alone: it flags every use of a Secret as an environment variable, so it cannot say whether the key is in the right place.

### Step 18: Remove one setting and see who notices

Take out the one setting the check list had no answer for, `allowPrivilegeEscalation: false`, in a copy of the folder. The block lints the copy with your config, and then asks the API server what it makes of the copy, without changing anything (`--dry-run=server` runs the request through the server's admission, and stores nothing). The last line removes the copy:

```bash
rm -rf k8s/p12-gap && cp -R k8s/p12 k8s/p12-gap
grep -v allowPrivilegeEscalation k8s/p12/hardening.yaml > k8s/p12-gap/hardening.yaml
DIR=k8s/p12-gap lint --config /manifests/kube-linter.yaml
kubectl apply -k k8s/p12-gap --dry-run=server 2>&1 | grep -E 'Warning|deployment'
rm -rf k8s/p12-gap
```

[ Expected output ]
```text
exit code: 0
Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false (container "app" must set securityContext.allowPrivilegeEscalation=false)
deployment.apps/api configured (server dry run)
deployment.apps/database configured (server dry run)
deployment.apps/gateway configured (server dry run)
```

The linter says the copy is clean. The API server does not: the namespace label of Step 11 warns that the pods this Deployment would create break the Restricted level. Without the label, the new pods would run with `NoNewPrivs: 0`, which is what the checker reads from the kernel. Three layers looked at the same missing line, and only the linter was blind to it, because it has no check for it. A linter is the cheapest layer and the first, and it needs the other two.

## Check your work

Run the checker again:

```bash
./findesk check p12 | grep -E '^(PASS|FAIL)|checks, score'
```

[ Expected output ]
```text
PASS  linter-config-turns-on-the-extra-checks: your kube-linter config, run on the start manifests, fails them and reports the service-account and network-isolation checks that are off by default
PASS  manifests-pass-the-linter: kube-linter, with your config, finds nothing in the manifests you apply (the folder k8s/p12)
PASS  workloads-answer: the three workloads are available and the API reaches the gateway and the database
PASS  no-unowned-pods: every pod in the namespace is owned by the current revision of the API, the gateway or the database Deployment
PASS  process-is-not-root-and-has-no-capabilities: every container runs as non-root, with no capabilities, no privilege escalation and a seccomp filter
PASS  root-filesystem-is-read-only: the root filesystem of every container is mounted read-only, a write to /tmp still works, and /tmp has a size limit
PASS  no-service-account-token: no container of any workload pod has a Kubernetes token: not mounted by default, not projected, not found in any folder
PASS  one-service-account-per-workload: each workload runs under its own service account, not the default, and no role binding names an account of the namespace
PASS  model-key-only-in-the-gateway: only the gateway holds the model key: its value is in no other pod, in no other Secret and in no other pod's spec
PASS  resource-requests-and-limits: every container has CPU and memory requests and limits
PASS  restricted-level-enforced: the namespace refuses a privileged pod and a root pod, and admits a compliant one
PASS  allowed-paths-connect: API to database, API to gateway and gateway to model provider connect
PASS  blocked-paths-refused: every path inside the cluster that the design does not allow is refused, in both directions between the workloads and from the database
PASS  no-path-out-of-the-cluster: no workload and no new pod reaches the API server, the kubelet or a host outside the pod and service ranges
14/14 checks, score 29/29
```

All fourteen checks pass. The checker did not read your manifests, apart from running the linter on them. It picks the pods to ask by who owns them (the current ReplicaSet of each Deployment), never by a label, and a pod that no Deployment owns fails a check of its own.

- **Linter.** The checker runs kube-linter itself, with your config: on the start manifests (`k8s/p12-start`) it must exit 1 and report the two checks you switched on, and on `k8s/p12` it must exit 0. A config that leaves a check out, a config the linter cannot read and a folder it cannot read all fail.
- **Privileges.** In every container: `/proc/self/status`, the mount table, a write to `/tmp`; a scratch volume with no size limit fails.
- **Identity and key.** Every container and pod spec is searched for a Kubernetes token wherever it is mounted; each pod's ServiceAccount and the namespace's RoleBindings are read. The key's value, read from the Secret and never printed, is searched for in every pod's environment, arguments, files and spec and in every other Secret, whatever they are called.
- **Limits and admission.** Requests and limits of every container; a privileged, a root and a compliant pod offered to the API server.
- **Network inside the cluster.** The paths the application needs, and the paths that must stay closed: in both directions between the workloads, from the database, from a new pod with no allow, from another namespace and to it.
- **Network out of the cluster.** A pod IP of another namespace is inside the pod range, so a rule that opens everything except that range would pass a check made only against pod IPs. The checker also dials, from every workload and a new pod, the API server (by its Service and on the node), the kubelet and `host-listener`, a listener on the node. The node's address is in neither range and needs no internet. A control from a pod with no policy proves first that each target answers.

A manifest that passes the linter and is not hardened, such as the copy of Step 18 with `allowPrivilegeEscalation` left out, still fails this checker: the kernel reports `NoNewPrivs` 0 or the namespace refuses the pod.

## What the check does not prove

- **The linter.** A pass shows that your config turns on two checks and that the files you apply break none of the checks that are on. It does not show that the files are what is running, and it knows nothing about a setting it has no check for (Step 17 lists them). The linter reads only what `kustomization.yaml` lists, and it exits 0 with a warning when it cannot read the folder at all, so a pass in a pipeline needs a reader who has seen it find something once.
- **The allowed paths.** A taken-over API still reads what its database login can read. The database here has no SQL and no logins, so one login per workload ([lesson](./lesson.md#one-identity-per-workload-and-secrets-by-need)) is not exercised.
- **The API can still spend the key.** The API may call the gateway, and the gateway answers a caller with no credential, so a taken-over API cannot read the key but can use it. The gateway needs its own caller authentication and limits: module 14.
- **DNS is a way out.** Every pod may ask the cluster's DNS, which forwards to your resolver, so data can leave inside query names. The checker does not test it.
- **Labels are the identity of a network rule.** Anyone who can create a pod in the namespace can label it `app: api` and get the API's paths, and Restricted admits it. The control is who may create pods (RBAC). The checker fails a pod that no Deployment owns, only when you run it.
- **The node reaches every pod**, for the kubelet's probes, and a host-network pod is usually not matched by these policies (Kubernetes leaves this undefined). Restricted refuses host networking for new pods in the namespace, not on the nodes.
- **`/tmp` is writable and executable.** The service writes scratch files there, so the root is read-only elsewhere. The `sizeLimit` stops a taken-over pod filling the node's disk, but a program written there can run: an `emptyDir` is mounted without `noexec` by default. An AppArmor or SELinux profile, or a volume with mount options, could close it; a Docker or Compose `tmpfs` accepts `noexec` (we ran it with Compose).
- **Every path, and the kernel.** The checker tries the designed paths and a list that must stay closed, not every address and port. Containers share the host's kernel; the settings remove ways in without removing all of them.
- **Policy drift.** Someone can add an allow-all rule next month. The check catches it when you run it. Running it on every change is module 12's job, and the linter is the part that fits there first. It does not catch the allow-all policy either: in our test, with an allow-all egress policy added, the linter's result did not change.
- **Accounts and containers.** The check fails a RoleBinding on an account of the namespace, and does not test what a token could do; it ignores the cluster's own binding for the group of all service accounts. It needs a shell in each container; one without is unreadable and fails.
- **Requests.** Kubernetes fills a missing request from the limit, so the check counts what the running container has and cannot tell whether you wrote it.
- **The key is a fake.** The check shows where the key is, not that a real key is safe in a Secret: by default a Secret is stored unencrypted unless the cluster encrypts it.

## Audit your own workloads

Run these on your own system, not in this lab: the lab folder holds the checker, the tests and the reference solution, so a search here finds those and not your code. Everything above worked on a cluster you created for the lab. These are the same questions for a cluster you run at work. Each one names the command and what a bad answer looks like. Add `--context <your context>` to every `kubectl` command (or set `KUBECONFIG`) so you know which cluster answers, and run them against a copy of the namespace first if you can. Where a command holds a name in angle brackets, such as `<your namespace>`, replace all of it, brackets included, with the value from your system.

1. **Which user and capabilities does each container run with?** Ask the kernel, not the manifest: `kubectl -n <your namespace> exec <your pod> -c <your container> -- grep -E '^(Uid|CapEff|NoNewPrivs|Seccomp):' /proc/self/status`. A `Uid` of 0, a `CapEff` that is not all zeros, `NoNewPrivs` 0 or `Seccomp` 0 is a finding. A container with no shell cannot answer; read what its spec asks for with `kubectl -n <your namespace> get pod <your pod> -o jsonpath='{.spec.securityContext}{"\n"}{.spec.containers[*].securityContext}{"\n"}'`.
2. **Which pods mount a ServiceAccount token, and what may that account do?** `kubectl get pods -A -o json | jq -r '.items[] | select(any(.spec.volumes[]?; .projected.sources[]?.serviceAccountToken != null)) | "\(.metadata.namespace)/\(.metadata.name) \(.spec.serviceAccountName)"'` lists the pods that have one. For each account, `kubectl auth can-i --list --as=system:serviceaccount:<your namespace>:<your service account> -n <your namespace>` (your user needs permission to impersonate service accounts). A token that no code uses, on an account that can do something, is a finding.
3. **Which namespaces enforce a Pod Security level?** `kubectl get ns -L pod-security.kubernetes.io/enforce -L pod-security.kubernetes.io/warn`. An empty `ENFORCE` column is a namespace that refuses nothing.
4. **From inside a pod, what can it reach that it should not?** Test the database of another team, the Kubernetes API server (`kubernetes.default.svc`, port 443) and the node's address on port 10250. Many images have no `nc`, and a command that prints `blocked` whenever `nc` fails would also say `blocked` for a missing tool, which proves nothing. This form tells the two apart: `kubectl -n <your namespace> exec <your pod> -- sh -c 'command -v nc >/dev/null || { echo "no nc in this image: not tested"; exit 0; }; if nc -zw3 <your host> <your port>; then echo connected; else echo "blocked (refused or timed out)"; fi'`. We ran it on this lab's cluster: the lab image has no `nc` and the line was `no nc in this image: not tested`; a `busybox:1.36` pod answered `connected` for an open port and `blocked (refused or timed out)` for a closed port and for an address that does not answer. When the image has no `nc`, attach one in a debug container, which shares the pod's network and so its network policies: `kubectl -n <your namespace> debug <your pod> -c nettest --image=busybox:1.36 --profile=restricted --target=<your container> -- sh -c 'nc -zw3 <your host> <your port> && echo connected || echo blocked'`, then read the result with `kubectl -n <your namespace> logs <your pod> -c nettest`. A debug container stays in the pod until the pod is replaced, and it needs a way to pull its image. The `-z` and `-w` options differ between netcat builds, so use one that supports them (the one in busybox does), or the `reach` helper of Step 6, which uses Python. `connected` where you expected `blocked` is a finding, and `kubectl get networkpolicy -A` tells you which namespaces have no policy at all.
5. **Where is the model provider key mounted?** `kubectl get pods -A -o json | jq -r '.items[] | . as $p | [.. | objects | (.secretKeyRef.name?, .secretRef.name?, .secretName?) | select(. != null)] | unique | select(length > 0) | "\($p.metadata.namespace)/\($p.metadata.name): \(join(","))"'` lists every pod with the Secrets it uses. The key should appear in one workload.
6. **Does your linter have a check for each of these?** Ask it, as in Step 17: for kube-linter, `docker run --rm <your kube-linter image> checks list --format json | jq -r '.[].name'`, then search the list for the word of each setting. In our run it listed 63 checks, none with seccomp, automount or Pod Security in its name. For any other tool, use its command to list rules. A requirement with no check needs a custom check (the last optional section below does one), an admission rule or a live test.

**Where this fits.** Three kinds of tool sit around this work, and each looks at a different thing. A **manifest linter** such as kube-linter reads files. Its README says it "analyzes Kubernetes YAML files, Helm charts, and Kustomize manifests, and checks them against a variety of best practices" and returns a non-zero exit code on a failed check; it knows nothing about the cluster. An **admission policy engine**, such as Kyverno or OPA Gatekeeper, decides at admission whether an object reaches the API server, as the built-in Pod Security Admission does in this lab. Kyverno (background scans) and Gatekeeper (audit) can also scan existing objects and report them, but neither looks at the network or at what a process does inside a container. A **cluster scanner** such as kubescape ("Scan clusters, YAML files, and Helm charts against NSA-CISA, MITRE ATT&CK®, and CIS Benchmarks") or kube-bench (it "checks whether Kubernetes is deployed securely by running the checks documented in the CIS Kubernetes Benchmark", that is the cluster's own setup) reports against a published list, so what it says is only as wide as the list. We ran only kube-linter and the cluster's own features here, and took the others from their own documentation, so what they would report on this application is untested. Of all of these, only the live probe asks the running workload.

## Summary

You linted the manifests with kube-linter and saw what it reports and what it has no check for. You reproduced what a taken-over workload can reach: root, capabilities, a writable filesystem, a token, the model key and the whole network. You removed what the workloads do not need, gave each an identity with no token, kept the key in the one workload that uses it, made the namespace refuse pods that break the Restricted level, and closed the network with a default deny and explicit allows that you tested with real connections, inside the cluster and out of it. The checker confirmed each control from inside the running cluster, and the same checker fails a manifest that the linter passes. Module 14 asks what happens if someone gets the model key anyway.

---

## Optional: Changed scenario: a new sidecar that asks for more than it needs

The team wants a log shipper next to the API. A **sidecar** is a second container in the same pod. The vendor's manifest runs it as root and adds the `NET_ADMIN` capability, which lets a process change network settings, although a log shipper needs neither. This section shows what the linter and the namespace each say about it, why the patch of Part B does not cover it, and what you give it. Time: about 10 minutes.

`./findesk optional p12` puts the vendor's patch in `k8s/p12/shipper-patch.yaml` and lists it in `kustomization.yaml` for the API Deployment (running it twice lists it once). Lint the folder first, as a reviewer would, and then apply it. The rollout cannot finish, so the command stops waiting after 30 seconds:

```bash
./findesk optional p12
lint --config /manifests/kube-linter.yaml
kubectl apply -k k8s/p12 && kubectl -n app rollout status deploy/api --timeout=30s
```

[ Expected output ]
```text
optional p12: the log shipper patch added as k8s/p12/shipper-patch.yaml and listed in kustomization.yaml for the api Deployment
Error: found 5 lint errors
exit code: 1
   1 drop-net-raw-capability
   1 no-read-only-root-fs
   1 run-as-non-root
   1 unset-cpu-requirements
   1 unset-memory-requirements
namespace/app unchanged
serviceaccount/api unchanged
serviceaccount/database unchanged
serviceaccount/gateway unchanged
secret/model-key configured
service/api unchanged
service/database unchanged
service/gateway unchanged
Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false (container "shipper" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "shipper" must set securityContext.capabilities.drop=["ALL"]; container "shipper" must not include "NET_ADMIN" in securityContext.capabilities.add), runAsUser=0 (container "shipper" must not set runAsUser=0)
deployment.apps/api configured
deployment.apps/database unchanged
deployment.apps/gateway unchanged
networkpolicy.networking.k8s.io/allow-dns unchanged
networkpolicy.networking.k8s.io/api-to-database unchanged
networkpolicy.networking.k8s.io/api-to-gateway unchanged
networkpolicy.networking.k8s.io/database-from-api unchanged
networkpolicy.networking.k8s.io/default-deny unchanged
networkpolicy.networking.k8s.io/gateway-from-api unchanged
networkpolicy.networking.k8s.io/gateway-to-model-provider unchanged
Waiting for deployment "api" rollout to finish: 0 out of 1 new replicas have been updated...
error: timed out waiting for the condition
```

The linter reports the shipper before anything is applied: it runs as root, its root filesystem is writable and it has no limits (and it does not drop `NET_RAW`). It does not mention `NET_ADMIN`, and it does not mention privilege escalation. The namespace does: the API Deployment was accepted, because the Pod Security check runs when a pod is created, not when a Deployment is saved, and the new pod is what the namespace refuses, for the rules the linter had no check for. The Deployment's ReplicaSet reports it as an event; the command prints the latest one, wrapped to fit:

```bash
kubectl -n app get events --field-selector reason=FailedCreate -o jsonpath='{.items[-1].message}' | fold -s -w 110; echo
```

[ Expected output ]
```text
(combined from similar events): Error creating: pods "api-86b6bffb7c-mxzb7" is forbidden: violates 
PodSecurity "restricted:latest": allowPrivilegeEscalation != false (container "shipper" must set 
securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "shipper" must set 
securityContext.capabilities.drop=["ALL"]; container "shipper" must not include "NET_ADMIN" in 
securityContext.capabilities.add), runAsUser=0 (container "shipper" must not set runAsUser=0)
```

The pod name in the message differs. It names the rule and the container: the pod needs `allowPrivilegeEscalation: false`, no added capabilities and a non-root user for the container `shipper`. Meanwhile the old API pod keeps serving, so nothing is down. The hardening patch of Part B reaches only the container named `app`, so the new container has none of it.

Give the shipper only what it needs, which is nothing special. In `k8s/p12/shipper-patch.yaml`, replace the comment line and the four lines under it (`securityContext:`, `runAsUser: 0`, `capabilities:` and `add: ["NET_ADMIN"]`, five lines in all) with the settings of Part B for this container and its own resource requests and limits. The pod-level settings of the patch already apply to every container of the pod:

Filename: `k8s/p12/shipper-patch.yaml`

```yaml
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          resources:
            requests:
              cpu: 20m
              memory: 32Mi
            limits:
              cpu: 100m
              memory: 64Mi
```

Apply the file and wait for the rollout; on a slow machine, run the `rollout status` command again if it times out. Lint again, then run the optional checker. It holds the three sidecar checks and the Compose check of the next section, which fails until you do that section:

```bash
kubectl apply -k k8s/p12 && kubectl -n app rollout status deploy/api --timeout=240s
lint --config /manifests/kube-linter.yaml
./findesk check p12-optional | grep -E '^(PASS|FAIL)|checks, score'
```

[ Expected output ]
```text
namespace/app unchanged
serviceaccount/api unchanged
serviceaccount/database unchanged
serviceaccount/gateway unchanged
secret/model-key configured
service/api unchanged
service/database unchanged
service/gateway unchanged
deployment.apps/api configured
deployment.apps/database unchanged
deployment.apps/gateway unchanged
networkpolicy.networking.k8s.io/allow-dns unchanged
networkpolicy.networking.k8s.io/api-to-database unchanged
networkpolicy.networking.k8s.io/api-to-gateway unchanged
networkpolicy.networking.k8s.io/database-from-api unchanged
networkpolicy.networking.k8s.io/default-deny unchanged
networkpolicy.networking.k8s.io/gateway-from-api unchanged
networkpolicy.networking.k8s.io/gateway-to-model-provider unchanged
Waiting for deployment "api" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "api" rollout to finish: 1 old replicas are pending termination...
deployment "api" successfully rolled out
exit code: 0
PASS  sidecar-pod-is-admitted: the API pod runs with its second container, the log shipper
PASS  every-container-is-hardened: every container of every pod, the shipper included, runs as non-root, with no capabilities and no privilege escalation
PASS  every-container-has-a-read-only-root-filesystem: the root filesystem of every container, the shipper included, is mounted read-only
PASS  every-container-has-limits: every container, the shipper included, has CPU and memory requests and limits
FAIL  compose-container-is-hardened: the Compose container runs as non-root with no capabilities, no privilege escalation, a read-only root filesystem with a writable /tmp, and a memory limit
4/5 checks, score 8/11
```

The `Waiting for` lines differ as before. The linter is clean again, and the four checks about the sidecar pass. The Compose check fails because you have not done the next section. The checker reads every container of every pod, so a privileged or unlimited sidecar is caught the same way.

One more fact about sidecars. A network policy selects pods, not containers, so the shipper shares the API pod's network identity and every path the API is allowed. Check from inside the shipper:

```bash
kubectl -n app exec deploy/api -c shipper -- python -c "$DIAL" database 5432
```

[ Expected output ]
```text
connected
```

The shipper reaches the database because the API may. Hardening a sidecar limits what it can do on the node and in the filesystem. It does not narrow the network. If the shipper must not reach the database, it needs its own pod and its own labels.

## Optional: Apply the same hardening to the Docker Compose profile

Not every team runs on Kubernetes. The same settings exist as keys of a Compose service, and as flags of `docker run`. This section stands on its own: it needs the cluster only because the optional checker is one command for both sections. If you did not do the sidecar section, its four checks fail, and the Compose check is the one this section is about. `./findesk optional p12-compose` puts a Compose file for the API service in `k8s/p12/compose.yaml`; it starts as root with everything allowed. Start it and run the optional checker for the baseline. The output below is from a run that did the sidecar section first. Time: about 10 minutes.

```bash
./findesk optional p12-compose && docker compose -f k8s/p12/compose.yaml up -d
./findesk check p12-optional | grep -E '^(PASS|FAIL)|checks, score'
```

[ Expected output ]
```text
optional p12-compose: the Compose file added as k8s/p12/compose.yaml
 Network findesk-p12_default Creating 
 Network findesk-p12_default Created 
 Container findesk-p12-assistant-1 Creating 
 Container findesk-p12-assistant-1 Created 
 Container findesk-p12-assistant-1 Starting 
 Container findesk-p12-assistant-1 Started 
PASS  sidecar-pod-is-admitted: the API pod runs with its second container, the log shipper
PASS  every-container-is-hardened: every container of every pod, the shipper included, runs as non-root, with no capabilities and no privilege escalation
PASS  every-container-has-a-read-only-root-filesystem: the root filesystem of every container, the shipper included, is mounted read-only
PASS  every-container-has-limits: every container, the shipper included, has CPU and memory requests and limits
FAIL  compose-container-is-hardened: the Compose container runs as non-root with no capabilities, no privilege escalation, a read-only root filesystem with a writable /tmp, and a memory limit
4/5 checks, score 8/11
```

Add the six settings as keys of the `assistant` service: a non-root user, a read-only root filesystem with a scratch folder (`tmpfs`), no capabilities, no privilege escalation, and limits on memory, CPU and the number of processes. Then start the service again, which recreates the container, and run the checker. The block writes the whole file, hardened keys included, so running it again is safe:

```bash
cat > k8s/p12/compose.yaml <<'YML'
# The same API service on Docker Compose, with the six hardening settings.
name: ${FINDESK_PROJECT:-findesk}-p12
services:
  assistant:
    image: findesk-workload:1.0.0
    environment:
      ROLE: api
    user: "10001:10001"
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    mem_limit: 128m
    cpus: 0.25
    pids_limit: 100
YML
docker compose -f k8s/p12/compose.yaml up -d
./findesk check p12-optional | grep -E '^(PASS|FAIL)|checks, score'
```

[ Expected output ]
```text
 Container findesk-p12-assistant-1 Recreate 
 Container findesk-p12-assistant-1 Recreated 
 Container findesk-p12-assistant-1 Starting 
 Container findesk-p12-assistant-1 Started 
PASS  sidecar-pod-is-admitted: the API pod runs with its second container, the log shipper
PASS  every-container-is-hardened: every container of every pod, the shipper included, runs as non-root, with no capabilities and no privilege escalation
PASS  every-container-has-a-read-only-root-filesystem: the root filesystem of every container, the shipper included, is mounted read-only
PASS  every-container-has-limits: every container, the shipper included, has CPU and memory requests and limits
PASS  compose-container-is-hardened: the Compose container runs as non-root with no capabilities, no privilege escalation, a read-only root filesystem with a writable /tmp, and a memory limit
5/5 checks, score 11/11
```

All five optional checks pass if you did both sections. The checker asks Docker and the kernel in the running container: the user id, the capability set, `NoNewPrivs`, a refused write to the root filesystem, a working write to `/tmp` and a memory limit. Compose has no equivalent of the Pod Security label or of network policies per pod: to keep another container on the host from reaching this one, you put them on separate networks, which this project does not cover.

The same settings as flags are what you use for a one-off container, a CI job or a host that has Docker and no Compose. The block runs the workload image with them, adds `noexec` and `nosuid` to the scratch folder (a Compose `tmpfs` entry such as `/scratch:rw,noexec,nosuid` accepts the same options, as we checked with a small Compose file; the checker does not test them) and asks the kernel what it sees:

```bash
docker run --rm --user 10001:10001 --read-only --tmpfs /tmp:size=16m,noexec,nosuid --cap-drop ALL --security-opt no-new-privileges:true --memory 128m --cpus 0.25 --pids-limit 100 --network none --entrypoint sh findesk-workload:1.0.0 -c 'exec 2>&1; id -u; grep -E "^(CapEff|NoNewPrivs)" /proc/self/status; echo x > /etc/probe || echo "write refused"; echo x > /tmp/ok && echo "write to /tmp works"'
```

[ Expected output ]
```text
10001
CapEff:	0000000000000000
NoNewPrivs:	1
sh: 1: cannot create /etc/probe: Read-only file system
write refused
write to /tmp works
```

The user, the capability set and `NoNewPrivs` match what the cluster showed in Step 10, and the root filesystem refuses the write while `/tmp` takes it. Kubernetes and Docker take the same settings in different spelling: `securityContext.runAsUser` and `--user`, `readOnlyRootFilesystem` and `--read-only`, `capabilities.drop` and `--cap-drop`, `allowPrivilegeEscalation: false` and `--security-opt no-new-privileges`, resource limits and `--memory`, `--cpus`.

## Optional: Close a gap with a check of your own

Step 17 found no check for a missing `allowPrivilegeEscalation: false`. A linter that cannot be extended leaves you with a list of things to remember; kube-linter can be extended. Its `cel-expression` template runs a short expression, written in CEL (the Common Expression Language that Kubernetes itself uses for validation rules), against every object. The expression must return a string: an empty one means the object passes and any other text is the finding. Time: about 10 minutes.

**Try it first.** Before you read the answer, write `k8s/p12/kube-linter-own.yaml`: your two checks from Step 2, plus a custom check named `privilege-escalation-not-disabled` for Deployments, which returns a message for any container that does not set `allowPrivilegeEscalation` to false and an empty string otherwise. Where to look: a custom check is an entry of a `customChecks` list, with a `name`, a `description`, a `remediation`, a `scope` (its `objectKinds` list takes `DeploymentLike` for Deployments and the other workload kinds) and a `template` with its `params`. Use the template `cel-expression`. Its one parameter is named `check` (not `expression`: the linter's error for a wrong key says only that the key is invalid and does not list the valid ones). kube-linter's [configuration guide](https://github.com/stackrox/kube-linter/blob/v0.8.3/docs/configuring-kubelinter.md) ("Run custom checks" and "Extend custom checks") shows the layout of an entry, and the [template reference](https://github.com/stackrox/kube-linter/blob/v0.8.3/docs/generated/templates.md#cel) lists the parameter. The linter also lists its templates and their parameters itself, with `docker run --rm "$KL" templates list`. In the expression, `object` is the Kubernetes object being checked, and the containers of a Deployment are `object.spec.template.spec.containers`.

<details>
<summary>The answer</summary>

Filename: `k8s/p12/kube-linter-own.yaml`

```yaml
# The checks of kube-linter.yaml, plus one check of our own: every container must set allowPrivilegeEscalation to false
checks:
  include:
    - default-service-account
    - non-isolated-pod
    - privilege-escalation-not-disabled
customChecks:
  - name: privilege-escalation-not-disabled
    description: Every container must set allowPrivilegeEscalation to false.
    remediation: Set securityContext.allowPrivilegeEscalation to false on the container.
    scope:
      objectKinds:
        - DeploymentLike
    template: cel-expression
    params:
      check: >-
        object.spec.template.spec.containers.all(c,
        has(c.securityContext) && has(c.securityContext.allowPrivilegeEscalation) &&
        c.securityContext.allowPrivilegeEscalation == false)
        ? "" : "a container does not set allowPrivilegeEscalation to false"
```

`all(c, ...)` is true when every container satisfies the condition, and the `? :` turns that into an empty string or a message.

</details>

Run it on the finished manifests and on a copy with the setting removed, the copy of Step 18:

```bash
rm -rf k8s/p12-gap && cp -R k8s/p12 k8s/p12-gap
grep -v allowPrivilegeEscalation k8s/p12/hardening.yaml > k8s/p12-gap/hardening.yaml
lint --config /manifests/kube-linter-own.yaml
DIR=k8s/p12-gap lint --config /manifests/kube-linter-own.yaml
rm -rf k8s/p12-gap
```

[ Expected output ]
```text
exit code: 0
Error: found 3 lint errors
exit code: 1
   3 privilege-escalation-not-disabled
```

Your config passes the finished manifests and reports the copy once per workload, with the check you wrote. The checker does not use this file, so its results do not change. The limit is the same as for any lint: the check sees what is in the files. It is a gate for review and for a pipeline, and the namespace label and the live probes remain what stops a pod that gets around it.

## Teardown

The cluster uses memory until you delete it. `./findesk k8s down` deletes the `findesk` kind cluster (only if this project created it), the kubeconfig file and the log files in this folder, and it stops the Compose project of the optional section if it is running, whatever order you did the optional sections in and whether or not you ran `./findesk reset p12` in between. It leaves your other clusters and contexts alone. Nothing from this project is needed by the next one:

```bash
./findesk k8s down && unset KUBECONFIG
```

[ Expected output ]
```text
Compose project findesk-p12 stopped and removed
kind cluster findesk deleted
```

The first line appears only if the Compose project is running.

What stays on your machine: the database volume and the application image of the other projects (about 700 MB on disk, about 200 MB compressed) if you ran them, the workload image `findesk-workload:1.0.0` (about 200 MB on disk), the linter image (about 15 MB compressed, 61 MB on disk), the node image of kind, `kindest/node` (about 1.3 GB on disk), the base image `python:3.13.18-slim`, two small files in the lab folder (`.findesk-up.log` and `.lint.json`) and your edited copy of the manifests in `k8s/p12`. To get the disk back, run `./findesk clean`: it removes the database volume and every image this lab built, the workload image included. The images pulled from a registry stay; remove the linter with `docker image rm ghcr.io/stackrox/kube-linter:v0.8.3`, the node image with `docker image rm $(docker image ls -q kindest/node | sort -u)` (kind pulls it by digest, so `docker image ls` can list it a second time with no tag; we saw this on our machine, and the command passes both image IDs to `docker image rm`; we did not run the removal), and the base image with `docker image rm python:3.13.18-slim`, only if no other project of yours uses them. `./findesk reset p12` puts the start manifests back in `k8s/p12`.
