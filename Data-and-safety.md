For a security review: what data a rechtzeitig run sends to your website, GitHub and opt-in services, and how to run the action safely in your workflows.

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
- Chrome runs with its sandbox, and the scan stops when it has none. Set `require-sandbox: false` only for sites you trust.
- The action sets up Node 24, which stays on the PATH. Set up your own Node after it, or use a separate job.
