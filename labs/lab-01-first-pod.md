# Lab 01 — Pod Pertama & kubectl

**Tujuan:** menjalankan pod pertama, memahami `get`, `describe`, `logs`, `exec`.

## Prasyarat

Cluster lokal aktif dan namespace `belajar` sudah dibuat (lihat [README](README.md)).

## Langkah

### 1. Jalankan pod

```bash
kubectl apply -f ../manifests/01-pod-nginx.yaml
kubectl get pods
```

Tunggu sampai status `Running`.

### 2. Lihat detail

```bash
kubectl get pod web -o wide
kubectl describe pod web
```

Perhatikan bagian **Events** di bawah: ada `Scheduled`, `Pulling`, `Pulled`, `Created`, `Started`.

### 3. Log & exec

```bash
kubectl logs web
kubectl exec -it web -- sh
# di dalam container:
hostname
cat /etc/os-release
curl -s localhost | head -5
exit
```

### 4. Port forward & akses dari laptop

```bash
kubectl port-forward pod/web 8080:80
# buka terminal lain:
curl http://localhost:8080
```

Hentikan port-forward dengan `Ctrl+C`.

### 5. Hapus pod

```bash
kubectl delete -f ../manifests/01-pod-nginx.yaml
```

## Tugas

1. Buat pod `busybox` tanpa file YAML:
   `kubectl run busybox --image=busybox:1.36 -- sleep 3600`
2. Masuk ke pod tersebut dan jalankan `nslookup kubernetes.default`.
3. Hapus pod `busybox`.
4. Jelaskan perbedaan `kubectl apply -f` dan `kubectl run`.

## Verifikasi

- [ ] Pod sempat `Running`.
- [ ] Bisa melihat event di `describe pod`.
- [ ] Bisa mengakses nginx lewat `port-forward`.
