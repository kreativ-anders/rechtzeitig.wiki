rechtzeitig is a GitHub Action that checks your repository and your live website against German and EU law (GDPR, imprint, cookie consent) and security basics such as leaked keys, headers and vulnerable packages. Each finding names the place and the law.

You add one workflow file and need no account, secret or server. rechtzeitig is free and open source (Apache-2.0). Your code stays on the runner, and nothing about your project goes to another service unless you turn it on.

- [Getting started](Getting-started): copy the workflow, set your start page, run it.
- [Inputs](Inputs), [Report](Report), [Suppressions](Suppressions), [Data and safety](Data-and-safety): the reference.
- [Checks](Checks): every rule with its legal basis, how it is checked and how to fix it.

## How it works

1. Add one workflow file to your repository.
2. Set your start page as `url`. Without it only the repository is checked.
3. It runs every Monday. Findings show in the run summary and the Security tab, and GitHub emails you when a check fails.

## Questions

**Which laws does it cover?** German and EU law: GDPR, the German imprint and cookie rules (DDG, TDDDG), consumer rules for shops (BGB, PAngV), accessibility (BFSG) and the Cyber Resilience Act. The security, license and code checks fit any project. Reports come in English or German. GitHub Enterprise Server is not tested.

**Will it bury me in warnings?** A finding is `fail` for a clear gap, `warn` for a likely one, or `info` for something to look at. Checks that do not apply, such as shop rules on a site without a shop, are skipped and say why. The example workflow fails the run only on `fail`.

**Does any data leave the runner?** Your source code does not. By default nothing about your project goes anywhere else. The outside lookups are opt-in: [Data that leaves the runner](Data-and-safety).

**Who can see the report?** On a public repository the run page shows only counts. The findings go to the Security tab, which only people with write access see. [The report](Report).

**How do I get the latest version?** Add Dependabot, see [Keep it running](Getting-started#7-keep-it-running).

**Is a run without findings a confirmation?** No. A scan finds terms, links, fields, requests and files, not whether texts are true or duties outside the site are met. [What no scan can check](Report#what-no-scan-can-check).
