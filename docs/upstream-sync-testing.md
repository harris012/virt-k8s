# Testing and merging the upstream template sync

Branch `chore/sync-upstream-template` ports onedr0p/cluster-template `05de92d9` (2026-12-21) into the live tree.
Four commits, one per phase: tooling, manifest fixes, new apps (descheduler, tuppr + Talos API access), docs.

**Do not run `mise run configure`** (it renders over the live tree) and **do not run `lefthook run pre-commit --all-files`** (it reformats and stages the whole repo).

## 1. Prerequisites (on the machine with `age.key`)

```sh
git fetch origin && git checkout chore/sync-upstream-template
mise install                         # tool versions changed (just removed, shellcheck added)
ls age.key                           # must exist in the repo root
mise run //talos:talosconfig         # regenerate talos/talosconfig (the committed stub is empty)
mise run //talos:kubeconfig          # only if kubectl cannot reach the cluster
gh auth login                        # only if you open or merge the PR from the CLI
```

## 2. Offline checks (no cluster impact)

```sh
mise tasks validate                  # task definitions parse (expect 53 tasks across 5 projects)
flate test all -p ./kubernetes/flux/cluster
```

Expect 121 passed, 1 failed. The failure is `network/k8s-gateway` "Delegated domain is mandatory": `SECRET_DOMAIN` is unreadable offline and it also fails on `main`. Anything else failing is a real problem.

## 3. Talos change, applied BEFORE merging

Flux will reconcile tuppr as soon as the PR merges, and tuppr needs the Talos API access document on the control plane first.

```sh
mise run //talos:etcd-snapshot       # saved to .private/etcd/
mise run //talos:diff                # must show ONLY the KubeTalosAPIAccessConfig addition on bravo
mise run //talos:apply-node bravo no-reboot   # fails rather than reboots if a reboot is needed
kubectl get crd serviceaccounts.talos.dev     # must exist
```

Stop and investigate if the diff shows anything else, or if `no-reboot` refuses.
Rollback: remove the `KubeTalosAPIAccessConfig` document from `talos/control-plane/00-cluster.yaml` and re-apply.

## 4. Merge

Open the PR, wait for the `Flate - Success` check, then merge to `main`.

```sh
mise run //kubernetes:reconcile
```

Expected on the first reconcile: Flux controllers restart (medium preset), Reloader rolls the 11 annotated workloads once, the wildcard certificate is re-issued, and the Envoy and k8s-gateway Services drop their NodePort allocation.

## 5. Post-merge verification

```sh
flux get ks,hr -A                                              # everything Ready
kubectl get talosupgrade,kubernetesupgrade -A                  # up to date, nothing running
kubectl -n kube-system get pods -l app.kubernetes.io/name=descheduler
kubectl get certificate -n network                             # wildcard re-issued, Ready
kubectl get svc -n network                                     # LB IPs 192.168.0.164/165/166 intact
kubectl get ciliumloadbalancerippool pool -o yaml | head -3    # apiVersion cilium.io/v2
kubectl get crd | grep monitoring.coreos.com | wc -l           # still 10
dig @192.168.0.164 <some-route-host>                           # k8s-gateway answers
```

## Rollback

Each phase is its own commit, so `git revert` the offending one.
If the gateways misbehave, delete the `allocateLoadBalancerNodePorts: false` line (Envoy and k8s-gateway) and reconcile.
