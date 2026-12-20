# Lab 06 — Ingress

**Tujuan:** mengekspos beberapa Service melalui satu Ingress berbasis host/path.

## Prasyarat

Ingress Controller aktif (contoh untuk kind):

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

> Jika memakai kind tanpa port mapping, kamu tetap bisa menguji lewat `kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80` dengan header `Host: web.local`.

## Langkah

### 1. Jalankan aplikasi & Service

```bash
kubectl apply -f ../manifests/02-deployment-nginx.yaml
kubectl apply -f ../manifests/03-service-clusterip.yaml
```

### 2. Buat Ingress

```bash
kubectl apply -f ../manifests/04-ingress-nginx.yaml
kubectl get ingress
kubectl describe ingress web
```

### 3. Akses

Tambahkan ke `/etc/hosts`:

```
127.0.0.1 web.local
```

Lalu:

```bash
curl http://web.local
# jika pakai port-forward:
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80 &
curl -H "Host: web.local" http://localhost:8080
```

### 4. Tambah Service kedua & path routing

Buat Deployment `api` (bisa memakai image `hashicorp/http-echo` atau nginx) dan Service `api`, lalu tambahkan path `/api` di Ingress menuju Service `api`. Uji `curl http://web.local/api`.

## Tugas

1. Tambahkan host kedua `api.local` ke Ingress dan arahkan ke Service lain.
2. Aktifkan TLS dengan `kubectl create secret tls` dan self-signed cert (`openssl req -x509 ...`). Uji `curl -k https://web.local`.
3. Cek log ingress controller: `kubectl logs -n ingress-nginx deploy/ingress-nginx-controller --tail=20`.

## Verifikasi

- [ ] `curl http://web.local` mengembalikan halaman nginx.
- [ ] Ingress muncul di `kubectl get ingress` dengan address.
- [ ] Memahami peran Ingress Controller.

## Bersih-bersih

```bash
kubectl delete -f ../manifests/04-ingress-nginx.yaml
kubectl delete -f ../manifests/03-service-clusterip.yaml -f ../manifests/02-deployment-nginx.yaml
```
