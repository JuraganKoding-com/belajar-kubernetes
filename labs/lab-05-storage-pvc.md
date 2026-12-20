# Lab 05 — Storage & PVC

**Tujuan:** memahami PV/PVC, menulis data yang bertahan, dan melihat reclaim.

## Langkah

### 1. Cek StorageClass

```bash
kubectl get storageclass
```

Catat nama default-nya. Manifest memakai `standard`; jika cluster kamu berbeda (mis. `local-path`, `gp3`), ubah di `../manifests/06-pvc.yaml`.

### 2. Buat PVC

```bash
kubectl apply -f ../manifests/06-pvc.yaml
kubectl get pvc
```

Tunggu status `Bound`. Lihat PV yang dibuat:

```bash
kubectl get pv
```

### 3. Pakai di Deployment

```bash
kubectl apply -f ../manifests/05-configmap.yaml
kubectl apply -f ../manifests/06-deployment-with-volume.yaml
kubectl get pods -l app=web-volume
```

Tulis data ke volume:

```bash
POD=$(kubectl get pod -l app=web-volume -o jsonpath='{.items[0].metadata.name}')
kubectl exec -it $POD -- sh -c 'echo "halo dari PVC" > /usr/share/nginx/html/index.html'
kubectl port-forward pod/$POD 8081:80 &
curl http://localhost:8081
```

Hentikan port-forward (`kill %1` atau `Ctrl+C`).

### 4. Uji persistensi

```bash
kubectl delete pod $POD
kubectl wait --for=condition=Ready pod -l app=web-volume --timeout=60s
NEWPOD=$(kubectl get pod -l app=web-volume -o jsonpath='{.items[0].metadata.name}')
kubectl exec -it $NEWPOD -- cat /usr/share/nginx/html/index.html
```

Data tetap ada karena tersimpan di PVC, bukan di container.

### 5. Lihat reclaim policy

```bash
kubectl get pv -o custom-columns='NAME:.metadata.name,RECLAIM:.spec.persistentVolumeReclaimPolicy,STATUS:.status.phase'
```

## Tugas

1. Buat PVC 5Gi, lihat apakah provisioner mendukung ukuran tersebut.
2. Bandingkan `emptyDir` vs PVC: buat pod dengan `emptyDir`, tulis file, hapus pod, dan cek data hilang.
3. Jelaskan kenapa Deployment multi-replika dengan PVC RWO bisa bermasalah.

## Verifikasi

- [ ] PVC `Bound`.
- [ ] File di PVC bertahan setelah pod dihapus.
- [ ] Bisa menjelaskan reclaim policy.

## Bersih-bersih

```bash
kubectl delete -f ../manifests/06-deployment-with-volume.yaml
kubectl delete -f ../manifests/06-pvc.yaml
```
