# Evidence

Proof that the system works as documented. Each item is captured from the rebuilt stack and linked from the doc or roadmap phase it supports.

## Rules
1. **Prefer text over screenshots.** Command output pasted into a ` ```text ` block is searchable, diffable and can't be mistaken for a mock-up. Use a screenshot only for a UI (Grafana, ArgoCD, Slack, GitHub Actions).
2. **One claim per item.** Each screenshot or output block proves one specific thing. The table says what.
3. **Make it verifiable.** The browser URL bar or the time range should be visible in a screenshot, and the command line itself should be included with text output.
4. **Redact secrets.** Blur tokens, webhook URLs, Vault keys and passwords before committing.
5. **Naming:** `docs/evidence/<phase>/<NN>-<what-it-proves>.png|.md`, lowercase with hyphens. No `Screenshot 2026-…png`, no `.png.png`.
6. **Size:** crop to the relevant panel; keep each image under ~500 KB (PNG for UI, no full-screen 4K captures).

## Status key
⬜ not captured · ✅ captured (linked)

---

## Baseline: the rebuilt existing stack
| # | Proves | Type | File |
|---|---|---|---|
| ⬜ | Rebuild time, clean machine → API serving traffic | text | `baseline/01-rebuild-time.md` |
| ⬜ | Compose stack up and healthy (`docker compose ps`, `curl /health`) | text | `baseline/02-compose-up.md` |
| ⬜ | CRUD works end to end (curl POST/GET/PUT/DELETE with responses) | text | `baseline/03-api-crud.md` |
| ⬜ | 3 nodes with labels; pods on the intended nodes (`kubectl get nodes --show-labels`, `kubectl get pods -A -o wide`) | text | `baseline/04-cluster-placement.md` |
| ⬜ | ArgoCD: all applications Synced + Healthy | screenshot | `baseline/05-argocd-apps.png` |
| ⬜ | Vault unsealed and ESO synced (`vault status`, `kubectl get externalsecret -A`) | text | `baseline/06-secrets-flow.md` |
| ⬜ | GitHub Actions run: test → build → push → tag bump commit | screenshot | `baseline/07-ci-run.png` |
| ⬜ | GitOps loop: tag-bump commit → ArgoCD sync → new pods running the new image (`argocd app history` + `kubectl get pods -o jsonpath` image) | text | `baseline/08-gitops-loop.md` |
| ⬜ | Prometheus targets all UP | screenshot | `baseline/09-prometheus-targets.png` |
| ⬜ | Grafana: Flask request rate / latency panel | screenshot | `baseline/10-grafana-flask.png` |
| ⬜ | Loki: Flask logs queried in Grafana Explore | screenshot | `baseline/11-loki-logs.png` |
| ⬜ | Alert fired and resolved in Slack, with the fault you injected | screenshot | `baseline/12-slack-alert.png` |
| ⬜ | Locust load test summary (RPS, p95, failures) | screenshot + text | `baseline/13-load-test.*` |

## Phase 1: Container hardening
| # | Proves | Type | File |
|---|---|---|---|
| ⬜ | Image size + HIGH/CRITICAL CVE count, before vs after | text | `phase1/01-image-before-after.md` |
| ⬜ | Container runs as non-root (`docker run --rm <img> id`) | text | `phase1/02-non-root.md` |
| ⬜ | No test deps in the runtime image (`pip list` inside the container) | text | `phase1/03-runtime-deps.md` |
| ⬜ | JSON log line sample | text | `phase1/04-json-logs.md` |
| ⬜ | `/healthz` 200 with DB down; `/readyz` 503 with DB down | text | `phase1/05-health-endpoints.md` |

## Phase 2: CI
| # | Proves | Type | File |
|---|---|---|---|
| ⬜ | Tests run against a Postgres service container | screenshot | `phase2/01-ci-postgres-tests.png` |
| ⬜ | **Trivy blocked a vulnerable image** (failed run) + the fix run | screenshot | `phase2/02-trivy-blocked.png` |
| ⬜ | `cosign verify` succeeds on the pushed image | text | `phase2/03-cosign-verify.md` |
| ⬜ | Tag bump arrives as a PR, not a direct push | screenshot | `phase2/04-tag-bump-pr.png` |
| ⬜ | Pipeline duration | text | `phase2/05-pipeline-time.md` |

## Phase 3: Kubernetes hardening
| # | Proves | Type | File |
|---|---|---|---|
| ⬜ | Probes, requests/limits, securityContext applied (`kubectl describe pod` excerpt, QoS class) | text | `phase3/01-pod-spec.md` |
| ⬜ | **HPA scaling under k6 load**: replicas vs RPS graph | screenshot | `phase3/02-hpa-scaling.png` |
| ⬜ | NetworkPolicy blocks a disallowed connection (timeout output) | text | `phase3/03-netpol-denied.md` |
| ⬜ | PDB blocks an eviction during drain | text | `phase3/04-pdb.md` |
| ⬜ | Ingress serving the API | text | `phase3/05-ingress.md` |

## Phase 4: GitOps release flow
| # | Proves | Type | File |
|---|---|---|---|
| ⬜ | **Rollback by reverting one commit**, with measured time | text | `phase4/01-rollback.md` |
| ⬜ | Migration Job ran as PreSync before new pods | text | `phase4/02-presync-migration.md` |
| ⬜ | TLS on Ingress via cert-manager | text | `phase4/03-tls.md` |

## Phase 5: Observability + SLOs
| # | Proves | Type | File |
|---|---|---|---|
| ⬜ | SLO dashboard with error-budget remaining | screenshot | `phase5/01-slo-dashboard.png` |
| ⬜ | **Burn-rate alert fired on a real injected fault** (Slack + Prometheus alert view) | screenshot | `phase5/02-burn-rate-alert.png` |
| ⬜ | Dashboards provisioned from Git (ConfigMap/JSON → appears without clicking) | text | `phase5/03-dashboards-as-code.md` |

## Phase 6: Security
| # | Proves | Type | File |
|---|---|---|---|
| ⬜ | **Kyverno rejected a privileged pod** | text | `phase6/01-policy-reject.md` |
| ⬜ | Unsigned image rejected | text | `phase6/02-unsigned-reject.md` |
| ⬜ | ESO uses Kubernetes auth to Vault (no static token) | text | `phase6/03-vault-k8s-auth.md` |

## Phase 7: Break it
Evidence lives inside each experiment and postmortem (graphs, timelines, alerts). Embed images there and store them in `phase7/<experiment-slug>/`.

## Phase 8: Backup and restore
| # | Proves | Type | File |
|---|---|---|---|
| ⬜ | **Timed restore drill**: start/end timestamps, row counts before vs after | text | `phase8/01-restore-drill.md` |
| ⬜ | Backup CronJob history | text | `phase8/02-backup-jobs.md` |

## Phase 9: Cloud + cost
| # | Proves | Type | File |
|---|---|---|---|
| ⬜ | `terraform destroy` → `apply` → serving, timed | text | `phase9/01-rebuild-time.md` |
| ⬜ | Remote state with locking (lock held during a concurrent plan) | text | `phase9/02-state-lock.md` |
| ⬜ | AWS Budget alert configured | screenshot | `phase9/03-budget.png` |
| ⬜ | OpenCost breakdown before vs after rightsizing | screenshot | `phase9/04-opencost.png` |
