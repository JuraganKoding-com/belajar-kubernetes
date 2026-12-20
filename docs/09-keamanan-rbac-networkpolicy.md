# 09 — Keamanan: RBAC & NetworkPolicy

Keamanan Kubernetes bertingkat: siapa boleh melakukan apa (RBAC), apa yang boleh diakses pod (ServiceAccount), dan trafik apa yang diizinkan (NetworkPolicy).

## RBAC: Role-Based Access Control

Tiga konsep:
- **Subject**: siapa — User, Group, atau ServiceAccount.
- **Role** / **ClusterRole**: daftar izin (rules) atas resource.
- **RoleBinding** / **ClusterRoleBinding**: mengikat role ke subject.

| | Namespaced | Cluster-wide |
|---|---|---|
| Izin | `Role` | `ClusterRole` |
| Pengikatan | `RoleBinding` | `ClusterRoleBinding` |

### Contoh Role + RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: belajar
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader-binding
  namespace: belajar
subjects:
  - kind: ServiceAccount
    name: app-sa
    namespace: belajar
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f manifests/09-rbac.yaml
kubectl auth can-i list pods --as=system:serviceaccount:belajar:app-sa -n belajar
```

### ServiceAccount untuk pod

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-sa
  namespace: belajar
---
# di Deployment:
spec:
  template:
    spec:
      serviceAccountName: app-sa
```

Praktik baik:
- Satu ServiceAccount per aplikasi, jangan pakai `default`.
- Beri izin paling kecil (least privilege) — hanya verb/resource yang perlu.
- `automountServiceAccountToken: false` jika pod tidak perlu memanggil API K8s.
- Hindari `cluster-admin` untuk aplikasi.

## NetworkPolicy

Default-nya semua pod bisa saling bicara. NetworkPolicy membatasi berdasarkan **label pod**, namespace, dan port.

> Butuh CNI yang mendukung NetworkPolicy (Calico, Cilium). Flannel biasa tidak.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-allow-frontend
  namespace: belajar
spec:
  podSelector:
    matchLabels: { app: web }
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - podSelector:
            matchLabels: { app: frontend }
      ports:
        - protocol: TCP
          port: 80
```

Arti: hanya pod berlabel `app=frontend` (di namespace yang sama) yang boleh mengakses `app=web` pada port 80.

Penting:
- Begitu ada NetworkPolicy `Ingress` yang memilih pod, semua trafik lain **ditolak** (default deny parsial).
- Untuk default deny total, buat policy dengan `podSelector: {}` dan `policyTypes: [Ingress, Egress]`.
- Jangan lupa aturan untuk DNS (egress port 53) jika membatasi egress.

## Pod Security

- Jangan jalankan container sebagai root: `securityContext.runAsNonRoot: true`.
- Set `readOnlyRootFilesystem: true` bila memungkinkan.
- Batasi capabilities (`drop: ["ALL"]`).
- Gunakan namespace dengan label Pod Security Standards (`restricted`/`baseline`).
- Jangan gunakan image `:latest` di produksi; pin versi & scan kerentanan.

## Secret & RBAC

Batasi siapa yang boleh `get/list` Secret. Enkripsi etcd at-rest. Untuk produksi, gunakan external secret manager.

## Rangkuman

- RBAC = Role/ClusterRole + Binding ke subject; ServiceAccount untuk pod.
- NetworkPolicy membatasi trafik; butuh CNI pendukung.
- Least privilege + pod security context adalah standar produksi.

Lanjut ke [10 — Probes & Resource](10-probes-resources-health.md).
