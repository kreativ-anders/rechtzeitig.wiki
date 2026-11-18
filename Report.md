What rechtzeitig reads and what you get back. Inputs that change it: [Inputs](Inputs).

## What is read

Each page loads in a fresh Chromium, without and with JavaScript. Nothing is clicked and no consent is given, so every request and cookie in the report happened before consent. rechtzeitig opens the start page, the legal pages, a sample of other pages, and paths that must not be public (`/.env`, `/.git/config`). GitHub's runners are in the US, so a banner shown only to EU visitors is missing.

The checkout gives the current commit without submodules and LFS files. For those, set `submodules: recursive` and `lfs: true` on `actions/checkout` (private submodules need a `token` with `contents: read`). The git history is not read. Files over 1 MB (lockfiles over 50 MB) and binary files are skipped; the summary lists them under Scan.

## The report

| `report-visibility` | Shows |
|---|---|
| `auto` | Everything for private and internal repositories. For public ones only the counts per status; the details go to the Security tab. |
| `full` | Everything, also on a public repository, where anyone can read it. |

The run summary shows the findings and the checks that did not run; findings in a repository file also show as annotations. The artifact `rechtzeitig-report` holds `rechtzeitig-report.md`, `rechtzeitig-report.json` (every result with rule id, severity, status, message, locations, skip reasons and coverage) and `rechtzeitig-sbom.cdx.json` (CycloneDX 1.6). Secret values are redacted. GitHub deletes the artifact after 7 days.

## Security tab

With `sarif-upload: auto`, findings show as code scanning alerts, which only people with write access see. A weekly run closes fixed ones. The job needs `security-events: write`, and `actions: read` in private repositories. The upload is skipped with a notice for private repositories without GitHub Code Security, for forks and Dependabot runs. It never fails the job.

## What no scan can check

A check without a finding saw nothing to report; that is not a confirmation.

- Whether texts are correct and complete.
- Duties outside the site and the code: records of processing, processor contracts, deletion, answering requests.
- Settings the site does not show: server, hosting and account configuration, pages behind a login.

## Why no issues

rechtzeitig opens no issues: on a public repository they would point everyone to a weakness of your site. To get one anyway, read `rechtzeitig-report.json` in a later step and run `gh issue create`.
