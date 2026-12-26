# Full README — paste this into your editor

Open `README.md` in your editor (e.g. `nano README.md` or `code README.md` or whatever you use), select all (`Ctrl+A`), delete, and paste this:

````markdown
# AWS-Terraform-Phoenix-Twin-Region

## Why this name

| Part            | Meaning                                                                                      |
| --------------- | -------------------------------------------------------------------------------------------- |
| **AWS**         | The cloud the whole platform runs on                                                         |
| **Terraform**   | The tool that creates every AWS resource, and the main focus of the project                  |
| **Phoenix**     | Like the bird that rises from its ashes, the platform can be destroyed and rebuilt from code |
| **Twin-Region** | Two clusters in two AWS regions: kubeadm for core work and k3s for background work           |

The two regions are not identical copies, and this design does not provide automatic failover between them.

A kubeadm cluster for core workloads and a k3s cluster in a second AWS region, joined by Tailscale, deployed by one Argo CD, and **rebuildable from code**.

## Status

Currently in **Phase 0** — workstation setup and bootstrap layer.

## Start here: Phase 0 checklist

- [x] Install the Fedora tools and check their versions.
- [ ] Turn on MFA for the AWS root user, then stop using it.
- [ ] Set up a non-root identity with MFA, and confirm it with `aws sts get-caller-identity`.
- [x] Create the private GitHub repository with a `.gitignore` for state, plans and keys.
- [ ] Write the `bootstrap` layer: state bucket and budget alert.
- [ ] Apply it, migrate its state into the bucket and confirm a clean plan.
- [ ] Commit `.terraform.lock.hcl` and open your first pull request.

## 1. Goals

**Primary:** show that you can design, test and operate AWS infrastructure with Terraform.
**Secondary:** show that you can run Kubernetes on top of it.

**Done means:**

1. Every AWS resource is created by Terraform, with no console changes (except account, IAM user and MFA setup).
2. A rebuild from an empty account follows the runbook, and its time is recorded.
3. A second `terraform plan` after apply shows no changes.
4. Every pull request runs format, validate, lint, DevSecOps checks, tests and plan.
5. Both clusters are healthy, and Argo CD deploys to both from one repo.
6. A job sent to the API is processed by the worker on k3s.
7. Grafana shows both clusters.
8. At least three failure drills are written up, including one rollback.

**Not doing:** HA control plane, service mesh, custom operators, CloudWatch log shipping, edge cache.

## 2. Architecture

|                  | Core cluster                                                   | Edge cluster                                          |
| ---------------- | -------------------------------------------------------------- | ----------------------------------------------------- |
| Region (example) | ap-south-1                                                     | ap-southeast-1                                        |
| Distribution     | kubeadm, containerd, Calico                                    | k3s                                                   |
| Nodes            | 1 control plane, 2 workers (`t3.medium`)                       | 1 server (on-demand), 1 agent (spot), both `t3.small` |
| Runs             | Frontend, API, PostgreSQL, Redis, Argo CD, Prometheus, Grafana | Background worker                                     |
| Ingress          | Traefik (Helm)                                                 | Built-in Traefik                                      |
| Storage          | local-path provisioner                                         | local-path                                            |

- **Job path:** API → Redis → worker, over Tailscale.
- **Cluster APIs:** reachable only over Tailscale.
- **Images:** ECR, pulled using EC2 IAM roles and the kubelet ECR credential provider.
- **Secrets:** Sealed Secrets. Back up its key to SSM Parameter Store and restore it on rebuild.
- **Pod networks:** 10.244.0.0/16 (kubeadm) and 10.42.0.0/16 (k3s), with non-overlapping VPC ranges.

## 3. Workstation: Fedora

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager addrepo --from-repofile=https://rpm.releases.hashicorp.com/fedora/hashicorp.repo
sudo dnf install -y terraform awscli2 git gh ansible unzip pipx
pipx ensurepath
pipx install checkov
```
````

Open a new terminal, then check with `terraform version`, `aws --version`, `ansible --version` and `checkov --version`.

Install `tflint` and `gitleaks` in Phase 2, and `kubectl` in Phase 3.

This assumes the EC2 nodes run Ubuntu 24.04. Fedora is only your workstation, so use `apt` on the servers and `dnf` locally.

## 4. Terraform design (the priority)

### Three layers with separate state

| Layer        | Contains                                             | Lifetime                     |
| ------------ | ---------------------------------------------------- | ---------------------------- |
| `bootstrap`  | S3 state bucket (versioned, encrypted), budget alert | Created once                 |
| `persistent` | ECR, backup bucket, GitHub OIDC role                 | Kept between sessions        |
| `platform`   | VPCs, subnets, security groups, IAM roles, EC2       | Destroyed after each session |

`bootstrap` starts with local state, then migrates into its own bucket.

### Modules

`network`, `security`, `iam`, `node` and `ecr`. Call `network` and `node` once per region using provider aliases.

### Practices to demonstrate

- Remote state with S3 native locking (`use_lockfile = true`)
- Pinned Terraform and provider versions, with the lock file committed
- Typed variables with validation, and useful outputs
- `for_each` for nodes, and default tags on everything
- `terraform test` for module behaviour
- `tflint` and Checkov for linting and security
- GitHub Actions using OIDC, so no AWS keys are stored
- Plan on pull request, manual approval before apply
- A drift drill: change something in the console, detect it, fix it
- A refactor drill: rename a resource with a `moved` block without recreating it

### Boundaries

Terraform creates infrastructure. cloud-init installs Tailscale. Ansible builds the clusters, using inventory generated from Terraform outputs. Argo CD manages what runs inside them.

Keep the Tailscale auth key out of Git. Note that values passed through user data or Terraform can be exposed in instance metadata or state, so use a short-lived, tagged, ephemeral key.

## 5. Terraform working routine

Every infrastructure change follows: feature branch → pull request with a plan summary → checks → merge → fresh plan → approval → apply that saved plan.

- Supply the state bucket name at init with `-backend-config`, so no account-specific value is hardcoded.
- Keep scripted, repeatable bucket creation in `scripts/`.
- Add a pull request template: scope, add/change/destroy counts, impact, rollback.
- Treat saved plans as sensitive. Delete local ones and never commit them.
- If you work alone, you cannot approve your own pull request. Require status checks, or ask a friend to review.

### Exercises to record as evidence

1. **Locking:** hold an apply at the approval prompt and show a second terminal being refused.
2. **State versions:** list earlier versions in S3 and write a safe recovery procedure.
3. **Drift:** change a tag by hand, detect it and reconcile it.
4. **Migration:** move a small local-state project to S3 with `init -migrate-state`.

Keep a troubleshooting table in `docs/` with each real error, its cause and its fix.

## 6. Shared, centralized AWS architecture

One AWS account, with shared services defined once and used by both clusters.

| Shared service      | Purpose                                        | Terraform layer                                             |
| ------------------- | ---------------------------------------------- | ----------------------------------------------------------- |
| S3 state bucket     | State for all layers                           | `bootstrap`                                                 |
| ECR (core region)   | One image registry for both clusters           | `persistent`                                                |
| S3 backup bucket    | etcd snapshots and database dumps              | `persistent`                                                |
| SSM Parameter Store | Sealed Secrets key and other bootstrap secrets | Parameters created by script, access policy in `persistent` |
| IAM and GitHub OIDC | Least-privilege roles for CI and nodes         | OIDC in `persistent`, node roles in `platform`              |

Argo CD, Prometheus and Grafana are the central control and monitoring point, on the core cluster. This is also a single point of failure: if the core cluster is down, you lose deployments and dashboards. State that trade-off in your architecture doc.

## 7. GitHub Actions

| Workflow            | Trigger                       | What it does                                                                                        |
| ------------------- | ----------------------------- | --------------------------------------------------------------------------------------------------- |
| `terraform-ci`      | Pull request                  | fmt, validate, tflint, Checkov, test, plan                                                          |
| `terraform-apply`   | Manual, with approval         | Plans, waits for approval, applies that saved plan                                                  |
| `terraform-destroy` | Manual, with approval         | Destroys `platform` only                                                                            |
| `app-ci`            | Pull request touching `app/`  | Test and build                                                                                      |
| `app-release`       | Merge to main touching `app/` | Build, scan, push to ECR with commit SHA, open a pull request that updates the image tag            |
| `drift-check`       | Schedule                      | Runs `terraform plan -detailed-exitcode` and fails on changes; skips when the platform is destroyed |

- Use OIDC with a read-only role for plan and a separate role for apply and destroy.
- Protect `main`, require checks to pass, and use a GitHub Environment for approvals (availability depends on repo visibility and GitHub plan).
- Apply `bootstrap` and `persistent` from your Fedora machine first, because the CI roles do not exist until then.
- Open the image tag pull request with a GitHub App token. A pull request opened with the default `GITHUB_TOKEN` may not start the required checks automatically.
- Argo CD does the deployment. GitHub Actions never runs `kubectl apply`.

## 8. GitHub: the source of truth

- All Terraform, Ansible, app code, manifests, workflows and docs live in GitHub.
- Changes reach `main` only through pull requests with passing checks.
- Argo CD deploys from GitHub and reverts manual cluster changes (self-heal and prune).
- Releases are tagged, and rollbacks are commits.
- State, backups and plaintext secrets never go into Git.

## 9. S3 usage

| Bucket   | Stores                         | Protection                                                      |
| -------- | ------------------------------ | --------------------------------------------------------------- |
| State    | Terraform state                | Versioning; only Terraform roles can access it                  |
| Backups  | etcd snapshots, database dumps | Versioning, lifecycle expiry; separate prefixes and write roles |
| Evidence | Scan reports, SBOMs            | Lifecycle expiry; CI can write                                  |

Create the state bucket in `bootstrap` and the other two in `persistent`. All block public access, use encryption and require TLS.

## 10. DevSecOps

| Stage         | Check                             | Tool                             | Blocks merge or release?                               |
| ------------- | --------------------------------- | -------------------------------- | ------------------------------------------------------ |
| Commit and PR | Secrets                           | Gitleaks, GitHub push protection | Yes                                                    |
| PR            | Application code                  | Semgrep or CodeQL                | High severity                                          |
| PR            | Dependencies                      | Dependabot, dependency review    | High severity                                          |
| PR            | Terraform, Dockerfiles, manifests | Checkov                          | Any failed check, unless skipped with a written reason |
| Release       | Container images                  | Trivy image                      | Critical with a fix available                          |
| Release       | Software inventory                | Syft SBOM                        | No, stored in S3                                       |
| Release       | Image signing                     | Cosign keyless                   | Release fails if signing fails                         |

- Pin every GitHub Action to a full commit SHA. Tags can be moved, as the 2026 Trivy compromise showed. Pin scanner versions too.
- Give each workflow the minimum permissions.
- Run containers as non-root and add NetworkPolicies on the core cluster.
- Record each accepted risk with a reason and a review date.
- Later: verify image signatures at deployment with Kyverno. Until then, signing alone does not stop an unsigned image.

## 11. Rollback

| What        | How to roll back                                                                                |
| ----------- | ----------------------------------------------------------------------------------------------- |
| Application | `git revert` the image tag change; Argo CD syncs the previous version                           |
| Manifests   | `git revert`, then confirm Synced and Healthy                                                   |
| Terraform   | Revert the commit, review the plan, apply. This may replace resources and does not restore data |
| Database    | Use backward-compatible migrations; restore from a dump if data is damaged                      |
| Cluster     | Restore an etcd snapshot, or rebuild from code                                                  |

## 12. Success and failure cases

| Scenario                  | Type    | Expected result                                                                      |
| ------------------------- | ------- | ------------------------------------------------------------------------------------ |
| Good release              | Success | New version is live with no failed requests (needs 2+ replicas and readiness probes) |
| Job submitted             | Success | Worker processes it and the result is stored                                         |
| Broken image released     | Failure | Rollout stalls, old pods keep serving, you revert                                    |
| Insecure Terraform change | Failure | CI blocks the merge                                                                  |
| Manual console change     | Failure | Drift check detects it                                                               |
| Worker node terminated    | Failure | Pods reschedule if their storage allows; node is rebuilt                             |
| Tailscale link cut        | Failure | Jobs queue up, an alert fires, processing resumes                                    |
| Spot agent reclaimed      | Failure | Worker restarts on the k3s server                                                    |

PostgreSQL on local-path is tied to its node, so losing that node means restoring from a dump.

For each case, record the trigger, what you saw, how you fixed it and the recovery time.

## 13. Phases

| Phase | Work                                                        | Hours | Proof                          |
| ----- | ----------------------------------------------------------- | ----- | ------------------------------ |
| 0     | Tools, IAM, `bootstrap` layer                               | 2–3   | State in S3, budget exists     |
| 1     | Modules, `persistent` and `platform` layers                 | 8–10  | Clean second plan              |
| 2     | Terraform tests, DevSecOps checks, GitHub Actions workflows | 9–12  | A bad change is blocked        |
| 3     | Ansible: kubeadm, k3s, Tailscale checks                     | 10–14 | All nodes `Ready`              |
| 4     | Thin slice: Argo CD, one tiny app per cluster               | 4–5   | Both apps Synced               |
| 5     | API, database, queue, worker, release workflow              | 9–12  | A job completes end to end     |
| 6     | Prometheus and Grafana; k3s sends metrics with remote write | 4–6   | Both clusters on one dashboard |
| 7     | Rollback, success and failure cases, documentation          | 9–12  | Write-ups and demo video       |

**Total: about 55–75 hours.** Phases 0–2 already make a presentable Terraform project.

## 14. Core drills

Do these three first: terminate a worker, restore etcd from S3, and roll back a broken release. Then work through the rest of the success and failure cases.

Later, if time allows: a kubeadm version upgrade, and a kubeadm vs. k3s resource comparison.

## 15. Cost and safety

- Running all month will likely cost about $130–160. Check the AWS Pricing Calculator for your regions.
- Destroy `platform` after each session. The database is lost, so seed test data with a script.
- The $10 budget alert only warns you.
- Remove stale Tailscale devices after destroy.
- Never commit state files, keys or secrets.

## 16. Repository

```
terraform/
  bootstrap/  persistent/  platform/  modules/
ansible/
app/
manifests/  (base, overlays/kubeadm, overlays/k3s)
argocd/
monitoring/
.github/workflows/
scripts/
docs/  (architecture, runbook, drills, lessons-learned)
```

## 17. Presentation

**Headline:** "AWS-Terraform-Phoenix-Twin-Region: I can destroy my two-cluster platform and rebuild it from code." Add the measured rebuild time once you have it.

Show the architecture diagram, a pull request with its plan, a blocked insecure change, the drift drill and Grafana.

Write resume bullets only after building, and include only what you actually did.

```

```
