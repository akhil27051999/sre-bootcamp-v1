# Student API: a GitOps-delivered Flask service on Kubernetes

A small REST API (Flask + PostgreSQL) used as the workload for a hands-on platform project. The project covers containerization, CI, GitOps delivery with ArgoCD, secrets from Vault, and metrics/logs/alerts. It runs on a **local 3-node Minikube cluster**.

> **Status:** working locally; being hardened phase by phase. See [docs/ROADMAP.md](docs/ROADMAP.md).
> AWS infrastructure exists as Terraform code but has **not been applied**. EKS is a roadmap item, not the current platform.

---

## What runs today

| Area | Implementation | Source |
|---|---|---|
| Application | Flask 3, SQLAlchemy, Alembic migrations, Gunicorn; CRUD on `/students`, `/health`, `/metrics` | [`app/`](app/) |
| Container | Two-stage Dockerfile on `python:3.10-alpine` | [`app/Dockerfile`](app/Dockerfile) |
| Local stack | Docker Compose: app + Postgres 15 + nginx reverse proxy | [`docker-compose.yaml`](docker-compose.yaml) |
| CI | GitHub Actions on a self-hosted runner: unit tests → image build → push to Docker Hub tagged with the short commit SHA → image tag written into Helm values on `main` | [`.github/workflows/ci-pipeline.yaml`](.github/workflows/ci-pipeline.yaml) |
| Cluster | Minikube, 3 nodes labelled `application`, `database`, `dependent_services`; workloads placed with `nodeSelector` | — |
| Packaging | Helm charts for the app, Postgres and Vault, plus values files for upstream charts | [`helm/`](helm/) |
| Delivery | ArgoCD app-of-apps (`root` app syncs everything in `argocd/`), automated sync with prune + self-heal | [`argocd/`](argocd/) |
| Secrets | HashiCorp Vault (KV) → External Secrets Operator → Kubernetes Secrets | [`helm/vault/`](helm/vault/), [`helm/external-secrets/`](helm/external-secrets/) |
| Observability | Prometheus + Alertmanager, Grafana, Loki + Promtail, postgres-exporter, blackbox-exporter; 10 alert rules → Slack | [`helm/prometheus/values.yaml`](helm/prometheus/values.yaml) |
| Infrastructure as code | Terraform for an AWS VPC, subnets, NAT, security groups, EC2 and ALB. **Not applied.** Ansible playbooks for host setup | [`terraform/`](terraform/), [`ansible/`](ansible/) |

## Architecture

```
 git push (app/**)                                     ┌──────────── Minikube (3 nodes) ─────────────┐
       │                                               │                                             │
       ▼                                               │  application node   flask-api ×3 (NodePort) │
 GitHub Actions (self-hosted)                          │  database node      postgres                │
   test → build → push image ──► Docker Hub ──pull──►  │  dependent node     vault, ESO, prometheus, │
   commit new tag to helm/application/values.yaml      │                     grafana, loki, exporters│
       │                                               └───────────▲─────────────────────┬───────────┘
       ▼                                                           │                     │
 main branch ──── watched by ──► ArgoCD (app-of-apps) ─── sync ────┘                     ▼
                                                                                 Alertmanager → Slack
```

Request path: client → NodePort Service → Flask pod (Gunicorn) → Postgres Service → Postgres pod.
Secrets path: Vault KV → ESO `ClusterSecretStore` / `ExternalSecret` → Kubernetes Secret → pod env.

## Quick start

> These commands are being re-verified during a from-scratch rebuild. Use [docs/operations.md](docs/operations.md) once it exists.

**Prerequisites:** Docker, Python 3.10+, kubectl, Helm, Minikube.

**Local stack (Compose)**
```bash
# create .env with POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB, POSTGRES_HOST=postgres (see app/config.py)
export ENV_FILE=.env
docker compose up -d --build
docker exec flask-app-container flask db upgrade --directory app/migrations
curl http://localhost/health
```

**Cluster**
```bash
minikube start --nodes=3 --driver=docker --cpus=2 --memory=2048
kubectl label node minikube     type=application        --overwrite
kubectl label node minikube-m02 type=database           --overwrite
kubectl label node minikube-m03 type=dependent_services --overwrite

helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd -n argocd --create-namespace
kubectl apply -f argocd/root-app.yaml
# Then initialise and unseal Vault and create the Vault token secret for ESO (manual; procedure to be written in docs/operations.md)
```

## Known limitations

These are tracked in [docs/ROADMAP.md](docs/ROADMAP.md). They're listed here so nobody mistakes this for a production system.

- **Container:** runs as root; test dependencies (`pytest`, `pytest-flask`) ship in the runtime image; `COPY .` copies the whole build context.
- **Health checks:** a single `/health` endpoint; no separate liveness/readiness checks, and the Helm chart sets **no probes, resource requests/limits or securityContext**.
- **CI:** unit tests run on SQLite, not Postgres; no lint, image scan, SBOM or signing; the runner is self-hosted; the tag bump is pushed straight to `main` with a PAT instead of a reviewed PR.
- **Database:** Postgres runs as a single-replica Deployment with a PVC; no backups or tested restore.
- **Secrets:** Vault needs a manual unseal after every restart, and ESO authenticates with a static Vault token.
- **Networking:** NodePort Service; no Ingress, TLS or NetworkPolicy.
- **Reliability:** no SLOs, no chaos testing, no postmortems yet.
- **Config drift:** ArgoCD `repoURL`s and some docs still reference the repository's old name (`Flask-REST-API`); the Makefile names Compose services (`flask-app-1`, `flask-app-2`) that the current `docker-compose.yaml` doesn't define.

## Repository layout

```
app/            Flask application, Dockerfile, migrations
tests/          pytest unit tests, Locust load test
nginx/          nginx reverse-proxy config (Compose)
helm/           Helm charts and values for every component
argocd/         ArgoCD Applications (root-app.yaml = app-of-apps)
k8s/            Raw manifests from before the Helm migration (reference only)
terraform/      AWS network + compute (not applied)
ansible/        Host bootstrap playbooks
vagrant/        Local VM definition
postman/        API collection
docs/           Roadmap, docs structure, templates, ADRs, runbooks, postmortems, evidence
```

## Evidence

Command output and screenshots captured from the running stack, listed in [docs/evidence/](docs/evidence/README.md). These are being re-captured during the from-scratch rebuild.

## Documentation

- [docs/ROADMAP.md](docs/ROADMAP.md): planned work, each phase with a required proof
- [docs/STRUCTURE.md](docs/STRUCTURE.md): how the docs are organised
- [docs/adr/](docs/adr/): architecture decisions
- [docs/runbooks/](docs/runbooks/): one page per alert

## Author

Akhil Thyadi. No license file yet; all rights reserved until one is added.
