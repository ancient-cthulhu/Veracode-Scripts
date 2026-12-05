# Veracode Scripts

**English** | [Español](README.es.md)

> **Community tools.** Not official Veracode products and not covered by Veracode Technical Support. Each tool lives in its own repository with its own README, issues and releases. Use at your own discretion.

This page gives you scripts, CI templates and GitHub Actions add-ons that roll out Veracode scanning across GitHub, GitLab, Bitbucket and Jenkins. They also export and report on findings, build SBOMs and VEX, and administer a Veracode tenant. Find your goal below, check what the tool needs, and follow the link.

## Contents

- [Start here](#start-here)
- [Tools by platform](#tools-by-platform)
- [Before you start](#before-you-start)
- [Catalog](#catalog)
- [Requirements](#requirements)
- [How the tools fit together](#how-the-tools-fit-together)
- [Limitations](#limitations)
- [Support](#support)

## Start here

| I want to... | Start with |
|---|---|
| Roll out Veracode scanning to every repo in many GitHub orgs | [GitHub Workflow Integration rollout guide](docs/github-workflow-integration.md) |
| Add Veracode scans to each repo's own GitHub Actions workflow | [Veracode-Pipeline-Inject](https://github.com/ancient-cthulhu/Veracode-Pipeline-Inject) |
| Copy a ready-made pipeline for my CI platform | [pipeline-examples](https://github.com/ancient-cthulhu/pipeline-examples) |
| Fail PRs only on new findings, or above a severity | [Baseline management](https://github.com/ancient-cthulhu/Veracode-baseline-and-mitigation-management-for-pipeline-scans), [PR-Break-on-Severity](https://github.com/ancient-cthulhu/Workflow-App-PR-Break-on-Severity) |
| Show findings to developers inside their PRs | [PDF-Report-Helper](https://github.com/ancient-cthulhu/Workflow-App-PDF-Report-Helper) (GitHub), [Bitbucket-Code-Insights](https://github.com/ancient-cthulhu/Veracode-Bitbucket-Code-Insights) (Bitbucket) |
| Get every finding into a spreadsheet | [Veracode-All-Findings-Extract](https://github.com/ancient-cthulhu/Veracode-All-Findings-Extract) |
| Find out why scans are incomplete or poorly packaged | [bulk-scan-health-py](https://github.com/ancient-cthulhu/bulk-scan-health-py) |
| Publish an SBOM and VEX for a release | [SBOM to VEX](#how-the-tools-fit-together) |
| Clean up SCA agent projects (linking, default branch) | [SCA-Project-Auto-Linker](https://github.com/ancient-cthulhu/Veracode-SCA-Project-Auto-Linker), [SCA-AB-project-default-branch](https://github.com/ancient-cthulhu/Veracode-SCA-AB-project-default-branch) |
| Manage users and teams in bulk, or produce audit evidence | [Veracode-Admin-Manager](https://github.com/ancient-cthulhu/Veracode-Admin-Manager), [veracode-tenant-audit](https://github.com/ancient-cthulhu/veracode-tenant-audit) |

## Tools by platform

| Platform | Tools |
|---|---|
| **GitHub** | [Bulk-Enterprise-Integration](https://github.com/ancient-cthulhu/Workflow-App-Bulk-Enterprise-Integration), [per-Lang-Override](https://github.com/ancient-cthulhu/Workflow-App-per-Lang-Override), [Bulk-Scan-Trigger](https://github.com/ancient-cthulhu/Workflow-App-Bulk-Scan-Trigger), [Upstream-Sync](https://github.com/ancient-cthulhu/Workflow-App-Upstream-Sync), [PR-Break-on-Severity](https://github.com/ancient-cthulhu/Workflow-App-PR-Break-on-Severity), [PDF-Report-Helper](https://github.com/ancient-cthulhu/Workflow-App-PDF-Report-Helper), [Pipeline-Inject](https://github.com/ancient-cthulhu/Veracode-Pipeline-Inject), [Baseline management](https://github.com/ancient-cthulhu/Veracode-baseline-and-mitigation-management-for-pipeline-scans), [IaC-Mitigation-Tracker](https://github.com/ancient-cthulhu/Veracode-IaC-Mitigation-Tracker) |
| **GitLab** | [GitLab-Workflow-App-Bulk-Scan-Trigger](https://github.com/ancient-cthulhu/GitLab-Workflow-App-Bulk-Scan-Trigger), [veracode-gitlab-scan-link](https://github.com/ancient-cthulhu/veracode-gitlab-scan-link) |
| **Bitbucket** | [Veracode-Bitbucket-Code-Insights](https://github.com/ancient-cthulhu/Veracode-Bitbucket-Code-Insights) |
| **Jenkins** | [Veracode-Jenkins-Bulk-Integration](https://github.com/ancient-cthulhu/Veracode-Jenkins-Bulk-Integration), [Bitbucket-Code-Insights](https://github.com/ancient-cthulhu/Veracode-Bitbucket-Code-Insights) |
| **Any CI** (incl. Azure DevOps, AWS CodeBuild) | [pipeline-examples](https://github.com/ancient-cthulhu/pipeline-examples), [SBOM-Trim](https://github.com/ancient-cthulhu/Veracode-SBOM-Trim), [VEX-Generator](https://github.com/ancient-cthulhu/Veracode-VEX-Generator), [SCA-Risk-Update-Advisor-Report](https://github.com/ancient-cthulhu/Veracode-SCA-Risk-Update-Advisor-Report) (SARIF output, CI gate) |
| **Veracode Platform only** (run from any machine) | Everything under [Findings reporting](#findings-reporting), [SCA, SBOM and VEX](#sca-sbom-and-vex) and [Administration and audit](#administration-and-audit) |

## Before you start

1. **Install Python 3.9 or later** (some tools need 3.10 or 3.11; see [Requirements](#requirements)). Create one virtual environment per tool: `python -m venv .venv`, then `pip install -r requirements.txt` in the tool's repo.
2. **Create Veracode HMAC API credentials** and set them as `VERACODE_API_ID` / `VERACODE_API_KEY`, or put them in `~/.veracode/credentials`. Many tools also accept `VERACODE_API_KEY_ID` / `VERACODE_API_KEY_SECRET`; each README lists the names it reads. No tool takes credentials as command-line arguments.
3. **Pick the right account type.** Most reporting tools run with an API service account. The SCA agent APIs and the Workflow Integration setup need a **human user** account (see [Requirements](#requirements)).
4. **Check your region.** Most tools detect US or EU from the API ID. FedRAMP is not supported by Workflow-App-Bulk-Enterprise-Integration or bulk-scan-health-py, and is a manual setting in the others.
5. **Dry run first.** Every tool that changes GitHub, GitLab or Veracode has a dry-run or preview mode, and most write a CSV or JSON record of what they changed.

## Catalog

**Type:** *CLI* is a script you run, *Overlay* is files you copy into an existing repo, *Workflow*, *Component* and *Library* are reusable CI building blocks, and *Template* is a repo you create from it.
**Changes** shows what the tool writes to. *Read-only* tools only read from the Veracode APIs and write local files.

### Onboarding at scale

The first four tools set up and maintain the [Veracode GitHub Workflow Integration](https://docs.veracode.com/r/GitHub_Workflow_Integration_for_Repo_Scanning) (one `veracode` repo per org plus the Veracode Workflow App). Run them in order: [rollout guide](docs/github-workflow-integration.md).

| Tool | What it does | Type | Changes |
|---|---|---|---|
| [Workflow-App-Bulk-Enterprise-Integration](https://github.com/ancient-cthulhu/Workflow-App-Bulk-Enterprise-Integration) | For each org, creates the `veracode` repo, Veracode teams, the SCA workspace and agent, and the org secrets, then links teams to workspaces. Idempotent and resumable. | CLI | GitHub, Veracode |
| [Workflow-App-per-Lang-Override](https://github.com/ancient-cthulhu/Workflow-App-per-Lang-Override) | Detects the languages, manifests and IaC files in each repo, then opens a PR with a minimal `veracode.yml` that turns off scans that can't apply. | CLI | GitHub (PRs) |
| [Workflow-App-Bulk-Scan-Trigger](https://github.com/ancient-cthulhu/Workflow-App-Bulk-Scan-Trigger) | Opens a trigger issue in each repo so the Workflow App starts a scan. Paced and de-duplicated, and can skip recently scanned repos. | CLI | GitHub (issues) |
| [Workflow-App-Upstream-Sync](https://github.com/ancient-cthulhu/Workflow-App-Upstream-Sync) | Opens one PR per org that updates the `veracode` repo to the latest [veracode/github-actions-integration](https://github.com/veracode/github-actions-integration). Files you changed keep your changes, and it flags missing secrets and blocked actions. | CLI | GitHub (PRs) |
| [GitLab-Workflow-App-Bulk-Scan-Trigger](https://github.com/ancient-cthulhu/GitLab-Workflow-App-Bulk-Scan-Trigger) | Opens or closes trigger issues across GitLab groups and subgroups for the Veracode GitLab Workflow Integration. | CLI | GitLab (issues) |
| [Veracode-Jenkins-Bulk-Integration](https://github.com/ancient-cthulhu/Veracode-Jenkins-Bulk-Integration) | Runs SCA and IaC/Secrets on PRs and the default branch, and SAST on the default branch, in a pipeline next to each team's build. Adds a 2-line `Jenkinsfile` to each repo through a PR. | Library | Jenkins, GitHub (PRs) |

### Scans in CI pipelines

| Tool | What it does | Type | Changes |
|---|---|---|---|
| [Veracode-Pipeline-Inject](https://github.com/ancient-cthulhu/Veracode-Pipeline-Inject) | Picks the scans that fit each repo and adds SAST, SCA and IaC/Secrets jobs to its existing GitHub Actions workflow on a new branch. Checks that the original jobs are unchanged, and `--remove` undoes it. | CLI | GitHub (branches) |
| [pipeline-examples](https://github.com/ancient-cthulhu/pipeline-examples) | Reference pipelines for GitHub Actions, GitLab, Bitbucket, Azure DevOps, AWS CodeBuild and Jenkins. All follow the same strategy: Pipeline Scan on branches and PRs, Policy Scan on the default branch, SCA and IaC on every run. English and Spanish. | Template | Nothing |
| [veracode-gitlab-scan-link](https://github.com/ancient-cthulhu/veracode-gitlab-scan-link) | Prints the Veracode Platform link for the Upload and Scan build the pipeline just submitted. Policy and sandbox scans only. | Component | Read-only |

### PR feedback and build gates

| Tool | What it does | Type | Changes |
|---|---|---|---|
| [Veracode-baseline-and-mitigation-management-for-pipeline-scans](https://github.com/ancient-cthulhu/Veracode-baseline-and-mitigation-management-for-pipeline-scans) | The default branch is the Pipeline Scan baseline, and other branches and PRs fail only on new findings. Baselines are stored in a repo that only CI writes to. | Workflow | Baseline repo |
| [Workflow-App-PR-Break-on-Severity](https://github.com/ancient-cthulhu/Workflow-App-PR-Break-on-Severity) | Fails agent-based SCA and IaC/Secrets jobs at or above `break_build_severity_threshold` in `veracode.yml`, and adds a severity table to the job summary. | Overlay | Nothing |
| [Workflow-App-PDF-Report-Helper](https://github.com/ancient-cthulhu/Workflow-App-PDF-Report-Helper) | Posts one PR comment with a PDF: an executive summary, then every SAST, SCA and IaC/Secrets finding with its location and fix guidance. Never fails a build. | Overlay | GitHub (PR comment) |
| [Veracode-Bitbucket-Code-Insights](https://github.com/ancient-cthulhu/Veracode-Bitbucket-Code-Insights) | Shows SAST and SCA policy findings as Code Insights annotations on Bitbucket PR lines and commits. Cloud or Data Center. | CLI | Bitbucket (annotations) |

### Findings reporting

| Tool | What it does | Type | Changes |
|---|---|---|---|
| [Veracode-All-Findings-Extract](https://github.com/ancient-cthulhu/Veracode-All-Findings-Extract) | Exports SAST, DAST, SCA, manual and IaC findings to one CSV with a stable ID per finding. Each run is marked `COMPLETE` or `INCOMPLETE`, with a reconciliation CSV. | CLI | Read-only |
| [Veracode-Reporting-API-Portfolio-Report](https://github.com/ancient-cthulhu/Veracode-Reporting-API-Portfolio-Report) | A portfolio summary plus CSVs from one Reporting API findings report and one scans report. | CLI | Read-only |
| [Veracode-Simple-Scan-Compare](https://github.com/ancient-cthulhu/Veracode-Simple-Scan-Compare) | One row per app: Critical/High SAST and SCA counts in its last two policy scans, the change, and the trend. | CLI | Read-only |
| [bulk-scan-health-py](https://github.com/ancient-cthulhu/bulk-scan-health-py) | Python port of Veracode's `scan_health` with all 31 checks, for a tenant, an app or a single scan. Finds and ranks packaging and configuration problems. Outputs HTML, Excel, CSV, JSON or Markdown. | CLI | Read-only |

### Container, IaC and Secrets

| Tool | What it does | Type | Changes |
|---|---|---|---|
| [Veracode-IaC-Extract](https://github.com/ancient-cthulhu/Veracode-IaC-Extract) | Exports container image, IaC and secrets findings to CSV, JSON, JSONL or Excel, with per-team filters by asset, type, policy and date. | CLI | Read-only |
| [Veracode-IaC-Mitigation-Tracker](https://github.com/ancient-cthulhu/Veracode-IaC-Mitigation-Tracker) | A daily Action tracks findings as New, Open, Reopened or Fixed, publishes per-team pages, and handles mitigations approved by PR. | Template | Its own repo |

### SCA, SBOM and VEX

| Tool | What it does | Type | Changes |
|---|---|---|---|
| [Veracode-Platform-SBOM-Fetcher](https://github.com/ancient-cthulhu/Veracode-Platform-SBOM-Fetcher) | Generates CycloneDX or SPDX SBOMs for an app, a collection or SCA workspace projects. | CLI | Read-only |
| [Veracode-SBOM-Trim](https://github.com/ancient-cthulhu/Veracode-SBOM-Trim) | Removes first-party components, unmatched files and build paths from a Veracode CycloneDX SBOM, fixes every reference, and validates the schema. | CLI | Offline |
| [Veracode-VEX-Generator](https://github.com/ancient-cthulhu/Veracode-VEX-Generator) | Turns an SBOM plus SCA findings into CycloneDX VEX or OpenVEX. Approved Veracode mitigations become `not_affected` statements. | CLI | Offline |
| [Veracode-SCA-Project-Auto-Linker](https://github.com/ancient-cthulhu/Veracode-SCA-Project-Auto-Linker) | Links agent-based SCA projects to application profiles by name or git URL, in bulk. Unmatched projects go to a CSV for manual review. | CLI | Veracode |
| [Veracode-SCA-AB-project-default-branch](https://github.com/ancient-cthulhu/Veracode-SCA-AB-project-default-branch) | Sets the default branch of many agent-based SCA projects at once, or resets them to Use Last Scanned. | CLI | Veracode |
| [Veracode-SCA-Risk-Update-Advisor-Report](https://github.com/ancient-cthulhu/Veracode-SCA-Risk-Update-Advisor-Report) | Tenant-wide agent-based SCA issues ranked by exploit-aware risk, with Update Advisor fixes and an executive rollup by library. Outputs CSV, JSON, SARIF or Markdown, and can gate CI. | CLI | Read-only |

### Administration and audit

| Tool | What it does | Type | Changes |
|---|---|---|---|
| [Veracode-Admin-Manager](https://github.com/ancient-cthulhu/Veracode-Admin-Manager) | Bulk-manages teams, users, roles, team membership and business units, interactively or from files. Every write is logged to CSV. | CLI | Veracode |
| [veracode-tenant-audit](https://github.com/ancient-cthulhu/veracode-tenant-audit) | Audits identity, RBAC, team segregation, stale or privileged accounts and SSO/IP restrictions, with optional identity drift detection. Outputs CSV evidence and an HTML report. | CLI | Read-only |
| [vrm-toolbox](https://github.com/ancient-cthulhu/vrm-toolbox) | Creates a Veracode Risk Manager application for each Veracode application profile asset and links them 1-to-1. | CLI | Veracode Risk Manager |

## Requirements

| Tool | Python | Veracode account | Other access |
|---|---|---|---|
| Workflow-App-Bulk-Enterprise-Integration | 3.9+ | **Human** Administrator, plus an API service account for the org secrets | Classic GitHub PAT from an org owner, git 2.31+ |
| Workflow-App-per-Lang-Override | 3.9+ | None | GitHub token or `gh auth login` |
| Workflow-App-Bulk-Scan-Trigger | 3.9+ | Only for `--veracode-skip-existing` | `gh` CLI v2+, a PAT (not the Actions `GITHUB_TOKEN`) |
| Workflow-App-Upstream-Sync | 3.10+ | None | Fine-grained PAT: Contents, Pull requests, Workflows read/write; git |
| GitLab-Workflow-App-Bulk-Scan-Trigger | 3.9+ | Only for profile checks | GitLab token, Reporter (Maintainer to enable Issues) |
| Veracode-Jenkins-Bulk-Integration | n/a | API credentials, SCA agent token | Jenkins with Docker agents, GitHub PAT with `repo` and `read:org` |
| Veracode-Pipeline-Inject | 3.9+ | Repo secrets `VERACODE_API_ID`, `VERACODE_API_KEY`, `SRCCLR_API_TOKEN` | GitHub token with `workflow` scope |
| pipeline-examples | n/a | API credentials, SCA agent token | Java 8+ on the runner |
| veracode-gitlab-scan-link | 3.10+ (runner image) | Results API | GitLab 17.0+ (16.11+ via `include: project`) |
| Veracode-baseline-and-mitigation-management-for-pipeline-scans | n/a | API credentials | Baseline repo, fine-grained token with write access to it |
| Workflow-App-PR-Break-on-Severity | 3.8+ (runner) | Existing integration secrets | None |
| Workflow-App-PDF-Report-Helper | Runner default | None | None (uses the integration's token) |
| Veracode-Bitbucket-Code-Insights | 3.10+ | Results API (+ Upload and Scan API for the scan step) | Bitbucket token |
| Veracode-All-Findings-Extract | 3.9+ | Results API, or Reviewer / Security Lead | None |
| Veracode-Reporting-API-Portfolio-Report | 3.10+ | Reporting API role, with the Reporting API enabled by Veracode Support | None |
| Veracode-Simple-Scan-Compare | 3.9+ | Results API, or Reviewer / Security Lead | None |
| bulk-scan-health-py | 3.11+ | Reviewer / Security Lead (Results API for service accounts) | None |
| Veracode-IaC-Extract | 3.9+ | Reviewer with Container/IaC access | None |
| Veracode-IaC-Mitigation-Tracker | Runner | API service account with Container/IaC access | Private GitHub repo with Actions |
| Veracode-Platform-SBOM-Fetcher | 3.8+ | API credentials | A scan from the last 13 months |
| Veracode-SBOM-Trim | 3.9+ | None (offline) | None |
| Veracode-VEX-Generator | 3.9+ | None (offline) | SBOM and findings exports |
| Veracode-SCA-Project-Auto-Linker | 3.9+ | **Human** Security Lead, Workspace Administrator or Workspace Editor | None |
| Veracode-SCA-AB-project-default-branch | 3.9+ | **Human** Security Lead, Workspace Administrator or Workspace Editor | None |
| Veracode-SCA-Risk-Update-Advisor-Report | 3.10+ | **Human** user with workspace access | None |
| Veracode-Admin-Manager | 3.9+ | Administrator or Admin API | None |
| veracode-tenant-audit | 3.9+ | Admin API | None |
| vrm-toolbox | 3.6+ | Veracode Risk Manager access | None |

## How the tools fit together

**GitHub Workflow Integration lifecycle.** Step-by-step commands are in the [rollout guide](docs/github-workflow-integration.md).

```mermaid
flowchart LR
  A[Bulk-Enterprise-Integration<br/>set up each org] --> B[Install the<br/>Workflow App]
  B --> C[per-Lang-Override<br/>skip scans that don't apply]
  C --> D[Bulk-Scan-Trigger<br/>first scans]
  D --> E[Upstream-Sync<br/>each Veracode release]
  E --> E
  B -.-> F[Add-ons: PR-Break-on-Severity,<br/>PDF-Report-Helper]
```

**SBOM to VEX.** VEX statements for components removed by the trim are dropped.

```mermaid
flowchart LR
  A[SBOM-Fetcher<br/>or SBOM REST API] --> B[SBOM-Trim] --> C[VEX-Generator]
  D[Findings API export<br/>with mitigations] --> C
```

- **IaC findings:** IaC-Extract is for one-off exports. IaC-Mitigation-Tracker tracks findings over time and handles mitigations.
- **Findings exports:** All-Findings-Extract is the complete per-finding export. The Portfolio Report is faster but only sees findings updated in the last six months.
- **Per-repo scan detection:** Pipeline-Inject reuses per-Lang-Override's detection, so both tools agree on which scans fit each repo.

## Limitations

- These are community tools, versioned and maintained separately. Pin a commit or release before using one in production.
- Veracode-SCA-AB-project-default-branch calls the same internal endpoints as the Platform's Settings page. Veracode has no public API for this setting, so it can break without notice.
- The Reporting API only returns objects updated in the last six months, so Portfolio Report backlog counts are a minimum, not a total.
- The Veracode Workflow App must be installed in each GitHub org by hand. No API can install it.
- The SBOM API needs a scan from the last 13 months. Older applications return no SBOM.

## Support

Open an issue in the tool's own repository. Veracode Technical Support does not cover these tools. For Veracode product questions, use your usual Veracode support channel.
