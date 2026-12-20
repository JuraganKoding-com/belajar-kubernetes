# 05 — Ingress

Ingress adalah aturan **L7 (HTTP/HTTPS)** untuk merutekan trafik dari luar ke Service di dalam cluster berdasarkan host dan path.

```
Internet → (LoadBalancer) → Ingress Controller → Service → Pod
```

> Ingress **tidak berfungsi tanpa Ingress Controller**. Manifest Ingress hanya aturan; controller (mis. ingress-nginx, Traefik, HAProxy) yang mengeksekusi.

## Memasang ingress-nginx (kind)

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

Untuk kind, cluster perlu `extraPortMappings` (port 80/443) dan node label `ingress-ready=true`. Lihat dokumentasi kind untuk contoh config.

Alternatif lebih mudah: **k3d** (`k3d cluster create --port 8080:80@loadbalancer`) atau **minikube** (`minikube addons enable ingress`).

## Contoh Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: web.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

```bash
kubectl apply -f manifests/04-ingress-nginx.yaml
kubectl get ingress
kubectl describe ingress web
```

Akses lokal (kind/minikube) dengan menambah `/etc/hosts`:

```
127.0.0.1 web.local
```

## Path & host routing

- **Host-based**: `api.local` → service `api`, `web.local` → service `web`.
- **Path-based**: `web.local/app` → service `app`, `web.local/api` → service `api`.

`pathType`: `Prefix` (prefix path) atau `Exact` (persis).

## TLS/HTTPS

1. Buat Secret berisi sertifikat & key:

```bash
kubectl create secret tls web-tls --cert=tls.crt --key=tls.key
```

2. Referensikan di Ingress:

```yaml
spec:
  tls:
    - hosts:
        - web.local
      secretName: web-tls
```

Di produksi, otomatiskan dengan **cert-manager** (Let's Encrypt). Tambahkan annotation `cert-manager.io/cluster-issuer`.

## Ingress vs LoadBalancer Service

| | Ingress | Service LoadBalancer |
|---|---|---|
| Layer | HTTP/L7 (host/path) | TCP/L4 |
| Butuh controller | Ya | Tidak (cloud) |
| TLS termination | Ya | Tergantung |
| Biaya | 1 LB untuk banyak service | 1 LB per service |

Untuk banyak service HTTP, Ingress (atau Gateway API) lebih hemat.

## Gateway API (pengganti masa depan)

Gateway API adalah standar lebih baru (`GatewayClass`, `Gateway`, `HTTPRoute`) yang lebih ekspresif daripada Ingress. Ingress masih sangat umum dan penting dipahami dulu.

## Rangkuman

- Ingress = routing HTTP ke Service; wajib ada Ingress Controller.
- Atur host/path, backend ke `service:port`.
- TLS lewat Secret + cert-manager.

Lanjut ke [06 — ConfigMap & Secret](06-konfigurasi-configmap-secret.md).
