# Debugging Kubernetes

> **Now a free, live-tested course:** this handbook has been rebuilt as *Debugging Kubernetes hands-on* – every fault reproduced and fixed on real RKE2 and Talos clusters, in English and German: https://itdrills.com/books/kubernetes-debuggen

Companion repo for the hands-on handbook **Debugging Kubernetes** (German: *Kubernetes debuggen*) by Thomas Zachmann.

Two lab clusters, one with **RKE2** and one with **Talos Linux**, are broken on purpose. For each failure the book shows the symptom, the investigation with `kubectl`, k9s, `crictl` and `talosctl`, the cause and the fix. Topics include pending pods, image pulls, CrashLoopBackOff and OOMKilled, Services, DNS and NetworkPolicies, Ingress and TLS, storage, RBAC and Pod Security, failures caused by Kyverno and Falco, nodes, etcd, certificates, webhooks, rollouts, HPA and Helm.

This repository holds the companion code: lab configuration, scenarios, policies and tool settings. The book itself is not part of it.

## Layout

| Folder | Contents |
|---|---|
| `labor/` | configuration for RKE2 (`rke2/`) and Talos patches (`talos/`) |
| `k9s/` | k9s plugins from chapter 3 |
| `werkzeuge/` | Helm values for Kyverno, Falco, Traefik, metrics-server and local-path |
| `policies/` | Kyverno policies with tests (`kyverno test policies/tests`) |
| `szenarien/` | one folder per chapter: `kaputt-*.yaml` ("broken") creates the failure, `fix-*.yaml` fixes it |

Each `kaputt-*.yaml` creates its own namespace `dbg-<chapter>`. Cleanup:

```bash
kubectl --context rke2 delete namespace dbg-04
kubectl --context talos delete namespace dbg-04
```

## Versions (as of 9 November 2026)

RKE2 `v1.36.6+rke2r1`, Talos `v1.14.5` with Kubernetes `1.36.6`, k9s `v0.51.0`, Kyverno `v1.19.2` (chart `3.9.2`), Falco `0.45.2` (chart `9.2.2`), Traefik chart `42.3.1`, metrics-server chart `3.14.0`, local-path-provisioner `v0.0.37`.

## What was checked

- All manifests: `kubeconform -strict -kubernetes-version 1.36.6`
- Kyverno policies: `kyverno test policies/tests`
- Helm values: `helm template` against the chart versions listed
- Shell scripts: `shellcheck`

## License

All files (manifests, policies, Helm values, scripts, k9s plugins): [MIT](LICENSE). Free to use, modify and share, including commercially.
