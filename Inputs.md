<!-- Generated from action.yml and checks/**/rule.yml of rechtzeitig v0.8.0 by npm run docs. Edit those, not this page. -->

Every input is optional; left out or empty it uses its default. The output `result` is `pass`, `warn` or `fail`. First setup: [Getting started](Getting-started).

| Input | Default | Meaning |
|---|---|---|
| `url` | empty | URL of the start page. Leave empty to scan only the repository. |
| `language` | `de` | Language of the site (de, en, a list such as de,en, or all). |
| `subscriptions` | `false` | true if visitors can sign up for subscriptions (checks the cancellation button, § 312k BGB). |
| `sales` | `false` | true if consumers buy or sign contracts on the site (turns on the shop checks for withdrawal, order button, prices and T&Cs). |
| `modules` | empty | Comma list of check groups (legal, privacy, security, sustainability, accessibility, quality) or scopes (website, repository, both; repo is the same as repository) to run. A check runs when its group or its scope is listed; a check of both runs for website or repository, and both picks only those. Empty = all. |
| `report-language` | empty | Language of the report (de or en). Empty = same as language. |
| `fail-on` | `never` | When the job fails. never = report only, fail = on any fail, warn = on any warn or fail. |
| `max-pages` | `10` | How many pages to visit at most. |
| `repository` | workspace | Folder to scan for lockfiles, licenses and secrets. Empty folder (no checkout) = skip. |
| `ipinfo-token` | empty | Optional IPinfo token (secret IPINFO_TOKEN). Opt-in IP country lookup for the third-country check (LEG-EU-DSE-005), for servers not in data/hosting.yml or data/third-parties.yml. Empty = the check uses that data only and nothing is sent to IPinfo. |
| `vulnerabilities` | `false` | Opt-in. true sends the name and version of every locked component to api.osv.dev to look up known vulnerabilities. false = send nothing, skip the rule. |
| `green-hosting` | `false` | Opt-in. true asks api.thegreenwebfoundation.org whether the site's host runs on green energy and sends the host name only. false = send nothing, skip the rule. |
| `require-sandbox` | `true` | true = stop when Chrome cannot start with its sandbox. false = then scan without it, only for sites you trust. |
| `report-visibility` | `auto` | How much of the report the run shows. auto = everything for private and internal repositories; for public ones only how many checks ended in each status, no artifact (the details go to the Security tab with sarif-upload). full = findings with places in summary, log, annotations and artifact, also on public repositories, where anyone can read them. |
| `sarif-upload` | `auto` | Upload the findings as SARIF to GitHub code scanning, so they show as alerts in the Security tab, which only people with write access see. auto = upload where GitHub allows it (job permission security-events write; private repositories also need actions read and GitHub Code Security), otherwise skip with a notice. true = the same, but a skip or failure is a warning. false = never. The upload never fails the job. |

## What runs when

Most checks always run. These need a setting; without it they are skipped and the report names the setting.

| Check | Runs when |
|---|---|
| Website checks | only with a `url` |
| Repository checks | only when `actions/checkout` runs before rechtzeitig |
| Checks of repository and website together | only with a `url` and a checkout |
| [Cancellation button for subscriptions](Checks-Legal#leg-de-btn-001) | only with `subscriptions: true` |
| [Order button "zahlungspflichtig bestellen"](Checks-Legal#leg-de-btn-003) | only with `sales: true` |
| [Prices with VAT, shipping, base price and 30-day price](Checks-Legal#leg-de-price-001) | only with `sales: true` |
| [Terms and conditions are linked and reachable](Checks-Legal#leg-de-agb-001) | only with `sales: true` |
| [Withdrawal button for online contracts](Checks-Legal#leg-de-btn-002) | only with `sales: true` |
| [Withdrawal instructions with the model form and a pointer to the withdrawal function](Checks-Legal#leg-de-wdr-001) | only with `sales: true` |
| [No dependencies with known vulnerabilities](Checks-Security#sec-deps-001) | only with `vulnerabilities: true` (sends data to api.osv.dev) |
| [Site runs on green hosting](Checks-Sustainability#sus-host-001) | only with `green-hosting: true` (sends data to api.thegreenwebfoundation.org) |
