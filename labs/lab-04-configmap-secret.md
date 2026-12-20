# Lab 04 — ConfigMap & Secret

**Tujuan:** memisahkan konfigurasi dari image dan memakai Secret dengan aman.

## Langkah

### 1. Buat ConfigMap & Secret

```bash
kubectl apply -f ../manifests/05-configmap.yaml
kubectl apply -f ../manifests/05-secret.yaml
kubectl get cm,secret
kubectl describe cm app-config
```

### 2. Pakai sebagai env var

```bash
kubectl apply -f ../manifests/05-deployment-config-env.yaml
kubectl get pods -l app=config-demo
kubectl logs deploy/config-demo
```

Log menunjukkan `APP_ENV=production`, `LOG_LEVEL=info`, `DB_USER=admin`.

### 3. Pakai sebagai volume

```bash
kubectl apply -f ../manifests/05-configmap.yaml      # pastikan ada
kubectl run nginx-cm --image=nginx:1.27 --dry-run=client -o yaml \
  --overrides='{"spec":{"containers":[{"name":"nginx","image":"nginx:1.27","volumeMounts":[{"name":"c","mountPath":"/etc/nginx/conf.d"}]}],"volumes":[{"name":"c","configMap":{"name":"app-config","items":[{"key":"nginx.conf","path":"default.conf"}]}}]}}' \
  > /tmp/nginx-cm.yaml
kubectl apply -f /tmp/nginx-cm.yaml
kubectl exec nginx-cm -- cat /etc/nginx/conf.d/default.conf
```

### 4. Lihat isi Secret

```bash
kubectl get secret db-secret -o jsonpath='{.data.password}' | base64 -d; echo
```

### 5. Update ConfigMap

```bash
kubectl patch cm app-config -p '{"data":{"LOG_LEVEL":"debug"}}'
kubectl logs deploy/config-demo          # env lama (belum berubah)
kubectl rollout restart deploy/config-demo
kubectl logs deploy/config-demo          # env baru
```

## Tugas

1. Buat Secret dari file (`kubectl create secret generic ... --from-file=`) dan pakai sebagai volume.
2. Jelaskan mengapa Secret base64 bukan enkripsi.
3. Coba hapus ConfigMap yang dipakai pod, lalu lihat status pod (`kubectl describe pod`).

## Verifikasi

- [ ] Log `config-demo` menampilkan nilai dari ConfigMap/Secret.
- [ ] Bisa membaca file dari volume ConfigMap di dalam container.
- [ ] Memahami bahwa env var tidak auto-update.

## Bersih-bersih

```bash
kubectl delete -f ../manifests/05-deployment-config-env.yaml
kubectl delete -f ../manifests/05-configmap.yaml -f ../manifests/05-secret.yaml
kubectl delete pod nginx-cm
```
