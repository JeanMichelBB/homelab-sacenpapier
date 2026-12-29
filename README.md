# homelab-dashboard

Status API for my homelab infrastructure, served at `homelabapi.sacenpapier.org`.

[sacenpapier.org](https://sacenpapier.org) reads `/api/nodes` and `/api/k3s` from its server side. This repo has no web UI of its own.

---

## Architecture

```
sacenpapier.org (server side)
  └── homelabapi.sacenpapier.org   (FastAPI — k3s deployment, Traefik ingress)
        ├── Redis                  cache (nodes 15s, k3s 60s)
        ├── Glances                tspi, elitedesk, Windows
        ├── Prometheus             OCI node metrics
        ├── TrueNAS API
        └── k3s API
```

Credentials live in k8s Secrets. Redis is ClusterIP-only.

---

## API endpoints

| Endpoint | Returns |
|---|---|
| `GET /api/nodes` | Name, role, online state, CPU, RAM and uptime per machine |
| `GET /api/k3s` | k3s node readiness and pods |
| `GET /api/health` | Liveness check |
| `GET /metrics` | Prometheus metrics |

---

## Local development

```bash
cp .env.example .env   # fill in the URLs and tokens
docker compose up --build
# → http://localhost:8000/api/health
```

---

## Deployment

A push to `main` that changes `backend/` makes GitHub Actions build and push `jeanmichelbb/homelab-be`. ArgoCD Image Updater writes the new tag to `k3s/kustomization.yaml`, and ArgoCD deploys it.

Required GitHub secrets: `DOCKER_USERNAME`, `DOCKER_PASSWORD`.

---

## Homelab nodes

| Node | Role | Tailscale IP |
|---|---|---|
| tselitedesk | Main server — media stack, k3s control plane, gpu-proxy | 100.109.234.126 |
| tspi | Monitoring — Prometheus, Grafana, Alertmanager | 100.76.60.40 |
| tswindows11 | Gaming PC — Ollama GPU inference (RTX 5070) | 100.71.171.120 |
| tstruenas | NAS — TrueNAS Scale, ZFS mirror (4TB) | 100.74.128.46 |
| oci-node-1 | k3s worker (OCI free tier) | 100.104.232.105 |
| oci-node-2 | k3s worker (OCI free tier) | 100.67.187.71 |

All nodes communicate over Tailscale mesh. No direct internet exposure except through Gluetun (ProtonVPN WireGuard) on tselitedesk.
