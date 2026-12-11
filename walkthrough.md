# AI Software Factory with BMAD — Walkthrough (EKS Terraform)

Use case: an AI-driven pipeline that turns a written **intent** into a reviewed, tested, documented **Terraform manifest for an EKS cluster with 3 node groups** and supporting AWS resources.

Repo: `bmad-ai-workshop` (`git@github.com:rutu-k/bmad-ai-workshop.git`). Integration branch: `feature-bmad`. Terraform is **plan-only** (no `apply`).

```
intent -> stories -> spec -> plan -> implementation -> tests -> review -> docs
 (you)    PO         Analyst   Architect  Dev           QA       Reviewer   Any agent
                     + PM
```

Every artifact lands via a **PR into `feature-bmad`**. Merging that PR is the human approval.

---

## 0. Things you are missing / must fix first

| # | Gap | Fix |
|---|-----|-----|
| 1 | The repo has **no `_bmad/` directory**. Every BMAD skill runs `_bmad/scripts/render_skill.py` and will `HALT` without it. | Step 1.3 below |
| 2 | `terraform` is not installed (only `uv` and `gh` are). | Step 1.1 |
| 3 | "Commit = approval" is not enforceable. Anyone can push. | Use PR merge + branch protection + CODEOWNERS (Step 2) |
| 4 | Your list has duplicate numbering (11/12 twice) and no explicit gate for **plans** and **tests**. | This guide uses 10 stages; plan and tests get a light gate (PR merge, 1 approval) |
| 5 | Nothing links artifacts together. | Front-matter IDs (Step 3) |
| 6 | No rejection/rework path. | Rework loop (Step 12) |
| 7 | E2E test skill assumes an app test harness; Terraform has none. | Use plan-only Go Terratest (fake creds, never apply), `checkov`, `tflint` (Step 9) |
| 8 | Remote state, cost, secrets, region/version pinning unspecified. | Put them in the intent (Step 4) |
| 9 | Context bleed between stages. | Start a **fresh agent session per stage** |
| 10 | Plan-only tests may need real AWS values (data sources). | Tests use fake creds and **fail fast**; fix by making the value a variable (Stage 6 policy) |

---

## 1. Prerequisites and setup

### 1.1 Tools

```bash
brew install checkov actionlint gh uv go
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
go install github.com/terraform-linters/tflint@latest
export PATH="$PATH:$(go env GOPATH)/bin"
terraform -version && tflint --version && checkov --version
gh auth login            # GitHub CLI
aws configure sso        # sandbox account; only needed for `terraform plan` with real data sources
```

### 1.2 Clone and enter repo

```bash
cd ~/personal/learning/genai/bmad-workshop/bmad-ai-workshop
git checkout main && git pull
```

### 1.3 Install BMAD runtime (`_bmad/`)

In your agent (Devin CLI / Desktop) from the repo root, prompt:

```
Use the bmad skill to set up BMad in this project. Install the core and method modules,
create _bmad/, and run the doctor/status check.
```

Verify:

```bash
ls _bmad/scripts/render_skill.py
```

Then smoke-test a skill:

```
Use bmad-agent-po. Just introduce yourself and list what you can do. Do not create files.
```

### 1.4 Project context (AGENTS.md rules for the factory)

Prompt:

```
Use bmad-project-context to add an AGENTS.md block with these factory rules:
- Artifact folders: intents/ stories/ specs/ plans/ tests/ reviews/ docs/ terraform/
- Naming: <NNN>-<slug>.md, with front-matter (id, type, status, source, approved_by)
- Never create an artifact for a stage unless its upstream artifact exists on feature-bmad
- Only write to the folder owned by the current stage
- Tests are Go Terratest, plan-only (InitAndPlan* only; never Apply/Destroy), fake credentials, no real AWS access
- Terraform: pin provider and module versions, no hardcoded secrets/account IDs, plan-only (never apply),
  run terraform fmt, validate, tflint and checkov before finishing
- Open PRs against feature-bmad only, from branch stage/<ID>-<stage>
```

Commit it (Step 2.4).

---

## 2. Branching model and gates

```
main
 └── feature-bmad                  <- integration branch for the whole experiment
      ├── stage/001-stories        <- PR -> feature-bmad (gate: human merges)
      ├── stage/001-spec
      ├── stage/001-plan
      ├── stage/001-impl
      ├── stage/001-tests
      ├── stage/001-review
      └── stage/001-docs
```

### 2.1 Create feature branch

```bash
git checkout -b feature-bmad main
git push -u origin feature-bmad
gh repo set-default rutu-k/bmad-ai-workshop
```

### 2.2 Scaffold folders (once)

```bash
git checkout -b stage/000-scaffold feature-bmad
for d in intents stories specs plans tests reviews docs terraform prompts; do mkdir -p $d && touch $d/.gitkeep; done
mkdir -p .github/workflows
```

### 2.3 CODEOWNERS and PR template

`.github/CODEOWNERS` (replace with your handle; this makes you the required approver for every artifact):

```
/intents/   @rutu-k
/stories/   @rutu-k
/specs/     @rutu-k
/plans/     @rutu-k
/terraform/ @rutu-k
/tests/     @rutu-k
/reviews/   @rutu-k
/docs/      @rutu-k
/.github/   @rutu-k
```

`.github/pull_request_template.md`:

```markdown
## Stage
- [ ] stories  - [ ] spec  - [ ] plan  - [ ] impl  - [ ] tests  - [ ] review  - [ ] docs

## Artifact ID
<!-- e.g. 001 -->

## Agent / skill used and prompt file
<!-- e.g. bmad-agent-po, prompts/02-stories.md -->

## Human checklist
- [ ] Reads correctly against the upstream artifact
- [ ] No scope added that is not in the intent
- [ ] I set status/approved_by in this PR (never on a downstream branch)
- [ ] I approve by merging
```

### 2.4 Gate-check workflow (automates "this PR only touches the right folder")

`.github/workflows/gate-check.yml`:

```yaml
name: gate-check
on:
  pull_request:
    branches: [feature-bmad]
jobs:
  gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - name: Branch name and folder match
        run: |
          set -euo pipefail
          BR="${GITHUB_HEAD_REF}"
          [[ "$BR" =~ ^stage/([0-9]{3})-(intent|stories|spec|plan|impl|tests|review|docs|scaffold)(-fix[0-9]+)?$ ]] || { echo "Bad branch name: $BR"; exit 1; }
          ID="${BASH_REMATCH[1]}"; STAGE="${BASH_REMATCH[2]}"
          case "$STAGE" in
            intent) DIR="intents/";; stories) DIR="stories/";; spec) DIR="specs/";; plan) DIR="plans/";;
            impl) DIR="terraform/";; tests) DIR="tests/";; review) DIR="reviews/";;
            docs) DIR="docs/";; scaffold) exit 0;;
          esac
          CHANGED=$(git diff --name-only origin/${GITHUB_BASE_REF}...HEAD)
          echo "$CHANGED"
          BAD=$(echo "$CHANGED" | grep -v "^$DIR" | grep -v '^\.github/' | grep -v '^_bmad-output/' || true)
          [ -z "$BAD" ] || { echo "Files outside $DIR:"; echo "$BAD"; exit 1; }
          # upstream artifact must already exist on the base branch
          up() { git ls-tree -r --name-only origin/${GITHUB_BASE_REF} | grep "^$1/$ID-" >/dev/null || { echo "Missing upstream $1/$ID-*"; exit 1; }; }
          has() { git ls-tree -r --name-only origin/${GITHUB_BASE_REF} | grep -E "$1" >/dev/null || { echo "Missing upstream: $2"; exit 1; }; }
          case "$STAGE" in
            stories) up intents;; spec) up stories;; plan) up specs;;
            impl) up plans;;
            tests) has '^terraform/.*\.tf$' "terraform/*.tf (merged implementation)";;
            review) has '^tests/terratest/go\.mod$' "tests/terratest (merged tests)";;
            docs) up reviews;;
          esac
      - name: Front-matter present on new markdown artifacts
        run: |
          for f in $(git diff --name-only --diff-filter=A origin/${GITHUB_BASE_REF}...HEAD | grep -E '^(stories|specs|plans|reviews)/.*\.md$'); do
            head -1 "$f" | grep -q '^---$' || { echo "$f missing front-matter"; exit 1; }
            grep -qE '^id:' "$f" || { echo "$f missing id"; exit 1; }
          done
```

### 2.5 Terraform CI

`.github/workflows/terraform-ci.yml`:

```yaml
name: terraform-ci
on:
  pull_request:
    branches: [feature-bmad, main]
    paths: ['terraform/**', 'tests/**']
jobs:
  terratest:
    runs-on: ubuntu-latest
    env:
      AWS_ACCESS_KEY_ID: fake
      AWS_SECRET_ACCESS_KEY: fake
      AWS_EC2_METADATA_DISABLED: "true"
    steps:
      - uses: actions/checkout@v4
      - name: Detect Go tests
        id: has
        run: |
          if [ -f tests/terratest/go.mod ]; then echo "ok=true" >> "$GITHUB_OUTPUT"; else echo "No tests/terratest yet - skipping"; fi
      - uses: hashicorp/setup-terraform@v3
        if: steps.has.outputs.ok == 'true'
        with: { terraform_version: 1.9.8, terraform_wrapper: false }
      - uses: actions/setup-go@v5
        if: steps.has.outputs.ok == 'true'
        with: { go-version: '1.22', cache-dependency-path: tests/terratest/go.sum }
      - name: Guard - plan-only
        if: steps.has.outputs.ok == 'true'
        run: "! grep -RnE 'InitAndApply|terraform\\.Apply|ApplyAndIdempotent|Destroy' tests/terratest --include=*.go"
      - name: Terratest (plan-only, fake creds)
        if: steps.has.outputs.ok == 'true'
        working-directory: tests/terratest
        run: go test -v -timeout 20m ./...
  tf:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Detect Terraform code
        id: has
        run: |
          if ls terraform/*.tf >/dev/null 2>&1; then echo "ok=true" >> "$GITHUB_OUTPUT"; else echo "No terraform/*.tf yet - skipping"; fi
      - uses: hashicorp/setup-terraform@v3
        if: steps.has.outputs.ok == 'true'
        with: { terraform_version: 1.9.8 }
      - uses: terraform-linters/setup-tflint@v4
        if: steps.has.outputs.ok == 'true'
      - name: fmt, validate, tflint
        if: steps.has.outputs.ok == 'true'
        working-directory: terraform
        run: |
          terraform fmt -check -recursive
          terraform init -backend=false
          terraform validate
          tflint --init && tflint
      - uses: bridgecrewio/checkov-action@v12
        if: steps.has.outputs.ok == 'true'
        with: { directory: terraform, framework: terraform, soft_fail: false }
```

Both jobs report success (skipped steps) until the code exists, so they can safely become required checks later. This is why the first scaffold PR must not fail on a missing `tests/terratest`.

> Plan against real AWS needs credentials (OIDC role). CI runs `validate`, scanners and plan-only Terratest with fake credentials; run `terraform plan` locally.

### 2.6 Branch protection on `feature-bmad`

```bash
gh api -X PUT repos/rutu-k/bmad-ai-workshop/branches/feature-bmad/protection \
  --input - <<'EOF'
{
  "required_status_checks": { "strict": true, "contexts": ["gate"] },
  "enforce_admins": false,
  "required_pull_request_reviews": { "required_approving_review_count": 0, "require_code_owner_reviews": false },
  "restrictions": null
}
EOF
```

**Solo demo:** GitHub does not count an author's approval of their own PR, so requiring approvals or code-owner review would block you forever. That is why the command above uses `0` approvals and `require_code_owner_reviews: false`. Your gate is then: (1) required CI checks are green (enforced), (2) you read the PR diff, (3) you click merge yourself (`gh pr merge --squash --delete-branch`); agents never merge.

`contexts` is the list of CI check names that must pass before merge. Start with `["gate"]` (the job in `gate-check.yml`). The `tf` and `terratest` checks (job names in `terraform-ci.yml`) can only be added after that workflow has run once. Confirm real names with `gh pr checks <PR-number>`.

Order of operations:

1. Merge the scaffold PR (2.7) first, so the workflows exist on `feature-bmad`.
2. Apply the protection command above (`contexts: ["gate"]`).
3. Run the intent, stories, spec and plan stages.
4. Before the implementation PR, once `terraform-ci` has run, add the checks:

```bash
gh api -X PUT repos/rutu-k/bmad-ai-workshop/branches/feature-bmad/protection --input - <<'EOF'
{
  "required_status_checks": { "strict": true, "contexts": ["gate", "tf", "terratest"] },
  "enforce_admins": false,
  "required_pull_request_reviews": { "required_approving_review_count": 0, "require_code_owner_reviews": false },
  "restrictions": null
}
EOF
```

Pitfall: a required check that never runs (because of the `paths:` filter in `terraform-ci.yml`) leaves the PR waiting forever, e.g. on a docs-only PR. Either remove the `paths:` filter or accept that only terraform/tests PRs are mergeable once `tf`/`terratest` are required (docs and review PRs would block). Simplest for the demo: remove `paths:`.

### 2.7 Commit scaffold

```bash
git add -A
git commit -m "chore: scaffold AI software factory"
git push -u origin stage/000-scaffold
gh pr create --base feature-bmad --title "scaffold" --body "factory scaffold"
```

Merge it (bootstrap needs workflows on the base branch; if protection blocks you, apply protection after this first merge).

---

## 3. Artifact conventions

Front-matter at the top of every markdown artifact:

```yaml
---
id: "001"
type: story          # intent | story | spec | plan | review | doc
status: draft        # draft -> approved (set by merge)
source: intents/001-eks-cluster.md
agent: bmad-agent-po
---
```

Files: `intents/001-eks-cluster.md`, `stories/001-s1-network.md`, `specs/001-eks-cluster.md`, `plans/001-eks-cluster.md`, `terraform/*`, `tests/terratest/*_test.go`, `reviews/001-eks-cluster.md`, `docs/001-*.md`.

Per-stage routine (used in every step below):

```bash
git checkout feature-bmad && git pull
git checkout -b stage/001-<stage>
# --- run the agent prompt in a FRESH session ---
git add -A && git commit -m "<stage>: 001 eks cluster"
git push -u origin stage/001-<stage>
gh pr create --base feature-bmad --title "<stage>: 001" --fill
# human reviews the diff, then:
gh pr merge --squash --delete-branch
```

---

## 4. Stage 1 — Intent (you)

```bash
git checkout feature-bmad && git pull && git checkout -b stage/001-intent
```

`intents/001-eks-cluster.md`:

```markdown
---
id: "001"
type: intent
status: approved
---
# Intent: Production-style EKS cluster via Terraform

## Goal
A Terraform configuration that creates an Amazon EKS cluster with 3 managed node groups
and all supporting AWS resources.

## Constraints
- Region: ap-south-1 (variable), 3 AZs
- Kubernetes version: 1.35 minimum (variable, default 1.35, validation >= 1.35). Prefer the newest EKS
  standard-support version; 1.35 standard support ends 2027-03-27 (check the EKS release calendar)
- Add-on versions (vpc-cni, coredns, kube-proxy, aws-ebs-csi-driver) must be the default/latest versions compatible
  with the chosen Kubernetes version, pinned via variables. Source: AWS docs add-on tables; a human confirms with the
  read-only `aws eks describe-addon-versions --kubernetes-version <v> --addon-name <a>`
- Terraform >= 1.9, AWS provider ~> 5.x, pinned
- Prefer terraform-aws-modules (vpc, eks) pinned to exact versions
- Remote state: S3 backend with locking (backend block documented, not applied)
- No secrets or account IDs in code

## Required resources
- VPC: 3 public + 3 private subnets, NAT gateway, tags for ELB discovery
- EKS control plane: private + restricted public endpoint, KMS secrets encryption, control-plane logging
- Node groups: (1) system (on-demand, tainted, small), (2) general (on-demand, autoscaling),
  (3) spot (mixed instance types, labelled workload=batch)
- IAM: cluster/node roles, OIDC provider, IRSA roles for VPC CNI, EBS CSI, cluster-autoscaler (or Karpenter-ready)
- Add-ons: vpc-cni, coredns, kube-proxy, aws-ebs-csi-driver
- Security: IMDSv2 required, encrypted EBS, least-privilege IAM, security groups minimal

## Non-goals
- No `terraform apply`, no workload deployment, no CI/CD for apps

## Acceptance
- fmt, validate, tflint, checkov (no HIGH) and plan-only Terratest pass
- `terraform plan` succeeds in sandbox account with example tfvars
```

```bash
git add -A && git commit -m "intent: 001 eks cluster" && git push -u origin stage/001-intent
gh pr create --base feature-bmad --fill && gh pr merge --squash --delete-branch
```

---

## 5. Stage 2 — Stories (Product Owner: Sofia)

Fresh session. First sync and create the stage branch (the previous stage's PR must already be merged):

```bash
git checkout feature-bmad && git pull
ls intents/001-*          # approved upstream artifact must exist
git checkout -b stage/001-stories
```

**Prompt:**

```
Use bmad-agent-po (Sofia).
Input: intents/001-eks-cluster.md
Break this intent into 3-6 independently reviewable stories (e.g. network, control plane + encryption,
node groups, IAM/IRSA + add-ons, observability/security hardening).
Write each as stories/001-s<N>-<slug>.md with front-matter (id: "001-s<N>", type: story, status: draft,
source: intents/001-eks-cluster.md), user-value statement, acceptance criteria (testable), dependencies, and out-of-scope.
Kubernetes version and add-on version requirements come from the intent (>= 1.35); do not default to older versions.
Write ONLY under stories/ (plus BMAD's _bmad-output/ working files). Do not write code. Do not create specs.
```

Review, then PR and merge. **Merge = stories approved.**

---

## 6. Stage 3 — Spec (Analyst Mary, then PM John)

Fresh session. First sync and create the stage branch (the previous stage's PR must already be merged):

```bash
git checkout feature-bmad && git pull
ls stories/001-*          # approved upstream artifact must exist
git checkout -b stage/001-spec
```

**Prompt:**

```
Run two roles sequentially on story set stories/001-s*.md and intents/001-eks-cluster.md.
1) Use bmad-agent-analyst (Mary): assumptions, risks, cost drivers, security/compliance requirements,
   open questions. Resolve open questions by asking me, do not guess.
2) Use bmad-agent-pm (John): consolidate into a single spec at specs/001-eks-cluster.md with:
   requirements (numbered, testable, FR/NFR), traceability table story -> requirement,
   acceptance criteria, assumptions, out-of-scope.
Kubernetes version (>= 1.35) and add-on compatibility requirements come from the intent; do not default to older versions.
Write ONLY under specs/ (plus BMAD's _bmad-output/ working files). No architecture decisions beyond requirements.
```

Alternative: `bmad-party-mode` with Mary + John for a discussion first. PR and merge. **Merge = spec approved.**

---

## 7. Stage 4 — Plan (Architect: Winston)

Fresh session. First sync and create the stage branch (the previous stage's PR must already be merged):

```bash
git checkout feature-bmad && git pull
ls specs/001-*            # approved upstream artifact must exist
git checkout -b stage/001-plan
```

**Prompt:**

```
Use bmad-agent-architect (Winston).
Input: specs/001-eks-cluster.md
Produce plans/001-eks-cluster.md: Terraform architecture and implementation plan including
- file/module layout under terraform/
- VPC/subnet CIDR design, NAT strategy, tagging
- EKS config (endpoint access, KMS, logging, addons, access entries/aws-auth)
- node group design for the 3 groups (instance types, scaling, taints/labels, spot strategy)
- IAM/IRSA matrix with least-privilege policies
- state backend and variable/outputs contract
- security controls mapped to checkov checks, cost estimate range, risks
- testability for plan-only Terratest: region, azs and CIDRs as variables (no live data sources where avoidable,
  e.g. no aws_availability_zones lookup), provider config isolated in providers.tf so tests can override it,
  backend isolated in backend.tf
- version compatibility table: Kubernetes version (default 1.35, validation >= 1.35) and, for each add-on
  (vpc-cni, coredns, kube-proxy, aws-ebs-csi-driver), the pinned default version compatible with it, its source
  (AWS docs table) and a human verification task (`aws eks describe-addon-versions`); mark unverified versions
- ordered implementation tasks mapped to requirement IDs
- ADRs for key decisions (module vs raw resources, spot, endpoint access)
Write ONLY under plans/ (plus BMAD's _bmad-output/ working files).
```

PR, review, merge (light gate).

---

## 8. Stage 5 — Implementation (Developer: Amelia)

Fresh session. First sync and create the stage branch (the previous stage's PR must already be merged):

```bash
git checkout feature-bmad && git pull
ls plans/001-*            # approved upstream artifact must exist
git checkout -b stage/001-impl
```

**Prompt:**

```
Use bmad-agent-dev (Amelia), build workflow (bmad-build).
Input: plans/001-eks-cluster.md and specs/001-eks-cluster.md
Implement the Terraform under terraform/ exactly per the plan:
versions.tf, providers.tf, backend.tf (commented example), variables.tf, locals.tf, vpc.tf, kms.tf, eks.tf,
nodegroups.tf, iam.tf, addons.tf, outputs.tf, terraform.tfvars.example, README stub.
Rules: pin versions, no secrets/account IDs, variables with descriptions and validation, tags on everything.
Verify locally and show output of: terraform fmt -recursive, terraform init -backend=false, terraform validate, tflint, checkov -d terraform.
Use the plan's version compatibility table for the Kubernetes version and add-on versions; do not invent versions,
and flag any unverified version in terraform/README.md.
Never run terraform apply. Write ONLY under terraform/ (plus BMAD's _bmad-output/ build plan, which the build
workflow writes there; it is committed with this stage).
```

Local verification you run yourself:

```bash
cd terraform
terraform fmt -check -recursive
terraform init -backend=false && terraform validate
tflint --init && tflint
cd ..
# checkov exactly as CI runs it (same Linux container and version as the GitHub Action):
docker run --rm --user 0 -v "$PWD":/github/workspace -w /github/workspace --entrypoint checkov \
  ghcr.io/bridgecrewio/checkov:3.4.14 -d terraform --framework terraform
# optional, needs AWS creds:
cd terraform && terraform init && terraform plan -var-file=terraform.tfvars.example -out=plan.out
```

**Local vs CI parity for checkov:** a macOS `checkov -d .` and the CI container can disagree (we saw 319 passed / 0 failed locally vs 402 passed / 2 failed in CI) because module graphs resolve differently on Linux. Treat the container result as authoritative, run it locally with the docker command above, and keep the exceptions (with justification) in `terraform/.checkov.yaml`, which both local runs and the action read. Keep the image tag equal to the version in the CI log (`ghcr.io/bridgecrewio/checkov:<version>`).

Do not commit `plan.out`, `.terraform/`, or `*.tfstate` — add to `.gitignore` first:

```bash
printf ".terraform/\n*.tfstate*\nplan.out\n*.tfvars\n!terraform.tfvars.example\n" >> .gitignore
```

PR (CI runs terraform-ci), review diff, merge. **Merge = implementation approved (human gate).**

---

## 9. Stage 6 — Tests (QA: bmad-qa-generate-e2e-tests)

Fresh session. First sync and create the stage branch (the previous stage's PR must already be merged):

```bash
git checkout feature-bmad && git pull
ls terraform/*.tf         # approved implementation must exist
git checkout -b stage/001-tests
```

**Prompt:**

```
Use bmad-qa-generate-e2e-tests on the implementation in terraform/ and spec specs/001-eks-cluster.md.
There is no app test harness: write Go Terratest tests that are PLAN-ONLY. Create under tests/terratest/:
- go.mod (terratest + testify, pinned), helpers_test.go, eks_plan_test.go, negative_test.go
- testdata/plan.tfvars (explicit azs, region, CIDRs; no real account data)
- testdata/providers_override.tf: aws provider with skip_credentials_validation, skip_requesting_account_id,
  skip_metadata_api_check, skip_region_validation = true and fake access_key/secret_key
- README.md: how to run, and a table mapping each test to a requirement ID
Rules:
- Copy terraform/ to a temp dir (test_structure.CopyTerraformFolderToTemp), drop providers_override.tf into it,
  and run ONLY terraform.InitAndPlanAndReturnStruct / InitAndPlanE with `-backend=false`
  (InitAndApply, Apply, ApplyAndIdempotent, Destroy are FORBIDDEN).
- Set EnvVars AWS_ACCESS_KEY_ID=fake, AWS_SECRET_ACCESS_KEY=fake, AWS_EC2_METADATA_DISABLED=true.
- Assert the cluster version is >= 1.35 and that each add-on version equals the pinned value from the plan's
  version compatibility table; a negative test must reject a Kubernetes version < 1.35.
- Assert on plan.ResourcePlannedValuesMap / RawPlan.ResourceChanges: exactly 3 managed node groups with expected
  scaling, taints, labels and capacity types (ON_DEMAND/SPOT); endpoint access config; KMS secrets encryption and
  key rotation; control-plane log types; IMDSv2 (http_tokens=required); encrypted EBS; 3 private + 3 public subnets;
  NAT gateway; OIDC provider; IRSA roles; add-ons present; required tags.
- Negative tests: invalid variable values (bad CIDR, even number of AZs, unsupported k8s version) make InitAndPlanE fail.
- Annotate each test with its requirement ID. Do not modify terraform/ ; report defects instead of fixing them.
If plan fails because a data source or value needs live AWS (e.g. aws_caller_identity), LET THE TEST FAIL and report it
as a testability defect against plan/implementation (suggest making the value an input variable).
No stubs, no emulators, no real credentials.
```

Skeleton the agent should produce (for you to sanity-check):

```go
package test

import (
	"testing"

	"github.com/gruntwork-io/terratest/modules/files"
	"github.com/gruntwork-io/terratest/modules/terraform"
	test_structure "github.com/gruntwork-io/terratest/modules/test-structure"
	"github.com/stretchr/testify/require"
)

func planOpts(t *testing.T, vars map[string]interface{}) *terraform.Options {
	tmp := test_structure.CopyTerraformFolderToTemp(t, "../..", "terraform")
	require.NoError(t, files.CopyFile("testdata/providers_override.tf", tmp+"/providers_override.tf"))
	return terraform.WithDefaultRetryableErrors(t, &terraform.Options{
		TerraformDir: tmp,
		VarFiles:     []string{"../../tests/terratest/testdata/plan.tfvars"},
		Vars:         vars,
		PlanFilePath: tmp + "/plan.out",
		InitArgs:     []string{"-backend=false"},
		EnvVars: map[string]string{
			"AWS_ACCESS_KEY_ID": "fake", "AWS_SECRET_ACCESS_KEY": "fake",
			"AWS_EC2_METADATA_DISABLED": "true",
		},
	})
}

// REQ-NG-01: exactly three managed node groups
func TestThreeNodeGroups(t *testing.T) {
	plan := terraform.InitAndPlanAndReturnStruct(t, planOpts(t, nil))
	n := 0
	for _, rc := range plan.RawPlan.ResourceChanges {
		if rc.Type == "aws_eks_node_group" {
			n++
		}
	}
	require.Equal(t, 3, n)
}

// REQ-VAL-01: invalid input rejected at plan time
func TestRejectsBadCidr(t *testing.T) {
	_, err := terraform.InitAndPlanE(t, planOpts(t, map[string]interface{}{"vpc_cidr": "not-a-cidr"}))
	require.Error(t, err)
}
```

> Adjust `VarFiles` path to the temp dir, and the resource addresses to what the module actually produces
> (terraform-aws-modules/eks nests node groups under `module.eks.module.eks_managed_node_group[...]`).

Run (no real AWS access needed):

```bash
cd tests/terratest
go mod tidy
AWS_ACCESS_KEY_ID=fake AWS_SECRET_ACCESS_KEY=fake AWS_EC2_METADATA_DISABLED=true \
  go test -v -timeout 20m ./...
```

Prove it is offline/plan-only: run once with the network blocked or `AWS_ACCESS_KEY_ID` unset and confirm it still passes, and guard against apply:

```bash
! grep -RnE "InitAndApply|terraform\.Apply|ApplyAndIdempotent|Destroy" tests/terratest --include=*.go
```

**Fail-fast policy:** `plan` evaluates data sources, and modules like `terraform-aws-modules/eks` may use
`aws_caller_identity`/`aws_availability_zones`, which call AWS. We do NOT work around this with stubs, emulators or real
credentials. If the plan needs a real AWS value, the Terratest run FAILS, and that failure is a finding: route it back to
the implementation (or plan) stage and make the value an input variable (e.g. `azs`, `account_id`).

Optional complement for pure unit-level assertions only (never to mask a failing plan): `terraform test` with
`mock_provider "aws" {}`, files in `terraform/tests/*.tftest.hcl`, run `terraform -chdir=terraform test`.

PR and merge.

---

## 10. Stage 7 — Review (bmad-code-review)

Fresh session. First sync and create the stage branch (the previous stage's PR must already be merged):

```bash
git checkout feature-bmad && git pull
ls tests/terratest        # approved tests must exist
git checkout -b stage/001-review
```

**Prompt:**

```
Use bmad-code-review on branch feature-bmad: terraform/ implementation and tests/.
Review against specs/001-eks-cluster.md and plans/001-eks-cluster.md. Cover:
1) Correctness and spec/plan conformance (requirement-by-requirement table)
2) Test quality and coverage gaps
3) Security: IAM least privilege, public endpoint exposure, KMS, SG rules, IMDSv2, logging, secrets, supply-chain pins
4) Cost, reliability (AZ spread, PDB/addons), maintainability
Output reviews/001-eks-cluster.md with front-matter, findings sorted by severity (blocker/major/minor),
file:line references, recommended fixes, and a final verdict: APPROVE or CHANGES REQUESTED.
Write ONLY under reviews/ (plus BMAD's _bmad-output/ working files). Do not edit code.
```

PR and merge. **Merge = review accepted (human gate).** If verdict is *CHANGES REQUESTED* go to Step 12.

---

## 11. Stage 8 — Documentation

Fresh session. First sync and create the stage branch (the previous stage's PR must already be merged):

```bash
git checkout feature-bmad && git pull
ls reviews/001-*          # approved review must exist
git checkout -b stage/001-docs
```

**Prompt:**

```
Use bmad-agent-analyst (Mary) with bmad-facilitate to write documentation for the EKS Terraform module.
Inputs: specs/, plans/, terraform/, tests/, reviews/.
Produce under docs/: 001-README.md (overview, prerequisites, usage, example tfvars, how to plan),
001-architecture.md (mermaid diagram of VPC/EKS/node groups/IAM), 001-variables-outputs.md (tables),
001-runbook.md (upgrade, scale node groups, rotate, destroy procedure, troubleshooting),
001-security-and-cost.md (controls, accepted risks from review, cost drivers).
Write ONLY under docs/ (plus BMAD's _bmad-output/ working files). Do not claim anything that is not in the code.
```

PR and merge.

### 11.1 Final: feature-bmad -> main

```bash
gh pr create --base main --head feature-bmad --title "AI factory: EKS Terraform (001)" \
  --body "All stages merged via PRs: intent, stories, spec, plan, impl, tests, review, docs"
```

Optional wrap-up: `Use bmad-retrospective on epic 001 to produce lessons learned.`

---

## 12. Rework loop (when a gate rejects)

1. Reviewer finds blockers in `reviews/001-*.md` (or you reject any PR).
2. For code problems: new branch `stage/001-impl-fix1` — but the gate-check regex only accepts `stage/NNN-stage`; either extend the regex to allow `-fixN` or reuse `stage/001-impl` after deletion.
3. Prompt: `Use bmad-agent-dev. Fix only the findings F1..Fn from reviews/001-eks-cluster.md. Re-run all checks. Do not change anything else.`
4. Re-run tests stage, then review again (`reviews/001-eks-cluster-r2.md`).
5. If a plan-only Terratest fails because a real AWS value is required, treat it as a testability defect: go back to the implementation stage (or plan stage if the design needs it) and make that value an input variable, then re-run tests.
6. If the root cause is upstream (spec/plan wrong), fix upstream first via a new PR to that folder, then redo downstream stages.
7. Changing a value that appears in several artifacts (e.g. Kubernetes 1.31 -> 1.35) takes one small PR per folder, because the gate allows one folder per PR: `stage/001-intent-fix1`, `stage/001-stories-fix1`, `stage/001-spec-fix1`, `stage/001-plan-fix1`. Run the owning agent with a narrow prompt ("change only the Kubernetes version to 1.35 and the add-on versions that depend on it").

### 12.1 Approving an artifact

Approval is the human setting `status` (e.g. `approved` or `ready-for-dev`) and `approved_by` in the front-matter **inside the same stage PR, before you merge it** (or in a tiny `stage/001-<stage>-fix1` PR). Never make the approval commit on a downstream branch: it drags the upstream folder into that PR's diff and the gate (correctly) fails with "Files outside ...".

### 12.2 Recovering a PR that contains an upstream approval commit

Example: `stage/001-impl` contains `1d1ede5 plans: approve 001 eks cluster plan`, which was never merged to `feature-bmad`.

```bash
# 1) land the approval as its own PR (only plans/ is touched, so the gate passes)
git checkout feature-bmad && git pull
git checkout -b stage/001-plan-fix1
git cherry-pick 1d1ede5
git push -u origin stage/001-plan-fix1
gh pr create --base feature-bmad --fill      # review, then merge

# 2) rebase the impl branch; the duplicate commit drops out
git checkout stage/001-impl
git fetch origin && git rebase origin/feature-bmad
git push --force-with-lease                  # rewrites history of YOUR stage branch only
```

### 12.3 `_bmad-output/`

BMAD workflows write their working files (for example the build plan from `bmad-build`) to `_bmad-output/` (`output_folder` in `_bmad/config.toml`). The gate therefore ignores `_bmad-output/` for every stage. Commit it with the stage for traceability; it is not an approval artifact.

Definition of done per stage: artifact in correct folder, front-matter valid, CI green, human merged.

---

## 13. Stage chaining quick reference

| Stage | Branch | Agent / skill | Writes to | Gate |
|-------|--------|---------------|-----------|------|
| Intent | `stage/001-intent` | you | `intents/` | self-merge |
| Stories | `stage/001-stories` | bmad-agent-po | `stories/` | PR merge (human) |
| Spec | `stage/001-spec` | bmad-agent-analyst + bmad-agent-pm | `specs/` | PR merge (human) |
| Plan | `stage/001-plan` | bmad-agent-architect | `plans/` | PR merge (light) |
| Impl | `stage/001-impl` | bmad-agent-dev / bmad-build | `terraform/` | CI + PR merge (human) |
| Tests | `stage/001-tests` | bmad-qa-generate-e2e-tests (Terratest, plan-only) | `tests/` | CI + PR merge (light) |
| Review | `stage/001-review` | bmad-code-review | `reviews/` | PR merge (human) |
| Docs | `stage/001-docs` | any BMAD agent | `docs/` | PR merge |

---

## 14. Safety and cost notes

- Never run `terraform apply` in this experiment. If you later want to: use a sandbox AWS account, set a budget alert, and run `terraform destroy` afterwards (EKS + 3 node groups + NAT ≈ several USD/day).
- Never commit state, plans, or tfvars with real values.
- Use short-lived SSO credentials locally; if adding `plan` in CI use GitHub OIDC to a read-only role, not static keys.
- Agents must not self-merge. Keep the human on the "merge" button.

## 15. Next steps to make it a real "factory"

- Trigger the next stage automatically when a PR merges (GitHub Actions on `push` to `feature-bmad` that opens an issue/branch or launches a cloud agent session via `bmad-build-auto`), keeping human merge gates.
- Add `infracost` for cost estimates on PRs and Conftest/OPA for policy-as-code.
- Add `terraform-docs` to auto-generate the variables/outputs tables.
- Record prompts used in each PR (the PR template field) for auditability.
