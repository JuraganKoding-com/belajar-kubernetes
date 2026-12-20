# Lab 08 — Troubleshooting Sengaja

**Tujuan:** berlatih mendiagnosis berbagai kegagalan umum.

Untuk setiap kasus: jalankan, diagnosa dengan `get`/`describe`/`logs`, jelaskan akar masalah, lalu perbaiki.

## Kasus 1 — ImagePullBackOff

```bash
kubectl run bad-image --image=nginx:versi-yang-tidak-ada
kubectl get pod bad-image
```

Dugaan & perbaikan: ____

## Kasus 2 — CrashLoopBackOff

```bash
kubectl run crash --image=busybox:1.36 -- sh -c 'echo gagal; exit 1'
kubectl get pod crash
kubectl logs crash --previous
```

Dugaan & perbaikan: ____

Catatan: untuk melihat `--previous`, tunggu container sempat restart sekali.

## Kasus 3 — Pending (salah nodeSelector)

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: pending-node
spec:
  nodeSelector:
    disktype: nvme-tidak-ada
  containers:
    - name: app
      image: nginx:1.27
EOF
kubectl describe pod pending-node | tail -20
```

Akar masalah ada di Events. Perbaikan: hapus `nodeSelector` atau beri label yang cocok pada node.

## Kasus 4 — ConfigMap hilang

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: missing-cm
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo $APP_ENV; sleep 3600"]
      env:
        - name: APP_ENV
          valueFrom:
            configMapKeyRef:
              name: tidak-ada
              key: APP_ENV
EOF
kubectl get pod missing-cm
kubectl describe pod missing-cm | tail -15
```

Perbaikan: buat ConfigMap yang direferensikan atau perbaiki namanya.

## Kasus 5 — Service tanpa endpoint

```bash
kubectl create deployment web --image=nginx:1.27
kubectl create service clusterip web-wrong --tcp=80:8080
kubectl get endpoints web-wrong
```

Jelaskan kenapa kosong/salah dan perbaiki Service agar mengarah ke port container 80 dengan selector `app=web`.

## Kasus 6 — OOMKilled

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: oom
spec:
  containers:
    - name: stress
      image: busybox:1.36
      command: ["sh", "-c", "x=1; while true; do x=\$x\$x; done"]
      resources:
        requests: { memory: 16Mi }
        limits: { memory: 32Mi }
EOF
kubectl get pod oom -w
```

Tekan `Ctrl+C` setelah status `OOMKilled`/`CrashLoopBackOff`. Perbaikan: naikkan limit atau perbaiki aplikasi.

## Checklist diagnosis yang dipakai

```bash
kubectl get pod <nama> -o wide
kubectl describe pod <nama>              # baca Events!
kubectl logs <nama> --previous
kubectl get events --sort-by=.lastTimestamp | tail -20
kubectl get endpoints <svc>
kubectl get pvc
```

## Verifikasi

- [ ] Bisa menjelaskan penyebab tiap kasus dari output `describe`/`logs`.
- [ ] Semua kasus berhasil diperbaiki atau dihapus dengan bersih.

## Bersih-bersih

```bash
kubectl delete pod bad-image crash pending-node missing-cm oom --ignore-not-found
kubectl delete deploy web --ignore-not-found
kubectl delete svc web-wrong --ignore-not-found
```
