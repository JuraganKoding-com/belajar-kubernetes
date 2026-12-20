# 03 — Pod & Workload

## Pod: unit terkecil

Pod membungkus satu atau lebih container yang:
- berbagi **network namespace** (satu IP, saling akses lewat `localhost`),
- bisa berbagi **volume**,
- selalu dijadwalkan bersama di node yang sama.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels:
    app: web
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

```bash
kubectl apply -f manifests/01-pod-nginx.yaml
kubectl get pod web
```

## Mengapa hampir selalu pakai Deployment, bukan Pod polos?

Pod polos tidak punya self-healing atau replikasi. Kalau mati, hilang. Di produksi, pod dikelola oleh **workload controller**.

### Deployment
Workload stateless paling umum. Mengelola **ReplicaSet**, yang mengelola **Pod**.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Fitur: scaling, rolling update, rollback, self-healing.

```bash
kubectl apply -f manifests/02-deployment-nginx.yaml
kubectl scale deploy/web --replicas=5
kubectl set image deploy/web nginx=nginx:1.28
kubectl rollout status deploy/web
kubectl rollout undo deploy/web
```

**Strategi update:**
- `RollingUpdate` (default): ganti bertahap, atur `maxSurge` & `maxUnavailable`.
- `Recreate`: matikan semua dulu baru buat baru (downtime singkat).

### StatefulSet
Untuk aplikasi yang butuh **identitas stabil** dan storage per-pod: database, queue, ZooKeeper.

- Nama pod berurutan: `db-0`, `db-1`, `db-2`.
- Masing-masing punya PVC sendiri (`volumeClaimTemplates`).
- Biasanya dipasangkan dengan **headless Service**.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db-headless
  replicas: 3
  selector:
    matchLabels: { app: db }
  template:
    metadata:
      labels: { app: db }
    spec:
      containers:
        - name: db
          image: postgres:16
          env:
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef: { name: db-secret, key: password }
  volumeClaimTemplates: ... # lihat modul storage
```

### DaemonSet
Menjalankan satu pod di **setiap** node (atau subset node). Cocok untuk agen: log collector (Fluent Bit), monitoring (node-exporter), CNI, kube-proxy.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
spec:
  selector:
    matchLabels: { app: node-agent }
  template:
    metadata:
      labels: { app: node-agent }
    spec:
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule
      containers:
        - name: agent
          image: busybox:1.36
          command: ["sh", "-c", "while true; do echo agent; sleep 60; done"]
```

### Job
Menjalankan tugas sekali sampai selesai (migrasi DB, batch processing).

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: migrate
spec:
  backoffLimit: 3
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: busybox:1.36
          command: ["sh", "-c", "echo migrasi selesai"]
```

### CronJob
Job terjadwal (backup, laporan, cleanup).

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup
spec:
  schedule: "0 2 * * *"        # jam 02:00 tiap hari
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: backup
              image: busybox:1.36
              command: ["sh", "-c", "date; echo backup"]
```

## Memilih workload

| Kebutuhan | Pilih |
|---|---|
| Web/API stateless | Deployment |
| Database / butuh identitas & storage stabil | StatefulSet |
| Agen per node | DaemonSet |
| Tugas sekali jalan | Job |
| Tugas terjadwal | CronJob |
| Eksperimen satu pod | Pod |

## Multi-container dalam satu pod (sidecar)

Pola umum:
- **sidecar**: menambah kemampuan (proxy, log shipper).
- **initContainer**: jalan sekali sebelum container utama (mis. tunggu DB siap, migrasi).
- **ambassador / adapter**: jembatan jaringan/format.

```yaml
spec:
  initContainers:
    - name: init
      image: busybox:1.36
      command: ["sh", "-c", "echo preparing"]
  containers:
    - name: app
      image: nginx:1.27
    - name: log-agent
      image: busybox:1.36
      command: ["sh", "-c", "tail -f /var/log/nginx/access.log"]
      volumeMounts:
        - name: logs
          mountPath: /var/log/nginx
  volumes:
    - name: logs
      emptyDir: {}
```

## Namespace & organisasi

```bash
kubectl create ns belajar
kubectl get all -n belajar
```

Gunakan namespace untuk memisahkan tim/lingkungan (`dev`, `staging`, `prod`), dan kuota resource.

## Rangkuman

- Pod = unit dasar; tapi Deployment yang dipakai sehari-hari.
- Kenali 5 workload: Deployment, StatefulSet, DaemonSet, Job, CronJob.
- Sidecar & initContainer memperluas kemampuan pod.

Lanjut ke [04 — Service & Networking](04-service-dan-networking.md).
