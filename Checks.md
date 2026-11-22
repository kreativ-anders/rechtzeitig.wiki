<!-- Generated from checks/**/rule.yml of rechtzeitig v0.12.0 by npm run docs. Edit those, not this page. -->

All 112 checks, one page per group. Each names its legal basis and primary sources; findings are risk hints, not legal advice.

**Scope** says what a check reads: *Website* runs with a `url`, *Repository* when `actions/checkout` runs before rechtzeitig, *Repository + website* needs both. `modules` picks groups, see [Inputs](Inputs). To turn one rule off: [Suppressions](Suppressions).

| Group | Checks | What |
|---|---|---|
| [Legal](Checks-Legal) | 26 | Imprint, privacy policy, licenses, and for shops and subscriptions the cancellation, withdrawal and order buttons, prices and T&Cs. |
| [Digital Fairness Act proposal](Checks-Dfa) | 8 | Dark patterns, prices and subscription reminders that the EU proposal COM(2026) 1100 would ban. A proposal, no law yet: no legal basis. |
| [Privacy and consent](Checks-Privacy) | 16 | Cookies, trackers and third parties before consent, the consent banner, and whether the privacy policy names what the site and the code use. |
| [Security](Checks-Security) | 42 | Headers, TLS, exposed files, committed secrets, vulnerable or invented packages, risky workflows and AI agent settings. |
| [Sustainability](Checks-Sustainability) | 7 | Caching, compression, image formats, lazy loading, pages that work without JavaScript, green hosting. |
| [Accessibility](Checks-Accessibility) | 9 | Basics an automated test can find: alt texts, labels, contrast, language, ARIA. |
| [Code quality](Checks-Quality) | 4 | Shortcuts that hide problems: hollow tests, neutralized CI, placeholder code, broken suppressions. No legal basis. |
