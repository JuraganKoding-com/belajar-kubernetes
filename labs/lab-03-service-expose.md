# Lab 03 — Service & Akses

**Tujuan:** menghubungkan pod lewat Service, memahami selector & endpoints.

## Langkah

### 1. Jalankan Deployment + Service

```bash
kubectl apply -f ../manifests/02-deployment-nginx.yaml
kubectl apply -f ../manifests/03-service-clusterip.yaml
kubectl get svc,endpoints
```

Pastikan `endpoints` berisi 3 IP pod.

### 2. Akses dari dalam cluster

```bash
kubectl run curl --rm -it --image=curlimages/curl -- sh
# di dalam:
curl http://web
curl http://web.belajar.svc.cluster.local
nslookup web
exit
```

### 3. Uji dengan salah selector

Edit sementara selector Service menjadi `app: salah`:

```bash
kubectl patch svc web -p '{"spec":{"selector":{"app":"salah"}}}'
kubectl get endpoints web
```

Endpoints menjadi kosong dan `curl` gagal. Kembalikan:

```bash
kubectl patch svc web -p '{"spec":{"selector":{"app":"web"}}}'
```

### 4. NodePort

```bash
kubectl apply -f ../manifests/03-service-nodeport.yaml
kubectl get svc web-nodeport
```

Akses sesuai jenis cluster:
- **minikube**: `minikube service web-nodeport -n belajar --url`
- **kind**: `kubectl port-forward svc/web-nodeport 8080:80` (atau buat cluster dengan port mapping)
- **k3s/k3d**: `curl http://localhost:30080`

## Tugas

1. Buat Service baru bernama `web-alt` yang juga mengarah ke pod `app=web` dengan port 80. Apakah bisa diakses?
2. Buat Service `ExternalName` yang mengarah ke `example.com`; coba `nslookup`.
3. Jelaskan beda `port` dan `targetPort`.

## Verifikasi

- [ ] `curl http://web` dari pod lain berhasil.
- [ ] Endpoints kosong saat selector salah.
- [ ] NodePort bisa diakses.

## Bersih-bersih

```bash
kubectl delete -f ../manifests/03-service-clusterip.yaml -f ../manifests/03-service-nodeport.yaml
kubectl delete -f ../manifests/02-deployment-nginx.yaml
```
