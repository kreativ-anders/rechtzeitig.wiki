rechtzeitig is a GitHub Action that checks your repository and your live website against German and EU law (GDPR, imprint, cookie consent) and security basics such as leaked keys, headers and vulnerable packages. Each finding names the place and the law.

You add one workflow file and need no account, secret or server. rechtzeitig is free and open source (Apache-2.0). Your code stays on the runner, and nothing about your project goes to another service unless you turn it on.

## How it works

1. Add one workflow file to your repository: [Getting started](Getting-started).
2. Set your start page as `url`. Without it only the repository is checked.
3. It runs when you commit the file, then every Monday. Findings show in the run summary and the Security tab, and GitHub emails you when a check fails. Coding agents read the [report JSON](Report-format).

## Questions

**Which laws does it cover?** German and EU law: GDPR, the German imprint and cookie rules (DDG, TDDDG), consumer rules for shops (BGB, PAngV), accessibility (BFSG) and the Cyber Resilience Act. The security, license and code checks fit any project. Reports come in English or German. GitHub Enterprise Server is not tested.

**Will it bury me in warnings?** A finding is `fail` for a clear gap, `warn` for a likely one, or `info` for something to look at. Checks that do not apply, such as shop rules on a site without a shop, are skipped and say why. The example workflow fails the run only on `fail`.
