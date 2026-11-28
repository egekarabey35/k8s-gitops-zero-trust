# Verification evidence and troubleshooting

Reviewed 2026-11-28. Source revision: `4381b36`.

## Observed successful GitHub Actions runs

- https://github.com/egekarabey35/k8s-gitops-zero-trust/actions/runs/41743815676
- https://github.com/egekarabey35/k8s-gitops-zero-trust/actions/runs/41743815400

## Review and operating notes

- Local PyYAML parse: 4 files, 13 documents from apps, policies and bootstrap.
- Linked CI checks workload rollout and rejection of a privileged pod by Restricted admission; static lint is a separate check.
- Troubleshooting: use kubectl get pods -n production, kubectl describe pod and kubectl get events in a disposable lab. Inspect selectors, pod readiness and CoreDNS before changing policies.
- Default Kind networking is not proof of NetworkPolicy enforcement. Packet tests require a supporting CNI and explicit allowed/blocked flows. No new cluster was created in this review.

AI-assisted documentation update. The cited workflow runs predate this documentation commit; check current Actions status separately.
