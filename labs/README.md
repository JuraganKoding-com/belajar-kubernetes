# Labs — Latihan Bertahap

Setiap lab bisa dikerjakan berurutan. Prasyarat: cluster lokal (kind/minikube/k3s).

## Persiapan umum

```bash
# 1. Buat cluster (contoh kind)
kind create cluster --name belajar

# 2. Buat namespace kerja
kubectl create namespace belajar
kubectl config set-context --current --namespace=belajar

# 3. Cek
kubectl get nodes
```

## Daftar lab

| Lab | Topik | Manifest terkait |
|---|---|---|
| [Lab 01](lab-01-first-pod.md) | Pod pertama & kubectl | `manifests/01-pod-nginx.yaml` |
| [Lab 02](lab-02-deployment-scale-rollout.md) | Deployment, scale, rollout, rollback | `manifests/02-deployment-nginx.yaml` |
| [Lab 03](lab-03-service-expose.md) | Service & akses | `manifests/03-*.yaml` |
| [Lab 04](lab-04-configmap-secret.md) | ConfigMap & Secret | `manifests/05-*.yaml` |
| [Lab 05](lab-05-storage-pvc.md) | PVC & volume | `manifests/06-*.yaml` |
| [Lab 06](lab-06-ingress.md) | Ingress | `manifests/04-ingress-nginx.yaml` |
| [Lab 07](lab-07-rbac-networkpolicy.md) | RBAC & NetworkPolicy | `manifests/09-*.yaml` |
| [Lab 08](lab-08-troubleshooting.md) | Troubleshooting sengaja | (membuat pod rusak) |

## Bersih-bersih

```bash
kubectl delete namespace belajar
kind delete cluster --name belajar
```
