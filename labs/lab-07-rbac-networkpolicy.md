# Lab 07 — RBAC & NetworkPolicy

**Tujuan:** membatasi izin ServiceAccount dan mengontrol trafik antar-pod.

## Prasyarat

Namespace `belajar` ada. Gunakan CNI yang mendukung NetworkPolicy (kind/minikube dengan Calico/Cilium; `kind` default memakai kindnet yang **tidak** menegakkan NetworkPolicy — untuk lab ini pasang Calico atau gunakan k3s/Cilium).

## Bagian A — RBAC

### 1. Terapkan Role & ServiceAccount

```bash
kubectl apply -f ../manifests/09-rbac.yaml
kubectl get sa,role,rolebinding -n belajar
```

### 2. Uji izin

```bash
kubectl auth can-i list pods --as=system:serviceaccount:belajar:app-sa -n belajar      # yes
kubectl auth can-i delete pods --as=system:serviceaccount:belajar:app-sa -n belajar    # no
kubectl auth can-i list pods --as=system:serviceaccount:belajar:app-sa -n default      # no
```

### 3. Privilege escalation (demo konsep)

Beri Role izin `pods/exec` lalu tunjukkan bahwa tanpa izin, `kubectl exec --as=...` ditolak. Jelaskan mengapa `create pods/exec` berbahaya.

## Bagian B — NetworkPolicy

### 1. Siapkan pod & service

```bash
kubectl apply -f ../manifests/02-deployment-nginx.yaml
kubectl apply -f ../manifests/03-service-clusterip.yaml
kubectl run frontend --image=busybox:1.36 --labels="app=frontend" -- sleep 3600
kubectl run other --image=busybox:1.36 --labels="app=other" -- sleep 3600
```

### 2. Tanpa policy: semua boleh

```bash
kubectl exec -it frontend -- wget -qO- http://web
kubectl exec -it other -- wget -qO- http://web
```

### 3. Terapkan policy

```bash
kubectl apply -f ../manifests/09-networkpolicy.yaml
```

### 4. Uji lagi

```bash
kubectl exec -it frontend -- wget -qO- --timeout=3 http://web      # berhasil
kubectl exec -it other -- wget -qO- --timeout=3 http://web         # gagal/timeout
```

## Tugas

1. Hapus `default-deny-ingress` dari manifest sementara dan bandingkan hasilnya.
2. Buat policy yang mengizinkan `app=other` hanya ke port 443 (yang tidak dipakai); amati hasilnya.
3. Buat Egress policy untuk `frontend` agar hanya boleh DNS (UDP/TCP 53) dan port 80 ke `app=web`.

## Verifikasi

- [ ] `auth can-i` menunjukkan `yes`/`no` sesuai Role.
- [ ] `frontend` bisa akses `web`, `other` ditolak setelah policy aktif.
- [ ] Memahami default-deny.

## Bersih-bersih

```bash
kubectl delete -f ../manifests/09-networkpolicy.yaml
kubectl delete pod frontend other
kubectl delete -f ../manifests/03-service-clusterip.yaml -f ../manifests/02-deployment-nginx.yaml
kubectl delete -f ../manifests/09-rbac.yaml
```
