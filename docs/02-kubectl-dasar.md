# 02 — kubectl Dasar

`kubectl` adalah CLI untuk berinteraksi dengan API server Kubernetes.

## Instalasi & cluster lokal

Untuk belajar, pilih salah satu:

```bash
# kind (Kubernetes in Docker) — ringan, populer
kind create cluster --name belajar

# minikube
minikube start

# k3s (satu binary, cocok untuk VM)
curl -sfL https://get.k3s.io | sh -
```

Cek koneksi:

```bash
kubectl cluster-info
kubectl get nodes
kubectl version
```

## Anatomi perintah

```
kubectl <verb> <resource> [nama] [flags]
```

Contoh:

```bash
kubectl get pods
kubectl get pod web-1 -n default
kubectl describe pod web-1
kubectl logs web-1
kubectl delete pod web-1
```

## Shortcut resource & alias

| Resource | Alias |
|---|---|
| pods | `po` |
| deployments | `deploy` |
| services | `svc` |
| namespaces | `ns` |
| configmaps | `cm` |
| persistentvolumeclaims | `pvc` |
| nodes | `no` |

## Perintah yang paling sering dipakai

### Melihat & memfilter

```bash
kubectl get pods                       # namespace aktif
kubectl get pods -A                    # semua namespace (--all-namespaces)
kubectl get pods -n kube-system
kubectl get pods -o wide               # tambah IP & node
kubectl get pods --show-labels
kubectl get pods -l app=web            # filter label
kubectl get deploy,svc,pod             # beberapa resource sekaligus
kubectl get all                        # semua resource umum di namespace
```

Format output lain:

```bash
kubectl get pod web-1 -o yaml          # manifest lengkap + status
kubectl get pod web-1 -o json
kubectl get pods -o custom-columns='NAME:.metadata.name,STATUS:.status.phase'
```

### Membuat & mengubah

```bash
kubectl apply -f manifest.yaml         # deklaratif (disarankan)
kubectl apply -f manifests/            # seluruh folder
kubectl apply -f -                     # dari stdin
kubectl delete -f manifest.yaml
kubectl delete pod web-1
kubectl edit deploy/web                    # edit langsung di cluster (hati-hati)
```

### Debug

```bash
kubectl describe pod web-1             # event di bagian bawah — sangat penting
kubectl logs web-1                     # log container utama
kubectl logs web-1 -c sidecar          # pilih container
kubectl logs deploy/web -f --tail=100  # follow + tail
kubectl logs web-1 --previous          # log container yang crash
kubectl exec -it web-1 -- sh           # masuk ke container
kubectl port-forward pod/web-1 8080:80 # akses lokal
kubectl port-forward svc/web 8080:80
kubectl cp web-1:/etc/hosts ./hosts    # salin file
kubectl events --for pod/web-1         # event terbaru
```

### Rollout & scale

```bash
kubectl scale deploy/web --replicas=5
kubectl rollout status deploy/web
kubectl rollout history deploy/web
kubectl rollout undo deploy/web
kubectl rollout restart deploy/web
```

### Context & namespace

```bash
kubectl config get-contexts
kubectl config use-context kind-belajar
kubectl create namespace belajar
kubectl config set-context --current --namespace=belajar
```

## Dry-run & validasi

```bash
kubectl apply -f manifest.yaml --dry-run=server   # validasi ke API server
kubectl diff -f manifest.yaml                     # lihat perubahan sebelum apply
kubectl explain deploy.spec.template.spec         # dokumentasi field
kubectl explain pod.spec.containers.ports --recursive
```

`kubectl diff` sangat berguna sebelum `apply` di lingkungan nyata.

## menerapkan banyak manifest

```bash
kubectl apply -f manifests/
kubectl apply -R -f manifests/        # rekursif
```

Untuk lingkungan berbeda (dev/staging/prod), gunakan **Kustomize** (bawaan kubectl) atau Helm — dibahas di modul 11.

## Tips produktif

- Alias: `alias k=kubectl`
- Autocomplete: `source <(kubectl completion bash)`
- Gunakan `-o wide` saat butuh node/IP.
- Selalu cek `kubectl describe` jika pod tidak jalan — event di sana menjelaskan penyebabnya.

## Rangkuman

- `get`, `describe`, `logs`, `exec`, `apply`, `delete` adalah inti.
- `apply` deklaratif lebih baik daripada perintah imperatif.
- Biasakan lihat event di `describe` saat debugging.

Lanjut ke [03 — Pod & Workload](03-pod-dan-workload.md).
