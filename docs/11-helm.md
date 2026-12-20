# 11 — Helm (dan sekilas Kustomize)

Mengelola puluhan YAML manual untuk banyak lingkungan itu merepotkan. **Helm** adalah package manager untuk Kubernetes; **Kustomize** adalah cara bawaan `kubectl` untuk overlay konfigurasi.

## Kustomize (bawaan kubectl)

Struktur:

```
k8s/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/
    │   ├── kustomization.yaml
    │   └── patch-replicas.yaml
    └── prod/
        ├── kustomization.yaml
        └── patch-replicas.yaml
```

`base/kustomization.yaml`:

```yaml
resources:
  - deployment.yaml
  - service.yaml
```

`overlays/prod/kustomization.yaml`:

```yaml
resources:
  - ../../base
namePrefix: prod-
replicas:
  - name: web
    count: 5
```

Jalankan:

```bash
kubectl apply -k overlays/prod
kubectl kustomize overlays/prod       # lihat hasil render
```

Kustomize cocok untuk kustomisasi manifest milik sendiri; tidak butuh templating bahasa.

## Helm

Helm mengemas aplikasi sebagai **Chart** (template + nilai default). Cocok untuk membagikan aplikasi & mengelola dependency.

```bash
# tambah repository
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# cari & install
helm search repo nginx
helm install my-nginx bitnami/nginx

# lihat & ubah nilai
helm get values my-nginx
helm upgrade my-nginx bitnami/nginx --set replicaCount=3

# list, history, rollback
helm list -A
helm history my-nginx
helm rollback my-nginx 1

# hapus
helm uninstall my-nginx
```

## Struktur chart sederhana

```
mychart/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    └── _helpers.tpl
```

`Chart.yaml`:

```yaml
apiVersion: v2
name: mychart
version: 0.1.0
appVersion: "1.0"
```

`values.yaml`:

```yaml
replicaCount: 2
image:
  repository: nginx
  tag: "1.27"
```

`templates/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-web
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}-web
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}-web
    spec:
      containers:
        - name: web
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: 80
```

```bash
helm create mychart                  # scaffold chart baru
helm lint mychart
helm template mychart --debug         # render tanpa install
helm install demo mychart             # instal
helm upgrade demo mychart -f prod-values.yaml
```

## Helm vs Kustomize

| | Helm | Kustomize |
|---|---|---|
| Templating | Go templates | Overlay/patch |
| Dependency & packaging | Ya | Tidak |
| Ekosistem chart pihak ketiga | Besar | Terbatas |
| Kompleksitas | Sedang | Rendah |
| Integrasi kubectl | Plugin | Bawaan (`-k`) |

Keduanya bisa dipakai bersamaan: Helm untuk aplikasi pihak ketiga, Kustomize untuk manifest internal.

## Praktik baik

- Simpan `values.yaml` di Git; jangan `--set` rahasia.
- Pin versi chart (`--version`).
- Render dulu dengan `helm template` / `helm diff` sebelum apply ke produksi.
- Untuk GitOps: Argo CD / Flux mendukung keduanya.

## Rangkuman

- Kustomize = overlay konfigurasi bawaan kubectl.
- Helm = package manager dengan chart & templating.
- Pakai Helm untuk pihak ketiga, Kustomize untuk manifest internal (atau gabungkan).

Lanjut ke [12 — Observability](12-observability-logging.md).
