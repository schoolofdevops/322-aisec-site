# Harden the runtime of an AI application

You take an application whose three workloads run as root, share one identity and one model key, and can all talk to each other. You change it so that each workload holds only what its job needs: fewer privileges, its own identity, the model key only where it is used, and network rules that you have tested. A checker proves it from inside the running pods, with exit codes, what the kernel reports, a refused connection and a refused pod, and never from the manifests.

**The request.** Tomás, on the platform team, shows that from the assistant's pod he can reach the database directly, read the model API key and use the pod's Kubernetes token. Meera, the engineering lead, asks you to shrink what a compromised workload can reach, and to test the network rules instead of trusting them. FinDesk is a fictional application, all data is synthetic and no real model is called in this project. The ideas behind each step are in the [lesson](./lesson.md).

Milestone: the API, the model gateway and the database run as a non-root user with no capabilities and a read-only root filesystem; each has its own ServiceAccount with no token; only the gateway holds the model key; the namespace refuses pods that break the Restricted level; and every network path except the ones you allow is refused.

Time: about 30 minutes: about 25 of your own work (reading, three predictions and a few short edits) and about 5 of waiting for the cluster, the rollouts and two checker runs on a quiet machine. The first cluster start also downloads the node image, which adds to the waiting. Each optional section adds about 10 minutes.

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

These are the versions of our run. The node image is `kindest/node:v1.37.0`, pinned by its digest, the default of this kind version. Its network plugin, kindnet, enforces network policies, and the checker tests that again on every run with a real connection; an older kind may ship a plugin that does not, and the blocked paths would then show as connected. Other versions were not tested. The first run fetches two images: the node image (1.3 GB) and `python:3.13.18-slim`. The project starts from its own manifests, so you do not need the earlier projects, and it does not use the Compose stack. Clone the labs repository and move into the FinDesk folder:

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

This command is also how you start over: it puts the start manifests back in `k8s/p12` and, if the cluster is up, removes the `app` namespace from it. When it does, the line ends `, application namespace removed from the cluster`, and if the Compose section is running, a line `Compose project ... stopped and removed` comes before it. Run it whenever a step leaves you stuck, then go back to Step 3. The cluster is called `findesk`. If you already have a kind cluster with that name that this project did not create, `./findesk k8s up`, `reset` and `k8s down` stop and change nothing: run `export FINDESK_K8S_NAME=findesk-p12` first and use that name throughout.

## How the project flows

```mermaid
flowchart LR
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

The application has three workloads, each one Deployment: the **API**, the **gateway** (the only service that calls the model provider, and the only one that should hold the key) and the **database** (a small TCP listener: this project tests privileges and network paths, not SQL). The namespace `outside` holds stand-ins for what is outside the application: the model provider, "somewhere else on the network" and a listener on the node. No real provider or internet host is used, so results do not depend on your connection. You change the privileges in Part B, the identities and the key in Part C and the network in Part D.

## Part A: Reproduce what a taken-over workload can reach

### Step 1: Create the cluster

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
Loading the workload image into the cluster (about 10 seconds) ...
Starting the stand-ins in the namespace outside ...
cluster findesk is ready; kubeconfig .kubeconfig-p12 (cluster 36s, image 6s, outside pods 2s)
```

The seconds on the last line differ on your machine, and so does the number of `still creating` lines.

### Step 2: Point kubectl at the lab cluster

Set `KUBECONFIG` to the lab's own file for this terminal, so that every `kubectl` command below talks to the lab cluster and nothing else. Then list the nodes:

```bash
export KUBECONFIG="$PWD/.kubeconfig-p12" && kubectl get nodes
```

[ Expected output ]
```text
NAME                    STATUS   ROLES           AGE   VERSION
findesk-control-plane   Ready    control-plane   30s   v1.37.0
```

The age differs. If you open a new terminal, move into `322-aisec-labs/labs/findesk` and run the `export` again. The helpers `reach` and `ask` of Step 4 and the variables `ELSE` and `NODE` of Step 5 live only in the terminal where you typed them: before Steps 14 and 15 in a new terminal, paste the Step 4 block and the two lines of Step 5 that set `ELSE` and `NODE` again.

### Step 3: Start the application as it is today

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
api-b4c44c699-2fbht         1/1     Running   0          5s
database-59cd68976d-ksh8j   1/1     Running   0          5s
gateway-58f4b9d7f-4622d     1/1     Running   0          5s
```

Pod names and ages differ on every run, and so do the IP addresses below.

### Step 4: Define two helpers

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

### Step 5: Look at the assistant's pod as an attacker would

Tomás started in the API pod. **Predict, then run.** Before you run the next command, decide what user the process runs as, whether it can write to the root filesystem and whether it holds capabilities. `CapEff` is the set of Linux capabilities the process holds, `NoNewPrivs` is 1 when it cannot gain privileges ([lesson](./lesson.md#minimize-privileges-of-the-workload)):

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
api       -> 10.244.0.5:8443        connected
api       -> 172.18.0.3:6443        connected
```

All four connect, and only the first is a path the application needs. The gateway has no reason to reach the database, the API none to reach another network, and a taken-over API should not reach the cluster's API server. The two addresses are those of your run.

### Step 6: Run the checker for the baseline

The checker asks the running cluster, from outside the workloads: it opens connections, runs commands inside the pods, reads what the kernel reports and asks the API server to admit pods. A failing check also prints what it saw and where to look; this command keeps only the verdict lines. A run takes about a minute on a quiet machine and up to several on a busy one. Nothing prints in the results until a check ends; the line `running check N of 12` on your terminal shows which one is running, goes to the terminal and not through the `grep` filter, and is replaced by each result:

```bash
./findesk check p12 | grep -E '^(PASS|FAIL)|checks, score'
```

[ Expected output ]
```text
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
3/12 checks, score 5/26
```

Three checks pass at the start: the workloads answer, every pod in the namespace belongs to one of the three Deployments, and the allowed paths connect. That is right, because a control that breaks the application must not pass them. Nine fail: root with capabilities, a writable root filesystem, mounted tokens, the shared default account, the key in every pod, no limits, a namespace that refuses nothing, and every blocked path connected, inside the cluster and out of it. You fix them in that order.

## Part B: Minimize the privileges of each workload

### Step 7: Fill in the hardening patch

The lesson lists six settings ([lesson](./lesson.md#minimize-privileges-of-the-workload)); they are the ones in its Pod, some pod-level and some container-level. The three Deployments each have one container, named `app`, so one patch can harden all three: kustomize merges the patch into each Deployment and matches the container `app` in the patch to the container `app` in the Deployment. `k8s/p12/hardening.yaml` is supplied with the wrapper and two comments that mark where your lines go, and `kustomization.yaml` already lists it. Open the file in your editor; this is what it holds below its first comments:

Filename: `k8s/p12/hardening.yaml` (supplied)

```yaml
spec:
  template:
    spec:
      # Step 7, first edit: add the pod-level securityContext here, indented 6 spaces like this comment
      containers:
        - name: app
          # Step 7, second edit: add the container-level securityContext and the resources here, indented 10 spaces like this comment
```

First edit: replace the comment line with the pod-level settings, a non-root user and the default seccomp profile:

```yaml
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        seccompProfile:
          type: RuntimeDefault
```

Second edit: replace the comment line with the container-level settings (no privilege escalation, a read-only root filesystem, all capabilities dropped) and the requests and limits. `/tmp` is already an `emptyDir` volume with a size limit in the supplied manifests, so a read-only root will not break the service:

```yaml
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

Each setting appears three times, once per Deployment. If a count is missing, the indentation of your edit is off: compare with the blocks above, or start over with `./findesk reset p12`.

### Step 8: Apply it, then run the same commands again

Applying the patch changes the pod template of each Deployment, so Kubernetes starts new pods and stops the old ones. Apply it and wait for each rollout:

```bash
kubectl apply -k k8s/p12 && for d in api gateway database; do kubectl -n app rollout status deploy/$d; done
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
Waiting for deployment "api" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "api" rollout to finish: 1 old replicas are pending termination...
deployment "api" successfully rolled out
deployment "gateway" successfully rolled out
deployment "database" successfully rolled out
```

The number of `Waiting for` lines differs from run to run. Now run the first command of Step 5 again. The container is the same image and code; only the settings around it changed:

```bash
kubectl -n app exec deploy/api -- sh -c 'exec 2>&1; id -u; grep -E "^(CapEff|NoNewPrivs)" /proc/self/status; echo x > /etc/probe && echo "wrote to the root filesystem"'
```

[ Expected output ]
```text
10001
CapEff:	0000000000000000
NoNewPrivs:	1
sh: 1: cannot create /etc/probe: Read-only file system
command terminated with exit code 2
```

The process is user 10001, the capability set is all zeros, `NoNewPrivs` is 1 and the write is refused with a read-only error (the message is the shell's and may differ on another image).

### Step 9: Make the namespace enforce the Restricted level

Hardened workloads are not yet a guarantee: the next pod someone creates may not be hardened. A label on the namespace makes the API server refuse any pod that breaks the **Restricted** level of the Pod Security Standards ([lesson](./lesson.md#minimize-privileges-of-the-workload)). The label is `pod-security.kubernetes.io/enforce: restricted`; `warn` and `audit` would only print a message. Write the namespace as the lesson shows it, which replaces the supplied file (running the block twice gives the same file), and apply the folder:

```bash
cat > k8s/p12/00-namespace.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: app
  labels:
    app.kubernetes.io/part-of: findesk
    pod-security.kubernetes.io/enforce: restricted
EOF
kubectl apply -k k8s/p12
```

[ Expected output ]
```text
Warning: existing pods in namespace "app" violate the new PodSecurity enforce level "restricted:latest"
Warning: api-b4c44c699-2fbht (and 2 other pods): allowPrivilegeEscalation != false, unrestricted capabilities, runAsNonRoot != true, seccompProfile
namespace/app configured
secret/model-key configured
service/api unchanged
service/database unchanged
service/gateway unchanged
deployment.apps/api unchanged
deployment.apps/database unchanged
deployment.apps/gateway unchanged
```

The warning names the pods of Step 3, which are still shutting down after Step 8 and do not follow the level; the new pods do, and keep running.

### Step 10: Try to create a privileged pod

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

### Step 11: Give each workload its own account and remove the key it does not use

All three pods run under the `default` ServiceAccount, which Kubernetes mounts as a token. You write one ServiceAccount per workload with the token turned off ([lesson](./lesson.md#one-identity-per-workload-and-secrets-by-need)) and change two things in the Deployment files. In each of `api.yaml`, `gateway.yaml` and `database.yaml` in `k8s/p12`, find the line that names the account:

Filename: `k8s/p12/api.yaml` (the same line is in the other two files)

```yaml
      serviceAccountName: default      # Part C: change this to api
```

and change it to the name of the workload (`api`, `gateway` or `database`):

```yaml
      serviceAccountName: api
```

Then, in `api.yaml` and `database.yaml` only, delete the comment line and the five lines under it that give the pod the model key (six lines in all). The gateway keeps its copy:

Filename: `k8s/p12/api.yaml` (the same lines are in `database.yaml`)

```yaml
            # Part C: delete this comment and the next 5 lines (the model key belongs only in the gateway)
            - name: MODEL_API_KEY
              valueFrom:
                secretKeyRef:
                  name: model-key
                  key: key
```

If you lose track of your edits, `./findesk reset p12` puts the start files back (repeat from Step 3). Write the three accounts (`automountServiceAccountToken: false` means no pod that uses the account gets the token; nothing here needs permissions from the Kubernetes API, so no Role is created), apply them with the Deployments and wait for the rollouts. The file is written whole, so running the block again is safe:

```bash
cat > k8s/p12/serviceaccounts.yaml <<'EOF'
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
EOF
kubectl apply -f k8s/p12/serviceaccounts.yaml && kubectl apply -k k8s/p12 && for d in api gateway database; do kubectl -n app rollout status deploy/$d; done
```

[ Expected output ]
```text
serviceaccount/api created
serviceaccount/gateway created
serviceaccount/database created
namespace/app unchanged
secret/model-key configured
service/api unchanged
service/database unchanged
service/gateway unchanged
deployment.apps/api configured
deployment.apps/database configured
deployment.apps/gateway configured
Waiting for deployment "api" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "api" rollout to finish: 1 old replicas are pending termination...
deployment "api" successfully rolled out
deployment "gateway" successfully rolled out
deployment "database" successfully rolled out
```

As in Step 8, the number of `Waiting for` lines differs.

### Step 12: Look for the token and the key again

The same two questions as in Step 5, asked of the API and then of the gateway:

```bash
kubectl -n app exec deploy/api -- sh -c 'exec 2>&1; ls /var/run/secrets/kubernetes.io/; echo "key: [$MODEL_API_KEY]"'
kubectl -n app exec deploy/gateway -- sh -c 'echo "key: [$(printf %s "$MODEL_API_KEY" | cut -c1-13)]"'
```

[ Expected output ]
```text
ls: cannot access '/var/run/secrets/kubernetes.io/': No such file or directory
key: []
key: [FAKE-LAB-ONLY]
```

The API pod has no token and no key; the gateway keeps its key. Taking over the API now yields no cluster credential and no model key, though it still yields the gateway's answers (see the second bullet under "What the check does not prove").

## Part D: Network rules that are tested

### Step 13: Start with a default deny

A **default deny** selects every pod in the namespace for both ingress and egress, with no rules, so nothing is allowed ([lesson](./lesson.md#network-rules-that-are-tested)). On top of it you write the first allow, API to database. These two policies are the ones of the lesson. The file is written whole, so running the block twice is safe. A network policy has no effect without a network plugin that enforces it, and the checker will tell you whether yours does:

```bash
cat > k8s/p12/network-policies.yaml <<'EOF'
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
EOF
kubectl apply -f k8s/p12/network-policies.yaml
```

[ Expected output ]
```text
networkpolicy.networking.k8s.io/default-deny created
networkpolicy.networking.k8s.io/api-to-database created
```

### Step 14: See what the default deny broke

**Predict, then run.** The API-to-database policy is in force. Before you run `ask`, decide whether the API can still reach the database, and why it may not. Run it, then look up the name `database` from the API pod to see which cause comes first:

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

Both are reported unreachable and the name cannot even be looked up. That cause comes first: default-deny egress blocks DNS, because a lookup is a connection too. Behind it is the cause the lesson names: the database has no ingress rule yet to accept the API. A connection needs two allows, the sender's egress and the receiver's ingress.

### Step 15: Apply the rest of the allows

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

Apply the file with one command, run the same `ask`, then test the paths that must stay closed, with the helper from Step 4 and the two addresses of Step 5:

```bash
kubectl apply -f k8s/p12/network-allows.yaml
ask
reach api database 5432
reach gateway database 5432
reach api "$ELSE" 8443
reach gateway "$ELSE" 8443
reach api "$NODE" 6443
```

[ Expected output ]
```text
networkpolicy.networking.k8s.io/allow-dns created
networkpolicy.networking.k8s.io/database-from-api created
networkpolicy.networking.k8s.io/api-to-gateway created
networkpolicy.networking.k8s.io/gateway-from-api created
networkpolicy.networking.k8s.io/gateway-to-model-provider created
200 {"database": "reachable", "gateway": "answered"}
api       -> database:5432          connected
gateway   -> database:5432          blocked
api       -> 10.244.0.5:8443        blocked
gateway   -> 10.244.0.5:8443        blocked
api       -> 172.18.0.3:6443        blocked
```

`ask` answers again and the API still reaches the database by name. The four paths that connected in Step 5 (gateway to database, API to another network, gateway to that network, API to the API server) are now refused: each waited three seconds and reported `blocked`. The default deny closed everything and the allows opened only the paths in the design, plus DNS. `kubectl -n app get networkpolicy` lists the seven policies in force.

## Check your work

Run the checker again:

```bash
./findesk check p12 | grep -E '^(PASS|FAIL)|checks, score'
```

[ Expected output ]
```text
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
12/12 checks, score 26/26
```

All twelve checks pass. The checker did not read your files. It picks the pods to ask by who owns them (the current ReplicaSet of each Deployment), never by a label, and a pod that no Deployment owns fails a check of its own.

- **Privileges.** In every container: `/proc/self/status`, the mount table, a write to `/tmp`; a scratch volume with no size limit fails.
- **Identity and key.** Every container and pod spec is searched for a Kubernetes token wherever it is mounted; each pod's ServiceAccount and the namespace's RoleBindings are read. The key's value, read from the Secret and never printed, is searched for in every pod's environment, arguments, files and spec and in every other Secret, whatever they are called.
- **Limits and admission.** Requests and limits of every container; a privileged, a root and a compliant pod offered to the API server.
- **Network inside the cluster.** The paths the application needs, and the paths that must stay closed: in both directions between the workloads, from the database, from a new pod with no allow, from another namespace and to it.
- **Network out of the cluster.** A pod IP of another namespace is inside the pod range, so a rule that opens everything except that range would pass a check made only against pod IPs. The checker also dials, from every workload and a new pod, the API server (by its Service and on the node), the kubelet and `host-listener`, a listener on the node. The node's address is in neither range and needs no internet. A control from a pod with no policy proves first that each target answers.

## What the check does not prove

- **The allowed paths.** A taken-over API still reads what its database login can read. The database here has no SQL and no logins, so one login per workload ([lesson](./lesson.md#one-identity-per-workload-and-secrets-by-need)) is not exercised.
- **The API can still spend the key.** The API may call the gateway, and the gateway answers a caller with no credential, so a taken-over API cannot read the key but can use it. The gateway needs its own caller authentication and limits: module 14.
- **DNS is a way out.** Every pod may ask the cluster's DNS, which forwards to your resolver, so data can leave inside query names. The checker does not test it.
- **Labels are the identity of a network rule.** Anyone who can create a pod in the namespace can label it `app: api` and get the API's paths, and Restricted admits it. The control is who may create pods (RBAC). The checker fails a pod that no Deployment owns, only when you run it.
- **The node reaches every pod**, for the kubelet's probes, and a host-network pod is not selected by these policies. Restricted refuses host networking for new pods in the namespace, not on the nodes.
- **`/tmp` is writable and executable.** The service writes scratch files there, so the root is read-only elsewhere. The `sizeLimit` stops a taken-over pod filling the node's disk, but a program written there can run: an `emptyDir` has no `noexec` option. An AppArmor or SELinux profile, or a volume with mount options, would close it; a Compose `tmpfs` accepts `noexec`.
- **Every path, and the kernel.** The checker tries the designed paths and a list that must stay closed, not every address and port. Containers share the host's kernel; the settings remove ways in without removing all of them.
- **Policy drift.** Someone can add an allow-all rule next month. The check catches it when you run it. Running it on every change is module 12's job.
- **Accounts and containers.** The check fails a RoleBinding on an account of the namespace, and does not test what a token could do; it ignores the cluster's own binding for the group of all service accounts. It needs a shell in each container; one without is unreadable and fails.
- **Requests.** Kubernetes fills a missing request from the limit, so the check counts what the running container has and cannot tell whether you wrote it.
- **The key is a fake.** The check shows where the key is, not that a real key is safe in a Secret: by default a Secret is stored unencrypted unless the cluster encrypts it.

## Summary

You reproduced what a taken-over workload can reach: root, capabilities, a writable filesystem, a token, the model key and the whole network. You removed what the workloads do not need, gave each an identity with no token, kept the key in the one workload that uses it, made the namespace refuse pods that break the Restricted level, and closed the network with a default deny and explicit allows that you tested with real connections, inside the cluster and out of it. The checker confirmed each control from inside the running cluster. Module 14 asks what happens if someone gets the model key anyway.

---

## Optional: Changed scenario: a new sidecar that asks for more than it needs

The team wants a log shipper next to the API. A **sidecar** is a second container in the same pod. The vendor's manifest runs it as root and adds the `NET_ADMIN` capability, which lets a process change network settings, although a log shipper needs neither. This section shows what the namespace does with it, why the patch of Part B does not cover it, and what you give it. Time: about 10 minutes.

`./findesk optional p12` puts the vendor's patch in `k8s/p12/shipper-patch.yaml` and lists it in `kustomization.yaml` for the API Deployment (running it twice lists it once). Apply the folder. The rollout cannot finish, so the command stops waiting after 30 seconds:

```bash
./findesk optional p12
kubectl apply -k k8s/p12 && kubectl -n app rollout status deploy/api --timeout=30s
```

[ Expected output ]
```text
optional p12: the log shipper patch added as k8s/p12/shipper-patch.yaml and listed in kustomization.yaml for the api Deployment
namespace/app unchanged
secret/model-key configured
service/api unchanged
service/database unchanged
service/gateway unchanged
Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false (container "shipper" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "shipper" must set securityContext.capabilities.drop=["ALL"]; container "shipper" must not include "NET_ADMIN" in securityContext.capabilities.add), runAsUser=0 (container "shipper" must not set runAsUser=0)
deployment.apps/api configured
deployment.apps/database unchanged
deployment.apps/gateway unchanged
Waiting for deployment "api" rollout to finish: 0 out of 1 new replicas have been updated...
error: timed out waiting for the condition
```

The API Deployment was accepted, because the Pod Security check runs when a pod is created, not when a Deployment is saved. The new pod is what the namespace refuses. The Deployment's ReplicaSet reports it as an event; the command prints the latest one, wrapped to fit:

```bash
kubectl -n app get events --field-selector reason=FailedCreate -o jsonpath='{.items[-1].message}' | fold -s -w 110; echo
```

[ Expected output ]
```text
(combined from similar events): Error creating: pods "api-86b6bffb7c-6s72j" is forbidden: violates 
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

Apply the file and wait for the rollout; on a slow machine, run the `rollout status` command again if it times out. Then run the optional checker. It holds the three sidecar checks and the Compose check of the next section, which fails until you do that section:

```bash
kubectl apply -k k8s/p12 && kubectl -n app rollout status deploy/api --timeout=240s
./findesk check p12-optional | grep -E '^(PASS|FAIL)|checks, score'
```

[ Expected output ]
```text
namespace/app unchanged
secret/model-key configured
service/api unchanged
service/database unchanged
service/gateway unchanged
deployment.apps/api configured
deployment.apps/database unchanged
deployment.apps/gateway unchanged
Waiting for deployment "api" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "api" rollout to finish: 0 out of 1 new replicas have been updated...
Waiting for deployment "api" rollout to finish: 1 old replicas are pending termination...
Waiting for deployment "api" rollout to finish: 1 old replicas are pending termination...
deployment "api" successfully rolled out
PASS  sidecar-pod-is-admitted: the API pod runs with its second container, the log shipper
PASS  every-container-is-hardened: every container of every pod, the shipper included, runs as non-root, with no capabilities and no privilege escalation
PASS  every-container-has-a-read-only-root-filesystem: the root filesystem of every container, the shipper included, is mounted read-only
PASS  every-container-has-limits: every container, the shipper included, has CPU and memory requests and limits
FAIL  compose-container-is-hardened: the Compose container runs as non-root with no capabilities, no privilege escalation, a read-only root filesystem with a writable /tmp, and a memory limit
4/5 checks, score 8/11
```

The `Waiting for` lines differ as before. The four checks about the sidecar pass. The Compose check fails because you have not done the next section. The checker reads every container of every pod, so a privileged or unlimited sidecar is caught the same way.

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

Not every team runs on Kubernetes. The same settings exist as keys of a Compose service. This section stands on its own: it needs the cluster only because the optional checker is one command for both sections. If you did not do the sidecar section, its four checks fail, and the Compose check is the one this section is about. `./findesk optional p12-compose` puts a Compose file for the API service in `k8s/p12/compose.yaml`; it starts as root with everything allowed. Start it and run the optional checker for the baseline. The output below is from a run that did the sidecar section first. Time: about 10 minutes.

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
cat > k8s/p12/compose.yaml <<'EOF'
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
EOF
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

All five optional checks pass if you did both sections. The checker asks Docker and the kernel in the running container: the user id, the capability set, `NoNewPrivs`, a refused write to the root filesystem, a working write to `/tmp` and a memory limit. Compose has no equivalent of the Pod Security label or of network policies per pod: to keep another container on the host from reaching this one, you put them on separate networks, which this project does not cover. A Compose `tmpfs` does accept mount options, so `- /tmp:size=16m,noexec,nosuid` would limit the scratch folder and refuse to run programs from it; the checker does not test that.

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

What stays on your machine: the database volume and the application image of the other projects (about 700 MB) if you ran them, the workload image `findesk-workload:1.0.0` (about 200 MB), the node image of kind, `kindest/node` (about 1.3 GB), the base image `python:3.13.18-slim`, two small files in the lab folder (`.mcp-token-key` and `.findesk-up.log`) and your edited copy of the manifests in `k8s/p12`. To get the disk back, run `./findesk clean`: it removes the database volume and every image this lab built, the workload image included. The two images pulled from a registry stay; remove the node image with `docker image rm $(docker image ls -q kindest/node | sort -u)` (kind pulls it by digest, so it can be listed a second time with no tag, and this removes both), and the base image with `docker image rm python:3.13.18-slim`, only if no other project of yours uses them. `./findesk reset p12` puts the start manifests back in `k8s/p12`.
