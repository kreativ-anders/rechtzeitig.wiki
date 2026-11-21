Checks against dark patterns and unfair practices in online shops and subscriptions, following the EU **Digital Fairness Act** (DFA).

> **Status: proposal, not law.** The Commission published it on 11 November 2026 ([COM(2026) 1100](https://commission.europa.eu/law/law-topic/consumer-protection-law/digital-fairness-act_en)). Parliament and Council still have to agree; it would apply 12 months after entry into force, unlikely before 2028. Articles and wording will change. Findings are technical risk hints, not legal advice.

## Today

| Rule | What | Legal basis today | DFA |
|---|---|---|---|
| [LEG-DE-BTN-001](Checks-Legal#leg-de-btn-001) | Cancellation button for subscriptions | § 312k BGB | Art. 23 would require it EU-wide; the English wording "terminate the contract here" is accepted |
| [LEG-DE-BTN-002](Checks-Legal#leg-de-btn-002) | Withdrawal button for online contracts | § 356a BGB | the same wording rules |

## Coming: preview checks

Rules that rest only on the proposal, such as fake countdowns, fake scarcity and pressure in subscriptions:

- run by default and show up in the report, marked as preview
- severity `info`: they never fail a run and stay out of the Security tab
- change or disappear when the proposal changes; ids stay, so [suppressions](Suppressions) keep working

They are listed here with the release that brings them. Plan: [issue #79](https://github.com/kreativ-anders/rechtzeitig/issues/79).
