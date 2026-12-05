# Docs structure

How this repo's documentation is organized, and where each kind of content belongs.

## Principles
1. **Document what runs today.** Plans go in `ROADMAP.md`. Nothing describes a feature that isn't in the code.
2. **One purpose per page.** A page is a how-to, a reference or an explanation. Don't mix them (see [Diátaxis](https://diataxis.fr)).
3. **Operate first.** A stranger should be able to deploy, roll back, debug an alert and restore the DB using only these docs.
4. **Evidence over adjectives.** Back every claim with a number, a command output or a link. Avoid words like "production-grade" and "highly available" unless something proves them.
5. **Interview prep is not project documentation.** Q&A, STAR stories and tool deep-dives live in private notes, not in this repo.

## Target layout
```
README.md                  What it is · honest status · known limitations · quick start · links
docs/
├── STRUCTURE.md           This file
├── ROADMAP.md             Phases, proofs, status
├── architecture.md        What is deployed and how the pieces connect   ← templates/architecture.md
├── operations.md          Routine procedures (deploy, rollback, unseal, restore, rebuild) ← templates/operations.md
├── slo.md                 SLIs, targets, burn-rate alerts, budget policy ← templates/slo.md   (phase 5)
├── components/            One short page per component: how it is set up HERE + troubleshooting
│   ├── app.md
│   ├── container.md
│   ├── ci.md
│   ├── kubernetes.md
│   ├── gitops.md
│   ├── observability.md
│   ├── secrets.md
│   └── infrastructure.md
├── adr/                   Architecture Decision Records, one decision each  ← templates/adr.md
├── runbooks/              One page per alert; linked from runbook_url       ← templates/runbook.md
├── experiments/           Chaos experiments (hypothesis before injection)   ← templates/chaos-experiment.md (phase 7)
├── postmortems/           Incidents and failed experiments                  ← templates/postmortem.md (phase 7)
├── evidence/              Proof per phase: text output preferred, screenshots for UIs only (see evidence/README.md)
├── templates/             Blank templates; copy, don't edit
└── JOURNAL.md             Session log
```

### What a `components/*.md` page contains (keep it to 1–3 screens)
1. **How it's set up here**: files, key settings and *why* (link the ADR).
2. **How to verify it works**: commands + expected output.
3. **Troubleshooting**: only issues you actually hit, written as symptom → cause → fix.
4. **Known gaps**: link the roadmap phase that closes each one.

## Migration map (existing → new)
Do this incrementally: migrate a module when its roadmap phase touches it. Don't do it in one big rewrite.

| Existing | Destination | Keep | Move out of the repo (private notes) |
|---|---|---|---|
| `docs/README.md` | Delete; `README.md` is the single entry point | Module index → links in README | Duplicate architecture/tech stack |
| `docs/app/local-setup.md` | `components/app.md` | Setup steps, endpoints, troubleshooting | Interview Q&A, STAR stories |
| `docs/app/app-testing.md` | `components/app.md` (testing section) | How to run tests, what's covered | Test-pyramid theory, Q&A, STAR |
| `docs/containerization.md` | `components/container.md` | Dockerfile walkthrough, compose, troubleshooting | "Why containers", Q&A, STAR |
| `docs/cicd.md` | `components/ci.md` | Pipeline walkthrough, required secrets, troubleshooting | Q&A, STAR (re-tell the real CI stories out loud) |
| `docs/iac.md` | `components/infrastructure.md` | What the Terraform/Ansible actually creates; marked **not applied** | Generic Terraform/Ansible deep-dives, interview scenarios |
| `docs/k8s-orchestration.md` | `components/kubernetes.md` + `components/secrets.md` + `operations.md` (Vault init/unseal) | Cluster setup, node labels, Vault/ESO wiring | "Deep concepts" (CoreDNS, kube-proxy, storage theory) |
| `docs/gitops.md` | `components/gitops.md` | App-of-apps layout, sync policy, multi-source | Helm/ArgoCD tutorials |
| `docs/observability.md` | `components/observability.md` + `runbooks/` | Setup, verification, useful queries, troubleshooting | USE/RED theory, Q&A |
| `docs/aws.md` | Private notes; becomes real docs only in phase 9 | — | All of it (describes infrastructure that doesn't exist) |
| `docs/git.md` | Private notes | — | All of it (not about this project) |
| "Production Hardening" tables | Already captured in `ROADMAP.md` | — | Delete once the roadmap covers each row |

## Definition of done for a roadmap phase (docs side)
- [ ] The `components/` page for that area reflects the new state
- [ ] An ADR exists for each non-obvious choice made in the phase
- [ ] Every new alert has a runbook, and its `runbook_url` points to it
- [ ] `operations.md` has any new procedure, with "last run" filled in
- [ ] The proof is linked from `ROADMAP.md`
