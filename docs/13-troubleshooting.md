# 13 — Troubleshooting

Pendekatan sistematis: lihat status → lihat event → lihat log → periksa konfigurasi.

## Alur diagnosis pod

```bash
kubectl get pods -o wide            # status & node
kubectl describe pod <nama>         # event di bagian bawah
kubectl logs <nama> [-c container]  # log container
kubectl logs <nama> --previous      # container yang crash
kubectl exec -it <nama> -- sh       # cek dari dalam
```

## Status umum & penyebabnya

| Status | Kemungkinan penyebab | Cek |
|---|---|---|
| `Pending` | Tidak ada node cocok / resource kurang / PVC belum bound | `describe pod` → Events; `get pvc` |
| `ImagePullBackOff` / `ErrImagePull` | Nama/tag image salah, registry private tanpa secret, kredensial salah | `describe pod`, cek `imagePullSecrets` |
| `CrashLoopBackOff` | Aplikasi crash atau konfigurasi salah | `logs --previous`, `describe pod` |
| `OOMKilled` | Melebihi memory limit | `describe pod`, naikkan limit / perbaiki memory leak |
| `CreateContainerConfigError` | ConfigMap/Secret yang direferensikan tidak ada | `describe pod`, cek nama & key |
| `Running` tapi tidak siap | Readiness probe gagal | `describe pod`, cek probe & aplikasi |
| `Completed` | Job selesai (normal) | — |
| Service tidak bisa diakses | Selector salah / pod belum ready / NetworkPolicy | `get endpoints svc`, `describe svc` |

## Service & networking

```bash
kubectl get endpoints <svc>             # kosong = selector tidak cocok / pod belum ready
kubectl describe svc <svc>
# uji dari dalam cluster
kubectl run tmp --rm -it --image=curlimages/curl -- sh
curl http://<svc>.<ns>.svc.cluster.local
# cek DNS
nslookup <svc>
```

Checklist:
1. Label pod cocok dengan `spec.selector` Service?
2. `targetPort` sesuai port container?
3. Pod `Ready`? (readiness gagal → tidak masuk endpoints)
4. NetworkPolicy memblokir?
5. Ingress: cek `kubectl describe ingress` & log ingress controller.

## Scheduler & resource

```bash
kubectl describe node <node> | grep -A10 "Allocated resources"
kubectl get pods -A -o wide --field-selector spec.nodeName=<node>
kubectl get events --sort-by=.lastTimestamp | tail -30
```

Jika Pending karena resource: turunkan requests atau tambah node.
Jika Pending karena taint: tambahkan toleration.
Jika Pending karena affinity: periksa label node.

## Node bermasalah

```bash
kubectl get nodes
kubectl describe node <node>          # Conditions: Ready, MemoryPressure, DiskPressure
kubectl cordon <node>                 # jangan jadwalkan pod baru
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <node>
```

## Masalah umum lain

- **ConfigMap/Secret berubah tapi pod tidak berubah**: env var butuh restart; volume ter-update dengan jeda.
- **Deployment stuck rollout**: `kubectl rollout status deploy/x`, lihat `describe`, cek readiness probe; `rollout undo` untuk kembali.
- **HPA tidak scaling**: metrics-server belum terpasang atau requests tidak diset.
- **PVC terus Pending**: StorageClass salah/tidak ada, atau ukuran tidak didukung.
- **Namespace stuck Terminating**: masih ada resource/finalizer — periksa `kubectl api-resources` & finalizer.

## Perintah troubleshooting andalan

```bash
kubectl get events -A --sort-by=.lastTimestamp | tail -50
kubectl describe pod <nama>
kubectl logs <nama> --previous
kubectl exec -it <nama> -- sh
kubectl rollout status deploy/<nama>
kubectl auth can-i <verb> <resource> --as=system:serviceaccount:<ns>:<sa>
```

## Rangkuman

- Selalu mulai dari `get`, lalu `describe` (event), lalu `logs`.
- Hafalkan arti status: Pending, ImagePullBackOff, CrashLoopBackOff, OOMKilled.
- Service bermasalah → cek endpoints, selector, dan readiness.

Lanjut ke [14 — Checklist Produksi](14-produksi-checklist.md).
