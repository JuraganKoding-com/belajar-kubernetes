# 06 — Konfigurasi: ConfigMap & Secret

Jangan menanam konfigurasi di dalam image. Pisahkan konfigurasi agar image yang sama bisa dipakai di dev/staging/prod.

## ConfigMap (data non-rahasia)

Dari file/CLI:

```bash
kubectl create configmap app-config --from-literal=APP_ENV=production --from-literal=LOG_LEVEL=info
kubectl create configmap nginx-conf --from-file=nginx.conf
```

Dari manifest:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: production
  LOG_LEVEL: info
```

### Memakai ConfigMap

**1. Sebagai env var:**

```yaml
spec:
  containers:
    - name: app
      image: myapp:1.0
      envFrom:
        - configMapRef:
            name: app-config        # semua key jadi env
      # atau satu per satu:
      env:
        - name: APP_ENV
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_ENV
```

**2. Sebagai file di volume:**

```yaml
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      volumeMounts:
        - name: config
          mountPath: /etc/nginx/conf.d
  volumes:
    - name: config
      configMap:
        name: nginx-conf
```

Perubahan ConfigMap yang di-mount sebagai volume akan ter-update (dengan jeda); env var **tidak** berubah tanpa restart pod.

## Secret

Secret menyimpan data sensitif (password, token, sertifikat). Nilai di `data` harus **base64**; `stringData` menerima teks biasa.

```bash
# dari CLI
kubectl create secret generic db-secret \
  --from-literal=password='rahasia123' \
  --from-literal=username=admin
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  username: admin
  password: rahasia123
```

Memakai di pod:

```yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: password
```

> **Penting:** Secret Kubernetes hanya di-encode base64, **bukan dienkripsi secara default** di etcd. Aktifkan *encryption at rest*, batasi akses RBAC, dan pertimbangkan Secret manager eksternal (Sealed Secrets, External Secrets, Vault) untuk produksi.

## Tipe Secret umum

| Tipe | Kegunaan |
|---|---|
| `Opaque` | Data bebas |
| `kubernetes.io/tls` | Sertifikat TLS |
| `kubernetes.io/dockerconfigjson` | Registry credential |
| `service-account-token` | Token ServiceAccount |

## Praktik baik

- ConfigMap/Secret per lingkungan, jangan berbagi antar-env.
- Nama ber-versi (`app-config-v3`) memudahkan rollback & memicu rollout.
- Jangan pernah commit Secret berisi nilai asli ke Git. Pakai Sealed Secrets / SOPS / External Secrets.
- Gunakan `immutable: true` untuk ConfigMap/Secret yang jarang berubah.

## Rangkuman

- ConfigMap = konfigurasi non-rahasia; Secret = data sensitif (base64, bukan enkripsi).
- Bisa dipakai sebagai env atau volume.
- Di produksi lindungi Secret dengan RBAC + enkripsi/secret manager.

Lanjut ke [07 — Storage](07-storage-volume.md).
