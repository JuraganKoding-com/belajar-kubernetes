# 07 — Storage & Volume

Container bersifat **ephemeral**: file di dalam container hilang saat pod dibuat ulang. Volume memberi penyimpanan yang bertahan sesuai kebutuhan.

## Jenis volume umum

| Volume | Bertahan setelah pod mati? | Pemakaian |
|---|---|---|
| `emptyDir` | Tidak | Cache, file sementara, berbagi antar-container |
| `hostPath` | Di node | Khusus (agen node), hindari untuk data app |
| `configMap` / `secret` | Ikut objek | Konfigurasi |
| `persistentVolumeClaim` | **Ya** | Database, data penting |

## emptyDir

```yaml
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo hello > /data/file; sleep 3600"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      emptyDir: {}
```

## PersistentVolume (PV), PersistentVolumeClaim (PVC), StorageClass

```
Pod → PVC (permintaan penyimpanan) → PV (volume nyata) ← StorageClass (provisioner)
```

- **PVC**: permintaan aplikasi (ukuran & access mode). Biasanya ini yang ditulis developer.
- **PV**: resource penyimpanan di cluster. Bisa dibuat manual (static) atau otomatis oleh StorageClass (dynamic).
- **StorageClass**: menentukan jenis storage & provisioner (mis. `standard`, `gp3`, `local-path`).

### PVC

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard     # sesuaikan dengan cluster
  resources:
    requests:
      storage: 1Gi
```

```bash
kubectl apply -f manifests/06-pvc.yaml
kubectl get pvc
kubectl get pv
```

### Memakai PVC di Deployment

```yaml
spec:
  containers:
    - name: app
      image: nginx:1.27
      volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: data-pvc
```

Volume `ReadWriteOnce` (RWO) hanya bisa di-mount satu node — perhatikan untuk replika > 1. Untuk aplikasi multi-replika yang butuh data bersama, pakai storage `ReadWriteMany` atau arsitektur stateless + database eksternal.

## Access modes

| Mode | Arti |
|---|---|
| `ReadWriteOnce` (RWO) | Satu node baca-tulis |
| `ReadOnlyMany` (ROX) | Banyak node baca saja |
| `ReadWriteMany` (RWX) | Banyak node baca-tulis |
| `ReadWriteOncePod` (RWOP) | Satu pod baca-tulis |

## StorageClass & reclaim policy

- Dynamic provisioning: PVC langsung membuat PV lewat provisioner StorageClass.
- `reclaimPolicy`: `Delete` (hapus PV saat PVC dihapus) atau `Retain` (pertahankan data).
- Cek: `kubectl get storageclass`.

Di kind, default-nya `standard` (local-path). Di cloud: `gp3` (EBS), `pd-standard` (GCE), dst.

## StatefulSet + volumeClaimTemplates

Memberi tiap pod volume sendiri yang stabil:

```yaml
volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 1Gi
```

Pod `db-0` mendapat PVC `data-db-0`, `db-1` mendapat `data-db-1`.

## Praktik baik

- Jangan pakai `hostPath` untuk data aplikasi.
- Backup data di PVC secara terpisah (VolumeSnapshot atau tool backup).
- Pastikan reclaim policy sesuai (data penting → `Retain`).
- Ukuran & performa StorageClass berbeda-beda; pilih sesuai kebutuhan.

## Rangkuman

- Volume memberi penyimpanan; `emptyDir` sementara, PVC persisten.
- Pola: Pod → PVC → (StorageClass) → PV.
- StatefulSet memakai `volumeClaimTemplates` untuk volume per-pod.

Lanjut ke [08 — Scheduling & Workload Lanjut](08-scheduling-dan-workload-lanjut.md).
