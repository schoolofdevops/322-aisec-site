# Lesson: Runtime Hardening on Docker and Kubernetes

**Milestone:** Run an AI application with minimized privileges, one identity per workload, and network rules that have been tested.


<Slides src="decks/m13-concepts.html" title="M13 — Runtime Hardening on Docker and Kubernetes" />

Module 12 made the pipeline decide what may ship. This module limits what the application can do once it is running. Module 5 did this for one tool process; here it is a whole application.

Two terms first. A **workload** is one running piece of your application, such as the API, the retrieval service or the model gateway (the one service that sends requests to the model API). In Kubernetes a workload runs as one or more pods. A **Linux capability** is one slice of the powers of **root**, the all-powerful administrator user, such as changing network settings or loading code into the kernel (the core of the operating system).

You will use this when a reviewer asks, "if the retrieval service is taken over, can it reach the database?"

## What a compromised AI workload can reach by default

Think of an apartment block where every apartment has the same lock, the corridors have no doors, and the building manager's office is open. One bad tenant can walk into any apartment. Nothing inside was ever separated.

A container started with default settings is like that. In many images the process runs as root. Its filesystem is writable, so an attacker can put tools on the disk and change files. It keeps the default set of Linux capabilities. Its pod has a Kubernetes token (a password that proves the pod's identity) mounted at a standard path, which lets it call the cluster API (the control point of Kubernetes). On a flat network (one with no walls between pods), any pod can open a connection to any other pod, including the database and the model gateway. And the model API key often sits in an environment variable, because every service was given the same config.

**Blast radius** is how much damage follows from one compromise. An AI application raises it in two ways. Prompt injection (module 2) lets an attacker steer a component that holds tools and credentials, and the application holds a key that spends money.

```mermaid
flowchart LR
  A[Taken-over retrieval pod: root, writable] -->|any pod may connect| D[(Database)]
  A -->|any pod may connect| G[Model gateway]
  A -->|mounted token| K[Kubernetes API]
  A -->|key in environment| M[Model API, paid]
  A -->|no egress rule| X[Internet]
```

One pod holds five reaches, and its job needs none of them. **Egress**, traffic leaving a pod, matters most for AI workloads: data theft and unexpected calls to a model or a tool all go outward.

## Minimize privileges of the workload

Picture a contractor who comes to repaint one room. You give them the room, a ladder and a time slot. You do not give them the master key, the safe code or a permit to knock walls down.

For a container, that list has six items.
- Run as a **non-root user**.
- Make the root filesystem **read-only**.
- **Drop all capabilities**, and add back only one that you can name a reason for.
- Set **no privilege escalation**, so a program inside cannot gain more rights than it started with. Kubernetes documents this field: "allowPrivilegeEscalation: Controls whether a process can gain more privileges than its parent process, for example, by executing a setuid binary." A setuid binary runs with its owner's rights, often root, whoever starts it.
- Use the **default seccomp profile**. Seccomp is a filter on system calls, the requests a program makes to the operating system. The default profile blocks a set of calls that most applications do not need.
- Set **resource limits** for CPU and memory, so a runaway process cannot take all of it from the other pods.

In Kubernetes you write these in the `securityContext` field. Here is one pod, with the namespace it belongs to.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: app
  labels:
    pod-security.kubernetes.io/enforce: restricted
---
apiVersion: v1
kind: Pod
metadata:
  name: assistant-api
  namespace: app
  labels:
    app: assistant-api
spec:
  serviceAccountName: assistant-api
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: api
      image: registry.example/assistant-api:1.4.2
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: tmp
      emptyDir: {}
```

The namespace label turns on enforcement of the strictest standard, explained below. The pod label `app: assistant-api` is how network rules pick this pod. The pod-level `securityContext` applies to every container: it refuses to start as root, runs as user 10001, and uses the default seccomp profile. The container-level block blocks escalation, sets a read-only filesystem and drops every capability. The `emptyDir` volume is a scratch folder that is deleted with the pod, mounted at `/tmp` because the filesystem is read-only everywhere else.

Kubernetes groups the privilege fields into the **Pod Security Standards**, three named levels. Restricted requires non-root, no escalation, dropped capabilities and a seccomp profile, but not a read-only filesystem or resource limits, so set those yourself. The documentation describes them this way: Baseline is a "Minimally restrictive policy which prevents known privilege escalations", and Restricted is a "Heavily restricted policy, following current Pod hardening best practices." The third level, Privileged, has no restrictions. A built-in admission controller (the part of the API server that can refuse a request) applies the level you choose per namespace. A pod that breaks the rule is refused when someone tries to create it.

## One identity per workload, and secrets by need

Think of staff badges in an office. If the cleaner, the accountant and the visitor all carry the same badge, the log of who opened the server room is useless. Separate badges give you both control and a trail.

**Kubernetes identity.** A **ServiceAccount** is the identity a pod uses when it talks to the Kubernetes API. A pod that does not choose one shares the `default` account of its namespace. Create one ServiceAccount per workload and give it only the permissions it needs. RBAC, the Kubernetes rule system for who may call which API, does this with a Role (a list of allowed actions) and a RoleBinding (it attaches the Role to the ServiceAccount). For most workloads grant none. Then stop the token from being mounted. Kubernetes adds the token to every pod automatically. You opt out "by setting `automountServiceAccountToken: false` on the ServiceAccount". A pod that never calls the Kubernetes API does not need the token.

Put that setting on the ServiceAccount the pod above names (`serviceAccountName: assistant-api`), and every pod that uses it gets no token, unless the pod itself says otherwise.

**The model API key.** Only the one workload that calls the model gets the key. If three components each hold it, all three must be secured to protect one secret. Put the key in a Kubernetes Secret (an object that holds sensitive values kept apart from your image and your YAML files), and mount it only in the model gateway.

**Database credentials.** Module 4 gave the agent its own database role. Continue that: one database login per workload, with the grants that workload's queries use. Then a log line shows which workload acted, and revoking one login breaks only that workload.

## Network rules that are tested

Go back to the apartment block. Locking every door first, then cutting a key for each room that must be entered, is the safe order.

A **network policy** is a rule that says which pods may talk to which, and it works the same way. Ingress is traffic arriving at a pod, and egress is traffic leaving it. Once a policy selects a pod for ingress or egress, only the traffic that some policy allows is permitted. So you start with a **default deny** for the namespace, then add one explicit allow per path the application needs.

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
      app: assistant-api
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

The empty `podSelector: {}` means "every pod in this namespace", and listing both policy types with no rules denies all traffic in and out. The second policy selects the API pods (the ones labelled `app: assistant-api` in the pod above) and allows egress to pods labelled `app: database` on port 5432. Because the default deny blocks both directions, a connection needs two allows: egress on the sender, as here, and a matching ingress allow on the receiving database pods. Kubernetes states it this way: "both the egress policy on the source pod and the ingress policy on the destination pod need to allow the connection." Each other path needs the same pair. Default-deny egress also blocks DNS. DNS turns a name such as `database` into an address, and a connection by name starts with that lookup, so you also need an egress allow to the cluster's DNS service.

```mermaid
flowchart LR
  API[API pod] -->|allowed: 5432| DB[(Database)]
  API -->|allowed: HTTPS| GW[Model gateway]
  GW -->|allowed: HTTPS| MODEL[Model API]
  API -. blocked .-> MODEL
  RET[Retrieval pod] -. blocked .-> DB
  RET -. blocked .-> NET[Internet]
```

Solid arrows are the allows, dashed arrows are the paths you test as blocked. The API reaches the model API only through the gateway.

A policy only counts when something enforces it. Kubernetes says: "Creating a NetworkPolicy resource without a controller that implements it will have no effect." It is part of the network plugin (the CNI, Container Network Interface), which wires pod networking. On a cluster whose plugin does not enforce policies, your YAML is accepted and does nothing.

## Test the controls, the allowed path and the weak fixes

Test from inside the pods. Judge by an exit code (the number a command returns: 0 is success, anything else is failure) or by a refusal, never by reading the YAML.

A **manifest linter** such as kube-linter reads the YAML before deployment and catches a root user or a missing limit. It sees only what it has checks for, so a clean lint is a first gate, not a test.

- **Allowed path works.** From the API pod, open a TCP connection to the database on 5432. Exit code 0.
- **Blocked paths fail.** From the retrieval pod, the same command to the database must fail (use a short timeout; a blocked connection usually times out), and so must a connection to an outside address.
- **Privilege checks.** Run `id` in the container: the user is 10001, not root. Try to write a file outside `/tmp`: refused with "Read-only file system". Read the `CapEff` line (the capabilities in use) in `/proc/self/status`: it is all zeros.
- **Pod Security refusal.** Try to create a pod that sets `privileged: true` (a container that runs with most isolation switched off) in the namespace: the Kubernetes API refuses it, and no pod exists afterward.
- **Identity.** Look for the token folder `/var/run/secrets/kubernetes.io/serviceaccount` in the pod: absent. Look for the model API key in the environment of the API pod: absent. Present only in the gateway.

Then test the weak fixes, to prove your checks catch them.

- A policy written on a cluster whose network plugin does not enforce it. The blocked-path test still connects.
- An **allow-all egress** policy left in beside the default deny. Policies add up, so everything is allowed again. The blocked-path test fails.
- One **privileged sidecar** (a helper container in the same pod) left in. Hardening on the main container does not cover it. The Pod Security refusal test fails, or the capability check on that container does.
- A token still mounted because the setting was put on a different ServiceAccount. The identity test fails.

These tests show the controls are enforced, not that the application is safe.

### What remains at risk

- **A bug in the allowed path.** The API may talk to the database, so a compromised API still reads what its login can read.
- **Kernel and runtime flaws.** A container shares the host's kernel. Hardening leaves fewer ways in and does not remove them all.
- **Policy drift.** Someone adds an allow-all rule next month. Run the tests on every change, as module 12 does.
- **Allowed egress to the model API.** A gateway that may reach the model can be misused with the key it holds.
- **Compatibility gaps.** Some images only run as root. Fix the image, or test the exception.

:::tip[60-second recap card]

- A default container runs as root with a writable filesystem, a mounted token, a flat network and a shared key. One compromise reaches all of it.
- Minimize the workload with the six settings above, and enforce the Restricted standard per namespace.
- One ServiceAccount per workload with no token mounted unless needed. The model key lives only in the workload that calls the model. One database login per workload.
- Default-deny each namespace, then allow only named paths. A policy has no effect without a network plugin that enforces it.
- Test from inside the pods: the allowed path exits 0, the blocked paths fail, and each weak fix is caught.

Next, module 14 asks what happens if someone gets the model API key anyway and starts spending with it.

:::
