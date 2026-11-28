# Kubernetes GitOps and Network-Policy Security Lab

![Kubernetes GitOps Security & Linting](https://github.com/egekarabey35/k8s-gitops-zero-trust/actions/workflows/k8s-security.yaml/badge.svg)

A Kubernetes security **reference project** demonstrating Argo CD GitOps reconciliation, Pod Security Admission labels, least-privilege container settings, and NetworkPolicy segmentation.

> This repository demonstrates security configuration and static checks. It is **not an independently audited production deployment**. Metrics such as "0% lateral movement", "under 2 ms latency", or "100% compliance" require controlled runtime measurement and are not asserted here.

## Repository map

- [`apps/guestbook/guestbook.yaml`](apps/guestbook/guestbook.yaml) — two Deployment examples, Services, ServiceAccounts and allow-list NetworkPolicies.
- [`policies/namespace.yaml`](policies/namespace.yaml) — `production` namespace labeled for Restricted Pod Security Admission.
- [`policies/default-deny-networkpolicy.yaml`](policies/default-deny-networkpolicy.yaml) — deny-by-default policies and DNS egress to CoreDNS in `kube-system`.
- [`bootstrap/root-application.yaml`](bootstrap/root-application.yaml) — Argo CD Application tracking this repository.
- [`.kube-linter-config.yaml`](.kube-linter-config.yaml) — configured static checks.
- [`.github/workflows/k8s-security.yaml`](.github/workflows/k8s-security.yaml) — GitHub Actions Kube-Linter job.

## What the configuration enforces when deployed correctly

- **Pod security:** Kubernetes Restricted admission is requested for the `production` namespace. It prevents many privileged pod configurations when enforced by the cluster admission controller.
- **Network segmentation:** A default-deny policy is paired with narrow exceptions for frontend-to-Redis, CoreDNS, and ingress from the `ingress-nginx` namespace.
- **GitOps:** Argo CD's Application enables automated sync, prune and self-heal.
- **CI:** Kube-Linter statically analyzes manifests on pushes and pull requests. [View actual workflow results](https://github.com/egekarabey35/k8s-gitops-zero-trust/actions/workflows/k8s-security.yaml).

**NetworkPolicy warning:** A default Kind cluster does not necessarily enforce Kubernetes NetworkPolicies. Runtime isolation requires a compatible CNI (such as Calico or Cilium) configured for the local environment. A passing linter check alone does not prove packet filtering.

## Local setup outline

Prerequisites: `kind`, `kubectl`, and an appropriate NetworkPolicy-enforcing CNI installed/configured separately. For Argo CD, Internet access and sufficient cluster resources are required.

```bash
# Create the local cluster.
kind create cluster --config kind-config.yaml --name zero-trust-cluster

# Configure namespace-level admission policy and deny-by-default rules.
kubectl apply -f policies/namespace.yaml
kubectl apply -f policies/default-deny-networkpolicy.yaml

# Install Argo CD in its namespace.
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Apply the repository's actual Argo CD Application path.
kubectl apply -f bootstrap/root-application.yaml
```

The demo policies assume the cluster has a `kube-system` namespace with DNS pods labeled `k8s-app=kube-dns`. The ingress allowance assumes an `ingress-nginx` namespace exists; without an ingress controller, the sample frontend is intentionally not exposed externally.

## Verified cluster smoke test

GitHub Actions also runs a [disposable Kind cluster smoke test](.github/workflows/kind-smoke.yml): it creates a real Kubernetes API server, applies the restricted namespace and demo manifests, waits for Redis/Nginx workloads to become Ready and confirms privileged pods are denied by Pod Security Admission. [View the latest workflow runs](https://github.com/egekarabey35/k8s-gitops-zero-trust/actions/workflows/kind-smoke.yml).

Kind's default networking does not enforce NetworkPolicy, so this test establishes **Pod readiness and admission checks**, not packet-level microsegmentation. That must be tested with Calico or Cilium installed.

## Verification

```bash
# Inspect policy objects and selected pods.
kubectl get networkpolicy -n production
kubectl describe networkpolicy -n production
kubectl get pods -n production --show-labels

# Inspect admission enforcement mode.
kubectl get namespace production --show-labels

# Inspect Argo CD sync state (after installing Argo CD).
kubectl get applications -n argocd
```

To validate actual ingress and egress isolation, run controlled traffic tests in a cluster with NetworkPolicy enforcement. A CI pass only confirms the configured **static** Kube-Linter checks, not an end-to-end attack simulation. The Nginx frontend and Redis backend are demonstration workloads; no real guestbook application functionality or benchmark results are implied.

## Verification evidence and troubleshooting

See the [verification and runbook](docs/verification-and-runbook.md) for successful CI links, reviewed checks, limitations and diagnostic steps.
