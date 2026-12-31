# CKS Study Guide — Certified Kubernetes Security Specialist

> Personal exam notes from the Killer Shell CKS course + hands-on labs on a 2-node EC2 cluster (Ubuntu 24.04, Kubernetes v1.37).
> Every topic uses the same layout: **Why → Exam tasks → Commands / YAML → Traps (from my labs) → Verify**.

---

## Exam at a glance

| Domain | Weight | Section |
|---|---|---|
| Cluster Setup | 15% | [1](#1-cluster-setup-15) |
| Cluster Hardening | 15% | [2](#2-cluster-hardening-15) |
| System Hardening | 10% | [3](#3-system-hardening-10) |
| Minimize Microservice Vulnerabilities | 20% | [4](#4-minimize-microservice-vulnerabilities-20) |
| Supply Chain Security | 20% | [5](#5-supply-chain-security-20) |
| Monitoring, Logging & Runtime Security | 20% | [6](#6-monitoring-logging--runtime-security-20) |

- 2 hours · 15–20 hands-on tasks · pass mark **67%** · one free retake · CKA required.
- 2 killer.sh sessions included (36 h each) → use them in the last 1–2 weeks.
- Allowed docs (LF list, Dec 2026): `kubernetes.io/docs` + `/blog` · `falco.org/docs` · `kubernetes-sigs.github.io/bom/cli-reference` · `etcd.io/docs` · `kubernetes.github.io/ingress-nginx` · `docs.cilium.io` · `istio.io/latest/docs`. **Not** Trivy, AppArmor, Gatekeeper → use `--help`, `k explain <crd>` and this guide. No external links from inside the docs. **Know where each YAML example lives — copy and adapt, don't type from memory.**

### Exam habits (from every review)
1. **Copy names exactly** from the task (pod, policy, constraint names). A typo = 0 points for the task.
2. **Back up before editing** a static pod manifest: `cp /etc/kubernetes/manifests/kube-apiserver.yaml ~/`
3. After an apiserver change: `watch crictl ps` → if it doesn't come back, `journalctl -u kubelet | grep -i error` and `/var/log/pods/kube-system_kube-apiserver-*/`.
4. Always use `-n <namespace>`; verify with `k get <obj> -A | grep <name>`.
5. Verify every task (curl, `auth can-i`, logs) — don't assume.

---

## Contents

- [0. Foundations](#0-foundations)
- [1. Cluster Setup (15%)](#1-cluster-setup-15)
  - [1.1 NetworkPolicies](#11-networkpolicies) · [1.2 Secure Ingress (TLS)](#12-secure-ingress-tls) · [1.3 Node metadata protection](#13-node-metadata-protection) · [1.3b CiliumNetworkPolicy (egress + egressDeny)](#13b-ciliumnetworkpolicy-egress--egressdeny) · [1.4 CIS benchmark (kube-bench)](#14-cis-benchmark-kube-bench) · [1.5 Verify platform binaries](#15-verify-platform-binaries) · [1.6 GUI elements / Dashboard](#16-gui-elements--dashboard)
- [2. Cluster Hardening (15%)](#2-cluster-hardening-15)
  - [2.1 RBAC](#21-rbac) · [2.2 Users & certificates (CSR API)](#22-users--certificates-csr-api) · [2.3 ServiceAccounts](#23-serviceaccounts) · [2.4 Restrict API access](#24-restrict-api-access) · [2.4b KubeletConfiguration the kubeadm way](#24b-kubeletconfiguration-the-kubeadm-way-killersh-q7) · [2.5 Upgrade Kubernetes](#25-upgrade-kubernetes)
- [3. System Hardening (10%)](#3-system-hardening-10)
  - [3.1 Reduce the host attack surface](#31-reduce-the-host-attack-surface) · [3.2 Kernel modules](#32-kernel-modules) · [3.3 AppArmor](#33-apparmor) · [3.4 seccomp](#34-seccomp)
- [4. Minimize Microservice Vulnerabilities (20%)](#4-minimize-microservice-vulnerabilities-20)
  - [4.1 securityContext & capabilities](#41-securitycontext--capabilities) · [4.2 Pod Security Standards (PSA)](#42-pod-security-standards-psa) · [4.3 Secrets](#43-secrets) · [4.4 etcd encryption at rest](#44-etcd-encryption-at-rest) · [4.5 OPA Gatekeeper](#45-opa-gatekeeper) · [4.6 Multi-tenancy](#46-multi-tenancy) · [4.7 Container sandboxes (gVisor / RuntimeClass)](#47-container-sandboxes-gvisor--runtimeclass) · [4.8 Pod-to-pod encryption (Cilium) & mTLS](#48-pod-to-pod-encryption-cilium--mtls)
- [5. Supply Chain Security (20%)](#5-supply-chain-security-20)
  - [5.1 Image footprint (Dockerfile hardening)](#51-image-footprint-dockerfile-hardening) · [5.2 Static analysis (kubesec, KubeLinter, conftest)](#52-static-analysis-kubesec-kubelinter-conftest) · [5.3 Image vulnerability scanning (Trivy)](#53-image-vulnerability-scanning-trivy) · [5.4 Registries, digests & allow-lists](#54-registries-digests--allow-lists) · [5.5 ImagePolicyWebhook](#55-imagepolicywebhook) · [5.6 SBOM](#56-sbom) · [5.7 Sign & verify images (cosign)](#57-sign--verify-images-cosign)
- [6. Monitoring, Logging & Runtime Security (20%)](#6-monitoring-logging--runtime-security-20)
  - [6.1 strace — what is a process doing?](#61-strace--what-is-a-process-doing) · [6.2 /proc investigation](#62-proc-investigation) · [6.3 Immutability (readOnlyRootFilesystem)](#63-immutability-readonlyrootfilesystem) · [6.4 Falco](#64-falco) · [6.5 Audit logs](#65-audit-logs)
- [7. Quick reference](#7-quick-reference)
- [8. Troubleshooting index](#8-troubleshooting-index)
- [9. Lab setup](#9-lab-setup)

---

## 0. Foundations

### Principles
- **Defense in depth** (several independent layers) · **Least privilege** · **Reduce the attack surface**.
- Three layers to secure: **Host OS** (only runs Kubernetes, minimal, patched) → **Cluster** (apiserver, etcd, kubelet, RBAC, admission, audit) → **Application** (secrets, non-root, read-only fs, sandboxing, scanning).
- Only the apiserver talks to etcd. A pod reaching etcd directly = full cluster compromise.

### Cluster PKI — which cert is used where
All cluster certs are signed by the CA (`/etc/kubernetes/pki/ca.crt`). Flags in the static pod manifests point straight to the files.

| Connection | File |
|---|---|
| apiserver (server) | `/etc/kubernetes/pki/apiserver.crt` |
| etcd (server) | `/etc/kubernetes/pki/etcd/server.crt` |
| apiserver → etcd (client) | `/etc/kubernetes/pki/apiserver-etcd-client.crt` |
| apiserver → kubelet (client) | `/etc/kubernetes/pki/apiserver-kubelet-client.crt` |
| scheduler / controller-manager → apiserver | embedded in `/etc/kubernetes/{scheduler,controller-manager}.conf` |
| kubelet → apiserver | `/var/lib/kubelet/pki/kubelet-client-current.pem` |
| kubelet (server) | `/var/lib/kubelet/pki/kubelet.crt` (self-signed by default) |

```bash
kubeadm certs check-expiration
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -text | grep -A1 "Subject Alternative"
grep client-certificate-data /etc/kubernetes/scheduler.conf | awk '{print $2}' | base64 -d | openssl x509 -noout -subject
```

### Containers vs isolation
- A container is a process on the **shared host kernel** → every syscall goes to the host kernel → kernel exploit = host compromise. That's why seccomp, AppArmor and sandboxes (gVisor, Kata) exist.
- **Namespaces** restrict what a process can **see** (PID, mount, network, user). **cgroups** restrict what it can **use** (CPU, RAM).
- `hostPID: true`, `hostNetwork: true`, `hostIPC: true` break this isolation → classic "find the insecure pod" targets (blocked by PSS baseline).

---

## 1. Cluster Setup (15%)

### 1.1 NetworkPolicies

**Why:** without any policy every pod can reach every pod in every namespace. Policies are firewall rules, enforced by the CNI (Calico, Cilium, Weave — not Flannel). Namespace-scoped.

**Exam tasks:** default-deny a namespace · allow A → B · allow from another namespace · allow only a port · block metadata (1.3).

**Mental model — houses and doors:** every pod is a house with an **exit door** (egress) and an **entry door** (ingress). A visit A → B needs **two** open doors: `egress` on A with `to:` B **and** `ingress` on B with `from:` A. Ask: *who is walking, and where to?*

**Rules**
| Construct | Meaning |
|---|---|
| `policyTypes` listed but no rules for it | **deny all** in that direction |
| several `- to:` / `- from:` items | **OR** |
| `to`/`from` + `ports` in the same item | **AND** |
| `namespaceSelector` + `podSelector` in the **same** `-` element | **AND** (pods X in namespace Y) |
| same selectors as separate `-` elements | **OR** (much wider!) |
| several policies on one pod | **union** — policies only ever **open** doors |

**Default deny + DNS**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny
  namespace: default
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
  egress:
  - ports:                    # allow DNS or every service name fails to resolve
    - {port: 53, protocol: UDP}
    - {port: 53, protocol: TCP}
```

**Allow frontend → backend (both sides)**
```yaml
# egress on the walker
spec:
  podSelector: {matchLabels: {run: frontend}}
  policyTypes: [Egress]
  egress:
  - to:
    - podSelector: {matchLabels: {run: backend}}
---
# ingress on the destination
spec:
  podSelector: {matchLabels: {run: backend}}
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector: {matchLabels: {run: frontend}}
```

**Cross-namespace, narrowed to pod + port (AND)**
```yaml
ingress:
- from:
  - namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: default   # automatic + immutable label
    podSelector:                                # no "-" → same element → AND
      matchLabels: {run: backend}
  ports:
  - {protocol: TCP, port: 80}
```

**Traps**
| Symptom / mistake | Fix |
|---|---|
| `Could not resolve host` under default-deny | DNS blocked → allow egress 53 UDP+TCP. (`resolve` error = DNS · `timed out` = traffic blocked · `refused` = no listener) |
| Only egress on the sender → still timeout | Need ingress on the receiver too |
| Direction reversed across namespaces | Sender = egress `to:` target ns · receiver = ingress `from:` source ns |
| `curl cassandra` from another ns fails | Use `<svc>.<ns>` or `<svc>.<ns>.svc.cluster.local` |
| Correct policy, still timeout | Check the target first: `k get pod -o wide -n <ns>; k get endpoints <svc> -n <ns>` (my image typo `ginx` → no endpoints) |
| Custom namespace label (`ns: x`) | Anyone who can label namespaces can copy it → use `kubernetes.io/metadata.name` |
| Test pod created without `-n` | Landed in `default` → wrong result |

**"Satisfy the existing policy" / "don't change that namespace" = add LABELS, not policies** (killer.sh Q5)
Traffic is blocked at the **receiver's ingress**. A sender-side egress policy can only restrict, never open it — and with no egress policy the sender may already send. So: read the receiver's rules → give the source pod/ns the labels they ask for.
```bash
k -n team-ivy-private get netpol api-private-access -o yaml | grep -E 'api-access|port:|tier|monitoring'   # label ↔ port pairs
k -n team-ivy-gateway edit deploy gateway-v1        # spec.template.metadata.labels: api-access-operation: "true"
k label ns team-oak-web tier=frontend               # rule wants a namespace label
```
| Rule element | You must add |
|---|---|
| `- podSelector: {role: client}` (+ `namespaceSelector: {}`) | pod label on the **Deployment template** (not the running pod) |
| `- namespaceSelector: {monitoring: "true"}` | namespace label on the source ns |
| `namespaceSelector` + `podSelector` in **one** `-` | **both** (AND) |

**Egress-only-to-X policy** (create exactly the one asked, nothing more)
```yaml
spec:
  podSelector: {matchLabels: {app: web}}
  policyTypes: [Egress]
  egress:
  - to:
    - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: team-oak-db}}
      podSelector: {matchLabels: {app: db}}          # same "-" → only db pods in that ns
    ports: [{protocol: TCP, port: 5432}]
  - to:
    - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: kube-system}}
    ports: [{protocol: UDP, port: 53}, {protocol: TCP, port: 53}]   # DNS if the test uses names
```

**Drill mistakes (Q5)**
| Mistake | Fix |
|---|---|
| created egress policies for parts that only needed labels | receiver ingress decides → labels; delete extras (`k get netpol -A` at the end) |
| extra policy allowing all pods in target ns | policies OR together → broader rule wins → "overly permissive" fail |
| `matchLabels: kubernetes.io/metadata.name=team-x` | YAML uses `key: value` (`=` is CLI syntax) |
| stray text line above `apiVersion` → `mapping values are not allowed` | `k apply --dry-run=client -f x.yaml` before applying |
| `ports` in the namespace-egress policy "just in case" | only what's asked; port limits come from the receiver's labels/rules |

**Verify**
```bash
k describe netpol <name> -n <ns>         # quick overview (rules separated by ----------)
k get netpol <name> -n <ns> -o yaml | grep -A12 "from:"   # AND vs OR: same "-" element = AND, own "-" each = OR
k get pod --show-labels -n <ns>; k get ns --show-labels
k exec <pod> -- curl -m2 <svc>.<ns>
```

---

### 1.2 Secure Ingress (TLS)

**Why:** an Ingress controller (ingress-nginx) is a pod behind a NodePort/LB that routes HTTP(S) by host/path to ClusterIP services. Without your own TLS secret it serves its **"Kubernetes Ingress Controller Fake Certificate"**.

**Exam tasks:** add TLS to an Ingress with a given cert/secret · fix an Ingress that serves the fake cert.

```bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout tls.key -out tls.crt -days 365 -subj "/CN=secure-ingress.com" -addext "subjectAltName=DNS:secure-ingress.com"
k create secret tls secure-ingress --cert=tls.crt --key=tls.key      # same namespace as the Ingress
```
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: secure-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /   # backend gets "/" instead of "/service1"
spec:
  ingressClassName: nginx
  tls:                                  # a LIST
  - hosts: [secure-ingress.com]
    secretName: secure-ingress
  rules:
  - host: secure-ingress.com            # must match the tls host
    http:
      paths:
      - path: /service1
        pathType: Prefix
        backend:
          service: {name: service1, port: {number: 80}}
```
```bash
k -n ingress-nginx get svc        # note the HTTPS NodePort (443:3xxxx)
curl -kv https://secure-ingress.com:<https-nodeport>/service1 --resolve secure-ingress.com:<https-nodeport>:<node-ip>
# subject: CN=secure-ingress.com ✅   |   CN=Kubernetes Ingress Controller Fake Certificate ❌
```

**Traps**
| Symptom | Cause / fix |
|---|---|
| Fake cert | Controller can't use your secret for that host: wrong `secretName` (I copied `testsecret-tls` from the docs), secret in another namespace, host mismatch, called by IP. Find it: `k -n ingress-nginx logs deploy/ingress-nginx-controller \| grep -i certificate \| tail` |
| `cannot unmarshal object ... spec.tls` | `tls:` must be a list (`- hosts:`) |
| `curl: (35) wrong version number` | HTTPS sent to the HTTP NodePort |
| `curl: (6) Could not resolve host` with `--resolve` | Host **and** port must match exactly, else curl ignores `--resolve` |
| Controller 404 | No rule matched (host/path) · App 404 = rule matched, app lacks the path → `rewrite-target` |
| Log: `legacy Common Name field, use SANs` | Add `-addext "subjectAltName=DNS:<host>"` |
| HTTP request → 308 | Normal once `tls:` is set (redirect to HTTPS) |

> ingress-nginx was retired in March 2026 (fine for labs; Gateway API is the successor).

#### 1.2b Gateway API TLS (backup)
The CKS curriculum names **Ingress with TLS**; Gateway API is a CKA objective. Know this in case a task uses it. The cert goes on the **Gateway listener**, not on the route.
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: secure-gw
spec:
  gatewayClassName: nginx            # k get gatewayclass
  listeners:
  - name: https
    protocol: HTTPS
    port: 443
    hostname: secure.example.com
    tls:
      mode: Terminate
      certificateRefs:
      - kind: Secret
        name: secure-tls              # same kubernetes.io/tls secret as for Ingress
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app
spec:
  parentRefs:
  - name: secure-gw
  hostnames: ["secure.example.com"]
  rules:
  - backendRefs:
    - name: service1
      port: 80
```
```bash
k get gateway secure-gw              # PROGRAMMED = True
k describe gateway secure-gw         # listener conditions (e.g. invalid certificate ref)
curl -kv https://secure.example.com:<port> --resolve secure.example.com:<port>:<ip>
```
| | Ingress | Gateway API |
|---|---|---|
| Where the cert goes | `spec.tls[].secretName` | Gateway `listeners[].tls.certificateRefs` |
| Routing rules | same object | separate `HTTPRoute` (attached via `parentRefs`) |
| Secret in another namespace | not possible | needs a `ReferenceGrant` in the secret's namespace |

---

### 1.3 Node metadata protection

**Why:** the cloud metadata service (`169.254.169.254`) is reachable from every pod by default and hands out the node's **IAM role credentials** (`/latest/meta-data/iam/security-credentials/`) and bootstrap data.

**Exam task:** block all pods from the metadata endpoint, allow only labelled pods.

```yaml
# deny = "allow all egress EXCEPT metadata"
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: cloud-metadata-deny
  namespace: default
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except: [169.254.169.254/32]      # must be CIDR (/32)
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: cloud-metadata-allow
  namespace: default
spec:
  podSelector:
    matchLabels: {role: metadata-accessor}
  policyTypes: [Egress]
  egress:
  - to:
    - ipBlock: {cidr: 169.254.169.254/32}
```
- Labelled pod matches **both** → union = everything → it gets metadata back. Unlabelled pods only get the deny policy.
- Policies are namespaced → deny policy needed in **every** namespace.
- AWS layer: **IMDSv2 hop limit 1** blocks pods (the token reply can't make the extra hop). My EC2s had hop limit ≥ 2 → pods could read metadata.
  `aws ec2 modify-instance-metadata-options --instance-id <id> --http-tokens required --http-put-response-hop-limit 1`

**Verify (unlabelled pod)**
```bash
k run meta --image=curlimages/curl --restart=Never -it --rm -- sh -c 'T=$(curl -s -m3 -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60"); echo "token: [$T]"'
# token: []  ✅ blocked
```

---

### 1.3b CiliumNetworkPolicy (egress + egressDeny)

**Why:** Cilium's own policy kind — adds **deny rules** and **identity-based** selectors that a normal NetworkPolicy doesn't have. killer.sh mock: block pods from a metadata server on one port, keep everything else.
Docs: `docs.cilium.io/en/stable/security/policy/language/` → Ctrl+F `toEndpoints`, `toCIDR`, `toEntities`, `Deny Policies`.

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: default
  namespace: metadata-access
spec:
  endpointSelector:
    matchLabels: {}                 # all pods in the namespace
  egress:                           # each "-" = separate rule → OR
  - toCIDR:
    - 0.0.0.0/0                     # outside world
  - toEndpoints:
    - {}                            # pods in the SAME namespace
  - toEndpoints:
    - matchLabels:
        io.kubernetes.pod.namespace: kube-system   # pods in kube-system (covers DNS)
  egressDeny:                       # deny ALWAYS wins over allow
  - toCIDR:
    - 192.168.100.21/32
    toPorts:                        # same "-" element → AND: this IP AND this port
    - ports:
      - port: "9055"
        protocol: TCP
```

**Rules**
| Rule | Meaning |
|---|---|
| each `-` under `egress:` / `egressDeny:` | separate rule → **OR** |
| keys inside one `-` (`toCIDR` + `toPorts`) | **AND** |
| any `egress` rule exists | everything else in that direction is denied (like NetworkPolicy) |
| `egressDeny` vs `egress` | **deny wins**; denied traffic can't be re-allowed |
| same key twice in one `-` (two `toEndpoints:`) | YAML keeps only the **last** → rule silently lost |

**Wrong version** (two `-` under egressDeny) = deny the IP **OR** the port → blocks far too much:
```yaml
  egressDeny:
  - toCIDR: [192.168.100.21/32]
  - toPorts: [{ports: [{port: "9055", protocol: TCP}]}]
```

**Selectors — Cilium identities**
| Target | Selector |
|---|---|
| pods, same namespace | `toEndpoints: [{}]` |
| pods, other namespace | `toEndpoints: [{matchLabels: {io.kubernetes.pod.namespace: <ns>}}]` |
| outside world (IPs) | `toCIDR: [x.x.x.x/y]` or `toEntities: [world]` |
| the node the pod runs on | `toEntities: [host]` |
| other cluster nodes | `toEntities: [remote-node]` |
| everything in the cluster | `toEntities: [cluster]` |

> ⚠️ **`0.0.0.0/0` ≠ everything.** It only matches the **world** identity. Pods, the own node (`host`) and other nodes (`remote-node`) are separate identities. In my lab the "metadata server" ran on the worker → `toCIDR: 0.0.0.0/0` did **not** allow port 9099 until I added `- toEntities: [host, remote-node]`.

**Which pod goes in `endpointSelector`?** = whose door you guard — the **direction word** decides, not word order
| Task says | endpointSelector | Rule | Other side |
|---|---|---|---|
| **outgoing** from X to Y / X must not **reach/send** | X (sender) | `egress` / `egressDeny` | `toEndpoints: Y` / `toEntities` |
| **incoming** to X from Y / X must not **receive/accept** | X (receiver) | `ingress` / `ingressDeny` | `fromEndpoints: Y` |
"Deployment X" → check its real pod labels first: `k get deploy -n <ns> -o custom-columns=N:.metadata.name,L:.spec.template.metadata.labels`

**Layer 3 / 4 / 7** (killer.sh says "create a Layer 3 policy…")
| Layer | = | Fields |
|---|---|---|
| L3 | **who** (no ports) | `to/fromEndpoints`, `toCIDR`, `toEntities` |
| L4 | who + **port/protocol** | + `toPorts` (TCP/UDP) or **`icmps`** (Cilium docs file ICMP under L4) |
| L7 | who + port + **content** | `toPorts.rules.http` / `rules.dns` |

**Deny ping (ICMP)** — no ports, so `icmps` instead of `toPorts`:
```yaml
  egressDeny:
  - toEndpoints: [{matchLabels: {type: database}}]
    icmps:
    - fields:
      - {type: 8, family: IPv4}              # 8 = EchoRequest (ping)
      - {type: EchoRequest, family: IPv6}
```
**Mutual authentication** — one extra key next to `from/toEndpoints` in the same `-` (needs Cilium + SPIRE; without it the traffic is dropped):
```yaml
  ingress:
  - fromEndpoints: [{matchLabels: {role: ops}}]
    authentication:
      mode: "required"
```
**Other namespace** (Cilium uses pod identity labels): `io.kubernetes.pod.namespace: team-outside` — not `kubernetes.io/metadata.name` (that's a namespace label).
**Field names without docs:** `k explain cnp.spec.egress --recursive | less` · `k explain cnp.spec.ingress.authentication`

**Q8 drill mistakes**
| Mistake | Fix |
|---|---|
| selector on the wrong pod (ingress on the sender) | incoming → receiver · outgoing → sender |
| `kubernetes.io/metadata.name: <ns>` in `fromEndpoints` | `io.kubernetes.pod.namespace: <ns>` |
| policy created in the other namespace | task says "in Namespace X" → all policies there |
| copied file kept `name: q2` → would overwrite q2 | check `metadata.name` after copy |
| "ping must still work" → added `icmps` to the deny / an extra `egress` allow | deny task = only the deny; untouched traffic stays as is. Extra `egress:` without default-allow = default-deny for everything else |
| `icmps` placed under `fromEndpoints[]` → `unknown field …fromEndpoints[1].icmps` | `icmps` sits beside `toEndpoints`/`fromEndpoints`, same indent |

**Test (from inside a pod!)**
```bash
k -n metadata-access exec deploy/pod1 -- curl -s -m3 http://<ip>:9055                 # blocked (exit 28 = timeout)
k -n metadata-access exec deploy/pod1 -- curl -s -m3 http://<ip>:9099                 # allowed
k -n metadata-access exec deploy/pod1 -- nslookup kubernetes.default.svc.cluster.local  # FQDN — Alpine nslookup ignores search domains (NXDOMAIN ≠ blocked)
k -n metadata-access exec deploy/pod1 -- curl -s -m3 -o /dev/null -w "%{http_code}\n" google.com   # 301
k -n metadata-access exec deploy/pod1 -- curl -s -m3 <pod2-IP>                        # same namespace
k -n metadata-access get cnp default -o yaml | grep -A16 "egress:"                     # check the "-" structure (describe hides it)
```

**My mistakes**
| Mistake | Fix |
|---|---|
| kube-system rule with `k8s-app: kube-dns` too | task said whole **namespace** → namespace label only |
| ran `nslookup` / `curl google` on the master | test **inside** the pod (`k exec … --`) |
| read NXDOMAIN as "blocked" | reply came from 10.96.0.10 → DNS reachable; use the FQDN |

---

### 1.4 CIS benchmark (kube-bench)

**Why:** CIS = consensus best-practice configuration. kube-bench (Aqua) checks a cluster against it and prints a **Remediation** text for every FAIL. Rule numbers change between versions → read the rule text.

**Exam tasks:** run kube-bench, fix specific FAILs on master/worker.

```bash
# Job (no docker needed)
k apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job-master.yaml && k logs job/kube-bench
# or container on the master — mount the kubeconfig so the version is detected
docker run --pid=host -v /etc:/etc:ro -v /var:/var:ro -v /root/.kube:/root/.kube:ro -t aquasec/kube-bench:latest run --targets=master
kube-bench run --targets master --check 1.2.18      # single check (binary)
```
| Target | Run on | Checks |
|---|---|---|
| `kube-bench run --targets master` | control plane | 1.x apiserver, controller-manager, scheduler, file perms |
| `kube-bench run --targets node` | **each worker** (ssh there) | 4.x kubelet config + file perms |
| `--targets etcd` / `controlplane` / `policies` | control plane | 2.x etcd · 3.x auth/audit · 5.x RBAC/PSS |
No `--master`/`--node` flags. Old syntax `kube-bench master` / `kube-bench node` (no `run`) still works on older versions. Filter: `… | grep -A3 FAIL` · `--check 4.2.1,4.2.2`.

**Fixes I did**
| Check | Fix |
|---|---|
| 1.1.12 etcd data dir owner | `useradd etcd && chown etcd:etcd /var/lib/etcd` (etcd runs as root → keeps working; chown only satisfies CIS) |
| 1.2.18 / 1.3.2 / 1.4.1 profiling | `--profiling=false` in apiserver / controller-manager / scheduler manifests (disables `/debug/pprof`) |
| 1.2.19–22 audit flags | see 6.4 |
| 1.2.6 kubelet-certificate-authority | Skipped on purpose: kubelet serving cert is self-signed → enabling breaks `logs/exec`. Proper fix: kubelet `serverTLSBootstrap: true` + approve CSRs |

**The 4 most common other FAILs** (know by heart)

| Fix | Where | Closes |
|---|---|---|
| `--authorization-mode=Node,RBAC` (never `AlwaysAllow`) | apiserver manifest | everyone being admin (AlwaysAllow = RBAC off) |
| `--bind-address=127.0.0.1` | scheduler (10259) + controller-manager (10257) manifests | component ports reachable from the network |
| kubelet `anonymous.enabled: false` + `authorization.mode: Webhook` | `/var/lib/kubelet/config.yaml` on **every** node | anyone reaching port **10250** could `exec` into pods / read logs without credentials |
| `chmod 600` + `chown root:root` | `/etc/kubernetes/manifests/*.yaml`, `/etc/kubernetes/*.conf` | reading admin.conf (= cluster-admin) or editing the control plane from the node |

- `Node` authorizer = a kubelet may only read things for pods on its **own** node · `RBAC` = your Roles/Bindings.
- Kubelet `Webhook` = the kubelet asks the apiserver (RBAC) whether the caller is allowed. It's a **file**, not a static pod → `systemctl restart kubelet`.
```yaml
# /var/lib/kubelet/config.yaml
authentication:
  anonymous:
    enabled: false
authorization:
  mode: Webhook
```
```bash
grep authorization-mode /etc/kubernetes/manifests/kube-apiserver.yaml        # Node,RBAC
ss -tlnp | grep -E "10257|10259"                                              # 127.0.0.1:…, not * or 0.0.0.0
grep -A6 -E "anonymous|authorization" /var/lib/kubelet/config.yaml && systemctl restart kubelet
curl -sk https://<node-ip>:10250/pods                                         # from another node → Unauthorized (401)
ls -l /etc/kubernetes/manifests/ /etc/kubernetes/*.conf                       # -rw------- root root
chmod 600 /etc/kubernetes/manifests/*.yaml /etc/kubernetes/*.conf && chown root:root /etc/kubernetes/manifests/*.yaml /etc/kubernetes/*.conf
```

```bash
# add a flag to all three components
mkdir -p ~/bak && cp /etc/kubernetes/manifests/*.yaml ~/bak/
sed -i 's/- kube-apiserver$/- kube-apiserver\n    - --profiling=false/' /etc/kubernetes/manifests/kube-apiserver.yaml
grep -n profiling /etc/kubernetes/manifests/*.yaml && watch crictl ps
```

**Trap:** `Kubernetes version was not auto-detected ... Assuming default version 1.18` → the kube-bench **container** has no kubeconfig → old benchmark, different check numbers. Mount `/root/.kube` or use the Job.

---

### 1.5 Verify platform binaries

**Why:** prove a downloaded or **running** binary is untampered. Same file → same hash; one changed bit → different hash.

```bash
kubectl version                                         # match the exact version
curl -LO https://dl.k8s.io/release/v1.37.1/bin/linux/amd64/kubectl
curl -LO https://dl.k8s.io/release/v1.37.1/bin/linux/amd64/kubectl.sha512
echo "$(cat kubectl.sha512)  kubectl" | sha512sum --check     # 1. download genuine? → kubectl: OK   (TWO spaces)
sha512sum kubectl $(which kubectl)                      # 2. prints both hashes → identical = installed is genuine too
echo "$(cat kubectl.sha512)  $(which kubectl)" | sha512sum --check   # shortcut: installed vs official hash directly → /usr/bin/kubectl: OK
```
- Step 1 compares the downloaded **binary** with the official **checksum file** (`kubectl.sha512` = only the hash text). Step 2 compares downloaded vs installed. The shortcut skips both and checks the installed binary straight against the official hash.
- The `.sha512` must be for the **same version** as the installed binary (`kubectl version --client`), else `FAILED` without any tampering.
- `sha512sum file` only **prints** a hash (you compare by eye). `--check` compares for you → OK/FAILED. The `.sha512` file holds only the hash, so build `<hash>  <file>` yourself.
- `file kubectl` must say `ELF 64-bit` — HTML means a wrong URL.
- Any version works via `dl.k8s.io/release/vX.Y.Z/bin/linux/amd64/<binary>`.

**Running binary inside a container** (apiserver image is distroless → no `kubectl exec`):
```bash
pgrep -x kube-apiserver                                         # PID
ls -l /proc/<PID>/exe                                           # the running binary
sha512sum kube-apiserver /proc/<PID>/root/usr/local/bin/kube-apiserver   # identical = untampered
```
`/proc/<PID>/root/` = the container's filesystem as the process sees it (also used in 6.2). kubelet runs on the host → `sha512sum $(which kubelet)`.

**killer.sh Q6 — "delete binaries in folder X that don't match these hashes"**
```bash
cd /course/6/binaries && awk '{print $2"  "$1}' ../verified-hashes | sha512sum --check    # file "name hash" → all at once
for b in kubeadm kubelet; do echo "$(cat $b.sha512)  $b"; done | sha512sum --check         # official .sha512 files next to binaries
echo "<hash from task text>  /course/6/binaries/kubelet" | sha512sum --check                # hashes only in the task text
```
Delete everything not `OK`.

| Trap | Meaning |
|---|---|
| given hash contains a non-hex char (`o` for `0`) → `no properly formatted checksum lines` / `improperly formatted` | can't match → **mismatch → delete** |
| task names a folder | touch **only** files in that folder — I once deleted the cluster's running binaries via `/proc/<pid>/exe` 😬 |
| `/proc/<pid>/exe` | only when the task says "running binary" (then: same version as the checksum? `kubelet --version` on that node) |
| `echo file.sha512 file` / `cat file.sha512 binary` | sends the filename / binary bytes → use `"$(cat file.sha512)  file"` |

---

### 1.6 GUI elements / Dashboard

**Why:** Tesla (2018) — Dashboard exposed to the internet with too many privileges → crypto miners. (Smaller topic; the Dashboard project is archived, successor Headlamp.)

- Don't expose dashboards externally; use `kubectl port-forward` (localhost → pod, tunnelled over HTTPS) or `kubectl proxy` (localhost HTTP → apiserver with your kubeconfig creds).
- Restrict with RBAC: **RoleBinding + ClusterRole** = that role only in one namespace; never bind the Dashboard SA to `cluster-admin`.
- Dangerous args: `--enable-skip-login` (anyone logs in as the SA) · `--enable-insecure-login` / `--insecure-port` (plain HTTP). Good: `--auto-generate-certificates`.

```bash
k -n kubernetes-dashboard port-forward svc/kubernetes-dashboard 8443:443
k -n kubernetes-dashboard create rolebinding view --serviceaccount kubernetes-dashboard:kubernetes-dashboard --clusterrole view
```

---

## 2. Cluster Hardening (15%)

### 2.1 RBAC

**Why:** controls what users and ServiceAccounts may do. Only **allow** rules, everything else denied; permissions are **additive** (no deny rules). kubeadm default: `--authorization-mode=Node,RBAC`.

| Defines permissions | Grants them (binding) | Result |
|---|---|---|
| Role (one ns) | RoleBinding | permissions in that namespace |
| ClusterRole (all ns + cluster-scoped) | ClusterRoleBinding | everywhere |
| **ClusterRole** | **RoleBinding** | ClusterRole's permissions **only in that namespace** (reuse one role in many ns) |
| Role | ClusterRoleBinding | ❌ not possible |

> A ClusterRoleBinding can't be narrowed per namespace — be careful with them. Built-in ClusterRoles: `view`, `edit`, `admin`, `cluster-admin`. **If the task says "built-in", use them.**

```bash
k -n red create role secret-manager --verb=get --resource=secrets            # name is positional (no --name)
k -n red create rolebinding secret-manager --role=secret-manager --user=jane
k create clusterrole deploy-deleter --verb=delete --resource=deployments
k create clusterrolebinding deploy-deleter --clusterrole=deploy-deleter --user=jane   # all ns
k -n red create rolebinding deploy-deleter --clusterrole=deploy-deleter --user=jim    # only red
k create rolebinding dev-view --clusterrole=view --group=dev -n default              # group = cert O=
```
```bash
k -n red auth can-i get secrets --as jane                         # yes/no
k -n red auth can-i --list --as jane
k auth can-i delete secrets --as system:serviceaccount:default:accessor   # SA format
k api-resources --namespaced=false                                # cluster-scoped kinds
```

**Same permissions in several namespaces (now + "future" ones)** → one ClusterRole + one RoleBinding per ns (killer.sh preview):
```bash
k create clusterrole gianna-create --verb=create --resource=pods,deployments
for ns in security restricted internal; do k -n $ns create rolebinding gianna-create --clusterrole=gianna-create --user=gianna; done
k auth can-i create pods --as gianna -n default      # no → not cluster-wide
```

**Traps**
| Mistake | Correct |
|---|---|
| "can never read Secret contents" but role has `list` secrets | `list` returns full objects (`k get secrets -o yaml`) → remove `secrets` from **list/get/watch** |
| `k create clusterrole … --user=gianna` → `auth info "gianna" does not exist` | roles have **no subject**; `--user` there = kubeconfig flag. Users only go on **bindings** |
| `k edit` adds `deployments` under `apiGroups: [""]` → still `no` | Deployments are group **`apps`** → let `k create … --resource=` set groups |
| `--resources=` / `--force` on create | `--resource=a,b` · no `--force` → delete + recreate |
| `get` ≠ `list` | `k get secrets` = list → Forbidden with only `get`; `k get secret s1` works |
| binding name exists | names unique per ns → `k get rolebinding <n>` first |

**Hack Secrets / privilege escalation (killer.sh Q12)** — "this user shouldn't read secrets, find the values anyway". Always start with `k auth can-i --list`, then use whatever verb you *do* have:

| What the user CAN do | How to read the secret | Why it works |
|---|---|---|
| `pods get/list` + **`pods/exec`** | exec into a pod that **mounts** the secret (volume) or has it as **env**: `k exec <pod> -- cat /path` / `-- env` | the secret is already inside that pod |
| exec into a pod whose **SA** can read secrets | `TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token); curl -s --cacert .../ca.crt -H "Authorization: Bearer $TOKEN" https://kubernetes.default/api/v1/namespaces/<ns>/secrets/<name>` | pod inherits its SA's RBAC |
| **`pods create`** (no exec needed) | create a pod that **mounts** the secret as a volume and prints it, `restartPolicy: Never`, read via `k logs` | mounting a secret isn't checked against *your* RBAC — the kubelet resolves it. `create pods` ≈ read any secret in the ns |
| **`impersonate`** on serviceaccounts/users/groups | `k get secret <n> -o yaml --as=system:serviceaccount:<ns>:<sa>` | you become a SA that can read secrets |
| `secrets get` with **resourceNames: [x]** | only that one: `k get secret x -o yaml` | scoped get |

Traps: `--as=foo` impersonates a **user** `foo`; a SA needs `--as=system:serviceaccount:<ns>:<sa>`. API server is **https** only (`http://kubernetes.default` returns nothing). curl lives in `curlimages/curl`, not busybox/nginx. No `pods/exec` → use `k logs` + `restartPolicy: Never`. Query each secret **by name** (grep order ≠ which secret).

**RBAC operator debugging (killer.sh Q13)** — "operator crashes, add missing RBAC until it runs without permission errors / restarts":
```bash
k -n <ns> logs <pod>                 # read the FORBIDDEN / "cannot list X in group Y" line
# add EXACTLY that one permission → pod restarts on its own → read the next error (loop, don't guess all upfront)
k -n <ns> delete pod <pod>           # force a quick restart instead of waiting for backoff
```
Scope each permission minimally — the rule that cost 5/6 in the mock:
| Permission | Resource scope | Binding |
|---|---|---|
| namespaced resource (pods, configmaps, deployments/scale) in ONE ns | namespaced | **Role + RoleBinding** |
| cluster-scoped resource (nodes, CSRs, PVs) | cluster | **ClusterRole + ClusterRoleBinding** |
| namespaced resource across ALL ns | — | ClusterRole + ClusterRoleBinding |

**Special verbs that `can-i list` can't reveal — and the exact rules** (these were my mock losses):
```bash
# approve CSRs (NOT a verb on certificatesigningrequests!)
#  rule 1: update on certificatesigningrequests/approval
#  rule 2: approve on signers, resourceNames: [the signerName]
# mint tokens for a SA:
k -n <ns> create role token-minter --verb=create --resource=serviceaccounts/token --resource-name=<sa>
k -n <ns> create rolebinding token-minter --role=token-minter --serviceaccount=<ns>:<operator-sa>
```
- `--resource-name=<x>` on `k create role/clusterrole` scopes the rule to one named object (minimal). Can't mix a named and an un-named rule in one imperative command → use an apply/yaml for that (e.g. the CSR approver, which needs `/approval` un-named + `signers` named).
- Subresources in a rule: write `resource/subresource` → `deployments/scale`, `certificatesigningrequests/approval`, `serviceaccounts/token`.
- `--serviceaccount=<ns>:<name>` on a binding = subject kind ServiceAccount, that ns+name.
- **Test with the real action, not `can-i`**: `k -n <ns> create token <sa> --as=system:serviceaccount:<ns>:<op>` (mint), or the operator's own live API call. `k auth can-i` can give stale/wrong answers on a flaky cluster — a successful live request is the truth.

---

### 2.2 Users & certificates (CSR API)

**Why:** there is no User object. A user = someone with a client cert signed by the cluster CA. **CN = username, O = group.** A cert **can't be revoked** → remove RBAC access and use short `expirationSeconds`.

```bash
openssl genrsa -out jane.key 2048
openssl req -new -key jane.key -out jane.csr -subj "/CN=jane/O=dev"      # repeat /O= for more groups
cat jane.csr | base64 -w 0                                               # one line → spec.request
```
```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: jane
spec:
  request: <base64 of jane.csr>
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages: [client auth]
```
```bash
k apply -f csr.yaml && k certificate approve jane
k get csr jane -o jsonpath='{.status.certificate}' | base64 -d > jane.crt
k config set-credentials jane --client-key=jane.key --client-certificate=jane.crt --embed-certs
k config set-context jane --user=jane --cluster=kubernetes
k get pods --context jane                                 # run as jane without switching
k config use-context jane                                 # switch (set-context does NOT switch!)
k config current-context
k config delete-context jane && k config delete-user jane # cleanup = 2 entries (cert stays valid!)
```

**Traps**
| Mistake | Correct |
|---|---|
| `-subj "/CN=name=bob,group=dev"` | `-subj "/CN=bob/O=dev"` |
| `openssl req -out -text bob.csr` | `openssl req -in bob.csr -noout -subject` (every option needs `-`) |
| `--embed-certs` on `set-context` | belongs on `set-credentials` · `--raw` belongs on `config view` |
| `could not stat client-certificate file` | typo in the path (`jane-crt`) → `ls` first |
| `users[0]` assumed admin | select by name: `jsonpath='{.users[?(@.name=="kubernetes-admin")].user.client-key-data}'` |
| `base64 jane.csr` pasted into `request:` → multi-line → invalid | `base64 -w0 jane.csr` or `base64 jane.csr \| tr -d "\n"` (plain base64 wraps every 76 chars) — **lost a point in mock #2** |
| forgot `expirationSeconds` → `REQUESTEDDURATION <none>`, cert valid 1 year | `spec.expirationSeconds: 86400` → check `k get csr` shows `24h` / `openssl x509 -in x.crt -noout -enddate` |
| "how is jane in group devs?" | from the cert's `O=devs` — no group object exists |

**Groups in RBAC:** `k -n team-blue create rolebinding devs-pods --role=devs-pods --group=devs` · test: `k auth can-i list pods -n team-blue --as jane --as-group devs` (`--as` alone doesn't know the cert groups) · `k auth whoami --context jane@kubernetes` → `Groups: [devs system:authenticated]`

**killer.sh Q9 pattern** (given CSR yamls)
```bash
k apply -f csr-a.yaml && k certificate approve <a>
k get csr <a> -o jsonpath='{.status.certificate}' | base64 -d > /course/9/a.crt    # "decoded" = PEM (head -1 → BEGIN CERTIFICATE)
k apply -f csr-b.yaml && k certificate deny <b> && k describe csr <b> > /course/9/b.log
openssl req -in new.csr -noout -subject                                            # CN → metadata.name
k apply -f new.csr.yaml --dry-run=server                                           # validate a CSR yaml without creating it
```

---

### 2.3 ServiceAccounts

**Why:** every pod gets a SA (default: `default`) and its token is mounted → any pod can talk to the API as that SA. Since 1.24 tokens are **projected and short-lived** (no auto Secret; `k create token <sa>`).

```bash
# inside a pod
mount | grep ser                     # /run/secrets/kubernetes.io/serviceaccount → ca.crt namespace token
curl --cacert /run/secrets/kubernetes.io/serviceaccount/ca.crt https://kubernetes.default/api/v1/namespaces \
  -H "Authorization: Bearer $(cat /run/secrets/kubernetes.io/serviceaccount/token)"
# 403 "system:serviceaccount:default:accessor" → authenticated, RBAC denies
```

**Don't mount the token if the pod doesn't need the API**
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: build-robot
automountServiceAccountToken: false     # all pods using this SA
---
spec:                                   # Pod level — takes PRECEDENCE over the SA
  serviceAccountName: build-robot
  automountServiceAccountToken: false
```
Least privilege: one SA per app · never give rights to `default` · RoleBinding over ClusterRoleBinding.

---

### 2.4 Restrict API access

**Request flow:** Authentication ("who are you?" → fails **401**) → Authorization (RBAC + Node authorizer → fails **403**) → Admission (NodeRestriction, PSA, quotas, webhooks) → etcd.

| Response | Meaning |
|---|---|
| `401 Unauthorized` | authN failed (anonymous off / bad creds) |
| `403` + `system:anonymous` | anonymous auth is **ON**, RBAC denied |
| `403` + real user/SA | authenticated, RBAC denied |

**Checklist:** no anonymous access · no insecure port (`--insecure-port` **removed in 1.24** → `unknown flag`, apiserver won't start) · don't expose the apiserver · NodeRestriction on · RBAC least privilege · no SA tokens where not needed.

**`--anonymous-auth=false` trap:** the apiserver's `/livez` `/readyz` probes are **anonymous** → 401 → restart loop (rising ATTEMPT in `crictl ps`, controller-manager CrashLoop). Fix: remove the flag; proper way = `AuthenticationConfiguration` allowing anonymous only for `/livez`, `/readyz`, `/healthz`.

**Apiserver TLS hardening (killer.sh Q15)** — manifest `/etc/kubernetes/manifests/kube-apiserver.yaml` (backup to **~/**, never the manifests dir):
```yaml
    - --tls-min-version=VersionTLS13                                            # or VersionTLS12
    - --tls-cipher-suites=TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384   # comma, NO spaces
```
Verify (apiserver restarts itself — `watch crictl ps` until ATTEMPT stops rising):
```bash
grep advertise /etc/kubernetes/manifests/kube-apiserver.yaml                    # the curl/s_client target IP
curl --tls-max 1.2 --tlsv1.2 -k https://<ip>:6443 > /course/15/curl.log 2>&1    # min=1.3 → "tlsv1 alert protocol version" (2>&1 or log is empty!)
echo | openssl s_client -connect <ip>:6443 -tls1_2 2>/dev/null | grep -E "Protocol|Cipher"   # negotiated version + cipher
k get --raw /readyz                                                             # ok
```
| Trap | Fix |
|---|---|
| apiserver flag vs kubelet config | **CLI = kebab** `--tls-min-version` · **config file = camelCase** `tlsMinVersion` (value `VersionTLS12/13` both) |
| cipher list separator | comma, no spaces: `A,B` |
| `curl > log` empty | errors → stderr → `> log 2>&1` |
| config uses `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`, openssl shows `ECDHE-RSA-AES128-GCM-SHA256` | same cipher, IANA name vs OpenSSL name — don't panic |
| edited manifest, apiserver gone | typo/bad value → `crictl logs` + `/var/log/pods/...apiserver...`, restore backup from ~/ |

**Manual API request with kubeconfig certs**
```bash
k config view --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d > ca
k config view --raw -o jsonpath='{.users[?(@.name=="kubernetes-admin")].user.client-certificate-data}' | base64 -d > crt
k config view --raw -o jsonpath='{.users[?(@.name=="kubernetes-admin")].user.client-key-data}' | base64 -d > key
curl -s https://<apiserver-ip>:6443/api/v1/namespaces --cacert ca --cert crt --key key | jq -r '.items[].metadata.name'
rm ca crt key
```

**NodeRestriction** (`--enable-admission-plugins=NodeRestriction`, kubeadm default)
- A kubelet (`system:node:<name>`) may only modify **its own** Node and pods bound to it.
- Labels with prefix **`node-restriction.kubernetes.io/`** can only be set by admins → use them in `nodeSelector` for sensitive workloads (a hacked node can't label itself into them).
```bash
# on the worker
export KUBECONFIG=/etc/kubernetes/kubelet.conf
k label node cks-master x=y                                   # Forbidden: not its own node
k label node cks-worker x=y                                   # allowed
k label node cks-worker node-restriction.kubernetes.io/x=y    # Forbidden: restricted prefix
unset KUBECONFIG
```

---

### 2.4b KubeletConfiguration the kubeadm way (killer.sh Q7)

**Why:** "so new nodes get it too" = change the cluster **template**, not just a node file. Docs: "Reconfiguring a kubeadm cluster" → *Applying kubelet configuration changes* (search `kubeadm upgrade node phase kubelet-config`).

```
ConfigMap kube-system/kubelet-config   ← template (used by kubeadm join / upgrade)
        ▼  kubeadm upgrade node phase kubelet-config   (on EACH node)
/var/lib/kubelet/config.yaml           ← node file
        ▼  systemctl restart kubelet                    (on EACH node)
running kubelet                        ← /configz shows this
```
```bash
k -n kube-system edit cm kubelet-config          # add under data.kubelet, camelCase: containerLogMaxSize: 5Mi / containerLogMaxFiles: 3
kubeadm upgrade node phase kubelet-config        # master, then ssh worker and repeat   (--dry-run first if unsure)
grep -E "containerLog|tlsMin" /var/lib/kubelet/config.yaml
systemctl restart kubelet                        # both nodes — else "kubelet uses updated config" fails
k get --raw /api/v1/nodes/<node>/proxy/configz | jq '.kubeletconfig | {containerLogMaxSize, containerLogMaxFiles, tlsMinVersion, streamingConnectionIdleTimeout}'
```
| Trap | Fix |
|---|---|
| forgot `systemctl restart kubelet` | kubelet reads config.yaml only at start → 2 checks lost |
| `tls-min-version: …` in the ConfigMap → `W… strict decoding error: unknown field` but "successfully upgraded" | config file = **camelCase** (`tlsMinVersion`), CLI flags = kebab-case (`--tls-min-version`). Field silently dropped → read W/E lines + grep the result |
| edited only `/var/lib/kubelet/config.yaml` | lost on next join/upgrade → ConfigMap first |
| `curl … > file` saved nothing | errors go to stderr → `> file 2>&1` (`-sS` hides progress meter) |

---

### 2.5 Upgrade Kubernetes

**Why:** only the **3 newest minor versions** get (security) patches. No LTS. New minor every ~4 months.

**Rules:** control plane first, then workers · one minor at a time · components may be the apiserver's minor or **one below**, never newer · drain before, uncordon after each node.

```bash
# control plane
k drain cks-master --ignore-daemonsets
sed -i 's/v1.36/v1.37/' /etc/apt/sources.list.d/kubernetes.list && apt-get update   # pkgs.k8s.io = one repo PER MINOR
apt-cache madison kubeadm | head                                                  # exact version string, e.g. 1.37.1-1.1
apt-mark unhold kubeadm && apt-get install -y kubeadm=1.37.1-1.1 && apt-mark hold kubeadm
kubeadm upgrade plan && kubeadm upgrade apply v1.37.1
apt-mark unhold kubelet kubectl && apt-get install -y kubelet=1.37.1-1.1 kubectl=1.37.1-1.1 && apt-mark hold kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet
k uncordon cks-master
# worker (from master: k drain cks-worker --ignore-daemonsets --delete-emptydir-data ; then ssh + sudo -i):
#   apt-mark unhold kubeadm && apt-get install -y kubeadm=1.37.4-1.1 && apt-mark hold kubeadm
#   kubeadm upgrade node                       # NODE, not "apply"
#   apt-mark unhold kubelet kubectl && apt-get install -y kubelet=1.37.4-1.1 kubectl=1.37.4-1.1 && apt-mark hold kubelet kubectl
#   systemctl daemon-reload && systemctl restart kubelet
#   (from master) k uncordon cks-worker
```
If both minor repos are already enabled (killer.sh/this lab show `.../v1.36/deb` and `.../v1.37/deb` both `Hit`), **skip the `sed`** — `apt-cache madison kubeadm` already lists the target. Order that matters: kubeadm → `upgrade apply` (cp) / `upgrade node` (worker) → kubelet+kubectl → restart → uncordon.

**Traps**
- `apt-get update` → `403 Forbidden ... v1.38/deb/InRelease` = that minor doesn't exist (pkgs.k8s.io answers 403, not 404). The keyring filename contains the minor too (`1-37`).
- `kubelet version` → unknown command → `kubelet --version`.
- Check `k get nodes` shows no `SchedulingDisabled` at the end.

---

### Apiserver config files — always 3 pieces
Every file/dir an apiserver flag points to (`--encryption-provider-config`, `--audit-policy-file`, `--audit-log-path`, `--admission-control-config-file`) needs **flag + volumeMount + hostPath volume**, otherwise `no such file or directory`.
```yaml
    volumeMounts:
    - {name: enc, mountPath: /etc/kubernetes/enc, readOnly: true}
  volumes:
  - name: enc
    hostPath: {path: /etc/kubernetes/enc, type: DirectoryOrCreate}
```
Debug: `crictl ps -a | grep apiserver` → `crictl logs <id>` · newest log: `ls -t /var/log/pods/kube-system_kube-apiserver-*/kube-apiserver/ | head -1` · YAML errors only show in `journalctl -u kubelet`.

---

## 3. System Hardening (10%)

### 3.1 Reduce the host attack surface

**Why:** a node should only run Kubernetes. Every extra service, open port, package or user is attack surface. Nodes should be ephemeral (rebuilt from images).

**Exam tasks:** find what listens on port X and stop it · disable a service permanently · remove a package · lock/remove a user.

**Ports: who → binary → service or process → package**
```bash
ss -tlnp | grep 8888             # -t TCP -l listening -n numeric -p process → PID
lsof -i :8888                    # one port (the ":" matters)
ls -l /proc/<PID>/exe            # the real binary (process name can lie, exe can't)
systemctl status <PID>           # which unit owns the PID → service; "session-x.scope" → plain process
dpkg -S <binary-name>            # which package owns it (search by NAME: Ubuntu 24.04 merged /bin and /usr/bin)
```
Then: service → `systemctl disable --now <unit>` · plain process → `kill <PID>` · "remove it" → `apt purge <pkg>`.
**"Kill the miner and delete the binary"** (killer.sh preview, ~2 min): don't know the node → `ss -tlnp | grep 6666` on master, then worker → `ls -l /proc/<PID>/exe` → `kill -9 <PID>; rm <path>` → re-check `ss`. `dpkg -S` = "no path found" is **expected** (dropped binaries belong to no package) — don't dig further. Container process: `exe` path is inside the container → real file `/proc/<PID>/root/<path>`; `(deleted)` = file gone, just kill.
In `ss`: `0.0.0.0:` / `*:` = reachable from outside; `127.0.0.1:` = localhost only.

**Services**
```bash
systemctl list-units --type=service --state=running
systemctl disable --now snapd                       # stop + no start at boot
systemctl disable --now snapd.socket                # socket activation would restart it!
systemctl mask snapd                                # strongest: nothing can start it (unmask to undo)
systemctl is-active snapd; systemctl is-enabled snapd   # proof: inactive / disabled (not-found = not installed)
```

**Packages**
```bash
dpkg -l | grep telnet            # ii = installed. telnet runs via inetd → no systemd unit, check PACKAGES
apt purge -y inetutils-telnetd   # purge = remove + config files
apt autoremove --purge -y
dpkg -l | grep telnet            # re-check! "telnetd" was only a transitional dummy package
```
Why: telnet/FTP/plain HTTP send passwords in clear text (`tcpdump -A port 23` shows them).

**Users**
```bash
grep -vE 'nologin|false' /etc/passwd    # users with a login shell
getent group sudo                       # members after the last ":" (also finds LDAP users)
usermod -L <user>                       # lock password (= passwd -l)
passwd -S <user>                        # 2nd field L = locked, P = usable
usermod -s /usr/sbin/nologin <user>     # also blocks SSH-key logins
userdel -r <user>                       # delete + home dir
```

**Traps**
| Mistake | Correct |
|---|---|
| `ls /proc/<PID>/root/...` for a host process → then stopped containerd 😬 | `/proc/<PID>/root` only matters for **container** processes; for host processes it's just `/`. Never stop containerd/kubelet |
| `systemctl status python3.12` | takes a **unit name or PID**, not a binary |
| `cat /proc/<pid>/exe` | prints the binary → `ls -l` |
| `dpkg -i` / `dpkg -l <pkg>` to find the owner | `-i` = install a .deb! Owner = **`dpkg -S`** · `-l` list · `-P` purge |
| `lsof -i 5951` | port needs a colon: `lsof -i :5951` |
| `passwd -s` | `passwd -S` |

---

### 3.2 Kernel modules

**Why:** rarely used network protocol modules (`sctp`, `dccp`) had kernel CVEs; if a process can load them, the attack surface grows.

```bash
modinfo sctp          # exists on this kernel?
lsmod | grep sctp     # loaded? 3rd column = use count
modprobe -r sctp      # unload (FATAL: in use → block it + reboot)
echo -e "blacklist sctp\ninstall sctp /bin/false" > /etc/modprobe.d/sctp.conf
modprobe sctp; echo $?    # Error running install command '/bin/false' ... → exit 1 ✅
```
| Line in `/etc/modprobe.d/*.conf` | Blocks auto-load | Blocks manual `modprobe` |
|---|---|---|
| `alias net-pf-X off` | ✅ | ❌ |
| `blacklist sctp` | ✅ | ❌ |
| `install sctp /bin/false` (full path!) | ✅ | ✅ |
Every `.conf` in `/etc/modprobe.d/` is read → use the file the task names, else your own.

---

### 3.3 AppArmor

**Why:** a profile per program restricts files, capabilities and network — an extra layer between the process and the kernel.
**Modes:** **enforce** = block + log · **complain** = only log · **unconfined** = nothing.

**Profile**
```
#include <tunables/global>

profile deny-tmp-write flags=(attach_disconnected) {
  #include <abstractions/base>

  file,                 # allow all file access …
  capability,           # needed for nginx (chown etc.) — a profile allows ONLY what it lists
  network,              # needed for anything that listens/connects

  deny /tmp/** w,       # … except writes under /tmp. deny always wins
}
```
Perms: `r w x a(ppend) l(ink) k(lock) m(map)` · `**` recursive, `*` one level · every rule ends with `,`.
`profile <name> {` = attaches to nothing automatically (used via k8s / `aa-exec -p`). `/usr/bin/curl {` = name is the path → attaches to every run of that binary.

```bash
cat /sys/module/apparmor/parameters/enabled        # Y
aa-status                                          # loaded profiles + modes
apparmor_parser /etc/apparmor.d/deny-tmp-write     # load (enforce)
apparmor_parser -r -C /etc/apparmor.d/deny-tmp-write   # -r replace, -C complain
apparmor_parser -R /etc/apparmor.d/deny-tmp-write  # unload
journalctl -k | grep DENIED                        # what was blocked
```

**In Kubernetes** — load the profile **on the node where the pod runs**:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: apparmor-pod
spec:
  nodeName: cks-worker
  securityContext:                    # pod level (or per container — container wins)
    appArmorProfile:
      type: Localhost                 # Localhost | RuntimeDefault | Unconfined
      localhostProfile: deny-tmp-write   # the profile NAME inside the file, not the filename
  containers:
  - name: apparmor-pod
    image: nginx
```
```bash
k exec apparmor-pod -- touch /tmp/x                # Permission denied ✅
k exec apparmor-pod -- cat /proc/1/attr/current    # deny-tmp-write (enforce)
ps auxZ | grep nginx                               # (node) label column
```
`/proc/1/attr/current` values: `<name> (enforce|complain)` · `unconfined` · `cri-containerd.apparmor.d (enforce)` = containerd's default.

**aa-genprof** (generate a profile): `aa-genprof curl` → run the program in a **second terminal** → **S**can → **A**llow/**D**eny each event → **S**ave → **F**inish. Pressing F immediately = empty profile = everything denied.

**Traps**
| Symptom | Cause / fix |
|---|---|
| Pod `CreateContainerError: apparmor profile not found <name>` | Profile not loaded **on that node** (scheduler doesn't know profiles) → `k get pod -o wide` → `aa-status \| grep` on that node → `apparmor_parser` there or pin the pod |
| nginx `chown(...) failed (1: Operation not permitted)` | profile lacks `capability,` (and `network,`) |
| `aa-complain`/`aa-genprof`: `ERROR: Operation {'runbindable'} cannot have a source` | Python aa-* tools parse **all** profiles and choke on Ubuntu's passt profile → use `apparmor_parser`, or move `abstractions/passt`, `abstractions/pasta`, `usr.bin.passt` aside |
| `pod updates may not change fields other than ...` | securityContext is immutable → delete/recreate or new name |
| curl profile with no `network` line still has network | `abstractions/nameservice` includes network rules → add `deny network,` |
| Old annotation `container.apparmor.security.beta.kubernetes.io/...` | deprecated → use the `appArmorProfile` field |

---

### 3.4 seccomp

**Why:** filters **syscalls** (not commands). The `mkdir` command calls the `mkdirat` syscall → block both variants (`open/openat`, `chmod/fchmod/fchmodat/fchmodat2`, `unlink/unlinkat`). Check with `strace -e trace=mkdir,mkdirat mkdir /tmp/y`.

| `grep Seccomp /proc/1/status` | Meaning |
|---|---|
| `0` | disabled — any syscall |
| `1` | strict (read/write/exit/sigreturn only) |
| `2` | **filter** — a profile decides |

- A pod with **no** setting runs **Unconfined** (`0`) unless kubelet has `--seccomp-default`.
- `RuntimeDefault` = containerd's built-in profile (not a file). Blocks e.g. `unshare --user`. Required by PSS restricted.
- Own profiles: **on the node** under `/var/lib/kubelet/seccomp/`; `localhostProfile` is **relative** to it.

**"Block X" profile** — `/var/lib/kubelet/seccomp/profiles/deny-mkdir.json`
```json
{
  "defaultAction": "SCMP_ACT_ALLOW",
  "architectures": ["SCMP_ARCH_X86_64", "SCMP_ARCH_X86", "SCMP_ARCH_X32"],
  "syscalls": [
    { "names": ["mkdir", "mkdirat"], "action": "SCMP_ACT_ERRNO" }
  ]
}
```
```bash
jq . /var/lib/kubelet/seccomp/profiles/deny-mkdir.json > /dev/null && echo OK     # ALWAYS validate
```
| Task wording | `defaultAction` | List |
|---|---|---|
| "block X" | `SCMP_ACT_ALLOW` | X → `SCMP_ACT_ERRNO` (short) |
| "only allow these" / "deny by default" | `SCMP_ACT_ERRNO` | everything the app needs → `SCMP_ACT_ALLOW` (long, usually given; task = add/remove one) |
Actions: `ALLOW` · `ERRNO` (blocked, "Operation not permitted") · `KILL` · `LOG` (allow + log).

```yaml
spec:
  nodeName: cks-worker
  securityContext:
    seccompProfile:
      type: Localhost                             # Localhost | RuntimeDefault | Unconfined (case-sensitive)
      localhostProfile: profiles/deny-mkdir.json  # relative to /var/lib/kubelet/seccomp/
  containers:
  - name: c
    image: busybox
    command: ["sleep", "3600"]
```
```bash
k exec c -- mkdir /tmp/x        # Operation not permitted ✅
k exec c -- grep Seccomp /proc/1/status    # Seccomp: 2
```

**Traps**
| Symptom | Cause / fix |
|---|---|
| `cannot load seccomp profile "...": no such file or directory` → CreateContainerError | file missing on that node / wrong relative path |
| `CrashLoopBackOff`, logs `mkdir() ... (1: Operation not permitted)` | profile **works** — the app (nginx) needs that syscall → test with busybox |
| Deny-by-default with only 2 syscalls allowed | container can't start (needs execve, read, mmap…) |
| Invalid JSON (stray quote) | CreateContainerError → `jq` check |

> Error numbers tell the layer: **`1: Operation not permitted`** = seccomp / AppArmor / missing capability · **`30: Read-only file system`** = readOnlyRootFilesystem (6.3).

---

## 4. Minimize Microservice Vulnerabilities (20%)

### 4.1 securityContext & capabilities

**Why:** decides who the container runs as and what it may do. Pod-level fields apply to all containers; container-level wins. `capabilities`, `privileged`, `allowPrivilegeEscalation`, `readOnlyRootFilesystem` exist **only** at container level.

**Hardened pod** (docs: "Configure a Security Context for a Pod or Container")
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sec-pod
spec:
  securityContext:              # pod level
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000               # group owning mounted volumes
    runAsNonRoot: true
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: sec-pod
    image: busybox
    command: ["sleep", "3600"]
    securityContext:            # container level
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]           # add: ["NET_ADMIN"] only where needed (e.g. a proxy sidecar setting iptables)
```

| Field | Meaning |
|---|---|
| `runAsNonRoot: true` | refuse to start as uid 0. Image runs as root + no `runAsUser` → `CreateContainerConfigError: container has runAsNonRoot and image will run as root` |
| `privileged: true` | ≈ root on the node: all capabilities, all host devices, no seccomp/AppArmor, writable `/proc`/`/sys` → mount the host disk, load modules, escape. **Root in a container ≠ privileged** (root still gets `sysctl: Read-only file system`) |
| `allowPrivilegeEscalation: false` | sets `no_new_privs` → setuid binaries (`sudo`, `su`) can't raise privileges (`NoNewPrivs: 1` in `/proc/1/status`) |

**Verify**
```bash
k exec sec-pod -- id                          # uid=1000 gid=3000 groups=2000
k exec sec-pod -- grep -E "Cap|NoNewPrivs|Seccomp" /proc/1/status
capsh --decode=a80425fb                       # hex → capability names (apt install libcap2-bin)
```
| | drop ALL | default root container | privileged |
|---|---|---|---|
| `CapBnd` (maximum possible) | `0` | `a80425fb` (14 caps) | `1ffffffffff` (all) |
| `CapEff` (active now) | `0` | `a80425fb` | `1ffffffffff` |

**Traps:** a **non-root** process always shows `CapEff: 0` → test capabilities as root · `privileged` ≠ `allowPrivilegeEscalation` · nginx image runs as root → use busybox + `runAsUser` or `nginxinc/nginx-unprivileged` (uid 101).

---

### 4.2 Pod Security Standards (PSA)

**Why:** built-in admission (replaced PodSecurityPolicy, removed 1.25). Switched on **per namespace by label** — nothing to install. Docs: "Enforce Pod Security Standards with Namespace Labels".

```
pod-security.kubernetes.io/<MODE>=<LEVEL>                # MODE = enforce | warn | audit
pod-security.kubernetes.io/<MODE>-version=<vX.YY|latest> # pin, e.g. enforce-version=v1.37
```

| Level | Blocks |
|---|---|
| `privileged` | nothing |
| `baseline` | privileged, hostNetwork/PID/IPC, hostPath, hostPort, added caps (SYS_ADMIN…), Unconfined seccomp/AppArmor |
| `restricted` | baseline **+** must set runAsNonRoot, allowPrivilegeEscalation false, drop ALL, seccomp RuntimeDefault/Localhost; limited volume types |

| Mode | Non-compliant pod |
|---|---|
| `enforce` | rejected |
| `warn` | created + kubectl warning |
| `audit` | created + audit-log annotation |

```bash
k label ns prod pod-security.kubernetes.io/enforce=baseline
k label ns dev  pod-security.kubernetes.io/warn=restricted
k label ns prod pod-security.kubernetes.io/enforce=restricted --overwrite     # change existing label
k label --dry-run=server --overwrite ns --all pod-security.kubernetes.io/enforce=restricted   # who would violate?
k run nginx --image=nginx -n prod
# violates PodSecurity "restricted:latest": allowPrivilegeEscalation != false, unrestricted capabilities,
# runAsNonRoot != true, seccompProfile ...      ← the error IS your checklist
```

**Traps**
- PSA checks only **at creation** → existing pods keep running; delete/recreate (or `rollout restart`) to see violations.
- **Deployment trap:** with `enforce`, the Deployment is created but its ReplicaSet can't create pods → `k get events --sort-by=.lastTimestamp | tail` / `k describe rs`.
- Label key is `pod-security.kubernetes.io/` (not `pod.security/...`); the mode goes in the **key**, the level in the **value**.
- **No `Events:` in `describe rs`** → reason is also in `k -n <ns> get rs -o jsonpath='{.items[*].status.conditions[*].message}'` or `k -n <ns> get events | grep -i forbidden`.
- Remove a wrong label: `k label ns <ns> <key>-` (e.g. a bogus `enforce-1.37` is silently ignored).

**killer.sh Q4 pattern**
```bash
k label ns team-rose pod-security.kubernetes.io/enforce=baseline
k -n team-rose delete pod <pod> --force --grace-period 0
k -n team-rose get events | grep -i forbidden > /course/4/logs        # only the event lines
grep -c "violates PodSecurity" /course/4/logs
```

**Drill mistakes**
| Mistake | Fix |
|---|---|
| `describe rs > logs` (whole output) | write only the event/reason lines (`grep -i forbidden`) |
| `enforce-1.37: "1.37"` | `enforce-version=v1.37` |
| expected enforce to stop the running bad pod | enforce never evicts → delete pod / scale to 0 |
| wrote **pod** names when asked for **Deployment** names | `api-77b67d99d8-ll92f` → `api` (or `ownerReferences`) |
| edited a compliant Deployment nobody asked about | touch only what the task names |
| first `delete pod` hangs (`sleep infinity`) | `--force --grace-period 0` |
- Cluster-wide default: `PodSecurityConfiguration` inside an `AdmissionConfiguration` + `--admission-control-config-file` (+ mount). Namespace labels override it.

---

### 4.3 Secrets

**Why:** Secrets are only **base64** (encoding, not encryption) and stored **plain in etcd** by default.

```bash
k create secret generic db-creds --from-literal=user=admin --from-literal=pass='S3cret!'   # single quotes: ! = bash history
k get secret db-creds -o jsonpath='{.data.pass}' | base64 -d
k -n security patch secret vault-token -p '{"stringData":{"password":"newpass1"}}'   # change a value, no base64 needed
echo -n 'value' | base64                     # -n! without it a newline is encoded (ends in "Cg==") → app gets "value\n"
```
```yaml
spec:
  volumes:
  - name: creds
    secret:
      secretName: db-creds
  containers:
  - name: app
    image: busybox
    command: ["sleep", "3600"]
    volumeMounts:
    - name: creds
      mountPath: /etc/creds
      readOnly: true
    env:
    - name: DB_PASS
      valueFrom:
        secretKeyRef:            # ONE key   (envFrom.secretRef = ALL keys)
          name: db-creds
          key: pass
```
```bash
k exec app -- sh -c 'echo $DB_PASS; cat /etc/creds/user'    # single quotes → $ expands in the pod
```

**Who can read a secret**
| Who | How |
|---|---|
| `get`/`list` secrets in the ns | `k get secret -o yaml` |
| anyone who can **create pods** in the ns | mount any secret of that ns |
| root on a node | `crictl inspect <id>` (env), `/proc/<PID>/environ`, `/proc/<PID>/root/<mount>`, `/var/lib/kubelet/pods/<uid>/volumes/kubernetes.io~secret/` |
| etcd access / backups | `etcdctl get /registry/secrets/<ns>/<name>` → plain text |

**Protect:** RBAC (secrets + pods create/exec) · **encryption at rest** (4.4) · restrict node access · mount as files rather than env (env leaks into logs, crash dumps, child processes) · external stores (Vault, KMS, Secrets Store CSI).

---

### 4.4 etcd encryption at rest

**Why:** without it, root on the control plane / etcd backups = every secret. Docs: "Encrypting Confidential Data at Rest".

**Provider rules:** the **first** provider **writes** · all are tried in order to **read** · `identity: {}` = plain text · the apiserver reads the file **only at startup** · never remove an old key before all data is rewritten.

```bash
cp /etc/kubernetes/manifests/kube-apiserver.yaml ~/apiserver-before-enc.yaml
mkdir -p /etc/kubernetes/enc
head -c 32 /dev/urandom | base64          # key must decode to 16, 24 or 32 bytes
```
```yaml
# /etc/kubernetes/enc/enc.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources: ["secrets"]                  # secrets ONLY unless the task says otherwise
  providers:
  - aescbc:
      keys:
      - name: key1
        secret: <base64 32-byte key>
  - identity: {}                          # still read existing plain-text secrets
```
apiserver: `- --encryption-provider-config=/etc/kubernetes/enc/enc.yaml` + volumeMount + hostPath (the 3-pieces rule, section 2).

```bash
k get secrets -A -o json | k replace -f -       # re-write existing secrets → encrypted (encryption only applies on WRITE)
ETCDCTL_API=3 etcdctl --cacert /etc/kubernetes/pki/etcd/ca.crt --cert /etc/kubernetes/pki/apiserver-etcd-client.crt \
  --key /etc/kubernetes/pki/apiserver-etcd-client.key get /registry/secrets/default/db-creds | hexdump -C | head -5
# k8s:enc:aescbc:v1:key1:...  ✅  (provider : version : key name : ciphertext)
k get secret db-creds -o jsonpath='{.data.pass}' | base64 -d   # API still returns the plain value
```
| Goal | Provider order | Then |
|---|---|---|
| encrypt everything | `aescbc` first, `identity` last | `k get secrets -A -o json \| k replace -f -` |
| decrypt / disable | `identity` first, old key second | same replace, then remove the key |

**Traps**
| Symptom | Cause / fix |
|---|---|
| `secret is not of the expected length, got 8, expected one of [16 24 32]` | key too short → `head -c 32 /dev/urandom \| base64` |
| `open /etc/kubernetes/enc/enc.yaml: no such file or directory` | missing volumeMount/hostPath |
| Grepping `/var/lib/etcd/member/snap/db` still shows plain text | old **revisions** stay until compaction; my "gibberish" hit was the **Pod** referencing the secret → use `etcdctl get` (current value only) |
| `no matching prefix found` / `corrupt object`, controller-manager CrashLoop, pods `failed to sync configmap cache` | **My incident:** I encrypted `configmaps` too, then changed the config → unreadable objects → apiserver can't list them → whole cluster breaks. Fix: `identity` **first** + old key **second** for configmaps → restart apiserver → `k get cm -A -o json \| k replace -f -` → `systemctl restart kubelet` on both nodes |

Production: key sits in plain text on the master → use a **KMS** provider instead of aescbc.

**killer.sh Q11 — read a Secret directly from etcd**
```bash
grep etcd /etc/kubernetes/manifests/kube-apiserver.yaml          # cert paths if unsure
etcdctl --cacert /etc/kubernetes/pki/etcd/ca.crt --cert /etc/kubernetes/pki/etcd/server.crt \
  --key /etc/kubernetes/pki/etcd/server.key get /registry/secrets/team-daisy/database-access
# → select the printed output, copy, then: vi /course/11/etcd-secret-content → i → paste → :wq
echo -n Y29uZmlkZW50aWFs | base64 -d > /course/11/database-password   # decoded value, no newline
cat -A /course/11/database-password                                  # no "$" at the end = no newline
```
- **Copy-paste, not `>`**: `>` writes raw protobuf incl. invisible control bytes → checker rejected it (mock #2 lost point). Paste keeps only printable text.
- etcd stores Secret data **unencoded** inside protobuf (base64 is only the API view) → readable unless encrypted at rest.
- `ETCDCTL_API=3` is the default now — no need to set it.

**Verify every Secret of a namespace is encrypted**
```bash
for s in $(k -n team-daisy get secret -o name | cut -d/ -f2); do echo -n "$s: "; etcdctl --cacert /etc/kubernetes/pki/etcd/ca.crt --cert /etc/kubernetes/pki/etcd/server.crt --key /etc/kubernetes/pki/etcd/server.key get /registry/secrets/team-daisy/$s | grep -a -c "k8s:enc:aescbc"; done
# 1 = encrypted · 0 → k -n team-daisy get secret -o json | k replace -f -
```
| Drill mistake | Fix |
|---|---|
| `etcdctl … > file` | copy-paste the terminal output into vi |
| `echo value > file` → trailing newline | `echo -n` / decode base64 (`cat -A` to check) |
| copied the docs EncryptionConfiguration unchanged (`configmaps`, `pandas.awesome.bears.example`) | docs example = template → keep only what the task asks (`secrets`); extra configmaps = my cluster-breaking incident above |
| edited `enc.yaml`, nothing changed | apiserver reads it at start → move manifest out/in (a changed file isn't watched) |

---

### 4.5 OPA Gatekeeper

**Why:** policy engine as a validating admission webhook. **ConstraintTemplate** (Rego + a new CRD kind) → **Constraint** (where it applies + parameters).

```bash
k apply -f https://raw.githubusercontent.com/open-policy-agent/gatekeeper/v3.18.0/deploy/gatekeeper.yaml
k -n gatekeeper-system get pods
```

**Required labels** (from the Gatekeeper docs / gatekeeper-library — find, copy, adapt)
```yaml
apiVersion: templates.gatekeeper.sh/v1beta1
kind: ConstraintTemplate
metadata:
  name: k8srequiredlabels
spec:
  crd:
    spec:
      names:
        kind: K8sRequiredLabels
      validation:
        openAPIV3Schema:          # schema of the constraint's parameters
          type: object
          properties:
            labels:
              type: array
              items:
                type: string
  targets:
  - target: admission.k8s.gatekeeper.sh
    rego: |
      package k8srequiredlabels
      violation[{"msg": msg, "details": {"missing_labels": missing}}] {
        provided := {label | input.review.object.metadata.labels[label]}
        required := {label | label := input.parameters.labels[_]}
        missing := required - provided
        count(missing) > 0
        msg := sprintf("you must provide labels: %v", [missing])
      }
---
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredLabels
metadata:
  name: ns-must-have-owner
spec:
  match:
    kinds:
    - apiGroups: [""]
      kinds: ["Namespace"]
    # for Pod constraints add: excludedNamespaces: ["kube-system", "gatekeeper-system"]
  parameters:
    labels: ["owner"]
```
```bash
k apply -f template.yaml
k get constrainttemplate k8srequiredlabels -o jsonpath='{.status.created}'   # true → THEN the constraint
k apply -f constraint.yaml
k create ns test1          # denied by ns-must-have-owner: you must provide labels: {"owner"}
k describe k8srequiredlabels ns-must-have-owner | grep -A30 Violations       # audit: EXISTING violators (~every 60 s)
```
- A Rego rule is a violation only if **all** its lines are true (implicit AND).
- Allowed-registries example → 5.4.
- Admission blocks only **new** objects; audit reports existing ones.

**Traps**
| Symptom | Cause / fix |
|---|---|
| `no matches for kind "K8sRequiredLabels"` | constraint applied before the template CRD exists |
| `strict decoding error: unknown field "metadata.label"` | typo → `labels` |
| System pods blocked after restart | pod constraint without `excludedNamespaces` |
| Only `v1beta1` works | use the version the cluster serves (`k api-resources \| grep constraint`) |

---

### 4.6 Multi-tenancy

**Why:** isolate tenants on a shared cluster. Five building blocks:

| Layer | Tool |
|---|---|
| who may manage | namespace + RoleBinding to built-in `admin` |
| what pods may do | PSA label (4.2) |
| how much in total | ResourceQuota |
| defaults per container | LimitRange |
| who may talk to them | NetworkPolicy |
| (kernel / nodes) | RuntimeClass gVisor (4.7) · taint + `node-restriction.kubernetes.io/` label (2.4) |

```bash
k create ns tenant-a
k label ns tenant-a pod-security.kubernetes.io/enforce=restricted
k create rolebinding alice --clusterrole=admin --user=alice -n tenant-a
k auth can-i create pods -n tenant-a --as alice        # yes
k auth can-i get pods -n default --as alice            # no
```
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: tenant-a-quota
  namespace: tenant-a
spec:
  hard:
    pods: "5"
    requests.cpu: "1"        # same as "cpu: 1"
    requests.memory: 1Gi
    limits.cpu: "2"          # only if asked
    limits.memory: 2Gi
---
apiVersion: v1
kind: LimitRange
metadata:
  name: tenant-a-limits
  namespace: tenant-a
spec:
  limits:
  - type: Container
    default: {cpu: 200m, memory: 256Mi}          # default LIMITS
    defaultRequest: {cpu: 100m, memory: 128Mi}   # default REQUESTS
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-other-ns
  namespace: tenant-a
spec:
  podSelector: {}
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector: {}        # in "from", without namespaceSelector = pods of THIS namespace
```
```bash
k -n tenant-a describe quota tenant-a-quota
# 6th pod: exceeded quota: tenant-a-quota, requested: pods=1, used: pods=5, limited: pods=5
```
**Traps:** once a quota caps cpu/memory, pods **without** requests are rejected (`must specify requests.cpu`) → that's why the LimitRange exists · a custom namespace label in a `namespaceSelector` can be copied by other tenants → use `podSelector: {}` or `kubernetes.io/metadata.name`.

---

### 4.7 Container sandboxes (gVisor / RuntimeClass)

**Why:** normal containers share the host kernel (`uname -r` in a pod = the node's kernel) → a kernel exploit (Dirty COW, Dirty Pipe) escapes to the node. Sandboxes put a kernel layer in between.

| | gVisor (`runsc`) | Kata Containers |
|---|---|---|
| How | user-space kernel (Go) answers syscalls; only a filtered set reaches the host | lightweight VM with its own kernel per pod |
| Needs | nothing special | nested virtualization / KVM (often not on cloud VMs) |
| Cost | slower syscall/IO/network-heavy apps · not all syscalls/`/proc` · more memory per pod · GPU/hostNetwork limited | VM boot + memory |
Use selectively for **untrusted** workloads.

**Install on the node** (current version — the course's old runsc fails with `cgroups V2 is not yet supported`)
```bash
curl -fsSL https://gvisor.dev/archive.key | gpg --dearmor -o /usr/share/keyrings/gvisor-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/gvisor-archive-keyring.gpg] https://storage.googleapis.com/gvisor/releases release main" > /etc/apt/sources.list.d/gvisor.list
apt-get update && apt-get install -y runsc
```
`/etc/containerd/config.toml` (config version 3) + `systemctl restart containerd`:
```toml
[plugins."io.containerd.cri.v1.runtime".containerd.runtimes.runsc]
  runtime_type = "io.containerd.runsc.v1"
```
```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc              # must match the containerd runtime name
---
apiVersion: v1
kind: Pod
metadata:
  name: sandboxed
spec:
  runtimeClassName: gvisor
  nodeName: cks-worker      # only where runsc is installed
  containers:
  - name: sandboxed
    image: nginx
```
```bash
k exec sandboxed -- uname -r      # 4.19.0-gvisor   (node: 7.0.0-1021-aws)
k exec sandboxed -- dmesg         # Starting gVisor... Reticulating splines... Ready!
crictl inspect <id> | grep runtimeType     # io.containerd.runsc.v1
```
**Traps:** `cgroups V2 is not yet supported` = old runsc in `/usr/local/bin` → remove it + its shim, install from apt, `hash -r` · `no runtime for "runsc"` = containerd config missing / not restarted · handler name must match exactly.

---

### 4.8 Pod-to-pod encryption (Cilium) & mTLS

**Why:** pod traffic is unencrypted by default; an attacker inside the network can sniff it.

| | Cilium transparent encryption | Istio / service-mesh mTLS |
|---|---|---|
| Where | CNI, node ↔ node tunnel (`cilium_wg0`) | proxy per pod (sidecar/ambient) |
| Encrypts | pod traffic **between nodes** | every meshed connection |
| Identity | **nodes** only, no app identity | certificate per **workload** → "only A may call B" |
| Options | WireGuard (auto keys, UDP 51871) or IPsec | `PeerAuthentication mode: STRICT` |

**Enable WireGuard on a running Cilium**
```bash
k -n kube-system exec ds/cilium -- cilium-dbg status | grep Encryption     # Disabled
cilium upgrade --reuse-values --set encryption.enabled=true --set encryption.type=wireguard
k -n kube-system get cm cilium-config -o yaml | grep enable-wireguard     # "true"
k -n kube-system rollout restart ds/cilium && k -n kube-system rollout status ds/cilium
k -n kube-system exec ds/cilium -- cilium-dbg status | grep Encryption
# Encryption: Wireguard [NodeEncryption: Disabled, cilium_wg0 (Pubkey: ..., Port: 51871, Peers: 1)]
```
**Prove it** (pods on different nodes)
```bash
ip -d link show cilium_wg0                                                  # (node) wireguard interface
tcpdump -ni $(ip route show default | awk '{print $5}') udp port 51871 -c 5   # only UDP between node IPs, no HTTP
```
`tcpdump`: `-n` numeric · `-i <iface>` (`enX0` on my EC2, not `ens5`) · filter `udp port X` / `host IP` · `-c N` stop after N · `-A` print payload.

**Not encrypted:** pods on the **same node** · node-to-node host traffic (`NodeEncryption: Disabled`) · plain inside the node (root can sniff) · no workload identity.

**Optional — also encrypt node-to-node host traffic** (beta; control-plane nodes excluded by default — check the docs):
```bash
cilium upgrade --reuse-values --set encryption.nodeEncryption=true
k -n kube-system rollout restart ds/cilium && k -n kube-system rollout status ds/cilium
k -n kube-system exec ds/cilium -- cilium-dbg status | grep Encryption   # NodeEncryption: Enabled
```
| Traffic | `encryption.enabled` | + `nodeEncryption` |
|---|---|---|
| pod → pod on another node | ✅ | ✅ |
| node → node (host processes), pod → remote node IP | ❌ | ✅ |
| pod → pod on the same node | ❌ | ❌ |
Exam: curriculum asks for **pod-to-pod** → `encryption.enabled` + `encryption.type=wireguard` is what counts.

**Traps:** `--set Encryption=true` / `encryption.enable=true` are **silently ignored** — Helm values are case-sensitive and nested: `encryption.enabled=true` + `encryption.type=wireguard`. Check the ConfigMap, then restart `ds/cilium` only.

**mTLS concept:** both sides present certificates signed by a shared CA; a mesh issues and rotates them. Sidecars redirect traffic with iptables → need `capabilities.add: ["NET_ADMIN"]` (per container).

**Istio (killer.sh Q10)** — docs: `istio.io/latest/docs` (allowed) → search `PeerAuthentication` / "Sidecar Injection". Offline: `k explain peerauthentication.spec`.

*Sidecar injection for a whole namespace (current + future pods)*
```bash
k label ns team-sedum istio-injection=enabled            # future pods (mutating webhook at pod CREATE)
k -n team-sedum rollout restart deploy                   # current Deployments (+ sts / ds if any)
k -n team-sedum get pod debug -o yaml > p.yaml && k replace -f p.yaml --force --grace-period 0   # bare pods: recreate
k -n team-sedum get pod                                   # every pod 2/2 (app + istio-proxy)
```
Revision installs use `istio.io/rev=<rev>` instead · pod annotation `sidecar.istio.io/inject: "false"` = skipped.

*mTLS STRICT + exception*
```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata: {name: default, namespace: team-sedum}   # no selector = whole namespace (in istio-system = mesh-wide)
spec:
  mtls: {mode: STRICT}
---
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata: {name: two-permissive, namespace: team-sedum}
spec:
  selector: {matchLabels: {app: two}}               # the RECEIVER that must still accept plaintext
  mtls: {mode: PERMISSIVE}
```
- PeerAuthentication = what a workload **accepts inbound** (server side). Exception goes on the **receiver**, never on the client.
- Precedence: workload (`selector`) > namespace (`default`) > mesh (`istio-system`).
- STRICT test from a pod **without** sidecar → `curl: (56) Recv failure: Connection reset by peer`. PERMISSIVE → normal answer. Meshed pod → mTLS both ways, works in both modes.
- Save curl errors: no `-it` + `> file 2>&1` (with `-it` the TTY merges stderr into stdout).

| Drill mistake | Fix |
|---|---|
| exception put on the client (`app: one`) | inbound policy → selector = receiver (`two`) |
| two docs with the same `metadata.name` | second overwrites first — one resource per name |
| forgot bare pods after labeling ns | label only affects new pods → restart deploy + recreate bare pods |

---

## 5. Supply Chain Security (20%)

### 5.1 Image footprint (Dockerfile hardening)

**Why:** smaller image = fewer packages = fewer CVEs and less for an attacker to use. Exam usually: "fix these lines in the Dockerfile" — change only what's asked.

```dockerfile
FROM golang:1.23-alpine AS build          # build stage (compiler only here)
WORKDIR /
COPY app.go .
RUN CGO_ENABLED=0 go build app.go

FROM alpine:3.20                          # pinned tag, small base; only the LAST stage ships
RUN chmod a-w /etc                        # read-only /etc (as root, before USER)
RUN addgroup -S appgroup && adduser -S appuser -G appgroup -h /home/appuser
RUN rm -rf /bin/*                         # no shell — must be the LAST RUN
COPY --from=build /app /home/appuser/
USER appuser                              # non-root
CMD ["/home/appuser/app"]
```
| Rule | Protects against |
|---|---|
| multi-stage | compilers/build tools in prod (my lab: 1.02 GB → 17 MB) |
| pinned tag / package versions | silent image changes |
| non-root `USER` | exploit = root in the container |
| read-only `/etc` | tampering with users/config |
| no shell | interactive foothold via `exec` (`exec: "sh": executable file not found`) |

**Trap — `chmod a-w` not `444`:** on a directory `x` = permission to enter. `444` removes `x` → nobody can read files in `/etc`. `a-w` keeps `r-x`.

**killer.sh Q16 — "improve this image, tag v2, make the Deployment use it".** "Edit existing lines, add none":
```dockerfile
FROM alpine:3.4           -> alpine:3.22                           # 1. new base tag
RUN apk add vim curl nginx=1.10.3-r0  -> apk add vim nginx>=1.18.0 # 2. drop ONLY curl (keep vim)  3. change =ver to >=1.18.0
USER root                 -> USER myuser                          # 4. non-root (the user/group line already exists)
```
Then the FULL chain (forgetting the last two lost me 3/6):
```bash
cd /course/16/image
cp Dockerfile Dockerfile.bak
podman build -t registry.killer.sh:5000/image-verify:v2 .        # run podman as candidate, NOT root
podman run <img>:v2                                              # test — running as non-root nginx throws a write perm error = EXPECTED (proves USER myuser)
podman push <img>:v2
k -n team-maple set image deploy/image-verify <container>=registry.killer.sh:5000/image-verify:v2
k -n team-maple get deploy image-verify -o jsonpath='{.spec.template.spec.containers[0].image}'
```
| Trap | Fix |
|---|---|
| finished editing Dockerfile = done | NO — build + push + `k set image` on the Deployment (the actual deliverable) |
| "not installing curl" → deleted the whole RUN line | edit the line, remove only `curl`, keep vim/others (no new/removed lines) |
| nginx `=1.10.3-r0` | change operator too: `>=1.18.0` |
| nginx perm error on `podman run` | expected — it proves it runs as myuser, don't revert to root |
| ran podman as root | task says run as `candidate` |

---

### 5.2 Static analysis (kubesec, KubeLinter, conftest)

**Why:** catch insecure YAML/Dockerfiles before they reach the cluster. Each tool checks exactly the **path in its rule** — read the rule/policy first.

| Tool | What | How |
|---|---|---|
| kubesec | score-based risk of k8s YAML | fixed rules, `containers[]` level |
| KubeLinter | best-practice lint of YAML/Helm | fixed + configurable checks |
| conftest | **your own** Rego policies on YAML/JSON/Dockerfile | Rego, package `main` |

**Manual review — credential exposure** (killer.sh Q3: write filenames with issues)
```bash
tail -n +1 /course/3/files/* | less        # ALL files with "==> name <==" headers (cat shows no names)
grep -rniE 'pass|token|secret|key|cred|auth|ARG|hostPath' /course/3/files   # safety net after reading
```
| Issue ❌ | Fine ✅ (decoys) |
|---|---|
| `ENV`/`ARG` with a secret in a Dockerfile (`docker history`) | `RUN --mount=type=secret` |
| `COPY secret` → `RUN rm secret` (layer keeps it) · `COPY credentials`/`id_rsa` | multi-stage: secret only in build stage, final copies just the binary |
| token in URL (`https://user:token@…`) · `.npmrc` written in a layer | `secretKeyRef` / `envFrom: secretRef` / secret volume `readOnly` |
| plain `value:` password · secret in `args`/flags · in annotations · in probe `httpHeaders` | projected SA token with `expirationSeconds` · `automountServiceAccountToken: false` |
| password in a **ConfigMap** | root / privileged / allowPrivilegeEscalation (= "no concern") |
| `echo`/`cat`/`env` of a secret in `command` → logs | |
| hostPath to `/etc/kubernetes/pki`, `/etc/kubernetes`, `/var/lib/kubelet`, `~/.kube` | |

**kubesec**
```bash
docker run -i kubesec/kubesec:512c5e0 scan /dev/stdin < pod.yaml      # or: kubesec scan pod.yaml
# "message": "Passed with a score of 2 points" | "Failed with a score of -28 points", critical: privileged == true
```
- `valid: true` only means parsable — the verdict is **message/score**. `critical` = must remove · `advise` = add for points.
- Only **container-level** `securityContext` counts (pod-level `runAsNonRoot` gives no points).

**KubeLinter**
```bash
kube-linter lint pod.yaml       # latest-tag, unset-cpu-requirements, unset-memory-requirements, no-read-only-root-fs, run-as-non-root
kube-linter checks list
```
Fix → re-run until `No lint errors found!` (tag the image, add requests/limits, securityContext).

**conftest** (Rego **v1** syntax — the course's `deny[msg] {` gives `'if' keyword is required`)
```rego
package main

deny contains msg if {
  input.kind == "Deployment"
  not input.spec.template.spec.securityContext.runAsNonRoot   # POD level path
  msg := "Containers must not run as root"
}
```
```rego
# Dockerfile: each line → {Cmd: "from", Value: ["ubuntu:24.04", "AS", "build"]}
package main
denylist := ["ubuntu"]
deny contains msg if {
  input[i].Cmd == "from"
  val := input[i].Value
  contains(val[_], denylist[_])
  msg := sprintf("unallowed image found %s", [val])
}
```
```bash
conftest test deploy.yaml -p policy/      # or: docker run --rm -v $(pwd):/project openpolicyagent/conftest test deploy.yaml
conftest test Dockerfile -p policy/
```
**Traps:** static checks ≠ valid YAML (conftest passed a Deployment whose selector didn't match its pod labels) → also `k apply --dry-run=server -f x.yaml` · container path is `input.spec.template.spec.containers[_].securityContext...`.

> Labels in a Deployment: `spec.selector.matchLabels` must all appear in `spec.template.metadata.labels`. Services/NetworkPolicies match **pod** labels, never the Deployment's own labels.

---

### 5.3 Image vulnerability scanning (Trivy)

```bash
trivy image -q -s HIGH,CRITICAL --ignore-unfixed --scanners vuln nginx:1.19 | grep Total
trivy image -q nginx:1.19 | grep CVE-2021-23017          # is one specific CVE in it?
```
| Flag | Meaning |
|---|---|
| `-q` | quiet (no INFO/WARN progress) |
| `-s HIGH,CRITICAL` | severity filter |
| `--ignore-unfixed` | only CVEs that have a fix |
| `--scanners vuln` | skip the slow secret scan |

**Typical task: find workloads with CRITICAL CVEs and scale them down** — read images **from the cluster**, don't type them:
```bash
for i in $(k -n team get deploy -o jsonpath='{..image}' | tr ' ' '\n' | sort -u); do echo "== $i"; trivy image -q -s CRITICAL --scanners vuln $i | grep Total; done
k -n team scale deploy one two --replicas=0
```
- Even "new"/alpine images had CRITICALs (nginx:1.27-alpine: 3) → always scan.
- kube-apiserver (distroless) findings are in the compiled Go binaries → only a newer k8s release fixes them.
- There is **no `trivy scan`** — it's `trivy image`.

---

### 5.4 Registries, digests & allow-lists

**Registries in use** (know them before writing an allow-list)
```bash
k get pods -A -o jsonpath='{.items[*].status.containerStatuses[*].image}' | tr ' ' '\n' | cut -d/ -f1 | sort -u
# docker.io · registry.k8s.io      (no registry in the name = docker.io, official images get library/)
```

**Pin by digest** (tags can be re-pushed; digests are content hashes)
```bash
k -n kube-system get pod kube-apiserver-cks-master -o jsonpath='{.status.containerStatuses[0].imageID}'
# registry.k8s.io/kube-apiserver@sha256:e190f9...   → put that in image: of the manifest (backup first)
k set image pod/mypod mypod=nginx@sha256:<digest>     # image is one of the few MUTABLE pod fields
```

**Private registry**
```bash
k create secret docker-registry my-reg --docker-server=<srv> --docker-username=<u> --docker-password=<p>
k patch serviceaccount default -p '{"imagePullSecrets": [{"name": "my-reg"}]}'    # or pod spec.imagePullSecrets
```

**Allow-list with Gatekeeper**
```yaml
apiVersion: templates.gatekeeper.sh/v1beta1      # check which version the CRD serves
kind: ConstraintTemplate
metadata:
  name: k8strustedimages
spec:
  crd:
    spec:
      names:
        kind: K8sTrustedImages
  targets:
  - target: admission.k8s.gatekeeper.sh
    rego: |
      package k8strustedimages
      violation[{"msg": msg}] {
        image := input.review.object.spec.containers[_].image
        not startswith(image, "docker.io/")
        not startswith(image, "registry.k8s.io/")
        msg := sprintf("not trusted image: %v", [image])
      }
---
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sTrustedImages
metadata:
  name: pod-trusted-images
spec:
  match:
    kinds:
    - apiGroups: [""]
      kinds: ["Pod"]
    excludedNamespaces: ["kube-system", "gatekeeper-system"]   # else system pods are blocked on restart
```
- `k run x --image=nginx` → **denied**: admission sees the raw string `nginx`; the runtime expands it to `docker.io/library/nginx` later. `--image=docker.io/nginx` → allowed.

---

### 5.5 ImagePolicyWebhook

**Why:** admission plugin that asks an **external backend** (`ImageReview`) "is this image allowed?". There are **no rules in Kubernetes** — the backend decides. In the exam you configure the **apiserver side** (certs + kubeconf are usually given).

`/etc/kubernetes/admission/admission_config.yaml`
```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AdmissionConfiguration
plugins:
- name: ImagePolicyWebhook
  configuration:
    imagePolicy:
      kubeConfigFile: /etc/kubernetes/admission/kubeconf   # the FILE, not the directory
      allowTTL: 50
      denyTTL: 50
      retryBackoff: 500
      defaultAllow: false        # backend unreachable → deny (fail closed) — usually what the exam wants
```
`kubeconf` = kubeconfig **for the backend**: `clusters` → `server: https://external-service:1234/check-image` + its CA · `users` → the apiserver's client cert/key.

apiserver (backup first):
```yaml
    - --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook
    - --admission-control-config-file=/etc/kubernetes/admission/admission_config.yaml
    volumeMounts:
    - {mountPath: /etc/kubernetes/admission, name: k8s-admission, readOnly: true}
  volumes:
  - name: k8s-admission
    hostPath: {path: /etc/kubernetes/admission, type: DirectoryOrCreate}
```
**Test without a backend:** `defaultAllow: false` → `k run x --image=nginx` → `Forbidden: Post "https://external-service:1234/check-image...": no such host` · `defaultAllow: true` → created (fail open). The config is read at startup → restart the apiserver after changes.

**Traps**
| Symptom | Cause / fix |
|---|---|
| `couldn't init admission plugin "ImagePolicyWebhook": no config specified` | plugin enabled without `--admission-control-config-file` |
| `unable to read client-cert ... no such file` | missing volumeMount — or you're reading an **old** log (compare timestamps; kubelet back-off delays retries; newest log via `ls -t`) |
| Pods still created with backend down | `defaultAllow: true` |
| Pod passes IPW but is still denied | admission plugins stack — e.g. a Gatekeeper constraint also applies |

---

### 5.6 SBOM

**Why:** a machine-readable list of every package + version in an image → "are we affected by CVE-X / package Y?" without re-pulling images. Docs allowed: `kubernetes-sigs.github.io/bom/cli-reference` (+ `--help`).

**The commands** (always full paths from the task, always `--format`)
```bash
# bom (k8s-sigs) — SPDX only
bom generate --image registry.k8s.io/kube-apiserver:v1.31.0 --format json --output /course/1/sbom1.json   # SPDX-JSON
bom generate --image nginx:1-alpine --output /course/1b/sbom.spdx                                          # SPDX tag-value (default)
bom generate --dirs /course/1c/app --format json --output /course/1c/app.json                              # a directory, not an image
bom document outline /course/1b/sbom.spdx > /course/1b/outline.txt                                         # tree view of packages

# trivy — generate SBOM from an image
trivy image -q --format cyclonedx --output /course/1/sbom2.json <img>                       # CycloneDX (NO vulns by default)
trivy image -q --format cyclonedx --scanners vuln --output /course/1c/cdx-vuln.json <img>   # CycloneDX + vulnerabilities
trivy image -q --format spdx-json --output /course/1b/etcd.json <img>                       # SPDX-JSON

# trivy — scan an existing SBOM (SPDX or CycloneDX, auto-detected)
trivy sbom -q --format json --output /course/1/sbom_check_result.json /course/1/sbom_check.json     # result as JSON
trivy sbom -q -s HIGH,CRITICAL --ignore-unfixed --output /course/1c/critical.txt <sbom>              # table (default) + filters
```

**Format names — the trap** (same meaning, different spelling per tool)
| Task says | bom | trivy |
|---|---|---|
| SPDX tag-value (text) | `--format tag-value` (default) | `--format spdx` |
| SPDX-JSON | `--format json` | `--format spdx-json` |
| CycloneDX | ❌ not supported | `--format cyclonedx` |
| scan result as JSON | — | `--format json` (default = **table**!) |

**Useful flags:** `-q` hide INFO noise · `-s HIGH,CRITICAL` severity filter · `--ignore-unfixed` only CVEs with a fix · `--scanners vuln` (needed for vulns in CycloneDX).

**Query an SBOM for a package version**
```bash
jq -r '.packages[] | select(.name=="libssl1.1") | .versionInfo' sbom.spdx.json     # SPDX-JSON
jq -r '.components[] | select(.name=="libssl1.1") | .version' sbom.cdx.json          # CycloneDX
```
| | CycloneDX (OWASP) | SPDX (Linux Foundation) |
|---|---|---|
| packages | `.components[].version` | `.packages[].versionInfo` |
| starts with | `"bomFormat": "CycloneDX"` | `"spdxVersion": "SPDX-2.3"` / `SPDXVersion:` (tag-value) |

**Verify every file (5 s):** `head -3 <file>` → `{` for JSON, right format name. Scan result: `grep '"ArtifactType"' <file>`.

**My mistakes (mock #2 + drills)**
| Mistake | Fix |
|---|---|
| `trivy sbom … --output x.json` → table in a .json file (lost the point) | `--format json` — file extension doesn't set the format |
| `trivy --format spdx` for "SPDX-JSON" | `spdx-json` (`spdx` = tag-value) |
| `bom --format spdx-json` | bom only knows `json` / `tag-value` |
| `output=/path` (no dashes) → `accepts 1 arg(s), received 2` | `--output` — missing `--` = stray positional arg |
| relative `--output sbom1.json` | full path; you'll be in another dir after ssh |
| CycloneDX "with vulnerabilities" had none | `--scanners vuln` |

---

### 5.7 Sign & verify images (cosign)

**Why:** a digest proves the content is unchanged; a **signature** proves **who** published it. Admission (Kyverno `verifyImages`, sigstore policy-controller) can refuse unsigned images.

```bash
COSIGN_PASSWORD="" cosign generate-key-pair                     # cosign.key (private, signs) + cosign.pub (verifies)
docker push ttl.sh/ibra-nginx:1h                                # → "digest: sha256:62223d..."  ← sign THIS
COSIGN_PASSWORD="" cosign sign --yes --key cosign.key ttl.sh/ibra-nginx@sha256:62223d...
cosign verify --key cosign.pub ttl.sh/ibra-nginx@sha256:62223d... | jq
# The cosign claims were validated · The signatures were verified against the specified public key
cosign tree <image@digest>                                      # what's attached (signatures, attestations)
cosign attest --yes --key cosign.key --type cyclonedx --predicate nginx.cdx.json <image@digest>   # SBOM as attestation
```
| Message | Meaning |
|---|---|
| `no signatures found` | never signed |
| `no matching signatures` | signed with a different key / tampered |
| `HEAD .../manifests/sha256:...: 404` | digest not in the registry |

**Traps:** always sign the **digest**, never a tag · **digest trap:** `docker inspect` RepoDigests showed the **multi-arch index** digest; `docker push` stored a different single-platform digest → signing the index = 404. Use the digest from the **push output** (or `crane digest`). Exam likely: run `cosign verify --key <pub>` and act on the result.

---

## 6. Monitoring, Logging & Runtime Security (20%)

### 6.1 strace — what is a process doing?

**Why:** a program can't touch files/network itself — it asks the kernel (syscall). strace prints every request + answer. Same layer seccomp filters.

```bash
pgrep -x etcd                              # exact PID (ps aux | grep etcd also matches kube-apiserver --etcd-servers…)
ps -C etcd -o pid,cmd                      # alternative · pstree -p | grep etcd
strace ls / 2>&1 | grep -E "openat|getdents|write"    # strace writes to stderr → 2>&1 before the pipe
strace -cw ls /                            # -c summary table · -w wall-clock time
strace -f -cw -p $(pgrep -x etcd)          # -p attach · -f all threads · Ctrl+C prints the table, process keeps running
```
Reading a line: `openat(AT_FDCWD, "/", O_RDONLY|O_DIRECTORY) = 3` → name(args) = result (fd 3, or `-1 ENOENT`). fd 0/1/2 = stdin/stdout/stderr.
Idle server = mostly waiting (`futex`, `epoll_pwait`, `nanosleep`). **Suspicious:** `execve` of shells/tools, `connect` to unknown IPs, `openat` on `/etc/shadow`, secrets, SA tokens.

**killer.sh Q14 — "find the Pod whose process uses syscall X, scale its Deployment to 0".** This is **strace on the node**, NOT Falco — "find the process / which syscall" = strace/ps. (My mock loss: saw "syscall" and reached for Falco.) Falco = continuous *rules*; strace = inspect *one running process now*.
```bash
# 1. which node + which pods
k -n <ns> get pod -o wide
ssh <node>; sudo -i
# 2. pod → container → host PID  (crictl)
crictl pods --name <deploy>                       # POD ID (Ready)
crictl ps --pod <POD_ID>                           # CONTAINER ID
crictl inspect <CTR_ID> | grep -A1 args            # confirm the process/args
crictl inspect <CTR_ID> | grep pid                 # use the BIG number (host PID), not "pid": 1 (in-container)
#    or straight to PID:  ps aux | grep <procname>
# 3. check the syscall  (strace → STDERR!)
timeout 5 strace -p <HOST_PID> -f 2>&1 | grep -c 'kill('     # >0 = offender · -f follows the "sleep & kill $!" child
# 4. scale the parent Deployment
k -n <ns> scale deploy <name> --replicas 0
```
| Trap (mock) | Fix |
|---|---|
| saw "syscall" → used Falco | "find the process" = strace/ps on the node |
| `strace -p PID \| grep kill` → empty | strace writes **stderr** → `2>&1 \| grep` |
| used `pid: 1` from crictl inspect | that's in-container; strace needs the **host** PID (the big one) |
| scaled only the first suspect | task says "Pod**(s)**" → strace **every** Deployment, scale only those that fire the syscall |
| `crictl ps <id>` → help page | filter flags: `crictl ps --pod <id>` / `crictl pods --name <x>` / `crictl ps --name <x>` |

---

### 6.2 /proc investigation

| `/proc/<PID>/…` | Shows |
|---|---|
| `exe` | the running binary (`ls -l`) |
| `cmdline` | full command + flags |
| `environ` | env vars — NUL-separated → `tr '\0' '\n' < /proc/<PID>/environ` |
| `fd/` | open files/sockets (symlinks) |
| `root/` | the container's filesystem as the process sees it |
| `status` | user, `CapEff`, `Seccomp`, `NoNewPrivs` |
| `attr/current` | AppArmor label |

**Secret from a pod's env, from the node (no kubectl exec)**
```bash
k get pod apache -o wide                                    # which node
pgrep -x httpd | head -1                                    # or: crictl inspect $(crictl ps -q --name apache) | grep '"pid"'
tr '\0' '\n' < /proc/<PID>/environ | grep SECRET
```
**Secret from etcd's open database file**
```bash
ls -l /proc/$(pgrep -x etcd)/fd | grep db                   # 9 -> /var/lib/etcd/member/snap/db
grep -a 1111222233334444 /proc/<PID>/fd/9                   # -a: binary as text → plain text without encryption at rest
```
**Lesson:** root on a node = every secret of its pods · root on the control plane = every secret in the cluster (RBAC doesn't apply) → encryption at rest, secrets as files, restrict node access.

---

### 6.3 Immutability (readOnlyRootFilesystem)

**Why:** a container should never change at runtime — build a new image instead. An attacker can't drop tools or modify files.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: immutable
spec:
  volumes:
  - {name: cache, emptyDir: {}}
  - {name: run, emptyDir: {}}
  containers:
  - name: immutable
    image: nginx
    securityContext:
      readOnlyRootFilesystem: true
      allowPrivilegeEscalation: false
    volumeMounts:                  # writable paths the app needs — the crash log tells you which
    - {name: cache, mountPath: /var/cache/nginx}
    - {name: run, mountPath: /run}
```
```bash
k logs immutable      # without volumes: mkdir() "/var/cache/nginx/client_temp" failed (30: Read-only file system)
k exec immutable -- touch /test           # Read-only file system ✅
k exec immutable -- touch /run/test       # works (emptyDir)
curl $(k get pod immutable -o jsonpath='{.status.podIP}')
```
- httpd needs `/usr/local/apache2/logs` instead.
- **`30: Read-only file system`** = RO root fs · **`1: Operation not permitted`** = seccomp/AppArmor/capability.
- Alternative trick (course): a `startupProbe` running `rm -f /bin/bash /bin/touch`.
- RBAC: only trusted people may edit pod specs, else they just remove the setting.
- **Copy the pod name exactly** (I wrote `immortable` → 0 points in the exam).

---

### 6.4 Falco

**Why:** runtime **detection** — watches syscalls (host + containers) and alerts on rules. **Falco never blocks** (blocking = seccomp/AppArmor/admission).

**Install (current, modern eBPF — the course's 0.32 kernel module fails to build on new kernels)**
```bash
curl -fsSL https://falco.org/repo/falcosecurity-packages.asc | gpg --dearmor -o /usr/share/keyrings/falco-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/falco-archive-keyring.gpg] https://download.falco.org/packages/deb stable main" > /etc/apt/sources.list.d/falcosecurity.list
apt-get update && FALCO_FRONTEND=noninteractive FALCO_DRIVER_CHOICE=modern_ebpf apt-get install -y falco
systemctl status falco-modern-bpf --no-pager
journalctl -fu falco-modern-bpf          # live alerts
```
| File | Purpose |
|---|---|
| `/etc/falco/falco.yaml` (+ `config.d/`) | **how Falco runs** (`json_output`, outputs, `append_output`) |
| `/etc/falco/falco_rules.yaml` | default rules — **don't edit** (updates overwrite) |
| `/etc/falco/falco_rules.local.yaml` | **your rules/overrides** — loaded last → wins |

**Find the rule behind an alert** — normal output shows only the rule's `output` text, not its name:
```bash
grep -n -C15 "A shell was spawned in a container with an attached terminal" /etc/falco/falco_rules.yaml | grep "rule:"
# - rule: Terminal shell in container       (condition: spawned_process and container and shell_procs and proc.tty != 0 …)
```
(`proc.tty != 0` = a terminal is attached → only `exec -it` fires it. `spawned_process`, `container`, `shell_procs` are macros.)

**Override output/priority** (`falco_rules.local.yaml`)
```yaml
- rule: Terminal shell in container
  output: SHELL!!! time=%evt.time user=%user.name container=%container.name pod=%k8s.pod.name
  priority: WARNING
  override:
    output: replace
    priority: replace
```
(Copying the whole rule with the same name also works.)

**New rule**
```yaml
- rule: Package management in container
  desc: Package manager run inside a container
  condition: spawned_process and container and proc.name in (apt, apt-get, dpkg)
  output: PACKAGE MANAGER!!! time=%evt.time user=%user.name container=%container.name cmd=%proc.cmdline
  priority: ERROR
```
Useful fields: `%evt.time %user.name %proc.name %proc.cmdline %container.id %container.name %k8s.pod.name %k8s.ns.name` (all: `falco --list=syscall`).

**After every rule edit:** `systemctl restart falco-modern-bpf` → read the startup log for `LOAD_ERR` / `Invalid`. A broken rule file does **not** stop Falco — it silently keeps the old rules (`Critical Falco internal: hot restart failure`).

**killer.sh Q16 — custom rules + log file** (my mock solution)
```yaml
- rule: Custom Rule 1                      # name EXACTLY as in the task (spaces)
  desc: containers accessing /etc/kubernetes on the host
  condition: container and fd.name startswith /etc/kubernetes
  output: "custom_rule_1 file=%fd.name container=%container.id"
  priority: WARNING

- rule: Custom Rule 2
  desc: processes doing kill syscalls
  condition: syscall.type = kill
  output: "custom_rule_2 event_signal=%evt.arg.sig event_pid=%evt.arg.pid container=%container.id"
  priority: INFO
```
| Task word | Condition |
|---|---|
| "all **containers** that…" | add `container` (else the host's kubelet reading /etc/kubernetes floods the log) |
| "all **processes** that…" | no `container` filter → host + containers |
| "path **starts with**" | `fd.name startswith /etc/kubernetes` (`fd.directory =` misses subdirs like `pki/`) |
| `{{FILEPATH}}` / `{{CONTAINER_ID}}` | `%fd.name` / `%container.id` |

**Run Falco manually for N seconds → log file**
```bash
systemctl stop falco-modern-bpf                 # only ONE Falco (exam: `systemctl stop falco`)
timeout 40 falco > /course/16/logs              # alerts = stdout → file; startup msgs = stderr → screen
grep -c custom_rule_1 /course/16/logs; grep -c custom_rule_2 /course/16/logs   # both > 0
```
(Nothing on screen during the run is normal — alerts are going into the file.)

**killer.sh Q2 pattern — find pod → scale down / fix rule → collect logs**
```bash
falco -U 2>/dev/null | grep -i "passwd\|Package management"      # -U = unbuffered; pod/ns already in alert (k8s_pod_name=…, k8s_ns_name=…)
grep -n -B40 "opened for reading by non-trusted" /etc/falco/falco_rules.yaml | grep "rule:" | tail -1   # rule NAME from alert TEXT
timeout 25 falco -U 2>/dev/null | grep "Package management" > /tmp/falco.log; wc -l /tmp/falco.log
# → copy lines into the file on the host the task names (vi + paste, or scp)
k -n <ns> scale deploy <name> --replicas 0                         # LAST, after logs are collected
```
Change only priority/output of a default rule → `falco_rules.local.yaml` (never edit `falco_rules.yaml`):
```yaml
- rule: Read sensitive file untrusted      # exact name — "…trusted after startup" is a different rule!
  priority: CRITICAL
  override:
    priority: replace
```
Rules in `/etc/falco/rules.d/*.yaml` are loaded too (falco.yaml `rules_files`). Same list/macro name there = replaces the default (e.g. `sensitive_file_names` + `/etc/passwd`).

**Q2 traps (drills)**
| Mistake | Fix |
|---|---|
| scaled down first → `Events detected: 0` in the log | task order = work order: collect logs, **then** scale |
| log saved on the worker / in `~` | path **and host** from the task (`/course/2/falco.log` on master) |
| output `%evt.time %container.id …` when task said `time,container-id,…` | copy separators exactly → `%evt.time,%container.id,%container.name,%user.name` |
| overrode "Read sensitive file **trusted after startup**" | alert said **non-trusted** → find rule name from alert text |
| Ctrl+C after ~15 s ("at least 30 s") | `timeout 35` |
| `crictl ps <id>` → help page | `crictl ps --id <id>` — but not needed, alert has pod + ns |
| `Command ' grep' not found` | non-breaking space after `\|` (Mac Option key) → retype the space |

**JSON output** (rule name in every alert): `json_output: true` in **falco.yaml** (not the rules file) → restart →
```bash
journalctl -u falco-modern-bpf -o cat -n 20 | grep '^{' | jq -r '"\(.priority) \(.rule)"'
```

**Traps**
| Symptom | Cause / fix |
|---|---|
| `LOAD_ERR_COMPILE_CONDITION ... unexpected token after 'apt'` | condition compares **fields**: `proc.name in (a, b)` (and `and` between names never matches) |
| Several alerts for one `apt-get` | fires per new process; apt-get spawns helpers |
| Extra `container_id=… k8s_ns_name=…` after my output | `append_output.suggested_output: true` in falco.yaml — harmless |
| `Error! Bad return status for module build` on install | old Falco kernel module → purge, install current with modern eBPF |

---

### 6.5 Audit logs

**Why:** record who did what through the API (e.g. who read/deleted a secret). The **policy** decides whether and how much each request is logged.

| Level | Logged | Use |
|---|---|---|
| `None` | nothing | noisy reads (get/list/watch), events |
| `Metadata` | who/what/when/result, **no body** | **Secrets** (never log their values!) |
| `Request` | + request body | |
| `RequestResponse` | + response body | full forensics |

Stages: `RequestReceived` (usually omitted) · `ResponseStarted` (long-running) · `ResponseComplete` · `Panic`.

`/etc/kubernetes/audit/policy.yaml` — **first matching rule wins** → specific rules first, catch-all (no selectors) last:
```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages: ["RequestReceived"]
rules:
- level: None
  verbs: ["get", "watch", "list"]
- level: Metadata
  resources:
  - group: ""
    resources: ["secrets", "configmaps"]
- level: RequestResponse
```
apiserver (backup first):
```yaml
    - --audit-policy-file=/etc/kubernetes/audit/policy.yaml
    - --audit-log-path=/etc/kubernetes/audit/logs/audit.log
    - --audit-log-maxbackup=5          # rotated files
    - --audit-log-maxsize=100          # MB   (--audit-log-maxage=<days> if asked)
    volumeMounts:
    - {mountPath: /etc/kubernetes/audit/policy.yaml, name: audit, readOnly: true}
    - {mountPath: /etc/kubernetes/audit/logs, name: audit-log, readOnly: false}    # must be writable
  volumes:
  - name: audit
    hostPath: {path: /etc/kubernetes/audit/policy.yaml, type: File}               # file must exist
  - name: audit-log
    hostPath: {path: /etc/kubernetes/audit/logs, type: DirectoryOrCreate}
```
```bash
k create secret generic audit-test --from-literal=pw=x
grep audit-test /etc/kubernetes/audit/logs/audit.log | tail -1 | jq '{level, verb, requestObject}'
# {"level": "Metadata", "verb": "create", "requestObject": null}   ← value not in the log ✅
```
Restart the apiserver to reload the policy: `mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/ && sleep 15 && mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/`

**Investigation — who deleted secret `db-pass`?**
```bash
grep db-pass audit.log | grep '"verb":"delete"' | jq '{who: .user.username, as: .impersonatedUser.username, time: .requestReceivedTimestamp, why: .annotations."authorization.k8s.io/reason"}'
# which secrets in ns security did SA p.auster access? (killer.sh preview) — exact match, any verb:
jq -r 'select(.user.username=="system:serviceaccount:security:p.auster" and .objectRef.resource=="secrets" and .objectRef.namespace=="security") | "\(.verb) \(.objectRef.name)"' audit.log
# exam shortcut: grep filters, jq only formats
grep p.auster audit.log | grep secrets | jq -c '{who: .user.username, verb, ns: .objectRef.namespace, name: .objectRef.name}'
```
Then change only those: `k -n security patch secret <name> -p '{"stringData":{"password":"new1"}}'`.
- `grep p.auster` also matches **`p.austerix`**, other namespaces → read `who`/`ns` or use the exact jq.
- A **`list`** on secrets = **all** secrets in that ns were exposed → change all of them.
- `user.username` = the **real** actor · `impersonatedUser.username` = identity used via `--as` (RBAC checked this one) → report both.
- Verbs: `get list watch create update patch delete` (not "deleted"). Codes: `200` OK · `201` Created · `403` denied attempt.
- Useful fields: `objectRef.{resource,namespace,name}`, `sourceIPs`, `userAgent`, `responseStatus.code`.

**Traps**
| Symptom | Cause / fix |
|---|---|
| Wrong order (catch-all first) / `resources: [" "]` | first match wins; catch-all has **no** selectors |
| apiserver never restarts; kubelet log `did not find expected '-' indicator` | YAML indentation in the manifest (only visible in `journalctl -u kubelet`) |
| `loading audit policy file: unknown group version field ... Kind=Policy` | typo / misplaced field in the policy |
| jq `{user.username}` → `syntax error, unexpected FIELD` | nested fields need a key: `{who: .user.username}` |
| jq returns `null` | field doesn't exist (e.g. `RBAC`) → reason is in `.annotations."authorization.k8s.io/reason"` |

---

## 7. Quick reference

### Key paths
| What | Path |
|---|---|
| Static pod manifests | `/etc/kubernetes/manifests/` |
| PKI | `/etc/kubernetes/pki/` · etcd: `/etc/kubernetes/pki/etcd/` |
| Kubeconfigs | `/etc/kubernetes/{admin,scheduler,controller-manager,kubelet}.conf` |
| Kubelet config / certs | `/var/lib/kubelet/config.yaml` · `/var/lib/kubelet/pki/` |
| seccomp profiles | `/var/lib/kubelet/seccomp/` (on the node) |
| AppArmor profiles | `/etc/apparmor.d/` (on the node) |
| apiserver logs | `/var/log/pods/kube-system_kube-apiserver-*/kube-apiserver/` |
| Falco | `/etc/falco/falco.yaml`, `falco_rules.local.yaml` |

### Which docs page has the YAML
| Object | kubernetes.io page |
|---|---|
| NetworkPolicy | "Network Policies" |
| Ingress TLS | "Ingress" |
| securityContext | "Configure a Security Context for a Pod or Container" |
| PSA labels | "Enforce Pod Security Standards with Namespace Labels" |
| Secrets in pods | "Secrets" / "Distribute Credentials Securely Using Secrets" |
| EncryptionConfiguration | "Encrypting Confidential Data at Rest" |
| ResourceQuota / LimitRange | "Resource Quotas" / "Limit Ranges" |
| RuntimeClass | "Runtime Class" |
| AppArmor / seccomp | "Restrict a Container's Access to Resources with AppArmor" / "...Syscalls with seccomp" |
| Audit policy | "Auditing" |
| CSR | "Certificate Signing Requests" |
| ImagePolicyWebhook | "Admission Controllers Reference" |

### Shell setup (first minute)
```bash
alias k=kubectl; source <(kubectl completion bash); complete -o default -F __start_kubectl k
export do="--dry-run=client -o yaml"      # k run x --image=nginx $do > pod.yaml
export now="--force --grace-period 0"     # k delete pod x $now
```
`~/.vimrc`: `set expandtab tabstop=2 shiftwidth=2 number`

| Keys | Effect |
|---|---|
| `Ctrl+R` | search history |
| `Ctrl+A` / `Ctrl+E` | start / end of line |
| `Alt+B` / `Alt+F` | word back / forward |
| `Ctrl+W` / `Ctrl+U` / `Ctrl+K` | delete word / to start / to end |
| `Alt+.` or `!$` | last argument of previous command |
| `hash -r` | forget cached command paths (after moving a binary) |

### Finding & editing
```bash
k get pod -A -o jsonpath='{..image}' | tr ' ' '\n' | sort -u      # all images
k get events -A --sort-by=.lastTimestamp | tail
k explain pod.spec.securityContext --recursive | less
k apply --dry-run=server -f x.yaml                                # validate against the API
python3 -c "import yaml;yaml.safe_load(open('f.yaml'))" && echo YAML-OK
tail -n +1 /path/*                                                # print many files, each with a ==> name <== header
systemctl cat kubelet                                             # unit + drop-ins (config paths)
```

### jq
```bash
jq . file.json > /dev/null && echo OK         # validate JSON
jq -r '.items[].metadata.name'                # -r raw · [] iterate
jq '.items[] | select(.metadata.namespace=="kube-system") | .metadata.name'
jq '{verb, name: .objectRef.name}'            # short form only for top-level keys; nested need "key: .a.b"
jq '.annotations."authorization.k8s.io/reason"'   # keys with dots/slashes → quotes
```
| Syntax | Meaning |
|---|---|
| `.a.b` | nested field |
| `.list[]` / `.list[0]` | each / first element |
| `select(cond)` | filter |
| `length` | count |
| `-c` | one compact line per result |

---

## 8. Troubleshooting index
Error → cause → section. All from my own labs.

| Error / symptom | Cause / fix | § |
|---|---|---|
| `syntax error near unexpected token 'newline'` / `<!DOCTYPE html>` | `github.com/.../blob/` URL → use `raw.githubusercontent.com` | 9 |
| `bash: /dev/fd/63: No such file or directory` | `sudo -i bash <(curl …)` → run `sudo -i` first | 9 |
| `FATA: Inconsistent bridge state detected` | weave leftovers after `kubeadm reset` → new EC2s | 9 |
| `Could not resolve host` under default-deny | DNS egress (53 UDP+TCP) not allowed | 1.1 |
| NetworkPolicy right, still timeout | target pod not running / Service has no endpoints | 1.1 |
| `curl: (6) Could not resolve host: <svc>` cross-namespace | use `<svc>.<ns>` | 1.1 |
| `CN=Kubernetes Ingress Controller Fake Certificate` / `local SSL certificate ... was not found` | wrong secretName/namespace or host mismatch | 1.2 |
| `curl: (35) wrong version number` | HTTPS to the HTTP port | 1.2 |
| `cannot unmarshal object ... spec.tls` | `tls:` must be a list | 1.2 |
| `certificate relies on legacy Common Name field` | add SAN | 1.2 |
| kube-bench `Assuming default version 1.18` | mount `/root/.kube` or use the Job | 1.4 |
| `could not stat client-certificate file` | path typo | 2.2 |
| `unknown flag: --name` on `create role` | name is positional | 2.1 |
| `unknown flag: --insecure-port` | removed in 1.24 | 2.4 |
| apiserver restart loop after `--anonymous-auth=false` | probes are anonymous → remove the flag | 2.4 |
| apiserver `open /etc/kubernetes/...: no such file or directory` | missing volumeMount/hostPath | 2 |
| `Could not process manifest file ... did not find expected '-' indicator` | YAML indentation (kubelet log only) | 2 / 6.5 |
| `apt-get update` → `403 ... v1.3x/deb/InRelease` | that minor doesn't exist | 2.5 |
| `kubelet version`: unknown command | `kubelet --version` | 2.5 |
| `dpkg -S /usr/bin/x`: no path found | merged-usr → `dpkg -S <name>` | 3.1 |
| `lsof: unknown protocol name` | `lsof -i :<port>` | 3.1 |
| `Stopping X.service, but it can still be activated by: X.socket` | disable the socket too | 3.1 |
| `modprobe: FATAL: Module sctp is in use` | block in `/etc/modprobe.d/` + reboot | 3.2 |
| `aa-*`: `Operation {'runbindable'} cannot have a source` / `Include file ... not found` | Python tools choke on Ubuntu's passt profile → `apparmor_parser` or move passt files | 3.3 |
| `apparmor profile not found <name>` / CreateContainerError | profile not loaded on that node | 3.3 |
| nginx `chown(...) failed (1: Operation not permitted)` with AppArmor | profile lacks `capability,` / `network,` | 3.3 |
| `pod updates may not change fields other than ...` | securityContext immutable → recreate / new name | 3.3 |
| `cannot load seccomp profile ...: no such file or directory` | file missing on node / wrong relative path | 3.4 |
| `mkdir() ... (1: Operation not permitted)` + CrashLoopBackOff | seccomp profile blocks a needed syscall (it works!) | 3.4 |
| `container has runAsNonRoot and image will run as root` | add `runAsUser` or non-root image | 4.1 |
| `sysctl: ... Read-only file system` as root | not privileged (root ≠ privileged) | 4.1 |
| `violates PodSecurity "<level>:latest"` | PSA label rejects the pod | 4.2 |
| Deployment created, 0 pods, `FailedCreate ... PodSecurity` | PSA blocks ReplicaSet pods | 4.2 |
| `secret is not of the expected length, got 8` | encryption key must be 16/24/32 bytes | 4.4 |
| `corrupt object ... no matching prefix found` / `failed to sync configmap cache` | encryption config can't decrypt stored data → identity first + old key | 4.4 |
| `no matches for kind "K8sRequiredLabels"` / `"ConstraintTemplate" in version ".../v1"` | template CRD not ready / use the served version (v1beta1) | 4.5 |
| `strict decoding error: unknown field "metadata.label"` | misspelled field | 4.5 |
| `admission webhook "validation.gatekeeper.sh" denied the request` | constraint violation (short image names too) | 4.5 / 5.4 |
| `failing open validation.gatekeeper.sh ... context deadline exceeded` at apiserver start | webhook not ready yet — harmless | 4.5 |
| `must specify requests.cpu` / `exceeded quota` | quota without LimitRange / quota reached | 4.6 |
| `cgroups V2 is not yet supported` | old runsc → install from apt | 4.7 |
| `no runtime for "runsc" is configured` | containerd config missing / not restarted | 4.7 |
| `-bash: /usr/local/bin/runsc: No such file or directory` | `hash -r` | 4.7 |
| Cilium still `Encryption: Disabled` | `encryption.enabled=true` (exact, nested) + restart ds/cilium | 4.8 |
| `tcpdump: ens5: No such device exists` | `ip route show default \| awk '{print $5}'` | 4.8 |
| conftest `'if' keyword is required before rule body` | Rego v1: `deny contains msg if {` | 5.2 |
| `couldn't init admission plugin "ImagePolicyWebhook": no config specified` | missing `--admission-control-config-file` | 5.5 |
| `Forbidden: Post "https://external-service:1234/check-image..."` | IPW backend unreachable + `defaultAllow: false` | 5.5 |
| IPW `unable to read client-cert ... no such file` | missing mount, or reading an old log | 5.5 |
| cosign `HEAD .../manifests/sha256:...: 404` | signed the multi-arch index digest → use `docker push` digest | 5.7 |
| cosign `no signatures found` / `no matching signatures` | unsigned / different key | 5.7 |
| grep says `binary file matches` | `grep -a`, or `tr '\0' '\n'` for environ | 6.2 |
| `(30: Read-only file system)` on start | readOnlyRootFilesystem without emptyDir | 6.3 |
| Falco `Error! Bad return status for module build` | old Falco → modern eBPF install | 6.4 |
| Falco `LOAD_ERR_COMPILE_CONDITION` | condition needs fields | 6.4 |
| Falco `hot restart failure`, no new alerts | old rules kept → restart + read log | 6.4 |
| `loading audit policy file: unknown group version field` | policy typo | 6.5 |
| jq `syntax error, unexpected FIELD` | nested field needs `key: .a.b` | 6.5 |

**Broken control plane — debug order:** `crictl ps -a` → `crictl logs <id>` → newest file in `/var/log/pods/kube-system_kube-apiserver-*/` → `journalctl -u kubelet` (YAML errors) → `k describe pod` events → restore the backup manifest.

---

## 9. Lab setup

2 × EC2 t3.medium, Ubuntu 24.04, same security group (all traffic inside the SG; SSH + TCP 30000-40000 from my IP).

```bash
# master
sudo -i                    # on its own line! (sudo -i bash <(…) → /dev/fd/63 error)
bash <(curl -s https://raw.githubusercontent.com/killer-sh/cks-course-environment/master/cluster-setup/latest/install_master.sh)
# worker → then run the printed kubeadm join command
sudo -i
bash <(curl -s https://raw.githubusercontent.com/killer-sh/cks-course-environment/master/cluster-setup/latest/install_worker.sh)
```
- `previous/` instead of `latest/` = older version (for upgrade practice).
- Use `raw.githubusercontent.com`, never `github.com/.../blob/`.
- The script installs Weave and **removes AppArmor**. For Cilium labs I replaced the `### CNI` block with the Cilium CLI install (`cilium install --set ipam.mode=kubernetes --set operator.replicas=1`).
- One fresh cluster per topic; rebuilding = new EC2s (`kubeadm reset` leaves weave behind). Stop instances when not studying.