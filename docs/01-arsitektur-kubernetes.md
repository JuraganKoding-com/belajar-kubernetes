# 01 — Arsitektur Kubernetes

Cluster Kubernetes terdiri dari **control plane** (pengambil keputusan) dan **worker node** (yang menjalankan container).

## Gambaran besar

```
                    ┌─────────────────────────────┐
   kubectl ────────▶│      CONTROL PLANE          │
                    │  API Server ── etcd         │
                    │     │                       │
                    │  Scheduler   Controller Mgr │
                    └─────┬───────────────┬───────┘
                          │               │
                ┌─────────▼────┐   ┌──────▼───────┐
                │  Worker Node │   │  Worker Node │
                │  kubelet     │   │  kubelet     │
                │  kube-proxy  │   │  kube-proxy  │
                │  container   │   │  container   │
                │  runtime     │   │  runtime     │
                └──────────────┘   └──────────────┘
```

## Komponen Control Plane

### API Server (`kube-apiserver`)
- Satu-satunya pintu masuk ke cluster (REST API).
- Semua perintah `kubectl` dan komponen lain lewat sini.
- Melakukan autentikasi, otorisasi (RBAC), validasi, dan admission control.

### etcd
- Key-value store terdistribusi; **satu-satunya sumber kebenaran** (source of truth).
- Simpan seluruh state cluster. Wajib di-backup di produksi.

### Scheduler (`kube-scheduler`)
- Memutuskan pod baru diletakkan di node mana.
- Mempertimbangkan resource request, affinity, taint/toleration, dll.
- Hanya *memilih*, tidak menjalankan.

### Controller Manager (`kube-controller-manager`)
- Menjalankan banyak controller: Deployment, ReplicaSet, Job, Node, Endpoint, dsb.
- Tiap controller menjalankan reconciliation loop-nya sendiri.

### cloud-controller-manager (opsional)
- Menghubungkan cluster dengan API cloud (load balancer, disk, node lifecycle).

## Komponen Worker Node

### kubelet
- Agen di tiap node; memastikan pod berjalan sesuai spec.
- Melaporkan status node & pod ke API server.

### container runtime
- Yang benar-benar menjalankan container (containerd, CRI-O).
- Docker (dockershim) sudah tidak didukung.

### kube-proxy
- Mengatur aturan jaringan untuk **Service** (iptables/IPVS/nftables).
- Membuat trafik ke IP Service sampai ke pod yang tepat.

### CNI plugin (mis. Calico, Flannel, Cilium)
- Memberi IP ke pod dan mengatur routing antar-pod.
- Wajib ada; tidak termasuk bawaan inti.

## Alur: `kubectl apply -f deployment.yaml`

1. `kubectl` mengirim manifest ke API server.
2. API server memvalidasi & menyimpan ke etcd.
3. **Deployment controller** membuat objek ReplicaSet.
4. **ReplicaSet controller** membuat N objek Pod (status `Pending`).
5. **Scheduler** memilih node untuk tiap Pod (`Pending` → terikat node).
6. **kubelet** di node menarik image & menjalankan container.
7. kubelet melaporkan status Pod → `Running`; kube-proxy memperbarui aturan Service.

## Multi-node & high availability

- Control plane bisa lebih dari satu (biasanya 3) untuk HA; etcd butuh quorum mayoritas.
- Worker node bisa puluhan/ratusan.
- Di cloud, control plane sering dikelola penyedia (EKS, GKE, AKS).

## Resource & scope

| Scope | Contoh |
|---|---|
| Cluster-wide | Node, PersistentVolume, StorageClass, ClusterRole |
| Namespaced | Pod, Deployment, Service, ConfigMap, Secret, PVC, Role |

## Rangkuman

- Control plane = API server + etcd + scheduler + controller manager.
- Node = kubelet + container runtime + kube-proxy + CNI.
- Semua lewat API server; semuanya bekerja dengan pola reconciliation.

Lanjut ke [02 — kubectl Dasar](02-kubectl-dasar.md).
