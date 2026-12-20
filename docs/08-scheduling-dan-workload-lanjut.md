# 08 — Scheduling & Workload Lanjut

Scheduler memilih node untuk pod baru. Kamu bisa memengaruhi keputusan itu.

## Requests & limits

```yaml
resources:
  requests:          # dijamin untuk pod — dasar penjadwalan
    cpu: 100m
    memory: 128Mi
  limits:            # batas maksimum
    cpu: 500m
    memory: 256Mi
```

- **requests**: scheduler hanya menaruh pod di node yang punya sisa resource cukup.
- **limits**: CPU melebihi limit → di-throttle; memory melebihi limit → OOMKilled.

Satuan: `100m` = 0,1 CPU; `128Mi` = 128 mebibyte; `1Gi` = 1024 Mi.

Selalu set requests. Tanpa requests, pod bisa membuat node kehabisan resource dan scheduling jadi tidak akurat.

## Label & selector

Label adalah pasangan key-value untuk mengelompokkan objek.

```bash
kubectl label pod web-1 env=prod
kubectl get pods -l env=prod,tier=frontend
```

Selector dipakai oleh Deployment, Service, NetworkPolicy, dll.

## Node selector

Cara paling sederhana menempatkan pod di node tertentu:

```yaml
spec:
  nodeSelector:
    disktype: ssd
```

```bash
kubectl label node worker-1 disktype=ssd
```

## Affinity

**Node affinity** — mirip nodeSelector tapi lebih ekspresif:

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/arch
              operator: In
              values: ["amd64"]
```

**Pod affinity / anti-affinity** — atur kedekatan antar-pod:

```yaml
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels: { app: web }
          topologyKey: kubernetes.io/hostname
```

Contoh di atas: usahakan replika `web` tersebar di node berbeda (hindari single point of failure).

## Taints & tolerations

- **Taint** dipasang pada **node**: "jangan taruh pod sembarangan di sini".
- **Toleration** dipasang pada **pod**: "saya boleh di node bertaint itu".

```bash
# beri taint pada node
kubectl taint nodes worker-1 dedicated=gpu:NoSchedule
```

```yaml
spec:
  tolerations:
    - key: dedicated
      operator: Equal
      value: gpu
      effect: NoSchedule
```

Effect: `NoSchedule` (tolak pod baru), `PreferNoSchedule` (usaha hindari), `NoExecute` (usir pod yang tidak toleran).

Control plane node umumnya punya taint `node-role.kubernetes.io/control-plane:NoSchedule`.

## Disruption budget & HA

- Jalankan beberapa replika di node berbeda (podAntiAffinity / topologySpreadConstraints).
- Gunakan **PodDisruptionBudget** agar operasi sukarela (drain) tidak mematikan semua replika:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels: { app: web }
```

## HorizontalPodAutoscaler (HPA)

HPA menambah/mengurangi replika berdasarkan metrik (CPU/memori/custom). Butuh **metrics-server**.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

```bash
kubectl autoscale deploy web --min=2 --max=10 --cpu-percent=70
kubectl get hpa
```

Pastikan pod punya `requests` — HPA CPU memakai persentase terhadap requests.

## Strategic merge & patch (singkat)

- `kubectl apply` — deklaratif, memakai strategic merge patch.
- `kubectl patch` — perubahan kecil langsung.
- `kubectl edit` — edit interaktif (hindari di produksi; perubahan tidak tercatat di Git).

## Rangkuman

- requests/limits menentukan penjadwalan & keamanan resource.
- nodeSelector, affinity, taint/toleration mengatur penempatan.
- PDB menjaga ketersediaan; HPA menyesuaikan jumlah replika.

Lanjut ke [09 — Keamanan](09-keamanan-rbac-networkpolicy.md).
