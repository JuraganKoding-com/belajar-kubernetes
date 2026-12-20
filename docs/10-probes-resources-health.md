# 10 — Probes, Health Check & Resource

## Tiga jenis probe

| Probe | Pertanyaan | Jika gagal |
|---|---|---|
| **livenessProbe** | Apakah container masih hidup? | Container di-restart |
| **readinessProbe** | Apakah siap menerima trafik? | Pod dikeluarkan dari Service endpoints |
| **startupProbe** | Apakah aplikasi sudah selesai start? | Container di-restart |

Gunakan:
- `readiness` agar trafik tidak dikirim ke pod yang belum siap.
- `liveness` untuk memulihkan proses yang macet.
- `startup` untuk aplikasi yang butuh waktu lama start (mencegah liveness membunuhnya lebih awal).

## Mekanisme probe

- `httpGet`: cek endpoint HTTP (status 200–399 = sehat).
- `tcpSocket`: cek port terbuka.
- `exec`: jalankan perintah di container.
- `grpc`: cek health check gRPC.

```yaml
containers:
  - name: web
    image: nginx:1.27
    ports:
      - containerPort: 80
    readinessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 3
      periodSeconds: 5
      failureThreshold: 3
    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 10
      periodSeconds: 10
      timeoutSeconds: 2
    startupProbe:
      tcpSocket:
        port: 80
      failureThreshold: 30
      periodSeconds: 2
```

Parameter umum: `initialDelaySeconds`, `periodSeconds`, `timeoutSeconds`, `failureThreshold`, `successThreshold`.

## Kesalahan umum probe

- Liveness terlalu agresif → pod restart loop saat startup lambat. Pakai `startupProbe`.
- Liveness mengecek dependency eksternal (DB) → jika DB lambat, pod ikut restart. Liveness cukup cek proses sendiri.
- Sama persis antara readiness dan liveness tanpa alasan jelas.

## Resource requests & limits

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 256Mi
```

- CPU limit → throttling. CPU requests → bobot penjadwalan.
- Memory limit → OOMKilled jika lewat. Memory request penting agar tidak kelebihan komit.
- Gunakan **ResourceQuota** (total per namespace) dan **LimitRange** (default/limit per pod) untuk tata kelola.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: belajar-quota
  namespace: belajar
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 2Gi
    limits.memory: 4Gi
    pods: "20"
```

## Quality of Service (QoS)

| QoS | Kapan | Perilaku saat node tertekan |
|---|---|---|
| **Guaranteed** | Semua container set requests = limits | Di-evict paling akhir |
| **Burstable** | Ada requests, tidak semua sama dengan limits | Middle |
| **BestEffort** | Tanpa requests/limits | Di-evict pertama |

## Monitoring resource

```bash
kubectl top nodes          # butuh metrics-server
kubectl top pods -n belajar
kubectl describe node worker-1 | grep -A10 Allocated
```

## Praktik baik

- Selalu set requests; set limits yang realistis.
- Selalu punya readiness probe untuk service yang menerima trafik.
- Liveness probe fokus ke health internal aplikasi, bukan dependency.
- Ukur dulu (kubectl top / Prometheus) sebelum menentukan angka.

## Rangkuman

- readiness mengatur trafik masuk; liveness mengatur restart; startup untuk start lambat.
- requests memengaruhi scheduling; limits memengaruhi throttling/OOM.
- QoS memengaruhi eviction.

Lanjut ke [11 — Helm](11-helm.md).
