# 04 — Service & Networking

Pod punya IP yang **berubah** setiap kali dibuat ulang. Service memberi alamat stabil dan load balancing ke sekumpulan pod.

## Service tipe-tipe

| Tipe | Fungsi | Contoh pemakaian |
|---|---|---|
| `ClusterIP` | Akses internal cluster (default) | Komunikasi antar-service |
| `NodePort` | Buka port di setiap node | Akses dari luar saat dev/on-prem |
| `LoadBalancer` | Minta load balancer dari cloud | Ekspos ke internet di cloud |
| `ExternalName` | Alias DNS ke nama eksternal | Integrasi layanan luar |
| *(headless)* `clusterIP: None` | DNS langsung ke masing-masing pod | StatefulSet |

## Service memilih pod lewat label

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app: web              # harus cocok dengan label pod
  ports:
    - port: 80            # port Service
      targetPort: 80      # port container
```

```bash
kubectl apply -f manifests/03-service-clusterip.yaml
kubectl get svc web
kubectl get endpoints web     # daftar IP pod yang dipilih
```

Jika `endpoints` kosong → selector tidak cocok dengan label pod. Itu penyebab umum "service tidak bisa diakses".

## DNS internal

CoreDNS memberi nama:

```
<service>.<namespace>.svc.cluster.local
```

Contoh: dari pod di namespace `belajar`, memanggil `web` atau `web.belajar.svc.cluster.local` langsung bekerja.

Uji dari pod sementara:

```bash
kubectl run curl --rm -it --image=curlimages/curl -- sh
# di dalam:
curl http://web
curl http://web.belajar.svc.cluster.local
```

## NodePort

```yaml
spec:
  type: NodePort
  selector: { app: web }
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080      # opsional, 30000–32767
```

Akses: `http://<IP-node>:30080`. Di kind: `kubectl port-forward svc/web 8080:80` atau atur `extraPortMappings`.

## LoadBalancer

Di cloud, ini membuat load balancer eksternal (biaya). Di cluster lokal tanpa controller cloud, status `<pending>`. Alternatif lokal: **MetalLB** atau **k3d/kind + ingress**.

## Headless Service

```yaml
spec:
  clusterIP: None
  selector: { app: db }
  ports:
    - port: 5432
```

DNS mengembalikan IP semua pod: `db-0.db.ns.svc.cluster.local`, dst.

## Port forward vs Service

- `port-forward` hanya untuk debugging dari mesin lokal (tidak untuk pengguna).
- `Service` adalah cara aplikasi saling bicara di dalam cluster.

## CNI & NetworkPolicy singkat

- CNI (Calico/Cilium/Flannel) menghubungkan pod antar-node.
- Secara default semua pod bisa saling akses.
- **NetworkPolicy** membatasi trafik berdasarkan label/port (dibahas di modul 09).

## Rangkuman

- Service = IP/DNS stabil + load balancing untuk pod berlabel.
- `ClusterIP` untuk internal, `NodePort`/`LoadBalancer` untuk eksternal, headless untuk identitas per-pod.
- Cek `kubectl get endpoints` jika service tidak menemukan pod.

Lanjut ke [05 — Ingress](05-ingress.md).
