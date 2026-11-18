Everything you can set when you run rechtzeitig, and what you get back. First setup: [Getting started](Getting-started).

## Triggers

The [example workflow](https://github.com/kreativ-anders/rechtzeitig/blob/main/examples/workflows/rechtzeitig.yml) runs every Monday at 05:17 UTC and from Actions → rechtzeitig → Run workflow. A failing check turns the run red, and GitHub notifies the person who last changed the cron line. In a public repository, GitHub turns the schedule off after 60 days without activity. To also run on each push:

```yaml
on:
  push:
    branches: [main]
```

## Inputs

Every input is optional. An input left out or empty uses its default. The output `result` is `pass`, `warn` or `fail`.

| Input | Default | Meaning |
|---|---|---|
| `url` | empty | Start page to check. Empty scans only the repository. Private or local hosts are allowed for this host only. |
| `language` | `de` | Language of the site: `de`, `en`, a list such as `de,en`, or `all`. Decides which words count as button and consent wording; links to legal pages are found in every language. |
| `subscriptions` | `false` | `true` if visitors can sign up for subscriptions. Turns on the cancellation button check (§ 312k BGB). |
| `sales` | `false` | `true` if consumers buy or sign contracts on the site. Turns on withdrawal, order button, prices and T&C link. To check a checkout page, point `url` at it. |
| `modules` | all | Comma list of groups (`legal`, `privacy`, `security`, `sustainability`, `accessibility`, `quality`) or scopes (`website`, `repository`, `both`). `legal,repository` runs the legal checks plus all repository checks. |
| `report-language` | `language` | `de` or `en`. With `all` the report is in English. |
| `fail-on` | `never` | When the run turns red, see [fail-on](#fail-on). |
| `max-pages` | `10` | Pages to visit at most. |
| `repository` | workspace | Folder with the checked-out repository. Needs `actions/checkout` before rechtzeitig. |
| `ipinfo-token` | empty | Opt-in. Token from the secret `IPINFO_TOKEN` (free plan at ipinfo.io). The third-country check runs without it from its data; with it, it also looks up the IP country of unknown servers. |
| `vulnerabilities` | `false` | Opt-in. `true` looks up known vulnerabilities at osv.dev and sends name and version of every locked component. |
| `green-hosting` | `false` | Opt-in. `true` asks the Green Web Foundation whether the host runs on green energy and sends the host name. |
| `require-sandbox` | `true` | Stops the scan when Chrome cannot start with its sandbox. `false` scans without it, see [Safe use](#safe-use). |
| `report-visibility` | `auto` | `auto` or `full`, see [The report](#the-report). |
| `sarif-upload` | `auto` | Findings in the Security tab where GitHub allows it. `auto` skips with a notice otherwise, `true` warns, `false` never uploads. |

## What runs when

Most checks always run. Website checks need a `url`, repository checks need `actions/checkout` before rechtzeitig, checks of both need both. Opt-in checks are skipped without their input and say which one turns them on; [Checks](Checks) lists it under **Runs** for each rule.

The checkout gives the current commit without submodules and LFS files. For those, set `submodules: recursive` and `lfs: true` on `actions/checkout` (private submodules need a `token` with `contents: read`). The git history is not read. Files over 1 MB (lockfiles over 50 MB) and binary files are skipped; the summary lists them under Scan.

## fail-on

| `fail-on` | Run is red when |
|---|---|
| `never` (default) | never |
| `fail` | any check has a finding |
| `warn` | any check has a finding or a warning |

The report is the same either way.

## The report

| `report-visibility` | Shows |
|---|---|
| `auto` | Everything for private and internal repositories. For public ones only the counts per status; the details go to the Security tab. |
| `full` | Everything, also on a public repository, where anyone can read it. |

The run summary shows the findings and the checks that did not run; findings in a repository file also show as annotations. The artifact `rechtzeitig-report` holds `rechtzeitig-report.md`, `rechtzeitig-report.json` (every result with rule id, severity, status, message, locations, skip reasons and coverage) and `rechtzeitig-sbom.cdx.json` (CycloneDX 1.6). Secret values are redacted. GitHub deletes the artifact after 7 days.

### Security tab

With `sarif-upload: auto`, findings show as code scanning alerts, which only people with write access see. A weekly run closes fixed ones. The job needs `security-events: write`, and `actions: read` in private repositories. The upload is skipped with a notice for private repositories without GitHub Code Security, for forks and Dependabot runs. It never fails the job.

### What no scan can check

A check without a finding saw nothing to report; that is not a confirmation.

- Whether texts are correct and complete.
- Duties outside the site and the code: records of processing, processor contracts, deletion, answering requests.
- Settings the site does not show: server, hosting and account configuration, pages behind a login.

## Turning a rule off

Copy [examples/rechtzeitig.yml](https://github.com/kreativ-anders/rechtzeitig/blob/main/examples/rechtzeitig.yml) to `.github/rechtzeitig.yml` in the checked-out repository:

```yaml
# yaml-language-server: $schema=https://rechtzeitig.dev/rechtzeitig.schema.json
suppress:
  - rule: A11Y-ALT-001
    category: not-applicable
    reason: "Microenterprise, the BFSG does not apply (§ 3 Abs. 3 BFSG)"
  - rule: SEC-HDR-001
    category: accepted-risk
    reason: "CSP ships with the frontend release in Q1"
    expires: 2027-03-31
```

| Field | Meaning |
|---|---|
| `rule` | Required. The rule id from [Checks](Checks). |
| `category` | Required. `not-applicable`: the duty does not apply. `false-positive`: the rule is wrong here. `accepted-risk`: the finding is real and you accept it for a time. |
| `reason` | Required, at least 15 characters. Placeholders such as `n/a` or `todo` do not count. |
| `expires` | Last day, `YYYY-MM-DD`, at most a year ahead. Required for `accepted-risk`. |

A turned-off rule still runs. The report shows it as suppressed with the reason and what it found; it does not count for `fail-on`. On a public repository with `report-visibility: auto` the run page shows only the number of suppressed rules. An entry with a problem turns nothing off, and `QUAL-SUPPRESS-001` names it. To turn off a whole group, use `modules`. Please report a `false-positive`; nothing is sent automatically.

## How the website is visited

Each page loads in a fresh Chromium, without and with JavaScript. Nothing is clicked and no consent is given, so every request and cookie in the report happened before consent. rechtzeitig opens the start page, the legal pages, a sample of other pages, and paths that must not be public (`/.env`, `/.git/config`). GitHub's runners are in the US, so a banner shown only to EU visitors is missing.

## Data that leaves the runner

By default nothing about your project leaves the runner except to your own website and to GitHub: the scan contacts your website (pages, the paths in `data/probes.yml`, source maps of its own scripts), asks the runner's DNS resolver about its domain (SPF, DMARC, MX), and uses the GitHub API for the Security tab upload. Every other service is opt-in:

| Service | What is sent | When |
|---|---|---|
| api.osv.dev | Name and version of all locked components, internal packages included | `vulnerabilities: true` |
| ipinfo.io | IP addresses of the site's server and the third-party servers it contacts | secret `IPINFO_TOKEN` set |
| api.thegreenwebfoundation.org | Host name of the start page | `green-hosting: true` |

Setup downloads software but sends nothing about your project: Node 24 through `actions/setup-node`, rechtzeitig's npm packages from registry.npmjs.org and, with a `url`, Chromium from the Playwright download servers and its system libraries from the runner's package mirror.

## Safe use

- Never run rechtzeitig on `pull_request_target`: it gives fork code your secrets and a write token.
- Check out with `persist-credentials: false`; rechtzeitig needs no token.
- Chrome runs with its sandbox; without one the scan stops. `require-sandbox: false` only for sites you trust.
- The action sets up Node 24, which stays on the PATH. Set up your own Node after it, or use a separate job.

## Updates

The example pins a release by its commit SHA. Add `.github/dependabot.yml`, and Dependabot opens a pull request for each new release:

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

rechtzeitig opens no issues: on a public repository they would point everyone to a weakness of your site. To get one anyway, read `rechtzeitig-report.json` in a later step and run `gh issue create`.
