## 1. Copy the workflow

Copy [examples/workflows/rechtzeitig.yml](https://github.com/kreativ-anders/rechtzeitig/blob/main/examples/workflows/rechtzeitig.yml) to `.github/workflows/rechtzeitig.yml` in your repository (on GitHub: Add file → Create new file). It pins a release by its commit SHA, checks out without keeping the token (`persist-credentials: false`) and needs no secret. Never run it on `pull_request_target`, see [Data and safety](Data-and-safety#safe-use).

## 2. Set these

| Input | In the example | Change it when |
|---|---|---|
| `url` | commented out | Your site is online: remove the `#` and set your start page. Without it only the repository is checked. |
| `language` | `de` | The site is in English (`en`) or both (`de,en`). |
| `sales` | `false` | Consumers buy or sign contracts on the site. Turns on the shop checks. |
| `subscriptions` | `false` | Visitors can sign up for subscriptions. Turns on the cancellation button check. |
| `fail-on` | `fail` | For the first runs, `never` keeps the run green while you fix the findings. `warn` also fails on warnings. |

## 3. Decide what may leave the runner

Lookups at outside services are off until you turn them on: `vulnerabilities` (osv.dev), `green-hosting` (Green Web Foundation) and the secret `IPINFO_TOKEN` (ipinfo.io). What each one sends: [Data and safety](Data-and-safety). The vulnerability lookup is the one most projects want.

## 4. Optional

`report-visibility`, `sarif-upload`, `modules`, `report-language`, `max-pages` and `require-sandbox` are commented in the example with their defaults. Meaning: [Inputs](Inputs).

## 5. Staging, preview and internal sites

Private or local hosts are allowed for the `url` host only; third parties and redirects to private addresses stay blocked.

- Preview URL (Vercel, Netlify): `url: ${{ steps.deploy.outputs.preview-url }}`
- App started in the same job: `url: http://localhost:3000/` after `npm start &`
- Intranet: a self-hosted runner that can reach it.

## 6. Start the first run

Commit the file, then Actions → rechtzeitig → Run workflow. A run with a website takes a few minutes.

- Private repository: the full report is on the run page and in the artifact `rechtzeitig-report`.
- Public repository: the run page shows only counts; the findings go to the Security tab.

The first run is often red. A rule that does not fit your project can be [turned off](Suppressions) with a reason.

## 7. Keep it running

The example runs every Monday at 05:17 UTC, so a new tracker, an expiring certificate or a new vulnerability shows up within a week. A failing check turns the run red, and GitHub emails the person who last changed the cron line. In a public repository, GitHub turns the schedule off after 60 days without activity. To also run on each push, add `push: branches: [main]` under `on:`.

The example pins a release by its commit SHA. Add `.github/dependabot.yml`, and Dependabot opens a pull request for each new release:

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```
