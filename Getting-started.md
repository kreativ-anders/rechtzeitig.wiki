Copy one file, set your start page, decide on three opt-ins, start the run.

## 1. Copy the workflow

Copy [examples/workflows/rechtzeitig.yml](https://github.com/kreativ-anders/rechtzeitig/blob/main/examples/workflows/rechtzeitig.yml) to `.github/workflows/rechtzeitig.yml` in your repository (on GitHub: Add file → Create new file). It pins a release by its commit SHA, checks out without keeping the token (`persist-credentials: false`) and needs no secret. Never run it on `pull_request_target`, see [Safe use](Workflow#safe-use).

## 2. Set these

| Input | In the example | Change it when |
|---|---|---|
| `url` | commented out | Your site is online: remove the `#` and set your start page. Without it only the repository is checked. |
| `language` | `de` | The site is in English (`en`) or both (`de,en`). |
| `sales` | `false` | Consumers buy or sign contracts on the site. Turns on the shop checks. |
| `subscriptions` | `false` | Visitors can sign up for subscriptions. Turns on the cancellation button check. |
| `fail-on` | `fail` | For the first runs, `never` keeps the run green while you fix the findings. `warn` also fails on warnings. |

## 3. Decide what may leave the runner

Lookups at outside services are off until you turn them on. Each runs a check that is skipped without it.

| Turn on with | Sends | To |
|---|---|---|
| `vulnerabilities: "true"` | Name and version of every locked component, internal packages included | api.osv.dev |
| `green-hosting: "true"` | Host name of the start page | api.thegreenwebfoundation.org |
| secret `IPINFO_TOKEN` | IP addresses of your server and the servers it contacts | ipinfo.io |

The vulnerability lookup is the one most projects want. The example already passes `ipinfo-token`; it does nothing until you add the secret under Settings → Secrets and variables → Actions. For a security review: [Data that leaves the runner](Workflow#data-that-leaves-the-runner).

## 4. Optional

`report-visibility`, `sarif-upload`, `modules`, `report-language`, `max-pages` and `require-sandbox` are commented in the example with their defaults. Meaning: [Inputs](Workflow#inputs).

## 5. Staging, preview and internal sites

Private or local hosts are allowed for the `url` host only; third parties and redirects to private addresses stay blocked.

- Preview URL (Vercel, Netlify): `url: ${{ steps.deploy.outputs.preview-url }}`
- App started in the same job: `url: http://localhost:3000/` after `npm start &`
- Intranet: a self-hosted runner that can reach it.

## 6. Start the first run

Commit the file, then Actions → rechtzeitig → Run workflow. A run with a website takes a few minutes.

- Private repository: the full report is on the run page and in the artifact `rechtzeitig-report`.
- Public repository: the run page shows only counts; the findings go to the Security tab.

The first run is often red. A rule that does not fit your project can be [turned off](Workflow#turning-a-rule-off) with a reason.

## 7. Keep it running

The example runs every Monday, so a new tracker, an expiring certificate or a new vulnerability shows up within a week. Get each release as a pull request: [Updates](Workflow#updates).
