# pulse-ops-manifests

[pulse-ops](https://github.com/alex1290/pulse-ops) 的 Kubernetes manifests。ArgoCD 監控這個 repo，叢集狀態以這裡為準。

## 結構

```
base/                          pulse-api 本體（所有環境共用）
  deployment.yaml              三種 probe、resources、minReadySeconds、non-root
  service.yaml / ingress.yaml
  hpa.yaml                     依 CPU 在 1–5 個 Pod 間擴展
  servicemonitor.yaml          讓 Prometheus 抓 /metrics
  prometheusrule.yaml          4 條告警規則（含預測性記憶體告警）
  alertmanagerconfig.yaml      這個 namespace 的告警送到 Discord
  grafana-dashboard.yaml       pulse-api dashboard（Grafana sidecar 自動載入）
alert-analyzer/                告警自動分析服務（唯讀 RBAC）
overlays/
  local/                       Docker Desktop：本機 image、Sealed Secret、接上 analyzer
  dev/                         EKS：ECR image（Jenkins 會自動更新 newTag）
platform/sealed-secrets/       vendored 的 sealed-secrets controller（官方 Helm repo 已失效）
argocd/
  root-local.yaml / root-dev.yaml   App of Apps 入口
  platform/                    monitoring、metrics-server、sealed-secrets（sync-wave -1，先部署）
  envs/<env>/                  pulse-api Application + 各環境的 patch
```

## 使用

```bash
# 預覽產生的 YAML
kubectl kustomize overlays/local

# 交給 ArgoCD（只要 apply 這一個檔案）
kubectl apply -f argocd/root-local.yaml
```

## 環境差異

| | local（Docker Desktop） | dev（EKS） |
|---|---|---|
| Image | `pulse-api:local`、`alert-analyzer:local` | ECR，tag 由 CI 更新 |
| HPA 最少 Pod 數 | 1 | 2 |
| Discord / analyzer | ✅ | 尚未設定 |
| metrics-server | `--kubelet-insecure-tls`（自簽憑證） | 預設 |
| node-exporter | 關掉 `hostRootFsMount` | 預設 |

## 規則

- **不要手動 `kubectl edit`**：ArgoCD 的 selfHeal 會改回來，要改就改 Git
- **機密不放明文**：用 `kubeseal` 加密成 SealedSecret 再 commit（步驟見 pulse-ops 的 [docs/setup.md](https://github.com/alex1290/pulse-ops/blob/main/docs/setup.md#4-告警與自動分析)）
- **Rollback = `git revert`**
- dev 的 image tag 只由 CI 修改

## 使用前要改的地方（dev / EKS）

- `overlays/dev/kustomization.yaml`：`newName` 換成你的 ECR URL
- `argocd/platform/monitoring.yaml`：Grafana `adminPassword`
