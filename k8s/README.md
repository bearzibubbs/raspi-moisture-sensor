# Kubernetes manifests moved

The manifests that used to live here had drifted from what runs in the cluster and have been removed.

- Dev: `peter/voidrealm` (Gitea), `components/moisture-monitoring/dev/`
- Prod: `bearzibubbs/nekohouse-gitops`, `components/moisture-monitoring/`

Images are built in-cluster from `api-server/Dockerfile` and `orchestrator/Dockerfile`.
