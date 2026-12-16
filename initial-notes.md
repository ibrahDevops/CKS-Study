# CKS Study Guide — Certified Kubernetes Security Specialist

> Personal study notes built from the **Killer Shell CKS Full Course** (YouTube, ~11h), mapped to the official CKS domains.
> Course: https://www.youtube.com/watch?v=d9xfB5qaOfg · Lab repo: https://github.com/killer-sh/cks-course-environment
>
> Format per topic: **Concept → Key points → Commands / YAML → Exam tips**. Updated as I progress through the course.

---

## Progress Tracker

| # | Course chapter | Timestamp | CKS Domain | Status |
|---|---|---|---|---|
| 1 | Introduction & Welcome | 0:00 | — | ✅ |
| 2 | K8s Security Best Practices | ~4:00 | All | ✅ |
| 3 | Create your course K8s cluster | ~24:00 | Lab | ✅ |
| 4 | Foundation – Kubernetes Secure Architecture | ~38:00 | Cluster Setup / Hardening | ✅ |
| 5 | Foundation – Containers under the hood | ~1:00:00 | System Hardening / Microservices | ✅ |
| 6 | Cluster Reset | 1:18:18 | Lab | ✅ |
| 7 | Cluster Setup – Network Policies | 1:18:53 | Cluster Setup | ✅ |
| 8 | Cluster Setup – GUI Elements | 1:46:54 | Cluster Setup | ✅ |
| 9 | K8s Docs Version | 2:02:06 | — | ✅ |
| 10 | Cluster Setup – Secure Ingress | 2:02:48 | Cluster Setup | ✅ |
| 11 | Cluster Setup – Node Metadata Protection | 2:23:54 | Cluster Setup | ✅ |
| 12 | Cluster Setup – CIS Benchmarks | 2:34:13 | Cluster Setup | ✅ |
| 13 | Cluster Setup – Verify Platform Binaries | 2:47:47 | Cluster Setup | ✅ |
| 14 | Cluster Hardening – RBAC | 2:59:32 | Cluster Hardening | ✅ |
| 15 | Cluster Hardening – Exercise caution in using ServiceAccounts | 3:31:26 | Cluster Hardening | ✅ |
| 16 | Cluster Hardening – Restrict API Access | 3:49:06 | Cluster Hardening | ✅ |
| 17 | Cluster Hardening – Upgrade Kubernetes | 4:17:25 | Cluster Hardening | ✅ |
| 18 | Microservice Vulnerabilities – Manage Kubernetes Secrets | 4:38:59 | Microservice Vulnerabilities | ✅ |
| 19 | Microservice Vulnerabilities – Container Runtime Sandboxes | 5:26:44 | Microservice Vulnerabilities | ✅ |
| 20 | Microservice Vulnerabilities – OS Level Security Domains | 5:55:20 | Microservice Vulnerabilities | ✅ |
| 21 | Microservice Vulnerabilities – mTLS | 6:12:xx | Microservice Vulnerabilities | ✅ |
| 22 | Open Policy Agent (OPA) | 6:29:xx | Microservice Vulnerabilities | ✅ |
| 23 | Supply Chain Security – Image Footprint | 7:06:xx | Supply Chain Security | ✅ |
| 24 | Supply Chain Security – Static Analysis | 7:28:xx | Supply Chain Security | ✅ |
| 25 | Supply Chain Security – Image Vulnerability Scanning | 7:52:41 | Supply Chain Security | ✅ |
| 26 | Supply Chain Security – Secure Supply Chain | 8:09:xx | Supply Chain Security | ✅ |
| 27 | Runtime Security – Behavioral Analytics at host and container level | 8:30:xx | Monitoring, Logging & Runtime | ✅ |
| 28 | Runtime Security – Immutability of containers at runtime | 9:17:xx | Monitoring, Logging & Runtime | ✅ |
| 29 | Runtime Security – Auditing | 9:34:xx | Monitoring, Logging & Runtime | ✅ |
| 30 | System Hardening – Kernel Hardening Tools (AppArmor, seccomp) | 10:06:xx | System Hardening | ✅ |
| 31 | System Hardening – Reduce Attack Surface | 10:45:45 | System Hardening | ✅ |
| G1 | *Gap:* Pod Security Standards deep dive (8.6) | — | Microservice Vulnerabilities | 📝 written, lab ⏳ |
| G2 | *Gap:* Multi-tenancy isolation (8.7) | — | Microservice Vulnerabilities | 📝 written, lab ⏳ |
| G3 | *Gap:* Cilium pod-to-pod encryption (8.8) | — | Microservice Vulnerabilities | 📝 written, lab ⏳ |
| G4 | *Gap:* SBOM (9.5) | — | Supply Chain | 📝 written, lab ⏳ |
| G5 | *Gap:* cosign + KubeLinter (9.6) | — | Supply Chain | 📝 written, lab ⏳ |

### Hands-on lab plan (fresh cluster per major topic, easiest → hardest)
| # | Major topic | Labs | Status |
|---|---|---|---|
| 1 | Cluster Hardening (`previous/` cluster) | RBAC 1–3 ✅ (Nov 28) · ServiceAccounts 1–3 ✅ · API restrictions (anon, manual curl, NodeRestriction) ✅ · kubeadm upgrade (patch 1.37.1→1.37.3) ✅ (Nov 30) | ✅ done |
| 2 | Cluster Setup (`latest/` cluster) | NetworkPolicy 1–3 · Secure Ingress 1–2 · node metadata 1–2 · verify binaries 1–2 · kube-bench (1.1.12 + profiling ×3) — all ✅ Dec 1 | ✅ done |
| 3 | Supply Chain Security (`latest/` cluster) | footprint ✅ · kubesec ✅ · KubeLinter ✅ · conftest k8s + Dockerfile ✅ (Dec 5) · Trivy ✅ · SBOM ✅ · registries/digest ✅ · cosign ✅ (Dec 6) · OPA allow-list ✅ (Dec 7) · ImagePolicyWebhook ✅ (Dec 7) | ✅ done |
| 4 | System Hardening (`latest/` cluster) | services ✅ · ports ✅ · packages/users ✅ · kernel modules ✅ · AppArmor basics ✅ (Dec 8) · aa-genprof ✅ · AppArmor in k8s ✅ · seccomp RuntimeDefault ✅ · seccomp Localhost ✅ (Dec 9) | ✅ done |
| 5 | Monitoring, Logging & Runtime (`latest/` cluster) | strace ✅ · /proc investigation ✅ · immutability ✅ · Falco install ✅ (Dec 10) · Falco custom rule ✅ · audit policy ✅ · audit investigation ✅ (Dec 11) | ✅ done |
| 6 | Minimize Microservice Vulnerabilities (`latest/` cluster) | securityContext ✅ · PSS ✅ · Secrets ✅ · etcd encryption ✅ (Dec 14) · multi-tenancy ✅ · OPA required labels ✅ · gVisor ✅ (Dec 15) · Cilium WireGuard ✅ (Dec 16) | ✅ done |

🎓 **All chapters done.** Next: killercoda CKS scenarios → killer.sh session 1 → fix weak areas → killer.sh session 2 → exam.

---

## Table of Contents

0. [Exam Overview](#0-exam-overview)
1. [Security Best Practices (Foundations)](#1-security-best-practices-foundations)
2. [Lab Setup](#2-lab-setup)
3. [Kubernetes Secure Architecture & PKI](#3-kubernetes-secure-architecture--pki)
4. [Containers Under the Hood](#4-containers-under-the-hood)
5. [Domain 1 — Cluster Setup](#5-domain-1--cluster-setup)
   - [5.1 Network Policies](#51-network-policies)
   - [5.2 GUI Elements (Dashboard)](#52-gui-elements-kubernetes-dashboard)
   - [5.3 Secure Ingress](#53-secure-ingress)
   - [5.4 Node Metadata Protection](#54-node-metadata-protection)
   - [5.5 CIS Benchmarks (kube-bench)](#55-cis-benchmarks-kube-bench)
   - [5.6 Verify Platform Binaries](#56-verify-platform-binaries)
6. [Domain 2 — Cluster Hardening](#6-domain-2--cluster-hardening)
   - [6.1 RBAC](#61-rbac--role-based-access-control)
   - [6.2 Accounts: ServiceAccounts vs users](#62-accounts-serviceaccounts-vs-normal-users)
   - [6.3 Exercise Caution in Using ServiceAccounts](#63-exercise-caution-in-using-serviceaccounts)
   - [6.4 Restrict API Access](#64-restrict-api-access)
   - [6.5 Upgrade Kubernetes](#65-upgrade-kubernetes-update-frequently)
7. [Domain 3 — System Hardening](#7-domain-3--system-hardening)
   - [7.1 Kernel Hardening Tools (AppArmor & seccomp)](#71-kernel-hardening-tools-apparmor--seccomp)
   - [7.2 Reduce Attack Surface](#72-reduce-attack-surface-minimize-os-footprint)
8. [Domain 4 — Minimize Microservice Vulnerabilities](#8-domain-4--minimize-microservice-vulnerabilities)
   - [8.1 Manage Kubernetes Secrets](#81-manage-kubernetes-secrets)
   - [8.2 Container Runtime Sandboxes](#82-container-runtime-sandboxes)
   - [8.3 OS Level Security Domains](#83-os-level-security-domains)
   - [8.4 mTLS](#84-mtls--mutual-tls)
   - [8.5 OPA Gatekeeper](#85-open-policy-agent-opa--gatekeeper)
   - [8.6 Pod Security Standards deep dive](#86-pod-security-standards-pss--pod-security-admission--deep-dive)
   - [8.7 Isolation — Multi-Tenancy](#87-isolation-techniques--multi-tenancy)
   - [8.8 Pod-to-Pod Encryption with Cilium](#88-pod-to-pod-encryption-with-cilium-and-istio)
   - [8.x etcd Encryption at Rest — Lab Incident & Recovery](#8x-etcd-encryption-at-rest--lab-incident--recovery-from-my-lab-nov-2026)
   - [8.y Container Runtime Sandbox (gVisor) — Lab Incident](#8y-container-runtime-sandbox-gvisor--runtimeclass--lab-incident--recovery-from-my-lab-nov-2026)
   - [8.z anonymous-auth restart loop](#8z-related-incident---anonymous-authfalse--apiserver-restart-loop)
12. [Troubleshooting Index](#12-troubleshooting-index)
9. [Domain 5 — Supply Chain Security](#9-domain-5--supply-chain-security)
   - [9.1 Image Footprint](#91-image-footprint)
   - [9.2 Static Analysis (kubesec, conftest)](#92-static-analysis-of-user-workloads)
   - [9.3 Image Vulnerability Scanning (Trivy)](#93-scan-images-for-known-vulnerabilities)
   - [9.4 Secure Supply Chain](#94-secure-supply-chain)
   - [9.5 SBOM](#95-sbom--software-bill-of-materials)
   - [9.6 cosign & KubeLinter](#96-sign--verify-images-cosign--kubelinter) — incl. **cosign complete guide**
10. [Domain 6 — Monitoring, Logging & Runtime Security](#10-domain-6--monitoring-logging--runtime-security)
   - [10.1 Behavioral Analytics (strace, /proc, Falco)](#101-behavioral-analytics-at-host-and-container-level)
   - [10.2 Immutability of Containers](#102-immutability-of-containers-at-runtime)
   - [10.3 Auditing](#103-auditing)
11. [Quick Reference](#11-quick-reference)
   - [11.1 Shell & kubectl Tricks](#111-shell--kubectl-tricks)

---

## 0. Exam Overview

### Domains & weights

| Domain | Video (older curriculum) | **Current curriculum** |
|---|---|---|
| Cluster Setup | 10% | **15%** |
| Cluster Hardening | 15% | **15%** |
| System Hardening | 15% | **10%** |
| Minimize Microservice Vulnerabilities | 20% | **20%** |
| Supply Chain Security | 20% | **20%** |
| Monitoring, Logging & Runtime Security | 20% | **20%** |

> ⚠️ The video uses the older weights. Always check the current curriculum: https://github.com/cncf/curriculum

### Exam facts
- Performance-based, 2 hours, in a remote desktop (PSI) — same style as CKA.
- **Prerequisite:** an active CKA certification.
- Registration includes **2 killer.sh simulator sessions** (36h each) — save them for the final 1–2 weeks.
- Allowed docs: kubernetes.io docs plus the docs of the tools in scope (Falco, Trivy, AppArmor, etc.).

### Course approach
**Theory + Hands-on.** Every section ends with a lab on a real cluster, and every new section starts from a **fresh cluster** (reset the cluster between sections).

---

## 1. Security Best Practices (Foundations)

### 1.1 Security is complex and a process
- Security combines many different things.
- Environments change → security **cannot stay in a fixed state**.
- **Attackers have the advantage:**
  - They decide the **time**.
  - They pick **what** to attack — usually the weakest link.

### 1.2 Security Principles
| Principle | Meaning |
|---|---|
| **Defense in Depth** | Multiple independent layers of security |
| **Least Privilege** | Give only the permissions needed, nothing more |
| **Limiting the Attack Surface** | Remove/disable everything not needed |

### 1.3 Layered defence and redundancy
- **Redundancy is good… in security.** DRY ("Don't repeat yourself") applies to code, **not** to security.
- An attacker has to break through each layer in turn:

```
Attacker ──► Reduce Attack Surface ──► Redundant Security Layer ──► Least Privilege
```

### 1.4 Kubernetes Security Categories

```
┌─────────────────────────────────┐
│  Application Security    (🐳)   │
├─────────────────────────────────┤
│  Kubernetes Cluster Security (☸)│
├─────────────────────────────────┤
│  Host Operating System Sec. (🐧)│
└─────────────────────────────────┘
```

#### Host OS Security
- K8s nodes should only do **one thing: Kubernetes**.
- Reduce the attack surface:
  - Remove unnecessary applications.
  - Keep the OS up to date.
- Use runtime security tools (e.g. Falco).
- Find and identify malicious processes.
- Restrict IAM / SSH access.

#### Kubernetes Cluster Security
- Keep K8s components **running securely and up to date**: apiserver, kubelet, etcd.
- Restrict (external) access.
- Use **Authentication → Authorization**.
- Admission controllers:
  - `NodeRestriction`
  - Custom policies (OPA / Gatekeeper)
- Enable **audit logging**.
- Security benchmarking (CIS / `kube-bench`).
- **etcd:**
  - Encrypt etcd **at rest** (EncryptionConfiguration).
  - Encrypt **traffic** to etcd (TLS).
  - **Restrict access** to etcd (only the apiserver should talk to it). A compromised pod reaching etcd directly = full cluster compromise.

#### Application Security
- Use **Secrets** — no hardcoded credentials.
- RBAC.
- Container **sandboxing** (gVisor, Kata).
- Container **hardening**:
  - Reduce the attack surface (minimal images).
  - Run as a non-root user.
  - Read-only root filesystem.
- Vulnerability scanning (Trivy).
- mTLS / service meshes.

---

## 2. Lab Setup

### 2.1 Course cluster specs (2 VMs)

| | cks-master | cks-worker |
|---|---|---|
| OS | Ubuntu (video: 20.04; use a current LTS) | same |
| Disk | 50 GB | 50 GB |
| CPU | 2 | 2 |
| RAM | 4 GB | 4 GB |
| GCP machine type | e2-medium | e2-medium |
| AWS equivalent | t3.medium | t3.medium |

### 2.2 Install (run as root on each node)

```bash
# master
sudo -i; bash <(curl -s https://raw.githubusercontent.com/killer-sh/cks-course-environment/master/cluster-setup/latest/install_master.sh)

# worker (then run the printed kubeadm join command)
sudo -i; bash <(curl -s https://raw.githubusercontent.com/killer-sh/cks-course-environment/master/cluster-setup/latest/install_worker.sh)
```

> ⚠️ **Gotcha:** use `raw.githubusercontent.com`, **not** `github.com/.../blob/...`. The blob URL returns HTML, and bash fails with `syntax error near unexpected token 'newline'` / `<!DOCTYPE html>`.

### 2.3 Make the cluster reachable from outside (NodePorts)
The course opens ports **30000–40000** so NodePort services can be reached from your laptop.

```bash
# GCP (as in the video)
gcloud compute firewall-rules create nodeports --allow tcp:30000-40000

# AWS equivalent — restrict to your own IP
aws ec2 authorize-security-group-ingress --group-id <sg-id> --protocol tcp --port 30000-40000 --cidr $(curl -s https://checkip.amazonaws.com)/32
```

### 2.4 Lab hygiene
- **One fresh cluster per major topic** (decided Nov 2026). Topic 1 (Cluster Hardening) uses `cluster-setup/previous/` so the kubeadm upgrade lab has something to upgrade; all others use `latest/`.
- **Always stop your instances when you stop studying.**

#### Rebuild: easiest = new EC2s
`kubeadm reset` leaves weave behind (`/etc/cni/net.d`, `/var/lib/weave`, interfaces `weave`, `vethwe-*`, `vxlan-6784` and the OVS **`datapath`**, which `ip link delete` can't remove). Result on reinstall:
```
Waiting for weave-net to be ready...
FATA: ... Inconsistent bridge state detected. Please do 'weave reset' and try again
```
→ Terminate the EC2s and create new ones (or reboot → `kubeadm reset -f` → reinstall). Same SG: all traffic within the SG, SSH + TCP 30000-40000 from my IP.

```bash
sudo -i                                   # on its own line!
bash <(curl -s https://raw.githubusercontent.com/killer-sh/cks-course-environment/master/cluster-setup/previous/install_master.sh)
```
> ⚠️ `sudo -i bash <(curl ...)` → `bash: /dev/fd/63: No such file or directory`. The new login shell can't see the process-substitution fd. Become root first, then run the script.

---

## 3. Kubernetes Secure Architecture & PKI

### 3.1 What Kubernetes does
Takes container info and:
- Runs containers in a container engine.
- Schedules containers efficiently.
- Keeps containers alive and healthy.
- Allows container communication.
- Allows common deployment techniques.
- Handles volumes.

### 3.2 Architecture

```
                Control Plane                         Data Plane
 ┌──────────────────────────────────────┐   ┌──────────────────────────┐
 │  etcd        Scheduler               │   │ node1: kubelet, kube-proxy│
 │      ▲          │                    │◄─►│        pod[app]           │
 │      └── Apiserver ◄── kubectl       │   ├──────────────────────────┤
 │          ▲        ▲                  │◄─►│ node2: kubelet, kube-proxy│
 │ Cloud Ctrl Mgr   Controller Manager  │   │        pod[app + sidecar] │
 └──────────────────────────────────────┘   └──────────────────────────┘
```
- **Everything talks through the apiserver.** Only the apiserver talks to etcd.

### 3.3 Pod-to-pod communication
- By default, **every pod can reach every other pod**, across all nodes and namespaces. There is no isolation by default.
- The CNI provides this flat network. NetworkPolicies are what restrict it (see 5.1).

### 3.4 PKI — Certificate Authority (CA)
- The CA is the **trusted root** of all certificates inside the cluster.
- **All cluster certificates are signed by the CA.**
- Components use them to **validate each other** (mutual TLS).

```
                    CA
        ┌───────────┼───────────┐
  Apiserver cert  Kubelet cert  Scheduler cert
```

### 3.5 Who talks to whom (client vs server certs)

| Connection | Cert type | Location (kubeadm defaults) |
|---|---|---|
| CA | root | `/etc/kubernetes/pki/ca.crt` + `ca.key` |
| Apiserver (server) | srv | `/etc/kubernetes/pki/apiserver.crt` |
| etcd (server) | srv | `/etc/kubernetes/pki/etcd/server.crt` |
| Apiserver → etcd | client | `/etc/kubernetes/pki/apiserver-etcd-client.crt` |
| Apiserver → kubelet | client | `/etc/kubernetes/pki/apiserver-kubelet-client.crt` |
| Scheduler → apiserver | client | embedded in `/etc/kubernetes/scheduler.conf` |
| Controller-manager → apiserver | client | embedded in `/etc/kubernetes/controller-manager.conf` |
| Kubelet → apiserver | client | `/etc/kubernetes/kubelet.conf` → `/var/lib/kubelet/pki/kubelet-client-current.pem` |
| Kubelet (server) | srv | `/var/lib/kubelet/pki/kubelet.crt` |

### 3.6 Hands-on: find & inspect certificates

```bash
# list all control-plane certs
ls -l /etc/kubernetes/pki /etc/kubernetes/pki/etcd

# expiry overview
kubeadm certs check-expiration

# inspect a cert (subject, issuer, SANs, validity)
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -text

# decode a client cert embedded in a kubeconfig
grep client-certificate-data /etc/kubernetes/scheduler.conf | awk '{print $2}' | base64 -d | openssl x509 -noout -subject -issuer -dates

# kubelet certs on a node
ls -l /var/lib/kubelet/pki/
```

> 💡 **Exam tip:** If you're asked which cert component X uses to reach Y, check the component's static pod manifest (`/etc/kubernetes/manifests/*.yaml`) or its kubeconfig. The flags (`--etcd-certfile`, `--kubelet-client-certificate`, …) point straight to the files.

---

## 4. Containers Under the Hood

### 4.1 Containers vs VMs

| Containers | Virtual Machines |
|---|---|
| App process runs in a "kernel group" on the **shared host kernel** | App runs on its **own guest kernel + OS** |
| **Host kernel CAN access the app process** | Host kernel can **NOT** directly access the app process |
| Lightweight, weaker isolation | Heavier, stronger isolation |

> This is why **sandboxing** (gVisor, Kata) exists: it adds a kernel layer between the container and the host kernel.

### 4.2 Kernel space vs user space

```
USER SPACE     Applications (firefox, curl)  → Libraries (glibc, libxyz)
─────────────────────────── syscall interface (getpid(), reboot(), …)
KERNEL SPACE   Linux Kernel → Hardware
```
- Every container process makes **system calls directly to the host kernel**.
- So a kernel exploit from inside a container affects the whole host.
- → Restrict syscalls with **seccomp** and **AppArmor** (System Hardening domain).

### 4.3 Linux kernel isolation

| Mechanism | Purpose | Restricts |
|---|---|---|
| **Namespaces** | Restrict what processes can **see** | Other processes, users, filesystem, network |
| **cgroups** | Restrict the **resource usage** of processes | RAM, disk, CPU |

### 4.4 Linux kernel namespaces

| Namespace | What it isolates |
|---|---|
| **PID** | Isolates processes from each other. One process cannot see others. PID 10 can exist multiple times, once per namespace |
| **Mount** | Restricts access to mounts or the root filesystem |
| **Network** | Only certain network devices; own firewall, routing rules and socket ports. Can't see all traffic or contact all endpoints |
| **User** | Different set of user IDs. User 0 in one namespace can differ from user 0 in another. **Don't use the host root user (0) inside a container** |

### 4.5 Hands-on: namespace sharing

```bash
# Docker demo from the course: c2 joins c1's PID namespace → c1 sees c2's processes
docker run --name c1 -d ubuntu sh -c 'sleep 1d'
docker run --name c2 --pid=container:c1 -d ubuntu sh -c 'sleep 999d'
docker exec c1 ps aux

# Same idea in Kubernetes (containerd): shared PID namespace inside a pod
kubectl run share --image=busybox --overrides='{"spec":{"shareProcessNamespace":true}}' -- sleep 1d

# On the node: list namespaces of running processes
lsns
```

> 💡 **Security link:** `hostPID: true`, `hostNetwork: true` and `hostIPC: true` in a pod spec **break this isolation**. They're classic exam "find the insecure pod" targets.

---

## 5. Domain 1 — Cluster Setup

### 5.1 Network Policies

#### Concept
- **Firewall rules in Kubernetes.**
- Implemented by the **CNI plugin** (Calico, Cilium, Weave). Flannel does **not** enforce them.
- **Namespace-scoped.**
- Restrict **Ingress and/or Egress** for a group of pods based on rules and conditions.
- **Without any policy:** all pods can talk to all pods.

#### Policy anatomy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: example
  namespace: default
spec:
  podSelector:              # ← policy APPLIES TO these pods
    matchLabels:
      id: frontend
  policyTypes:              # ← which directions are controlled
  - Egress
  egress:
  - to:                     # rule 1
    - namespaceSelector:
        matchLabels:
          id: ns1
    ports:                  #   ns1 AND port 80
    - protocol: TCP
      port: 80
  - to:                     # rule 2  (OR)
    - podSelector:
        matchLabels:
          id: backend       #   pods id=backend in SAME namespace
```

**Reading it:**
- Applies to pods with `id=frontend` in `default`.
- It controls outgoing traffic only.
- It allows **(namespace `id=ns1` AND TCP/80) OR (pods `id=backend` in the same namespace)**.

#### Key rules
| Rule | Meaning |
|---|---|
| `policyTypes` listed but **no rules** for that type | **Deny all** in that direction |
| Multiple **list items** under `egress`/`ingress` (`- to:` / `- from:`) | **OR** |
| `to/from` + `ports` in the **same** item | **AND** |
| `namespaceSelector` + `podSelector` in the **same** `- ` element | **AND** (pods X in namespace Y) |
| Same selectors as **separate** `- ` elements | **OR** |
| Multiple policies selecting the same pod | **Union** — they're additive, never conflicting |

> `example` = `example2a` (ns1:80) + `example2b` (backend): splitting rules across two policies gives the same result as one policy with two rules.

**Egress-only deny example:**
```yaml
spec:
  podSelector:
    matchLabels:
      id: frontend
  policyTypes:
  - Egress
# no egress rules → denies ALL outgoing traffic from id=frontend in default
```

#### Hands-on 1: Default deny

```yaml
# deny all ingress + egress for every pod in the namespace,
# but allow DNS so service names still resolve
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny
  namespace: default
spec:
  podSelector: {}
  policyTypes:
  - Egress
  - Ingress
  egress:
  - ports:
    - port: 53
      protocol: TCP
    - port: 53
      protocol: UDP
```

```bash
kubectl run frontend --image=nginx
kubectl run backend --image=nginx
kubectl expose pod frontend --port 80
kubectl expose pod backend --port 80
kubectl exec frontend -- curl -m2 backend     # works before policy, times out after
```

> ⚠️ Without the DNS exception, `curl backend` fails on **name resolution**, not on the policy you're testing. That's confusing to debug.

#### Hands-on 2: Allow frontend → backend (podSelector)
Traffic needs to be allowed on **both sides**: egress from frontend **and** ingress to backend.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: frontend
  namespace: default
spec:
  podSelector:
    matchLabels:
      run: frontend
  policyTypes:
  - Egress
  egress:
  - to:
    - podSelector:
        matchLabels:
          run: backend
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend
  namespace: default
spec:
  podSelector:
    matchLabels:
      run: backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          run: frontend
```

```bash
kubectl exec frontend -- curl -m2 backend   # ✅ works
kubectl exec backend -- curl -m2 frontend   # ❌ times out (not allowed)
```

#### Hands-on 3: Allow backend → cassandra (namespaceSelector)

```bash
kubectl create ns cassandra
kubectl label ns cassandra ns=cassandra
kubectl label ns default ns=default
kubectl -n cassandra run cassandra --image=nginx
kubectl -n cassandra get pod cassandra -o wide          # note pod IP
```

```yaml
# default ns: backend egress → cassandra namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend
  namespace: default
spec:
  podSelector:
    matchLabels:
      run: backend
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          run: frontend
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          ns: cassandra
---
# cassandra ns: default deny + allow ingress from default ns
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: cassandra
  namespace: cassandra
spec:
  podSelector:
    matchLabels:
      run: cassandra
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          ns: default
```

```bash
kubectl exec backend -- curl -m2 <cassandra-pod-ip>   # ✅ works
```

> 💡 Every namespace automatically gets the label `kubernetes.io/metadata.name=<ns>`. Use it instead of adding custom labels: `namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: cassandra}}`.

#### Exercise: "more?" — restrict backend ↔ cassandra further
**Task:** extend this so traffic is restricted on an **additional pod label** and an **additional port**.

<details>
<summary>Solution</summary>

```yaml
# cassandra ns: only pods with run=backend from ns default, only on port 80
ingress:
- from:
  - namespaceSelector:          # same element → AND
      matchLabels:
        ns: default
    podSelector:
      matchLabels:
        run: backend
  ports:
  - protocol: TCP
    port: 80
```
Note: `podSelector` is **not** prefixed with `-`. That makes it the **same** element as `namespaceSelector` → AND. Putting `-` before it would make it OR and open access far wider.
</details>

#### Simple explanation: houses and doors (Topic 2 lab, Dec 1)
- Every pod = a **house** with an **exit door** (egress) and an **entry door** (ingress).
- `default-deny` = lock both doors on every house in the namespace.
- For a visit **A → B** you need **two** open doors: A's **exit** (`egress` on A, `to:` B) **and** B's **entry** (`ingress` on B, `from:` A).
- Always ask: **"Who is walking, and where to?"** Walker = egress/`to:`, destination = ingress/`from:`.
- Cross-namespace address: `curl <svc>.<namespace>` (e.g. `cassandra.cassandra`). Short names only resolve inside the same namespace → `curl: (6) Could not resolve host`.

#### My mistakes (Dec 1)
| Mistake | Lesson |
|---|---|
| Named the policy `default-deny-all`, task said `deny` | Use the exact names from the task |
| Only egress on frontend → still timeout | Default-deny on both sides → need egress on sender **and** ingress on receiver |
| Cross-ns: ingress **from** cassandra in default + egress **to** default in cassandra | Direction reversed. Sender (backend) = egress `to:` ns cassandra; receiver (cassandra) = ingress `from:` ns default |
| `curl cassandra` from default → `Could not resolve host` | Use `cassandra.cassandra` |
| Correct policies, still timeout | Pod image typo `ginx` → `ImagePullBackOff`, Service had no endpoints. **Check the target first:** `k get pod -o wide -n <ns> && k get endpoints <svc> -n <ns>` |
| Test pod "other" created without `-n other` → landed in default → curl worked | Almost every command needs `-n`; verify with `k get pod -A \| grep <name>` |

Result: backend → `cassandra.cassandra` ✅ · pod in ns `other` → timeout ✅

#### NetworkPolicy debugging checklist
```bash
kubectl get netpol -A
kubectl describe netpol <name> -n <ns>          # shows the parsed selectors — verify AND/OR
kubectl get pod --show-labels -n <ns>           # do labels actually match?
kubectl get ns --show-labels                    # for namespaceSelector
kubectl exec <pod> -- curl -m2 <target>         # timeout = blocked by policy; refused = no listener
```

#### Section summary
- NetworkPolicy
- Egress & Ingress
- Default deny
- Whitelist allow
- Selectors (pod / namespace, AND vs OR)

---

### 5.2 GUI Elements (Kubernetes Dashboard)

#### Concept
**Control access to GUI elements:**
- GUI elements and the Dashboard
- Methods of accessing them from outside
- Restricting access to them

**Rules:**
- Only expose services externally **if needed**.
- Cluster-internal services and dashboards can also be reached with `kubectl port-forward`, so they don't need to be exposed at all.

#### Real-world lesson: Tesla hack (2018)
- The Kubernetes Dashboard **had too many privileges** on the cluster (no RBAC, or roles that were too broad).
- The Dashboard **was exposed to the internet**, which isn't the default.
- Attackers used it to run crypto miners inside Tesla's cluster.

#### Access methods

| Method | How it works | Notes |
|---|---|---|
| `kubectl proxy` | Creates a proxy between localhost and the **API server**. Uses the connection configured in the kubeconfig. | Lets you reach the API locally over plain **HTTP without authentication**. URL: `http://localhost:8001/api/v1/...` |
| `kubectl port-forward` | Forwards connections from a **localhost port to a pod port** (tunnelled through the API server over HTTPS) | More generic than `kubectl proxy`, and works for **any TCP traffic**, not just HTTP |
| Ingress | `https://my-cluster/dashboard` → Nginx Ingress → Dashboard pod | Needs proper authentication in front of it |
| NodePort / LoadBalancer | Directly exposed | ❌ Avoid for dashboards |

```bash
kubectl proxy                                                           # then:
# http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/
kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard 8443:443   # then https://localhost:8443
```

#### Install (2026 note)
> ⚠️ The Dashboard project is **archived** (moved to `kubernetes-retired`, Jan 2026). Its successor is **Headlamp**. For the course, use v2.7.0, which has the same args the video uses:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes-retired/dashboard/v2.7.0/aio/deploy/recommended.yaml
```
- The old Helm repo URL `https://kubernetes.github.io/dashboard/` returns **404**. The chart now lives at `https://kubernetes-retired.github.io/dashboard/`.
- Headlamp: `helm repo add headlamp https://kubernetes-sigs.github.io/headlamp/ && helm install headlamp headlamp/headlamp -n kube-system`

#### Hands-on 1: Make the Dashboard available externally over HTTP (⚠️ don't do this at home!)
Always back up first:
```bash
kubectl -n kubernetes-dashboard get deploy kubernetes-dashboard -o yaml > dashboard-backup.yaml
kubectl -n kubernetes-dashboard edit deploy kubernetes-dashboard
```
```yaml
        args:
        # - --auto-generate-certificates     # removed → no TLS
        - --namespace=kubernetes-dashboard
        - --insecure-port=9090
        - --enable-insecure-login             # v2.7.0: needed for login over HTTP
        livenessProbe:
          httpGet:
            scheme: HTTP                      # was HTTPS
            path: /
            port: 9090                        # was 8443
```
```bash
kubectl -n kubernetes-dashboard edit svc kubernetes-dashboard     # type: NodePort, port/targetPort 9090
kubectl -n kubernetes-dashboard get svc                          # → 9090:3xxxx/TCP
```
Open `http://<node-PUBLIC-ip>:<nodeport>`. A private IP only works from inside the VPC, and the security group has to allow the NodePort range.

Restore the secure setup: `kubectl replace --force -f dashboard-backup.yaml`

#### Hands-on 2: Dashboard + RBAC
**Task:** give the Dashboard ServiceAccount more permissions, and check out other Dashboard arguments.

```bash
kubectl -n kubernetes-dashboard get sa
kubectl get clusterroles | grep view                 # view = read-only built-in role

# namespace-scoped read access (RoleBinding → only kubernetes-dashboard ns)
kubectl -n kubernetes-dashboard create rolebinding insecure --serviceaccount kubernetes-dashboard:kubernetes-dashboard --clusterrole view

# cluster-wide read access (ClusterRoleBinding → all namespaces)
kubectl create clusterrolebinding insecure --serviceaccount kubernetes-dashboard:kubernetes-dashboard --clusterrole view
```
> 💡 **RoleBinding + ClusterRole** = the ClusterRole's permissions, but **only in that namespace**. **ClusterRoleBinding** = cluster-wide. Never bind the Dashboard SA to `cluster-admin`.

Token for login (with a separate viewer SA):
```bash
kubectl -n kubernetes-dashboard create sa viewer && kubectl create clusterrolebinding viewer --clusterrole=view --serviceaccount=kubernetes-dashboard:viewer && kubectl -n kubernetes-dashboard create token viewer
```

#### Interesting Dashboard security arguments
| Arg | Risk |
|---|---|
| `--authentication-mode=basic` | Basic auth. Weak, and removed in newer versions |
| `--enable-skip-login=true` | ❌ Shows a "Skip" button. Anyone can log in as the Dashboard SA |
| `--enable-insecure-login` | Allows login over HTTP |
| `--insecure-port=9090` | Serves plain HTTP |
| `--auto-generate-certificates` | ✅ Serves HTTPS with a self-signed cert |

Full list: https://github.com/kubernetes-retired/dashboard/blob/master/docs/common/dashboard-arguments.md

#### Section summary
- Only expose externally if needed and if protected
- Restrict using RBAC
- Enforce authentication
- Change (harden) arguments

---

### 5.3 Secure Ingress

#### Concept
**Ingress objects with security control:**
- What is Ingress
- Setting up an Ingress with Services
- Securing an Ingress with TLS

#### What is Ingress
Service types build on each other: **LoadBalancer creates → NodePort, which creates → ClusterIP, which points to → the pod.**

An **Ingress controller** (e.g. ingress-nginx) is just a pod exposed through a NodePort/LoadBalancer service. It reads `Ingress` resources and routes HTTP(S) by host/path to ClusterIP services.

```
Request ──(HTTPS)──► NodePort ──► Nginx Ingress ──/service1──► ClusterIP ──► pod1
                                               └─/service2──► ClusterIP ──► pod2
```

> ⚠️ Before this lab, **delete all NetworkPolicies from previous sessions**: `kubectl delete netpol --all -A`
>
> ⚠️ **2026 note:** the community **ingress-nginx was retired in March 2026** (no more patches). It's fine for labs, but Gateway API is the successor. Options for exposing services: ClusterIP → NodePort → LoadBalancer → Ingress → Gateway API.

#### Hands-on 1: Set up an example Ingress
```bash
# install ingress-nginx (bare metal = NodePort)
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.15.1/deploy/static/provider/baremetal/deploy.yaml
kubectl -n ingress-nginx get svc     # note HTTP and HTTPS NodePorts, e.g. 80:32310, 443:30764

kubectl run pod1 --image=nginx && kubectl expose pod pod1 --port 80 --name service1
kubectl run pod2 --image=httpd && kubectl expose pod pod2 --port 80 --name service2
```
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: secure-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /service1
        pathType: Prefix
        backend:
          service:
            name: service1
            port:
              number: 80
      - path: /service2
        pathType: Prefix
        backend:
          service:
            name: service2
            port:
              number: 80
```
```bash
curl http://<node-ip>:<http-nodeport>/service1    # nginx page
curl http://<node-ip>:<http-nodeport>/service2    # "It works!" (httpd)
```

#### Hands-on 2: Secure the Ingress with TLS
Without a TLS secret, the controller serves its default **"Kubernetes Ingress Controller Fake Certificate"** (`O=Acme Co`).

```bash
# 1. create a self-signed cert (CN must match the host)
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes -subj "/CN=secure-ingress.com"
# 2. store it in a TLS secret
kubectl create secret tls secure-ingress --cert=cert.pem --key=key.pem
```
```yaml
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - secure-ingress.com
    secretName: secure-ingress
  rules:
  - host: secure-ingress.com        # host is required to match the TLS entry
    http:
      paths: ...                    # same as above
```
```bash
# 3. test (HTTPS NodePort; --resolve fakes DNS)
curl -kv https://secure-ingress.com:<https-nodeport>/service2 --resolve secure-ingress.com:<https-nodeport>:<node-ip>
```
Check `subject:` in the output:
- `CN=secure-ingress.com` → ✅ your cert is being served.
- `CN=Kubernetes Ingress Controller Fake Certificate` → ❌ secret name/namespace wrong, or the host doesn't match.

#### Gotchas (from my lab)
- `--resolve` only applies if **host AND port match exactly**. A typo like `secure.ingress.com` vs `secure-ingress.com` → `curl: (6) Could not resolve host`.
- Use the **HTTPS NodePort** (443:xxxxx), not the HTTP one.
- Once `tls:` is set, HTTP requests for that host get a **308 redirect** to HTTPS.
- `-k` is needed because the cert is self-signed. To verify properly, use `--cacert cert.pem` instead.
- A 404 with the fake cert = request didn't match any rule (wrong host header).

---

#### My lab (Dec 1) — mistakes & lessons
| Symptom | Cause | Fix |
|---|---|---|
| `curl http://<ip>:<http-nodeport>` → controller 404 | Called `/`; no rule for root | Call `/service1`, `/service2` |
| Paths routed but backend 404 | Backend gets `/service1` | `nginx.ingress.kubernetes.io/rewrite-target: /` |
| `cannot unmarshal object into ... spec.tls of type []v1.IngressTLS` | `tls:` written as object | It's a **list**: `tls:` → `- hosts: [...]` + `secretName:` |
| `curl: (35) ... wrong version number` | HTTPS sent to the **HTTP** NodePort | Use the 443:xxxxx port |
| `(60) self-signed certificate` | Expected for own CA | `-k` or `--cacert secure-ingress.crt` |
| HTTPS by IP → 404 + fake cert | Host rule only matches `secure-ingress.com` | `--resolve secure-ingress.com:<port>:<ip>` |
| Fake cert even with correct host | Ingress `secretName: testsecret-tls` (copied from docs) → `local SSL certificate default/testsecret-tls was not found. Using default certificate` | Set `secretName: secure-ingress` |
| Log warning `certificate relies on legacy Common Name field, use SANs instead` | Cert has only CN | Still accepted (fallback, deprecated). Always add SAN: `-addext "subjectAltName=DNS:secure-ingress.com"` |
| openssl: `Unknown option ... subj/CN`, `-key=file` | Missing space / `=` | `-subj "/CN=..."`, `-key file` |
| A file named `-subject` appeared | `-out -subject` wrote a file | `rm ./-subject` |

**Debug the fake cert in one line:** `k -n ingress-nginx logs deploy/ingress-nginx-controller | grep -i certificate | tail`

Self-signed cert (no CSR needed):
```bash
openssl genrsa -out secure-ingress.key 2048
openssl req -x509 -new -noenc -key secure-ingress.key -subj "/CN=secure-ingress.com" -addext "subjectAltName=DNS:secure-ingress.com" -days 365 -out secure-ingress.crt
k create secret tls secure-ingress --cert=secure-ingress.crt --key=secure-ingress.key
```
Result: `subject: CN=secure-ingress.com` ✅ · `/service2` → It works! ✅

**Two kinds of 404:** controller default backend = no rule matched (host/path) · backend app 404 = rule matched, app lacks the path (→ rewrite-target).

### 5.4 Node Metadata Protection

#### Concept
**Protect node metadata and endpoints:**
- Cloud platform node metadata
- Accessing sensitive node metadata
- Restricting access with NetworkPolicies

#### Cloud platform node metadata
- The metadata service API is **reachable from VMs by default** at `169.254.169.254`.
- It can contain **cloud credentials** for VMs/nodes (IAM role creds).
- It can contain **provisioning data** like kubelet credentials (bootstrap data).
- Pods on the node can reach it too, so a compromised pod can steal node or cloud credentials.

Goal: only specific pods may reach the metadata service, and all others are blocked.

#### Hands-on 1: Access from the instance and from a pod (AWS, IMDSv2)
```bash
# on the node
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/   # 🔥 IAM creds

# from a pod
kubectl run test --image=curlimages/curl -it --rm --restart=Never -- sh -c 'T=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60"); curl -s -H "X-aws-ec2-metadata-token: $T" http://169.254.169.254/latest/meta-data/'
```
| Cloud | Endpoint / header |
|---|---|
| AWS | `http://169.254.169.254/latest/meta-data/` (IMDSv2 needs a token via PUT) |
| GCP | `http://metadata.google.internal/computeMetadata/v1/` + `Metadata-Flavor: Google` |
| Azure | `http://169.254.169.254/metadata/instance?api-version=2021-02-01` + `Metadata: true` |

> 💡 On AWS, IMDSv2 with **hop limit 1** already blocks pods (the token reply can't make the extra network hop into the pod). Harden it with:
> `aws ec2 modify-instance-metadata-options --instance-id <id> --http-tokens required --http-put-response-hop-limit 1`

#### Hands-on 2: Deny all pods access to the metadata endpoint
```yaml
# all pods in namespace cannot access metadata endpoint
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: cloud-metadata-deny
  namespace: default
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except:
        - 169.254.169.254/32
```

#### Hands-on 3: Only allow pods with a certain label
```yaml
# only pods with label are allowed to access metadata endpoint
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: cloud-metadata-allow
  namespace: default
spec:
  podSelector:
    matchLabels:
      role: metadata-accessor
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 169.254.169.254/32
```
```bash
kubectl label pod <pod> role=metadata-accessor      # this pod can reach metadata again
```
> 💡 Policies are **additive**. A labelled pod matches both policies, and the union of the egress rules = `0.0.0.0/0 except metadata` **+** `metadata` = everything. Unlabelled pods only get the deny policy.
>
> ⚠️ NetworkPolicies are namespaced, so you need the deny policy in **every** namespace.

#### Section summary
- Cloud metadata servers
- Access from the instance
- Access from a pod
- Restrict access using NetworkPolicy

---

#### My lab (Dec 1)
- Pod (no label, no policy) → **got an IMDSv2 token and the full metadata list** (`identity-credentials/`, `iam`, `public-ipv4` …) → my EC2s allow hop limit ≥ 2 → real risk.
- After `cloud-metadata-deny` → `token: []` ✅ · normal egress `https://kubernetes.io` → `200` ✅
- After `cloud-metadata-allow` (`role=metadata-accessor`) → labelled pod gets metadata again ✅ (policies are **additive**: deny-policy's "all except metadata" + allow-policy's "metadata" = everything)
- Node test printed nothing → `$TOKEN` empty in that shell (`echo "[$TOKEN]"`); the `-s` flag hides errors.

Test one-liner (unlabelled pod):
```bash
k run meta --image=curlimages/curl --restart=Never -it --rm -- sh -c 'T=$(curl -s -m3 -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60"); echo "token: [$T]"; curl -s -m3 -H "X-aws-ec2-metadata-token: $T" http://169.254.169.254/latest/meta-data/'
```

---

### 5.5 CIS Benchmarks (kube-bench)

#### Concept
**Use the CIS benchmark to review security configuration:**
- Overview
- CIS Benchmarks in action
- kube-bench

#### CIS — Center for Internet Security
- Best practices for the **secure configuration** of a target system.
- Covers more than 14 technology groups.
- Developed through a consensus-based process by cybersecurity professionals and subject matter experts.

```
CIS Benchmarks (default K8s security rules)
        ├──► Use and apply
        └──► Customize (cloud providers: AWS/EKS, GCP/GKE, AKS) ──► Use and apply
```
- Video uses `CIS_Kubernetes_Benchmark_v1.6.0.pdf`. Rule numbers **change between versions**, so always read the rule text, not just the number.
- Download: https://www.cisecurity.org/benchmark/kubernetes (free with registration)

#### kube-bench
An open-source tool by Aqua Security that checks a cluster against the CIS benchmark.

```bash
# option A: run as a Job (no docker needed on containerd nodes)
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job-master.yaml
kubectl logs job/kube-bench

# option B: binary on the node
kube-bench run --targets master          # control plane
kube-bench run --targets node            # worker
kube-bench run --targets master --check 1.1.12     # single check
```
Output: `[PASS]` / `[FAIL]` / `[WARN]` / `[INFO]` per check. Each FAIL comes with a **Remediation** text at the bottom that tells you exactly what to change.

#### Hands-on: Fix rule 1.1.12 on the master node
**1.1.12 — Ensure that the etcd data directory ownership is set to `etcd:etcd`**
```bash
kube-bench run --targets master --check 1.1.12      # [FAIL]
ps -ef | grep etcd | grep data-dir                  # find data dir → /var/lib/etcd
stat -c %U:%G /var/lib/etcd                         # root:root
useradd etcd                                        # user may not exist
chown etcd:etcd /var/lib/etcd
kube-bench run --targets master --check 1.1.12      # [PASS]
```

#### Typical CIS fixes (exam favourites)
| Check | Fix |
|---|---|
| apiserver `--profiling` | `--profiling=false` in `/etc/kubernetes/manifests/kube-apiserver.yaml` |
| apiserver `--anonymous-auth` | `--anonymous-auth=false` |
| apiserver `--authorization-mode` | Must include `Node,RBAC`, never `AlwaysAllow` |
| apiserver audit logging | `--audit-log-path`, `--audit-log-maxage`, etc. |
| controller-manager / scheduler `--profiling` | `--profiling=false` |
| `--bind-address` | `127.0.0.1` for scheduler/controller-manager |
| kubelet `anonymous.enabled` | `false` in `/var/lib/kubelet/config.yaml` → `systemctl restart kubelet` |
| kubelet `authorization.mode` | `Webhook` |
| File permissions/ownership | `chmod 600` / `chown root:root` on manifests and kubeconfigs |

> 💡 **Exam tip:** back up the manifest before editing (`cp /etc/kubernetes/manifests/kube-apiserver.yaml ~/`), then `watch crictl ps` until the apiserver comes back. Re-run the single `--check` to confirm.

#### My lab (Dec 1)
```bash
# run (Docker on the master) — mount the kubeconfig so the k8s version is auto-detected
docker run --pid=host -v /etc:/etc:ro -v /var:/var:ro -v /root/.kube:/root/.kube:ro -t aquasec/kube-bench:latest run --targets=master
# alternative without docker: Job
k apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job-master.yaml && k logs job/kube-bench
```
> ⚠️ Without the kubeconfig mount: `Warning: Kubernetes version was not auto-detected ... Assuming default version 1.18` → old benchmark, check numbers may differ from the real cluster version.

**FAILs found:** 1.2.6 kubelet-certificate-authority · 1.2.18 / 1.3.2 / 1.4.1 profiling · 1.2.19–22 audit-log flags.

| FAIL | Fix | Done |
|---|---|---|
| 1.1.12 etcd dir ownership | `useradd etcd && chown etcd:etcd /var/lib/etcd` (only the dir itself is checked; etcd runs as root so it keeps working) | ✅ PASS |
| 1.2.18 apiserver profiling | `--profiling=false` | ✅ PASS |
| 1.3.2 controller-manager profiling | `--profiling=false` | ✅ PASS |
| 1.4.1 scheduler profiling | `--profiling=false` | ✅ PASS |
| 1.2.19–22 audit logs | `--audit-policy-file`, `--audit-log-path`, `--audit-log-maxage=30`, `--audit-log-maxbackup=10`, `--audit-log-maxsize=100` + volumes | ⏭ Topic 5 (10.3) |
| 1.2.6 kubelet-certificate-authority | Needs kubelet serving certs signed by cluster CA — otherwise breaks logs/exec | ❌ skipped on purpose |

Add a flag to all three components safely:
```bash
mkdir -p ~/bak && cp /etc/kubernetes/manifests/*.yaml ~/bak/
sed -i 's/- kube-apiserver$/- kube-apiserver\n    - --profiling=false/' /etc/kubernetes/manifests/kube-apiserver.yaml
sed -i 's/- kube-controller-manager$/- kube-controller-manager\n    - --profiling=false/' /etc/kubernetes/manifests/kube-controller-manager.yaml
sed -i 's/- kube-scheduler$/- kube-scheduler\n    - --profiling=false/' /etc/kubernetes/manifests/kube-scheduler.yaml
grep -n profiling /etc/kubernetes/manifests/*.yaml && watch crictl ps    # new containers, ATTEMPT 0, no loop
```
**Why profiling=false:** disables Go `/debug/pprof` endpoints that leak internal performance/debug info.

#### Section summary
- What CIS Benchmarks are
- How to use kube-bench
- How to apply and check fixes manually

---

### 5.6 Verify Platform Binaries

#### Concept
- Hashes
- Download and verify binaries
- Verify binaries from a container

#### Theory: hashes
`File ──(ONE WAY)──► Hash (fingerprint)`. Algorithms: SHA, MD5, …
- The same file always gives the same hash. Change a single bit and you get a completely different hash.
- You can't get back from the hash to the file.
- Use it to prove a downloaded or running binary is **untampered** (supply-chain protection).

#### Hands-on 1: Download and verify a Kubernetes release from GitHub
```bash
# match your cluster version
kubectl version
curl -LO https://dl.k8s.io/v1.xx.x/kubernetes-server-linux-amd64.tar.gz
sha512sum kubernetes-server-linux-amd64.tar.gz
# compare with the sha512 listed in the release CHANGELOG on GitHub (kubernetes/kubernetes/CHANGELOG)
```
Single binary with the official checksum file:
```bash
curl -LO https://dl.k8s.io/release/v1.xx.x/bin/linux/amd64/kubectl && curl -LO https://dl.k8s.io/release/v1.xx.x/bin/linux/amd64/kubectl.sha512
echo "$(cat kubectl.sha512)  kubectl" | sha512sum --check      # → kubectl: OK
```

#### Hands-on 2: Verify the binary running inside a container (kube-apiserver)
The apiserver image is **distroless**: there's no `sh` or `bash`, so `kubectl exec` fails (`executable file not found in $PATH`). Go through the **host's `/proc`** instead.

```bash
tar xzf kubernetes-server-linux-amd64.tar.gz
kubernetes/server/bin/kube-apiserver --version                     # must match running version
kubectl -n kube-system get pod kube-apiserver-<node> -o yaml | grep image
sha512sum kubernetes/server/bin/kube-apiserver > compare

# find the running process and its container filesystem
ps aux | grep kube-apiserver                                       # → PID e.g. 1843
find /proc/1843/root/ | grep kube-api                              # → /proc/1843/root/usr/local/bin/kube-apiserver
sha512sum /proc/1843/root/usr/local/bin/kube-apiserver >> compare

# compare: strip filenames, then uniq → 1 line = identical, 2 lines = tampered
cut -d' ' -f1 compare | uniq
```
> 💡 `/proc/<PID>/root/` = the root filesystem **as the process sees it**, so you can reach inside any container from the host. You'll use this trick again in runtime security.

#### Step-by-step (my lab, Dec 1) — verify kubectl + the RUNNING kube-apiserver
```bash
# 1. exact version (client + server)
kubectl version                                   # v1.37.1

# 2. download binary + official checksum (any version works via dl.k8s.io, even if the website only shows the latest)
curl -LO https://dl.k8s.io/release/v1.37.1/bin/linux/amd64/kubectl && curl -LO https://dl.k8s.io/release/v1.37.1/bin/linux/amd64/kubectl.sha512
file kubectl                                      # must say "ELF 64-bit ... executable" (not HTML = wrong URL)

# 3. verify download (TWO spaces between hash and filename)
echo "$(cat kubectl.sha512)  kubectl" | sha512sum --check     # kubectl: OK

# 4. compare with installed binary
sha512sum kubectl $(which kubectl)                # identical hashes ✅

# 5. same for kube-apiserver (binary only, no need for the 350MB tarball)
curl -LO https://dl.k8s.io/release/v1.37.1/bin/linux/amd64/kube-apiserver && curl -LO https://dl.k8s.io/release/v1.37.1/bin/linux/amd64/kube-apiserver.sha512
echo "$(cat kube-apiserver.sha512)  kube-apiserver" | sha512sum --check

# 6. find the RUNNING apiserver process (image is distroless → no kubectl exec)
pgrep kube-apiserver                              # → PID, e.g. 9559

# 7. look into the container's filesystem through the host's /proc
ls /proc/9559/root/                               # = container's /
ls -l /proc/9559/exe                              # → the running binary
find /proc/9559/root/ -name kube-apiserver 2>/dev/null   # → /proc/9559/root/usr/local/bin/kube-apiserver

# 8. compare
sha512sum kube-apiserver /proc/9559/root/usr/local/bin/kube-apiserver   # identical ✅
```
**sha512sum: "show" vs "check" (explained)**
- `kubectl` = the downloaded program · `kubectl.sha512` = the **official** fingerprint only (no filename inside).
- `sha512sum kubectl` → only **calculates and prints** the hash (`<hash>  kubectl`). It doesn't know the expected value → **you** compare by eye with `cat kubectl.sha512`.
- `sha512sum --check` → reads lines `<expected-hash>  <filename>` (**two spaces**), calculates the real hash and says **OK / FAILED**. Since the `.sha512` file has no filename, build the line yourself:
```bash
echo "$(cat kubectl.sha512)  kubectl" | sha512sum --check     # kubectl: OK
```
Inside-out: `cat` prints the hash → `"$(...)  kubectl"` adds 2 spaces + filename → `echo |` pipes it → `--check` compares.

| Command | Does |
|---|---|
| `sha512sum kubectl; cat kubectl.sha512` | Show both, compare by eye |
| `echo "$(cat kubectl.sha512)  kubectl" \| sha512sum --check` | Compares for you → OK / FAILED (safer than reading 128 chars) |

**/proc/<PID>/ cheat sheet**
| Path | Shows |
|---|---|
| `root/` | Process/container filesystem |
| `exe` | Running binary |
| `cmdline` | Full command + flags |
| `environ` | Env vars (`tr '\0' '\n'`) |
| `fd/` | Open files/sockets |
| `status` | User, capabilities (`CapEff`), `Seccomp`, `NoNewPrivs` |

> Same method works for any control-plane component: `pgrep kube-scheduler`, `pgrep etcd`, `pgrep kubelet` (kubelet runs on the host → just `sha512sum $(which kubelet)`).

#### Section summary
- Hashes of files
- Verify downloads using `sha512sum`
- Verify binaries on the server or in a container

🎉 **Domain 1 (Cluster Setup) complete.**

---

## 6. Domain 2 — Cluster Hardening

### 6.1 RBAC — Role Based Access Control

#### Concept
- Introduction to RBAC
- Create scenarios
- Certificates and "Users"

> "Role-based access control (RBAC) is a method of regulating access to computer or network resources based on the roles of individual users within your organization."

- Restricts access to Kubernetes resources when they're accessed by **Users or ServiceAccounts**.
- Works with **Roles and Bindings**.
- Specify what is **ALLOWED**; everything else is DENIED ("whitelisting").
- **Permissions are additive.** There are no "deny" rules.

```
--authorization-mode   Default: [AlwaysAllow]
Options: AlwaysAllow, AlwaysDeny, ABAC, Webhook, RBAC, Node
kubeadm default: --authorization-mode=Node,RBAC
```

#### Namespaced vs cluster resources
```bash
kubectl api-resources --namespaced=true     # pods, secrets, deployments, roles …
kubectl api-resources --namespaced=false    # nodes, PVs, namespaces, clusterroles …
```

#### Where permissions are available vs applied

| | Where **available**? (set of permissions) | | Where **applied**? (who gets them) |
|---|---|---|---|
| **Role** | in one namespace | **RoleBinding** | applied in one namespace |
| **ClusterRole** | in all namespaces + non-namespaced | **ClusterRoleBinding** | applied in all namespaces + non-namespaced |

- Role/ClusterRole = a set of permissions ("can edit pods", "can read secrets").
- Binding = **who** gets that set ("bind a Role/ClusterRole to something").

**Valid combinations:**
| Combo | Result |
|---|---|
| Role + RoleBinding | ✅ Permissions in one namespace |
| ClusterRole + ClusterRoleBinding | ✅ Permissions in all namespaces + non-namespaced |
| **ClusterRole + RoleBinding** | ✅ Reuse one ClusterRole, applied **only** in the RoleBinding's namespace. The user has the same permissions in multiple namespaces (one RoleBinding per namespace) |
| Role + ClusterRoleBinding | ❌ Not possible |

#### Permissions are additive
```
ClusterRole+ClusterRoleBinding ("get" & "delete" secrets)
  + Role+RoleBinding ("get" secrets)
  = "get" & "delete" secrets
```
> ⚠️ Be careful with ClusterRoles/ClusterRoleBindings. You can't take away in a namespace what a ClusterRoleBinding grants cluster-wide.

#### Hands-on 1: Role + RoleBinding (jane)
**Task:** create namespaces `red` and `blue`. User jane can only **get** secrets in `red`, and only **get + list** secrets in `blue`. Test with `auth can-i`.

```bash
k create ns red && k create ns blue
k -n red  create role secret-manager --verb=get --resource=secrets
k -n red  create rolebinding secret-manager --role=secret-manager --user=jane
k -n blue create role secret-manager --verb=get --verb=list --resource=secrets
k -n blue create rolebinding secret-manager --role=secret-manager --user=jane

# test (as admin, impersonating jane)
k -n red  auth can-i get secrets  --as jane        # yes
k -n red  auth can-i list secrets --as jane        # no
k -n blue auth can-i list secrets --as jane        # yes
k -n blue auth can-i delete secrets --as jane      # no
k -n default auth can-i get secrets --as jane      # no
k -n red auth can-i --list --as jane               # everything jane can do in red
```

#### Hands-on 2: ClusterRole + (Cluster)RoleBinding (jane & jim)
**Task:** create a ClusterRole `deploy-deleter` that allows deleting deployments. User jane can delete deployments in **all** namespaces. User jim can delete deployments **only in `red`**.

```bash
k create clusterrole deploy-deleter --verb=delete --resource=deployment
k create clusterrolebinding deploy-deleter --clusterrole=deploy-deleter --user=jane
k -n red create rolebinding deploy-deleter --clusterrole=deploy-deleter --user=jim

k auth can-i delete deploy --as jane -A             # yes
k -n red     auth can-i delete deploy --as jim      # yes
k -n default auth can-i delete deploy --as jim      # no
```

---

### 6.2 Accounts: ServiceAccounts vs "normal users"

| ServiceAccount | "normal user" |
|---|---|
| There **is** a ServiceAccount resource | There is **no** k8s User resource |
| Managed by the k8s API | Assumed to be managed by a **cluster-independent service** (AWS IAM, GCP, LDAP/OIDC) |
| Namespaced, has a token | A user is **someone with a cert and key** |

#### Users and certificates
A client cert is what makes someone a user:
- The **certificate must be signed by the cluster's CA**.
- The **username comes from the Common Name**: `/CN=jane`. Groups come from Organization: `/O=dev`.

#### CSR — CertificateSigningRequest flow
```
openssl → CSR ──(CertificateSigningRequest)──► API ◄── CA signs
                                                │
                     CRT ◄─(CertificateSigningRequest .status.certificate)
```
`create KEY → create CSR → API (approve) → download CRT from API → use CRT+KEY`

#### Hands-on 3: Create a certificate + key and authenticate as user jane
```bash
# 1. key + CSR (CN = username)
openssl genrsa -out jane.key 2048
openssl req -new -key jane.key -out jane.csr          # interactive: only fill "Common Name" = jane
# non-interactive alternative:
openssl req -new -key jane.key -out jane.csr -subj "/CN=jane"

# 2. send CSR to the API (template from k8s docs: "CertificateSigningRequest")
cat jane.csr | base64 -w 0                             # paste into spec.request
```
```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: jane
spec:
  request: <base64 of jane.csr, single line>
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400            # optional, 1 day
  usages:
  - client auth
```
```bash
k apply -f csr.yaml
k get csr                                             # CONDITION: Pending
k certificate approve jane                            # → Approved,Issued

# 3. download the signed cert
k get csr jane -o jsonpath='{.status.certificate}' | base64 -d > jane.crt

# 4. add to kubeconfig
k config set-credentials jane --client-key=jane.key --client-certificate=jane.crt
#   → kubeconfig stores PATHS: client-certificate: /root/jane.crt
k config set-credentials jane --client-key=jane.key --client-certificate=jane.crt --embed-certs
#   → kubeconfig stores DATA: client-certificate-data: REDACTED (portable)
k config set-context jane --user=jane --cluster=kubernetes
k config get-contexts
k config use-context jane
k get ns                                              # Forbidden → authenticated, but no RBAC
k get secrets -n red                                  # works (from Hands-on 1)
k config use-context kubernetes-admin@kubernetes      # switch back!
```
> `k config view` shows certs as `REDACTED`/`DATA+OMITTED`. Use `k config view --raw` to see the actual base64 data.

**Exercise:** now do the same for user **jim**.

#### Leak + invalidation
- ⚠️ **There is no way to invalidate a certificate.**
- If a certificate has been leaked:
  - Remove all access via RBAC.
  - The username can't be safely used again until the cert expires.
  - Or create a new CA and re-issue **all** certs.
- → Use short `expirationSeconds` for user certs.

#### Gotchas (from my lab)
- `--client-certificate=jane-crt` → `could not stat client-certificate file`. It's a **typo** (`jane.crt`). Always `ls` first.
- The `openssl req` warning `Can't load /root/.rnd into RNG` is harmless.
- `spec.request` must be **one line** of base64 (`base64 -w 0`).
- `k config set-context jane` only **edits** the context; it does **not** switch. `k get ns` still worked because I was still admin. Switch with `k config use-context jane`; check with `k config current-context`.
- jane has only `get` on secrets in `red` → `k -n red get secrets` (= list) is Forbidden, `k -n red get secret s1` works. In `blue` (get+list) listing works.
- Run a command as another context without switching: `k get pod --context kubernetes-admin@kubernetes`.
- `kubectl create role` has no `--name` flag: the name is positional (`k create role red --verb=get --resource=secrets -n red`).

#### Section summary
- Roles / ClusterRoles
- RoleBinding / ClusterRoleBinding
- Combining Roles and Bindings
- "can-i" testing
- Created user certificate
- Used CSR k8s API signing

---

### 6.3 Exercise Caution in Using ServiceAccounts

#### Concept
- Overview
- Scenarios with SAs and Pods
- Limit ServiceAccount permissions with RBAC

#### ServiceAccounts and pods
- **Namespaced.**
- SA `default` exists in every namespace and is used by pods unless you set another.
- Can be used to talk to the k8s API.
- Token: since 1.24 it's a **projected, short-lived token**. No Secret is auto-created anymore. Create one manually with `k create token <sa>`.

#### Hands-on 1: Use a ServiceAccount token to connect to the API from inside a pod
```bash
k create sa accessor
k create token accessor                               # short-lived token (default 1h)
k run accessor --image=nginx -o yaml --dry-run=client > pod.yaml
# add spec.serviceAccountName: accessor   (SA must exist, else: error looking up service account default/test)
k -f pod.yaml create
k exec -it accessor -- bash
```
Inside the pod:
```bash
mount | grep ser                   # tmpfs on /run/secrets/kubernetes.io/serviceaccount (ro)
cd /run/secrets/kubernetes.io/serviceaccount && ls        # ca.crt  namespace  token
cat namespace                      # default
cat token                          # JWT → decode at jwt.io to see SA name, ns, expiry
env | grep KUBER                   # KUBERNETES_SERVICE_HOST=10.96.0.1, PORT=443

curl https://10.96.0.1                                         # (60) SSL cert problem → CA unknown
curl https://10.96.0.1 -k                                      # 403 User "system:anonymous" cannot get path "/"
curl https://10.96.0.1 -k -H "Authorization: Bearer $(cat token)"   # 403 User "system:serviceaccount:default:accessor"
curl --cacert ca.crt https://kubernetes.default -H "Authorization: Bearer $(cat token)"   # proper TLS verify
```
> Key insight: **any pod can read its SA token and talk to the API**. Who you are depends on the token. RBAC decides what you can do.

#### Hands-on 2: Disable the ServiceAccount token mount
Ask yourself: **does my pod need to talk to the Kubernetes API?** If not, don't mount the token.

```yaml
# on the ServiceAccount (affects all pods using it)
apiVersion: v1
kind: ServiceAccount
metadata:
  name: build-robot
automountServiceAccountToken: false
---
# on the Pod (takes PRECEDENCE over the SA setting)
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  serviceAccountName: build-robot
  automountServiceAccountToken: false
```
```bash
k exec accessor -- mount | grep ser        # nothing → token not mounted
```
Docs: kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/

#### Hands-on 3: Limit ServiceAccount permissions using RBAC
```bash
k auth can-i delete secrets --as system:serviceaccount:default:accessor     # no
k create clusterrolebinding accessor --clusterrole edit --serviceaccount default:accessor
k auth can-i delete secrets --as system:serviceaccount:default:accessor     # yes
```
> Impersonation format for SAs: `--as system:serviceaccount:<namespace>:<sa-name>`

#### POLP — Principle of Least Privilege
Only allow access to data or information that's necessary for the legitimate purpose.
- One SA per app; never give workloads the `default` SA with extra rights.
- Prefer RoleBinding (namespaced) over ClusterRoleBinding.
- Set `automountServiceAccountToken: false` unless the pod needs it.

#### Section summary
- SAs are resources with a token (projected, short-lived since 1.24)
- SAs and pods + mounting
- Create RBAC with SAs

---

### 6.4 Restrict API Access

#### Concept
- Authentication → Authorization → Admission
- Connect to the API in different ways
- Restrict API access in various ways

#### Request workflow
```
Human user / Pod (SA) ──► [1 Authentication]  ──► [2 Authorization]       ──► [3 Admission Control]          ──► etcd
                           "who are you?"         "are you allowed to         "has the limit of pods
                                                   create pods?"               been reached?"
```
- API requests are always tied to a **normal user**, a **ServiceAccount**, or they're **treated as anonymous**.
- Every request must authenticate, or it's treated as an anonymous user.

#### Restrictions (checklist)
1. **Don't allow anonymous access.**
2. **Close the insecure port.**
3. **Don't expose the apiserver to the outside.**
4. **Restrict access from nodes to the API (NodeRestriction).**
5. Prevent unauthorized access (RBAC).
6. Prevent pods from accessing the API (`automountServiceAccountToken: false`).
7. Put the apiserver port behind a firewall / allowed IP ranges (cloud provider).

#### Hands-on 1: Anonymous access
`kube-apiserver --anonymous-auth=true|false`
- Since 1.6, anonymous access is **enabled by default**:
  - if the authorization mode is other than AlwaysAllow,
  - but ABAC and RBAC require explicit authorization for anonymous.

```bash
curl https://localhost:6443 -k                        # 403 system:anonymous → anon auth ON, RBAC blocks
vim /etc/kubernetes/manifests/kube-apiserver.yaml     # add: - --anonymous-auth=false
curl https://localhost:6443 -k                        # 401 Unauthorized → anon auth OFF
```
> ⚠️ The apiserver's own **liveness probe uses anonymous access**. With `--anonymous-auth=false` in older versions the probe failed and the apiserver kept restarting. Newer versions handle this, but watch `crictl ps` after the change. Revert to the default for the following labs.

#### Hands-on 2: Insecure access (⚠️ removed in v1.24)
In the video: `kube-apiserver --insecure-port=8080`
- HTTP.
- The request **bypasses** the authentication and authorization modules.
- The admission controller still enforces.

> ❌ **On current clusters:** `--insecure-port` was deprecated in 1.20 and **removed in 1.24**. Adding it gives `Error: unknown flag: --insecure-port` and the apiserver won't start. Fix: `sed -i '/--insecure-port/d' /etc/kubernetes/manifests/kube-apiserver.yaml`.
>
> Modern equivalent for local unauthenticated HTTP: `kubectl proxy --port 8001 &` then `curl http://localhost:8001/api/v1/namespaces`. It authenticates with your kubeconfig and is localhost only.

#### HTTP / HTTPS access
```
kubectl + client cert ──Request──► (https) ──► API Server (server cert)
         ▲                                            │
         └──── verifies server cert via CA ◄──────────┘
API server verifies the client cert via the same CA.
```

#### Hands-on 3: Send a manual API request
Take the certs out of the kubeconfig and query the API with curl:
```bash
k config view --raw
k config view --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d > ca
k config view --raw -o jsonpath='{.users[0].user.client-certificate-data}' | base64 -d > crt
k config view --raw -o jsonpath='{.users[0].user.client-key-data}' | base64 -d > key
curl https://<apiserver-ip>:6443                                       # SSL problem
curl https://<apiserver-ip>:6443 --cacert ca                           # 403 anonymous
curl https://<apiserver-ip>:6443 --cacert ca --cert crt --key key      # ✅ full API access
```
Exam tip: print only names instead of the full JSON:
```bash
curl -s https://<apiserver-ip>:6443/api/v1/namespaces --cacert ca --cert crt --key key | jq -r '.items[].metadata.name'
rm ca crt key        # admin key = full cluster access, don't leave it lying around
```
> If you added other users (jane), `users[0]` may not be admin. Check the order: `k config view -o jsonpath='{.users[*].name}'`.

**My lab (Nov 30):** `--anonymous-auth=false` → `curl -k https://localhost:6443` = **401 Unauthorized** (anon off, rejected at authN). Default = **403 Forbidden system:anonymous** (anon on, RBAC blocks). The apiserver again went into a restart loop (scheduler/controller-manager attempts 2→4 within minutes) → reverted.

| Response | Meaning |
|---|---|
| `401 Unauthorized` | Authentication failed (anonymous off / bad credentials) |
| `403 Forbidden` + `system:anonymous` | Anonymous on, RBAC denies |
| `403 Forbidden` + real user/SA | Authenticated, RBAC denies |

#### Hands-on 4: Send an API request from outside
Make the Kubernetes API reachable from outside and access it with kubectl (copy the kubeconfig).
```bash
k edit svc kubernetes                         # type: NodePort (lab only!)
k get svc kubernetes                          # 443:3xxxx
# on your laptop: copy kubeconfig, set server: https://<node-public-ip>:<nodeport>
kubectl get ns --insecure-skip-tls-verify     # fails TLS verify without this flag: the public IP isn't in the cert SANs
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -text | grep -A1 "Subject Alternative"   # check SANs
```
> Fix the SAN issue properly with an `/etc/hosts` entry for `kubernetes` → public IP, and use `server: https://kubernetes:<nodeport>`.
> Revert: `k edit svc kubernetes` → `type: ClusterIP`.

#### Hands-on 5: NodeRestriction admission controller
`kube-apiserver --enable-admission-plugins=NodeRestriction` (on by default in kubeadm)
- Limits the Node labels a kubelet can modify.
- It can only modify **its own** Node and the pods bound to it.
- Secure workload isolation via labels: nobody can pretend to be a "secure" node and get secure pods scheduled.

**Verify NodeRestriction works:** use the worker node kubelet's kubeconfig to set labels.
```bash
# on the WORKER node
export KUBECONFIG=/etc/kubernetes/kubelet.conf
k get ns                                                     # Forbidden (kubelet ≠ admin)
k get node                                                   # video (old): works · my 1.37 cluster: Forbidden — "node 'cks-worker' cannot read all nodes, only its own Node object"
k label node cks-master cks/test=yes                         # ❌ Forbidden: not its own node
k label node cks-worker cks/test=yes                         # ✅ own node, normal label OK
k label node cks-worker node-restriction.kubernetes.io/test=yes   # ❌ restricted prefix
unset KUBECONFIG
```
Real output from the video:
```
Error from server (Forbidden): namespaces is forbidden: User "system:node:cks-worker" cannot list resource "namespaces" ... at the cluster scope
Error from server (Forbidden): nodes "cks-master" is forbidden: node "cks-worker" is not allowed to modify node "cks-master"
node/cks-worker labeled
Error from server (Forbidden): nodes "cks-worker" is forbidden: is not allowed to modify labels: node-restriction.kubernetes.io/test
```
> The kubelet's identity is `system:node:<nodename>` (group `system:nodes`). The **Node authorizer** (`--authorization-mode=Node,...`) limits what it can read, and the **NodeRestriction admission plugin** limits what it can write.
> Labels with the prefix `node-restriction.kubernetes.io/` can only be set by admins. Use them for isolation (`nodeSelector`), because a compromised kubelet can't set them on itself.

#### Simple explanation (office analogy)
- **apiserver** = reception · **worker node** = employee with a **badge** (kubelet.conf) · **node labels** = **room signs** · **pods with nodeSelector** = visitors who go to the room with the right sign.
- **Without NodeRestriction:** a stolen badge (hacked worker) can repaint **any** room's sign → puts "Finance" on its own room → sensitive pods walk in.
- **With NodeRestriction:** a badge can only change **its own** door sign, and `node-restriction.kubernetes.io/...` signs are **locked** (admin only) → use those for sensitive `nodeSelector`s.

| Test | Office version | Result |
|---|---|---|
| `curl -k` no credentials | Stranger at reception | **403** anonymous, refused |
| `--anonymous-auth=false` | Reception ignores anyone without a badge | **401** — and the kubelet's health probe (no badge) fails → restart loop |
| curl with admin cert+key | Master key | Full access |
| Pod SA token | Auto-issued visitor badge | `system:serviceaccount:default:accessor` |
| `automountServiceAccountToken: false` | No badge for visitors who don't need one | No token mounted |
| kubelet.conf on worker | Employee badge | Only its own room |

#### Why locked labels in `nodeSelector` (worked example)
Goal: payment pod must only run on hardened node `cks-worker`.

**Option A — normal label (unsafe)**
```bash
k label node cks-worker secure=true
```
```yaml
spec:
  nodeSelector:
    secure: "true"
```
Attack: hacked `worker-2` uses its kubelet creds → `k label node worker-2 secure=true` → **allowed** (a node may label itself) → payment pod can be scheduled on the hacked node.

**Option B — locked label (safe)**
```bash
k label node cks-worker node-restriction.kubernetes.io/secure=true
```
```yaml
spec:
  nodeSelector:
    node-restriction.kubernetes.io/secure: "true"
```
Attack: `k label node worker-2 node-restriction.kubernetes.io/secure=true` → **Forbidden** (NodeRestriction) → pod only ever lands on `cks-worker`.

| Piece | Role |
|---|---|
| `nodeSelector` | Pod: "only nodes with this label" |
| Normal label | Node can set it on itself → fakeable |
| `node-restriction.kubernetes.io/` label | Admin only → not fakeable |
| NodeRestriction | Admission plugin enforcing the lock |

Try it: `k label node cks-worker node-restriction.kubernetes.io/secure=true && k run pay --image=nginx --overrides='{"spec":{"nodeSelector":{"node-restriction.kubernetes.io/secure":"true"}}}' && k get pod pay -o wide`

**Takeaway:** Authentication = "who are you?" (fails → **401**). Authorization (RBAC + Node authorizer) = "what may you do?" (fails → **403**). Admission (NodeRestriction) = extra rules ("this sign is locked").

**My lab (Nov 30):** steps 3/5/6 matched; on 1.37 even `k get nodes` is Forbidden for a node.

#### Section summary
- Outside → API, Pod → API, Node → API
- Anonymous access
- Insecure access
- Certificates

---

### 5.x Topic 2 review — lessons from my self-test (Dec 3)
| My answer / gap | Correct |
|---|---|
| "egress to frontend from backend" | **Egress on the walker** (frontend) `to:` backend · **ingress on the destination** (backend) `from:` frontend |
| `Could not resolve host` under default-deny → "egress/ingress netpol missing" | It's **DNS**: allow egress port **53 UDP+TCP**. `Could not resolve host` = DNS blocked · `timed out` = traffic blocked |
| "use the kubernetes default label for ns" | Exact: `kubernetes.io/metadata.name: <ns>` (check `k get ns --show-labels`) |
| `cassandra.cassandra.cluster.local.svc` | `<svc>.<ns>.svc.cluster.local` → `cassandra.cassandra.svc.cluster.local` |
| Fake cert = "curl still picks up fake cert" | Means: controller **couldn't use your Secret** for that host → falls back to its default cert. Causes: wrong `secretName`, Secret in **another namespace**, **host mismatch** (called by IP / typo), bad cert |
| "check controller logs" | Exact: `k -n ingress-nginx logs deploy/ingress-nginx-controller \| grep -i certificate \| tail` |
| `--resolve` port mismatch "will fail" | curl **ignores** `--resolve` → real DNS → `curl: (6) Could not resolve host` |
| Metadata risk | Mainly **IAM role credentials** (`/latest/meta-data/iam/security-credentials/`) |
| AWS setting? (forgot) | **IMDSv2 hop limit** (`HttpPutResponseHopLimit`): 1 = pods blocked, ≥2 = pods can get token. `aws ec2 modify-instance-metadata-options --instance-id <id> --http-tokens required --http-put-response-hop-limit 1` |
| `except: - 169.254.169.254` | Must be CIDR: `169.254.169.254/32` |
| "labelled pod gets through because we allow it" | Policies are **additive**. NetworkPolicy only **opens** doors; once any policy selects a pod, everything not opened by some policy is blocked automatically. The "deny" policy is really "allow all **except** metadata"; the allow policy opens the metadata door → union = everything |
| `sha512sum file` to verify | That only prints. Verify: `echo "$(cat kubectl.sha512)  kubectl" \| sha512sum --check` (**two spaces**) |
| `pstree -p` for PID | Fine; faster: `pgrep kube-apiserver` · `ls -l /proc/<PID>/exe` shows the binary |
| "use a url and curl" for old version | `https://dl.k8s.io/release/v1.37.1/bin/linux/amd64/<binary>` (+ `.sha512`) — docs: "Install kubectl on Linux" |
| kube-bench "Assuming default version 1.18" → "check k get nodes / kubelet" | Problem is **inside the kube-bench container**: no kubeconfig → can't detect version → uses **old CIS benchmark** (checks/numbers differ). Fix: `-v /root/.kube:/root/.kube:ro` or run as the **Job** |
| 1.1.12 etcd still works "because communication is over root" | The **etcd process runs as root** → root ignores file ownership; chown only satisfies CIS |
| Profiling flag (forgot) | `--profiling=false` in `/etc/kubernetes/manifests/kube-apiserver.yaml` (1.2.18), `kube-controller-manager.yaml` (1.3.2), `kube-scheduler.yaml` (1.4.1) — disables `/debug/pprof` |
| 1.2.6 skipped "would break, not needed" | Why: kubelet **serving cert is self-signed** (not cluster CA) → apiserver can't verify kubelet → `logs/exec/port-forward` break. Proper fix: kubelet `serverTLSBootstrap: true` + approve kubelet CSRs |

**Weak spots to drill:** exact syntax (label keys, FQDN order, `/32`, sha512 `--check`) and the *why* behind CIS fixes.

### 6.x Topic 1 review — lessons from my self-test (Nov 30)
| Mistake / gap | Correct |
|---|---|
| `-subj "/CN=name=bob,group=dev"` → username becomes the whole string, no group | `-subj "/CN=bob/O=dev"` — **CN = user, O = group** (repeat `/O=` for more groups) |
| `openssl req -out -text bob.csr` / `-noout subject` | Read with **`-in`**, every option needs a **dash**: `openssl req -in bob.csr -noout -subject` |
| `--raw` on `set-context` | `--embed-certs` belongs on **`set-credentials`**; `--raw` belongs on **`config view`** |
| Didn't know how to run as another user without switching | `k get pods --context bob` (one command only); check with `k config current-context` |
| Custom Role when task said "built-in ClusterRole" | `k create rolebinding x --clusterrole=view --serviceaccount=default:default` — do **exactly** what the task says |
| Reused RoleBinding name `read` | Names must be unique per ns; check `k get rolebinding <name> -o wide` before creating |
| `curl -k` inside pod | Proper: `--cacert /run/secrets/kubernetes.io/serviceaccount/ca.crt` |
| `users[0]` assumed admin | Users are a separate list from contexts. Select by name: `jsonpath='{.users[?(@.name=="kubernetes-admin")].user.client-key-data}'`. `get-contexts` shows contexts, not the `users[N]` order |
| "403 = access denied" | **403 + system:anonymous** proves anonymous auth is **ON** (then RBAC denied). **401** = authN failed / anonymous OFF |
| "kubelet won't be trusted" | kubelet's API connection uses certs (fine); the apiserver's **liveness/readiness/startup probes** (`/livez`, `/readyz`) are sent **without credentials** → 401 → restart; seen as rising **ATTEMPT** in `crictl ps` |

**Remove a user/context from kubeconfig** (context and user are separate entries — delete both):
```bash
k config delete-context bob && k config delete-user bob
k config get-contexts && k config view -o jsonpath='{.users[*].name}'    # verify
```
> This only cleans **your kubeconfig**. The cert stays valid until expiry (no revocation) → to cut access, delete the RBAC binding too (`k delete rolebinding dev-view`). Don't `delete-cluster kubernetes` — admin uses it.

**Bonus learned:** RBAC can bind a **group** from the cert's `O=` field: `k create rolebinding dev-view --clusterrole=view --group=dev -n default` → every user with `O=dev` gets access.

### 6.5 Upgrade Kubernetes (Update Frequently)

#### Concept
- Release cycles
- Version differences of components
- Upgrade!

#### Why upgrade frequently?
- Support
- Security fixes
- Bug fixes
- Stay up to date for dependencies

#### Kubernetes release cycles
- Versioning: `major.minor.patch` → e.g. `1.19.2` = major 1, minor 19, patch 2.
- A new **minor version roughly every 3–4 months** (3 a year).
- **No LTS** (Long Term Support).
- **Support:** maintenance release branches for the **most recent three minor releases** (video: 1.19, 1.18, 1.17). Applicable fixes, including security fixes, may be backported to those three branches, depending on severity and feasibility.
- → If you're more than 3 minors behind, you get **no security patches**.

#### How to upgrade a cluster
- **First upgrade the master components:** apiserver, controller-manager, scheduler.
- **Then the worker components:** kubelet, kube-proxy.
- **Rule of thumb:** components may be the **same minor version as the apiserver or one below**. Never newer than the apiserver.
- Only upgrade **one minor version at a time** (1.36 → 1.37, not 1.35 → 1.37).

#### How to upgrade a node
1. `kubectl drain`
   - Safely evicts all pods from the node.
   - Marks the node as SchedulingDisabled (`kubectl cordon`).
2. Do the upgrade.
3. `kubectl uncordon`
   - Unmarks the node as SchedulingDisabled.

#### How to make your application survive an upgrade
- Pod `terminationGracePeriodSeconds` / Terminating state
- Pod lifecycle events (`preStop` hook)
- `PodDisruptionBudget` (limits how many pods drain can evict at once)

#### Hands-on 1: Create an outdated cluster
Install an earlier version of k8s in the cluster:
- Use the Killercoda playground (even just a patch upgrade like `1.25.2 → 1.25.3`), or
- Create new VMs with the previous install scripts, or
- Install the previous scripts over existing VMs.

#### Hands-on 2: Upgrade the control plane to one minor version up (kubeadm)
```bash
# ── control plane node ──
kubectl get node                                     # current versions
k drain cks-master --ignore-daemonsets
# point apt at the NEW minor repo (pkgs.k8s.io is per-minor!)
sed -i 's/v1.36/v1.37/' /etc/apt/sources.list.d/kubernetes.list && apt-get update
apt-cache madison kubeadm | head                     # list available versions
apt-mark unhold kubeadm && apt-get install -y kubeadm=1.37.1-1.1 && apt-mark hold kubeadm
kubeadm version
kubeadm upgrade plan                                 # shows what will be upgraded + target version
kubeadm upgrade apply v1.37.1                        # upgrades apiserver/cm/scheduler/etcd/coredns/kube-proxy
apt-mark unhold kubelet kubectl && apt-get install -y kubelet=1.37.1-1.1 kubectl=1.37.1-1.1 && apt-mark hold kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet
k uncordon cks-master

# ── worker node ──
k drain cks-worker --ignore-daemonsets               # (run on master)
# on the worker:
sed -i 's/v1.36/v1.37/' /etc/apt/sources.list.d/kubernetes.list && apt-get update
apt-mark unhold kubeadm && apt-get install -y kubeadm=1.37.1-1.1 && apt-mark hold kubeadm
kubeadm upgrade node                                 # ← worker uses "upgrade node", not "apply"
apt-mark unhold kubelet kubectl && apt-get install -y kubelet=1.37.1-1.1 kubectl=1.37.1-1.1 && apt-mark hold kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet
k uncordon cks-worker                                # (run on master)
k get node                                           # both on new version
```
> ⚠️ Since 2023 the k8s apt repo (`pkgs.k8s.io`) is **one repo per minor version**. If `apt-cache madison kubeadm` doesn't show the new minor, update the URL in `/etc/apt/sources.list.d/kubernetes.list` first. (My worker already has both v1.36 and v1.37 repos listed.)
> Version strings look like `1.37.1-1.1`. Copy them from `apt-cache madison`.

#### My lab (Nov 30): patch upgrade 1.37.1 → 1.37.3
- 1.38 didn't exist yet → `apt-get update` gave **`403 Forbidden` … `v1.38/deb/InRelease` … `is not signed`**. pkgs.k8s.io answers **403 (not 404)** for a non-existent minor repo → the cluster was already on the newest minor; practised a **patch** upgrade instead (same procedure).
- `/etc/apt/sources.list.d/kubernetes.list` had **two lines (v1.37 + v1.36)**: one repo per minor, each with its own keyring. The target minor's line must be present before `apt-cache madison kubeadm` shows it.
- Undo a wrong repo edit: `sed -i 's/v1.38/v1.37/; s/1-38/1-37/' /etc/apt/sources.list.d/kubernetes.list` (the keyring filename contains the minor too).
- `kubelet version` → `unknown command` → use `kubelet --version`.
- Worker flow that worked: `apt-mark unhold kubeadm && apt-get install -y kubeadm=1.37.3-1.1 && apt-mark hold kubeadm` → `kubeadm upgrade node` → kubelet+kubectl same way → kubelet restarted by needrestart (otherwise `systemctl daemon-reload && systemctl restart kubelet`).
- ⚠️ Exam: **drain before / uncordon after** each node (`k drain <node> --ignore-daemonsets`, `k uncordon <node>`), and check `k get nodes` shows no `SchedulingDisabled`.
- Result: both nodes `v1.37.3` ✅

#### Section summary
- Why upgrade frequently
- K8s release cycles
- Version differences
- How to upgrade a cluster

#### Cross-reference: apiserver config files need a volume mount
Every new file/dir you point an apiserver flag at needs **flag + volumeMount + hostPath volume**. Applies to `--encryption-provider-config`, `--audit-policy-file`, `--audit-log-path`, `--admission-control-config-file`. Otherwise: `open /etc/kubernetes/...: no such file or directory` in `crictl logs`.
```yaml
    volumeMounts:
    - name: enc
      mountPath: /etc/kubernetes/enc
      readOnly: true
  volumes:
  - name: enc
    hostPath:
      path: /etc/kubernetes/enc
      type: DirectoryOrCreate
```
Debug a broken apiserver: `crictl ps -a | grep apiserver` → `crictl logs <id>`, or `ls /var/log/pods/kube-system_kube-apiserver-*/`.

## 7. Domain 3 — System Hardening

### 7.1 Kernel Hardening Tools (AppArmor & seccomp)

#### Concept
- Overview
- AppArmor (Docker & K8s)
- Seccomp (Docker & K8s)

#### Linux kernel isolation (recap, see 4.3)
Container isolation = **Namespaces** (restrict what processes can see: other processes, users, filesystem) + **cgroups** (restrict resource usage: RAM, disk, CPU).

#### Where AppArmor & seccomp sit
```
USER SPACE    Applications (Firefox, Curl) → Libraries (glibc, libxyz)
              ┌─────── seccomp │ AppArmor ───────┐   ← extra layer before the kernel
KERNEL SPACE  Syscall Interface (getpid(), reboot()) → Linux Kernel → Hardware
```

#### AppArmor
- A **profile** per application (e.g. Firefox, kubelet) defines what the process may access: Filesystem ✅, Other processes ❌, Networks ❌.

**Profile modes**
| Mode | Effect |
|---|---|
| **Enforce** | Process **cannot escape** |
| **Complain** | Process can escape **but it will be logged** |
| **Unconfined** | Process can escape |

**Main commands**
```bash
aa-status          # show all profiles
aa-genprof         # generate a new profile (smart wrapper around aa-logprof)
aa-complain        # put profile in complain mode
aa-enforce         # put profile in enforce mode
aa-logprof         # update the profile if app produced some more usage logs (syslog)
apparmor_parser    # load a profile file into the kernel (exam!)
```
> `aa-*` tools come from the `apparmor-utils` package: `apt-get install -y apparmor-utils`. `aa-` alone is not a command — use Tab Tab.

#### Hands-on 1: Setup simple AppArmor profile for curl
```bash
apt-get install -y apparmor-utils
aa-genprof curl          # terminal 2: run `curl killer.sh -v` → back in terminal 1: S(can), allow/deny, F(inish)
aa-status | grep curl    # /usr/bin/curl in enforce mode
curl killer.sh -v        # now blocked (network denied)
cat /etc/apparmor.d/usr.bin.curl
aa-logprof               # update profile from new log entries
```
Hand-written alternative (fast, no wizard):
```
cat > /etc/apparmor.d/usr.bin.curl <<'EOF'
#include <tunables/global>
profile curl-deny /usr/bin/curl {
  #include <abstractions/base>
  deny network,
  /usr/bin/curl mr,
}
EOF
apparmor_parser -r /etc/apparmor.d/usr.bin.curl && aa-status | grep curl-deny
```

#### My lab issues with aa-genprof (Ubuntu 24.04, AppArmor 4.x)
`aa-genprof` parses **all** profiles in `/etc/apparmor.d/` first and failed on shipped ones:
| Error | Fix |
|---|---|
| `ERROR: Operation {'runbindable'} cannot have a source. Source = AARE('/')` | `grep -rln runbindable /etc/apparmor.d/` → `abstractions/passt` → move to `/root/aa-bak/` |
| `ERROR: Include file /etc/apparmor.d/abstractions/passt not found` | Move profiles including it: `grep -rl "abstractions/passt" /etc/apparmor.d/` → `usr.bin.passt`, `abstractions/pasta` |
| `ERROR: Include file /var/lib/snapd/apparmor/snap-confine not found` | `mkdir -p /var/lib/snapd/apparmor/snap-confine` |
Restore afterwards:
```bash
mv /root/aa-bak/passt /root/aa-bak/pasta /etc/apparmor.d/abstractions/ && mv /root/aa-bak/usr.bin.passt /etc/apparmor.d/ && apparmor_parser -QT /etc/apparmor.d/ 2>&1 | head
```
> Loaded profiles stay active in the kernel while files are moved. Exam: you'll use `apparmor_parser`, rarely `aa-genprof`.

#### Hands-on 2: Nginx Docker container uses AppArmor profile (his terminal)
```bash
aa-status                      # "6 processes are in enforce mode: ... docker-default (5818) ..."
docker run nginx                                            # runs (docker-default profile applied automatically)
docker run --security-opt apparmor=docker-default nginx     # same, explicit
docker run --security-opt apparmor=docker-nginx nginx       # custom restrictive profile:
# /docker-entrypoint.sh: 13: cannot create /dev/null: Permission denied
# /docker-entrypoint.sh: No files found in /docker-entrypoint.d/, skipping configuration
```
Profile file from the k8s docs example (`docker-nginx`), loaded first with `apparmor_parser /etc/apparmor.d/docker-nginx`.
> Docker loads `docker-default` for every container. With containerd/k8s the equivalent is `RuntimeDefault`.

#### AppArmor & Kubernetes — requirements
- Container runtime needs to support AppArmor
- AppArmor needs to be installed on every node
- AppArmor profiles need to be available on every node
- AppArmor profiles are **specified per container** — video: done using annotations

#### Hands-on 3: Create pod which uses an AppArmor profile
Video (old, annotation — **deprecated**, removed from being honoured in newer versions):
```yaml
metadata:
  annotations:
    container.apparmor.security.beta.kubernetes.io/<container-name>: localhost/docker-nginx
```
**Current (k8s 1.30+) — use this in the exam:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure
spec:
  nodeName: cks-worker                 # profile is loaded only on this node
  containers:
  - name: c1
    image: nginx
    securityContext:
      appArmorProfile:
        type: Localhost                # Localhost | RuntimeDefault | Unconfined
        localhostProfile: docker-nginx # name INSIDE the profile file (profile <name> ...), not the filename
```
```bash
apparmor_parser -q /etc/apparmor.d/docker-nginx     # on the worker
aa-status | grep docker-nginx
k apply -f pod.yaml && k get pod secure             # Running, or Blocked if profile missing on node
k exec secure -- cat /proc/1/attr/current           # → docker-nginx (enforce)
```
> Wrong/missing profile → pod status `Blocked` / `CreateContainerError: ... apparmor profile not found`.

---

#### Seccomp
- "secure computing mode"
- Security facility in the Linux Kernel
- Restricts execution of syscalls

**Strict mode (original):** only `exit()`, `sigreturn()`, `read()`, `write()` allowed → anything else (e.g. `exec()`, `getpid()`) = **SIGKILL**.

Example from slides (strict mode in C):
```c
printf("Step 1: no restrictions yet\n");
prctl (PR_SET_SECCOMP, SECCOMP_MODE_STRICT);
printf ("Step 2: entering the strict mode. Only read(), write(), exit() and sigreturn() syscalls are allowed\n");
pid = getpid ();                                    // → killed here
printf ("!!YOU SHOULD NOT SEE THIS!! My PID = %d", pid);
```
**Filter mode (seccomp-bpf):** combined with a BPF filter → custom allow-lists:
```c
scmp_filter_ctx ctx = seccomp_init(SCMP_ACT_KILL);                  // default action: kill
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(read), 0);
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(write), 0);
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(sigreturn), 0);
seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(exit_group), 0);
seccomp_load(ctx);
pid = getpid();                                                     // → killed
```

#### Hands-on 4: Nginx Docker container uses seccomp profile (his terminal)
```bash
vim default.json        # Docker's default seccomp profile (from k8s docs / moby repo)
docker run nginx                                        # works
docker run --security-opt seccomp=default.json nginx    # works (same as default)
vim default.json        # remove "write" from the allowed syscalls
docker run --security-opt seccomp=default.json nginx
# docker: Error response from daemon: OCI runtime start failed: cannot start an already running container: unknown.
```
→ Without `write` the runtime can't even start the container.

Profile structure:
```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": ["SCMP_ARCH_X86_64"],
  "syscalls": [
    { "names": ["accept4","epoll_wait","pselect6","futex","read","write", "..."], "action": "SCMP_ACT_ALLOW" }
  ]
}
```
Actions: `SCMP_ACT_ALLOW` · `SCMP_ACT_ERRNO` (deny with error) · `SCMP_ACT_KILL` · `SCMP_ACT_LOG` (allow + log, like AppArmor complain).

#### Hands-on 5: Create a Nginx Pod in Kubernetes and assign a seccomp profile
Kubelet looks for profiles in **`/var/lib/kubelet/seccomp/`** (the `--seccomp-profile-root`, default). `localhostProfile` is **relative** to it.
```bash
# on the worker
mkdir -p /var/lib/kubelet/seccomp/profiles
cp default.json /var/lib/kubelet/seccomp/profiles/default.json
```
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure
spec:
  securityContext:
    seccompProfile:
      type: Localhost                          # Localhost | RuntimeDefault | Unconfined
      localhostProfile: profiles/default.json  # relative to /var/lib/kubelet/seccomp/
  containers:
  - name: secure
    image: nginx
```
```bash
k apply -f pod.yaml && k get pod secure
k exec secure -- grep Seccomp /proc/1/status        # Seccomp: 2 = filter active
```
> Wrong path → `CreateContainerError: ... cannot load seccomp profile ... no such file or directory`.
> Easiest secure default (PSA restricted requires it): `seccompProfile: {type: RuntimeDefault}`.
> Video used annotation `seccomp.security.alpha.kubernetes.io/pod: localhost/default.json` — **removed in 1.27**, use the field.

#### Section summary
- Syscalls
- AppArmor
- Seccomp
- Docker & K8s

#### My lab — Topic 4 task 5: AppArmor basics (Dec 8, cks-worker)
```bash
cat /sys/module/apparmor/parameters/enabled   # Y = enabled in kernel
aa-status                                     # loaded profiles, enforce/complain counts, confined processes
cat /etc/apparmor.d/usr.sbin.chronyd          # profiles = text files, named after binary path (dots for slashes)
grep -l "profile tcpdump" /etc/apparmor.d/*   # find the file for a profile name
```
`/etc/apparmor.d/deny-tmp-write` (careful: vi first saved it **empty** — check with `ls -l`/`cat`):
```
#include <tunables/global>

profile deny-tmp-write flags=(attach_disconnected) {
  #include <abstractions/base>

  file,

  deny /tmp/** w,
}
```
| Line | Meaning |
|---|---|
| `profile deny-tmp-write` | the **name** used in aa-status and Kubernetes |
| `flags=(attach_disconnected)` | needed for container paths |
| `#include <abstractions/base>` | basics every program needs |
| `file,` | allow all file access … |
| `deny /tmp/** w,` | … except write under /tmp (`**` recursive, `*` one level). `deny` always wins |
Perms: `r` read · `w` write · `x` exec · `a` append · `l` link · `k` lock · `m` mmap. Every rule ends with a **comma**.

```bash
apparmor_parser /etc/apparmor.d/deny-tmp-write        # load (enforce)
apparmor_parser -r -C /etc/apparmor.d/deny-tmp-write  # -r replace, -C complain
apparmor_parser -r /etc/apparmor.d/deny-tmp-write     # back to enforce
aa-status | grep -A6 "complain mode"                  # proof
```
- **Enforce** = block + log · **Complain** = only log (learn what a program needs).
- `aa-complain` / `aa-enforce` / `aa-genprof` → `ERROR: Operation {'runbindable'} cannot have a source` = the Python aa-* tools parse **all** profiles and choke on Ubuntu's `passt` profile, not on mine → use `apparmor_parser` (reads only the given file).

**Why that error happens — two different parsers:**
| Tool | Written in | Reads |
|---|---|---|
| `apparmor_parser` | C — the official loader into the kernel | **only the file you give it** |
| `aa-enforce` / `aa-complain` / `aa-genprof` / `aa-logprof` (apparmor-utils) | Python — **own separate parser** | **every profile in `/etc/apparmor.d/`** first (profiles include each other, so it builds the whole picture) |

Ubuntu's `passt` profile (networking helper for VMs/containers) has a mount rule with the `runbindable` option on `/`. The C parser accepts it (passt loads fine and is in the enforce list); the Python parser in this version misreads `/` as a "source" and rejects it → **any** aa-* command stops, even for an unrelated profile. Version mismatch between Ubuntu packages, not my mistake.
```bash
grep -rn runbindable /etc/apparmor.d/          # see the offending rule
mv /etc/apparmor.d/passt /root/                # workaround if you need aa-* tools
```
> Exam rule: an aa-* tool fails with a parse error naming something you didn't write → use `apparmor_parser -r [-C]`, or move the offending profile aside.

#### My lab — Topic 4 task 6: aa-genprof for curl (Dec 9, cks-worker)
**Unblock the aa-* tools first** — the `runbindable` rule is in an **abstraction**, so move it plus everything that includes it (moving only the abstraction → "include not found" in the profiles using it):
```bash
grep -rln runbindable /etc/apparmor.d/            # → abstractions/passt
grep -rl "abstractions/passt" /etc/apparmor.d/    # → usr.bin.passt, abstractions/passt, abstractions/pasta
grep -rl "abstractions/pasta" /etc/apparmor.d/    # → only itself
mkdir -p /root/aa-backup/abstractions && mv /etc/apparmor.d/abstractions/passt /etc/apparmor.d/abstractions/pasta /root/aa-backup/abstractions/ && mv /etc/apparmor.d/usr.bin.passt /root/aa-backup/
# restore afterwards:
cp -r /root/aa-backup/* /etc/apparmor.d/ && rm -rf /root/aa-backup
```
(Loaded profiles stay in the kernel — moving files changes nothing running.)

**Flow:** `aa-genprof curl` → profile in complain mode → **second terminal**: run `curl -I https://kubernetes.io` → back: **(S)can** → answer each event (A)llow / (D)eny → **(S)ave** → **(F)inish** → enforce mode.
- 1st try I pressed **F** immediately → nothing learned → near-empty profile → AppArmor denies everything not explicitly allowed.
- 2nd try: allowed everything → generated `/etc/apparmor.d/usr.bin.curl`:
```
abi <abi/3.0>,
include <tunables/global>

/usr/bin/curl {
  include <abstractions/base>
  include <abstractions/nameservice>
  include <abstractions/ssl_certs>

  /run/systemd/resolve/stub-resolv.conf r,
  /usr/bin/curl mr,
  owner /etc/gai.conf r,
  owner /etc/hosts r,
  ...
  deny network,          # ← added by hand
}
```
| Line | Meaning |
|---|---|
| `/usr/bin/curl {` | no `profile <name>` → name **is the path** → attaches **automatically** to every run of /usr/bin/curl |
| `include <abstractions/nameservice>` | contains `network inet stream/dgram` → network allowed even with no `network` line (`grep network /etc/apparmor.d/abstractions/nameservice`) |
| `/usr/bin/curl mr,` | `m` mmap (needed to execute) + `r` |
| `owner /etc/hosts r,` | read only if the file is owned by the calling user |
- vs `profile deny-tmp-write { … }` (name, no path) → attaches to **nothing** automatically → explicit: `aa-exec -p deny-tmp-write <cmd>` or k8s `appArmorProfile`.

```bash
apparmor_parser -r /etc/apparmor.d/usr.bin.curl && curl -I https://kubernetes.io
# curl: (6) Could not resolve host: kubernetes.io   ← deny network, wins over the abstraction's allow (even DNS blocked)
journalctl -k | grep DENIED | grep curl | tail -3  # apparmor="DENIED" operation="create" profile="/usr/bin/curl" family="inet"
apparmor_parser -R /etc/apparmor.d/usr.bin.curl && rm /etc/apparmor.d/usr.bin.curl   # -R = unload
```

#### My lab — Topic 4 task 7: AppArmor in Kubernetes (Dec 9)
Profile `deny-tmp-write` loaded **on cks-worker**, pod pinned there:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: apparmor-pod
spec:
  nodeName: cks-worker                 # profile only exists on this node
  securityContext:
    appArmorProfile:                   # current field (annotation container.apparmor.security.beta.kubernetes.io/... is deprecated)
      type: Localhost                  # Localhost | RuntimeDefault | Unconfined
      localhostProfile: deny-tmp-write # the profile NAME (not the file path)
  containers:
  - image: nginx
    name: apparmor-pod
```
(`appArmorProfile` also works per container under `containers[].securityContext` — container-level wins.)

**1st try:** `nginx: [emerg] chown("/var/cache/nginx/client_temp", 101) failed (1: Operation not permitted)` → a profile allows **only what it lists**. Mine had `file,` but **no capabilities** (chown needs `CAP_CHOWN`, even as root) and **no network** (nginx listens on 80). The k8s docs example works because busybox `sleep` needs neither. Fixed profile:
```
#include <tunables/global>

profile deny-tmp-write flags=(attach_disconnected) {
  #include <abstractions/base>

  file,
  capability,
  network,

  deny /tmp/** w,
}
```
```bash
apparmor_parser -r /etc/apparmor.d/deny-tmp-write        # on the worker
k delete pod apparmor-pod --force && k apply -f pod.yaml
k exec apparmor-pod -- touch /tmp/test     # touch: cannot touch '/tmp/test': Permission denied ✅
k exec apparmor-pod -- touch /root/test    # works ✅
k exec apparmor-pod -- cat /proc/1/attr/current   # deny-tmp-write (enforce)
```
**`/proc/<PID>/attr/current`** = the process's security label (new to me!):
| Value | Meaning |
|---|---|
| `deny-tmp-write (enforce)` | confined, blocking |
| `<name> (complain)` | confined, only logging |
| `unconfined` | no profile |
| `cri-containerd.apparmor.d (enforce)` | containerd's **default** profile (pod without a profile set) |
From the node: `ps auxZ | grep nginx` (Z = label column) · `crictl inspect $(crictl ps -q --name apparmor-pod) | grep -i apparmor`

**Mistake:** reused `name: apparmor-pod` for the 2nd pod → `apply` tried to **update** the running pod → `Forbidden: pod updates may not change fields other than spec.containers[*].image ...` (securityContext is immutable). New name needed.

**Bonus — profile that doesn't exist on the node:**
```
Normal   Scheduled  ... Successfully assigned default/apparmor-pod2 to cks-worker
Warning  Failed     ... Error: failed to get container spec opts: failed to generate apparmor spec opts: apparmor profile not found does-not-exist
```
→ status **`CreateContainerError`**. Scheduler doesn't know about profiles → pod lands, image pulls, container creation fails in containerd.
> Exam: pod with AppArmor stuck in `CreateContainerError` → `k get pod -o wide` (which node?) → `aa-status | grep <profile>` **on that node** → load it there (`apparmor_parser`) or pin the pod to a node that has it (`nodeName` / `nodeSelector`).

#### My lab — Topic 4 task 8: seccomp RuntimeDefault (Dec 9)
```bash
k run seccomp-default --image=nginx
k exec seccomp-default -- grep Seccomp /proc/1/status   # Seccomp: 0 · Seccomp_filters: 0
# seccomp-rd.yaml: spec.securityContext.seccompProfile.type: RuntimeDefault
k exec seccomp-rd -- grep Seccomp /proc/1/status        # Seccomp: 2 · Seccomp_filters: 1
k exec seccomp-rd -- unshare --user --map-root-user id  # unshare failed: Operation not permitted
```
| `Seccomp:` | Meaning |
|---|---|
| `0` | **disabled** — any syscall allowed |
| `1` | strict (only read/write/exit/sigreturn) — almost never used |
| `2` | **filter** — a profile decides per syscall (`Seccomp_filters: 1` = one attached) |
- ⚠️ A pod **without** a seccomp setting runs **Unconfined** (`0`). Kubernetes only applies RuntimeDefault automatically if kubelet runs with `--seccomp-default`. That's why PSS *restricted* requires it explicitly.
- `unshare --user` (user namespace = classic container-escape step) is blocked by RuntimeDefault.
- **"I never installed seccomp/AppArmor"** → both are **kernel features** (built into Ubuntu's kernel); the `apparmor` userspace package ships with Ubuntu.
- **RuntimeDefault is not a file** — it's compiled into **containerd** (copy of Docker's default profile), generated in memory and passed to runc in the OCI spec. See it on the worker:
  `crictl inspect $(crictl ps -q --name seccomp-rd) | jq '.info.runtimeSpec.linux.seccomp.syscalls | length'`
- Same for AppArmor's `cri-containerd.apparmor.d`: generated by containerd, loaded into the kernel on first use.
- `/var/lib/kubelet/seccomp/` = only for **your own** profiles (`Localhost`); doesn't exist until you create it — on the **node where the pod runs** (worker), not the master.

#### My lab — Topic 4 task 9: custom seccomp profile, Localhost (Dec 9)
`/var/lib/kubelet/seccomp/profiles/deny-mkdir.json` **on cks-worker**:
```json
{
  "defaultAction": "SCMP_ACT_ALLOW",
  "architectures": ["SCMP_ARCH_X86_64", "SCMP_ARCH_X86", "SCMP_ARCH_X32"],
  "syscalls": [
    {
      "names": ["mkdir", "mkdirat"],
      "action": "SCMP_ACT_ERRNO"
    }
  ]
}
```
```bash
jq . /var/lib/kubelet/seccomp/profiles/deny-mkdir.json > /dev/null && echo OK   # validate JSON!
```
| Field / value | Meaning |
|---|---|
| `defaultAction` | what happens to syscalls **not** listed |
| `SCMP_ACT_ALLOW` | allow |
| `SCMP_ACT_ERRNO` | block, call returns an error (`Operation not permitted`) |
| `SCMP_ACT_LOG` | allow + log (like AppArmor complain) |
| `mkdirat` | modern programs use this syscall; blocking `mkdir` alone wouldn't be enough |

| Task wording | `defaultAction` | List | List size |
|---|---|---|---|
| "block X" / "prevent X" | `SCMP_ACT_ALLOW` | X with `SCMP_ACT_ERRNO` | short |
| "only allow these" / "deny by default" | `SCMP_ACT_ERRNO` | **everything the app needs** with `SCMP_ACT_ALLOW` | long (usually given — task = add/remove one syscall) |
> ⚠️ Deny-by-default with only `["mkdir","mkdirat"]` allowed → container can't even start (needs `execve`, `read`, `mmap`, `brk`, …). And a stray quote (`"SCMP_ACT_ERRNO""`) = invalid JSON → `CreateContainerError` → always `jq . file > /dev/null && echo OK`.
> Read the task: "allow by default, block X" → `defaultAction: SCMP_ACT_ALLOW` + X with `SCMP_ACT_ERRNO`. "deny by default, allow list" → the docs' fine-grained example (`SCMP_ACT_ERRNO` default + long allow list). My first attempt copied the fine-grained example = the opposite of the task; risky because a missing syscall breaks the app.

```yaml
spec:
  nodeName: cks-worker
  securityContext:
    seccompProfile:
      type: Localhost
      localhostProfile: profiles/deny-mkdir.json   # RELATIVE to /var/lib/kubelet/seccomp/
  containers:
  - name: seccomp-custom
    image: busybox
    command: ["sleep", "3600"]
```
```bash
k exec seccomp-custom -- mkdir /tmp/x   # mkdir: can't create directory '/tmp/x': Operation not permitted ✅
k exec seccomp-custom -- touch /tmp/x   # works ✅
```
- **With nginx:** `CrashLoopBackOff`, `k logs` → `nginx: [emerg] mkdir() "/var/cache/nginx/client_temp" failed (1: Operation not permitted)` → the profile **works**; nginx needs mkdir at startup. Test with busybox sleep instead.
> Exam: pod with seccomp/AppArmor in `CrashLoopBackOff` → `k logs` → `Operation not permitted` on a normal action = the **profile** is blocking it.
- **Bonus — wrong path:** `Error: failed to create containerd container: cannot load seccomp profile "/var/lib/kubelet/seccomp/profiles/deny-cp.json": open ...: no such file or directory` → `CreateContainerError` (file missing on the node, or wrong relative path).

**Command vs syscall:** seccomp filters **syscalls**, not commands. The `mkdir` command calls the **`mkdirat`** syscall ("make dir *at*" a path relative to an open folder; `AT_FDCWD` = current dir). Old `mkdir` syscall still exists → block **both**. Same pattern: `open`→`openat`, `chmod`→`fchmodat`, `unlink`→`unlinkat`.
```bash
strace -e trace=mkdir,mkdirat mkdir /tmp/y    # mkdirat(AT_FDCWD, "/tmp/y", 0777) = 0
```
- Loaded ≠ used: `0 processes are in enforce mode` → a profile only acts once attached to a process (aa-exec / k8s `appArmorProfile`).
- Files in `/etc/apparmor.d/` are reloaded automatically at boot.

---

### 7.x Topic 4 review — lessons from my self-test (Dec 10)
| My answer / gap | Correct |
|---|---|
| `cat /proc/<pid>/exe` | Prints the binary (garbage) → `ls -l /proc/<pid>/exe` shows where the link points |
| `dpkg -l <package>` to find the owner | `-l` = list installed · **`dpkg -S <binary-name>`** = which package owns the file |
| Extra unit that restarts a service = "a module" | A **`.socket`** unit (socket activation) or D-Bus alias → `systemctl disable --now foo.socket` or `systemctl mask foo` |
| `passwd -s`, "shows `!`" | **`passwd -S`** → 2nd field **`L`** = locked (the `!` is in `/etc/shadow`) |
| `/etc/module.d/myfile`, `install dccp false` | **`/etc/modprobe.d/dccp.conf`** with `blacklist dccp` + `install dccp /bin/false` (full path). Reason ✅: blacklist only stops auto-load |
| apparmor_parser load/complain ✅, `/proc/1/attr/current` ✅ | On the node also: `ps auxZ \| grep <proc>` |
| AppArmor `CreateContainerError` = "profile doesn't exist" | Not loaded **on the node where the pod runs** (scheduler doesn't know profiles): `k get pod -o wide` → on that node `aa-status \| grep <profile>` → `apparmor_parser` there or pin the pod |
| `seccomp: type: localhost / profile: ...` | `seccompProfile:` → `type: Localhost` (case-sensitive) → `localhostProfile: profiles/audit.json` (relative to `/var/lib/kubelet/seccomp/`) |
| `Seccomp: 2` = "enforced" | `2` = **filter mode** (profile decides per syscall) · `0` disabled ✅ · no profile = Unconfined ✅ |
| Block chmod: "chmod and maybe chmodat", couldn't write JSON | Family: `chmod`, `fchmod`, `fchmodat`, `fchmodat2`. Deny = `SCMP_ACT_ERRNO`. Validate: `jq . file.json > /dev/null && echo OK` |

```json
{
  "defaultAction": "SCMP_ACT_ALLOW",
  "architectures": ["SCMP_ARCH_X86_64", "SCMP_ARCH_X86", "SCMP_ARCH_X32"],
  "syscalls": [
    { "names": ["chmod", "fchmod", "fchmodat", "fchmodat2"], "action": "SCMP_ACT_ERRNO" }
  ]
}
```

**Weak spots to drill:** exact field names (`seccompProfile`/`localhostProfile`/`Localhost`), `dpkg -S` vs `-l`, `ls -l /proc/<pid>/exe`, `/etc/modprobe.d/` + `/bin/false`, `passwd -S`, writing the seccomp JSON from memory.

### 7.2 Reduce Attack Surface (Minimize OS Footprint)

#### Concept
- Host OS footprint
- IAM roles
- Network access

#### Overview
| Area | Do |
|---|---|
| **Applications** | Keep up to date · update Linux kernel · remove not needed packages |
| **Network** | Network behind firewall · check and close open ports |
| **IAM** | Run as user, not root · restrict user permissions |

#### Nodes that run Kubernetes
- **Only purpose:** run Kubernetes components → remove unnecessary services
- **Node recycling:** nodes should be ephemeral, created from images, can be recycled any time (and fast if necessary)

#### Linux distributions
- Often include number of services
- Meant to help, but widen attack surface
- The more existing and running services, the more convenient (for attackers too)

#### Tools — slides
**Open ports:** `netstat` (Red Hat: `ss` command)
```bash
netstat -plnt            # or: ss -plnt   (p=process, l=listening, n=numeric, t=tcp)
# 0.0.0.0:22 sshd · 127.0.0.1:2379 etcd · 0.0.0.0:31331 kube-proxy (NodePort) · 127.0.0.1:10248 kubelet ...
```
Look for anything on **0.0.0.0 / :::** (all interfaces) that isn't Kubernetes.

**Port used by which application?** `netstat` or `lsof`
```bash
netstat -plnt | grep 22     # 0.0.0.0:22 ... 1539/sshd
lsof -i :22                 # sshd 1539 root 3u IPv4 ... TCP *:ssh (LISTEN)
```
**Running services:** `systemctl`
```bash
systemctl status kubelet    # Loaded: /lib/systemd/system/kubelet.service; Drop-In: .../kubelet.service.d/10-kubeadm.conf
```
**Processes and users:** `ps aux`

#### Hands-on 1: Disable service snapd via systemctl (his terminal)
```bash
systemctl status snapd                         # active (running)
systemctl stop snapd
# Warning: Stopping snapd.service, but it can still be activated by: snapd.socket
systemctl list-units | grep snapd              # snap-snapd-*.mount, snapd.apparmor.service, snapd.socket
systemctl list-units --type=service | grep snapd
systemctl list-units --type=service --state=running | grep snapd   # empty → stopped
systemctl start snapd                          # back to running
```
Properly disable (stop **and** survive reboot, incl. the socket):
```bash
systemctl stop snapd snapd.socket && systemctl disable snapd snapd.socket
# hard way: systemctl mask snapd   (cannot be started at all)
```
> ⚠️ `stop` alone ≠ disabled: **socket activation** restarts it on demand, and `enabled` restarts it after reboot. Always `stop` + `disable` (same lesson as the cri-dockerd `enable` issue in CKA).

#### Hands-on 2: Install and investigate services (his terminal)
```bash
apt-get install -y samba vsftpd     # (course installs services to find)
systemctl start smbd
ps aux | grep smbd                  # /usr/sbin/smbd --foreground --no-process-group (several processes)
netstat -plnt
# 0.0.0.0:445  8277/smbd    ← exposed on all interfaces
# 0.0.0.0:139  8277/smbd
# :::21        7668/vsftpd
```

#### Hands-on 3: Remove FTP server — find and disable the application listening on port 21 (his terminal)
```bash
netstat -plnt | grep 21             # :::21 ... 7668/vsftpd   (also matches 9421/smbd — grep matches the PID!)
lsof -i :21                         # vsftpd 7668 root 3u IPv6 ... TCP *:ftp (LISTEN)
systemctl list-units --type service | grep ftp     # vsftpd.service loaded active running vsftpd FTP server
systemctl status vsftpd             # CGroup: └─7668 /usr/sbin/vsftpd /etc/vsftpd.conf
systemctl stop vsftpd
systemctl status vsftpd             # inactive (dead) ... code=killed, signal=TERM
systemctl disable vsftpd            # Synchronizing state ... systemd-sysv-install disable vsftpd
netstat -plnt | grep 21             # only smbd lines left (PID 9421 contains "21")
lsof -i :21                         # nothing → port free ✅
```
> Exam pattern: port → `lsof -i :<port>` / `ss -plnt` → process → `systemctl list-units | grep` → `stop` + `disable` (or `apt remove`). If it's not a service: find binary via `ls -l /proc/<pid>/exe` and delete it.

#### Hands-on 4: Investigate Linux users
```bash
whoami
cat /etc/passwd                     # all users; shell /bin/bash vs /usr/sbin/nologin
grep -v nologin /etc/passwd         # users that can log in
ps aux | grep <user>                # what runs as that user
su ubuntu / sudo -i                 # switch user
id <user>; groups <user>            # sudo group membership?
deluser <user>; usermod -s /usr/sbin/nologin <user>   # remove / lock
```
> Least privilege on the host: no unneeded users, no unneeded sudo, services run as dedicated non-root users.

#### Section summary
- Attack surface
- Applications / services
- Network / ports
- Users / IAM

#### My lab — Topic 4 tasks 1–3: attack surface (Dec 8, cks-worker)

**Task 1 — Services**
```bash
systemctl list-units --type=service --state=running   # what runs now
systemctl disable --now ModemManager                  # stop + no start at boot
systemctl is-active ModemManager; systemctl is-enabled ModemManager   # proof: inactive / disabled
```
- `disable` also removed `dbus-org.freedesktop.ModemManager1.service` (D-Bus alias that could start it on demand).
- **Socket activation trap:** some services (snapd, docker…) have a `.socket` unit that restarts them → `systemctl disable --now snapd.socket` too.
- Strongest: `systemctl mask <svc>` (linked to /dev/null, nothing can start it; undo `unmask`).
- `is-enabled` → `not-found` = not installed (snapd is removed by the killer.sh setup script).

**Task 2 — Open ports: who → what binary → service or process → package**
```bash
ss -tlnp | grep 8888            # -t TCP -l listening -n numeric -p process (root)
lsof -i :8888                   # one port (the ':' matters; 'lsof -i 5951' = "unknown protocol")
ls -l /proc/<PID>/exe           # real binary (process name can lie, exe can't)
systemctl status <PID>          # which unit owns the PID (service) or a session scope (plain process)
dpkg -S python3.12              # which package owns the file (-S = search)
systemctl disable --now sys-monitor   # service → disable; plain process → kill <PID>; "remove it" → apt remove
```
- Reading `ss`: `0.0.0.0:` / `*:` = reachable from outside (attack surface); `127.0.0.1:` = localhost only.
- Practice setup used: a fake unit `sys-monitor.service` running `python3 -m http.server 8888`.

**My mistakes (Task 2):**
| Mistake | Lesson |
|---|---|
| `ls /proc/<PID>/root/usr/local/bin` → saw containerd → `systemctl stop containerd` 😬 | `/proc/<PID>/root` = the process's root FS. For a **host** process that's just the host `/` → irrelevant. Only useful for **container** processes. Stopping containerd breaks the node → `systemctl start containerd` |
| `systemctl status nc.openbsd` / `python3.12` | `systemctl status` takes a **unit name or PID**, not a binary name |
| `nc` started by hand isn't a service | Plain process → `kill <PID>` |
| `dpkg -S /usr/bin/nc.openbsd` → "no path found" | Ubuntu 24.04 merged-usr: dpkg recorded `/bin/...` → search by **file name**: `dpkg -S nc.openbsd` |
| `dpkg -i python3.12` | `-i` = **install** a .deb! `-S` search · `-l` list · `-r` remove · `-P` purge |
| `ls /proc/8888/exe` | `/proc/<PID>`, not the port number |

**Task 3 — Packages and users**
```bash
dpkg -l | grep telnet                 # ii = installed (check packages, telnet runs via inetd → no systemd unit)
apt purge -y inetutils-telnetd        # purge = remove + config files
apt autoremove --purge -y             # leftovers (inetutils-inetd …)
grep -vE 'nologin|false' /etc/passwd  # users with a login shell (grepping /bin/bash misses sh/zsh)
getent group sudo                     # sudo:x:27:ubuntu,backdoor → members after last ':'
id backdoor                           # one user's groups
usermod -L backdoor                   # lock password (= passwd -l, puts '!' before hash)
passwd -S backdoor                    # 2nd field: L = locked, P = usable password
usermod -s /usr/sbin/nologin backdoor # also blocks SSH-key logins
userdel -r backdoor                   # delete + home dir ("mail spool not found" = harmless)
id backdoor; getent group sudo        # proof: no such user / not in sudo
```
- **Trap:** `telnetd` was a *transitional dummy package* → purging it left the real server `inetutils-telnetd`. Always re-check `dpkg -l` after removing.
- `getent <db> <key>` queries the system databases (passwd, group, shadow, hosts) the way login does → also finds LDAP/AD users that `grep /etc/passwd` misses.

| Action | Lock | Unlock |
|---|---|---|
| Password login | `usermod -L` / `passwd -l` | `usermod -U` / `passwd -u` |
| Any login (also SSH keys) | `usermod -s /usr/sbin/nologin` | `usermod -s /bin/bash` |
| Expire account | `usermod -e 1` | `usermod -e ""` |

**Why remove telnet?** Telnet (1969) has **no encryption**: every keystroke incl. the password goes over TCP 23 as plain text → anyone on the path (same network, compromised switch, ARP spoofing) can read it. SSH first agrees on a secret key and encrypts everything, and the server proves its identity with its host key. Postcard (telnet) vs sealed letter (SSH). Demo: `tcpdump -A -i lo port 23` while `telnet localhost` → password visible. Same reason to remove FTP / plain HTTP.

**Task 4 — Kernel modules** (a module is code inside the running kernel — not a service, not a package)
```bash
modinfo sctp          # exists on this kernel? (EC2 aws kernel may need linux-modules-extra-$(uname -r))
lsmod | grep sctp     # loaded? 3rd column = use count
modprobe sctp         # load
modprobe -r sctp      # unload → "FATAL: Module sctp is in use" if use count > 0
echo -e "blacklist sctp\ninstall sctp /bin/false" > /etc/modprobe.d/sctp.conf
reboot                # in use → can't unload live → reboot
lsmod | grep sctp; modprobe sctp; echo "exit code: $?"
# modprobe: ERROR: ... Error running install command '/bin/false' for module sctp: retcode 1
# modprobe: ERROR: could not insert 'sctp': Invalid argument   ✅ blocked
```
| Line in `/etc/modprobe.d/*.conf` | Blocks auto-load | Blocks manual `modprobe` |
|---|---|---|
| `alias net-pf-X off` (Ubuntu's `blacklist-rare-network.conf`) | ✅ by protocol family | ❌ |
| `blacklist sctp` | ✅ by alias | ❌ |
| `install sctp /bin/false` | ✅ | ✅ |
- modprobe reads **every** `.conf` in `/etc/modprobe.d/` → file name doesn't matter. Exam: use the file the task names, else create your own (Ubuntu may overwrite its own files on upgrade).

---

🎓 **Course complete — Killer Shell CKS Full Course (11:06:39) fully documented.**

## 8. Domain 4 — Minimize Microservice Vulnerabilities
*Sections 8.6–8.8 are curriculum gap sections written from current docs (not in the video).*

### 8.0 Topic 6 review — lessons from my self-test (Dec 16)
| My answer / gap | Correct |
|---|---|
| `runAsNonRoot: false`, `readOnlyFileSystem`, `priviledged: false` | `runAsNonRoot: true` · **`readOnlyRootFilesystem: true`** · **`allowPrivilegeEscalation: false`** (privileged false is default) · `capabilities.drop: ["ALL"]` |
| CapEff/CapBnd "show if privileged" | `CapEff` = caps **active now** · `CapBnd` = **maximum** possible |
| Both `CapEff: 0` "because no privileged: true" | Because **both ran as uid 1000** → non-root gets no effective caps |
| `pod.security/kubernetes.io/enforce=restricted` · `enforce=warn` | Key prefix **`pod-security.kubernetes.io/`**, mode in the KEY: `.../enforce=baseline` (prod) · `.../warn=restricted` (dev). Existing pods not killed ✅ |
| env via `envFrom.secretRef ... value: token` | `envFrom` = ALL keys · one key = `env[].valueFrom.secretKeyRef: {name: api-key, key: token}` + `volumes[].secret.secretName` + `volumeMounts` |
| Who reads secrets: "root via etcd" | Also anyone who can **create pods** in the ns (mount it) · root on nodes running such pods · etcd **backups** |
| `k get secrets -A \| k replace -f` | **`k get secrets -A -o json \| k replace -f -`** |
| "check in etcd" | `etcdctl get /registry/secrets/<ns>/<name> \| hexdump -C \| head` → `k8s:enc:aescbc:v1:key1:` |
| Quota "can't write"; "pods without requests = don't use hard" | ResourceQuota `hard: {pods: "10", requests.cpu: "2"}` + **LimitRange `defaultRequest`** (quota on cpu → pods without requests are **rejected**) |
| rolebinding with `--clusterrole=admin` ✅ | — |
| Template ready "describe it" | `k get constrainttemplate <n> -o jsonpath='{.status.created}'` → `true` (Gatekeeper answers ✅) |
| RuntimeClass "can't write", protection missing | `apiVersion: node.k8s.io/v1, kind: RuntimeClass, handler: runsc` · protects vs **kernel exploits / container escapes** · cost ✅ |
| `--set encryption.enable=true` | **`encryption.enabled=true`** (`enable` silently ignored!) + `rollout restart ds/cilium` |
| Not encrypted: "service to service" | Services are pods → cross-node **is** encrypted. Missing is **identity** (nodes authenticated, not apps — that's Istio mTLS) |

```yaml
# securityContext (container)
securityContext:
  runAsNonRoot: true
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
---
# Secret as files + one key as env
spec:
  volumes:
  - name: api
    secret:
      secretName: api-key
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: api
      mountPath: /etc/api
      readOnly: true
    env:
    - name: TOKEN
      valueFrom:
        secretKeyRef:
          name: api-key
          key: token
---
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources: ["secrets"]
  providers:
  - aescbc:
      keys:
      - name: key1
        secret: <base64 32 bytes>
  - identity: {}
---
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
```

**Score:** 1 correct (Q6), 5 partial, 2 wrong (Q1, Q3). Second review in a row where **writing YAML from memory** is the gap.
**Fix (open-docs exam):** know the docs page per object — securityContext → "Configure a Security Context for a Pod" · Secrets → "Secrets" / "Distribute Credentials Securely Using Secrets" · encryption → "Encrypting Confidential Data at Rest" · quota → "Resource Quotas" · LimitRange → "Limit Ranges" · RuntimeClass → "Runtime Class" · PSS labels → "Enforce Pod Security Standards with Namespace Labels". **Copy, then adapt** — don't type from scratch. Drill under time pressure with killer.sh.

### 8.1 Manage Kubernetes Secrets

#### Concept
- Overview
- Create Secure Secret scenario
- Hack some Secrets 😈

#### Introduction to K8s Secrets
```
CODE   ──► git ──► API server ──► kubelet ──► Application POD
SECRET ──────────► API server ──► kubelet ──► Application POD
```
- Code goes through git/CI. **Secrets must not**: they go to the API server separately, and the kubelet injects them into the pod at runtime.
- Secret = a small amount of sensitive data (password, token, key). Decoupled from the pod spec and image.

#### Simple Secret scenario (hands-on)
`secret1` → **mounted as a file**, `secret2` → **env var**, both used in one pod.
```bash
k create secret generic secret1 --from-literal user=admin
k create secret generic secret2 --from-literal pass=12345678
k run pod --image=nginx -o yaml --dry-run=client > pod.yaml
```
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod
spec:
  containers:
  - name: pod
    image: nginx
    env:
    - name: PASSWORD
      valueFrom:
        secretKeyRef:
          name: secret2
          key: pass
    volumeMounts:
    - name: secret1
      mountPath: /etc/secret1
      readOnly: true
  volumes:
  - name: secret1
    secret:
      secretName: secret1
```
```bash
k -f pod.yaml create
k exec pod -- env | grep PASSWORD          # 12345678
k exec pod -- mount | grep secret1         # tmpfs on /etc/secret1 (ro)
k exec pod -- cat /etc/secret1/user        # admin
```
Shortcut: `k set env pod/<name> --from=secret/secret2 --dry-run=client -o yaml`

#### Hack 1: Secrets via the container runtime (node access)
Anyone with **root on the node** can read every secret used by pods on that node, **without any k8s permissions**.

*Diagram: NODE (kubelet + containerd) ↔ CONTROLPLANE (API server ↔ etcd with secret1, secret2)*

```bash
# on the worker node
crictl ps | grep pod                              # container id, e.g. bf4ba44613d63
crictl inspect bf4ba44613d63 | vim -              # full container config as JSON
```
In the `crictl inspect` output you can find:
- **env vars** → `PASSWORD=12345678` (secret2 in plain text!)
- **mounts** → `"containerPath": "/etc/secret1"`, `"hostPath": "/var/lib/kubelet/pods/<uid>/volumes/kubernetes.io~secret/secret1"`
- the SA token mount `/var/run/secrets/kubernetes.io/serviceaccount` → `.../kubernetes.io~projected/kube-api-access-xxxx`
- `"info": { "pid": 9467, "runtimeType": "io.containerd.runc.v2", ... }`

Read the mounted secret through `/proc`:
```bash
ps aux | grep 9467                                # nginx: master process
ls /proc/9467/root/                               # container's root filesystem
find /proc/9467/root/etc/secret1
cat /proc/9467/root/etc/secret1/user              # admin
# or directly from the kubelet volume dir:
cat /var/lib/kubelet/pods/<uid>/volumes/kubernetes.io~secret/secret1/user
```
> In the video this is shown with Docker (`docker inspect`). With containerd, use `crictl inspect`. Same idea.

#### Hack 2: Secrets via etcd (control plane access)
Secrets are stored **unencrypted (just base64) in etcd by default**. Anyone with etcd access can read them all.

*Diagram: KUBELET + docker (WORKER) ↔ API SERVER ↔ etcd with secret1, secret2 (MASTER)*

```bash
# etcdctl needs the apiserver's etcd client certs (find them in the apiserver manifest)
grep etcd /etc/kubernetes/manifests/kube-apiserver.yaml
ETCDCTL_API=3 etcdctl --cert /etc/kubernetes/pki/apiserver-etcd-client.crt --key /etc/kubernetes/pki/apiserver-etcd-client.key --cacert /etc/kubernetes/pki/etcd/ca.crt endpoint health
ETCDCTL_API=3 etcdctl --cert /etc/kubernetes/pki/apiserver-etcd-client.crt --key /etc/kubernetes/pki/apiserver-etcd-client.key --cacert /etc/kubernetes/pki/etcd/ca.crt get /registry/secrets/default/secret2
# → value 12345678 readable in plain text
```
Key path format: `/registry/<resource>/<namespace>/<name>`

#### Encrypt etcd: EncryptionConfiguration
*Diagram: API SERVER encrypts/decrypts → etcd stores only ciphertext (MASTER).*
The apiserver encrypts before writing to etcd. Flag: `--encryption-provider-config`

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources:
  - secrets
  providers:
  - identity: {}
  - aesgcm:
      keys:
      - name: key1
        secret: c2VjcmV0IGlzIHNlY3VyZQ==
      - name: key2
        secret: dGhpcyBpcyBwYXNzd29yZA==
  - aescbc:
      keys:
      - name: key1
        secret: c2VjcmV0IGlzIHNlY3VyZQ==
      - name: key2
        secret: dGhpcyBpcyBwYXNzd29yZA==
```
**In order!** The **first provider is used for encryption on save.** All providers are tried in order when reading.
- `identity` first (as above) → new secrets are saved **unencrypted**, but encrypted ones can still be read.

| Goal | Provider order | Then |
|---|---|---|
| **Encrypt all secrets** | `aesgcm`/`aescbc` first, `identity: {}` last | `kubectl get secrets --all-namespaces -o json \| kubectl replace -f -` |
| **Decrypt all secrets** | `identity: {}` first, `aescbc` (old key) after | same `replace` command |

#### Hands-on: Encrypt Secrets in etcd at rest and test it
Encrypt all existing secrets using **aescbc** and a password of our choice.
```bash
mkdir -p /etc/kubernetes/etcd
echo -n passwordpassword | base64          # 16 chars → valid key (16, 24 or 32 bytes)
# better: head -c 32 /dev/urandom | base64
```
```yaml
# /etc/kubernetes/etcd/ec.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources:
  - secrets
  providers:
  - aescbc:
      keys:
      - name: key1
        secret: cGFzc3dvcmRwYXNzd29yZA==
  - identity: {}
```
apiserver manifest: flag `--encryption-provider-config=/etc/kubernetes/etcd/ec.yaml` **+ volumeMount + hostPath volume** (see 8.x).
```bash
k create secret generic very-secure --from-literal cc=1234
ETCDCTL_API=3 etcdctl <certs> get /registry/secrets/default/very-secure      # → k8s:enc:aescbc:v1:key1:...  (ciphertext)
k get secret very-secure -o yaml                                             # still readable via API ✅
k get secrets -A -o json | k replace -f -                                    # encrypt all existing ones
```

#### Video troubleshooting: apiserver won't start after adding the config
```bash
ps aux | grep apiserver                    # nothing → apiserver not running
cd /var/log/pods/ && ls                    # kube-system_kube-apiserver-cks-master_<uid>/
tail -f kube-system_kube-apiserver-cks-master_<uid>/kube-apiserver/2.log
```
```
Error: error while parsing encryption provider configuration file "/etc/kubernetes/etcd/ec.yaml":
resources[0].providers[0].aescbc.keys[0].secret: Invalid value: "REDACTED":
secret is not of the expected length, got 8, expected one of [16 24 32]
```
> **aescbc/aesgcm keys must decode to 16, 24 or 32 bytes.** `echo -n password | base64` = 8 bytes → invalid. Use `passwordpassword` (16) or `head -c 32 /dev/urandom | base64`.
> When the apiserver is down, kubectl is useless. Use `/var/log/pods/` or `crictl logs`.

#### K8s Secret risks (from the k8s docs)
- Secret data is stored in **etcd**, so:
  - Admins should enable **encryption at rest** (v1.13+).
  - Admins should **limit access to etcd** to admin users.
  - Admins may want to wipe/shred disks used by etcd when they're no longer in use.
  - With etcd in a cluster, use **TLS for etcd peer-to-peer** communication.
- A secret in a manifest (JSON/YAML) is only **base64**. Sharing it or checking it into a repo = compromised. **Base64 is not encryption.**
- Applications still need to protect the value after reading it (don't log it, don't send it to untrusted parties).
- Anyone who can **create a pod** in a namespace can mount (and read) any secret in that namespace.
- Root on a node = all secrets used by pods on that node (Hack 1).

#### Why do we even have ConfigMaps and Secrets?
- **ConfigMaps should stay as they are** (non-sensitive config). ⚠️ Don't encrypt them; see my incident in 8.x.
- **For Secrets, more secure ways can be implemented:**
  - Encryption at rest with a **KMS provider** (external key management, e.g. HashiCorp Vault, AWS KMS, Azure Key Vault):
```yaml
providers:
- kms:
    name: myKmsPlugin
    endpoint: unix:///tmp/socketfile.sock
    cachesize: 100
    timeout: 3s
- identity: {}
```
  - External secret stores: HashiCorp Vault, External Secrets Operator, Secrets Store CSI driver.

#### Section summary
- What are Secrets?
- Deploying and using Secrets
- Hacking Secrets (etcd and docker/containerd)
- How Secrets are stored (encrypted)

*"How secret are your most secret secrets?"*

#### My lab — Topic 6 task 3: Secrets as env + files (Dec 14)
```bash
k create secret generic db-creds --from-literal=user=admin --from-literal=pass='S3cret!'   # SINGLE quotes: ! = bash history expansion
```
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-pod
spec:
  volumes:
  - name: secret-volume
    secret:
      secretName: db-creds
  containers:
  - name: secret-pod
    image: busybox
    command: ["sleep", "3600"]
    volumeMounts:
    - name: secret-volume
      mountPath: /etc/creds
      readOnly: true
    env:
    - name: DB_PASS
      valueFrom:
        secretKeyRef:
          name: db-creds
          key: pass
```
```bash
k exec secret-pod -- sh -c 'echo $DB_PASS; cat /etc/creds/user; ls -l /etc/creds'   # single quotes → $ expands INSIDE the pod
k get secret db-creds -o jsonpath='{.data.pass}' | base64 -d                          # decode from the API
grep -a 'S3cret!' /var/lib/etcd/member/snap/db                                        # passS3cret! ×2 → plain text in etcd
```
- 2 hits in etcd = old **revisions** kept until compaction.
- I named the pod `pod` instead of `secret-pod` (3rd naming slip!) → copy names from the task.

**Base64 = encoding, not encryption.** Who can read a Secret:
| Who | How |
|---|---|
| `get`/`list` on secrets in the ns | `k get secret -o yaml` (**RBAC**) |
| anyone who can **create pods** in the ns | mount any secret of that ns into their own pod — often forgotten |
| root on a node | `/proc/<PID>/environ`, mounted files of pods on that node |
| access to **etcd** or its **backups** | plain text |
**Protection:** RBAC least privilege (secrets + pods create/exec) · **encryption at rest** · restrict node access · files instead of env (env leaks to logs/crash dumps/children) · external stores (Vault, cloud KMS).

#### My lab — Topic 6 task 4: etcd encryption at rest — clean run (Dec 14)
```bash
cp /etc/kubernetes/manifests/kube-apiserver.yaml ~/apiserver-before-enc.yaml   # backup first
head -c 32 /dev/urandom | base64                                              # 32-byte key
```
`/etc/kubernetes/enc/enc.yaml`:
```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets                 # ONLY secrets (configmaps broke my cluster last time)
    providers:
      - aescbc:                 # FIRST provider = used for WRITING
          keys:
            - name: key1
              secret: <base64 32-byte key>
      - identity: {}            # fallback = still READ old plain-text values
```
apiserver: `- --encryption-provider-config=/etc/kubernetes/enc/enc.yaml` + volumeMount `/etc/kubernetes/enc` (readOnly) + hostPath `DirectoryOrCreate`.

**Verify with etcdctl, not by grepping the db file:**
```bash
k create secret generic enc-test --from-literal=x=encrypted-now
ETCDCTL_API=3 etcdctl --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key get /registry/secrets/default/enc-test | hexdump -C | head -5
# |/registry/secret|s/default/enc-te|st.k8s:enc:aescb|c:v1:key1:]i....|   ✅
k get secrets -A -o json | k replace -f -       # re-write ALL existing secrets → encrypted
# same etcdctl for db-creds → k8s:enc:aescbc:v1:key1: ✅
k get secret db-creds -o jsonpath='{.data.pass}' | base64 -d   # API still returns S3cret! (decrypted)
```
- `apt install -y etcd-client` if etcdctl is missing.
- **Grepping `/var/lib/etcd/member/snap/db` is misleading:** my "gibberish" hit was the stored **Pod** that references `db-creds` (`"kind":"Pod"`, `secretKeyRef`), not the secret. And etcd keeps **old revisions** → old plain-text copies stay in the file until compaction. etcdctl shows only the **current** value of one key.
- Encryption only applies on **write** → existing secrets stay plain text until rewritten (`k replace`).

**Prefix `k8s:enc:aescbc:v1:key1:`** = encrypted by k8s · provider · format version · **key name** (tells the apiserver which key decrypts it → key rotation) · rest = ciphertext.
> Key is plain text in `enc.yaml` on the master → root there can decrypt everything. Production: **KMS provider** (external key service) instead of aescbc.

---

### 8.2 Container Runtime Sandboxes

#### Concept
- Technical overview
- Break out of a container
- gVisor and Kata Containers
- OCI and containerd

#### "Containers are not contained"
Just because it runs in a container doesn't mean it's more protected.

#### Technical overview: containers / Docker
```
[App1 Process]   [App2 Process]   [App3 Process]
 KERNEL GROUP     KERNEL GROUP     KERNEL GROUP
════════════════════ Kernel ═══════════════════  ← SHARED
              OPERATING SYSTEM
```
- All containers share **one host kernel**. A process that exploits a kernel bug from App1 can reach App2 (red arrows in the slide).

#### Technical overview: sandbox
Sandbox?
- Playground when implementing an API
- Simulated testing environment
- Development server
- **Security layer to reduce attack surface** ← the CKS meaning

#### Containers and system calls
```
User Space    [App1] [App2]
              [SANDBOX] [SANDBOX]   ← sandbox for every container
              [System Calls]
Kernel Space  [Kernel]
              [Hardware]
```
The sandbox sits between the container and the kernel and intercepts/filters syscalls, so the app never talks to the real kernel directly.

#### Sandboxes don't come for free
- More resources needed
- Might be better for smaller containers
- Not good for syscall-heavy workloads
- No direct access to hardware

#### Hands-on: Why even sandbox? Contact the Linux kernel from inside a container
```bash
k run pod --image=nginx
k exec pod -it -- bash
uname -r                  # 5.4.0-1028-gcp  ← SAME as the host kernel!
exit
uname -r                  # 5.4.0-1028-gcp (on the node)
strace uname -r           # shows the syscall: uname({sysname="Linux", ...})
```
→ The container calls the **host kernel directly**.

**Dirty Cow** (CVE-2016-5195): a Linux kernel privilege-escalation bug. Exploitable **from inside a container** because the kernel is shared → container breakout to root on the host. That's why sandboxes exist.

#### OCI — Open Container Initiative
- Linux Foundation project to design **open standards** for virtualization.
- **Specification:** runtime, image, distribution.
- **Runtime:** `runc` (the container runtime that implements their spec).

```
dockerInc/docker ─use─► moby/moby ─use─► containerd/containerd ─use─► oci/runc ─► oci/runc/libcontainer
                                                                         ▲
                                           oci/runtime-spec ──impl──────┘
```
- Kubernetes (kubelet) → **CRI** → containerd → **OCI runtime** (`runc` by default, or `runsc` / `kata-runtime`).
- Because of these standards, you can swap `runc` for a sandboxed runtime **per pod**.

#### Kubernetes runtimes and CRI (Container Runtime Interface)
**Early days:** `kubelet → dockershim → dockerd → containerd → runc`. Kubelet could only talk to Docker. containerd is a CNCF project; runc follows the OCI spec.

**Today, with CRI:** the kubelet talks to **any** CRI-compatible runtime.
```
                          kubelet
   ┌──────────┬──────────┬──────┴─────┬──────────────┐
dockershim  cri-containerd  cri-o   containerd     singularity-cri
   │            │            │          │                │
 dockerd    containerd     runc     Shim API         singularity
 containerd   runc                 ┌───┼────────┐
 runc                            Kata Firecracker gVisor
```
- Choosing the runtime for the whole node: `kubelet --container-runtime-endpoint` (e.g. `unix:///run/containerd/containerd.sock`).
- Choosing it **per pod**: **RuntimeClass** (or annotations, in older setups).
- dockershim was **removed in k8s 1.24**. Docker images still run fine, because they're OCI images.

#### Kata Containers
- Strong separation layer.
- Runs **every container in its own private VM** (hypervisor based).
- **QEMU** as default. It needs virtualisation, like **nested virtualisation in the cloud** (often not available on EC2/GCE).
```
[VM: Process A | Namespaces | Linux Kernel A]  [VM: Process B | ... | Kernel B]  [VM: Process C | ... | Kernel C]
[Hardware Virtualization]                      [Hardware Virtualization]          [Hardware Virtualization]
══════════════════════════════════ Host Linux Kernel ══════════════════════════════════
           Additional isolation with a lightweight VM and individual kernels
```

#### gVisor — user-space kernel for containers
- Another layer of separation.
- **NOT** hypervisor/VM based.
- Simulates kernel syscalls with limited functionality.
- Runs in userspace, separated from the Linux kernel.
- Runtime is called **`runsc`**.
```
Application
──── System Calls ────
gVisor                 ← independent (user-space) kernel
──── Limited System Calls ────   ← virtualization-based strong isolation
Host Kernel
──── Hardware ────
```

#### Sandbox runtimes
| | **gVisor** (`runsc`, Google) | **Kata Containers** |
|---|---|---|
| How | **User-space kernel** written in Go. Intercepts syscalls and implements them itself | Each container runs in its **own lightweight VM** (own kernel, hypervisor) |
| Isolation | Strong (limited syscalls reach the host) | Strongest (hardware virtualization) |
| Needs | Nothing special | Nested virtualization / KVM, so often not possible on cloud VMs |
| Overhead | Syscall-heavy apps are slower | VM boot and memory overhead |

#### Hands-on: RuntimeClasses
Create and use a RuntimeClass for runtime `runsc` (gVisor).

*Installation of gVisor/runsc with containerd:* Worker node → KUBELET → containerd → `runc` (default) **or** `runsc (gvisor)`.

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc            # must match the runtime name in the containerd config
---
apiVersion: v1
kind: Pod
metadata:
  name: gvisor
spec:
  runtimeClassName: gvisor
  containers:
  - name: gvisor
    image: nginx
```
```bash
k get runtimeclass
k exec gvisor -- dmesg | head -3       # "Starting gVisor..." → sandboxed
k exec gvisor -- uname -r              # fake gVisor kernel, ≠ node kernel
```
Install and troubleshooting on my cluster (old runsc, cgroups v2, `hash -r`) → see **8.y** below.

> 💡 containerd shows the runtime per container: `crictl inspect <id> | grep runtimeType` → `io.containerd.runsc.v1` vs `io.containerd.runc.v2`.

#### Section summary
- Container sandboxes
- containerd
- kata-containers (VM)
- gVisor/runsc (kernel)
- k8s runtimes (CRI, RuntimeClass)

*"crictl rmp the-end"* 😄

#### My lab — Topic 6 task 7: gVisor / RuntimeClass, clean run (Dec 15)
**Same trap again:** `OCI runtime create failed: creating container: cgroups V2 is not yet supported. Enable cgroups V1 and retry` → **old runsc (2021)** in `/usr/local/bin`. Ubuntu 24.04 = cgroups v2 only → replace runsc, don't switch the kernel to v1:
```bash
which -a runsc containerd-shim-runsc-v1; runsc --version          # old copies in /usr/local/bin
rm -f /usr/local/bin/runsc /usr/local/bin/containerd-shim-runsc-v1
curl -fsSL https://gvisor.dev/archive.key | gpg --dearmor -o /usr/share/keyrings/gvisor-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/gvisor-archive-keyring.gpg] https://storage.googleapis.com/gvisor/releases release main" > /etc/apt/sources.list.d/gvisor.list
apt-get update && apt-get install -y runsc
hash -r; which -a runsc; runsc --version                           # /usr/bin only, current release
systemctl restart containerd
```
containerd needs the handler in `/etc/containerd/config.toml` (`[...containerd.runtimes.runsc]` with `runtime_type = "io.containerd.runsc.v1"`).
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
  nodeName: cks-worker      # runsc installed only there
  runtimeClassName: gvisor
  containers:
  - name: sandboxed
    image: nginx
```
```bash
k exec sandboxed -- uname -r      # 4.19.0-gvisor
uname -r                          # (worker) 7.0.0-1021-aws
k exec sandboxed -- dmesg         # Starting gVisor... Checking naughty and nice process list... Reticulating splines... Ready!
```
- **`uname -r` = kernel release** answering the syscalls. Normal container = **no own kernel**, shares the host's (would show `7.0.0-1021-aws`). gVisor: syscalls go to the **Sentry** (user-space kernel in Go, pretends to be 4.19); only gVisor talks to the real kernel via a small filtered set.
- `dmesg` = gVisor's joke boot log (a real kernel shows hardware/driver messages).

**Protects against:** kernel exploits / container escapes (Dirty Pipe, Dirty COW…) → attacker only reaches gVisor's kernel; needs a 2nd bug to get out → host-kernel **attack surface** shrinks.
**Costs (my answer "nothing" was wrong):**
| Cost | Why |
|---|---|
| Performance | every syscall handled in user space → syscall/IO/network-heavy apps slower |
| Compatibility | not all syscalls / `/proc` features → some apps (DBs, eBPF tools) don't run |
| Memory | own Sentry process per pod |
| Features | GPU, hostNetwork, some volumes limited |
→ use **selectively** for **untrusted** workloads (user code, multi-tenant, CI runners). Alternative: **Kata Containers** = lightweight VM per pod (stronger, even more costly).

---

### 8.3 OS Level Security Domains

#### Concept
- Security Contexts
- Pod Security Policies (⚠️ removed in v1.25, see below)
- Scenarios

#### Security Contexts
Define privilege and access control for a Pod/Container:
- userID and groupID
- Run privileged or unprivileged
- Linux capabilities

```yaml
spec:
  volumes:
  - name: vol
    emptyDir: {}
  securityContext:          # ← Pod level (all containers)
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  containers:
  - command: ["sh", "-c", "sleep 1d"]
    image: busybox
    name: my-pod
    securityContext:        # ← Container level (overrides pod level)
      runAsUser: 0
```
```
/ $ id
uid=1000  gid=3000  groups=2000
     │        │           └─ fsGroup     = supplementary group id (owns mounted volumes)
     │        └─ runAsGroup = main group id
     └─ runAsUser = user id
```
> Pod-level fields apply to all containers. Container-level fields win if both are set. `capabilities`, `privileged`, `allowPrivilegeEscalation` and `readOnlyRootFilesystem` exist **only** at container level.

#### Hands-on 1: Security Contexts & UID/GID
Change the user and group under which the container processes are running.
```bash
k run pod --image=busybox --command -o yaml --dry-run=client -- sh -c 'sleep 1d' > pod.yaml
# add spec.securityContext: runAsUser 1000, runAsGroup 3000
k -f pod.yaml create
k exec -it pod -- sh
id                          # uid=1000 gid=3000
touch test                  # Permission denied (/ is owned by root)
cd /tmp && touch test && ls -lh   # works: owned by 1000:3000
```

#### Hands-on 2: Force container to run as non-root
```yaml
    securityContext:
      runAsNonRoot: true
```
- Image runs as root and no `runAsUser` is set → pod fails with `CreateContainerConfigError: container has runAsNonRoot and image will run as root`.
- Fix: also set `runAsUser: 1000` (pod or container level).

#### Privileged containers
- By default, Docker containers run **"unprivileged"**.
- You can run them as privileged to:
  - access all devices,
  - run the Docker daemon inside a container (`docker run --privileged`).
- **Privileged means that container user 0 (root) is directly mapped to host user 0 (root).**
- By default in Kubernetes, containers are **not** running privileged.
```yaml
    securityContext:
      privileged: true
```

#### Hands-on 3: Enable privileged and test using sysctl (his terminal)
```bash
k exec -it pod -- sh
/ # sysctl kernel.hostname=attacker
sysctl: error setting key 'kernel.hostname': Read-only file system     # not privileged
/ # id
uid=0(root) gid=0(root) groups=10(wheel)                              # root, but still blocked!

# set securityContext.privileged: true, recreate:
k -f pod.yaml delete --force --grace-period 0 && k -f pod.yaml create
k exec -it pod -- sh
/ # sysctl kernel.hostname=attacker
kernel.hostname = attacker                                             # ✅ kernel setting changed
```
> Key point: being **root inside a container ≠ privileged**. Without `privileged`, root is still restricted (read-only `/proc/sys`, limited capabilities).

#### PrivilegeEscalation
| **Privileged** | **PrivilegeEscalation** |
|---|---|
| Container user 0 (root) is directly mapped to host user 0 (root) | Controls whether a process can gain **more privileges than its parent** process |

- **By default, Kubernetes allows PrivilegeEscalation.**
```yaml
    securityContext:
      allowPrivilegeEscalation: false
```

#### Hands-on 4: Disable PrivilegeEscalation (his terminal)
```bash
k exec -it pod -- sh
/ # cat /proc/1/status | grep NoNewPrivs
NoNewPrivs:     0     # escalation allowed (default)
# set allowPrivilegeEscalation: false, recreate pod
NoNewPrivs:     1     # escalation blocked ✅
```
`/proc/1/status` also shows `CapEff` (effective capabilities, decode with `capsh --decode=<hex>`) and `Seccomp` (0 = disabled, 2 = filter).

#### Pod Security Policies → Pod Security Admission (2026 note)
> ⚠️ The video covers **PodSecurityPolicy (PSP)**. PSP was deprecated in 1.21 and **removed in 1.25**. Its replacement is **Pod Security Admission (PSA)**, which is built in and enabled by default.

PSA works with **namespace labels** and three levels: `privileged` (no restrictions) → `baseline` (blocks known escalations like privileged and hostPath) → `restricted` (non-root, drop ALL caps, seccomp, no escalation).
```bash
k label ns team-a pod-security.kubernetes.io/enforce=baseline        # reject violating pods
k label ns team-a pod-security.kubernetes.io/warn=restricted         # warn only
k label ns team-a pod-security.kubernetes.io/audit=restricted        # audit log only
k -n team-a run p --image=nginx --privileged                         # → Error: violates PodSecurity "baseline:latest"
```
> ⚠️ PSA only checks pods **at creation**. Existing pods keep running. Delete and recreate them (or `rollout restart` the deployment) to see the violation.

A pod that passes `restricted`:
```yaml
spec:
  securityContext:
    runAsNonRoot: true
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: app
    image: nginx
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
```

#### My lab — Topic 6 task 1: securityContext + capabilities (Dec 14)
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sec-pod
spec:
  securityContext:              # pod level
    runAsUser: 1000
    runAsGroup: 3000
    runAsNonRoot: true
  containers:
  - name: sec-pod
    image: busybox
    command: ["sleep", "3600"]
    securityContext:            # container level
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
---
apiVersion: v1
kind: Pod
metadata:
  name: priv-pod
spec:                           # NO runAsUser → runs as root
  containers:
  - name: priv-pod
    image: busybox
    command: ["sleep", "3600"]
    securityContext:
      privileged: true
```
```bash
k exec sec-pod -- id                          # uid=1000 gid=3000 groups=3000
k exec sec-pod -- touch /test                 # Permission denied (not root)
k exec sec-pod -- grep Cap /proc/1/status
k exec priv-pod -- grep Cap /proc/1/status
capsh --decode=a80425fb                       # hex → capability names (apt install libcap2-bin)
```
| | sec-pod (drop ALL) | default root container | priv-pod (privileged) |
|---|---|---|---|
| `CapBnd` | `0000000000000000` | `00000000a80425fb` (14 caps) | `000001ffffffffff` (all) |
| `CapEff` | `0000000000000000` | `a80425fb` | `000001ffffffffff` |
- `CapEff` = active now · `CapPrm` = may activate · `CapBnd` = upper limit for process + children · `CapInh`/`CapAmb` = passed through execve (rarely matters). **Read `CapEff` + `CapBnd`.**

**My mistakes:**
| Mistake | Lesson |
|---|---|
| "priv" pod had `allowPrivilegeEscalation: true` + `drop: []` but no `privileged: true` | Different fields. Privileged = `securityContext.privileged: true` |
| Both pods `runAsUser: 1000` → both `CapEff: 0` | **Non-root processes get no effective caps** regardless → test caps as root |
| sec-pod `CapBnd: a80425fb` | = containerd default → drop ALL wasn't applied. With drop ALL → `CapBnd: 0` |
| Named it `pri-pod` | Task said `priv-pod` → exact names |

**`privileged: true` = almost root on the node:** all capabilities (`CAP_SYS_ADMIN`, `CAP_NET_ADMIN`, `CAP_SYS_MODULE`…) · all host devices in `/dev` (mount the node's disk) · no seccomp, no AppArmor · `/proc`, `/sys` writable → load kernel modules, escape the container. PSS **baseline** already forbids it.

---

### 8.4 mTLS — Mutual TLS

#### Concept
- mTLS / pod-to-pod communication
- Service meshes
- Scenarios

#### mTLS — Mutual TLS
- Mutual authentication.
- Two-way (bilateral) authentication.
- Two parties authenticating each other at the same time.

#### K8s pod-to-pod communication
```
Request ──https──► [🔒 Ingress] ──► pod1 🔒 ─── pod2 🔒
                                     │  ╲     ╱  │
                                    pod4 🔒 ── pod3 🔒          😈 attacker inside the cluster
```
- By default, pod-to-pod traffic is **unencrypted**, and TLS usually terminates at the Ingress.
- If an attacker gets into the cluster, they can **intercept/sniff traffic between pods**.
- mTLS: **every pod** encrypts and authenticates its traffic.

#### mTLS between pods
```
                       CA
          pod1 [app 🔒] ⇄ [🔒 app] pod2
     client cert + server cert   server cert + client cert
                Rotate!
```
- Each app needs a **client cert** (to call others) and a **server cert** (to be called), all signed by a shared **CA**.
- Certs must be **rotated** regularly → painful to do inside every app.

#### ServiceMesh / Proxy
```
pod1 [app ↓ proxy 🔒] ────────► [🔒 proxy ↑ app] pod2
       ▲
 Service Mesh (external manager): CA + certs
```
- A **proxy sidecar** in every pod handles TLS. The app itself talks plain HTTP to localhost.
- A **service mesh** (Istio, Linkerd) manages the CA and issues/rotates the certs automatically.
- **iptables rules route traffic via the proxy**:
  - like by initContainer,
  - **needs the `NET_ADMIN` capability**.
- Alternative (current curriculum): **Cilium** with transparent encryption (WireGuard/IPsec), no sidecars.

#### Hands-on: Create a proxy sidecar with NET_ADMIN capability (his YAML)
```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: app
  name: app
spec:
  containers:
  - command:
    - sh
    - -c
    - ping google.com
    image: bash
    name: app
  - name: proxy
    image: ubuntu
    command:
    - sh
    - -c
    - 'apt-get update && apt-get install iptables -y && iptables -L && sleep 1d'
    securityContext:
      capabilities:
        add: ["NET_ADMIN"]
  dnsPolicy: ClusterFirst
  restartPolicy: Always
```
```bash
k -f app.yaml create
k logs app -c proxy          # iptables -L output → works
# without NET_ADMIN: "iptables: Permission denied (you must be root)" / "can't initialize iptables table"
```
> Capabilities are per container, so the `app` container still has no `NET_ADMIN`.

#### Section summary
- mTLS
- Pod-to-pod communication
- Create sidecar proxy
- `NET_ADMIN` capability

> **Cluster Reset:** every new section works with a fresh cluster.

---

### 8.5 Open Policy Agent (OPA) / Gatekeeper

#### Concept
- Introduction to OPA and Gatekeeper
- Enforce labels
- Enforce pod replica count

#### Request workflow (recap)
`Human user / Pod (SA)` → **1 Authentication** ("who are you?") → **2 Authorization** ("are you allowed to create pods?") → **3 Admission Control** ("has the pod all required labels?") → **4** etcd.
→ OPA Gatekeeper plugs in at step **3** as a validating (and mutating) **admission webhook**.

#### OPA — Open Policy Agent
> "The Open Policy Agent (OPA) is an open source, general-purpose policy engine that enables unified, context-aware policy enforcement across the entire stack."

- Not Kubernetes specific.
- Easy implementation of policies (**Rego** language).
- Works with JSON/YAML.
- In K8s it uses **Admission Controllers**.
- Does not know concepts like pods or deployments.

#### OPA Gatekeeper
- Provides **K8s CRDs** (Custom Resource Definitions) on top of OPA, so policies are k8s objects.
```
ConstraintTemplate  (apiVersion: templates.gatekeeper.sh/v1, kind: ConstraintTemplate, name: k8srequiredlabels)
   "search for necessary labels"  → contains the Rego + creates a new CRD kind: K8sRequiredLabels
        │                                   │
        ▼                                   ▼
Constraint (kind: K8sRequiredLabels)   Constraint (kind: K8sRequiredLabels)
 "Pods must have label X"               "Namespaces must have label Y"
```

#### Hands-on 1: Install OPA Gatekeeper
```bash
# make sure no other admission plugins interfere (course: only NodeRestriction)
grep admission /etc/kubernetes/manifests/kube-apiserver.yaml
kubectl apply -f https://raw.githubusercontent.com/open-policy-agent/gatekeeper/v3.18.0/deploy/gatekeeper.yaml
k -n gatekeeper-system get pod,svc
k get crd | grep gatekeeper
k get validatingwebhookconfigurations
```
> Check the latest release tag on GitHub (`open-policy-agent/gatekeeper`). The course repo pins an old version.

#### Hands-on 2: Deny All — Approve All policy
Course files: `cks-course-environment/course-content/opa/deny-all/`
```yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: k8salwaysdeny
spec:
  crd:
    spec:
      names:
        kind: K8sAlwaysDeny
      validation:
        openAPIV3Schema:
          properties:
            message:
              type: string
  targets:
  - target: admission.k8s.gatekeeper.sh
    rego: |
      package k8salwaysdeny
      violation[{"msg": msg}] {
        1 > 0                                  # always true → always violation
        msg := input.parameters.message
      }
---
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sAlwaysDeny
metadata:
  name: pod-always-deny
spec:
  match:
    kinds:
    - apiGroups: [""]
      kinds: ["Pod"]
  parameters:
    message: "ACCESS DENIED!"
```
```bash
k get constrainttemplates
k get k8salwaysdeny
k run pod --image=nginx       # Error from server (Forbidden): admission webhook "validation.gatekeeper.sh" denied the request: [pod-always-deny] ACCESS DENIED!
k describe k8salwaysdeny pod-always-deny     # shows "Total Violations" by EXISTING resources (audit)
```
Change the rule to `1 > 2` (never true) → **approve all**: pods can be created again.

His live edit (video uses `templates.gatekeeper.sh/v1beta1`; current Gatekeeper uses `v1`, both work):
```rego
violation[{"msg": msg}] {
  1 > 0 # true
  1 > 2 # false      ← adding this line makes the whole rule false → no violation → approve all
  msg := input.parameters.message
}
```
> A Rego rule produces a violation only if **all** lines inside it are true (implicit AND).

#### Hands-on 3: Enforce namespace/pod labels
Course files: `course-content/opa/namespace-labels/`. Library: `open-policy-agent/gatekeeper-library` → `requiredlabels`.
```yaml
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredLabels
metadata:
  name: ns-must-have-cks
spec:
  match:
    kinds:
    - apiGroups: [""]
      kinds: ["Namespace"]
  parameters:
    labels: ["cks"]
```
```bash
k create ns test              # denied: you must provide labels: {"cks"}
k create ns test --dry-run=client -o yaml | k label -f - cks=amazing --local -o yaml | k create -f -
```

#### Hands-on 4: Enforce Deployment replica count
Course files: `course-content/opa/deployment-replica-count/`. Constraint kind `K8sMinReplicaCount` with `parameters.min: 2`.
```bash
k create deploy test --image=nginx          # denied: replicas 1 < min 2
k create deploy test --image=nginx --replicas 3   # ✅
```

#### Rego Playground
https://play.openpolicyagent.org — test Rego with INPUT/OUTPUT before putting it in a template.
```rego
package play
default hello = false
hello {
    m := input.message
    m == "world"
}
```
INPUT `{"message": "world"}` → OUTPUT `{"hello": true}`. Change the input to `"hello"` → `false`. And more examples are under the "Examples" menu.

> ⚠️ Newer Rego (OPA v1) syntax requires `if`/`contains`: `violation contains {"msg": msg} if { ... }`. Gatekeeper still accepts the old syntax by default.

#### Section summary
- OPA overview
- Used Gatekeeper's CRDs
- Created templates and constraints
- Rego

#### My lab — Topic 6 task 6: Gatekeeper required labels (Dec 15)
ConstraintTemplate (from the Gatekeeper docs "required labels" example — find & adapt = exam skill):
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
        openAPIV3Schema:          # schema for the constraint's `parameters`
          type: object
          properties:
            labels:
              type: array
              items:
                type: string      # (I wrote `items: string` — Gatekeeper accepted it, but use the correct form)
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8srequiredlabels

        violation[{"msg": msg, "details": {"missing_labels": missing}}] {
          provided := {label | input.review.object.metadata.labels[label]}
          required := {label | label := input.parameters.labels[_]}
          missing := required - provided          # set difference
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
  parameters:
    labels: ["owner"]
```
```bash
k apply -f template.yaml
k get constrainttemplate k8srequiredlabels -o jsonpath='{.status.created}'   # true → THEN apply the constraint
k apply -f constraint.yaml        # before created=true → no matches for kind "K8sRequiredLabels"
k create ns test1
# Error ... admission webhook "validation.gatekeeper.sh" denied the request: [ns-must-have-owner] you must provide labels: {"owner"}
k apply -f ns.yaml                # with metadata.labels.owner → created
k describe k8srequiredlabels ns-must-have-owner | grep -A30 "Violations"
# Total Violations: 7 → default, gatekeeper-system, kube-node-lease, kube-public, kube-system, team-blue, tenant-a
k get k8srequiredlabels ns-must-have-owner -o jsonpath='{.status.totalViolations}'
```
- **Audit** (≈ every 60 s) reports **existing** objects that violate; admission only blocks **new** ones (same as PSA).
- `strict decoding error: unknown field "metadata.label"` → typo, it's `labels` (plural). Strict decoding = how you spot misspelled fields.
- kube-system / gatekeeper-system in the violation list → for **pod** constraints that would block system pods on restart → `excludedNamespaces`.
- Naming slip again: first wrote `ns-must-have-hr` instead of `ns-must-have-owner`.


### 8.6 Pod Security Standards (PSS) & Pod Security Admission — deep dive
*Curriculum gap section (not in the video). Replaces PSP (removed 1.25).*

#### Levels
| Level | Blocks (summary) |
|---|---|
| `privileged` | Nothing |
| `baseline` | `privileged: true`, `hostNetwork/hostPID/hostIPC`, `hostPath` volumes, `hostPort`, adding capabilities beyond the default set (e.g. `SYS_ADMIN`, `NET_ADMIN`), AppArmor/seccomp `Unconfined`, unsafe sysctls, `/proc` mount type Unmasked |
| `restricted` | Everything in baseline **plus** must set: `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]` (only `NET_BIND_SERVICE` may be added), `seccompProfile.type: RuntimeDefault` or `Localhost`; volumes limited to configMap, csi, downwardAPI, emptyDir, ephemeral, PVC, projected, secret; no `runAsUser: 0` |

#### Modes (namespace labels, can be combined)
| Label | Effect |
|---|---|
| `pod-security.kubernetes.io/enforce=<level>` | **Reject** violating pods |
| `pod-security.kubernetes.io/warn=<level>` | Allow, but **warning** shown to the user |
| `pod-security.kubernetes.io/audit=<level>` | Allow, annotation in **audit log** |
| `...-version=<v1.xx\|latest>` | Pin the standard version (e.g. `enforce-version=latest`) |

> PSA checks **pods**, but `warn`/`audit` also fire on Deployments etc. With `enforce`, a Deployment is **created fine** but its ReplicaSet can't create pods → check `k describe rs` / `k get events`.

#### Hands-on 1: Enforce baseline, warn restricted
```bash
k create ns team-a
k label ns team-a pod-security.kubernetes.io/enforce=baseline pod-security.kubernetes.io/warn=restricted
k -n team-a run priv --image=nginx --privileged
# Error from server (Forbidden): pods "priv" is forbidden: violates PodSecurity "baseline:latest": privileged (container "priv" must not set securityContext.privileged=true)
k -n team-a run plain --image=nginx
# Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false, unrestricted capabilities, runAsNonRoot != true, seccompProfile ...
# pod/plain created    ← allowed (baseline OK), only warned for restricted
```

#### Hands-on 2: Deployment trap
```bash
k -n team-a create deploy hostnet --image=nginx $do > d.yaml   # add spec.template.spec.hostNetwork: true
k -n team-a apply -f d.yaml                                     # deployment.apps/hostnet created  (!)
k -n team-a get pod                                             # nothing
k -n team-a get events --sort-by=.lastTimestamp | tail -3       # FailedCreate ... violates PodSecurity "baseline:latest": host namespaces (hostNetwork=true)
```

#### Hands-on 3: Make a pod pass `restricted`
```bash
k label ns team-a pod-security.kubernetes.io/enforce=restricted --overwrite
```
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ok
  namespace: team-a
spec:
  securityContext:
    runAsNonRoot: true
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: app
    image: nginxinc/nginx-unprivileged     # stock nginx runs as root → CreateContainerConfigError with runAsNonRoot
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
```
```bash
k apply -f ok.yaml && k -n team-a get pod ok     # Running
```

#### Hands-on 4: Dry-run a level against existing workloads (before enforcing)
```bash
k label --dry-run=server --overwrite ns --all pod-security.kubernetes.io/enforce=restricted
# Warning: existing pods in namespace "default" violate the new PodSecurity enforce level "restricted:latest" ...
```

#### Hands-on 5: Cluster-wide default (AdmissionConfiguration)
`/etc/kubernetes/admission/admission_config.yaml` — one file can hold several plugins (e.g. ImagePolicyWebhook + PodSecurity):
```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AdmissionConfiguration
plugins:
- name: PodSecurity
  configuration:
    apiVersion: pod-security.admission.config.k8s.io/v1
    kind: PodSecurityConfiguration
    defaults:
      enforce: baseline
      enforce-version: latest
      audit: restricted
      audit-version: latest
      warn: restricted
      warn-version: latest
    exemptions:
      usernames: []
      runtimeClasses: []
      namespaces: [kube-system]
```
apiserver: `--admission-control-config-file=/etc/kubernetes/admission/admission_config.yaml` **+ volumeMount + hostPath** (same rule as always). Namespace labels override the defaults.

> Exam patterns: "pods in ns X must not run privileged" → label `enforce=baseline`; "delete pods violating …" → label, then `k delete pod` and watch which are rejected on recreate; "find why deployment has 0 pods" → events/RS.

#### My lab — Topic 6 task 2: PSS via namespace labels (Dec 14)
**PSS** = 3 built-in rule sets · **PSA** = admission plugin already in the apiserver (nothing to install) · switched on **per namespace with a label**: `pod-security.kubernetes.io/<mode>=<level>`
| Level | Blocks |
|---|---|
| `privileged` | nothing |
| `baseline` | obviously dangerous: `privileged`, hostNetwork/PID/IPC, hostPath, added caps |
| `restricted` | baseline **+** must set runAsNonRoot, drop ALL, seccomp RuntimeDefault/Localhost, allowPrivilegeEscalation false |

| Mode | Non-compliant pod |
|---|---|
| `enforce` | **rejected** |
| `warn` | created + kubectl **warning** |
| `audit` | created + note in **audit log** |
```bash
k create ns team-blue
k label ns team-blue pod-security.kubernetes.io/enforce=baseline
k get ns team-blue --show-labels
k apply -f priv-pod.yaml -n team-blue
# Error ... violates PodSecurity "baseline:latest": privileged (container "priv-pod" must not set securityContext.privileged=true)
k label ns team-blue pod-security.kubernetes.io/enforce=restricted --overwrite     # --overwrite: label exists
k run nginx --image=nginx -n team-blue
# violates PodSecurity "restricted:latest": allowPrivilegeEscalation != false ..., unrestricted capabilities (... drop=["ALL"]),
# runAsNonRoot != true ..., seccompProfile (... "RuntimeDefault" or "Localhost")   ← the error IS the checklist
k label ns default pod-security.kubernetes.io/warn=restricted --overwrite
k run nginx3 --image=nginx    # Warning: would violate PodSecurity "restricted:latest": ... → pod/nginx3 created
```
Pod that passes restricted (busybox — **nginx image runs as root** → with runAsNonRoot: `CreateContainerConfigError: container has runAsNonRoot and image will run as root`; alternative `nginxinc/nginx-unprivileged`, uid 101):
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: busybox
  namespace: team-blue
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
  containers:
  - name: busybox
    image: busybox
    command: ["sleep", "3600"]
    securityContext:
      allowPrivilegeEscalation: false
      runAsNonRoot: true                # pod OR container level
      capabilities:
        drop: ["ALL"]
      seccompProfile:                   # pod OR container level
        type: RuntimeDefault
```
**My mistake:** bonus with `warn=baseline` → plain nginx passes baseline → no warning, tested nothing. Read the level in the task.
- PSA checks only **at creation** → `priv-pod` kept running in `default` after labelling.

---

### 8.7 Isolation Techniques — Multi-Tenancy
*Curriculum gap section. "Understand and implement isolation techniques (multi-tenancy, sandboxed containers, etc.)" — sandboxes are in 8.2/8.y.*

#### Layers of tenant isolation
| Layer | Tool |
|---|---|
| API / control plane | Namespace per tenant + **RBAC** RoleBindings scoped to that ns (6.1) |
| Resources (noisy neighbour, DoS) | **ResourceQuota** + **LimitRange** |
| Network | Default-deny **NetworkPolicy** per ns, allow only own ns (5.1) |
| Workload privileges | **PSA** label per ns (8.6) |
| Kernel | **RuntimeClass** gVisor/Kata for untrusted tenants (8.2) |
| Nodes | Dedicated nodes: **taint** + **node-restriction.kubernetes.io/** label + nodeSelector (6.4) |

#### Hands-on 1: Tenant namespaces + RBAC
```bash
k create ns tenant-a && k create ns tenant-b
k -n tenant-a create rolebinding tenant-a-admin --clusterrole=admin --user=jane
k auth can-i create pods -n tenant-a --as jane     # yes
k auth can-i create pods -n tenant-b --as jane     # no
```

#### Hands-on 2: ResourceQuota + LimitRange
```bash
k -n tenant-a create quota tenant-a-quota --hard=pods=5,requests.cpu=1,requests.memory=1Gi,limits.cpu=2,limits.memory=2Gi
k -n tenant-a run p1 --image=nginx
# Error from server (Forbidden): pods "p1" is forbidden: failed quota: tenant-a-quota: must specify limits.cpu for: p1; limits.memory for: p1; requests.cpu ...
```
Fix: give defaults via LimitRange so pods without resources are accepted:
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: tenant-a
spec:
  limits:
  - type: Container
    default:          { cpu: 200m, memory: 256Mi }   # limits
    defaultRequest:   { cpu: 100m, memory: 128Mi }   # requests
    max:              { cpu: "1",  memory: 1Gi }
```
```bash
k apply -f lr.yaml && k -n tenant-a run p1 --image=nginx    # created
k -n tenant-a describe quota                                 # Used vs Hard
for i in 2 3 4 5 6; do k -n tenant-a run p$i --image=nginx; done   # p6 → exceeded quota: pods=5
```

#### Hands-on 3: Namespace network isolation
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: same-ns-only
  namespace: tenant-a
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
  ingress:
  - from:
    - podSelector: {}                 # only pods from tenant-a
  egress:
  - to:
    - podSelector: {}
  - ports:                            # DNS
    - { port: 53, protocol: UDP }
    - { port: 53, protocol: TCP }
```
```bash
k -n tenant-b run t --image=curlimages/curl -- sleep 1d
k -n tenant-b exec t -- curl -m2 <tenant-a-pod-ip>      # timeout ✅
```

#### Hands-on 4: Dedicated node for a tenant
```bash
k taint node cks-worker tenant=a:NoSchedule
k label node cks-worker node-restriction.kubernetes.io/tenant=a    # kubelet can't self-assign this prefix (NodeRestriction)
```
```yaml
spec:
  nodeSelector:
    node-restriction.kubernetes.io/tenant: a
  tolerations:
  - key: tenant
    value: a
    effect: NoSchedule
```
```bash
k taint node cks-worker tenant=a:NoSchedule-       # cleanup (single-worker lab!)
```
> Why the special prefix: a compromised kubelet could label *its own* node `tenant=a` and attract tenant-a workloads; with `node-restriction.kubernetes.io/` it can't.

#### My lab — Topic 6 task 5: isolated tenant `tenant-a` (Dec 15)
Five building blocks = one isolation story: **namespace + PSS** (what pods may do) · **ResourceQuota** (how much in total) · **LimitRange** (defaults per container) · **NetworkPolicy** (who may talk to them) · **RBAC** (who may manage them).
```bash
k create ns tenant-a
k label ns tenant-a pod-security.kubernetes.io/enforce=restricted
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
    requests.cpu: "1"        # = "cpu: 1" (short form) → sum of CPU requests
    requests.memory: 1Gi     # = "memory: 1Gi"
    limits.cpu: "2"          # sum of CPU limits (only if asked)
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
    default:                 # default LIMITS
      cpu: 200m
      memory: 256Mi
    defaultRequest:          # default REQUESTS
      cpu: 100m
      memory: 128Mi
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-other-ns
  namespace: tenant-a
spec:
  podSelector: {}            # applies to all pods in tenant-a
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector: {}        # inside from, WITHOUT namespaceSelector = all pods of THIS namespace
```
| Quota key | Same as | Caps |
|---|---|---|
| `cpu` / `memory` | `requests.cpu` / `requests.memory` | total **requested** (guaranteed) |
| `limits.cpu` / `limits.memory` | — | total **limits** (burst max) |
| `pods` | — | number of pods |
> Trap: once a quota caps cpu/memory, **every pod must set requests/limits** or it's rejected (`must specify requests.cpu`) → a LimitRange fills defaults. Quota + LimitRange go together. Usage: `k -n tenant-a describe quota tenant-a-quota`.

```bash
k create rolebinding alice --clusterrole=admin --user=alice -n tenant-a   # built-in ClusterRole + RoleBinding = admin only in this ns
k auth can-i create pods -n tenant-a --as alice     # yes
k auth can-i get pods -n default --as alice         # no
k apply -f pod6.yaml -n tenant-a
# Error ... exceeded quota: tenant-a-quota, requested: pods=1, used: pods=5, limited: pods=5
```
**NetworkPolicy — my version worked but had a hole:** I used `namespaceSelector: matchLabels: ns: tenant-a` with a **custom** label I added. Anyone allowed to label namespaces can put `ns: tenant-a` on *their* namespace and get in. Use `podSelector: {}` (same ns), or the **immutable automatic** label `kubernetes.io/metadata.name: tenant-a`.
Test from outside (must time out): `k -n tenant-a exec busybox1 -- sh -c 'nc -lk -p 8080 -e echo hi &'` → `k run test --rm -it --image=busybox -- wget -qO- -T 3 <pod-IP>:8080`

---

### 8.8 Pod-to-Pod Encryption with Cilium (and Istio)
*Curriculum gap section. "Implement Pod-to-Pod encryption (Cilium, Istio)".*

#### Concepts
| | Cilium transparent encryption | Istio mTLS |
|---|---|---|
| Where | CNI / kernel (node ↔ node tunnel) | Sidecar / ztunnel proxy per pod |
| Encrypts | Pod traffic **between nodes** (same-node traffic is not encrypted) | Every connection between meshed workloads |
| Identity/authN | No workload identity | Yes — SPIFFE certs per ServiceAccount |
| Options | **WireGuard** (keys auto-generated/rotated, iface `cilium_wg0`, UDP **51871**) or **IPsec** (you create a key Secret, ESP traffic) |
| App change | None | None (sidecar injection) |

#### ⚠️ Lab prep — my cluster runs Weave
Cilium must be the CNI. Do this on a **fresh/throwaway cluster** (or at the end), not mid-study:
```bash
# master: remove weave
k -n kube-system delete ds weave-net
# every node:
rm -f /etc/cni/net.d/*weave* && ip link delete weave 2>/dev/null; systemctl restart kubelet
```
AWS security group between nodes must allow: **UDP 8472** (VXLAN), **TCP 4240** (health), **UDP 51871** (WireGuard), or IP protocol **50/ESP** (IPsec). Easiest: allow all traffic from the same SG.

Install the cilium CLI (master):
```bash
CLI=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt); curl -L --fail --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CLI}/cilium-linux-amd64.tar.gz && tar xzvf cilium-linux-amd64.tar.gz -C /usr/local/bin && rm cilium-linux-amd64.tar.gz
```

#### Hands-on 1: Install Cilium with WireGuard encryption
```bash
cilium install --set encryption.enabled=true --set encryption.type=wireguard
cilium status --wait
k -n kube-system delete pod -l k8s-app=kube-dns          # restart CoreDNS on the new CNI
k -n kube-system exec ds/cilium -- cilium-dbg status | grep Encryption
# Encryption: Wireguard   [NodeEncryption: Disabled, cilium_wg0 (Pubkey: ..., Port: 51871, Peers: 1)]
cilium encryption status                                  # newer CLI versions
```
Already-installed Cilium (exam-style "enable encryption"):
```bash
cilium upgrade --reuse-values --set encryption.enabled=true --set encryption.type=wireguard
# or Helm: helm upgrade cilium cilium/cilium -n kube-system --reuse-values --set encryption.enabled=true --set encryption.type=wireguard
k -n kube-system rollout restart ds/cilium
```

#### Hands-on 2: Prove traffic is encrypted
Pods must be on **different nodes**:
```bash
k run srv --image=nginx                                                        # lands on worker
k run cli --image=curlimages/curl --overrides='{"spec":{"nodeName":"cks-master"}}' -- sleep 1d
k get pod -o wide                                                              # srv IP, nodes differ
# on the worker (find iface: ip -br a → ens5 on EC2)
tcpdump -ni ens5 udp port 51871                       # WireGuard packets appear while curling ✅
tcpdump -ni ens5 -A tcp port 80 | grep -i "welcome"   # nothing in plaintext ✅
# master:
k exec cli -- curl -s <srv-ip> | head -3
```
Before enabling encryption the same `tcpdump -A` shows the nginx HTML (inside VXLAN on UDP 8472).

#### Hands-on 3: IPsec variant
```bash
k -n kube-system create secret generic cilium-ipsec-keys --from-literal=keys="3+ rfc4106(gcm(aes)) $(dd if=/dev/urandom count=20 bs=1 2>/dev/null | xxd -p -c 64) 128"
cilium install --set encryption.enabled=true --set encryption.type=ipsec
k -n kube-system exec ds/cilium -- cilium-dbg encrypt status      # Encryption: IPsec, keys in use
tcpdump -ni ens5 esp                                               # ESP packets ✅
```
> IPsec: you own the key + rotation (update Secret with incremented SPI). WireGuard: automatic.
> Node-to-node (host) traffic is only encrypted with `--set encryption.nodeEncryption=true` (WireGuard).

#### Istio quick reference (if the task uses a mesh)
```bash
k label ns team-a istio-injection=enabled        # sidecar injection for new pods
```
```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: team-a           # or istio-system = mesh-wide
spec:
  mtls:
    mode: STRICT              # PERMISSIVE = accept plaintext too
```
Remember from 8.4: sidecar/init container needs `NET_ADMIN` to set iptables redirect rules.

#### My lab — Topic 6 task 8: Cilium WireGuard encryption (Dec 16)
**Cluster with Cilium instead of Weave:** edited the killer.sh `install_master.sh` → replaced the `### CNI` block (worker script unchanged; the Cilium DaemonSet lands on the worker after join):
```bash
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
curl -L --fail --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${PLATFORM}.tar.gz
tar xzf cilium-linux-${PLATFORM}.tar.gz -C /usr/local/bin
cilium install --set ipam.mode=kubernetes --set operator.replicas=1
cilium status --wait
kubectl -n kube-system delete pods -l k8s-app=kube-dns --force --grace-period 0
```
- `ipam.mode=kubernetes` → pod IPs from kubeadm's `--pod-network-cidr 192.168.0.0/16` (Cilium's default pool `10.0.0.0/8` overlaps the service range `10.96.0.0/12`).
- `operator.replicas=1` → default 2 with anti-affinity; with only the master the 2nd is Pending and `status --wait` hangs.
- (The killer.sh script also **removes AppArmor** — explains some Topic 4 surprises.)

**Enable encryption:**
```bash
k -n kube-system exec ds/cilium -- cilium-dbg status | grep Encryption    # Encryption: Disabled
cilium upgrade --reuse-values --set encryption.enabled=true --set encryption.type=wireguard
k -n kube-system get cm cilium-config -o yaml | grep -iE "enable-wireguard|encrypt"   # enable-wireguard: "true"
k -n kube-system rollout restart ds/cilium && k -n kube-system rollout status ds/cilium
k -n kube-system exec ds/cilium -- cilium-dbg status | grep Encryption
# Encryption: Wireguard [NodeEncryption: Disabled, cilium_wg0 (Pubkey: ..., Port: 51871, Peers: 1)]
```
**My mistake:** `cilium upgrade --set Encryption=true` / `Encryption=enable` → nothing changed. Helm values are **case-sensitive and nested**; an unknown key is silently ignored → `encryption.enabled=true` + `encryption.type=wireguard`. Check the ConfigMap before restarting. Only the `cilium` DaemonSet needs a restart (not envoy/operator).

**Prove it:**
```bash
k run p1 --image=nginx --overrides='{"spec":{"nodeName":"cks-master"}}'
k run p2 --image=busybox --overrides='{"spec":{"nodeName":"cks-worker"}}' -- sleep 3600
k exec p2 -- wget -qO- <p1-IP>                   # cross-node traffic works
ip -d link show cilium_wg0                        # (worker) ... wireguard ...
ip route show default | awk '{print $5}'          # main interface → enX0 here (not ens5!)
tcpdump -ni $(ip route show default | awk '{print $5}') udp port 51871 -c 5
# IP 172.31.1.203.51871 > 172.31.2.193.51871: UDP, length 144   ← only WireGuard UDP between node IPs, no HTTP visible
```
**tcpdump:**
| Part | Meaning |
|---|---|
| `-n` | numeric IPs/ports, no name resolution |
| `-i enX0` | interface to listen on (`-i any` = all) |
| `udp port 51871` | filter (`tcp port 80`, `host 1.2.3.4`, `port 53`…) |
| `-c 5` | stop after 5 packets (else Ctrl+C) |
| `-A` | print packet content as text (plain HTTP readable, WireGuard gibberish) |
Line: `time IP src.port > dst.port: protocol, length`. Without encryption pod traffic would be VXLAN on **UDP 8472** (`-A port 8472` → readable HTTP inside).

**What's encrypted?**
- ✅ pod-to-pod traffic **between nodes** (via `cilium_wg0`) → sniffing the network between nodes shows only UDP 51871 gibberish.
- ❌ pods on the **same node** (never leaves the node) · node-to-node host traffic (`NodeEncryption: Disabled`) · inside the node it's plain → root there can sniff.
- **No identity:** WireGuard authenticates **nodes**, not apps. **Istio mTLS** = a certificate per **workload** → "only A may call B" policies. Cilium encrypts the road; Istio verifies who's driving.

**Calico vs Cilium:** both CNIs (pod IPs, routing, standard NetworkPolicy). Calico = iptables/BGP (eBPF optional), WireGuard; Cilium = eBPF-native, L7 policies (`CiliumNetworkPolicy`), Hubble, WireGuard/IPsec. CKS curriculum names **Cilium** for pod-to-pod encryption. (CKA lab used Calico.)

---

### 8.x etcd Encryption at Rest — Lab Incident & Recovery (from my lab, Nov 2026)

#### Provider rules (memorise these)
- The **first** provider in the list is used to **write** (encrypt).
- **All** providers are tried in order to **read** (decrypt).
- `identity: {}` = plain text. Keep it in the list (last) while existing plain-text data still exists.
- Never remove an old key until all data has been **rewritten** with the new one.
- The apiserver reads `enc.yaml` **only at startup**, so restart it after every change.
- Prefix in etcd: `k8s:enc:aescbc:v1:<keyname>:` = encrypted; readable YAML/protobuf = plain text.

#### Setup (the correct way)
```bash
mkdir -p /etc/kubernetes/enc
head -c 32 /dev/urandom | base64          # → key
```
```yaml
# /etc/kubernetes/enc/enc.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources:
  - secrets                 # ← secrets ONLY unless the task says otherwise
  providers:
  - aescbc:
      keys:
      - name: key1
        secret: <base64-32-byte-key>
  - identity: {}            # ← keep: allows reading existing plain-text secrets
```
apiserver manifest: **flag + volumeMount + hostPath volume** (missing mount → `open /etc/kubernetes/enc/enc.yaml: no such file or directory`)
```yaml
    - --encryption-provider-config=/etc/kubernetes/enc/enc.yaml
    volumeMounts:
    - name: enc
      mountPath: /etc/kubernetes/enc
      readOnly: true
  volumes:
  - name: enc
    hostPath:
      path: /etc/kubernetes/enc
      type: DirectoryOrCreate
```
```bash
# encrypt all existing secrets + verify
k get secrets -A -o json | k replace -f -
k create secret generic test-enc --from-literal=a=b
ETCDCTL_API=3 etcdctl --cacert /etc/kubernetes/pki/etcd/ca.crt --cert /etc/kubernetes/pki/apiserver-etcd-client.crt --key /etc/kubernetes/pki/apiserver-etcd-client.key get /registry/secrets/default/test-enc | hexdump -C | head
# → must show k8s:enc:aescbc:v1:key1
```

#### What went wrong
I had `configmaps` in `resources` as well, then changed the config. Configmaps that were written while that rule was active ended up encrypted, and the apiserver later couldn't read them.

**Symptoms:**
```
kube-controller-manager  CrashLoopBackOff
  err="StorageError: corrupt object ... Key: /configmaps/kube-system/kube-apiserver-legacy-service-account-token-tracking
       ... data from the storage is not transformable revision=0: no matching prefix found"
apiserver logs:
  cacher (configmaps): unexpected ListAndWatch error: failed to read one or more configmaps ... (and 17 more)
new pods (coredns, kube-proxy, weave-net) stuck ContainerCreating:
  FailedMount ... volume "kube-api-access-xxxx": failed to sync configmap cache: timed out waiting for the condition
  FailedMount ... volume "kube-proxy": failed to sync configmap cache
k -n kube-system get cm kube-proxy → InternalError: corrupt object ... no matching prefix found
```
**Why the whole cluster broke:** every pod mounts `kube-root-ca.crt` (SA token volume), and kube-proxy needs the `kube-proxy` configmap. If even **one** configmap can't be decrypted, the apiserver can't **list** configmaps at all, so every kubelet's configmap watch fails.

`no matching prefix found` = none of the configured providers can decode the stored object. Either:
1. No `identity: {}` → can't read **plain-text** data, or
2. The resource was removed from the config / the key changed → can't read **encrypted** data.

> ⚠️ Removing `configmaps` from `enc.yaml` does **not** decrypt anything. It only makes the already-encrypted objects unreadable.

#### The fix that worked: decrypt properly (identity FIRST, old key SECOND)
```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources:
  - secrets
  providers:
  - aescbc:
      keys:
      - name: key1
        secret: <your key>
  - identity: {}
- resources:
  - configmaps
  providers:
  - identity: {}          # 1st → writes go out as plain text
  - aescbc:               # 2nd → can still read the encrypted ones
      keys:
      - name: key1
        secret: <same key as before>
```
```bash
# 1. restart apiserver (reload enc.yaml)
mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/ && sleep 20 && mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/
# 2. confirm everything is readable again
k get cm -A > /dev/null && echo ALL-CM-OK
# 3. rewrite all configmaps → stored as plain text
k get cm -A -o json | k replace -f -
# 4. optional: remove the configmaps block from enc.yaml, restart apiserver again
# 5. recover workloads
systemctl restart kubelet                                   # on BOTH nodes
k -n kube-system delete pod <stuck pods> --force --grace-period=0
k -n kube-system get pods -w
```
> This is also the **official way to disable encryption**: put `identity` first, rewrite, then remove the key.

#### Fallback if the old key is lost
Delete the unreadable objects directly in etcd (`kubectl delete` fails on corrupt objects):
```bash
E="etcdctl --cacert /etc/kubernetes/pki/etcd/ca.crt --cert /etc/kubernetes/pki/apiserver-etcd-client.crt --key /etc/kubernetes/pki/apiserver-etcd-client.key"; for k in $($E get /registry/configmaps --prefix --keys-only); do $E get "$k" --print-value-only </dev/null | grep -aq "k8s:enc:" && echo "$k" && $E del "$k" </dev/null; done
```
- `kube-root-ca.crt` (every ns) → recreated automatically by the controller-manager.
- `kube-proxy` → `kubeadm init phase addon kube-proxy --apiserver-advertise-address=<ip> --pod-network-cidr=<cidr>`
- `coredns` → `kubeadm init phase addon coredns`
- Leader-election locks (e.g. `ingress-nginx/ingress-controller-leader`) → just delete them, they get recreated.

> ⚠️ **Script gotcha:** in `etcdctl ... | while read k; do etcdctl get ...; done` the inner `etcdctl` **swallows stdin**, so only the first keys get checked. Use `for k in $(...)` and `</dev/null` on the inner commands, as above.

#### Lessons
- Encrypt **`secrets` only** unless the task explicitly says otherwise. Encrypting `configmaps` puts every system configmap behind one key.
- Always keep `identity: {}` and old keys in the list until you've rewritten all the data.
- Back up `enc.yaml` and the apiserver manifest before every change.
- Debug order: `crictl ps -a` → `crictl logs <apiserver>` → `k -n kube-system logs kube-apiserver-<node> | grep -i transform` → `k describe pod` events.

#### Related incident: anonymous auth — see below

### 8.y Container Runtime Sandbox (gVisor / RuntimeClass) — Lab Incident & Recovery (from my lab, Nov 2026)
*Course chapter: "Container Runtime Sandboxes" at 5:26:44. Screenshots still to come.*

#### Setup (the correct way)
```yaml
# RuntimeClass: handler must match the runtime name in the containerd config
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
---
apiVersion: v1
kind: Pod
metadata:
  name: gvisor
spec:
  runtimeClassName: gvisor
  containers:
  - name: gvisor
    image: nginx
```
containerd runtime entry (`/etc/containerd/config.toml` on the node that runs the pod):
```toml
# containerd 1.x (config version = 2)
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runsc]
  runtime_type = "io.containerd.runsc.v1"

# containerd 2.x (config version = 3)
[plugins."io.containerd.cri.v1.runtime".containerd.runtimes.runsc]
  runtime_type = "io.containerd.runsc.v1"
```
> containerd 2.x converts a version-2 config automatically when it loads it. Check what's actually loaded with `containerd config dump | grep -A2 "runtimes.runsc"`.

#### What went wrong (two errors, in sequence)
```
Warning  FailedCreatePodSandBox  kubelet  ... unable to get OCI runtime for sandbox "...": no runtime for "runsc" is configured
Warning  FailedCreatePodSandBox  kubelet  ... OCI runtime create failed: creating container: cgroups V2 is not yet supported. Enable cgroups V1 and retry
```
| Error | Cause | Fix |
|---|---|---|
| `secret is not of the expected length, got 8, expected one of [16 24 32]` | aescbc key too short | 8.1 |
| apiserver down, kubectl useless | Read `/var/log/pods/kube-system_kube-apiserver-*/` or `crictl logs` | 8.1 |
| `no runtime for "runsc" is configured` | containerd doesn't know the runtime: missing `runtimes.runsc` section, or containerd wasn't restarted | Add the section, `systemctl restart containerd` |
| `cgroups V2 is not yet supported` | **Old runsc binary.** The course install script pins `release-20210806.0`; Ubuntu 24.04 uses cgroup v2 | **Upgrade gVisor**, don't switch to cgroup v1 (new kubelets refuse to run on cgroup v1) |

#### The fix that worked (on the worker)
```bash
runsc --version; which -a runsc containerd-shim-runsc-v1
# → release-20210806.0, both in /usr/local/bin  (old, from the course script)

# install current gVisor from the official apt repo
curl -fsSL https://gvisor.dev/archive.key | gpg --dearmor -o /usr/share/keyrings/gvisor-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/gvisor-archive-keyring.gpg] https://storage.googleapis.com/gvisor/releases release main" > /etc/apt/sources.list.d/gvisor.list
apt-get update && apt-get install -y runsc            # → 20261116.0, installs to /usr/bin

# remove the old binaries (they come first in PATH)
rm -f /usr/local/bin/runsc /usr/local/bin/containerd-shim-runsc-v1
hash -r                                                # ← bash cached the old path!
runsc --version && which runsc containerd-shim-runsc-v1

containerd --version                                   # v2.4.2
containerd config dump | grep -A2 "runtimes.runsc"
systemctl restart containerd
```
On the master:
```bash
k delete pod gvisor --force --grace-period=0 && k apply -f gvisor-pod.yaml
k get pod gvisor -w
k exec gvisor -- dmesg | head -3        # → "Starting gVisor..."  = sandboxed ✅
k exec gvisor -- uname -r               # gVisor's fake kernel version, not the node's
```

#### Gotchas
- `-bash: /usr/local/bin/runsc: No such file or directory` after deleting the old binary: bash **caches command paths**. Fix: `hash -r`.
- The shim `containerd-shim-runsc-v1` must be in containerd's PATH, next to `runsc`. Upgrade or remove **both** together.
- The RuntimeClass `handler` name must **exactly** match the `runtimes.<name>` key in the containerd config.
- The pod only works on nodes where runsc is installed. Use a `nodeSelector` / RuntimeClass `scheduling.nodeSelector` if not every node has it.

#### Debug order
`k describe pod` (sandbox events) → `runsc --version` / `which -a runsc` on the node → `containerd config dump | grep runsc` → `journalctl -u containerd -n 30` → `systemctl restart containerd`.

---

### 8.z Related incident: `--anonymous-auth=false` → apiserver restart loop
The apiserver's startup/liveness/readiness probes (`/livez`, `/readyz`) are **anonymous** HTTPS requests from the kubelet. With `--anonymous-auth=false` they get 401, so the apiserver keeps restarting (`0/1`, restart count climbing), the controller-manager goes into `CrashLoopBackOff`, and pods go `Unknown`.
Fix: remove the flag (`sed -i '/--anonymous-auth=false/d' /etc/kubernetes/manifests/kube-apiserver.yaml`). To keep anonymous off properly, use an `AuthenticationConfiguration` that allows anonymous **only** for `/livez`, `/readyz` and `/healthz`.

## 9. Domain 5 — Supply Chain Security
*Sections 9.5–9.6 are curriculum gap sections written from current docs (not in the video).*

### 9.1 Image Footprint

#### Concept
- Containers and Docker
- Reduce image footprint (multi-stage)
- Secure images

#### Containers vs VMs (recap, see 4.1)
- Containers: app process in a kernel group on the **shared** kernel → *kernel can access app process*.
- VMs: own kernel + OS → *host cannot access the app process*.

#### Containers and Docker — Layers
```dockerfile
FROM ubuntu                                       # ← import layers
RUN apt-get update && apt-get install -y golang-go   # ← add new layer
CMD ["sh"]
```
> **Only the instructions `RUN`, `COPY`, `ADD` create layers.** Other instructions create temporary intermediate images and do not increase the size of the build.

#### Why reduce the footprint
```
Debian      → Base base image ┐
Nginx       → Base image      │  Size adds up
install curl → My image        ┘
```
Every layer adds size **and** attack surface (more packages = more CVEs, more tools for an attacker).

#### Hands-on 1: Reduce image footprint via multi-stage build
We look at an example Golang Dockerfile and reduce the footprint via multi-stage build.
Course files: `cks-course-environment/course-content/supply-chain-security/image-footprint/`

**Before (single stage, his screen):**
```dockerfile
FROM ubuntu
ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y golang-go
COPY app.go .
RUN CGO_ENABLED=0 go build app.go
CMD ["./app"]
```
```bash
docker build -t app .
docker run app
docker image ls | grep app        # ~700 MB (Ubuntu + Go toolchain)
```
**After (multi-stage, his screen):**
```dockerfile
FROM ubuntu
ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y golang-go
COPY app.go .
RUN CGO_ENABLED=0 go build app.go

FROM alpine
COPY --from=0 /app .              # --from=0 = first stage (or name it: FROM ubuntu AS build → --from=build)
CMD ["./app"]
```
```bash
docker build -t app .
docker image ls | grep app        # ~7 MB — only alpine + the static binary
```
Docs: docs.docker.com → Dockerfile best practices → *Use multi-stage builds*.

#### Hands-on 2: Secure and harden images
1. **Use specific package versions**
2. **Don't run as root**
3. **Make filesystem read-only**
4. **Remove shell access**

```dockerfile
FROM ubuntu:20.04
ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y golang-go=2:1.13~1ubuntu2      # 1. pinned versions (base image AND packages)
COPY app.go .
RUN pwd
RUN CGO_ENABLED=0 go build app.go

FROM alpine:3.12.0                                                       # 1. pinned base image
RUN chmod a-w /etc                                                       # 3. read-only (example: /etc)
RUN addgroup -S appgroup && adduser -S appuser -G appgroup -h /home/appuser   # 2. non-root user
RUN rm -rf /bin/*                                                        # 4. remove shell + tools (do this LAST)
COPY --from=0 /app /home/appuser/
USER appuser                                                             # 2. switch user
CMD ["/home/appuser/app"]
```
```bash
docker run -d --name app app
docker exec -it app sh        # OCI runtime exec failed: "sh": executable file not found → shell removed ✅
docker exec app whoami        # appuser (if whoami still existed)
```
> Order matters: `rm -rf /bin/*` must come after every `RUN` that needs a shell.
> In k8s, enforce the same at runtime: `securityContext.runAsNonRoot`, `readOnlyRootFilesystem: true` (8.3).

#### Section summary
- Reduce image footprint
- Use multi stage build
- Secure images with restrictions


#### Lab note: multi-stage build failed on `apt-get` (from my lab, Nov 2026)
```
E: Failed to fetch http://archive.ubuntu.com/.../liblocale-gettext-perl_1.07-4_amd64.deb  Connection failed [IP: 185.125.190.82 80]
The command '/bin/sh -c apt-get update && apt-get install -y golang-go=2:1.13~1ubuntu2' returned a non-zero code: 100
```
- **Cause:** a network drop during one package download. The Dockerfile itself was fine.
- **Fixes:** retry with `docker build --no-cache -t app .`, **or** point apt at the AWS regional mirror (`sed -i 's|http://archive.ubuntu.com|http://eu-west-1.ec2.archive.ubuntu.com|g' /etc/apt/sources.list`), **or** (best) use an official Go image for the build stage:
```dockerfile
# build container stage 1
FROM golang:1.23-alpine
WORKDIR /
COPY app.go .
RUN CGO_ENABLED=0 go build app.go

# app container stage 2
FROM alpine:3.20
RUN addgroup -S appgroup && adduser -S appuser -G appgroup -h /home/appuser
COPY --from=0 /app /home/appuser/
USER appuser
CMD ["/home/appuser/app"]
```
Same lesson (multi-stage → small image, non-root user) with supported base images. Check with `docker images | grep app`.

#### My lab (Dec 4) — tasks 1–2
- Single-stage Ubuntu+Go: **1.02 GB** → multi-stage (`FROM alpine` + `COPY --from=build /app .`): **17 MB**. Only the **last** stage ends up in the image; name stages with `AS build`.
- Hardened final stage (worked):
```dockerfile
FROM ubuntu:24.04 AS build
ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y golang-go
COPY app.go .
RUN CGO_ENABLED=0 go build app.go

FROM alpine:3.25
RUN chmod a-w /etc
RUN addgroup -S appgroup && adduser -S appuser -G appgroup -h /home/appuser
RUN rm -rf /bin/*
COPY --from=build /app /home/appuser
USER appuser
CMD ["/home/appuser/app"]
```
Proof: `docker exec -it app5 sh` → `exec: "sh": executable file not found in $PATH` ✅ · `docker logs app5` → `user: appuser id: 100` ✅
- `chmod a-w /etc` before `adduser` still works: build steps run as **root** (ignores missing write bit).
- **Why `a-w`, not `444`:** `444` removes **x** too → on a directory, `x` = permission to enter → appuser can't read `/etc/passwd`. `a-w` → `555` keeps read+enter, removes write.
- chmod mode grammar: `[ugoa]` who · `[-+=]` action · `[rwxXst]` perms — or octal `[0-7]+`. Error "Each MODE is of the form …" = mode typo/order.
- **Exam reality:** usually "fix these lines in the Dockerfile" (pin tag, `USER root` → non-root), not a full build. Change only what's asked.

| Rule | Protects against |
|---|---|
| Multi-stage | Compilers/build tools in prod, big CVE surface |
| Pinned tags | Silent image changes |
| Non-root USER | Exploit = root in container |
| Read-only /etc | Tampering configs/users |
| No shell | Interactive foothold via exec |

### 9.2 Static Analysis of User Workloads

#### Concept
- Static analysis
- Manual approach
- Tools for Kubernetes and scenarios

#### Static analysis
- Looks at **source code and text files** (k8s YAML, Dockerfiles).
- Checks against **rules**.
- Enforces rules.

#### Static analysis rules (examples)
- "Always define resource requests and limits" → *depends on use case and company or project*.
- "Pods should never use the default ServiceAccount".
- **Generally: don't store sensitive data plain in K8s/Docker files** (no passwords in `env:` or `ENV`).

#### Static analysis in CI/CD
```
Code → Commit → GitHub → Build → Test → Deploy → K8s
  ▲        ▲               ▲                       ▲
  └────────┴─ Static Analysis (kubesec, conftest) ┘
                                    PSP / OPA (admission) ─┘
```
Run it as early as possible (pre-commit, CI). Admission control (PSA/OPA Gatekeeper) is the last line in the cluster.

#### Manual approach
Read the YAML/Dockerfile yourself: secrets in plain text, `privileged`, `hostPath`, `runAsUser: 0`, `latest` tags, missing limits.

#### Kubesec
- Security risk analysis for Kubernetes resources.
- Open source.
- **Opinionated!** Fixed set of rules (security best practices).
- Run as: binary, docker container, kubectl plugin, admission controller (kubesec-webhook).
- Live demo: kubesec.io (hosted API `v2.kubesec.io/scan`).

#### Hands-on 1: Kubesec (my terminal)
```bash
k run nginx --image=nginx --dry-run=client -oyaml > nginx.yaml
docker run -i kubesec/kubesec:512c5e0 scan /dev/stdin < nginx.yaml
```
Output (JSON):
```json
"object": "Pod/nginx.default",
"valid": true,
"message": "Passed with a score of 0 points",
"score": 0,
"scoring": { "advise": [
  { "selector": "containers[] .securityContext .readOnlyRootFilesystem == true",
    "reason": "An immutable root filesystem can prevent malicious binaries being added to PATH and increase attack cost" },
  { "selector": "containers[] .securityContext .runAsNonRoot == true",
    "reason": "Force the running image to run as a non-root user to ensure least privilege" },
  { "selector": "containers[] .securityContext .runAsUser -gt 10000",
    "reason": "Run as a high-UID user to avoid conflicts with the host's user table" },
  { "selector": "containers[] .securityContext .capabilities .drop", ... },
  { "selector": "containers[] .resources .requests .cpu", ... }
]}
```
- **Score:** positive points for good settings (readOnlyRootFilesystem, runAsNonRoot …), **negative / critical** for dangerous ones (`privileged`, `SYS_ADMIN`, `hostNetwork`) → `"valid": false`.
- Exam pattern: run kubesec, fix the YAML until the critical findings are gone / score improves.
- Without docker (containerd nodes): use the binary: `kubesec scan pod.yaml`.

#### My lab (Dec 4) — task 3 (kubesec)
| Run | Result | Why |
|---|---|---|
| Plain nginx pod | `Passed with a score of 0` | No security settings |
| `readOnlyRootFilesystem` + `runAsNonRoot` at **pod** level | still 0 | kubesec selectors are `containers[] .securityContext …` → only **container** level counts. Also `readOnlyRootFilesystem` **doesn't exist** at pod level (k apply → strict decoding error) |
| Same fields at **container** level | **2** ✅ | |
| `privileged: true` directly under the container | still 2 | Wrong place / unknown field → must be under `securityContext` |
| `securityContext.privileged: true` | **`Failed with a score of -28`**, `critical: privileged == true` | Critical findings outweigh everything |

> `"valid": true` only means "parsable k8s YAML" — the verdict is **message/score**. `critical` = must remove · `advise` = add for a better score.
> kubesec's seccomp/AppArmor advice points to **old annotations** — use `securityContext.seccompProfile` / `appArmorProfile` fields.
> `runAsNonRoot: true` + stock `nginx` → won't start at runtime (kubesec only reads YAML) → `nginxinc/nginx-unprivileged`.

**Pod vs container securityContext**
| Field | Pod | Container |
|---|---|---|
| runAsUser/Group, runAsNonRoot, seccompProfile | ✅ | ✅ (container wins) |
| fsGroup | ✅ | ❌ |
| readOnlyRootFilesystem, privileged, allowPrivilegeEscalation, capabilities | ❌ | ✅ |

#### Conftest — OPA
- OPA = Open Policy Agent.
- **Unit test framework for Kubernetes configurations** (and Dockerfiles, Terraform, any JSON/YAML).
- Uses **Rego** language. Default package: `main`, rules: `deny[msg]`, `warn[msg]`.
```rego
package main
deny[msg] {
  input.kind = "Deployment"
  not input.spec.template.spec.securityContext.runAsNonRoot = true
  msg = "Containers must not run as root"
}
```

#### Hands-on 2: OPA conftest K8s Deployment (his terminal)
Course files: `course-content/supply-chain-security/static-analysis/conftest/kubernetes/` (`deploy.yaml`, `policy/deployment.rego`, `run.sh`)
```rego
# policy/deployment.rego   (from https://www.conftest.dev)
package main

deny[msg] {
  input.kind = "Deployment"
  not input.spec.template.spec.securityContext.runAsNonRoot = true
  msg = "Containers must not run as root"
}

deny[msg] {
  input.kind = "Deployment"
  not input.spec.selector.matchLabels.app
  msg = "Containers must provide app label for pod selectors"
}
```
```bash
git clone https://github.com/killer-sh/cks-course-environment.git
cd cks-course-environment/course-content/supply-chain-security/static-analysis/conftest/kubernetes
cat run.sh
docker run --rm -v $(pwd):/project instrumenta/conftest test deploy.yaml
# FAIL - deploy.yaml - Containers must not run as root
# 2 tests, 1 passed, 0 warnings, 1 failure, 0 exceptions
```
Fix: add `spec.template.spec.securityContext.runAsNonRoot: true` → re-run → 2 passed.

#### My lab (Dec 5) — task 5 (conftest, Deployment)
- Rego **v1** (current conftest) rejects the course syntax: `rego_parse_error: 'if' keyword is required before rule body` / `'contains' keyword is required for partial set rules` → fix: `sed -i 's/^deny\[msg\] {/deny contains msg if {/' policy/deployment.rego`
- `FAIL - deploy.yaml - main - Containers must not run as root` → `2 tests, 2 passed` after fix ✅
- `runAsNonRoot` only in the **container** didn't pass: the rule checks `input.spec.template.spec.securityContext.runAsNonRoot` = **pod level**. Each tool checks exactly the path in its rule (kubesec = `containers[]`, this policy = pod) → read the policy first. Container path would be `input.spec.template.spec.containers[_].securityContext.runAsNonRoot`.
- conftest passed a Deployment whose selector (`app: deploy`) didn't match pod labels (`run: deploy`) → **static checks ≠ valid YAML**. Validate against the API: `k apply --dry-run=server -f deploy.yaml` → `selector does not match template labels`.
- conftest is **not** in k8s docs (conftest.dev); check the LF "Resources allowed during exam" list. Exam usually provides tool + policy.

#### Labels & selectors in a Deployment (explained)
```yaml
metadata:
  labels: {app: deploy}        # ① label ON the Deployment (find deployments: k get deploy -l) — optional
spec:
  selector:
    matchLabels: {app: deploy} # ② search: "which pods are mine?"
  template:
    metadata:
      labels: {app: deploy}    # ③ name tag stamped ON every pod
```
School analogy: ③ = pupil's name tag "Class A" · ② = teacher's rule "my pupils wear Class A" · ① = tag on the teacher.
**Rule:** every label in ② must be in ③. Services, NetworkPolicy `podSelector` etc. match ③ (pod labels), never ①.

#### Listing image tags of a remote image
```bash
curl -s "https://hub.docker.com/v2/repositories/library/nginx/tags?page_size=100" | jq -r '.results[].name'   # official = library/<img>
skopeo list-tags docker://docker.io/library/nginx      # any registry
crane ls nginx
```
> Exam: likely no internet/Hub → use the tag in the task, or what's already present: `crictl images`, `k get pod -A -o jsonpath='{..image}'`, digest via `.status.containerStatuses[*].imageID`.

#### Hands-on 3: OPA conftest Dockerfile (his terminal)
Course files: `.../conftest/docker/` (`Dockerfile`, `policy/base.rego`, `policy/commands.rego`, `run.sh`)
```bash
cd ../docker && ls policy/        # base.rego  commands.rego
./run.sh
# FAIL - Dockerfile - unallowed image found ["ubuntu"]
# FAIL - Dockerfile - unallowed commands found ["apt-get update && apt-get install -y golang-go"]
# 2 tests, 0 passed, 0 warnings, 2 failures, 0 exceptions
vim Dockerfile   && ./run.sh     # change base image → 1 passed, 1 failure
vim policy/commands.rego && ./run.sh     # adjust denylist → 2 tests, 2 passed ✅
```
Typical Dockerfile policies (`base.rego` / `commands.rego`):
```rego
package main
denylist = ["ubuntu"]
deny[msg] {
  input[i].Cmd == "from"
  val := input[i].Value
  contains(val[i], denylist[_])
  msg = sprintf("unallowed image found %s", [val])
}
```
> ⚠️ `instrumenta/conftest` is the old image name; current: `openpolicyagent/conftest`. Binary: `conftest test <file> -p policy/`.

#### My lab (Dec 5) — task 6 (conftest, Dockerfile)
`policy/base.rego` (Rego v1):
```rego
package main
denylist := ["ubuntu"]
deny contains msg if {
  input[i].Cmd == "from"
  val := input[i].Value
  contains(val[_], denylist[_])
  msg := sprintf("unallowed image found %s", [val])
}
```
- conftest parses each Dockerfile line into `Cmd` (lowercase instruction) + `Value` (args list): `FROM ubuntu:24.04 AS build` → `["ubuntu:24.04", "AS", "build"]`.
- `FAIL - Dockerfile - main - unallowed image found ["ubuntu:24.04", "AS", "build"]` → replaced build stage with `FROM golang:1.23-alpine AS build` (Go included, no apt-get) → `1 test, 1 passed` ✅
- If `go build` needs it: `RUN CGO_ENABLED=0 go build -o /app app.go`.

#### Section summary
- Static analysis
- Manual approach
- Kubesec
- OPA Conftest

---

### 9.3 Scan Images for Known Vulnerabilities

#### Concept
- Introduction
- Vulnerabilities
- Tools to scan images (Clair, Trivy)

#### Image vulnerabilities
Webservers or other apps can contain vulnerabilities (buffer overflows).
| Targets | Results |
|---|---|
| Remotely accessible application in container | Privilege escalation |
| Local application inside container | Information leaks |
| | DDoS |

#### Containers — Layers — Dependencies
```
ubuntu=14  → Layer 1-3
nginx=x.x  → Layer 4-5
curl=x.x   → Layer 6
```
Every layer/package version can carry known CVEs → pin and update versions.

#### Known image vulnerabilities
**Databases:**
- https://cve.mitre.org
- https://nvd.nist.gov

Vulnerabilities can be discovered in our own image and dependencies:
- Check during build
- Check at runtime

#### Where to check
```
Code → Commit → GitHub → Build → Test → Deploy → K8s
  ▲                        ▲                 ▲       ▲
  └──── Scan for known vulnerabilities ──────┘       │
                          Enforce registries/images (PSP / OPA) ┘
```
**Known image vulnerabilities — admission controllers:**
`API HTTP handler → AuthN/AuthZ → Mutating admission (→ mutating webhooks) → Object schema validation → Validating admission (→ validating webhooks) → persisted to etcd`
→ Tools that scan for known vulnerabilities can hook in as **webhooks** (e.g. ImagePolicyWebhook).

#### Clair
- Open source project.
- Static analysis of vulnerabilities in application containers.
- Ingests vulnerability metadata from a configured set of sources.
- Provides API.
- Heavier to set up (needs DB + server) → Trivy is the exam tool.

#### Trivy
- Open source project (Aqua Security).
- "A Simple and Comprehensive Vulnerability Scanner for Containers and other Artifacts, Suitable for CI."
- Simple, easy and fast.

#### Hands-on: Use Trivy to check some public images and our kube-apiserver image (his terminal)
```bash
docker run ghcr.io/aquasecurity/trivy:latest image nginx
docker run ghcr.io/aquasecurity/trivy:latest image nginx | grep CRITICAL
# Total: 148 (UNKNOWN: 0, LOW: 111, MEDIUM: 11, HIGH: 25, CRITICAL: 1)
# | libbsd0 | CVE-2019-20367 | CRITICAL | 0.9.1-2 | ... nlist.c in libbsd before ...
docker run ghcr.io/aquasecurity/trivy:latest image nginx:1.16-alpine
```
Output table columns: `LIBRARY | VULNERABILITY ID | SEVERITY | INSTALLED VERSION | FIXED VERSION | TITLE`.

**Exam-style usage (trivy binary is usually installed):**
```bash
trivy image nginx:1.19                                       # full report
trivy image --severity HIGH,CRITICAL nginx:1.19              # filter
trivy image -s CRITICAL -q nginx:1.19 | grep -c CRITICAL     # count, quiet
trivy image --ignore-unfixed nginx:1.19                      # only fixable CVEs
# check the kube-apiserver image used in the cluster:
grep image: /etc/kubernetes/manifests/kube-apiserver.yaml
trivy image registry.k8s.io/kube-apiserver:v1.37.1
# typical task: "find all pods whose image has CVE-XXXX / CRITICAL vulns and delete/scale them down"
k get pod -A -o jsonpath='{range .items[*]}{.metadata.namespace}/{.metadata.name}{" "}{.spec.containers[*].image}{"\n"}{end}'
```

#### My lab (Dec 6) — tasks 7–8 (Trivy)
| Image | Total | HIGH+CRIT | fixable only (`--ignore-unfixed`) | CRITICAL |
|---|---|---|---|---|
| nginx:1.19 (Debian 10, EOL) | 423 | 189 | 156 | 42 |
| nginx:1.27-alpine | — | 80 | — | 3 |
| httpd:2.4-alpine | — | 14 | — | **0** |
| registry.k8s.io/kube-apiserver:v1.37.1 | 54 (4 OS + 15 go-runner + 35 kube-apiserver binary) | | | |

- kube-apiserver image is distroless (only 5 Debian packages) → almost all findings are in the **compiled Go binaries** (type `gobinary`) — fixed only by a newer k8s release.
- 189 → 156 with `--ignore-unfixed`: 33 have no fix → only a different base image removes them. Warning `This OS version is no longer supported` = Debian 10 gets no fixes at all.
- Even `nginx:1.27-alpine` had 3 CRITICAL → always scan; "new" / "alpine" ≠ clean.

**Exam-ready commands**
```bash
trivy image -q -s HIGH,CRITICAL --ignore-unfixed --scanners vuln <img> | grep Total   # -q hides INFO/WARN, --scanners vuln skips slow secret scan
trivy image -q <img> | grep CVE-2021-23017                                             # one specific CVE
k -n team get deploy -o custom-columns=NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image
for i in $(k -n team get deploy -o jsonpath='{..image}' | tr ' ' '\n' | sort -u); do echo "== $i"; trivy image -q -s CRITICAL --scanners vuln $i | grep Total; done
k -n team scale deploy one two --replicas=0
```
> Task 8: read images **from the cluster**, don't type them from memory. Watch `-n` (I created `one` in default by mistake).

#### Section summary
- Vulnerabilities
- Dependencies
- Databases
- Clair
- Trivy

---

### 9.4 Secure Supply Chain

#### Concept
- Supply chain
- K8s and container registries
- Validate and whitelist images and registries

#### Software supply chain
```
screw + wood → factory → chair → shop → customer
Tools → Software Development → [ Container → CI/CD Registry → K8s Cloud ] → Browser
                                └──────── CKS focus ────────┘
```

#### K8s and container registries — private registry with Kubernetes
```bash
# create secret
kubectl create secret docker-registry my-private-registry \
  --docker-server=my-private-registry-server \
  --docker-username=username \
  --docker-password=password \
  --docker-email=email
# add imagePullSecret to the SA → all pods using this SA can pull
kubectl patch serviceaccount default -p '{"imagePullSecrets": [{"name": "my-private-registry"}]}'
```
Or per pod: `spec.imagePullSecrets: [{name: my-private-registry}]`.

#### Use image digest instead of tag (his terminal)
Tags are mutable (`v1.19.3` can be re-pushed); a **digest** (`@sha256:...`) is immutable.
```bash
k -n kube-system get pod kube-apiserver-cks-master -o yaml | grep imageID
# imageID: k8s.gcr.io/kube-apiserver@sha256:...
vim /etc/kubernetes/manifests/kube-apiserver.yaml
#   image: k8s.gcr.io/kube-apiserver:v1.19.3
# → image: k8s.gcr.io/kube-apiserver@sha256:<digest>
```
> Video uses `k8s.gcr.io` (frozen). Current registry: `registry.k8s.io`.

#### Hands-on 1: Use image digest (his terminal)
**Task:** list all image registries used in the whole cluster, then use the image digest for kube-apiserver.
```bash
k get pod -A -oyaml | grep "image:"                  # includes managedFields noise (f:image: {})
k get pod -A -oyaml | grep "image:" | grep -v "f:"   # clean list
# image: k8s.gcr.io/coredns:1.7.0, k8s.gcr.io/etcd:3.4.13-0, k8s.gcr.io/kube-apiserver:v1.19.3 ...
# image: docker.io/weaveworks/weave-kube:2.7.0, weaveworks/weave-npc:2.7.0
# → registries in use: k8s.gcr.io, docker.io
```
Cleaner alternative:
```bash
k get pod -A -o jsonpath='{..image}' | tr ' ' '\n' | sort -u
```
Get the digest from the running pod and pin it in the manifest:
```bash
k -n kube-system get pod kube-apiserver-cks-master -oyaml | grep imageID
# imageID: docker-pullable://k8s.gcr.io/kube-apiserver@sha256:6ea8c40355df6c6c47050448e1f88cb4a5d618e9e96717818d4e11fcfe156ee0
vim /etc/kubernetes/manifests/kube-apiserver.yaml
#   image: k8s.gcr.io/kube-apiserver:v1.19.3
# → image: k8s.gcr.io/kube-apiserver@sha256:6ea8c40355df6c6c47050448e1f88cb4a5d618e9e96717818d4e11fcfe156ee0
```
> On containerd the `imageID` has no `docker-pullable://` prefix. Copy only `registry/name@sha256:...`.

#### My lab (Dec 6) — tasks 11–12
**List registries in use (one-liner):**
```bash
k get pods -A -o jsonpath='{.items[*].status.containerStatuses[*].image}' | tr ' ' '\n' | cut -d/ -f1 | sort -u
# docker.io · registry.k8s.io
```
- `-oyaml | grep image:` shows every image **twice**: `spec` (as written, e.g. `nginx:1.19`) and `status` (resolved, e.g. `docker.io/library/nginx:1.19`).
- **No registry in the name = `docker.io`**; official images get `library/` added.
- Know the registries in use **before** an allow-list, or you'll block system pods.

**Pin kube-apiserver by digest:**
```bash
cp /etc/kubernetes/manifests/kube-apiserver.yaml ~/
k -n kube-system get pod kube-apiserver-cks-master -o jsonpath='{.status.containerStatuses[0].imageID}{"\n"}'   # take digest BEFORE editing
vi /etc/kubernetes/manifests/kube-apiserver.yaml   # image: registry.k8s.io/kube-apiserver@sha256:e190f9...
k -n kube-system get pod kube-apiserver-cks-master -o yaml | grep -E "image:|imageID"   # spec digest == running imageID ✅
```
> status `image:` may still show `:v1.37.1` (runtime's name for it) — `imageID` is what counts.
> `vi file | grep` → "Output is not to a terminal" — use `grep image: file`.

| | Tag | Digest |
|---|---|---|
| Can change | Yes (re-push) | No (content hash) |
| Protects against | — | Swapped/tampered image |

#### Hands-on 2: Whitelist registries with OPA
**Task:** only images from `docker.io` and `k8s.gcr.io` can be used.
Course files: `course-content/supply-chain-security/secure-the-supply-chain/whitelist-registries/opa/`
```yaml
apiVersion: templates.gatekeeper.sh/v1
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
        not startswith(image, "k8s.gcr.io/")
        msg := "not trusted image!"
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
```
```bash
k run test --image=nginx                    # denied: "nginx" has no registry prefix
k run test --image=docker.io/nginx          # ✅
```
> Short names like `nginx` are expanded to `docker.io/library/nginx` by the runtime, but the **pod spec** still says `nginx`, and that's what OPA sees.

#### My lab (Dec 7) — task 14 (Gatekeeper allow-list)
- My Gatekeeper's CRD offered only `v1alpha1,v1beta1` → template must use **`templates.gatekeeper.sh/v1beta1`** (with `v1`: `no matches for kind`). **Check `k get crd constrainttemplates.templates.gatekeeper.sh` before copying YAML.**
```yaml
apiVersion: templates.gatekeeper.sh/v1beta1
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
    excludedNamespaces: ["kube-system", "gatekeeper-system"]   # ← don't break system pods
```
Apply template → wait for its CRD → apply constraint.

| Test | Result |
|---|---|
| `k run pod --image=nginx` | **denied** `[pod-trusted-images] not trusted image: nginx` |
| `k run pod --image=docker.io/nginx` | allowed ✅ |
| `quay.io/...` | denied |

- **Why short `nginx` is denied:** admission sees the **raw spec text**; runtime expands to `docker.io/library/nginx` only later. Require fully-qualified names (or a mutation policy).
- **Trap:** without `excludedNamespaces`, the constraint also covers kube-system. Running pods stay (Gatekeeper checks at creation), but the next **recreated** weave pod (`weaveworks/weave-kube`, no prefix) would be denied → node networking breaks later. Check existing violations: `k describe k8strustedimages pod-trusted-images | grep -A20 Violations`.
- Template = the rule (Rego + new kind) · Constraint = where it applies.

#### ImagePolicyWebhook
```
Api Request → ApiServer → Allow/Deny
                 ↕
        AdmissionControllers
                 ↕
        ImagePolicyWebhook ──"kind":"ImageReview"──► External Service
```
The apiserver sends an `ImageReview` to an external service, which answers allow or deny:
```json
{
  "apiVersion":"imagepolicy.k8s.io/v1alpha1",
  "kind":"ImageReview",
  "spec":{
    "containers":[
      {"image":"myrepo/myimage:v1"},
      {"image":"myrepo/myimage@sha256:beb6bd6a68f114c1dc2ea4b28db81bdf91de202a9014972bec5e4d9171d90ed"}
    ],
    "annotations":{"mycluster.image-policy.k8s.io/ticket-1234": "break-glass"},
    "namespace":"mynamespace"
  }
}
```

#### Hands-on 3: Investigate ImagePolicyWebhook (his terminal)
**Task:** investigate ImagePolicyWebhook and use it up to the point where it calls an external service.

**Step 1: enable the plugin only → apiserver won't start**
```bash
vim /etc/kubernetes/manifests/kube-apiserver.yaml
#   - --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook
k get pod
# The connection to the server 10.154.0.2:6443 was refused
cd /var/log/pods/
tail -f kube-system_kube-apiserver-cks-master_<uid>/kube-apiserver/0.log
# Error: failed to initialize admission: couldn't init admission plugin "ImagePolicyWebhook": no config specified
```
✅ **Reproduced on my cluster (v1.37.1):**
```
E1124 12:03:06.158704  1 run.go:72] "command failed" err="failed to apply admission: couldn't init admission plugin \"ImagePolicyWebhook\": no config specified"
```
> `tail` on a log number that no longer exists (`4.log`) → `No such file or directory`. The number increases with every restart, so `ls` the dir first or use `tail -f */kube-apiserver/*.log`.

**Step 2: copy the course files**
```bash
git clone https://github.com/killer-sh/cks-course-environment.git
cp -r cks-course-environment/course-content/supply-chain-security/secure-the-supply-chain/whitelist-registries/ImagePolicyWebhook/ /etc/kubernetes/admission
cd /etc/kubernetes/admission && ll
# admission_config.yaml  apiserver-client-cert.pem  apiserver-client-key.pem
# external-cert.pem      external-key.pem           kubeconf
```

**Step 3: `admission_config.yaml`**
```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AdmissionConfiguration
plugins:
  - name: ImagePolicyWebhook
    configuration:
      imagePolicy:
        kubeConfigFile: /etc/kubernetes/admission/kubeconf
        allowTTL: 50           # seconds to cache an "allow" answer
        denyTTL: 50            # seconds to cache a "deny" answer
        retryBackoff: 500      # ms between retries
        defaultAllow: false    # ← if the external service is unreachable: DENY all pods (fail closed)
```

**Step 4: `kubeconf`** (a kubeconfig that points at the external service, not at a cluster)
```yaml
apiVersion: v1
kind: Config
# clusters refers to the remote service.
clusters:
- cluster:
    certificate-authority: /etc/kubernetes/admission/external-cert.pem  # CA for verifying the remote service.
    server: https://external-service:1234/check-image                   # URL of remote service to query. Must use 'https'.
  name: image-checker
contexts:
- context:
    cluster: image-checker
    user: api-server
  name: image-checker
current-context: image-checker
preferences: {}
# users refers to the API server's webhook configuration.
users:
- name: api-server
  user:
    client-certificate: /etc/kubernetes/admission/apiserver-client-cert.pem  # cert for the webhook admission controller to use
    client-key:  /etc/kubernetes/admission/apiserver-client-key.pem          # key matching the cert
```

**Step 5: apiserver manifest: flag + volumeMount + hostPath** (same rule as 6.5/8.x!)
```yaml
    - --admission-control-config-file=/etc/kubernetes/admission/admission_config.yaml
    - --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook
    volumeMounts:
    - mountPath: /etc/kubernetes/admission
      name: k8s-admission
      readOnly: true
  volumes:
  - hostPath:
      path: /etc/kubernetes/admission
      type: DirectoryOrCreate
    name: k8s-admission
```

**Step 6: test**
```bash
k -n kube-system get pod                     # apiserver back, all Running
k run test --image=nginx
# Error from server (Forbidden): pods "test" is forbidden: Post "https://external-service:1234/check-image?timeout=30s":
#   dial tcp: lookup external-service on 169.254.169.254:53: no such host
```
✅ That's the goal: the apiserver **calls the external service**. It doesn't exist, and with `defaultAllow: false` → pod denied.
Set `defaultAllow: true` → pods are allowed while the service is unreachable (fail open). Note: static pods/control plane already running are not affected.
Example real backend: https://github.com/flavio/kube-image-bouncer

> **Exam pattern:** "ImagePolicyWebhook is configured but incomplete, fix it": check the flag in `--enable-admission-plugins`, `--admission-control-config-file`, the volume mount, the `kubeConfigFile` path, the `server:` URL, and `defaultAllow` (usually must be `false`).

#### My lab — Topic 3 task 15: ImagePolicyWebhook from scratch (Dec 7)
**Key idea:** ImagePolicyWebhook has **no rules inside Kubernetes**. For every pod create, the apiserver sends an `ImageReview` (the image names) to an **external backend** and asks "allowed?". All allow/deny logic lives in that backend. In the exam you only configure the **apiserver side**.

**Files in `/etc/kubernetes/admission/`:**
| File | What it is |
|---|---|
| `admission_config.yaml` | AdmissionConfiguration: points to the kubeconf + TTLs + `defaultAllow` |
| `kubeconf` | kubeconfig *for the backend*: `clusters` = the backend (`server: https://external-service:1234/check-image`, its CA); `users` = the apiserver's client cert/key to authenticate to the backend |
| `external-cert.pem` / `external-key.pem` | backend server cert (SAN `external-service`, serverAuth) |
| `apiserver-client-cert.pem` / `-key.pem` | client cert the apiserver presents (CN=kube-apiserver, clientAuth) — **not** the ones in `/etc/kubernetes/pki`, you create your own (or they're given) |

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
        defaultAllow: false
```

**Apiserver wiring** (backup first: `cp /etc/kubernetes/manifests/kube-apiserver.yaml ~/apiserver-before-ipw.yaml`):
```yaml
    - --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook
    - --admission-control-config-file=/etc/kubernetes/admission/admission_config.yaml
    volumeMounts:
    - mountPath: /etc/kubernetes/admission
      name: k8s-admission
      readOnly: true
  volumes:
  - hostPath:
      path: /etc/kubernetes/admission
      type: DirectoryOrCreate
    name: k8s-admission
```

**How to test it (no rules needed — the missing backend IS the test):**
```bash
# defaultAllow: false → fail CLOSED
k run pod --image=nginx
# Error from server (Forbidden): pods "pod" is forbidden: Post "https://external-service:1234/check-image?timeout=30s": dial tcp: lookup external-service on 172.31.0.2:53: no such host

# switch to fail OPEN
sed -i 's/defaultAllow: false/defaultAllow: true/' /etc/kubernetes/admission/admission_config.yaml
crictl stop $(crictl ps -q --name kube-apiserver)     # config is only read at startup → restart
k run test2 --image=docker.io/nginx
# pod/test2 created   (full name because the Gatekeeper constraint from task 14 still denies short "nginx")

# revert
cp ~/apiserver-before-ipw.yaml /etc/kubernetes/manifests/kube-apiserver.yaml
```

**My troubleshooting:**
- `unable to read client-cert /etc/kubernetes/admission/apiserver-client-cert.pem ... no such file or directory` → I was reading a log (`6.log`, 09:32) that was written **before** I created the certs (09:34). Kubelet back-off delays the next retry (up to 5 min). Compare log timestamp vs file timestamp; force a retry with `mv manifest /tmp && sleep 5 && mv back`.
- `kubeConfigFile` pointed at the **directory** → must be the kubeconf **file**.
- After `crictl stop` I tailed `7.log` and saw Gatekeeper "failing open ... context deadline exceeded" → that was the **old** container's log; the new one writes `8.log`. Gatekeeper warnings at apiserver startup are harmless (webhook not reachable yet, `failurePolicy: Ignore`).
- Always pick the newest log: `ls -t /var/log/pods/kube-system_kube-apiserver-*/kube-apiserver/ | head -1`
- Admission plugins stack: a pod must pass **all** of them (ImagePolicyWebhook + Gatekeeper here).

#### Section summary
- How k8s works with registries
- Image tags and digests
- Whitelist registries with OPA
- ImagePolicyWebhook

### 9.x Topic 3 review — lessons from my self-test (Dec 7)
| My answer / gap | Correct |
|---|---|
| `chmod a-w` "because it's for all users" | Both are for all users. On a **directory**, `x` = permission to enter it. `chmod 444` sets exactly `r--r--r--` → **removes `x`** → nobody can read files inside `/etc`. `a-w` only removes `w`, keeps `r-x`. `chmod` must come **before** `USER appuser` (only root can chmod) |
| kubesec pod-level `runAsNonRoot` ignored ✅ | kubesec checks **container-level** `securityContext`. Command: `docker run -i kubesec/kubesec:512c5e0 scan /dev/stdin < pod.yaml` |
| `trivy scan -q -s=HIGH,CRITICAL ...`, forgot fix flag | **No `trivy scan`** → `trivy image -q -s HIGH,CRITICAL --ignore-unfixed nginx:1.19` · CVE check: `trivy image -q nginx:1.19 \| grep CVE-2021-23017` |
| `trivy scan --format=cyclonedx --out=sbom.json nginx:1.19` / `trivy sbom sobs.json` | `trivy image --format cyclonedx --output sbom.json nginx:1.27` → `trivy sbom sbom.json` (read the tag/filename in the question!) |
| Digest via `-oyaml` → `status.imageID` ✅, then `replace --force` | Faster: `k get pod mypod -o jsonpath='{.status.containerStatuses[0].imageID}'` · `image` is **mutable** on a running pod → `k set image pod/mypod mypod=nginx@sha256:<digest>` (no force needed) |
| cosign 404 = wrong digest, take it from `docker push` ✅ | Trap: signed the **multi-arch index** digest, not the digest of the image actually pushed |
| Gatekeeper denies `nginx` — no registry ✅; kube-system "could break upgrades/restarts" ✅ | Admission sees the **raw string** `nginx`; expansion to `docker.io/library/nginx` happens later in containerd. System pods (coredns, kube-proxy, weave, Gatekeeper itself) pull from other registries → blocked on restart |
| IPW: plugin flag, policy path, certs, kubeconf | Missing: **volumeMount + hostPath volume** for `/etc/kubernetes/admission` (else "no such file") and `kubeConfigFile` → the kubeconf **file**. Exam usually **gives** certs + kubeconf; you fix flags, mount, config path, `defaultAllow` |
| Backend unreachable, pods still created → `defaultAllow: true` ✅ | `false` = fail closed (exam usually wants this) |

**Weak spots to drill:** `trivy image` (not `scan`) + `--ignore-unfixed`, the `x` bit on directories, the ImagePolicyWebhook volumeMount, and reading tags/filenames exactly.

### 9.5 SBOM — Software Bill of Materials
*Curriculum gap section. "Understand your supply chain (e.g. SBOM, CI/CD, artifact repositories)".*

#### Concept
- SBOM = machine-readable **inventory of every component** (OS packages, libraries + versions, licenses) in an image/artifact.
- Answers "**are we affected by CVE-X / package-Y?**" without re-pulling and re-scanning every image.
- Formats: **SPDX** (Linux Foundation, `.spdx` / `.spdx.json`) and **CycloneDX** (OWASP, `.cdx.json`).
- Workflow: **build → generate SBOM → (sign/attach to image) → store → scan SBOM for CVEs continuously**.
- Tools: **trivy** (generate + scan), **bom** (k8s-sigs, SPDX), syft/grype.

#### Hands-on 1: Generate SBOMs with Trivy
```bash
trivy image --format cyclonedx --output nginx.cdx.json nginx:1.25
trivy image --format spdx-json --output nginx.spdx.json nginx:1.25
jq '.components | length' nginx.cdx.json                                         # number of components
jq -r '.components[] | "\(.name) \(.version)"' nginx.cdx.json | grep -i openssl  # find a package + version
```

#### Hands-on 2: Scan the SBOM (not the image)
```bash
trivy sbom nginx.cdx.json
trivy sbom --severity CRITICAL -q nginx.spdx.json
```

#### Hands-on 3: `bom` (kubernetes-sigs) — SPDX
```bash
curl -L -o /usr/local/bin/bom https://github.com/kubernetes-sigs/bom/releases/latest/download/bom-amd64-linux && chmod +x /usr/local/bin/bom
bom generate --image registry.k8s.io/kube-apiserver:v1.37.1 --format json --output apiserver.spdx.json
bom document outline apiserver.spdx.json | head -40          # tree of packages
bom document outline apiserver.spdx.json | grep -i <pkg>
```

#### My lab (Dec 6) — tasks 9–10
```bash
trivy image --format cyclonedx --output nginx.cdx.json nginx:1.27-alpine
trivy image --format spdx-json --output nginx.spdx.json nginx:1.27-alpine
jq -r '.components[] | "\(.name) \(.version)"' nginx.cdx.json | grep -iE "ssl|crypto"   # CycloneDX → .components[].version
jq -r '.packages[] | "\(.name) \(.versionInfo)"' nginx.spdx.json | grep -iE "ssl|crypto" # SPDX → .packages[].versionInfo
# libcrypto3 3.3.3-r0 · libssl3 3.3.3-r0  (ssl_client = busybox helper, not openssl)
jq '.components | length' nginx.cdx.json    # 69
jq '.packages | length' nginx.spdx.json     # 70 (SPDX adds a root package for the image itself)
trivy sbom -q -s CRITICAL nginx.cdx.json | grep Total    # Total: 3 (CRITICAL: 3) = same as image scan ✅
```
- INFO `"--format cyclonedx" disables security scanning` → an SBOM is only the **ingredients list**; scan it separately with `trivy sbom`.
- **Why scan an SBOM:** re-check for newly published CVEs anytime without pulling/unpacking the image again; fast (text file); works for images you can't access.

| | CycloneDX | SPDX |
|---|---|---|
| From | OWASP | Linux Foundation (ISO) |
| Packages | `.components[]` (`.version`) | `.packages[]` (`.versionInfo`) |
| Trivy | `--format cyclonedx` | `--format spdx-json` / `spdx` |

> Exam patterns: "Which of these 3 images contains `libcrypto3` version X? Generate an SPDX SBOM of image Y to `/opt/x.spdx`. Scan the given SBOM and write CRITICAL CVEs to a file." → know `trivy image --format`, `trivy sbom`, `bom generate`, `bom document outline`.

---

### 9.6 Sign & Verify Images (cosign) + KubeLinter
*Curriculum gap section. "Secure your supply chain: … sign and validate artifacts" / static analysis.*

#### cosign — key-based signing
Lab uses **ttl.sh** (free anonymous registry, images expire) so no account is needed:
```bash
# install
curl -LO https://github.com/sigstore/cosign/releases/latest/download/cosign-linux-amd64 && install -m 755 cosign-linux-amd64 /usr/local/bin/cosign
# key pair (empty password for the lab)
COSIGN_PASSWORD="" cosign generate-key-pair               # → cosign.key, cosign.pub
# push an image
docker pull nginx:1.25 && docker tag nginx:1.25 ttl.sh/ibra-nginx:1h && docker push ttl.sh/ibra-nginx:1h
DIGEST=$(docker inspect --format='{{index .RepoDigests 1}}' ttl.sh/ibra-nginx:1h); echo $DIGEST    # sign by DIGEST, not tag
# sign + verify
COSIGN_PASSWORD="" cosign sign --yes --key cosign.key $DIGEST
cosign verify --key cosign.pub $DIGEST | jq        # "The cosign claims were validated" ✅
cosign verify --key cosign.pub ttl.sh/ibra-nginx-unsigned:1h   # Error: no matching signatures
```
> Use `docker inspect ... RepoDigests` and pick the ttl.sh entry (index may be 0 or 1).
> Attach an SBOM as attestation: `cosign attest --yes --key cosign.key --type cyclonedx --predicate nginx.cdx.json $DIGEST`; verify with `cosign verify-attestation --key cosign.pub --type cyclonedx $DIGEST`.

#### cosign — complete guide (not in the video; written from my lab + sigstore docs)

##### 1. What problem does it solve?
| Question | Answered by |
|---|---|
| Is this exactly the image I tested? | **Digest** (`@sha256:…`) — content hash |
| **Who** built/published this image? Was it approved? | **Signature** (cosign) |
| Does the cluster **refuse** images that aren't signed? | **Admission control** (Kyverno, sigstore policy-controller, ImagePolicyWebhook backend) |
A digest alone doesn't stop an attacker from pushing their own image and getting you to use its digest. A signature proves it came from the holder of **your** private key.

##### 2. Concepts
- **Key pair:** `cosign.key` = private, encrypted with a password → **signs** (keep secret, e.g. CI secret). `cosign.pub` = public → **verifies** (share freely, give to the cluster).
- **Signature storage:** cosign stores the signature **in the same registry, next to the image** (no extra server). Classic format: a tag `sha256-<digest>.sig`; newer cosign versions may attach it via OCI referrers. List what's attached: `cosign tree <image@digest>`.
- **Transparency log (Rekor):** by default the signature is also recorded in sigstore's public, append-only log (that's the legal notice it prints). `--tlog-upload=false` skips it for private/air-gapped use.
- **Key-based vs keyless:** key-based = your own key pair (what I did, exam-relevant). Keyless = no key file; you log in with OIDC (GitHub/Google) and get a short-lived certificate; verify with `--certificate-identity` + `--certificate-oidc-issuer`.
- **Always sign the digest, never a tag** — a tag can be moved to another image after signing.

##### 3. Full workflow
```bash
# install
curl -LO https://github.com/sigstore/cosign/releases/latest/download/cosign-linux-amd64 && install -m 755 cosign-linux-amd64 /usr/local/bin/cosign && cosign version

# key pair (password can come from env instead of the prompt)
COSIGN_PASSWORD="<pw>" cosign generate-key-pair          # → cosign.key + cosign.pub

# push image (ttl.sh = free anonymous registry, :1h = auto-delete after 1 hour)
docker pull nginx:1.27-alpine && docker tag nginx:1.27-alpine ttl.sh/ibra-nginx:1h && docker push ttl.sh/ibra-nginx:1h
#   → last line: "1h: digest: sha256:62223d… size: 2495"   ← THIS is the digest to sign

# sign by digest
DIGEST=ttl.sh/ibra-nginx@sha256:62223d...
COSIGN_PASSWORD="<pw>" cosign sign --yes --key cosign.key $DIGEST     # --yes = accept tlog notice non-interactively

# verify
cosign verify --key cosign.pub $DIGEST | jq
```
Successful verify prints:
```
- The cosign claims were validated
- Existence of the claims in the transparency log was verified offline
- The signatures were verified against the specified public key
[{"critical":{"identity":{"docker-reference":"ttl.sh/ibra-nginx@sha256:62223d…"},"image":{"docker-manifest-digest":"sha256:62223d…"},"type":"https://sigstore.dev/cosign/sign/v1"},"optional":{}}]
```
→ the signature is bound to the **exact digest**.

##### 4. Failure messages
| Message | Meaning |
|---|---|
| `Error: no signatures found` | Image was never signed |
| `Error: no matching signatures` | Signed, but with a **different key** (or tampered) |
| `HEAD …/manifests/sha256:…: 404 Not Found` | Registry doesn't have that digest (wrong digest, or ttl.sh image expired) |
| Wrong password | `decrypt: encrypted: decryption failed` |

##### 5. Extras
```bash
# add metadata to a signature and require it on verify
COSIGN_PASSWORD="<pw>" cosign sign --yes --key cosign.key -a env=prod -a team=platform $DIGEST
cosign verify --key cosign.pub -a env=prod $DIGEST

# see what's attached to an image (signatures, attestations, SBOMs)
cosign tree $DIGEST

# attach an SBOM as a signed attestation (links 9.5 SBOM + signing)
COSIGN_PASSWORD="<pw>" cosign attest --yes --key cosign.key --type cyclonedx --predicate nginx.cdx.json $DIGEST
cosign verify-attestation --key cosign.pub --type cyclonedx $DIGEST | jq -r '.payload' | base64 -d | jq '.predicateType'

# private use: don't publish to the public transparency log
COSIGN_PASSWORD="<pw>" cosign sign --yes --tlog-upload=false --key cosign.key $DIGEST
```

##### 6. The digest trap (my lab)
`docker inspect` → RepoDigests showed `65645c…` for both `nginx@` and `ttl.sh/ibra-nginx@` = Docker Hub's **multi-architecture index** (one entry per CPU type). `docker push` uploads only the local single-platform image → registry stores a **different** digest:
```
i Info → Not all multiplatform-content is present and only the available single-platform image was pushed
         sha256:65645c… -> sha256:62223d…
```
Signing `65645c…` → 404. **Rule: use the digest from the `docker push` output** (or `crane digest <image>` / `docker buildx imagetools inspect <image>`), not a local `docker inspect`.

##### 7. Enforcing in the cluster (concept — not lab-tested)
Kyverno `ClusterPolicy` that only admits pods whose images (matching a pattern) are signed by my key:
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: verify-signed-images
spec:
  webhookTimeoutSeconds: 30
  rules:
  - name: require-cosign-signature
    match:
      any:
      - resources:
          kinds: [Pod]
    verifyImages:
    - imageReferences:
      - "ttl.sh/ibra-*"
      failureAction: Enforce        # older Kyverno: spec.validationFailureAction: Enforce
      attestors:
      - entries:
        - keys:
            publicKeys: |-
              -----BEGIN PUBLIC KEY-----
              <contents of cosign.pub>
              -----END PUBLIC KEY-----
```
Unsigned image → pod rejected by the admission webhook. Alternatives: sigstore **policy-controller** (`ClusterImagePolicy`), or an ImagePolicyWebhook backend (9.4).

##### 8. Exam relevance
- Curriculum item: "Secure your supply chain: … **sign and validate artifacts**". Expect at most: run `cosign verify` with a given public key and act on the result (e.g. delete/scale workloads using an image that fails), or answer which images are signed.
- Know: `cosign verify --key <pub> <image@digest>` and how to read OK vs `no signatures found` / `no matching signatures`.
- Allowed-docs list for the exam may not include sigstore docs — know the verify command by heart.

#### My lab (Dec 6) — task 13 (cosign)
- **Digest trap:** `docker inspect` RepoDigests showed `65645c…` for both `nginx@` and `ttl.sh/ibra-nginx@` = Docker Hub's **multi-arch index**. `docker push` uploads only the local single-platform image → **different digest**: `Not all multiplatform-content is present … sha256:65645c… -> sha256:62223d…`. Signing `65645c…` → `HEAD …/manifests/sha256:65645c…: 404 Not Found`.
- **Rule:** use the digest from the **push output** (`1h: digest: sha256:…`) — what the registry actually stored.
```bash
DIGEST=ttl.sh/ibra-nginx@sha256:62223d644fa2...   # from `docker push` output
COSIGN_PASSWORD="<pw>" cosign sign --yes --key cosign.key $DIGEST
cosign verify --key cosign.pub $DIGEST | jq
# - The cosign claims were validated
# - Existence of the claims in the transparency log was verified offline
# - The signatures were verified against the specified public key
cosign verify --key cosign.pub ttl.sh/ibra-httpd:1h   # Error: no signatures found ✅
```
- `no signatures found` = unsigned · `no matching signatures` = signed by a different key. Both = fail.
- ttl.sh `:1h` images expire → later 404 on everything.
- Shell: `echo DIGEST` prints the word; `echo $DIGEST` prints the value; `$DIGEST` alone tries to run it.

| Tool | Proves |
|---|---|
| Digest | Content unchanged |
| Signature | Who published it |
| Admission (Kyverno/policy-controller) | Cluster refuses unsigned images |

**Enforcing in-cluster** (concept): an admission controller verifies signatures before pods start — **Kyverno** `verifyImages`, **sigstore policy-controller**, or ImagePolicyWebhook backend (9.4). Combined with the registry allow-list (OPA, 9.4) and digests.

#### KubeLinter — static analysis of YAML/Helm
```bash
curl -LO https://github.com/stackrox/kube-linter/releases/latest/download/kube-linter-linux.tar.gz && tar xzf kube-linter-linux.tar.gz -C /usr/local/bin kube-linter
k run nginx --image=nginx $do > pod.yaml
kube-linter lint pod.yaml
# pod.yaml: (object: <no namespace>/nginx /v1, Kind=Pod) container "nginx" does not have a read-only root file system (check: no-read-only-root-fs, remediation: ...)
# ... run-as-non-root, unset-cpu-requirements, unset-memory-requirements, latest-tag ...
kube-linter checks list | less
```
Fix the findings (readOnlyRootFilesystem, runAsNonRoot, resources, image tag) → re-run until `No lint errors found!`.

#### My lab (Dec 5) — task 4 (KubeLinter 0.8.3)
```
kube-linter lint pod.yaml
# latest-tag: "nginx" blocked by BlockList [".*:(latest)$" "^[^:]*$" ...]
# unset-cpu-requirements: cpu request 0
# unset-memory-requirements: memory limit 0
# Error: found 3 lint errors
```
Fix: tag the image (`nginx:stable-alpine3.24-perl`) + `resources.requests` (cpu 50m, memory 34Mi) + `limits` (cpu 100m, memory 68Mi) → `No lint errors found!` ✅
> Only 3 findings because `readOnlyRootFilesystem`/`runAsNonRoot` were already set from the kubesec task.
> Tags like `stable`/`stable-alpine...` still move; strongest pin = version tag (`nginx:1.27.3-alpine`) or digest (`@sha256:`).

| Tool | Checks | Language |
|---|---|---|
| kubesec | Score-based security risk of k8s YAML | fixed rules |
| KubeLinter | Lint k8s YAML/Helm against best-practice checks | fixed + configurable |
| conftest | Your own policies on any JSON/YAML/Dockerfile | Rego |

---

## 10. Domain 6 — Monitoring, Logging & Runtime Security

### 10.x Topic 5 review — lessons from my self-test (Dec 14)
| My answer / gap | Correct |
|---|---|
| `ps auxz etcd` for the PID | `ps auxZ` shows **security labels** (AppArmor), not a PID finder → **`pgrep -x etcd`** |
| `strace pid -f` | `strace -f -cw -p $(pgrep -x etcd)` — `-p` attach, `-f` threads, `-c` summary, `-w` wall time |
| PID "via image + ps" | `k get pod web -o wide` → on node: `pgrep -x nginx` or `crictl inspect $(crictl ps -q --name web) \| grep '"pid"'` |
| environ needs `-a` | Works, but one line. One per line: `tr '\0' '\n' < /proc/<PID>/environ`. "Binary" because vars are **NUL-separated** |
| etcd db via `ls` + grep ✅ | `ls -l /proc/$(pgrep -x etcd)/fd \| grep db` → `grep -a <value> /proc/<PID>/fd/<N>` · fix = **encryption at rest** (EncryptionConfiguration + `--encryption-provider-config`) |
| `readOnlyRootFiles: true`, forgot paths | **`readOnlyRootFilesystem: true`** in the **container** securityContext · nginx needs emptyDir on `/var/cache/nginx` + `/run` |
| `1: Operation not permitted` = "blocked by admin" | = a **kernel security layer** (seccomp / AppArmor / missing capability). `30: Read-only file system` = RO root fs |
| Falco files ✅, "only logs" ✅ | Why `.local`: updates overwrite `falco_rules.yaml`; `.local` loads **last** → wins |
| Couldn't write Falco rule | see below |
| Audit order ✅, couldn't write YAML | see below. **First match wins** → specific first, catch-all (no selectors) last |
| grep `verb: deleted` | The verb is **`delete`** (get/list/watch/create/update/patch/delete) |

```yaml
# Falco rule (falco_rules.local.yaml) → then: systemctl restart falco-modern-bpf + check log for LOAD_ERR/Invalid
- rule: Shell in nginx
  desc: shell started in nginx container
  condition: spawned_process and container and container.name = nginx and proc.name in (bash, sh)
  output: time=%evt.time user=%user.name container=%container.name
  priority: WARNING
```
```yaml
# Audit policy
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages: ["RequestReceived"]
rules:
- level: None
  verbs: ["get", "list", "watch"]
- level: Metadata
  resources:
  - group: ""
    resources: ["secrets", "configmaps"]
- level: Request
```
```bash
# Audit investigation
grep db-pass audit.log | grep '"verb":"delete"' | jq '{who: .user.username, as: .impersonatedUser.username, why: .annotations."authorization.k8s.io/reason"}'
```

**Score:** 2 correct (Q3, Q5), 4 partial, 2 wrong (Q1, Q6) — weakest review so far. Concepts solid; gap = **writing commands/YAML from memory**.
**Drill until blind:** `pgrep -x` + `strace -f -cw -p` · `tr '\0' '\n' < /proc/<PID>/environ` · 5-line Falco rule · 3-rule audit policy · jq `{who: .user.username, why: .annotations."authorization.k8s.io/reason"}`. Exam is open-docs → also practise **finding** the audit policy (kubernetes.io "Auditing") and Falco rule examples (falco.org) fast.

### 10.1 Behavioral Analytics at Host and Container Level

#### Concept
- Syscalls and processes
- strace and /proc
- Tools and scenarios: **Falco**

#### Kernel vs user space (recap, see 4.2)
```
USER SPACE    Applications (Firefox, Curl)  →  Libraries (glibc, libxyz)
              ─── seccomp / AppArmor ───   ← filter BEFORE the syscall reaches the kernel
KERNEL SPACE  Syscall Interface (getpid(), reboot()) → Linux Kernel → Hardware
```
Containers (docker/containerd) are just processes in user space making syscalls to the **same** kernel.
Full syscall list: https://man7.org/linux/man-pages/man2/syscalls.2.html ("the fundamental interface between an application and the Linux kernel").

#### strace
- Intercepts and logs **system calls** made by a process.
- Logs and displays **signals** received by a process.
- Diagnostic, learning, debugging.
```
strace
  -o filename    write output to a file
  -v             verbose
  -f             follow forks (child processes/threads)
  -cw            count and summarise (wall time)
  -p pid         attach to a running process
  -P path        only syscalls touching this path
```

#### Hands-on 1: strace "ls" (his terminal)
**Task:** investigate what it does and find all syscalls.
```bash
strace ls /              # every syscall line by line, ends with "+++ exited with 0 +++"
strace -cw ls /          # summary table
```
```
% time     seconds  usecs/call     calls    errors syscall
 19.51    0.001188          40        30           mmap
 16.08    0.000979          41        24           openat
 14.78    0.000900          36        25           fstat
 13.71    0.000835          32        26           close
  8.33    0.000507          42        12           mprotect
  ...
  5.24    0.000319          40         8         8 access
  3.68    0.000224         224         1           execve
  1.63    0.000099          50         2           getdents
100.00    0.006090                   156        10 total
```
> A simple `ls` makes ~156 syscalls. `openat` + `getdents` = open the directory and read the entries, `write` = print.

#### /proc directory
- Information and connections to processes and kernel.
- Study it to learn how processes work.
- Configuration and administrative tasks.
- Contains files that don't exist, yet you can access these (virtual filesystem, generated by the kernel).
- `/proc/<PID>/`: `exe` (binary), `cmdline`, `environ`, `fd/` (open files), `root/` (process root fs), `status`, `ns/`, `cgroup`.

#### Hands-on 2: strace and /proc on etcd (his terminal)
**Task:** strace Kubernetes etcd: 1. list syscalls, 2. find open files, 3. read secret value 😈
```bash
ps aux | grep etcd                         # PID e.g. 3502
strace -p 3502 -f                          # live syscalls (futex, epoll_pwait, read, write …)
strace -p 3502 -f -cw                      # Ctrl+C after a few seconds → summary
#  … write 223, fdatasync 16, read 180 (86 errors), pwrite64, epoll_ctl, accept4, openat …
cd /proc/3502 && ls -lh exe                # exe -> /usr/local/bin/etcd
cd fd && ls -l                             # 0..87 → sockets, pipes, and the etcd db file
ls -l | grep db                            # e.g. 7 -> /var/lib/etcd/member/snap/db
tail -f 7                                  # binary bbolt db: you can see node names, leases, member URLs
```
Read a secret straight from etcd's open db file:
```bash
k create secret generic credit-card --from-literal cc=1111222233334444
cat 7 | grep 1111222233334444              # "Binary file (standard input) matches"
cat 7 | strings | grep 1111222233334444    # 1111222233334444  ← plain text!
```
> Without **encryption at rest** (8.1/8.x), anyone with root on the control plane reads secrets via `/proc/<etcd-pid>/fd/`. With aescbc you'd only see `k8s:enc:aescbc:v1:...`.

#### Hands-on 3: /proc access env variables (his terminal)
**Task:** create an Apache pod with a secret as environment variable and read that secret from the host filesystem.
```bash
k run apache --image=httpd --env SECRET=5555666677778888 -oyaml --dry-run=client > apache.yaml
k -f apache.yaml create
k get pod apache -o wide                     # → node cks-worker
# on the worker:
ps aux | grep httpd                          # several httpd processes
pstree -p                                    # find the parent httpd PID, e.g. 28696
cd /proc/28696
ls -lh exe                                   # exe -> /usr/local/apache2/bin/httpd
ls -lha fd                                   # 0 -> /dev/null, 1/2 -> pipes, 3 -> socket
cat environ
# ...HTTPD_VERSION=2.4.46HOSTNAME=apache...SECRET=5555666677778888HTTPD_PREFIX=/usr/local/apache2...
cat environ | tr '\0' '\n' | grep SECRET     # readable version (entries are NUL-separated)
```
> 🔴 **Secrets as environment variables can be read from anyone who can access /proc on the host.** Prefer secret volumes (and restrict node access).

#### Falco
- Cloud-native runtime security (**CNCF**). Originally created by **Sysdig**.
- **ACCESS:** deep kernel tracing built on the Linux kernel.
- **ASSERT:** describe security rules against a system (+ default ones), detect unwanted behaviour.
- **ACTION:** automated response to security violations.

Docs: https://falco.org/docs · fields: https://falco.org/docs/rules/supported-fields · k8s docs "Auditing with Falco" (old v1.16 page).

#### Hands-on 4: Install Falco on the worker node
Course `Resources.md` (old, pinned):
```bash
curl -s https://falco.org/repo/falcosecurity-packages.asc | apt-key add -
echo "deb https://download.falco.org/packages/deb stable main" | tee -a /etc/apt/sources.list.d/falcosecurity.list
apt-get update -y
apt-get install -y linux-headers-$(uname -r)
apt-get install -y falco=0.32.1
```
**What I used (2026):** `apt-key` is deprecated, and current Falco uses the **modern eBPF** driver (no kernel headers/module needed):
```bash
curl -fsSL https://falco.org/repo/falcosecurity-packages.asc | gpg --dearmor -o /usr/share/keyrings/falco-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/falco-archive-keyring.gpg] https://download.falco.org/packages/deb stable main" > /etc/apt/sources.list.d/falcosecurity.list
apt-get update && apt-get install -y falco           # choose "Modern eBPF" in the dialog
systemctl status falco-modern-bpf --no-pager
```

#### My install log explained (Falco 0.45.2, Nov 2026)
| Log line | Meaning |
|---|---|
| `falco-modern-bpf.service` / `Opening 'syscall' source with modern BPF probe` | Modern eBPF driver: no kernel module |
| `Loaded plugin 'container@0.7.6'` + many runtime sockets | Since 0.41 container/k8s metadata comes from a plugin. It tries every socket; only `/run/containerd/containerd.sock` exists, the rest is harmless |
| `falco_rules.yaml \| schema validation: ok` | Default rules. **Don't edit**: overwritten on updates |
| `falco_rules.local.yaml \| schema validation: none` | **My custom rules / overrides.** `none` = empty file |
| `falcoctl ... falco-rules:5, check every: 168h` | Weekly automatic default-rule updates |
| `health webserver ... listening on 0.0.0.0:8765` | Health endpoint on all interfaces |

#### Hands-on 5: Look at existing Falco rules (his terminal, Falco 0.2x)
```bash
cd /etc/falco && ls
# falco.yaml  falco_rules.local.yaml  falco_rules.yaml  k8s_audit_rules.yaml  rules.available  rules.d
tail -f /var/log/syslog | grep falco
# Notice Privileged container started (user=root ... container:e30ae569fb2b k8s_weave-npc_weave-net-... image=weaveworks/weave-npc:2.7.0)
# Error File below /etc opened for writing (user=root ... command=vim falco.yaml ... file=/etc/falco/.falco.yaml.swp program=vim ... container_id=host)
```
> Just editing `falco.yaml` with vim on the host triggers "File below /etc opened for writing". Falco watches the **host** too (`container_id=host`).
> Better than syslog: `journalctl -u falco-modern-bpf -f`

#### Hands-on 6: Use Falco to find malicious processes inside containers
```bash
k exec -it apache -- bash                    # → Notice/Warning: "A shell was spawned in a container with an attached terminal"
k exec apache -- cat /etc/shadow             # → Warning: Sensitive file opened for reading by non-trusted program
k exec apache -- sh -c 'echo x >> /etc/passwd'   # → Error: File below /etc opened for writing
```

#### Hands-on 7: Change a Falco rule's output (from my lab)
Override in `/etc/falco/falco_rules.local.yaml` (copy the whole rule, change only the output):
```yaml
- rule: Terminal shell in container
  desc: A shell was used as the entrypoint/exec point into a container with an attached terminal.
  condition: >
    spawned_process
    and container
    and shell_procs
    and proc.tty != 0
    and container_entrypoint
    and not user_expected_terminal_shell_in_container_conditions
  output: A shell was spawned in a container with an attached terminal | %user.name, %evt.time, %container.id, %container.name
  priority: WARNING
  tags: [maturity_stable, container, shell, mitre_execution, T1059]
```
Or only replace the output (Falco ≥ 0.36):
```yaml
- rule: Terminal shell in container
  output: A shell was spawned | %evt.time,%container.id,%container.name,%user.name
  override:
    output: replace
```
Run in the foreground to see output directly: `falco` (Ctrl+C prints a summary: events detected, rule counts by severity).

**My result:**
```
08:53:44.924191745: Warning A shell was spawned in a container with an attached terminal | root, 08:53:44.924191745, 188e0dd5f672, apache container_id=188e0dd5f672 container_name=apache container_image_repository=docker.io/library/httpd container_image_tag=latest k8s_pod_name=apache k8s_ns_name=default
Events detected: 1 · WARNING: 1 · Terminal shell in container: 1
```
**In the video (Falco 0.26):** task slide = Rule *"A shell was spawned in a container with an attached terminal"*, Output format `TIME,USER-NAME,CONTAINER-NAME,CONTAINER-ID`, Priority `WARNING`.
```bash
cd /etc/falco && ls -lh
grep -r "A shell was spawned in a container with an attached terminal" .   # → ./falco_rules.yaml   find the rule by its output text!
falco --list=syscall | less                     # all available fields (or: falco.org/docs/rules/supported-fields)
```
His run ended with: `Events detected: 3 · NOTICE: 1 · INFO: 2 · Launch Privileged Container: 2 · Terminal shell in container: 1`.
Section summary: syscalls · pods/containers/processes · strace /proc · Falco.

**Gotcha: extra fields appended after my output.** It isn't the old rule. It's `append_output.suggested_output: true` in `falco.yaml` (the container plugin appends `container_id=… k8s_ns_name=…` to every rule).
```bash
grep -n "suggested_output:" /etc/falco/falco.yaml                   # line ~799
sed -i 's/suggested_output: true/suggested_output: false/' /etc/falco/falco.yaml
systemctl restart falco-modern-bpf
```
> Exam: tasks say "change the output format to `time,container-id,container-name,user-name`". Appended fields don't hurt. Useful fields: `%evt.time %container.id %container.name %user.name %proc.name %proc.cmdline %k8s.pod.name %k8s.ns.name`.

#### My lab — Topic 5 task 1: strace (Dec 10, cks-master)
**Big picture:** a program can't touch files/network/screen itself — it **asks the kernel** (syscall). strace sits in between and prints every request + answer. Same layer seccomp filters.

```bash
strace ls /                                            # every syscall
strace ls / 2>&1 | grep -E "openat|getdents|write"     # 2>&1: strace writes to stderr, pipe only carries stdout
strace -cw ls /                                        # -c count table · -w wall-clock time
strace -f -p <PID>                                     # attach to running process · -f follow threads/children
strace -f -cw -p <PID>                                 # summary for running process → Ctrl+C prints table, process keeps running
```
**Reading a line:** `openat(AT_FDCWD, "/", O_RDONLY|O_DIRECTORY) = 3` → name(where, what, how) = result (handle 3, or `-1 ENOENT` = failed + error)

| `ls /` syscall | In plain words |
|---|---|
| `execve("/usr/bin/ls")` | start the program (always first) |
| `openat(".../libc.so.6") = 3` + `mmap` | open + load shared libraries (most calls = startup overhead) |
| `openat(".../C.UTF-8/LC_...") = -1 ENOENT` | locale file not found → tries `C.utf8` (the 12 harmless errors) |
| `openat(AT_FDCWD, "/", O_DIRECTORY) = 3` | open the directory → **file descriptor 3** (ticket number) |
| `getdents64(3, …) = 696` / `= 0` | read entries of fd 3 (26 names) / nothing left |
| `close(3)` | give the ticket back |
| `write(1, "bin boot etc …")` | write to fd 1 = **stdout** (0 stdin, 2 stderr) |
| `exit_group(0)` | done, exit code 0 |

**Summary columns:** `% time` share · `seconds`/`usecs/call` total/avg · `calls` · `errors` (failed calls)

**etcd (`attached with 9 threads`, ~20 s):**
| Syscall | Meaning |
|---|---|
| `futex` (68% time) | threads **waiting on locks** — not work |
| `epoll_pwait` (23%) | **waiting for network events** |
| `nanosleep` | short sleeps |
| `clock_gettime` (12,778 calls, most) | time checks for heartbeats/timeouts — cheap |
| `fdatasync` (26) | **force data to disk** (etcd persisting a write) |
| `accept4` | accept new connection (apiserver) |
| `read`/`write` errors | mostly `EAGAIN` = "no data yet" → normal |
- `[pid 5034]` = which thread · `<unfinished ...>` / `<... resumed>` = another thread printed in between.
- `read(38, "\27\3\3\0/<\265D…")` = encrypted **TLS** network data (`\27\3\3` = TLS record start).
> Idle server = mostly waiting (futex/epoll/nanosleep). **Suspicious:** `execve` of shells/tools, `connect` to unknown IPs, `openat` on `/etc/shadow`, secrets, SA tokens.

**Finding the right PID** — `ps aux | grep etcd` is confusing: it also matches **kube-apiserver** (`--etcd-servers=…`, `--etcd-cafile=…`) and the `grep` itself.
```bash
pgrep -x etcd                     # -x = exact process NAME → best
ps -C etcd -o pid,cmd             # -C = select by command name; shows PID + full command line
pstree -p | grep etcd             # process tree with PIDs → take the top etcd(PID)
crictl inspect $(crictl ps -q --name etcd) | grep '"pid"' | head -1   # via the container runtime
```

#### My lab — Topic 5 task 2: /proc investigation (Dec 10)
Setup: `k create secret generic credit-card --from-literal=cc=1111222233334444` · `k run apache --image=httpd --env=SECRET_TOKEN=s3cr3t-in-env`

**Part A — secret in etcd's open files (cks-master):**
```bash
ls -l /proc/$(pgrep -x etcd)/fd | grep db          # 9 -> /var/lib/etcd/member/snap/db  (fd/ entries = symlinks to open files)
cat /proc/4961/fd/9 | grep -aE "credit-card|1111222233334444"
# %/registry/secrets/default/credit-card ...
# cc1111222233334444Opaque      ← plain text, no encryption at rest
```
- `grep: (standard input): binary file matches` → the db is binary → **`-a`** = treat binary as text. `-C5` = 5 lines of context.
- Etcd key format: `/registry/<resource>/<namespace>/<name>`.

**Part B — env secret from the node (where the pod runs):**
```bash
k get pod apache -o wide                           # → cks-worker
pgrep -x httpd | head -1                           # or: crictl inspect $(crictl ps -q --name apache) | grep '"pid"'
tr '\0' '\n' < /proc/6409/environ | grep SECRET    # SECRET_TOKEN=s3cr3t-in-env
```
- `environ` variables are separated by **NUL bytes**, not newlines → `cat` shows one long line, grep says "binary" → `tr '\0' '\n'` (or `grep -a`).
- Mounted secret files are reachable too: `/proc/<PID>/root/<mount path>`.

**Lesson — who should have root on a node? Only cluster admins.**
- Root on **any node** = all secrets of all pods on that node (`/proc/<PID>/environ`, `/proc/<PID>/root/`).
- Root on the **control plane** = **every secret in the cluster** straight from etcd — RBAC doesn't apply.
- Mitigations: etcd **encryption at rest** (EncryptionConfiguration → db holds ciphertext) · secrets as **files** not env (env leaks to logs/crash dumps/child processes) · restrict node login · RBAC on `pods/exec`.

#### My lab — Topic 5 task 4: Falco install + default rule (Dec 10, cks-worker)
**Trap:** the course script installed **Falco 0.32.1** (2022) → only the old **kernel-module** driver → DKMS build fails on kernel 7.0 (`Error! Bad return status for module build`, `dpkg ... exit status 10`). Fix = current Falco + **modern eBPF** (no compiling):
```bash
apt purge -y falco; dkms remove falco/2.0.0+driver --all; rm -f /etc/apt/sources.list.d/falcosecurity.list /var/crash/falco.0.crash
curl -fsSL https://falco.org/repo/falcosecurity-packages.asc | gpg --dearmor -o /usr/share/keyrings/falco-archive-keyring.gpg   # apt-key is deprecated
echo "deb [signed-by=/usr/share/keyrings/falco-archive-keyring.gpg] https://download.falco.org/packages/deb stable main" > /etc/apt/sources.list.d/falcosecurity.list
apt-get update && FALCO_FRONTEND=noninteractive FALCO_DRIVER_CHOICE=modern_ebpf apt-get install -y falco
falco --version; systemctl status falco-modern-bpf --no-pager   # 0.45.2, active (running)
```
| File | Purpose |
|---|---|
| `/etc/falco/falco.yaml` (+ `config.d/`) | **how Falco runs**: output format, outputs, driver |
| `/etc/falco/falco_rules.yaml` | default rules — **don't edit** (updates overwrite) |
| `/etc/falco/falco_rules.local.yaml` | **my rules/overrides** — loaded after the default → wins |

**Trigger + find:**
```bash
journalctl -fu falco-modern-bpf                       # worker: watch live
k exec apache -it -- bash                             # master: trigger
# Notice A shell was spawned in a container with an attached terminal | evt_type=execve user=root ... container_name=apache k8s_pod_name=apache
grep -n -C15 "A shell was spawned in a container with an attached terminal" /etc/falco/falco_rules.yaml | grep "rule:"   # -C5 not enough → widen
grep -n -A20 "rule: Terminal shell in container" /etc/falco/falco_rules.yaml
```
- The normal output does **not** show the rule name — only the rule's `output:` text → grep the text, look above it.
```yaml
- rule: Terminal shell in container
  desc: ...
  condition: >
    spawned_process                 # new process (execve)
    and container                   # inside a container
    and shell_procs                 # bash/sh/zsh…
    and proc.tty != 0               # terminal attached (= the -t in exec -it; without -t no alert)
    and container_entrypoint
    and not user_expected_terminal_shell_in_container_conditions   # empty exception hook
  output: A shell was spawned in a container with an attached terminal | evt_type=%evt.type user=%user.name ...
  priority: NOTICE
  tags: [maturity_stable, container, shell, mitre_execution, T1059]
```
- `spawned_process`, `container`, `shell_procs` = **macros** (reusable building blocks in the same file).

**JSON output → rule name in every alert:**
```bash
grep -n "^json_output" /etc/falco/falco.yaml          # 657:json_output: false  (CONFIG file, not falco_rules.yaml!)
sed -i 's/^json_output: false/json_output: true/' /etc/falco/falco.yaml && systemctl restart falco-modern-bpf
# {"output":"...","priority":"Notice","rule":"Terminal shell in container","source":"syscall","tags":[...],"time":"..."}
journalctl -u falco-modern-bpf -o cat -n 20 | grep '^{' | jq -r '"\(.priority) \(.rule)"'   # -o cat = message only
```

#### My lab — Topic 5 task 5: Falco override + custom rule (Dec 11, cks-worker)
Everything in **`/etc/falco/falco_rules.local.yaml`** (loaded last → wins; never edit `falco_rules.yaml`).

**Override an existing rule** — either copy the whole rule with the same name (what I did; same name = replaces it) or the short way:
```yaml
- rule: Terminal shell in container
  output: SHELL!!! time=%evt.time user=%user.name container=%container.name pod=%k8s.pod.name
  priority: WARNING
  override:
    output: replace
    priority: replace
```
**New rule:**
```yaml
- rule: Package management in container
  desc: Package manager run inside a container
  condition: >
    spawned_process
    and container
    and proc.name in (apt, apt-get, dpkg)
  output: PACKAGE MANAGER!!! time=%evt.time user=%user.name container=%container.name pod=%k8s.pod.name cmd=%proc.cmdline
  priority: ERROR
```
**My mistakes:**
| Mistake | Lesson |
|---|---|
| `condition: apt and apt-get and dpkg` → `LOAD_ERR_COMPILE_CONDITION ... unexpected token after 'apt'` | A condition compares **fields**: `proc.name in (apt, apt-get, dpkg)` |
| `and` between names | One process can't have 3 names → never fires. Use `or` / `in (...)` |
| No `spawned_process and container` | Would fire on every syscall of apt, also on the host |
| Priority WARNING | Task said **ERROR** |
| "Falco stops apt-get" | **Falco never blocks** — detection/alerting only. Blocking = seccomp / AppArmor / admission |
| Fixed the file but no alert | Hot reload had failed (`Critical Falco internal: hot restart failure`) → Falco **silently keeps the old rules**. No new `Loading rules from:` line in the log = not loaded |

```bash
systemctl restart falco-modern-bpf && sleep 3 && journalctl -u falco-modern-bpf -n 8 --no-pager   # want: falco_rules.local.yaml | schema validation: ok, no LOAD_ERR
k exec pod -- apt-get update
journalctl -u falco-modern-bpf -n 5 --no-pager | grep -i package
# Warning SHELL!!! time=10:15:57... user=root container=pod pod=pod ...
# Error PACKAGE MANAGER!!! time=10:15:59... user=root container=pod pod=pod ...   (×4)
```
- **4 alerts for one apt-get:** rule fires per new process; apt-get spawns helpers (`dpkg --print-foreign-architectures`, sub-apt-get…) → each `execve` = one alert. `%proc.cmdline` shows which.
- Fields appended after my output (`container_id=… k8s_ns_name=…`) = `append_output.suggested_output: true` in falco.yaml — harmless.
> Exam habit: after editing Falco rules → **restart + read the startup log**. Broken rule file ≠ Falco down.

---

### 10.2 Immutability of Containers at Runtime

#### Concept
- Immutability
- Container and pod level enforcement
- Scenarios to ensure the pod's containers are immutable

#### Immutability
**Container won't be modified during its lifetime.**
| Mutable | Immutable |
|---|---|
| 1. SSH on VM instance | 1. Create new VM image |
| 2. Stop application | 2. Delete VM instance |
| 3. Update application | 3. Create new VM instance |
| 4. Start application | |

Containers: never patch a running container. Build a new image and redeploy.

**Why immutable?** We always know the state → advanced deployment methods, easy rollback, more reliability, better security (on container level).

#### Enforce on container image level
- Remove bash/shell
- Make filesystem read-only
- Run as user and non-root
→ See 9.1 image hardening. *But what if we have no control of the container (or are too lazy)?* → enforce at pod level:

#### Make manual changes to container — 3 ideas from the slides
| Idea | How | Verdict |
|---|---|---|
| **Command** | `command: chmod a-w -R / && nginx` (lock FS, then start app) | Hacky, mixes logic into the start command |
| **StartupProbe** | startupProbe runs `chmod a-w -R /` (or `rm /bin/bash`) while app container runs | Hacky — misuse of probes, but works |
| **InitContainer** | init container has **Read-Write** to a shared VOLUME, app container only **Read** | Cleaner: prepare data in init, app mounts it read-only |

#### Hands-on 1: StartupProbe for immutability
**Task:** use StartupProbe to remove `touch` and `bash` from container.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: immutable
spec:
  containers:
  - image: httpd
    name: immutable
    startupProbe:
      exec:
        command:
        - rm
        - /bin/touch
        - /bin/bash
      initialDelaySeconds: 1
      periodSeconds: 5
```
```bash
k exec immutable -- touch /tmp/x       # executable file not found
k exec -it immutable -- bash           # executable file not found
```
> Probe must succeed (`rm` exits 0) or the container never becomes Ready. If files are already gone on a retry, `rm` fails → use `rm -f`.

#### Enforce Read-Only Root Filesystem
Using **SecurityContexts** and PodSecurityPolicies (→ today: PSA `restricted`, or OPA/Kyverno to require `readOnlyRootFilesystem`).

#### Hands-on 2: Enforce RO-filesystem (his vim)
**Task:** create Pod SecurityContext to make filesystem Read-Only; ensure some directories are still writeable using emptyDir volume.
```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: immutable
  name: immutable
spec:
  containers:
  - image: httpd
    name: immutable
    securityContext:
      readOnlyRootFilesystem: true
    volumeMounts:
    - name: cache-vol
      mountPath: /usr/local/apache2/logs      # httpd needs to write its pid/logs here
  volumes:
  - name: cache-vol
    emptyDir: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
```
```bash
k logs immutable        # without emptyDir: "Read-only file system: AH00099: could not create /usr/local/apache2/logs/httpd.pid" → CrashLoop
k exec immutable -- touch /test                           # Read-only file system ✅
k exec immutable -- touch /usr/local/apache2/logs/test    # works (emptyDir)
```
Docker equivalent shown on slide: `docker run --read-only --tmpfs /run my-container`

#### RBAC
With RBAC it should be ensured that **only certain people can even edit pod specs** — otherwise anyone can just remove `readOnlyRootFilesystem`.

#### Section summary
- Immutability
- Container image level
- Pod level via Security Context
- RBAC

#### My lab — Topic 5 task 3: readOnlyRootFilesystem + emptyDir (Dec 10)
Without volumes nginx crashes:
```
mkdir() "/var/cache/nginx/client_temp" failed (30: Read-only file system)
open() "/run/nginx.pid" failed (30: Read-only file system)
```
> Error number tells the layer: **`30: Read-only file system`** = RO root fs · **`1: Operation not permitted`** = seccomp / AppArmor / missing capability.

Fixed pod (correct version):
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: immutable
spec:
  volumes:
  - name: cache
    emptyDir: {}
  - name: run
    emptyDir: {}
  containers:
  - name: immutable
    image: nginx
    securityContext:
      readOnlyRootFilesystem: true
    volumeMounts:
    - name: cache
      mountPath: /var/cache/nginx
    - name: run
      mountPath: /run
```
```bash
k exec immutable -- touch /test                    # touch: cannot touch '/test': Read-only file system ✅
k exec immutable -- touch /run/test                # works (emptyDir) ✅
k exec immutable -- touch /var/cache/nginx/test    # works ✅
curl http://$(k get pod immutable -o jsonpath='{.status.podIP}')   # Welcome to nginx! ✅
```
**My mistakes:**
| Mistake | Lesson |
|---|---|
| Named the pod `immortable` instead of `immutable` | Exam checker looks for the **exact name** → whole task = 0 points. Copy names from the task |
| Both mounts used volume `nginx`, volume `run` unused | Works (one emptyDir can be mounted twice, shared content) but sloppy; a grader may check `/run` uses `run` |

**Bonus:** `allowPrivilegeEscalation: false` → kernel `no_new_privs` flag → setuid binaries (`sudo`, `su`) can't raise privileges. Typical hardened container:
```yaml
    securityContext:
      readOnlyRootFilesystem: true
      allowPrivilegeEscalation: false
      runAsNonRoot: true
      capabilities:
        drop: ["ALL"]
```

---

---

### 10.3 Auditing

#### Concept
- Introduction
- Setup and configure Audit Logs
- Use Audit Logs to investigate access history

#### Audit Logs — Introduction
Every API request (create pod, new image for deployment, read secret) → **Kubernetes API** → **Audit Logs**. Later you query the history:
- Did someone access an important secret while it was not protected?
- When was the last time that user X did access cluster Y?
- Does my CRD work properly?

#### API Request Stages
Each request can be recorded with an associated "stage":
| Stage | When |
|---|---|
| `RequestReceived` | As soon as the audit handler receives the request, before it is delegated down the handler chain |
| `ResponseStarted` | Response headers sent, body not yet. **Only for long-running requests** (e.g. watch) |
| `ResponseComplete` | Response body completed, no more bytes will be sent |
| `Panic` | Events generated when a panic occurred |

#### Audit Policy — What data to store? (Rule LEVELS)
Many API requests → much data to store → *What events should be recorded and what data should these contain?*
| Level | Logs |
|---|---|
| `None` | don't log events that match this rule |
| `Metadata` | request metadata (user, timestamp, resource, verb…) but **not** request/response body |
| `Request` | metadata + **request body**, not response body (not for non-resource requests) |
| `RequestResponse` | metadata + request **and** response bodies (not for non-resource requests) |

#### Example policy (from the slides)
```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages:
  - "RequestReceived"
rules:
# log no "read" actions
- level: None
  verbs: ["get", "watch", "list"]
# log nothing regarding events
- level: None
  resources:
  - group: "" # core
    resources: ["events"]
# log nothing coming from some groups
- level: None
  userGroups: ["system:nodes"]
- level: RequestResponse
  resources:
  - group: ""
    resources: ["secrets"]
# for everything else log
- level: Metadata
```
> ⚠️ **Checked in order: the first matching rule sets the "audit level" of the event.** Put `None` rules first and the catch-all last.
> ⚠️ `RequestResponse` on secrets writes **secret values into the log file** — in real life use `Metadata` for secrets.

#### Audit Backends — Where to store all that data?
- **Log** (JSON files) → ship with ElasticSearch / FileBeat / Fluentd
- **Webhook** (external API)
- **Dynamic backend** (AuditSink API — removed, no longer exists)

#### Overview
Event content (Pods, Secrets, "get", "delete") × **Level** (None/Metadata/Request/RequestResponse) × **Stages** (RequestReceived/ResponseStarted/ResponseComplete/Panic) → Audit Logs.

#### Hands-on 1: Setup Audit Logs (JSON)
**Task:** configure apiserver to store Audit Logs in JSON format.
```bash
mkdir -p /etc/kubernetes/audit
vim /etc/kubernetes/audit/policy.yaml
```
```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
- level: Metadata
```
Apiserver manifest (course file `course-content/runtime-security/auditing/kube-apiserver_enable_auditing.yaml`):
```yaml
    - --audit-policy-file=/etc/kubernetes/audit/policy.yaml       # add
    - --audit-log-path=/etc/kubernetes/audit/logs/audit.log       # add
    - --audit-log-maxsize=500                                     # add  (MB per file)
    - --audit-log-maxbackup=5                                     # add  (rotated files kept)
...
    volumeMounts:
    - mountPath: /etc/kubernetes/audit                            # add  (NOT readOnly — apiserver writes logs)
      name: audit                                                 # add
...
  volumes:
  - hostPath:                                                     # add
      path: /etc/kubernetes/audit                                 # add
      type: DirectoryOrCreate                                     # add
    name: audit                                                   # add
```
```bash
watch crictl ps
tail -f /etc/kubernetes/audit/logs/audit.log
```
> ⚠️ His course file still contains `--insecure-port=0` → **delete it** on 1.24+ (unknown flag).

#### Hands-on 2: Create a secret and investigate the JSON audit log
```bash
k create secret generic very-secure --from-literal user=admin
cat /etc/kubernetes/audit/logs/audit.log | grep very-secure | tail -1 | jq
```
```json
{
  "kind": "Event", "apiVersion": "audit.k8s.io/v1",
  "level": "Metadata",
  "stage": "ResponseComplete",
  "requestURI": "/api/v1/namespaces/default/secrets?fieldManager=kubectl-create",
  "verb": "create",
  "user": { "username": "kubernetes-admin", "groups": ["system:masters","system:authenticated"] },
  "sourceIPs": ["10.156.0.25"],
  "userAgent": "kubectl/v1.19.3 (linux/amd64) kubernetes/1e11e4a",
  "objectRef": { "resource": "secrets", "namespace": "default", "name": "very-secure", "apiVersion": "v1" },
  "responseStatus": { "code": 201 },
  "annotations": { "authorization.k8s.io/decision": "allow" }
}
```
Who (`user.username`), what (`verb`, `objectRef`), from where (`sourceIPs`, `userAgent`), result (`responseStatus.code`, decision).

#### Hands-on 3: Restrict amount of Audit Logs to collect
**Task:** restrict logged data with an Audit Policy:
- Nothing from stage RequestReceived
- Nothing from "get", "watch", "list"
- From Secrets only metadata level
- Everything else RequestResponse level
```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages:
  - "RequestReceived"
rules:
- level: None
  verbs: ["get", "watch", "list"]
- level: Metadata
  resources:
  - group: ""
    resources: ["secrets"]
- level: RequestResponse
```
Procedure (from slide):
1. Change policy file
2. Disable audit logging in apiserver, wait till restart
3. Enable audit logging in apiserver, wait till restart
   a. If apiserver doesn't start, check `/var/log/pods/kube-system_kube-apiserver*`
4. Test your changes
```bash
k create secret generic s2 --from-literal a=b
grep s2 /etc/kubernetes/audit/logs/audit.log | tail -1 | jq .level        # "Metadata"
k run x --image=nginx && grep '"name":"x"' /etc/kubernetes/audit/logs/audit.log | tail -1 | jq .level   # "RequestResponse"
```
> Simpler restart than disable/enable: `mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/ && sleep 15 && mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/`

#### My lab issues (Nov 2026)
1. **Apiserver never restarted after adding audit flags** → kubelet log:
   `Could not process manifest file ... couldn't parse as pod(yaml: line 118: did not find expected '-' indicator)`
   Cause: new volume indented with 3 spaces (`   - hostPath:`) instead of 2. YAML parse errors never reach `crictl logs` — only `journalctl -u kubelet`. Check before saving:
   `python3 -c "import yaml;yaml.safe_load(open('/etc/kubernetes/manifests/kube-apiserver.yaml'))" && echo YAML-OK`
2. **Apiserver crashed on start:**
   `loading audit policy file: unknown group version field audit.k8s.io/__internal, Kind=Policy in policy`
   Cause: a typo/misplaced field in `policy.yaml` (strict parsing). Fix by comparing with the known-good policy above; check for tabs with `cat -A`.

#### Section summary
- What are Audit Logs
- How to enable them (apiserver)
- How to filter these (Audit Policy)
- How to investigate logs

#### My lab — Topic 5 task 6: audit policy (Dec 11, cks-master)
`/etc/kubernetes/audit/policy.yaml`:
```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages:
  - "RequestReceived"          # skip the duplicate "request arrived" entry, keep ResponseComplete
rules:
  - level: None                # most specific first — FIRST MATCH WINS
    verbs: ["get", "watch", "list"]

  - level: Metadata
    resources:
    - group: ""
      resources: ["secrets"]

  - level: RequestResponse     # catch-all LAST, no resources/verbs
```
**My first attempt (wrong):** RequestResponse catch-all **first** (later rules never reached) and `resources: [" "]` (= a resource named "space" → matches nothing). Catch-all = a rule with no selectors at the bottom.

**apiserver** (backup first: `cp /etc/kubernetes/manifests/kube-apiserver.yaml ~/apiserver-before-audit.yaml`):
```yaml
    - --audit-policy-file=/etc/kubernetes/audit/policy.yaml
    - --audit-log-path=/etc/kubernetes/audit/logs/audit.log
    - --audit-log-maxbackup=5          # number of rotated files
    - --audit-log-maxsize=100          # MB
    # (--audit-log-maxage=<days> if asked)
    volumeMounts:
    - mountPath: /etc/kubernetes/audit/policy.yaml
      name: audit
      readOnly: true
    - mountPath: /etc/kubernetes/audit/logs
      name: audit-log
      readOnly: false                  # apiserver must WRITE the log
  volumes:
  - hostPath:
      path: /etc/kubernetes/audit/policy.yaml
      type: File                       # file must already exist, else pod won't start
    name: audit
  - hostPath:
      path: /etc/kubernetes/audit/logs
      type: DirectoryOrCreate
    name: audit-log
```
(Alternative: one writable mount of the whole `/etc/kubernetes/audit` folder.)

**Proof:**
```bash
k create secret generic audit-test --from-literal=pw=supersecret
grep audit-test /etc/kubernetes/audit/logs/audit.log | tail -1 | jq '{level, verb, requestObject}'
# { "level": "Metadata", "verb": "create", "requestObject": null }      ← value NOT in the log ✅
k create configmap audit-cm --from-literal=a=b
grep audit-cm /etc/kubernetes/audit/logs/audit.log | tail -1 | jq '{level, requestObject}'
# { "level": "RequestResponse", "requestObject": { "kind": "ConfigMap", ..., "data": { "a": "b" } } }
```
| Level | Logged | Use |
|---|---|---|
| `None` | nothing | noisy reads (get/list/watch), health checks |
| `Metadata` | who/what/when/result, **no body** | **Secrets** — see *that* it was touched, never the value |
| `Request` | + request body | what someone tried to create/change |
| `RequestResponse` | + response body | full forensics on sensitive changes |
- Why: Secrets at Request/RequestResponse = **plain-text values in the log file**; logging all reads = disk full in hours (controllers poll constantly).
- Useful fields in an entry: `user.username`, `verb`, `objectRef.{resource,namespace,name}`, `responseStatus.code`, `sourceIPs`, `userAgent`, `annotations."authorization.k8s.io/reason"` (which RBAC binding allowed it).
- After an apiserver restart, kube-scheduler/controller-manager briefly show `0/1` while re-acquiring leader leases → normal.

#### My lab — Topic 5 task 7: audit investigation (Dec 11)
Scenario: secret `audit-test` disappeared → who, when, which binding, what else?
```bash
grep audit-test /etc/kubernetes/audit/logs/audit.log | jq '{who: .user.username, as: .impersonatedUser.username, verb, time: .requestReceivedTimestamp, why: .annotations."authorization.k8s.io/reason"}'
# "who": "kubernetes-admin", "as": "system:serviceaccount:default:sneaky", "verb": "delete",
# "time": "2026-12-11T15:06:11.804737Z",
# "why": "RBAC: allowed by RoleBinding \"sneaky-rb/default\" of Role \"secret-admin\" to ServiceAccount \"sneaky/default\""

# everything sneaky did with secrets:
jq -c 'select(.impersonatedUser.username=="system:serviceaccount:default:sneaky" or .user.username=="system:serviceaccount:default:sneaky") | select(.objectRef.resource=="secrets") | {verb, name: .objectRef.name, time: .requestReceivedTimestamp, code: .responseStatus.code}' /etc/kubernetes/audit/logs/audit.log
# {"verb":"delete","name":"audit-test",...,"code":200}
# {"verb":"create","name":"backdoor",...,"code":201}

# exam shortcut — grep filters, jq only formats:
grep sneaky audit.log | grep secrets | jq -c '{verb, name: .objectRef.name, code: .responseStatus.code}'
```
- **Impersonation:** `user.username` = the **real** actor (kubernetes-admin, via `--as=`), `impersonatedUser.username` = the identity **RBAC checked** (sneaky). Report both. A stolen SA token → `user.username` is the SA itself, no `impersonatedUser`.
- Codes: `200` OK · `201` Created · `403` Forbidden (denied attempt — also worth looking for!).

**My jq mistakes:**
| Wrote | Problem | Correct |
|---|---|---|
| `{user, verb, RBAC}` → `"RBAC": null` | No field called RBAC; jq returns null for missing fields | `why: .annotations."authorization.k8s.io/reason"` |
| `{user.username, impersonatedUser.username}` → `syntax error, unexpected FIELD` | Short form `{verb}` only for **top-level** keys | nested needs `name: .path` → `who: .user.username` |

**Building jq step by step** (check output after each pipe):
| Block | Pattern |
|---|---|
| filter | `select(.field=="value")` |
| nested field | `.user.username` · `.objectRef.name` |
| two conditions | `select(.a=="x" and .b=="y")` |
| pick fields | `{verb, name: .objectRef.name}` |
| key with dots/slash | `.annotations."authorization.k8s.io/reason"` |
| one line each | `jq -c` |

## 11. Quick Reference

### Key paths
| What | Path |
|---|---|
| Static pod manifests | `/etc/kubernetes/manifests/` |
| Control-plane PKI | `/etc/kubernetes/pki/` |
| etcd PKI | `/etc/kubernetes/pki/etcd/` |
| Component kubeconfigs | `/etc/kubernetes/{admin,scheduler,controller-manager,kubelet}.conf` |
| Kubelet config | `/var/lib/kubelet/config.yaml` |
| Kubelet certs | `/var/lib/kubelet/pki/` |

### Handy one-liners
```bash
kubeadm certs check-expiration
openssl x509 -in <cert> -noout -text
kubectl describe netpol -A
kubectl get pod -A -o jsonpath='{range .items[?(@.spec.hostPID==true)]}{.metadata.namespace}/{.metadata.name}{"\n"}{end}'
kubectl create secret tls <name> --cert=cert.pem --key=key.pem
curl -kv https://<host>:<port>/path --resolve <host>:<port>:<ip>
kube-bench run --targets master --check <id>
sha512sum <binary>                       # compare against release checksum
find /proc/<PID>/root/ | grep <binary>   # reach into a distroless container
k auth can-i <verb> <resource> --as <user> -n <ns>          # RBAC test
k auth can-i --list --as system:serviceaccount:<ns>:<sa>    # all SA permissions
k certificate approve <csr>
k get csr <name> -o jsonpath='{.status.certificate}' | base64 -d > x.crt
k config set-credentials <u> --client-key=x.key --client-certificate=x.crt --embed-certs
k config view --raw
k create token <sa>
crictl ps -a | grep apiserver && crictl logs <id>           # broken apiserver
crictl inspect <id>                                         # env vars, mounts, pid of a container
cat /proc/<pid>/root/<path>                                 # read files inside a container from the node
ETCDCTL_API=3 etcdctl --cert ... --key ... --cacert ... get /registry/secrets/<ns>/<name>
k get secrets -A -o json | k replace -f -                   # re-encrypt/decrypt all secrets
kubeadm upgrade plan / kubeadm upgrade apply vX.Y.Z / kubeadm upgrade node
k exec <pod> -- cat /proc/1/status | grep -E "NoNewPrivs|CapEff|Seccomp"
k label ns <ns> pod-security.kubernetes.io/enforce=restricted
k get constrainttemplates; k get constraints
docker run -i kubesec/kubesec:512c5e0 scan /dev/stdin < pod.yaml
docker run --rm -v $(pwd):/project openpolicyagent/conftest test deploy.yaml
trivy image -s HIGH,CRITICAL <image>
k get pod -A -o jsonpath='{..image}' | tr ' ' '\n' | sort -u     # all images/registries
strace -cw <cmd> / strace -p <pid> -f -cw
ls -l /proc/<pid>/{exe,fd}; cat /proc/<pid>/environ | tr '\0' '\n'
journalctl -u falco-modern-bpf -f                                 # Falco alerts
k create secret docker-registry <name> --docker-server=... --docker-username=... --docker-password=...
k drain <node> --ignore-daemonsets && k uncordon <node>
```

### Exam-day reminders
- After editing a static pod manifest, wait for the apiserver to come back: `watch crictl ps`.
- Back up manifests before editing: `cp /etc/kubernetes/manifests/kube-apiserver.yaml ~/`.
- NetworkPolicy: test **both directions** and remember the **DNS egress** exception.

---

### 11.1 Shell & kubectl Tricks

#### Shell setup (first 30 seconds of the exam)
```bash
alias k=kubectl                                   # usually preset
source <(kubectl completion bash)                 # tab-complete resources & names
complete -o default -F __start_kubectl k          # completion for the alias too
export do="--dry-run=client -o yaml"              # k run x --image=nginx $do > pod.yaml
export now="--force --grace-period 0"             # k delete pod x $now
```
Vim (`~/.vimrc`) — so YAML indentation doesn't break:
```
set expandtab tabstop=2 shiftwidth=2 number
```

#### Line editing & history
| Keys | Effect |
|---|---|
| `Tab Tab` | List options for a command / file / resource |
| `Ctrl+R` | Search history (again = next match); `→` to edit, `Ctrl+G` cancel |
| `Ctrl+A` / `Ctrl+E` | Jump to start / end of line |
| `Alt+B` / `Alt+F` | Jump word back / forward |
| `Ctrl+W` / `Ctrl+U` / `Ctrl+K` | Delete word back / to start / to end of line |
| `Ctrl+Y` | Paste back what you just deleted |
| `Ctrl+D` / `Alt+D` | Delete char / word forward |
| `!!` / `sudo !!` | Repeat last command (with sudo) |
| `!$` or `Alt+.` | Last argument of previous command |
| `cd -` | Previous directory |
| `Ctrl+L` | Clear screen |
| `Ctrl+Z`, `fg` | Pause foreground command, resume |
| `hash -r` | Clear bash's cached command paths (after moving/removing a binary) |
Vim: `D` delete to end of line, `X` char before cursor, `:set backspace=indent,eol,start` if Backspace doesn't work.

#### Generating YAML fast
```bash
k run pod1 --image=nginx $do > pod.yaml
k create deploy d1 --image=nginx --replicas=3 $do > d.yaml
k create secret generic s1 --from-literal=k=v $do
k create role r1 --verb=get,list --resource=pods $do
k expose pod pod1 --port 80 $do
k set env deploy/x --from=secret/s1 --dry-run=client -o yaml
k explain pod.spec.securityContext --recursive | less
```

#### Finding things
```bash
k get pod -A -o wide
k get pod -A --show-labels
k get pod -A -o jsonpath='{..image}' | tr ' ' '\n' | sort -u
k get pod -A --sort-by=.metadata.creationTimestamp
k api-resources --namespaced=false
k auth can-i --list --as system:serviceaccount:ns:sa
k get events -A --sort-by=.lastTimestamp | tail
```

#### Editing safely
```bash
cp /etc/kubernetes/manifests/kube-apiserver.yaml ~/apiserver.bak
k get deploy x -o yaml > x.bak.yaml
k replace --force -f pod.yaml
python3 -c "import yaml;yaml.safe_load(open('f.yaml'))"
```

#### Debugging the control plane
```bash
watch crictl ps
crictl ps -a | grep apiserver && crictl logs <id>
ls /var/log/pods/kube-system_kube-apiserver-*/kube-apiserver/
journalctl -u kubelet -f | grep -i manifest      # YAML errors only show here
systemctl cat kubelet
```

#### Container / process forensics
```bash
crictl ps | grep <name> && crictl inspect <id> | grep -i pid
ps aux | grep <proc>;  pstree -p
ls -l /proc/<pid>/exe /proc/<pid>/fd/
cat /proc/<pid>/environ | tr '\0' '\n'
cat /proc/<pid>/status | grep -E "NoNewPrivs|CapEff|Seccomp"
ls /proc/<pid>/root/
strace -p <pid> -f -cw
strings <binary-file> | grep <text>
```

#### Text tools
```bash
grep -rn "pattern" /etc/kubernetes/
grep -v "f:"
sed -i 's/old/new/' file
sed -i '/--flag/d' file
awk '{print $1}'   cut -d' ' -f1   sort -u   uniq -c   wc -l
tail -f file | grep --line-buffered x
base64 -d <<< "c2VjcmV0"
openssl x509 -in cert.crt -noout -text | grep -A1 "Subject Alternative"
sha512sum file
jq . file.json        # pretty-print audit log lines
```

#### jq — JSON in the exam (audit logs, SBOMs, seccomp profiles, API output, crictl inspect)
```bash
jq . file.json                                   # pretty-print
jq . profile.json > /dev/null && echo OK         # VALIDATE JSON (broken → prints line/column of the error)
jq '.defaultAction' profile.json                 # one field
jq -r '.items[].metadata.name'                   # -r = raw strings (no quotes) · [] = iterate a list
jq '.components | length' sbom.json              # count list entries
jq -r '.components[] | "\(.name) \(.version)"' # build a string from fields
jq '.items[] | select(.metadata.namespace=="kube-system") | .metadata.name'   # filter
k get pod x -o json | jq '.spec.containers[].securityContext'
crictl inspect <id> | jq '.info.runtimeSpec.linux.seccomp.syscalls | length'   # seccomp rules actually applied
grep x audit.log | tail -1 | jq .level           # audit log line → one field
```
| Syntax | Meaning |
|---|---|
| `.a.b` | field b inside a |
| `.list[]` | each element · `.list[0]` first |
| `\|` | pipe inside jq |
| `select(cond)` | keep only matching |
| `length` | count |
| `-r` | raw output |
> Seccomp/JSON task: after editing a profile, **always** `jq . file > /dev/null && echo OK` — a missing comma/bracket breaks the pod (`CreateContainerError`), and jq tells you exactly where.

#### Gap-topic one-liners
```bash
k label ns <ns> pod-security.kubernetes.io/enforce=restricted --overwrite
k label --dry-run=server --overwrite ns --all pod-security.kubernetes.io/enforce=restricted
k -n <ns> create quota q --hard=pods=5,requests.cpu=1,limits.memory=2Gi
k -n kube-system exec ds/cilium -- cilium-dbg status | grep Encryption
trivy image --format cyclonedx --output x.cdx.json <img> ; trivy sbom x.cdx.json
bom generate --image <img> --format json --output x.spdx.json ; bom document outline x.spdx.json
cosign verify --key cosign.pub <img@sha256:...>
kube-linter lint pod.yaml
```

#### systemctl / services (Reduce Attack Surface)
```bash
systemctl status <svc>                                   # running? which unit + drop-ins loaded
systemctl cat kubelet                                    # unit + drop-ins → shows --config / --kubeconfig paths
systemctl list-units --type=service --state=running      # what's running
systemctl stop <svc> && systemctl disable <svc>          # stop now + after reboot
systemctl mask <svc>                                     # can't be started at all
systemctl daemon-reload                                  # after editing unit/drop-in files
systemctl edit kubelet                                   # create override drop-in
journalctl -u <svc> -f
ss -plnt / netstat -plnt ; lsof -i :<port>               # who listens where
```

#### tmux
`Ctrl+B %` vertical split · `Ctrl+B "` horizontal · `Ctrl+B` + arrow switch pane.

## 12. Troubleshooting Index
Quick lookup: **error message → section**. Every entry comes from my own lab.

| Error / symptom | Cause | Section |
|---|---|---|
| `syntax error near unexpected token 'newline'` / `<!DOCTYPE html>` | `github.com/.../blob/` URL instead of `raw.githubusercontent.com` | 2.2 |
| Dashboard/NodePort unreachable | Private IP, security group, or HTTP vs HTTPS | 5.2 |
| `curl: (6) Could not resolve host` with `--resolve` | Host/port typo, or HTTP NodePort used for HTTPS | 5.3 |
| `CN=Kubernetes Ingress Controller Fake Certificate` | TLS secret name/ns wrong, or host mismatch | 5.3 |
| `could not stat client-certificate file jane-crt` | Filename typo (`jane.crt`) | 6.2 |
| `Error: unknown flag: --insecure-port` | Flag removed in 1.24 | 6.4 |
| apiserver `open /etc/kubernetes/enc/enc.yaml: no such file or directory` | Missing volumeMount/hostPath | 6.5, 8.x |
| apiserver `0/1`, restart count climbing; controller-manager CrashLoopBackOff; pods `Unknown` | `--anonymous-auth=false` breaks the probes | 8.z |
| `corrupt object ... no matching prefix found` | Encryption config can't decrypt stored data | 8.x |
| `failed to sync configmap cache: timed out waiting for the condition` | Apiserver can't list configmaps (encryption) / broken kubelet watch | 8.x |
| `sysctl: error setting key ... Read-only file system` as root | Container not privileged (root ≠ privileged) | 8.3 |
| `container has runAsNonRoot and image will run as root` | `runAsNonRoot: true` without `runAsUser` | 8.3 |
| `violates PodSecurity "baseline:latest"` | PSA namespace label blocks the pod | 8.3 |
| `admission webhook "validation.gatekeeper.sh" denied the request` | Gatekeeper constraint violation | 8.5 |
| `couldn't init admission plugin "ImagePolicyWebhook": no config specified` | Plugin enabled without `--admission-control-config-file` | 9.4 |
| `pods "x" is forbidden: Post "https://external-service:1234/check-image..."` | ImagePolicyWebhook backend unreachable + `defaultAllow: false` | 9.4 |
| `tail: cannot open '.../kube-apiserver/4.log'` | Log number changed after restart; `ls` first | 9.4 |
| `dpkg -S /usr/bin/<bin>`: no path found matching pattern | Ubuntu 24.04 merged-usr → `dpkg -S <binary-name>` | 7.2 |
| `lsof: unknown protocol name (5951) in: -i 5951` | Port needs a colon: `lsof -i :<port>` | 7.2 |
| `aa-complain`: `ERROR: Operation {'runbindable'} cannot have a source` | aa-* tools choke on Ubuntu's passt profile → use `apparmor_parser -r [-C]` | 7.1 |
| `nginx: [emerg] chown(...) failed (1: Operation not permitted)` with AppArmor profile | Profile lacks `capability,` (and `network,`) → add, `apparmor_parser -r` | 7.1 |
| `failed to generate apparmor spec opts: apparmor profile not found <name>` / `CreateContainerError` | Profile not loaded on the node the pod runs on | 7.1 |
| `pod updates may not change fields other than spec.containers[*].image...` | `apply` on an existing pod name; securityContext immutable → new name or delete/recreate | 7.1 |
| `cannot load seccomp profile ".../seccomp/profiles/x.json": ... no such file or directory` | Profile missing on that node or wrong path (relative to `/var/lib/kubelet/seccomp/`) | 7.1 |
| `[emerg] mkdir() ... failed (1: Operation not permitted)` + CrashLoopBackOff | Seccomp profile blocks a syscall the app needs (profile works!) | 7.1 |
| Falco: `Error! Bad return status for module build on kernel` / `post-installation script ... exit status 10` | Old Falco (0.32) kernel module can't build on new kernel → purge, install current with `FALCO_DRIVER_CHOICE=modern_ebpf` | 10.1 |
| Falco `LOAD_ERR_COMPILE_CONDITION ... unexpected token after 'apt'` | Condition needs fields: `proc.name in (a, b)` | 10.1 |
| Falco `hot restart failure` then no alert from fixed rule | Old rules kept → `systemctl restart` + check startup log | 10.1 |
| jq `syntax error, unexpected FIELD, expecting '}'` | Nested field in short form → `name: .a.b` | 10.3 |
| `strict decoding error: unknown field "metadata.label"` | Misspelled field (here `labels`) | 8.5 |
| `no matches for kind "K8sRequiredLabels"` | Constraint applied before the template's CRD exists → wait for `.status.created=true` | 8.5 |
| `cilium upgrade --set Encryption=true` → still `Encryption: Disabled` | Helm values case-sensitive/nested → `encryption.enabled=true` + `encryption.type=wireguard`, restart ds/cilium | 8.8 |
| `tcpdump: ens5: No such device exists` | Interface name differs → `ip route show default \| awk '{print $5}'` | 8.8 |
| `modprobe: FATAL: Module sctp is in use` | Use count > 0 → block in `/etc/modprobe.d/` + reboot | 7.2 |
| `ImagePolicyWebhook ... unable to read client-cert ... no such file` | Log older than the cert files (kubelet back-off) or missing volumeMount; check timestamps / `grep admission` in manifest | 9.4 |
| `failing open validation.gatekeeper.sh ... context deadline exceeded` at apiserver start | Gatekeeper webhook not reachable yet during startup; harmless (`failurePolicy: Ignore`) | 9.4 |
| `Could not process manifest file ... did not find expected '-' indicator` | YAML indentation in static pod manifest (only in kubelet log) | 10.3 |
| `loading audit policy file: unknown group version field ... Kind=Policy` | Typo/misplaced field in audit policy | 10.3 |
| `AH00099: could not create .../httpd.pid` Read-only file system | readOnlyRootFilesystem without emptyDir for writable path | 10.2 |
| `cannot create /dev/null: Permission denied` (nginx entrypoint) | Restrictive AppArmor profile active (intended) | 7.1 |
| `OCI runtime start failed: cannot start an already running container` | seccomp profile missing a needed syscall (e.g. `write`) | 7.1 |
| `Warning: Stopping X.service, but it can still be activated by: X.socket` | Socket activation; also stop+disable the socket | 7.2 |
| `violates PodSecurity "baseline:latest": ...` | PSA namespace label rejects pod | 8.6 |
| Deployment created but 0 pods, event `FailedCreate ... violates PodSecurity` | PSA enforce blocks ReplicaSet pods | 8.6 |
| `failed quota: ... must specify limits.cpu` | ResourceQuota without LimitRange defaults | 8.7 |
| `exceeded quota: ... pods=5` | Quota reached | 8.7 |
| `cilium-dbg status` → `Encryption: Disabled` | encryption.enabled not set / agents not restarted | 8.8 |
| WireGuard on, but no UDP 51871 in tcpdump | Pods on same node, or SG blocks 51871 | 8.8 |
| `cosign verify`: `no matching signatures` | Unsigned image / wrong key / signed tag vs digest | 9.6 |
| `apt-get update`: `403 Forbidden` on `…/v1.3x/deb/InRelease` | That minor's repo doesn't exist (not released) | 6.5 |
| `kubelet version`: `unknown command` | Use `kubelet --version` | 6.5 |
| NetworkPolicy looks right but curl times out | Target pod not running / Service has no endpoints | 5.1 |
| `curl: (6) Could not resolve host: <svc>` across namespaces | Use `<svc>.<namespace>` | 5.1 |
| `curl: (35) ... wrong version number` | HTTPS to an HTTP port | 5.3 |
| `local SSL certificate default/<x> was not found. Using default certificate` | Ingress `secretName` wrong | 5.3 |
| `certificate relies on legacy Common Name field, use SANs instead` | Cert without SAN | 5.3 |
| kube-bench: `Kubernetes version was not auto-detected ... Assuming default version 1.18` | No kubeconfig in container; add `-v /root/.kube:/root/.kube:ro` | 5.5 |
| cosign `HEAD .../manifests/sha256:...: 404 Not Found` | Signed a digest the registry doesn't have (multi-arch index digest) — use digest from `docker push` output | 9.6 |
| cosign `no signatures found` / `no matching signatures` | Unsigned / signed with another key | 9.6 |
| `no matches for kind "ConstraintTemplate" in version "templates.gatekeeper.sh/v1"` | Older Gatekeeper; use the version listed in `k get crd` (v1beta1) | 9.4 |
| Gatekeeper denies `nginx` but allows `docker.io/nginx` | Admission sees raw spec (short name) | 9.4 |
| `bash: /dev/fd/63: No such file or directory` | `sudo -i bash <(curl …)`; run `sudo -i` first | 2.4 |
| `FATA: Inconsistent bridge state detected. Please do 'weave reset'` | Weave leftovers after `kubeadm reset` (OVS `datapath`) | 2.4 |
| `kubectl create role`: `unknown flag: --name` | Name is positional | 6.2 |
| `aa-`: command not found | Prefix only; install `apparmor-utils`, use Tab Tab | 7.1 |
| `aa-genprof`: `Operation {'runbindable'} cannot have a source` / `Include file ... not found` | Shipped profiles unparseable by utils; move them aside | 7.1 |
| Falco output has extra `container_id=… k8s_ns_name=…` fields | `append_output.suggested_output: true` in falco.yaml | 10.1 |
| `cat <file> \| grep x` → `Binary file matches` | Use `strings` first | 10.1 |
| `"sh": executable file not found` on `docker exec` | Shell removed in hardened image (intended) | 9.1 |
| conftest `FAIL - ... unallowed image found` | Rego denylist matched | 9.2 |
| `apt-get ... Connection failed` during `docker build` | Network drop; retry / regional mirror / golang image | 9.1 |
| `no runtime for "runsc" is configured` | Missing containerd runtime entry | 8.y |
| `cgroups V2 is not yet supported` | Old gVisor binary | 8.y |
| `-bash: /usr/local/bin/runsc: No such file or directory` | bash path cache → `hash -r` | 8.y |

**General debug order for a broken control plane:**
`crictl ps -a` → `crictl logs <id>` → `k -n kube-system logs <pod>` → `k describe pod` events → `journalctl -u kubelet` / `-u containerd` → `systemctl restart kubelet` on all nodes → force-delete stuck `Unknown` pods.