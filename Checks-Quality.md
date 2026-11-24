<!-- Generated from checks/**/rule.yml of rechtzeitig v0.13.0 by npm run docs. Edit those, not this page. -->

Shortcuts that hide problems: hollow tests, neutralized CI, placeholder code, broken suppressions. No legal basis. 4 checks, most severe first. All groups: [Checks](Checks).

## QUAL-CI-001

**CI checks can fail the run** · medium · Repository · No legal basis: A check that never fails reports nothing. Muting tests, linters or scans moves errors into production.

- **How:** In `.github/workflows/*.yml` warns for `continue-on-error: true` and `if: false` on a step or job whose lines name a check (`check_words` in `data/code-quality.yml`, uploads and notifications left out); in scripts, workflows, Makefiles and package.json for `|| true` or `|| exit 0` after a test, lint or audit command, `git commit --no-verify` outside workflows and a test script that does nothing; and for file-wide `@ts-nocheck`, bare `eslint-disable` or `# type: ignore` in the first lines of at least as many files and as large a share as `data/thresholds.yml` sets (languages and left-out paths in `data/code-paths.yml`); gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Let check steps fail when they find errors; suppress known exceptions per rule or line, with a reason.
- **Sources:** [docs.github.com](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax), [cwe.mitre.org](https://cwe.mitre.org/data/definitions/1164.html), [arxiv.org](https://arxiv.org/abs/2510.20270) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.13.0/checks/quality/neutralized-ci)

## QUAL-SUPPRESS-001

**Turned-off rules have a reason** · medium · Repository · No legal basis: A turned-off rule stays visible in the report: whoever reads it sees which rule is off, why and until when. Without a reason a green run would prove nothing.

- **How:** Reads `.github/rechtzeitig.yml` in the repository (`src/suppress.ts`) and fails for every entry without a known rule id, a category (not-applicable, false-positive, accepted-risk) or a reason, for reasons that are placeholders (`data/suppressions.yml`) or shorter than `quality/suppressions.min_reason_chars`, for an accepted risk without `expires`, for `expires` that is no real date, lies in the past or more than `max_expiry_days` ahead (`data/thresholds.yml`), for unknown fields and duplicates; such an entry turns nothing off, and a valid one turns its rule into suppressed, which still runs and shows its reason.
- **Fix:** Give every entry under suppress a valid rule id (rule), a category (category: not-applicable, false-positive or accepted-risk) and a reason (reason) that says why the rule does not apply here. An accepted risk needs an expiry date (expires: YYYY-MM-DD) within a year. Renew or remove expired entries.
- **Sources:** [docs.oasis-open.org](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html), [docs.github.com](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/sarif-support-for-code-scanning), [docs.github.com](https://docs.github.com/en/code-security/code-scanning/managing-code-scanning-alerts/resolving-code-scanning-alerts) · reviewed 2026-11-14 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.13.0/checks/quality/suppressions)

## QUAL-TEST-001

**Tests can fail** · medium · Repository · No legal basis: A green test run only proves something when the tests can fail. Coding agents have been shown to edit tests until they are green.

- **How:** Reads test files (`tests` in `data/code-paths.yml`) and warns for assertions that compare a constant with itself (`expect(true).toBe(true)`, `assert True`), an assertion inside a try whose catch does nothing, a forced success (`process.exit(0)`, `outcome = "passed"`), test cases in a file without any assertion, `.only` and focused tests, and `--passWithNoTests` in scripts and runner configs (patterns in `data/code-quality.yml`); skipped tests warn above the count and share in `data/thresholds.yml`; gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Make each test check a property of the code that would differ when the code is wrong. Turn skipped and focused tests back on or delete them.
- **Sources:** [arxiv.org](https://arxiv.org/abs/2510.20270), [metr.org](https://metr.org/blog/2025-06-05-recent-reward-hacking/), [anthropic.com](https://www.anthropic.com/research/emergent-misalignment-reward-hacking), [jestjs.io](https://jestjs.io/docs/cli) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.13.0/checks/quality/hollow-tests)

## QUAL-STUB-001

**No placeholder code in production paths** · low · Repository · No legal basis: Generated code often looks finished where it only simulates. Finding placeholders shows which features are not real yet.

- **How:** Matches code outside tests, docs, examples and stories (languages and left-out paths in `data/code-paths.yml`), comments included, against `data/code-quality.yml`: `throw new Error("Not implemented")`, `panic("TODO")`, `raise NotImplementedError("TODO")`, `pass  # TODO`, `TODO: implement`, elided code (`// ... rest of the code`), `// In a real app ...`, `// Simulate API call`, lorem ipsum and imports of mock data; info with the files that have most finds first; gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Implement each find or take the feature out of the interface until it is real. Keep sample data in tests and stories.
- **Sources:** [cwe.mitre.org](https://cwe.mitre.org/data/definitions/546.html), [cwe.mitre.org](https://cwe.mitre.org/data/definitions/1164.html), [arxiv.org](https://arxiv.org/abs/2510.20270) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.13.0/checks/quality/placeholder-code)
