# 14 — Checklist Produksi

Daftar hal yang perlu dipenuhi sebelum workload benar-benar dipakai di produksi.

## Workload

- [ ] Deployment (bukan Pod polos), minimal 2–3 replika tersebar di node berbeda (podAntiAffinity / topologySpreadConstraints).
- [ ] Image di-pin dengan versi/digest (bukan `:latest`), dibangun minimal & di-scan.
- [ ] Rolling update dikonfigurasi (`maxSurge`, `maxUnavailable`); strategi rollback jelas.
- [ ] `resources.requests` dan `limits` diisi berdasarkan pengukuran.
- [ ] `readinessProbe`, `livenessProbe`, dan `startupProbe` sesuai kebutuhan.
- [ ] `securityContext`: `runAsNonRoot`, `readOnlyRootFilesystem`, `drop: ALL`.
- [ ] PodDisruptionBudget untuk service kritis.

## Konfigurasi & secrets

- [ ] Konfigurasi lewat ConfigMap/Secret; tidak hardcode di image.
- [ ] Secret tidak disimpan mentah di Git (Sealed Secrets / SOPS / External Secrets).
- [ ] Enkripsi etcd at-rest aktif; akses Secret dibatasi RBAC.
- [ ] Satu ServiceAccount per aplikasi, least privilege, `automountServiceAccountToken: false` bila tak perlu.

## Networking

- [ ] Service + Ingress (atau Gateway) dengan TLS.
- [ ] NetworkPolicy default-deny + aturan spesifik.
- [ ] DNS/internal service diuji dari pod lain.
- [ ] Tidak mengekspos port internal ke publik.

## Storage

- [ ] StorageClass produksi (bukan default lokal); reclaimPolicy sesuai.
- [ ] Backup & restore data PVC teruji.
- [ ] Volume snapshot / DR plan tersedia.

## Observability

- [ ] Metrics: Prometheus scraping, dashboard Grafana, alert penting.
- [ ] Logging terpusat (Loki/ELK/cloud); format JSON + `request_id`.
- [ ] Alert berbasis symptom/SLO; jalur notifikasi diuji.
- [ ] `kubectl top` / metrics-server aktif (untuk HPA).

## Availability & scaling

- [ ] Multi-node cluster & zona (jika cloud).
- [ ] HPA dikonfigurasi untuk service yang fluktuatif.
- [ ] Uji drain node (simulasi kegagalan).
- [ ] Control plane HA & etcd ter-backup.

## Deployment & GitOps

- [ ] Semua manifest di Git; perubahan lewat review.
- [ ] Lingkungan terpisah (namespace/cluster) dengan konfigurasi masing-masing.
- [ ] Strategi deploy: Helm/Kustomize + Argo CD/Flux (opsional tapi disarankan).
- [ ] Prosedur rollback teruji.

## Keamanan cluster

- [ ] Versi Kubernetes didukung & dipatch rutin.
- [ ] RBAC least privilege; tidak ada user/pod dengan `cluster-admin` tanpa alasan.
- [ ] Admission control / Pod Security Standards.
- [ ] Audit log aktif; image dari registry tepercaya.
- [ ] NetworkPolicy antar-namespace sesuai kebutuhan.

## Siap operasi

- [ ] Runbook untuk insiden umum (pod crash, node down, DB penuh).
- [ ] Estimasi biaya & kapasitas.
- [ ] On-call & escalation path jelas.

---

Checklist ini bukan semua-atau-tidak-semuanya — utamakan yang sesuai risiko dan skala layanan.
