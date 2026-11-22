<!-- Generated from checks/**/rule.yml of rechtzeitig v0.11.0 by npm run docs. Edit those, not this page. -->

Dark patterns, prices and subscription reminders that the EU proposal COM(2026) 1100 would ban. A proposal, no law yet: no legal basis. 8 checks, most severe first. All groups: [Checks](Checks).

## LEG-DFA-001

**No strike-through price against the RRP** · medium · Website · No legal basis: Digital Fairness Act proposal COM(2026) 1100, Annex I point 11 and recital 105: would allow a struck-through reference price only for a competitor's current price or new against used, not the manufacturer's recommended price (RRP, UVP).

- **How:** On every own page with JavaScript that shows a price (`price` in `data/shop.yml`) and a cart or buy link (`shop`), warns for a struck-through price next to a recommended retail price (`rrp`); info instead of no finding when a page did not load with JavaScript.
- **Runs:** only with `sales: true`
- **Fix:** Compare with the RRP without striking it through, or strike through only your own earlier price with the lowest price of the last 30 days (§ 11 PAngV).
- **Sources:** [commission.europa.eu](https://commission.europa.eu/document/download/a0539d90-2758-48e5-9010-1e856030d166_en?filename=Annexes%20to%20the%20Proposal%20for%20a%20Digital%20Fairness%20Act.pdf), [commission.europa.eu](https://commission.europa.eu/document/download/0575d59f-554f-4a9e-b54b-e6b717175809_en?filename=Proposal%20for%20a%20Digital%20Fairness%20Act_0.pdf) · reviewed 2026-11-22 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.11.0/checks/dfa/reference-price)

## LEG-DFA-002

**No fake notifications in the page title** · medium · Website · No legal basis: Digital Fairness Act proposal COM(2026) 1100, Annex I point 61: would ban notifications that claim a message or an event that did not happen.

- **How:** In the load with JavaScript of every own page, without any click, records each document title from the first script on (`src/capture.ts`) and warns when one claims a message or calls the visitor back (`fake_notification`: "(1) …", "Neue Nachricht", "Come back"); info instead of no finding when a page did not load with JavaScript. A title that changes only when the tab is in the background is not seen, and neither is a badge on a chat widget.
- **Fix:** Change the page title only for real events the visitor asked for, never to a message count or a "come back" text.
- **Sources:** [commission.europa.eu](https://commission.europa.eu/document/download/a0539d90-2758-48e5-9010-1e856030d166_en?filename=Annexes%20to%20the%20Proposal%20for%20a%20Digital%20Fairness%20Act.pdf) · reviewed 2026-11-22 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.11.0/checks/dfa/fake-notification)

## LEG-DFA-004

**Saying no is not worded to shame** · medium · Website · No legal basis: Digital Fairness Act proposal COM(2026) 1100, Annex I point 56: would ban wording that makes refusing an offer sound shameful (confirmshaming).

- **How:** On every visited own page, both loads, warns for each visible link or button whose text uses shaming words (`shaming`, also read by `privacy/consent-equal-choice` for consent banners, whose buttons are left out here), for example in newsletter and discount pop-ups; info instead of no finding when a page did not load with JavaScript, since pop-ups come from scripts. Pop-ups that open only on a click or when leaving the page are not seen.
- **Fix:** Label the refusal neutrally, for example "Nein, danke" or "No thanks".
- **Sources:** [commission.europa.eu](https://commission.europa.eu/document/download/a0539d90-2758-48e5-9010-1e856030d166_en?filename=Annexes%20to%20the%20Proposal%20for%20a%20Digital%20Fairness%20Act.pdf) · reviewed 2026-11-22 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.11.0/checks/dfa/confirmshaming)

## LEG-DFA-007

**Countdowns do not restart for every visitor** · medium · Website · No legal basis: Digital Fairness Act proposal COM(2026) 1100, Annex I point 13: would ban falsely claiming that an offer is available only for a limited time; a timer that restarts for every visitor makes that claim.

- **How:** In the load with JavaScript of every own page, reads texts shaped like a countdown (`countdown` in `data/dark-patterns.yml`) again after `wait_ms` (`data/thresholds.yml`); for up to `max_pages` pages with one that counts down, loads the page a third time in a fresh browser context (no cookies, no storage) at least `reload_ms` after the first reading, and warns when the two end times (now + time left) differ by more than `tolerance_s`; info instead of no finding when the third load failed or showed no running countdown, when a clock-shaped countdown (`countdown_clock`) did not change, or when a page did not load with JavaScript. A countdown without seconds, or one drawn in an image or canvas, is not seen.
- **Fix:** Count down only to the real end of the offer, the same for every visitor, or remove the timer. A false claim that an offer is available only for a very limited time is already unfair under UWG Anhang Nr. 7.
- **Sources:** [commission.europa.eu](https://commission.europa.eu/document/download/a0539d90-2758-48e5-9010-1e856030d166_en?filename=Annexes%20to%20the%20Proposal%20for%20a%20Digital%20Fairness%20Act.pdf), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/uwg_2004/anhang.html) · reviewed 2026-11-22 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.11.0/checks/dfa/fake-countdown)

## LEG-DFA-003

**No notification prompt the visitor did not ask for** · low · Website · No legal basis: Digital Fairness Act proposal COM(2026) 1100, Art. 17: would ask that notifications are not started without the user, and Annex I point 62 bans pushing a choice the user did not make; browsers already block such prompts.

- **How:** In the load with JavaScript of every own page, without any click, records calls of `Notification.requestPermission` and `PushManager.subscribe` with the first script on the stack (`src/capture.ts`) and warns for each, naming the service (`data/third-parties.yml` through the scan context) or the own script; info instead of no finding when a page did not load with JavaScript.
- **Fix:** Ask for notification permission only after the visitor clicks a button that says what they will get.
- **Sources:** [commission.europa.eu](https://commission.europa.eu/document/download/0575d59f-554f-4a9e-b54b-e6b717175809_en?filename=Proposal%20for%20a%20Digital%20Fairness%20Act_0.pdf), [notifications.spec.whatwg.org](https://notifications.spec.whatwg.org/) · reviewed 2026-11-22 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.11.0/checks/dfa/push-on-load)

## LEG-DFA-005

**Limited-time offers say when they end** · low · Website · No legal basis: Digital Fairness Act proposal COM(2026) 1100, Annex I point 14: would ban a limited-time offer that does not say how long it lasts.

- **How:** On every visited own page but the legal pages, both loads, finds limited-time claims (`limited_time`: "Nur heute", "Angebot endet bald", "limited time") and warns when neither that text block nor the one before or after it (`context_lines` in `data/thresholds.yml`) holds a date or time (`date` in `data/shop.yml`, `date_words`); a date shown only in an image or a timer is not seen as a date unless it is text. Whether a stated end is true needs a second visit (not checked).
- **Runs:** only with `sales: true`
- **Fix:** Next to every limited offer, give its end as a date and time ("gültig bis 30.11.2026, 23:59 Uhr"), and end it then.
- **Sources:** [commission.europa.eu](https://commission.europa.eu/document/download/a0539d90-2758-48e5-9010-1e856030d166_en?filename=Annexes%20to%20the%20Proposal%20for%20a%20Digital%20Fairness%20Act.pdf) · reviewed 2026-11-22 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.11.0/checks/dfa/offer-duration)

## LEG-DFA-006

**Free trials and renewals send a reminder** · low · Repository · No legal basis: Digital Fairness Act proposal COM(2026) 1100, Art. 20 to 22: would require a reminder before a free trial turns paid and before a subscription renews.

- **How:** When the project uses a payment provider (`packages:` of `purpose: payment` in `data/third-parties.yml`), finds code that starts a free trial or creates a recurring plan (`trial`, `recurring` in `data/subscription-billing.yml`) and gives info when no code handles the provider's event before the trial ends or the plan renews, nor sends its own reminder (`trial_reminder`, `renewal_reminder`); info instead of no finding when a code file could not be read. Reminder emails the provider sends by a dashboard setting are not visible.
- **Runs:** only with `subscriptions: true`
- **Fix:** Send a reminder before a trial turns paid and before a subscription renews: handle the provider's event (Stripe customer.subscription.trial_will_end and invoice.upcoming) or turn on the provider's own reminder emails.
- **Sources:** [commission.europa.eu](https://commission.europa.eu/document/download/0575d59f-554f-4a9e-b54b-e6b717175809_en?filename=Proposal%20for%20a%20Digital%20Fairness%20Act_0.pdf), [docs.stripe.com](https://docs.stripe.com/billing/subscriptions/trials), [docs.stripe.com](https://docs.stripe.com/api/events/types) · reviewed 2026-11-22 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.11.0/checks/dfa/subscription-reminders)

## LEG-DFA-008

**Renewal and trial terms are as visible as the price** · low · Website · No legal basis: Digital Fairness Act proposal COM(2026) 1100, Annex I point 60: would ban showing the automatic renewal of a subscription less prominently than its price.

- **How:** In the load with JavaScript of every own page, finds a block with a price (`price` in `data/shop.yml`) per period (`price_period`) and the blocks that name a renewal or a trial (`auto_renewal`, `free_trial`), and warns when even the most visible of them is smaller than `min_font_ratio` of the font size most of the page's text has or has a WCAG contrast below `min_contrast` (`data/thresholds.yml`); info when the page names no renewal or trial terms at all, or did not load with JavaScript. Terms only in an image, a tooltip or a linked page are not seen.
- **Runs:** only with `subscriptions: true`
- **Fix:** Put the renewal and trial terms right next to the price, in the normal text size and colour, for example "9,99 € / Monat, verlängert sich monatlich, jederzeit kündbar".
- **Sources:** [commission.europa.eu](https://commission.europa.eu/document/download/a0539d90-2758-48e5-9010-1e856030d166_en?filename=Annexes%20to%20the%20Proposal%20for%20a%20Digital%20Fairness%20Act.pdf), [w3.org](https://www.w3.org/TR/WCAG22/#contrast-minimum) · reviewed 2026-11-22 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.11.0/checks/dfa/renewal-prominence)
