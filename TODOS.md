- [x] setup internal routes.
- [x] Fix extension Secrets service.
- [x] Cloudnative PG implementation with backup to S3.
- [x] Add support for nfs by using CSI driver.
- [x] Add monitoring (prometheus, grafana, alertmanager).
- [ ] Setup Nextcloud (with datadir on NFS mount PVC and DB on CNPG).
- [x] Setup dragonfly.
- [ ] Setup External Secrets Operator with VW.
- [-] Test Kubevirt with GPU acceleration.
- [x] Install tailscale Operator.
- [ ] setup gatus.
- [ ] test GPG key encryption instead of age.
- [ ] Setup GitOps CNPG recovery.
- [ ] Setup TCP envoy gateway to access Gluetun (https://gateway.envoyproxy.io/docs/tasks/traffic/tcp-routing/)
- [ ] add nfsrahead & mei extension on talos (check if really needed).
- [x] Add extraKernelArgs to talos config for better performance.

Bugs

- [ ] Nextcloud fsgroup is causing issues in helmchart, need to investigate further.
- [ ] Opencloud restore not fully restoring saved data.
- [x] Fix scale to zero interceptor.
- [ ] Fix monthly release pipeline.

### cluster redeployment with upgrades

- [ ] redeploy cluster with keda and fluxCD upgrades.
