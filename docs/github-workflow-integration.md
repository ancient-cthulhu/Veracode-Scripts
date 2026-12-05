# Rolling out the Veracode GitHub Workflow Integration

**English** | [Español](es/github-workflow-integration.md)

> **Community tools.** Not official Veracode products and not covered by Veracode Technical Support.

The [Veracode GitHub Workflow Integration](https://docs.veracode.com/r/GitHub_Workflow_Integration_for_Repo_Scanning) scans repos centrally from one `veracode` repo per GitHub org, which runs the workflows from [veracode/github-actions-integration](https://github.com/veracode/github-actions-integration). The Veracode Workflow App starts those workflows on pushes, PRs and issue triggers. Application repos don't need any workflow files.

The tools below handle each stage at scale. Every one has a dry-run mode, so run that first, then pilot on one org before rolling out to the rest.

| Stage | Tool | Run it |
|---|---|---|
| 1. Set up each org | [Workflow-App-Bulk-Enterprise-Integration](https://github.com/ancient-cthulhu/Workflow-App-Bulk-Enterprise-Integration) | Once per org, and again for new orgs |
| 2. Install the Workflow App | GitHub UI | Once per org |
| 3. Skip scans that don't apply | [Workflow-App-per-Lang-Override](https://github.com/ancient-cthulhu/Workflow-App-per-Lang-Override) | Before the first scan, then on a schedule |
| 4. Trigger the first scans | [Workflow-App-Bulk-Scan-Trigger](https://github.com/ancient-cthulhu/Workflow-App-Bulk-Scan-Trigger) | Once, then for stale repos |
| 5. Optional add-ons | [PR-Break-on-Severity](https://github.com/ancient-cthulhu/Workflow-App-PR-Break-on-Severity), [PDF-Report-Helper](https://github.com/ancient-cthulhu/Workflow-App-PDF-Report-Helper) | Once, copied into the `veracode` repo |
| 6. Stay current | [Workflow-App-Upstream-Sync](https://github.com/ancient-cthulhu/Workflow-App-Upstream-Sync) | After each Veracode release |

## Accounts to prepare

| Account | Used by | Notes |
|---|---|---|
| GitHub classic PAT from an org owner | Stage 1 | The full scope list is in the Bulk-Enterprise-Integration README. |
| GitHub PAT (dedicated) | Stages 3, 4 | Don't reuse the Workflow App's token. An Actions `GITHUB_TOKEN` can't trigger the workflows. |
| Fine-grained GitHub PAT | Stage 6 | Contents, Pull requests and Workflows read/write on the `veracode` repos. |
| Veracode **human** Administrator | Stage 1 | Creates teams, SCA workspaces and agents. Never stored in GitHub. |
| Veracode API service account | Stage 1 → org secrets | Stored as the `VERACODE_API_ID` / `VERACODE_API_KEY` org secrets that the scans use. |

For SAML SSO orgs, authorize every token for each org.

## 1. Set up each org

```bash
git clone https://github.com/ancient-cthulhu/Workflow-App-Bulk-Enterprise-Integration
cd Workflow-App-Bulk-Enterprise-Integration
pip install requests PyYAML veracode-api-signing pynacl

# Read-only. Writes out/orgs.txt, out/teams_map.csv and reports
export GITHUB_TOKEN="..."
python script.py --enterprise YOUR-ENTERPRISE

# If Veracode teams aren't named after the orgs, edit out/teams_map.csv first
export VERACODE_API_ID="..." VERACODE_API_KEY="..."         # human Administrator
export VERACODE_SA_API_ID="..." VERACODE_SA_API_KEY="..."   # service account
python script.py --apply --enterprise YOUR-ENTERPRISE \
  --import-repo --set-teams-file out/teams_map.csv \
  --create-teams --set-secrets --link-teams-to-workspaces
```

Use `--orgs-file orgs.txt` instead of `--enterprise` to choose specific orgs. If a run is interrupted, re-run the same command with `--continue`.

## 2. Install the Workflow App

Install `veracode-workflow-app` in each org using the links in `out/manual_install_links.csv`. GitHub has no API for installing third-party apps. When you re-run the step 1 dry run, it shows which orgs still lack the app or have an Actions policy that blocks the required actions.

## 3. Skip scans that don't apply

```bash
git clone https://github.com/ancient-cthulhu/Workflow-App-per-Lang-Override
cd Workflow-App-per-Lang-Override

# Read-only. Shows which repos would get an override and why
python script.py --org my-org --dry-run --report audit.json

# Opens one PR per repo that needs an override
python script.py --org my-org --report run1.json
```

Repos where every scan applies get no file. The tool updates or removes its own overrides as repos change, and doesn't touch hand-written `veracode.yml` files unless you pass `--force`.

## 4. Trigger the first scans

```bash
git clone https://github.com/ancient-cthulhu/Workflow-App-Bulk-Scan-Trigger
cd Workflow-App-Bulk-Scan-Trigger
gh auth login

# Read-only
python script.py --dry-run --stale-days 30 --veracode-skip-existing my-org

# Pilot a slice and confirm the scans finish
python script.py --repo-wildcard "api-*" --create-interval 30 --max-inflight 10 my-org

# Everything, paced so runners and the Veracode queue keep up
python script.py --org-file orgs.txt --stale-days 30 --veracode-skip-existing \
  --workers 5 --create-interval 25 --max-inflight 15 --batch-size 50 --batch-pause 1200
```

Trigger issues only work when `veracode.yml` has `issues.trigger: true` and the issue text matches the configured command. Remove leftover issues with `--delete`.

## 5. Optional add-ons

Copy both into each org's `veracode` repo. Application repos don't change.

- **[PR-Break-on-Severity](https://github.com/ancient-cthulhu/Workflow-App-PR-Break-on-Severity):** set `break_build_severity_threshold` in `veracode.yml`. Agent-based SCA and IaC/Secrets jobs then fail at or above that severity.
- **[PDF-Report-Helper](https://github.com/ancient-cthulhu/Workflow-App-PDF-Report-Helper):** adds one report job per scan workflow, which posts a PDF of the findings as a PR comment. It never fails a build.

Upstream-Sync (step 6) keeps both add-ons through updates, because files you changed are never replaced.

## 6. Stay current with Veracode releases

```bash
git clone https://github.com/ancient-cthulhu/Workflow-App-Upstream-Sync
cd Workflow-App-Upstream-Sync

# Read-only. Read upstream-report/report.md
python veracode_upstream_sync.py --orgs my-org

# One PR in one org. Merge it and run a scan
python veracode_upstream_sync.py --orgs my-org --apply

# Roll out the upstream commit you tested
python veracode_upstream_sync.py --orgs-file orgs.txt --ref <tested sha> --apply
```

Each PR is marked either *safe to merge* or *fix before merging*. `--revert --apply` undoes the last update in an org.

## Not using the Workflow Integration?

- To add scans to each repo's own GitHub Actions workflow instead, use [Veracode-Pipeline-Inject](https://github.com/ancient-cthulhu/Veracode-Pipeline-Inject).
- On GitLab, use [GitLab-Workflow-App-Bulk-Scan-Trigger](https://github.com/ancient-cthulhu/GitLab-Workflow-App-Bulk-Scan-Trigger) with the Veracode GitLab Workflow Integration.
- On Jenkins, use [Veracode-Jenkins-Bulk-Integration](https://github.com/ancient-cthulhu/Veracode-Jenkins-Bulk-Integration).
