# Cloud / container / K8s / IaC security - passive ALGORITHM

Infra config is code; scan it like code, **read-only**. Local files (`*.tf`, Dockerfile, k8s
manifests) = free (rule 2). Live **cloud posture** reads a real account -> gated: needs the user's
READ-ONLY creds + an in-scope account (rules 2, 6, 8). **Never** create/mutate/delete a resource or
call a cloud write API (rules 1, 6). Tools route via `toolbox.md`. Output -> `.security/cloud-iac.md`,
feeding the test plan (`scanners.md`).

**Posture tags** (as `toolbox.md`): `[P]` passive/local file parse, no target ; `[L]` light
(reads a running cluster/node, rate-limited) ; `[gated]` reads a live cloud account -> GATE below.

## Detection - what triggers this stage
Glob for: `*.tf` `*.tfvars` `*.tfstate` `terraform/`; CloudFormation (`AWSTemplateFormatVersion`
in `*.yaml`/`*.template`); ARM (`$schema` deploymentTemplate `*.json`); `*.bicep`; `Dockerfile`
`docker-compose.y*ml`; k8s (`apiVersion:`+`kind:` in `*.y*ml`), `Chart.yaml` (Helm); infra CI
(`.github/workflows/*`). Any hit OR a cloud target in scope -> run this branch.

## GATE - cloud posture only (before ANY cloud-API step)
Local file scans (steps 1-3, 5) need **no** gate. Steps that read a live account (step 4) require ALL:
1. **Ownership attestation + explicit scope** (rule 2): account/subscription/project id(s). Cache
   per target/session; a new account re-triggers.
2. **READ-ONLY creds only** - user supplies an audit role (AWS `SecurityAudit`, Azure `Reader`,
   GCP `viewer`). Never request write creds; refuse any create/mutate/delete (rules 1, 6).
3. **In-scope accounts only**, rate-limited; no pivoting to linked accounts / other tenants (rule 8).
4. Secrets stay **located, never printed** (rule 4); cloud PII (user lists, logs) minimised + redacted (rule 8).

## The algorithm (all local + read-only; step 4 gated)

1. **IaC misconfig `[P]`** (local HCL/JSON/YAML parse, no apply):
   | Target | Tool | Run |
   |---|---|---|
   | TF/CFN/ARM/Bicep/k8s | checkov | `checkov -d . -o sarif` |
   | Terraform | tfsec / trivy config | `tfsec .` or `trivy config .` |
   | Multi-IaC | kics | `kics scan -p . --report-formats sarif` |
   Parse only - **never** `terraform apply/destroy`, and avoid `plan` refresh that writes state.

2. **Container image + Dockerfile `[P]`**:
   | Target | Tool | Run |
   |---|---|---|
   | Image vulns/secret/misconfig | trivy | `trivy image IMG --scanners vuln,secret,misconfig -f json` |
   | Image vulns | grype | `grype IMG -o json` |
   | SBOM | syft | `syft IMG -o spdx-json` |
   | Built-image CIS | dockle | `dockle IMG -f json` |
   | Dockerfile lint | hadolint | `hadolint Dockerfile` |
   | Layer/efficiency audit | dive | `dive IMG --ci` |
   Scan images; **never** `docker run` an untrusted image (rule 1).

3. **Kubernetes `[P]`/`[L]`**:
   - **Manifest review `[P]`** (highest signal, no cluster): flag `privileged: true`,
     `hostPath`/`hostNetwork`/`hostPID`, `runAsNonRoot: false` / missing `securityContext`,
     `allowPrivilegeEscalation`, wildcard RBAC (`verbs/resources: ["*"]`, `ClusterRoleBinding` to
     broad subjects), `automountServiceAccountToken`, `NodePort`/internet `LoadBalancer`.
   - CIS benchmark `[L]`: `kube-bench run` (reads node/cluster, no writes).
   - Posture `[P]`/`[L]`: `kubescape scan framework cis .` (manifests) or against cluster.
   - `trivy k8s --report summary` `[L]` for cluster-wide misconfig/vuln.
   - `kube-hunter --passive` `[P]` ONLY - never active/interactive on a shared cluster (rules 1, 8).

4. **Cloud config posture `[gated]`** (GATE first; READ-ONLY creds):
   | Cloud | Tool | Run |
   |---|---|---|
   | AWS | prowler | `prowler aws -M json` |
   | Multi-cloud | scoutsuite | `scout aws` / `scout azure` / `scout gcp` |
   | Multi-cloud | cloudsploit | `cloudsploit scan` |
   Read-only audit; no resource writes; in-scope account only (rules 2, 6, 8).

5. **Secrets in IaC / state `[P]`** (rule 4):
   `trufflehog filesystem . --only-verified` and `gitleaks detect`, focused on `*.tfstate`
   `*.tfvars` `*.auto.tfvars` and CFN params. **`.tfstate` routinely holds plaintext secrets +
   resource attributes** - report `file:line`, **never** the value; verified/live = **High**
   (rotate; see `scanners.md`).

6. **Consolidate -> `.security/cloud-iac.md`**: resource -> exposure -> misconfig -> severity.
   Feed into the prioritized `.security/test-plan.md` (`scanners.md` step 4).

## Finding vs informational - severity by reachability
Rule: **reachability x impact; public exposure > internal**. A scanner "critical" on a resource
with no network reachability drops; a Medium on an internet-facing one rises (mirror `scanners.md`).

| Class -> severity | Examples |
|---|---|
| **Public exposure = High/Critical FINDING** | SG/NSG ingress `0.0.0.0/0` on admin/db ports; public S3/GCS/blob (`public-read`, `allUsers`); public IP / internet `LoadBalancer` / `NodePort`; RDS/DB publicly accessible; anonymous k8s API / `--anonymous-auth`; secret in `.tfstate` (rule 4) |
| **Broad privilege = High** | IAM `*:*` or wildcard principal; `AssumeRole` trust to `*`; `privileged`/`hostPath`/`hostPID` container; cluster-admin RBAC binding |
| **Internal-only = Medium/Low** | missing encryption-at-rest on a private resource; no access logging / flow logs; missing `securityContext` on internal pod; overly permissive internal SG |
| **Informational** | unpinned image/module versions; missing tags; style/best-practice; drift with no security impact |

## Boundaries (hard)
- **Read-only always.** No `terraform apply/destroy`, `kubectl apply/delete/edit`, `docker run` of
  untrusted images, or any cloud write API (rules 1, 6).
- **No resource creation/mutation/deletion**, no DoS, rate-limited (rules 1, 6).
- `kube-hunter` passive/remote only; no exploitation on shared clusters (rules 1, 8).
- Non-local cluster / registry / cloud account -> rule 2 gate + step-4 GATE.
- Secrets located, never exfiltrated (rule 4); cloud PII minimised + redacted (rule 8).

## Degradation
None installed -> auto-install common free (`pipx install checkov`; `trivy`/`grype`/`syft`/
`hadolint`/`dockle` via pkg). On failure -> manual manifest review (grep `0.0.0.0/0`,
`public-read`, `privileged`, `hostPath`, `"*"`, `PRIVATE KEY`) and mark this stage **partial**.
Never silently skip - say which steps ran.
