# 00 — Pengenalan Kubernetes

## Apa itu Kubernetes?

Kubernetes (K8s) adalah **orkestrator container** open-source: ia mengurus *di mana* container dijalankan, *berapa banyak* replika, *bagaimana* saling terhubung, dan *apa yang terjadi* saat sesuatu mati.

Tanpa orkestrator kamu harus manual: `docker run`, atur port, restart kalau crash, perbesar server, dan pindahkan beban. Kubernetes mengotomatisasi semua itu lewat model **deklaratif**.

## Deklaratif vs imperatif

| Imperatif | Deklaratif |
|---|---|
| "Jalankan nginx 3 kali" | "Saya ingin 3 replika nginx selalu ada" |
| `docker run --scale` | `replicas: 3` di YAML |
| Kamu yang mengecek & memperbaiki | **Controller** yang merekonsiliasi state |

Konsep kunci: **reconciliation loop**. Kubernetes terus membandingkan *keinginan* (spec) dengan *kenyataan* (status) dan bertindak sampai sama.

```
while true:
    if actual != desired:
        take action
```

Karena itu kamu cukup menyimpan manifest di Git (GitOps) dan Kubernetes mengurus sisanya.

## Masalah yang dipecahkan

- **Scaling**: dari 1 ke 50 pod cukup ubah angka `replicas`.
- **Self-healing**: pod crash/hilang otomatis diganti.
- **Rolling update & rollback**: deploy versi baru tanpa downtime.
- **Service discovery**: aplikasi memanggil `http://api:8080`, bukan IP yang berubah-ubah.
- **Portabilitas**: jalan sama di laptop (kind/minikube), on-prem, maupun cloud.

## Kapan TIDAK perlu Kubernetes

- Aplikasi monolit sederhana di 1 server → Docker Compose cukup.
- Tim kecil tanpa kebutuhan HA.
- Beban kerja batch sederhana → systemd + cron mungkin lebih murah.

Kubernetes punya kurva belajar dan biaya operasional. Pakai kalau manfaatnya jelas.

## Istilah dasar

| Istilah | Arti |
|---|---|
| **Cluster** | Kumpulan mesin (node) yang menjalankan K8s |
| **Node** | Mesin (VM/fisik) anggota cluster |
| **Control plane** | Otak cluster (API server, scheduler, dll.) |
| **Pod** | Unit terkecil: satu/lebih container berbagi network & storage |
| **Manifest** | File YAML yang mendeskripsikan objek K8s |
| **Object / Resource** | Entitas di K8s (Pod, Deployment, Service, ...) |
| **Namespace** | Pembatas logis (mis. `dev`, `prod`, `kube-system`) |
| **kubectl** | CLI untuk bicara dengan cluster |

## Alur kerja dasar

```
tulis YAML → kubectl apply -f file.yaml → API server menyimpan ke etcd
                                            ↓
                         controller & scheduler bekerja
                                            ↓
                                      objek berjalan
```

## Ekosistem singkat

- **Workload**: Pod, Deployment, StatefulSet, DaemonSet, Job, CronJob
- **Networking**: Service, Ingress, NetworkPolicy, CoreDNS
- **Config**: ConfigMap, Secret, env, volume
- **Storage**: PV, PVC, StorageClass
- **Keamanan**: RBAC, ServiceAccount, Pod Security, NetworkPolicy
- **Operasional**: Helm, Kustomize, Prometheus, Grafana, Loki, Argo CD

Semua ini dibahas di modul-modul berikutnya.

## Rangkuman

- Kubernetes = orkestrator container deklaratif.
- Kamu menulis *keinginan*, controller yang mengejar kenyataan.
- Mulai dari Pod → Deployment → Service → Ingress, lalu naik ke keamanan, storage, observability.

Lanjut ke [01 — Arsitektur](01-arsitektur-kubernetes.md).
