# Veracode Scripts

> **Community tools.** Not official Veracode products and not covered by Veracode Technical Support. Each tool lives in its own repository with its own README, issues and releases. Use at your own discretion.

This is a catalog of community scripts that help you roll out, extend and report on Veracode: GitHub, GitLab, Bitbucket and Jenkins integration, findings exports, SBOM/VEX, and tenant administration. Tools are grouped by job, and each entry lists what it needs to run.

## Find a tool

| I want to... | Use |
|---|---|
| Roll out the Veracode GitHub Workflow Integration to many GitHub orgs | [Workflow-App-Bulk-Enterprise-Integration](https://github.com/ancient-cthulhu/Workflow-App-Bulk-Enterprise-Integration), then the [rollout guide](docs/github-workflow-integration.md) |
| Stop SAST/SCA/IaC scans running on repos where they don't apply | [Workflow-App-per-Lang-Override](https://github.com/ancient-cthulhu/Workflow-App-per-Lang-Override) |
| Trigger the first (or a fresh) scan across every repo | [Workflow-App-Bulk-Scan-Trigger](https://github.com/ancient-cthulhu/Workflow-App-Bulk-Scan-Trigger) (GitHub), [GitLab-Workflow-App-Bulk-Scan-Trigger](https://github.com/ancient-cthulhu/GitLab-Workflow-App-Bulk-Scan-Trigger) (GitLab) |
| Keep each org's `veracode` repo up to date with Veracode's releases | [Workflow-App-Upstream-Sync](https://github.com/ancient-cthulhu/Workflow-App-Upstream-Sync) |
| Fail PRs on SCA or IaC/Secrets findings at or above a severity | [Workflow-App-PR-Break-on-Severity](https://github.com/ancient-cthulhu/Workflow-App-PR-Break-on-Severity) |
| Post a PDF findings report on each PR | [Workflow-App-PDF-Report-Helper](https://github.com/ancient-cthulhu/Workflow-App-PDF-Report-Helper) |
| Add Veracode scans to repos' own GitHub Actions workflows | [Veracode-Pipeline-Inject](https://github.com/ancient-cthulhu/Veracode-Pipeline-Inject) |
| Copy a working pipeline for GitHub, GitLab, Bitbucket, Azure DevOps, AWS or Jenkins | [pipeline-examples](https://github.com/ancient-cthulhu/pipeline-examples) |
| Gate Pipeline Scan on new findings only | [Veracode-baseline-and-mitigation-management-for-pipeline-scans](https://github.com/ancient-cthulhu/Veracode-baseline-and-mitigation-management-for-pipeline-scans) |
| Show findings inline in Bitbucket PRs | [Veracode-Bitbucket-Code-Insights](https://github.com/ancient-cthulhu/Veracode-Bitbucket-Code-Insights) |
| Scan every repo in a GitHub org from Jenkins | [Veracode-Jenkins-Bulk-Integration](https://github.com/ancient-cthulhu/Veracode-Jenkins-Bulk-Integration) |
| Export every finding to one CSV | [Veracode-All-Findings-Extract](https://github.com/ancient-cthulhu/Veracode-All-Findings-Extract) |
| See which apps got better or worse since their last scan | [Veracode-Simple-Scan-Compare](https://github.com/ancient-cthulhu/Veracode-Simple-Scan-Compare) |
| Find out why SAST scans are missing modules or are poorly packaged | [bulk-scan-health-py](https://github.com/ancient-cthulhu/bulk-scan-health-py) |
| Hand each team its container/IaC/secrets findings | [Veracode-IaC-Extract](https://github.com/ancient-cthulhu/Veracode-IaC-Extract), [Veracode-IaC-Mitigation-Tracker](https://github.com/ancient-cthulhu/Veracode-IaC-Mitigation-Tracker) |
| Produce an SBOM, trim it, and publish VEX | [Veracode-Platform-SBOM-Fetcher](https://github.com/ancient-cthulhu/Veracode-Platform-SBOM-Fetcher) → [Veracode-SBOM-Trim](https://github.com/ancient-cthulhu/Veracode-SBOM-Trim) → [Veracode-VEX-Generator](https://github.com/ancient-cthulhu/Veracode-VEX-Generator) |
| Link SCA agent projects to application profiles | [Veracode-SCA-Project-Auto-Linker](https://github.com/ancient-cthulhu/Veracode-SCA-Project-Auto-Linker) |
| Bulk-manage teams, users, roles and business units | [Veracode-Admin-Manager](https://github.com/ancient-cthulhu/Veracode-Admin-Manager) |
| Produce access-control evidence for an audit | [veracode-tenant-audit](https://github.com/ancient-cthulhu/veracode-tenant-audit) |

## Before you start

- **Python.** Most tools need Python 3.9+. Workflow-App-Upstream-Sync, Bitbucket Code Insights, the Portfolio Report and the SCA Risk Report need 3.10+, and bulk-scan-health-py needs 3.11+. Use one virtual environment per tool: `python -m venv .venv`, then `pip install -r requirements.txt` inside the tool's repo.
- **Veracode credentials.** Use HMAC API credentials, either as `VERACODE_API_ID` / `VERACODE_API_KEY` environment variables or in `~/.veracode/credentials`. Many tools also accept `VERACODE_API_KEY_ID` / `VERACODE_API_KEY_SECRET`. Check each README for the exact names it reads. No tool accepts credentials as command-line arguments.
- **Account type matters.** Most reporting tools work with an API service account. The SCA agent APIs and the Workflow Integration setup need a **human user** account (see the Needs column).
- **Region.** Most tools detect US or EU from the API ID. FedRAMP is not supported by Workflow-App-Bulk-Enterprise-Integration or bulk-scan-health-py, and is a manual setting elsewhere.
- **Dry run first.** Every tool that writes to GitHub, GitLab or Veracode supports a dry run or preview mode. Most write a CSV/JSON audit trail of what changed.

## Catalog

### GitHub Workflow Integration: rollout and upkeep

These tools set up and maintain the [Veracode GitHub Workflow Integration](https://docs.veracode.com/r/GitHub_Workflow_Integration_for_Repo_Scanning) (the `veracode` repo plus the Veracode Workflow App) across many orgs. Run them in this order. Commands for each step are in the [rollout guide](docs/github-workflow-integration.md).

| Step | Tool | What it does | Needs |
|---|---|---|---|
| 1 | [Workflow-App-Bulk-Enterprise-Integration](https://github.com/ancient-cthulhu/Workflow-App-Bulk-Enterprise-Integration) | Per org: creates the `veracode` repo, Veracode teams, the SCA workspace and agent, and the org secrets, then links teams to workspaces. It also writes per-org install links for the Workflow App (installed by hand). Idempotent and resumable. | Classic GitHub PAT from an org owner. A **human** Veracode Administrator plus an API service account. git 2.31+. |
| 2 | [Workflow-App-per-Lang-Override](https://github.com/ancient-cthulhu/Workflow-App-per-Lang-Override) | Detects the languages, manifests and IaC files in each repo, then opens a PR with a minimal `veracode.yml` that turns off scans that can't apply. It can also pick a Windows runner for .NET. | GitHub token or `gh auth login`. Standard library only. |
| 3 | [Workflow-App-Bulk-Scan-Trigger](https://github.com/ancient-cthulhu/Workflow-App-Bulk-Scan-Trigger) | Opens a trigger issue in each repo so the Workflow App starts a scan. Paced and de-duplicated. It can skip repos scanned in the last N days or that already have an app profile. | `gh` CLI v2+ and a PAT (not the Actions `GITHUB_TOKEN`). Veracode credentials only for `--veracode-skip-existing`. |
| 4 | [Workflow-App-Upstream-Sync](https://github.com/ancient-cthulhu/Workflow-App-Upstream-Sync) | Opens one PR per org that updates the `veracode` repo to the latest [veracode/github-actions-integration](https://github.com/veracode/github-actions-integration). Files you edited keep your changes. It also checks for missing secrets and blocked actions. | Fine-grained PAT: Contents, Pull requests and Workflows read/write on the `veracode` repos. git. |

### GitHub Workflow Integration: add-ons

Both are overlays: you copy their files into each org's `veracode` repo, and application repos don't change.

| Tool | What it does | Needs |
|---|---|---|
| [Workflow-App-PR-Break-on-Severity](https://github.com/ancient-cthulhu/Workflow-App-PR-Break-on-Severity) | Fails agent-based SCA and IaC/Secrets jobs when a finding is at or above `break_build_severity_threshold` in `veracode.yml`, and adds a severity table to the job summary. | The existing integration secrets. Python 3.8+ on the runner. |
| [Workflow-App-PDF-Report-Helper](https://github.com/ancient-cthulhu/Workflow-App-PDF-Report-Helper) | Posts one PR comment with a PDF: an executive summary plus every SAST, SCA and IaC/Secrets finding with its location and fix guidance. It never fails a build. | No new secrets (uses the token the integration already receives). Standard library only. |

### CI pipelines

| Tool | What it does | Needs |
|---|---|---|
| [Veracode-Pipeline-Inject](https://github.com/ancient-cthulhu/Veracode-Pipeline-Inject) | Picks the scans that fit each repo and adds SAST, SCA and IaC/Secrets jobs to its existing GitHub Actions workflow on a new branch. It checks that the original jobs are unchanged, and `--remove` undoes the change. Works on one file or a whole org. | GitHub token with the `workflow` scope. Repo secrets `VERACODE_API_ID`, `VERACODE_API_KEY` and `SRCCLR_API_TOKEN` (for SCA). |
| [pipeline-examples](https://github.com/ancient-cthulhu/pipeline-examples) | Reference pipelines for GitHub Actions, GitLab, Bitbucket, Azure DevOps, AWS CodeBuild and Jenkins. All use the same strategy: Pipeline Scan on branches and PRs, Policy Scan on the default branch, plus SCA and IaC on every run. English and Spanish. | Veracode API credentials and an SCA agent token. Java 8+ on the runner. |
| [Veracode-baseline-and-mitigation-management-for-pipeline-scans](https://github.com/ancient-cthulhu/Veracode-baseline-and-mitigation-management-for-pipeline-scans) | A reusable GitHub Actions workflow. The default branch is the Pipeline Scan baseline (stored in a separate repo that only CI writes to), and other branches and PRs fail only on new findings. | A baseline repo and a fine-grained token that can write to it. |

### GitLab, Bitbucket and Jenkins

| Tool | What it does | Needs |
|---|---|---|
| [GitLab-Workflow-App-Bulk-Scan-Trigger](https://github.com/ancient-cthulhu/GitLab-Workflow-App-Bulk-Scan-Trigger) | The GitLab version of the bulk scan trigger. It opens or closes trigger issues across groups and subgroups for the Veracode GitLab Workflow Integration. | GitLab token with Reporter access (Maintainer where Issues must be enabled). |
| [veracode-gitlab-scan-link](https://github.com/ancient-cthulhu/veracode-gitlab-scan-link) | A GitLab CI/CD component that prints the Veracode Platform link for the Upload and Scan build the pipeline just submitted. Policy and sandbox scans only. | GitLab 17.0+ (16.11+ via `include: project`). Results API role. |
| [Veracode-Bitbucket-Code-Insights](https://github.com/ancient-cthulhu/Veracode-Bitbucket-Code-Insights) | Shows SAST and SCA policy findings as Code Insights annotations on Bitbucket PR lines and commits. Cloud or Data Center, from Bitbucket Pipelines or Jenkins. | Results API role (plus Upload and Scan API for the scan step). Bitbucket token. |
| [Veracode-Jenkins-Bulk-Integration](https://github.com/ancient-cthulhu/Veracode-Jenkins-Bulk-Integration) | A Jenkins Shared Library that runs SCA and IaC/Secrets on PRs and the default branch, and SAST on the default branch. Each repo needs a 2-line `Jenkinsfile`, added by PR in bulk. Existing builds are not touched. | Jenkins with Docker agents. GitHub PAT with `repo` and `read:org`. |

### Findings reporting

| Tool | What it does | Needs |
|---|---|---|
| [Veracode-All-Findings-Extract](https://github.com/ancient-cthulhu/Veracode-All-Findings-Extract) | Exports SAST, DAST, SCA, manual and IaC findings to one CSV with a stable ID per finding. Each run is marked `COMPLETE` or `INCOMPLETE`, and a reconciliation CSV is written alongside. | Results API role, or a Reviewer/Security Lead user. |
| [Veracode-Reporting-API-Portfolio-Report](https://github.com/ancient-cthulhu/Veracode-Reporting-API-Portfolio-Report) | A portfolio summary plus CSVs, built from one Reporting API findings report and one scans report. | Reporting API enabled by Veracode Support, and the Reporting API role. |
| [Veracode-Simple-Scan-Compare](https://github.com/ancient-cthulhu/Veracode-Simple-Scan-Compare) | One row per app: Critical/High SAST and SCA counts in its last two policy scans, the change, and the trend. | Results API role, or a Reviewer/Security Lead user. |
| [bulk-scan-health-py](https://github.com/ancient-cthulhu/bulk-scan-health-py) | A Python port of Veracode's `scan_health` with all 31 checks, run for a tenant, an app or a single scan. Finds packaging and configuration problems, ranks the fixes, and outputs HTML, Excel, CSV, JSON or Markdown. | Reviewer or Security Lead (Results API for service accounts). Python 3.11+. |

### Container, IaC and Secrets

| Tool | What it does | Needs |
|---|---|---|
| [Veracode-IaC-Extract](https://github.com/ancient-cthulhu/Veracode-IaC-Extract) | Exports container image, IaC and secrets findings to CSV, JSON, JSONL or Excel. Filters by asset, type, policy and date let each team get only its own findings. | Reviewer role with access to Container/IaC scans. |
| [Veracode-IaC-Mitigation-Tracker](https://github.com/ancient-cthulhu/Veracode-IaC-Mitigation-Tracker) | A GitHub repo template. A daily Action tracks findings as New, Open, Reopened or Fixed, publishes per-team pages, and handles mitigations approved by PR. | A private repo created from the template, and `VERACODE_API_ID`/`VERACODE_API_KEY` secrets. |

### SCA, SBOM and VEX

| Tool | What it does | Needs |
|---|---|---|
| [Veracode-Platform-SBOM-Fetcher](https://github.com/ancient-cthulhu/Veracode-Platform-SBOM-Fetcher) | Generates CycloneDX or SPDX SBOMs for an app, a collection or SCA workspace projects. | Veracode API credentials. A scan from the last 13 months. |
| [Veracode-SBOM-Trim](https://github.com/ancient-cthulhu/Veracode-SBOM-Trim) | Removes first-party components, unmatched files and build paths from a Veracode CycloneDX SBOM, fixes every reference, and validates the schema. | Nothing: offline and standard library only. |
| [Veracode-VEX-Generator](https://github.com/ancient-cthulhu/Veracode-VEX-Generator) | Turns an SBOM plus SCA findings into CycloneDX VEX or OpenVEX. Approved Veracode mitigations become `not_affected` statements. | An SBOM and a findings export. Offline and standard library only. |
| [Veracode-SCA-Project-Auto-Linker](https://github.com/ancient-cthulhu/Veracode-SCA-Project-Auto-Linker) | Links agent-based SCA projects to application profiles by name or git URL, in bulk. Unmatched projects go to a CSV for manual review. | **Human user** with Security Lead, Workspace Administrator or Workspace Editor. |
| [Veracode-SCA-AB-project-default-branch](https://github.com/ancient-cthulhu/Veracode-SCA-AB-project-default-branch) | Sets the default branch of many agent-based SCA projects at once, or resets them to Use Last Scanned. | **Human user** with Security Lead, Workspace Administrator or Workspace Editor. Uses internal endpoints (see Limitations). |
| [Veracode-SCA-Risk-Update-Advisor-Report](https://github.com/ancient-cthulhu/Veracode-SCA-Risk-Update-Advisor-Report) | A tenant-wide report of agent-based SCA issues, ranked by exploit-aware risk and including Update Advisor fixes, plus an executive rollup by library. Outputs CSV, JSON, SARIF or Markdown, and can gate CI. Read-only. | **Human user** API credentials. Python 3.10+. |

### Administration and audit

| Tool | What it does | Needs |
|---|---|---|
| [Veracode-Admin-Manager](https://github.com/ancient-cthulhu/Veracode-Admin-Manager) | Bulk-manages teams, users, roles, team membership and business units, interactively or from files. Every write is logged to CSV. | Administrator user or Admin API service account. |
| [veracode-tenant-audit](https://github.com/ancient-cthulhu/veracode-tenant-audit) | A read-only tenant audit covering identity, RBAC, team segregation, stale or privileged accounts, and SSO/IP restrictions, with optional identity drift detection. Outputs CSV evidence and an HTML report. | Admin API service account. |
| [vrm-toolbox](https://github.com/ancient-cthulhu/vrm-toolbox) | Creates a Veracode Risk Manager application for each Veracode application profile asset and links them 1-to-1. | Credentials with Veracode Risk Manager access. |

## Tools that work together

- **Workflow Integration lifecycle:** Bulk-Enterprise-Integration → per-Lang-Override → Bulk-Scan-Trigger, then Upstream-Sync on each Veracode release. PR-Break-on-Severity and PDF-Report-Helper are add-ons on top of the same `veracode` repo.
- **SBOM to VEX:** SBOM-Fetcher (or the SBOM REST API) → SBOM-Trim → VEX-Generator. VEX statements for components removed by the trim are dropped.
- **IaC findings:** IaC-Extract gives one-off exports. IaC-Mitigation-Tracker tracks findings over time and handles mitigations.
- **Findings exports:** All-Findings-Extract is the complete per-finding export. The Portfolio Report is faster, but only sees findings updated in the last six months.
- **Per-repo scan detection:** Pipeline-Inject reuses per-Lang-Override's detection, so both tools agree on which scans fit each repo.

## Limitations

- These are community tools, versioned and maintained separately. Pin a commit or release before using one in production.
- Veracode-SCA-AB-project-default-branch calls the same internal endpoints as the Platform's Settings page. Veracode has no public API for this setting, so it can break without notice.
- The Reporting API only returns objects updated in the last six months, so Portfolio Report backlog counts are a minimum, not a total.
- The Veracode Workflow App must be installed in each GitHub org by hand. No API can install it.
- The SBOM API needs a scan from the last 13 months. Older applications return no SBOM.
