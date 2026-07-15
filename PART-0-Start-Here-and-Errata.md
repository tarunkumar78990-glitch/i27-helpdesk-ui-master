# Part 0 — Start Here (and Errata)

Read this first. It sequences the six guides and corrects two places where the docs and the code had drifted apart.

---

## ⚠️ Errata — corrections to Part 6

You asked whether the documents were consistent. They weren't. Here's exactly what was wrong and what changed.

**The problem:** Part 6 mutated the zip in place. That left the code in "GitOps state" while Parts 3–5 are written against the push-based pipeline. Two concrete contradictions:

| Doc says | Zip had | Result |
|---|---|---|
| **Part 2 §F8:** jenkins-agent has 4 roles incl. `container.developer` | 3 roles — it was removed | Your verify step fails |
| **Part 6 §G:** `terraform plan` → `1 to destroy` of `container.developer` | Already absent | **Impossible.** Can't destroy what was never created. |
| **Part 3 §H1 / Part 5 §D2:** stages `Deploy to dev`, `Approve production release`, `Deploy to prod (canary)`, `Smoke test` | Those stages deleted | Console output won't match |
| **Part 5 §E:** run `canary.sh` | Pipeline no longer calls it | Section unrunnable |

**The fix — the zip's default is now Parts 1–5 (push-based).** Part 6 is an opt-in swap you make, which is also just better practice: a migration should be a visible, revertible change, not a silently different starting point.

### What changed in the zip

| File | State |
|---|---|
| `svc-*/Jenkinsfile` | **Push-based.** Parts 3–5. Has the deploy stages and the canary. |
| `svc-*/Jenkinsfile.gitops` | **NEW.** Pull-based. Part 6 only. |
| `modules/iam/main.tf` | `container.developer` **restored**, with a comment noting Part 6 deletes it |

### Corrections to Part 6

**§E2 — replace the `cp` step with a swap:**

```bash
$ cd ~/enterprise-platform
$ for svc in frontend product-catalog cart checkout order \
             payment shipping user-auth notification recommendation; do
    cd svc-$svc
    cp Jenkinsfile Jenkinsfile.push-based.bak   # keep the old one
    cp Jenkinsfile.gitops Jenkinsfile           # swap in GitOps
    sed -i "s|github.com/YOUR_ORG/platform-gitops.git|github.com/${OWNER}/platform-gitops.git|" Jenkinsfile
    cd ..
  done
$ grep -l "kubectl" svc-*/Jenkinsfile || echo "no cluster access in any Jenkinsfile"
```

**Expected output:**
```
no cluster access in any Jenkinsfile
```

**§G — replace the `cp` step with an explicit edit.** Delete this line from `platform-infrastructure/modules/iam/main.tf`:

```hcl
    "roles/container.developer",       # deploy to GKE, not admin it
```

Then `terraform plan` shows `1 to destroy` exactly as §G describes. Everything else in Part 6 stands.

> **The rest of the series is consistent.** I re-verified all six docs against the corrected zip: 0 YAML problems across 79 files, 129 SLO rules, both Jenkinsfile variants brace-balanced, and Part 2 §F8's expected output now matches the code.

---

## Read the parts in this order

| Part | What you build | Time |
|---|---|---|
| **1** (`PART-1-Foundations-Linux-Detailed.md`) | Ubuntu tooling, GCP project, terraform-admin SA, state bucket | 1–2h |
| **1B** (`PART-1B-GitHub-Setup-via-UI.md`) | 11 repos, branches, branch protection, PAT — all via browser | 1h |
| **2** (`PART-2-Terraform-Infrastructure.md`) | VPC, **2-node GKE**, IAM, Artifact Registry, 4 tooling VMs | 2–3h |
| **3** (`PART-3-Jenkins-and-SonarQube.md`) | Jenkins + agent + SonarQube, quality gate that **blocks** | 3–4h |
| **4** (`PART-4-Deploy-to-Kubernetes.md`) | Bootstrap, secrets, Workload Identity, 10 services live | 3–4h |
| **5** (`PART-5-Production-and-Alerting.md`) | Ingress, alerts, dashboards, prod promotion, **break something on purpose** | 3–4h |
| **6** (`PART-6-ArgoCD-and-GitOps.md`) | Argo CD; Jenkins loses all cluster access | 2–3h |

> `PART-1-Foundations-and-GCP-Setup.md` is an earlier, thinner draft of Part 1. **Use the `-Linux-Detailed` one.**

**Parts 1–5 are a complete, working platform.** Part 6 is a genuine architectural upgrade, not a bonus — but you can stop at 5 and have something real.

---

## Do this before Part 1

Six placeholders need **your** values. Nothing runs until they're replaced.

| Placeholder | Files | Where it's covered |
|---|---|---|
| `YOUR_ORG` | 16 | Parts 1B, 5 §B3, 6 §B2 |
| `REPLACE_WITH_YOUR_TFSTATE_BUCKET` | 4 | Part 2 §B |
| `REPLACE_WITH_SLACK_WEBHOOK` | 2 | Part 5 §B2 |
| `REPLACE_WITH_PAGERDUTY_ROUTING_KEY` | 2 | Part 5 §B2 |
| `CHANGE_ME_IN_SECRET_MANAGER` | 1 | SonarQube's Postgres password |
| `yourdomain.com` | 1 | Part 5 §A (HTTPS — optional) |

Find them all:
```bash
$ grep -rl "YOUR_ORG\|REPLACE_WITH\|CHANGE_ME" ~/enterprise-platform | sort
```

---

## Cost — read this one

Three environments = **three GKE clusters + twelve VMs ≈ ₹40–60k/month.**

**Build `dev` only.** Every part ends with the same instruction and it isn't decoration:

```bash
$ cd ~/enterprise-platform/platform-infrastructure/environments/dev
$ terraform destroy
```

**Snapshot Jenkins first** or you'll redo Part 3 tomorrow:
```bash
$ gcloud compute disks snapshot dev-jenkins-home --zone=asia-south1-a \
    --snapshot-names=jenkins-home-$(date +%Y%m%d)
```

**After destroy, check these two** — they're not in Terraform state, so it doesn't know to delete them:
```bash
$ gcloud compute forwarding-rules list   # created by your Ingress
$ gcloud compute disks list              # created by Kubernetes PVCs
```
This is the classic way a "destroyed" environment keeps billing you.

---

## The tests that actually matter

Everything else is comfort. These five prove the system is real:

| Test | Where | Pass = |
|---|---|---|
| Push to `main` is **rejected** | 1B §E10 | Branch protection is live |
| `kubectl get nodes` = **exactly 2** | 2 §F1 | You dodged the per-zone `node_count` trap |
| Quality gate **fails a build on purpose** | 3 §H2 | Sonar blocks, not just reports |
| WI test prints `dev-payment@...`, not the node SA | 4 §C | Per-service identity is real |
| **`recommendation → payment` times out** | 4 §F2 | Default-deny works — otherwise every NetworkPolicy is decoration |
| Break catalog → burn-rate alert fires | 5 §F | Your SLOs aren't a hypothesis |
| `kubectl scale` to 5 → reverts to 1 | 6 §F1 | Git is the source of truth, enforced |

---

## Bugs I found and fixed while writing this

Stated plainly, because the pattern is more useful than the list:

| Bug | Would have caused |
|---|---|
| SLO rules were `PrometheusRule` CRDs, no Operator installed | Prometheus refuses to start |
| Rules indented so each `- record:` became a **new group** | Valid YAML, complete nonsense |
| Smoke test used a bare `kubectl run` under PSA `restricted` | Pipeline fails *after* a successful deploy |
| Frontend Service had no `BackendConfig` | GKE health-checks `/`, we have no `/` route → **502 on everything** |
| Grafana datasource had no `uid` | Every panel: "Datasource not found" |
| ApplicationSet `syncPolicy` at column 0 | dev/staging errored; **prod parsed fine and was silently wrong** |
| Docs vs zip drift (this errata) | Parts 3–5 unrunnable against the shipped code |

**The pattern:** four of these parsed as valid YAML and were wrong anyway. **Parseable ≠ correct.** Validate the schema and the semantics, not the syntax. The two that "passed silently" — prod's ApplicationSet and prod's sync policy — are the scary ones, because nothing would have told you.

---

## Known gaps — architecture, not wiring

| Gap | Why it matters |
|---|---|
| **Everything is in-memory** | The biggest one. Restart a pod, lose the carts. Cloud SQL changes the whole reliability story. |
| **No Argo Rollouts** | After Part 6, `canary.sh` is dead — Argo owns the Deployment. Rollouts is the GitOps-native answer. |
| **No distributed tracing** | When checkout is slow across six services, metrics won't tell you which one. |
| **Prod shares a cluster** | Namespaces are a soft boundary. Prod should be its own cluster and project. |
| **Nodes are single-zone** | HA control plane, but a zone outage takes the workloads down. The cost of "exactly 2 nodes". |
| **GitOps repo unprotected** | Jenkins pushes to `main` directly. Real orgs use a bot with bypass, or have CI open PRs. |

None of these are oversights. Each is a stated trade-off — and being able to say *why the real tool exists* is worth more than pretending you don't need it.
