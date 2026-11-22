<!-- Generated from checks/**/rule.yml of rechtzeitig v0.10.0 by npm run docs. Edit those, not this page. -->

Imprint, privacy policy, licenses, and for shops and subscriptions the cancellation, withdrawal and order buttons, prices and T&Cs. 32 checks, most severe first. All groups: [Checks](Checks).

## LEG-DE-BTN-001

**Cancellation button for subscriptions** · high · Website · § 312k BGB (German Civil Code)

- **How:** Finds a button labeled "Verträge hier kündigen" on the start page (`cancel` in `lang/*.yml`, else `cancel_similar` on the visible text, which warns) and "jetzt kündigen" (`cancel_confirm`) on its target page; warns when the button leads to an app store (`app_store` in `data/shop.yml`) or the target page shows only a login form (a password field and at most `common.login_form_max_fields` fields in `data/thresholds.yml`, no form for the cancellation itself); info when it cannot be followed.
- **Runs:** only with `subscriptions: true`
- **Fix:** Offer an always available link "Verträge hier kündigen", without login, that leads on the website (not to an app store) to a page with a "jetzt kündigen" button; login data may be fields of the cancellation form there. The Digital Fairness Act proposal (COM(2026) 1100, Art. 23) would require this EU-wide, worded "terminate the contract here" and "confirm the contract termination" in English.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgb/__312k.html), [commission.europa.eu](https://commission.europa.eu/law/law-topic/consumer-protection-law/digital-fairness-act_en) · reviewed 2026-11-21 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/cancellation-button)

## LEG-DE-BTN-002

**Withdrawal button for online contracts** · high · Website · § 356a BGB (German Civil Code, since 19 June 2026)

- **How:** Finds a button labeled "Vertrag widerrufen" on the start page (`withdraw` in `lang/*.yml`, else `withdraw_similar` on the visible text, which warns) and "Widerruf bestätigen" (`withdraw_confirm`) on its target page; warns when the button leads to an app store (`app_store` in `data/shop.yml`) or the target page shows only a login form (a password field and at most `common.login_form_max_fields` fields in `data/thresholds.yml`, no form for the withdrawal itself); info when it cannot be followed.
- **Runs:** only with `sales: true`
- **Fix:** Offer an always available, prominent "Vertrag widerrufen" function leading to a form with a "Widerruf bestätigen" button, on the website and without a login in front of it; confirm receipt electronically. The Digital Fairness Act proposal (COM(2026) 1100, Art. 24) would move this function into the regulation.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgb/__356a.html), [commission.europa.eu](https://commission.europa.eu/law/law-topic/consumer-protection-law/digital-fairness-act_en) · reviewed 2026-11-14 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/withdrawal-button)

## LEG-DE-BTN-003

**Order button "zahlungspflichtig bestellen"** · high · Website · § 312j(3) and (4) BGB (German Civil Code)

- **How:** On every visited page that names a payment method and a total (`checkout_payment`, `checkout_total` in `lang/*.yml`), and in forms with an address field (`address_field` in `data/shop.yml`), reads the button texts: `order_button` gives no finding, `order_wrong` fails on a checkout page and warns in a form, `order_generic` ("Weiter") warns; skipped when no such page is visited.
- **Runs:** only with `sales: true`
- **Fix:** Label the button that sends the order, clearly legible, with nothing but "zahlungspflichtig bestellen" or equally clear wording such as "kaufen". Otherwise no contract is formed. The last step usually sits behind the cart: point the scan at the order summary to check it.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgb/__312j.html) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/order-button)

## LEG-DE-IMP-001

**Imprint is linked and reachable** · high · Website · § 5 DDG (German Digital Services Act)

- **How:** Finds the imprint link on the start page or its hreflang version in the scan language (`imprint`, link words of every language in `lang/*.yml`), loads it and checks HTTP status and that it has text.
- **Fix:** Link the imprint from every page, for example in the footer, labeled "Impressum".
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ddg/__5.html) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/imprint)

## LEG-DE-IMP-002

**Imprint contains the required details** · high · Website · § 5(1) DDG

- **How:** Searches the imprint (linked from the start page or its hreflang version in the scan language) for email, phone or contact form (IBANs ignored), German postcode (register numbers ignored), VAT ID and register number.
- **Fix:** Give name, postal address and email address — a second fast way of contact is recommended (§ 5 Abs. 1 Nr. 2 DDG requires Angaben einschließlich der E-Mail) — plus register entry and VAT ID if you have them.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ddg/__5.html) · reviewed 2026-11-21 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/imprint-details)

## LEG-DE-IMP-004

**Imprint and privacy policy without template data** · high · Repository + website · § 5(1) DDG (German Digital Services Act); Art. 13(1)(a) GDPR

- **How:** Looks for template data (`placeholder` in `lang/*.yml`: Max Mustermann, Musterstraße, Lorem ipsum, [Firmenname], example.com addresses, +49 123 456…, DE123456789) line by line in the live imprint and privacy policy (linked from the start page or its hreflang version in the scan language, using the link words of every language in `lang/*.yml`) and in the repository's legal page files (extensions and paths in `data/legal-texts.yml`); a live hit fails with the repository line it comes from, a hit only in the repository gives info, unread legal files rule out no finding.
- **Fix:** Replace the template data with the provider's real details (name, postal address, email, phone, register, VAT ID) and deploy again.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ddg/__5.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/placeholder-legal-texts)

## LEG-DE-LIC-004

**No network copyleft dependency without a source offer** · high · Repository · §§ 31, 69c No. 4 UrhG (German Copyright Act); AGPL-3.0 § 13; EUPL-1.2 Art. 1, 5

- **How:** Reads the SPDX expressions of production dependencies from lockfiles that carry licenses (`licenses_in_lockfile` in `data/ecosystems.yml`) and flags AGPL, EUPL and OSL-3.0 (`network_copyleft` in `data/licenses.yml`) that no `OR` choice avoids, unless the project itself is under such a license; without a single license read the rule is skipped.
- **Fix:** With AGPL: if you modify the software and offer it to users over a network, you must offer them the source of your version (§ 13), for example with a link on the site. With EUPL, online access already counts as distribution. Libraries used unmodified usually do not trigger § 13; check whether you change them, else replace or license them commercially. A technical hint, not legal advice.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/urhg/__69c.html), [spdx.org](https://spdx.org/licenses/AGPL-3.0-only.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/dec_impl/2017/863/oj) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/network-copyleft)

## LEG-DE-WDR-001

**Withdrawal instructions with the model form and a pointer to the withdrawal function** · high · Website · Art. 246a § 1(2) sentence 1 no. 1 EGBGB with Annex 2, § 356a BGB (since 19 June 2026)

- **How:** Opens the withdrawal instructions linked from the start page or its hreflang version in the scan language (`withdrawal_info`, link words of every language in `lang/*.yml`), else the T&Cs when they contain them (`withdrawal_instruction`), and warns without the model form in the text or a link (`model_form`) or without a note on where the withdrawal function is (`withdraw_function_hint`).
- **Runs:** only with `sales: true`
- **Fix:** Link withdrawal instructions following the model in Annex 1 EGBGB, with the model withdrawal form from Annex 2 and a sentence on where the withdrawal function "Vertrag widerrufen" is ("Sie können Ihr Widerrufsrecht auch online unter … ausüben").
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgbeg/art_246a__1.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgbeg/art_253anlage_1.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgbeg/art_253anlage_2.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgb/__356a.html) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/withdrawal-instruction)

## LEG-EU-DSE-001

**Privacy policy is linked and reachable** · high · Website · Art. 12, 13 GDPR

- **How:** Finds the privacy link on the start page or its hreflang version in the scan language (`privacy`, link words of every language in `lang/*.yml`), loads it and checks HTTP status and that it has text.
- **Fix:** Link the privacy policy from every page, for example in the footer, labeled "Datenschutz".
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/privacy-policy)

## LEG-DE-AGB-001

**Terms and conditions are linked and reachable** · medium · Website · § 312i(1) sentence 1 no. 4 and § 305(2) BGB (German Civil Code)

- **How:** Finds the T&C link on the start page or its hreflang version in the scan language (`terms`, link words of every language in `lang/*.yml`), loads it and checks HTTP status and that it has text; warns without a link, since T&Cs are optional.
- **Runs:** only with `sales: true`
- **Fix:** Link the terms from the start page and the checkout, for example in the footer, labeled "AGB". Customers must be able to open and save them when they sign the contract.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgb/__312i.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgb/__305.html) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/terms-link)

## LEG-DE-IMP-003

**Imprint and privacy policy are linked on every page** · medium · Website · § 5 DDG, Art. 12 GDPR

- **How:** Looks for imprint and privacy links on every visited page of the site, from the load without JavaScript where the load with JavaScript failed.
- **Fix:** Put both links in a shared layout (footer) that every page uses, including apps and sub-sections.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ddg/__5.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/links-on-all-pages)

## LEG-DE-LIC-003

**Copyleft dependencies fit the project license** · medium · Repository · §§ 31, 69c UrhG (German Copyright Act); GPL-2.0 § 2, GPL-3.0 § 5

- **How:** Reads the SPDX expressions of production dependencies from lockfiles that carry licenses (`licenses_in_lockfile` in `data/ecosystems.yml`) and flags GPL or AGPL that no `OR` choice avoids when the project license is not GPL, and GPL-2.0-only against GPLv3, LGPL-3.0 or Apache-2.0; categories and linking exceptions come from `data/licenses.yml`, AGPL without a choice is left to legal/network-copyleft, dev dependencies and weak copyleft (LGPL, MPL, EPL) are not flagged, and without a single license read the rule is skipped.
- **Fix:** If you ship the software (app, library, browser bundle, container image), the whole work must be under the GPL. Replace the dependency, buy a commercial license or put the project under a fitting GPL version. Software used only in-house is not distributed. A technical hint, not legal advice.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/urhg/__69c.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/urhg/__31.html), [spdx.org](https://spdx.org/licenses/GPL-3.0-only.html), [gnu.org](https://www.gnu.org/licenses/license-list.html), [gnu.org](https://www.gnu.org/licenses/gpl-faq.html) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/copyleft-dependencies)

## LEG-DE-LIC-005

**No dependency with usage limits (source-available)** · medium · Repository · § 31 (1) UrhG (German Copyright Act: rights of use limited in content)

- **How:** Reads the SPDX expressions of production dependencies from lockfiles that carry licenses (`licenses_in_lockfile` in `data/ecosystems.yml`) and flags BUSL, SSPL, Elastic, FSL, PolyForm, Commons Clause, non-commercial and proprietary licenses (`source_available` in `data/licenses.yml`) that no `OR` choice avoids; without a single license read the rule is skipped.
- **Fix:** These licenses are not open source: they forbid, for example, production use, a competing offer or commercial use. Compare the license terms with your use; otherwise take the last open version, an open fork or a commercial license. A technical hint, not legal advice.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/urhg/__31.html), [opensource.org](https://opensource.org/osd), [spdx.org](https://spdx.org/licenses/BUSL-1.1.html), [spdx.org](https://spdx.org/licenses/SSPL-1.0.html), [spdx.org](https://spdx.org/licenses/Elastic-2.0.html), [spdx.org](https://spdx.org/licenses/CC-BY-NC-4.0.html) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/source-available-dependencies)

## LEG-DE-PRICE-001

**Prices with VAT, shipping, base price and 30-day price** · medium · Website · §§ 3, 4, 6 and 11 PAngV (German Price Indication Ordinance)

- **How:** On every visited own page, legal and shipping pages left out, that shows a price (`price` in `data/shop.yml`) and a cart or buy link (`shop` in `lang/*.yml`), warns without `vat_included` and `shipping_costs`, for a `quantity` without `unit_price` or `base_price`, for a mandatory fee added on top of the price (`mandatory_fee`: service, booking or cleaning fee; shipping and deposit stay allowed), and for a struck-through price without `lowest_price` unless `rrp` is named.
- **Runs:** only with `sales: true`
- **Fix:** Next to prices, say that they include VAT and whether shipping costs apply ("inkl. MwSt., zzgl. Versand" with a link to the shipping costs). Include fees every buyer pays (service, booking, cleaning fee) in the price instead of adding them with "zzgl.". For goods sold by weight or volume, give the base price (for example "17,98 €/kg"). For every price reduction, give the lowest price of the last 30 days.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/pangv_2022/__3.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/pangv_2022/__4.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/pangv_2022/__6.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/pangv_2022/__11.html), [commission.europa.eu](https://commission.europa.eu/document/download/a0539d90-2758-48e5-9010-1e856030d166_en?filename=Annexes%20to%20the%20Proposal%20for%20a%20Digital%20Fairness%20Act.pdf) · reviewed 2026-11-21 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/price-details)

## LEG-DE-UWG-001

**No made-up stock or viewer numbers** · medium · Repository + website · § 5 Abs. 1 UWG, UWG Anhang Nr. 7 (German Unfair Competition Act)

- **How:** Warns for a random number generator in the project's own code (`random` in `data/dark-patterns.yml`) within `window_lines` (`data/thresholds.yml`) of a stock or viewer claim (`scarcity_claim`), and gives info for social-proof pop-ups the site loads (`purpose: social proof` in `data/third-parties.yml`); info instead of no finding when a code file could not be read or a page did not load with JavaScript.
- **Fix:** Show only real stock and visitor numbers from your shop system, or none. Configure social-proof pop-ups so they show real purchases only. The Digital Fairness Act proposal (Annex I points 53 and 54) would ban false scarcity and popularity claims EU-wide.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/uwg_2004/__5.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/uwg_2004/anhang.html), [commission.europa.eu](https://commission.europa.eu/document/download/a0539d90-2758-48e5-9010-1e856030d166_en?filename=Annexes%20to%20the%20Proposal%20for%20a%20Digital%20Fairness%20Act.pdf) · reviewed 2026-11-21 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/fake-scarcity)

## LEG-DE-UWG-002

**Shown reviews say whether and how they are checked** · medium · Website · § 5b Abs. 3 UWG, UWG Anhang Nr. 23b (German Unfair Competition Act)

- **How:** On the visited pages that show reviews (schema.org `AggregateRating` or `Review` in the served document, `review_count` in the text, or a widget with `purpose: reviews and trust badge` in `data/third-parties.yml`), looks for `review_check` on the page, the T&Cs and the FAQ (`faq`, which the crawler opens); warns without it, gives info when only a widget shows reviews (its notice may sit in its iframe) or when the T&Cs or FAQ are linked but were not read.
- **Runs:** only with `sales: true`
- **Fix:** Say next to the reviews, or on a page linked from there, whether and how you check that reviews come from customers who bought the product (for example "Bewertungen werden nicht geprüft" or "Wir prüfen jede Bewertung anhand der Bestellnummer"). The Digital Fairness Act proposal (Annex I point 36) keeps this duty EU-wide.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/uwg_2004/__5b.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/uwg_2004/anhang.html), [commission.europa.eu](https://commission.europa.eu/document/download/a0539d90-2758-48e5-9010-1e856030d166_en?filename=Annexes%20to%20the%20Proposal%20for%20a%20Digital%20Fairness%20Act.pdf) · reviewed 2026-11-21 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/review-verification)

## LEG-DE-UWG-003

**Affiliate links are labelled as advertising** · medium · Website · § 5a Abs. 4 UWG, UWG Anhang Nr. 11 (German Unfair Competition Act), § 6 Abs. 1 Nr. 1 DDG

- **How:** On every visited page of the site, both loads, finds links of affiliate networks by host, query parameter and path (`data/affiliate.yml`) and warns when neither the page text nor the link's label says `ad_label` ("Anzeige", "Affiliate-Link", "advertisement"); a label inside an image or only in rel="sponsored" (a hint for search engines, not for people) is not seen.
- **Fix:** Mark affiliate links and paid content where readers see them, for example "Anzeige" above the article or "*Affiliate-Link" next to the link with a short explanation. The Digital Fairness Act proposal (Art. 11) would ask for the words "advertisement" or "commercial collaboration".
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/uwg_2004/__5a.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/uwg_2004/anhang.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ddg/__6.html), [commission.europa.eu](https://commission.europa.eu/document/download/0575d59f-554f-4a9e-b54b-e6b717175809_en?filename=Proposal%20for%20a%20Digital%20Fairness%20Act_0.pdf) · reviewed 2026-11-21 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/advertising-label)

## LEG-EU-DSE-002

**Privacy policy covers the required topics** · medium · Website · Art. 13 GDPR

- **How:** Searches the privacy policy (linked from the start page or its hreflang version in the scan language) for 11 topics (`controller`, `storage_period`, `right_*` ... in `lang/*.yml`).
- **Fix:** Add the missing topics: controller, legal basis, storage period, data subject rights, right to complain.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/privacy-policy-details)

## LEG-EU-DSE-003

**Forms link to the privacy policy** · medium · Website · Art. 13(1) GDPR

- **How:** For every form with email, name, phone, address or birth date fields, looks for a privacy link or wording (`privacy` in `lang/*.yml`) inside the form or its container. Ignores login forms.
- **Fix:** Explain next to the form what the data is used for and link the privacy policy.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/form-privacy-notice)

## LEG-EU-ODR-001

**No link to the closed EU dispute platform** · medium · Website · Regulation (EU) 2024/3228

- **How:** Looks for links to or mentions of the closed EU dispute platform (`odr` in `data/outdated-links.yml`) on every visited page, from the load without JavaScript where the load with JavaScript failed; info when no page loaded.
- **Fix:** Remove the link and the notice. The platform closed on 20 July 2025. The statement under § 36 VSBG on whether you take part in consumer dispute resolution stays required, unless you have 10 employees or fewer.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2024/3228/oj), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/vsbg/__36.html) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/odr-link)

## LEG-DE-AGB-002

**T&Cs: at most one month notice after an automatic renewal** · low · Website · § 309 Nr. 9 BGB (German Civil Code)

- **How:** In the T&Cs linked from the start page (`terms`), reads notice periods (`notice_period`) and automatic renewal terms (`renewal_term`) with their number and unit (`period_week`, `period_month`, `period_year`) and warns for one longer than `max_notice_months` or `max_renewal_months` (`data/thresholds.yml`); info when the T&Cs are linked but could not be read. Text heuristics: the matched sentence is shown.
- **Runs:** only with `subscriptions: true`
- **Fix:** For consumer contracts that renew on their own: let them continue for an indefinite period after the first term, cancellable at any time with at most one month notice. The Digital Fairness Act proposal (Art. 21) would set the same rule EU-wide.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgb/__309.html), [commission.europa.eu](https://commission.europa.eu/document/download/0575d59f-554f-4a9e-b54b-e6b717175809_en?filename=Proposal%20for%20a%20Digital%20Fairness%20Act_0.pdf) · reviewed 2026-11-21 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/notice-period)

## LEG-DE-LIC-002

**The project's own license is clear** · low · Repository · § 31 UrhG (German Copyright Act: rights of use)

- **How:** Reads the license fields of package.json, composer.json, Cargo.toml and pyproject.toml in the root and the license files (LICENSE*, COPYING*, UNLICENSE, REUSE LICENSES/), checks the ids against `data/spdx.yml`, warns when manifests and files name different licenses, and compares MIT, ISC, 0BSD, BSD and Apache-2.0 texts word pair by word pair with `data/license-texts.yml`, with the limit in `data/thresholds.yml`.
- **Fix:** Pick one license, write its SPDX id (for example MIT, GPL-3.0-or-later) into every manifest and add the unchanged license text as LICENSE. Without a license nobody may use the code; that is fine for private code. A technical hint, not legal advice.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/urhg/__31.html), [spdx.org](https://spdx.org/licenses/), [docs.npmjs.com](https://docs.npmjs.com/cli/v11/configuring-npm/package-json) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/project-license)

## LEG-DE-LIC-006

**Every dependency's license is known** · low · Repository · § 31 UrhG (German Copyright Act: rights of use)

- **How:** Lists production dependencies whose lockfile license (`licenses_in_lockfile` in `data/ecosystems.yml`) is missing, UNLICENSED, UNKNOWN, NOASSERTION, `SEE LICENSE IN`, a LicenseRef or no SPDX id from `data/spdx.yml`, and names lockfiles without license data, unreadable lockfiles and package files without a parser (RepoContext.coverage), so a gap is a skip or info, never no finding.
- **Fix:** Look up the license of each listed dependency in its repository or registry. With npm, UNLICENSED means no rights of use. With "SEE LICENSE IN", read the named text. Check ecosystems without license data in their lockfile with a separate tool. A technical hint, not legal advice.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/urhg/__31.html), [spdx.org](https://spdx.org/licenses/), [docs.npmjs.com](https://docs.npmjs.com/cli/v11/configuring-npm/package-json) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/unknown-licenses)

## LEG-DE-LIC-007

**No dependency past a license change** · low · Repository · § 31 (1) UrhG (German Copyright Act: rights of use)

- **How:** Compares the locked version of every production dependency, in every ecosystem, with the first version under a new license in `data/relicensing.yml` (checked entries with their source) and names the old license and an open fork; gives info instead of no finding when a lockfile could not be read.
- **Fix:** Read the new license of the named version. If it does not fit your use, stay on the last version under the old license (without new security fixes) or move to the named fork. A technical hint, not legal advice.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/urhg/__31.html), [spdx.org](https://spdx.org/licenses/BUSL-1.1.html) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/relicensed-dependencies)

## LEG-DE-LIC-008

**Licenses of AI models in use are known** · low · Repository · § 31 (1) UrhG (German Copyright Act); the model's license terms

- **How:** Finds Hugging Face model ids (`org/name`, huggingface.co URLs) in code and configuration outside fixtures, tests, lockfiles and `skip_files`, and model weight files by extension, and maps ids and file names with `data/ai-models.yml` to licenses that forbid commercial use (warn) or set conditions such as a use policy, a user or revenue limit or an attribution (info); weight files without a known name are listed with an unknown license.
- **Fix:** Read the model's license and compare it with your use: keep non-commercial models out of the product; with Llama, for example, show "Built with Llama" and follow the use policy (multimodal Llama 3.2 and Llama 4 models: no license for companies based in the EU). For weights of unknown origin, record source and license. A technical hint, not legal advice.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/urhg/__31.html), [llama.com](https://www.llama.com/llama3_1/license/), [llama.com](https://www.llama.com/llama4/use-policy/), [ai.google.dev](https://ai.google.dev/gemma/terms), [spdx.org](https://spdx.org/licenses/CC-BY-NC-4.0.html) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/ai-model-licenses)

## LEG-DE-REF-001

**Imprint and privacy policy name no repealed laws** · low · Website · DDG and TDDDG (since 14 May 2024), MStV (since 7 Nov 2020), CJEU C-311/18 on the Privacy Shield

- **How:** Searches the imprint and the privacy policy (linked from the start page or its hreflang version in the scan language, using the link words of every language in `lang/*.yml`) for the old names in `data/outdated-laws.yml` (TMG, TTDSG, RStV, Privacy Shield) and ignores a page that also names what applies instead.
- **Fix:** Replace TMG with DDG (imprint: § 5 DDG), TTDSG with TDDDG (§ 25 TDDDG), RStV with MStV (§ 18(2) MStV); base US transfers on the EU-US Data Privacy Framework or standard contractual clauses instead of the Privacy Shield.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ddg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/), [gesetze-bayern.de](https://www.gesetze-bayern.de/Content/Document/MStV), [eur-lex.europa.eu](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62018CJ0311) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/outdated-references)

## LEG-EU-FAIR-001

**No strike-through price against the RRP** · info · Website · No legal basis: Digital Fairness Act proposal COM(2026) 1100, not law: Annex I point 11 and recital 105 would allow a struck-through reference price only for a competitor's current price or new against used, not the manufacturer's recommended price (RRP, UVP).

- **How:** On every own page with JavaScript that shows a price (`price` in `data/shop.yml`) and a cart or buy link (`shop`), gives info for a struck-through price next to a recommended retail price (`rrp`); info instead of no finding when a page did not load with JavaScript.
- **Runs:** only with `sales: true`
- **Fix:** Compare with the RRP without striking it through, or strike through only your own earlier price with the lowest price of the last 30 days (§ 11 PAngV).
- **Sources:** [commission.europa.eu](https://commission.europa.eu/document/download/a0539d90-2758-48e5-9010-1e856030d166_en?filename=Annexes%20to%20the%20Proposal%20for%20a%20Digital%20Fairness%20Act.pdf), [commission.europa.eu](https://commission.europa.eu/document/download/0575d59f-554f-4a9e-b54b-e6b717175809_en?filename=Proposal%20for%20a%20Digital%20Fairness%20Act_0.pdf) · reviewed 2026-11-21 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/reference-price)

## LEG-EU-FAIR-002

**No fake notifications in the page title** · info · Website · No legal basis: Digital Fairness Act proposal COM(2026) 1100, not law: Annex I point 61 would ban notifications that claim a message or an event that did not happen.

- **How:** In the load with JavaScript of every own page, without any click, records each document title from the first script on (`src/capture.ts`) and gives info when one claims a message or calls the visitor back (`fake_notification`: "(1) …", "Neue Nachricht", "Come back"); info instead of no finding when a page did not load with JavaScript. A title that changes only when the tab is in the background is not seen, and neither is a badge on a chat widget.
- **Fix:** Change the page title only for real events the visitor asked for, never to a message count or a "come back" text.
- **Sources:** [commission.europa.eu](https://commission.europa.eu/document/download/a0539d90-2758-48e5-9010-1e856030d166_en?filename=Annexes%20to%20the%20Proposal%20for%20a%20Digital%20Fairness%20Act.pdf) · reviewed 2026-11-21 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/fake-notification)

## LEG-EU-FAIR-003

**No notification prompt the visitor did not ask for** · info · Website · No legal basis: Digital Fairness Act proposal COM(2026) 1100, not law: Art. 17 would ask that notifications are not started without the user, and Annex I point 62 bans pushing a choice the user did not make; browsers already block such prompts.

- **How:** In the load with JavaScript of every own page, without any click, records calls of `Notification.requestPermission` and `PushManager.subscribe` with the first script on the stack (`src/capture.ts`) and gives info for each, naming the service (`data/third-parties.yml` through the scan context) or the own script; info instead of no finding when a page did not load with JavaScript.
- **Fix:** Ask for notification permission only after the visitor clicks a button that says what they will get.
- **Sources:** [commission.europa.eu](https://commission.europa.eu/document/download/0575d59f-554f-4a9e-b54b-e6b717175809_en?filename=Proposal%20for%20a%20Digital%20Fairness%20Act_0.pdf), [notifications.spec.whatwg.org](https://notifications.spec.whatwg.org/) · reviewed 2026-11-21 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/push-on-load)

## LEG-EU-FAIR-004

**Saying no is not worded to shame** · info · Website · No legal basis: Digital Fairness Act proposal COM(2026) 1100, not law: Annex I point 56 would ban wording that makes refusing an offer sound shameful (confirmshaming).

- **How:** On every visited own page, both loads, gives info for each visible link or button whose text uses shaming words (`shaming`, also read by `privacy/consent-equal-choice` for consent banners, whose buttons are left out here), for example in newsletter and discount pop-ups; info instead of no finding when a page did not load with JavaScript, since pop-ups come from scripts. Pop-ups that open only on a click or when leaving the page are not seen.
- **Fix:** Label the refusal neutrally, for example "Nein, danke" or "No thanks".
- **Sources:** [commission.europa.eu](https://commission.europa.eu/document/download/a0539d90-2758-48e5-9010-1e856030d166_en?filename=Annexes%20to%20the%20Proposal%20for%20a%20Digital%20Fairness%20Act.pdf) · reviewed 2026-11-21 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/confirmshaming)

## LEG-EU-FAIR-005

**Limited-time offers say when they end** · info · Website · No legal basis: Digital Fairness Act proposal COM(2026) 1100, not law: Annex I point 14 would ban a limited-time offer that does not say how long it lasts.

- **How:** On every visited own page but the legal pages, both loads, finds limited-time claims (`limited_time`: "Nur heute", "Angebot endet bald", "limited time") and gives info when neither that text block nor the one before or after it (`context_lines` in `data/thresholds.yml`) holds a date or time (`date` in `data/shop.yml`, `date_words`); a date shown only in an image or a timer is not seen as a date unless it is text. Whether a stated end is true needs a second visit (not checked).
- **Runs:** only with `sales: true`
- **Fix:** Next to every limited offer, give its end as a date and time ("gültig bis 30.11.2026, 23:59 Uhr"), and end it then.
- **Sources:** [commission.europa.eu](https://commission.europa.eu/document/download/a0539d90-2758-48e5-9010-1e856030d166_en?filename=Annexes%20to%20the%20Proposal%20for%20a%20Digital%20Fairness%20Act.pdf) · reviewed 2026-11-21 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/offer-duration)

## LEG-EU-FAIR-006

**Free trials and renewals send a reminder** · info · Repository · No legal basis: Digital Fairness Act proposal COM(2026) 1100, not law: Art. 20 to 22 would require a reminder before a free trial turns paid and before a subscription renews.

- **How:** When the project uses a payment provider (`packages:` of `purpose: payment` in `data/third-parties.yml`), finds code that starts a free trial or creates a recurring plan (`trial`, `recurring` in `data/subscription-billing.yml`) and gives info when no code handles the provider's event before the trial ends or the plan renews, nor sends its own reminder (`trial_reminder`, `renewal_reminder`); info instead of no finding when a code file could not be read. Reminder emails the provider sends by a dashboard setting are not visible.
- **Runs:** only with `subscriptions: true`
- **Fix:** Send a reminder before a trial turns paid and before a subscription renews: handle the provider's event (Stripe customer.subscription.trial_will_end and invoice.upcoming) or turn on the provider's own reminder emails.
- **Sources:** [commission.europa.eu](https://commission.europa.eu/document/download/0575d59f-554f-4a9e-b54b-e6b717175809_en?filename=Proposal%20for%20a%20Digital%20Fairness%20Act_0.pdf), [docs.stripe.com](https://docs.stripe.com/billing/subscriptions/trials), [docs.stripe.com](https://docs.stripe.com/api/events/types) · reviewed 2026-11-21 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/legal/subscription-reminders)
