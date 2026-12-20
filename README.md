# Belajar Kubernetes

Bahan belajar Kubernetes berbahasa Indonesia, dari dasar sampai siap produksi. Berisi materi Markdown, manifest YAML siap pakai, dan lab bertahap.

## Isi

| Modul | Topik |
|---|---|
| [00](docs/00-pengenalan-kubernetes.md) | Pengenalan Kubernetes, model deklaratif |
| [01](docs/01-arsitektur-kubernetes.md) | Arsitektur control plane & worker node |
| [02](docs/02-kubectl-dasar.md) | kubectl dasar & cluster lokal |
| [03](docs/03-pod-dan-workload.md) | Pod, Deployment, StatefulSet, DaemonSet, Job, CronJob |
| [04](docs/04-service-dan-networking.md) | Service, DNS internal, endpoints |
| [05](docs/05-ingress.md) | Ingress, TLS, Ingress Controller |
| [06](docs/06-konfigurasi-configmap-secret.md) | ConfigMap & Secret |
| [07](docs/07-storage-volume.md) | Volume, PV, PVC, StorageClass |
| [08](docs/08-scheduling-dan-workload-lanjut.md) | Requests/limits, affinity, taint, PDB, HPA |
| [09](docs/09-keamanan-rbac-networkpolicy.md) | RBAC, ServiceAccount, NetworkPolicy, Pod Security |
| [10](docs/10-probes-resources-health.md) | Probes, QoS, ResourceQuota |
| [11](docs/11-helm.md) | Helm & Kustomize |
| [12](docs/12-observability-logging.md) | Metrics, logging, tracing |
| [13](docs/13-troubleshooting.md) | Diagnosis & perbaikan masalah umum |
| [14](docs/14-produksi-checklist.md) | Checklist produksi |

## Struktur repositori

```
.
├── docs/        # materi pembelajaran
├── manifests/   # contoh manifest YAML siap apply
└── labs/        # latihan bertahap + verifikasi
```

## Prasyarat

- Docker (untuk kind/minikube/k3s)
- `kubectl`
- Salah satu cluster lokal: [kind](https://kind.sigs.k8s.io/), [minikube](https://minikube.sigs.k8s.io/), atau [k3s](https://k3s.io/)

```bash
kind create cluster --name belajar
kubectl create namespace belajar
kubectl config set-context --current --namespace=belajar
```

## Cara belajar

1. Baca modul `docs/` berurutan.
2. Kerjakan lab di `labs/` yang sesuai; manifest ada di `manifests/`.
3. Jalankan `kubectl apply -f manifests/<file>.yaml` untuk mencoba langsung.
4. Sebelum masuk produksi, gunakan [checklist produksi](docs/14-produksi-checklist.md).

## Menjalankan semua manifest

```bash
# satu per satu (disarankan, agar mudah dipahami)
kubectl apply -f manifests/02-deployment-nginx.yaml
kubectl apply -f manifests/03-service-clusterip.yaml

# atau semua sekaligus (beberapa butuh namespace belajar)
kubectl apply -f manifests/
```

Beberapa manifest memakai `storageClassName: standard` dan namespace `belajar` — sesuaikan dengan cluster kamu.

## Kontribusi

Silakan buka issue/PR untuk koreksi, tambahan modul, atau perbaikan manifest.

## Lisensi

[MIT](LICENSE)
