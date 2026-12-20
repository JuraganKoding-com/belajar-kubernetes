# Lab 02 — Deployment, Scale, Rollout & Rollback

**Tujuan:** mengelola replika dan update versi tanpa downtime.

## Langkah

### 1. Deploy

```bash
kubectl apply -f ../manifests/02-deployment-nginx.yaml
kubectl get deploy,pods
```

Kamu akan melihat 3 pod dengan nama acak (`web-xxxx-yyyy`).

### 2. Lihat ReplicaSet & rollout

```bash
kubectl get rs
kubectl rollout status deploy/web
kubectl rollout history deploy/web
```

### 3. Scale

```bash
kubectl scale deploy/web --replicas=5
kubectl get pods
```

Coba hapus satu pod, amati Deployment membuat penggantinya (self-healing):

```bash
kubectl delete pod -l app=web --wait=false
kubectl get pods
```

### 4. Update image (rolling update)

```bash
kubectl set image deploy/web nginx=nginx:1.28
kubectl rollout status deploy/web
kubectl get pods -w
```

Tekan `Ctrl+C` setelah semua pod baru berjalan.

### 5. Rollback

```bash
kubectl rollout history deploy/web
kubectl rollout undo deploy/web
kubectl rollout status deploy/web
```

### 6. Restart (tanpa ubah spec)

```bash
kubectl rollout restart deploy/web
```

## Tugas

1. Pacu rollout `nginx:1.28` lalu rollback — catat nomor revisi.
2. Ubah `replicas` di file YAML menjadi 2 lalu `kubectl apply`; apakah pod berkurang?
3. Jelaskan apa yang terjadi saat `kubectl apply` diubah manual via `kubectl edit` lalu `apply` lagi.

## Verifikasi

- [ ] Ada 3 pod dari 1 Deployment.
- [ ] Rolling update selesai tanpa pod `Error`.
- [ ] Rollback mengembalikan image ke versi sebelumnya.

## Bersih-bersih

```bash
kubectl delete -f ../manifests/02-deployment-nginx.yaml
```
