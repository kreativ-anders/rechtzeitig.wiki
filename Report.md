What rechtzeitig reads from your website and repository, and what you get back: findings on the run page, a JSON report and alerts in GitHub's Security tab.

Inputs that change it: [Inputs](Inputs).

## What is read

Each page loads in a fresh Chromium, without and with JavaScript. Nothing is clicked and no consent is given, so every request and cookie in the report happened before consent. rechtzeitig opens the start page, the legal pages, a sample of other pages, and paths that must not be public (`/.env`, `/.git/config`). GitHub's runners are in the US, so a banner shown only to EU visitors is missing.

The checkout gives the current commit without submodules and LFS files. For those, set `submodules: recursive` and `lfs: true` on `actions/checkout` (private submodules need a `token` with `contents: read`). The git history is not read. Files over 1 MB (lockfiles over 50 MB) and binary files are skipped; the summary lists them under Scan.

## The report

The visibility of the repository decides what the run shows:

| Repository | Run page | Artifact `rechtzeitig-report` |
|---|---|---|
| Private or internal | One line per finding in the summary, the full log, annotations at files | `rechtzeitig-report.json` |
| Public | Counts per status only; the findings go to the Security tab | none |

Every run, public ones included, also writes the report JSON to `$RUNNER_TEMP/upload/rechtzeitig-report.json` and names the path in the output `report`. Later steps of the same job can read it; rechtzeitig uploads nothing from there. Fields, fingerprints and an example: [Report format](Report-format). The report is English. Secret values are redacted. GitHub deletes the artifact after 7 days.

## Security tab

With `sarif-upload: auto`, findings show as code scanning alerts, which only people with write access see. A weekly run closes fixed ones. The job needs `security-events: write`, and `actions: read` in private repositories. The upload is skipped with a notice for private repositories without GitHub Code Security, for forks and Dependabot runs. It never fails the job.

## What no scan can check

A check without a finding saw nothing to report; that is not a confirmation.

- Whether texts are correct and complete.
- Duties outside the site and the code: records of processing, processor contracts, deletion, answering requests.
- Settings the site does not show: server, hosting and account configuration, pages behind a login.

## Why no issues

rechtzeitig opens no issues: on a public repository they would point everyone to a weakness of your site. To get one anyway, read the file of the output `report` in a later step and run `gh issue create`.
