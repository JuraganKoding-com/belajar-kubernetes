# 12 — Observability & Logging

Tiga pilar observability: **metrics**, **logs**, **traces**. Di Kubernetes, ketiganya perlu disiapkan karena pod bersifat dinamis.

## Metrics

Standar de facto: **Prometheus** (scraping) + **Grafana** (visualisasi).

Komponen umum:
- **node-exporter** (DaemonSet) — metrik node.
- **kube-state-metrics** — status objek K8s (Deployment, Pod, dll).
- **metrics-server** — metrik CPU/memori untuk `kubectl top` & HPA.
- **Prometheus** — menyimpan time-series.
- **Grafana** — dashboard & alert.
- **Alertmanager** — routing notifikasi.

 instal cepat dengan Helm:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
```

Akses Grafana:

```bash
kubectl -n monitoring get secret monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 -d
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
```

Metrik penting: CPU/memori pod, restart count, latency, error rate, queue length.

### ServiceMonitor (Prometheus Operator)

Agar aplikasi ikut di-scrape, buat Service dengan port bernama dan ServiceMonitor (CRD dari prometheus-operator).

## Logging

Log container di Kubernetes bersifat **ephemeral** dan hilang saat pod dibuang. Solusi: kumpulkan ke penyimpanan terpusat.

Pola umum:
- **DaemonSet agent** (Fluent Bit / Vector / Promtail) membaca log container di tiap node → kirim ke Loki/Elasticsearch/cloud logging.
- Stack populer: **Loki + Promtail + Grafana** (ringan) atau **EFK/ELK** (Elasticsearch + Fluent Bit + Kibana).

```bash
kubectl logs deploy/web -f
kubectl logs -l app=web --tail=50 --prefix
kubectl logs pod/web-1 --since=1h
```

Praktik baik logging:
- Tulis log ke **stdout/stderr** dalam format terstruktur (JSON).
- Jangan menulis log ke file di dalam container (kecuali ada sidecar).
- Sertakan `trace_id`/`request_id` agar mudah dikorelasikan.

## Tracing (opsional)

OpenTelemetry + Jaeger/Tempo untuk melihat alur request antar-service. Berguna saat arsitektur sudah microservices.

## Health & alerting

- Siapkan probe (modul 10).
- Alert berdasarkan symptom (error rate, latency, saturation), bukan sekadar "pod down".
- Definisikan SLO (mis. 99,9% request sukses < 300 ms).

## Debug cepat tanpa stack monitoring

```bash
kubectl get pods -o wide
kubectl describe pod <nama>
kubectl logs <nama> --previous
kubectl top pods
kubectl events
```

## Rangkuman

- Prometheus + Grafana untuk metrics; kube-prometheus-stack adalah paket cepat.
- Log dikumpulkan via DaemonSet ke Loki/Elasticsearch karena log pod ephemeral.
- Alert berbasis gejala & SLO, bukan sekadar status pod.

Lanjut ke [13 — Troubleshooting](13-troubleshooting.md).
