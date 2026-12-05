# Roadmap: from "tools installed" to "operated in production"

**Goal:** finish this project to the level expected of a DevOps/SRE engineer with about 4 years of experience, then prepare for interviews using it.

**What "done" means:** every phase ends with a **proof**: real command output, a graph, a screenshot or a written document, committed to the repo. A phase isn't done until its proof is in place.

**Rule:** you type every line. Each phase lists what to read. If you can't explain a line, it doesn't ship.

Status key: ⬜ not started · 🟨 in progress · ✅ done (proof linked)

---

## Phase 0: Honesty pass (30 min)
- ⬜ Make the title and README claims match reality. The cluster is Minikube and the Terraform is "written, not applied". Drop the word "production-grade" until phase 9 is done.
- ⬜ Add a "Status" section to the README that links to this roadmap.

**Proof:** README diff.
**Interview Q:** "Is this running in AWS?" Answer it truthfully in one sentence.

---

## Phase 1: Container hardening (wk 1)
- ⬜ Record the **current** image size and Trivy findings first (this is the baseline).
- ⬜ Non-root `USER` with a fixed UID/GID; set ownership with `COPY --chown`.
- ⬜ Split dependencies: `requirements.in` / `requirements-dev.in` → locked with pip-tools. No pytest in the prod image.
- ⬜ A real `.dockerignore`. Stop using `COPY .` blindly.
- ⬜ Decide between alpine and slim, and write down why (musl vs glibc, wheels, CVE count).
- ⬜ Structured JSON logs (one JSON object per line, with a request ID).
- ⬜ Split `/health` into `/healthz` (process alive, no DB) and `/readyz` (DB reachable).

**Proof:** a before/after table of image size and CVE count; `docker run ... id` shows a non-root UID; one sample JSON log line.
**Read:** Docker "Building best practices"; pip-tools README.
**Interview Qs:** Why non-root? What is in your image and why? Why JSON logs?

---

## Phase 2: CI pipeline (wk 2)
- ⬜ Lint step (ruff or flake8) that fails the build.
- ⬜ Tests run against a **Postgres service container**, not SQLite.
- ⬜ Trivy image scan that fails on HIGH/CRITICAL; `.trivyignore` entries need a written justification.
- ⬜ Generate an SBOM (Trivy or Syft) and keep it as an artifact.
- ⬜ Sign the image with cosign (keyless OIDC or a key pair; write down which one and why).
- ⬜ Move CI to GitHub-hosted runners, or document why the self-hosted runner stays and how it is isolated.
- ⬜ Replace "push the tag bump to `main` with a PAT" with **CI opens a PR** that bumps the image tag (pairs with phase 4).

**Proof:** pipeline duration; a run where **Trivy blocked a vulnerable image** (screenshot plus the fix commit); `cosign verify` output.
**Read:** GitHub docs "Creating PostgreSQL service containers"; Trivy "Container image scanning"; Sigstore cosign quickstart.
**Interview Qs:** Do your tests match prod? How do you secure the supply chain? What is an SBOM for?

---

## Phase 3: Kubernetes hardening and scaling (wk 3–4)
- ⬜ Liveness, readiness and startup probes, wired to `/healthz` and `/readyz`.
- ⬜ Requests/limits for every workload; know the QoS class of each pod.
- ⬜ `securityContext`: `runAsNonRoot`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, drop ALL capabilities.
- ⬜ metrics-server + **HPA** for the API.
- ⬜ **PDB** for the API (`minAvailable` or `maxUnavailable`; explain which one and why).
- ⬜ **NetworkPolicy**: default-deny, then allow app→db and prometheus→targets. ⚠️ Minikube's default CNI does **not enforce** NetworkPolicy. You need Calico or Cilium. Prove that a denied connection actually fails.
- ⬜ **Ingress** (ingress-nginx) to replace the NodePort.
- ⬜ k6 load test script; watch the HPA scale.

**Proof:** a Grafana graph of replicas vs RPS during the k6 run; a `kubectl exec ... curl` that times out because of NetworkPolicy; `kubectl get pdb`.
**Read:** K8s docs "Configure Liveness, Readiness and Startup Probes", "Resource Management", "Configure a Security Context", "HorizontalPodAutoscaler Walkthrough", "Network Policies"; k6 docs.
**Interview Qs:** Liveness vs readiness: which one checks the DB? OOMKilled vs CPU throttling? What does a PDB protect against? Why didn't my NetworkPolicy work?

---

## Phase 4: GitOps, the full release flow (wk 5)
- ⬜ The release flow is: merge to app → CI builds, scans and signs → PR bumps the tag → review → merge → ArgoCD syncs.
- ⬜ Demonstrate **rollback by reverting one commit**, and time it.
- ⬜ ArgoCD sync waves/hooks so DB migrations run before the new pods (Alembic as a `PreSync` Job).
- ⬜ cert-manager with a self-signed or local CA issuer for the Ingress TLS. (external-dns comes in phase 9; it needs a real DNS zone.)

**Proof:** a revert commit plus `argocd app history` output and the measured rollback time.
**Read:** ArgoCD docs "Sync Phases and Waves", "Resource Hooks"; cert-manager "SelfSigned / CA issuer".
**Interview Qs:** How do you roll back? Where do migrations run, and what if one fails halfway? Why use a PR instead of a direct push?

---

## Phase 5: Observability and SLOs (wk 6–7)
- ⬜ Dashboards as code (Grafana provisioning via ConfigMaps or JSON in Git; nothing hand-clicked).
- ⬜ Loki: query the JSON logs by field (LogQL `| json`); keep labels low-cardinality.
- ⬜ Define **one availability SLI and one latency SLI**, with an SLO target and a 30-day window.
- ⬜ Recording rules for the SLIs.
- ⬜ **Multi-window, multi-burn-rate alerts** → Slack.
- ⬜ An error-budget panel on the SLO dashboard.
- ⬜ *Optional:* add a second service (for example an async worker or notifier). Add OpenTelemetry + Tempo **only together with it**, so traces cross more than one hop.

**Proof:** an SLO dashboard screenshot; **an alert that fired on a real injected fault** (Slack screenshot plus a timeline).
**Read:** Google SRE Workbook "Implementing SLOs", "Alerting on SLOs"; Prometheus "Recording rules"; Grafana "Provisioning".
**Interview Qs:** SLI vs SLO vs SLA? What is an error budget, and what happens when it runs out? Why use multi-window alerts?

---

## Phase 6: Security and policy (wk 8)
- ⬜ Kyverno policies: disallow privileged pods, require `runAsNonRoot`, require resource limits, **verify cosign signatures** (closes the loop with phase 2).
- ⬜ Vault auth via the Kubernetes ServiceAccount (the local form of workload identity). No static tokens in Git or values files.
- ⬜ Audit RBAC: who can read Secrets in each namespace.

**Proof:** `kubectl apply` of a privileged pod → **rejected by policy** (output); an unsigned image → rejected.
**Read:** Kyverno docs "Pod Security" policies, "Verify Images"; Vault "Kubernetes auth method"; ESO "Vault provider".
**Interview Qs:** How does a pod get a secret without a static key? What stops someone deploying a privileged pod?

---

## Phase 7: Break it. **The most valuable phase.** (wk 9–10)
Each experiment follows the same steps: steady-state hypothesis → inject → observe (dashboards, alerts) → recover → **write a postmortem**.

| # | Fault | What it tests |
|---|---|---|
| ⬜ 1 | Kill the Postgres pod | readiness, reconnects, alerting, PVC |
| ⬜ 2 | OOM the API (lower the limit, add load) | limits, restarts, OOMKilled alert |
| ⬜ 3 | Ship a bad release (500s on one route) | canary + auto rollback |
| ⬜ 4 | Drain a node | PDB, scheduling, anti-affinity |
| ⬜ 5 | Break DNS (CoreDNS) or let a cert expire | dependency-failure diagnosis |

- ⬜ **Argo Rollouts canary** with a Prometheus `AnalysisTemplate` that rolls back on error rate (used in experiment 3).
- ⬜ Postmortems go in `docs/postmortems/` (timeline, impact, root cause, detection gap, action items). They're blameless and **written by you**.

**Proof:** 5 postmortems, each with real timestamps, graphs and the action item you actually implemented.
**Read:** Principles of Chaos Engineering; Google SRE Book "Postmortem Culture"; Argo Rollouts "Canary" and "Analysis".
**Interview Q:** "Tell me about an incident." You'll have five.

---

## Phase 8: Backup and restore (wk 11)
- ⬜ A scheduled `pg_dump` CronJob → object storage (MinIO locally, S3 in phase 9).
- ⬜ Velero for namespace + PVC backups (with MinIO locally).
- ⬜ **Timed restore drill** into a fresh namespace; verify row counts.
- ⬜ Write down RPO (backup interval) and RTO (measured restore time).

**Proof:** a drill log with start/end timestamps; the measured RTO/RPO.
**Read:** Postgres docs "Backup and Restore"; Velero docs "Getting started", "Restore reference".
**Interview Qs:** How would you recover the DB? Logical vs physical backups? When did you last test a restore?

---

## Phase 9: Real cloud, IaC and cost (wk 12–14)
⚠️ **Cost:** the EKS control plane and the NAT gateway bill by the hour even when idle. Before the first `apply`, create an **AWS Budget alert**. Work in sessions and `terraform destroy` at the end of each one.

- ⬜ Remote state in S3 with locking (S3 native `use_lockfile`, or DynamoDB; know both).
- ⬜ Modules: `network`, `eks`, `rds`. Separate `envs/dev` and `envs/prod` (separate state).
- ⬜ EKS + managed node group; RDS Postgres replaces the in-cluster DB.
- ⬜ IRSA or EKS Pod Identity: no static AWS keys anywhere. ESO reads from AWS Secrets Manager.
- ⬜ external-dns + cert-manager with Let's Encrypt on a real domain.
- ⬜ Re-point ArgoCD at the cloud cluster; the app manifests from phases 1–8 should need only values changes.
- ⬜ OpenCost: cost breakdown → rightsize requests based on observed usage.
- ⬜ Time `terraform destroy` → `apply` → app serving traffic.

**Proof:** the rebuild time in minutes; "cut node cost X% by rightsizing" with before/after numbers; a budget alert screenshot.
**Read:** Terraform "S3 backend", "Modules"; AWS EKS best-practices guide; IRSA / Pod Identity docs; OpenCost docs.
**Interview Qs:** How is your Terraform state protected? How do pods get AWS permissions? How did you cut cost?

---

## Deliberately left out
- **Kustomize:** Helm is already used throughout. Be able to explain the trade-off; don't run both.
- **A Go service just for the resume:** only add a language you can defend under questioning.

## After the build: interview prep on top of this repo
- One-page "system tour" you can whiteboard in 5 minutes.
- STAR stories drawn from the phase 7 postmortems.
- For every proof above, a 60-second spoken explanation. Record yourself.
