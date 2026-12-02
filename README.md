# pulse-ops-manifests

`pulse-api` 的 Kubernetes manifests，由 ArgoCD 監控並自動同步。
應用程式原始碼在 [`pulse-ops`](../pulse-ops)。

```
base/                     Deployment、Service、Ingress、ServiceMonitor、Grafana dashboard
overlays/
  dev/                    EKS 環境（ECR image，Jenkins 會自動更新 newTag）
  local/                  Docker Desktop 本機環境（pulse-api:local）
argocd/
  root-dev.yaml           App of Apps 入口（EKS）
  root-local.yaml         App of Apps 入口（Docker Desktop）
  platform/monitoring.yaml  kube-prometheus-stack（Prometheus + Grafana）
  envs/<env>/pulse-api.yaml pulse-api Application
```

## 使用

```bash
# 預覽產生的 YAML
kubectl kustomize overlays/dev

# 交給 ArgoCD
kubectl apply -f argocd/root-dev.yaml
```

## 規則

- 這個 repo 是叢集狀態的唯一來源：**不要手動 `kubectl edit`**，ArgoCD 的 selfHeal 會改回來
- image tag 只由 Jenkins 修改（`overlays/dev/kustomization.yaml` 的 `newTag`）
- Rollback = `git revert`

## 第一次使用前要改的地方

- `argocd/root-*.yaml`、`argocd/envs/*/pulse-api.yaml`：`repoURL` 改成你的 GitHub repo
- `overlays/dev/kustomization.yaml`：`newName` 換成你的 ECR URL
- `argocd/platform/monitoring.yaml`：Grafana `adminPassword`
