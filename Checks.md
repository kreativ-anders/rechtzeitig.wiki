<!-- Generated from checks/**/rule.yml of rechtzeitig v0.8.0. Edit rule.yml, not this page. -->

All 100 checks. Each names its legal basis and primary sources; findings are risk hints, not legal advice.

**Scope** says what a check reads: *Website* runs with a `url`, *Repository* when `actions/checkout` runs before rechtzeitig, *Repository + website* needs both. `modules` picks groups or scopes, see [Inputs](Workflow#inputs). To turn one rule off: [Turning a rule off](Workflow#turning-a-rule-off).

| Group | Checks |
|---|---|
| [Legal](#legal) | 22 |
| [Privacy and consent](#privacy-and-consent) | 16 |
| [Security](#security) | 42 |
| [Sustainability](#sustainability) | 7 |
| [Accessibility](#accessibility) | 9 |
| [Code quality](#code-quality) | 4 |

## Legal

Imprint, privacy policy, licenses, and for shops and subscriptions the cancellation, withdrawal and order buttons, prices and T&Cs.

### LEG-DE-BTN-001

**Cancellation button for subscriptions** · high · Website · § 312k BGB (German Civil Code)

- **How:** Finds a button labeled "Verträge hier kündigen" on the start page (`cancel` in `lang/*.yml`, else `cancel_similar` on the visible text, which warns) and "jetzt kündigen" (`cancel_confirm`) on its target page; warns when the button leads to an app store (`app_store` in `data/shop.yml`) or the target page shows only a login form (a password field and at most `common.login_form_max_fields` fields in `data/thresholds.yml`, no form for the cancellation itself); info when it cannot be followed.
- **Runs:** only with `subscriptions: true`
- **Fix:** Offer an always available link "Verträge hier kündigen", without login, that leads on the website (not to an app store) to a page with a "jetzt kündigen" button; login data may be fields of the cancellation form there. The Digital Fairness Act proposal (COM(2026) 1100, Art. 23) would require this EU-wide, worded "terminate the contract here" and "confirm the contract termination" in English.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgb/__312k.html), [commission.europa.eu](https://commission.europa.eu/law/law-topic/consumer-protection-law/digital-fairness-act_en) · reviewed 2026-11-14 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/cancellation-button)

### LEG-DE-BTN-002

**Withdrawal button for online contracts** · high · Website · § 356a BGB (German Civil Code, since 19 June 2026)

- **How:** Finds a button labeled "Vertrag widerrufen" on the start page (`withdraw` in `lang/*.yml`, else `withdraw_similar` on the visible text, which warns) and "Widerruf bestätigen" (`withdraw_confirm`) on its target page; warns when the button leads to an app store (`app_store` in `data/shop.yml`) or the target page shows only a login form (a password field and at most `common.login_form_max_fields` fields in `data/thresholds.yml`, no form for the withdrawal itself); info when it cannot be followed.
- **Runs:** only with `sales: true`
- **Fix:** Offer an always available, prominent "Vertrag widerrufen" function leading to a form with a "Widerruf bestätigen" button, on the website and without a login in front of it; confirm receipt electronically. The Digital Fairness Act proposal (COM(2026) 1100, Art. 24) would move this function into the regulation.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgb/__356a.html), [commission.europa.eu](https://commission.europa.eu/law/law-topic/consumer-protection-law/digital-fairness-act_en) · reviewed 2026-11-14 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/withdrawal-button)

### LEG-DE-BTN-003

**Order button "zahlungspflichtig bestellen"** · high · Website · § 312j(3) and (4) BGB (German Civil Code)

- **How:** On every visited page that names a payment method and a total (`checkout_payment`, `checkout_total` in `lang/*.yml`), and in forms with an address field (`address_field` in `data/shop.yml`), reads the button texts: `order_button` gives no finding, `order_wrong` fails on a checkout page and warns in a form, `order_generic` ("Weiter") warns; skipped when no such page is visited.
- **Runs:** only with `sales: true`
- **Fix:** Label the button that sends the order, clearly legible, with nothing but "zahlungspflichtig bestellen" or equally clear wording such as "kaufen". Otherwise no contract is formed. The last step usually sits behind the cart: point the scan at the order summary to check it.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgb/__312j.html) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/order-button)

### LEG-DE-IMP-001

**Imprint is linked and reachable** · high · Website · § 5 DDG (German Digital Services Act)

- **How:** Finds the imprint link on the start page or its hreflang version in the scan language (`imprint`, link words of every language in `lang/*.yml`), loads it and checks HTTP status and that it has text.
- **Fix:** Link the imprint from every page, for example in the footer, labeled "Impressum".
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ddg/__5.html) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/imprint)

### LEG-DE-IMP-002

**Imprint contains the required details** · high · Website · § 5(1) DDG

- **How:** Searches the imprint (linked from the start page or its hreflang version in the scan language) for email, phone or contact form (IBANs ignored), German postcode (register numbers ignored), VAT ID and register number.
- **Fix:** Give name, postal address, email address and a second fast way of contact, plus register entry and VAT ID if you have them.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ddg/__5.html) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/imprint-details)

### LEG-DE-IMP-004

**Imprint and privacy policy without template data** · high · Repository + website · § 5(1) DDG (German Digital Services Act); Art. 13(1)(a) GDPR

- **How:** Looks for template data (`placeholder` in `lang/*.yml`: Max Mustermann, Musterstraße, Lorem ipsum, [Firmenname], example.com addresses, +49 123 456…, DE123456789) line by line in the live imprint and privacy policy (linked from the start page or its hreflang version in the scan language, using the link words of every language in `lang/*.yml`) and in the repository's legal page files (extensions and paths in `data/legal-texts.yml`); a live hit fails with the repository line it comes from, a hit only in the repository gives info, unread legal files rule out no finding.
- **Fix:** Replace the template data with the provider's real details (name, postal address, email, phone, register, VAT ID) and deploy again.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ddg/__5.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/placeholder-legal-texts)

### LEG-DE-LIC-004

**No network copyleft dependency without a source offer** · high · Repository · §§ 31, 69c No. 4 UrhG (German Copyright Act); AGPL-3.0 § 13; EUPL-1.2 Art. 1, 5

- **How:** Reads the SPDX expressions of production dependencies from lockfiles that carry licenses (`licenses_in_lockfile` in `data/ecosystems.yml`) and flags AGPL, EUPL and OSL-3.0 (`network_copyleft` in `data/licenses.yml`) that no `OR` choice avoids, unless the project itself is under such a license; without a single license read the rule is skipped.
- **Fix:** With AGPL: if you modify the software and offer it to users over a network, you must offer them the source of your version (§ 13), for example with a link on the site. With EUPL, online access already counts as distribution. Libraries used unmodified usually do not trigger § 13; check whether you change them, else replace or license them commercially. A technical hint, not legal advice.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/urhg/__69c.html), [spdx.org](https://spdx.org/licenses/AGPL-3.0-only.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/dec_impl/2017/863/oj) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/network-copyleft)

### LEG-DE-WDR-001

**Withdrawal instructions with the model form and a pointer to the withdrawal function** · high · Website · Art. 246a § 1(2) sentence 1 no. 1 EGBGB with Annex 2, § 356a BGB (since 19 June 2026)

- **How:** Opens the withdrawal instructions linked from the start page or its hreflang version in the scan language (`withdrawal_info`, link words of every language in `lang/*.yml`), else the T&Cs when they contain them (`withdrawal_instruction`), and warns without the model form in the text or a link (`model_form`) or without a note on where the withdrawal function is (`withdraw_function_hint`).
- **Runs:** only with `sales: true`
- **Fix:** Link withdrawal instructions following the model in Annex 1 EGBGB, with the model withdrawal form from Annex 2 and a sentence on where the withdrawal function "Vertrag widerrufen" is ("Sie können Ihr Widerrufsrecht auch online unter … ausüben").
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgbeg/art_246a__1.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgbeg/art_253anlage_1.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgbeg/art_253anlage_2.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgb/__356a.html) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/withdrawal-instruction)

### LEG-EU-DSE-001

**Privacy policy is linked and reachable** · high · Website · Art. 12, 13 GDPR

- **How:** Finds the privacy link on the start page or its hreflang version in the scan language (`privacy`, link words of every language in `lang/*.yml`), loads it and checks HTTP status and that it has text.
- **Fix:** Link the privacy policy from every page, for example in the footer, labeled "Datenschutz".
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/privacy-policy)

### LEG-DE-AGB-001

**Terms and conditions are linked and reachable** · medium · Website · § 312i(1) sentence 1 no. 4 and § 305(2) BGB (German Civil Code)

- **How:** Finds the T&C link on the start page or its hreflang version in the scan language (`terms`, link words of every language in `lang/*.yml`), loads it and checks HTTP status and that it has text; warns without a link, since T&Cs are optional.
- **Runs:** only with `sales: true`
- **Fix:** Link the terms from the start page and the checkout, for example in the footer, labeled "AGB". Customers must be able to open and save them when they sign the contract.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgb/__312i.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bgb/__305.html) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/terms-link)

### LEG-DE-IMP-003

**Imprint and privacy policy are linked on every page** · medium · Website · § 5 DDG, Art. 12 GDPR

- **How:** Looks for imprint and privacy links on every visited page of the site, from the load without JavaScript where the load with JavaScript failed.
- **Fix:** Put both links in a shared layout (footer) that every page uses, including apps and sub-sections.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ddg/__5.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/links-on-all-pages)

### LEG-DE-LIC-003

**Copyleft dependencies fit the project license** · medium · Repository · §§ 31, 69c UrhG (German Copyright Act); GPL-2.0 § 2, GPL-3.0 § 5

- **How:** Reads the SPDX expressions of production dependencies from lockfiles that carry licenses (`licenses_in_lockfile` in `data/ecosystems.yml`) and flags GPL or AGPL that no `OR` choice avoids when the project license is not GPL, and GPL-2.0-only against GPLv3, LGPL-3.0 or Apache-2.0; categories and linking exceptions come from `data/licenses.yml`, AGPL without a choice is left to legal/network-copyleft, dev dependencies and weak copyleft (LGPL, MPL, EPL) are not flagged, and without a single license read the rule is skipped.
- **Fix:** If you ship the software (app, library, browser bundle, container image), the whole work must be under the GPL. Replace the dependency, buy a commercial license or put the project under a fitting GPL version. Software used only in-house is not distributed. A technical hint, not legal advice.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/urhg/__69c.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/urhg/__31.html), [spdx.org](https://spdx.org/licenses/GPL-3.0-only.html), [gnu.org](https://www.gnu.org/licenses/license-list.html), [gnu.org](https://www.gnu.org/licenses/gpl-faq.html) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/copyleft-dependencies)

### LEG-DE-LIC-005

**No dependency with usage limits (source-available)** · medium · Repository · § 31 (1) UrhG (German Copyright Act: rights of use limited in content)

- **How:** Reads the SPDX expressions of production dependencies from lockfiles that carry licenses (`licenses_in_lockfile` in `data/ecosystems.yml`) and flags BUSL, SSPL, Elastic, FSL, PolyForm, Commons Clause, non-commercial and proprietary licenses (`source_available` in `data/licenses.yml`) that no `OR` choice avoids; without a single license read the rule is skipped.
- **Fix:** These licenses are not open source: they forbid, for example, production use, a competing offer or commercial use. Compare the license terms with your use; otherwise take the last open version, an open fork or a commercial license. A technical hint, not legal advice.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/urhg/__31.html), [opensource.org](https://opensource.org/osd), [spdx.org](https://spdx.org/licenses/BUSL-1.1.html), [spdx.org](https://spdx.org/licenses/SSPL-1.0.html), [spdx.org](https://spdx.org/licenses/Elastic-2.0.html), [spdx.org](https://spdx.org/licenses/CC-BY-NC-4.0.html) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/source-available-dependencies)

### LEG-DE-PRICE-001

**Prices with VAT, shipping, base price and 30-day price** · medium · Website · §§ 3, 4, 6 and 11 PAngV (German Price Indication Ordinance)

- **How:** On every visited own page, legal and shipping pages left out, that shows a price (`price` in `data/shop.yml`) and a cart or buy link (`shop` in `lang/*.yml`), warns without `vat_included` and `shipping_costs`, for a `quantity` without `unit_price` or `base_price`, and for a struck-through price without `lowest_price` unless `rrp` is named.
- **Runs:** only with `sales: true`
- **Fix:** Next to prices, say that they include VAT and whether shipping costs apply ("inkl. MwSt., zzgl. Versand" with a link to the shipping costs). For goods sold by weight or volume, give the base price (for example "17,98 €/kg"). For every price reduction, give the lowest price of the last 30 days.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/pangv_2022/__3.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/pangv_2022/__4.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/pangv_2022/__6.html), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/pangv_2022/__11.html) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/price-details)

### LEG-EU-DSE-002

**Privacy policy covers the required topics** · medium · Website · Art. 13 GDPR

- **How:** Searches the privacy policy (linked from the start page or its hreflang version in the scan language) for 11 topics (`controller`, `storage_period`, `right_*` ... in `lang/*.yml`).
- **Fix:** Add the missing topics: controller, legal basis, storage period, data subject rights, right to complain.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/privacy-policy-details)

### LEG-EU-DSE-003

**Forms link to the privacy policy** · medium · Website · Art. 13(1) GDPR

- **How:** For every form with email, name, phone, address or birth date fields, looks for a privacy link or wording (`privacy` in `lang/*.yml`) inside the form or its container. Ignores login forms.
- **Fix:** Explain next to the form what the data is used for and link the privacy policy.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/form-privacy-notice)

### LEG-EU-ODR-001

**No link to the closed EU dispute platform** · medium · Website · Regulation (EU) 2024/3228

- **How:** Looks for links to or mentions of the closed EU dispute platform (`odr` in `data/outdated-links.yml`) on every visited page, from the load without JavaScript where the load with JavaScript failed; info when no page loaded.
- **Fix:** Remove the link and the notice. The platform closed on 20 July 2025. The statement under § 36 VSBG on whether you take part in consumer dispute resolution stays required, unless you have 10 employees or fewer.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2024/3228/oj), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/vsbg/__36.html) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/odr-link)

### LEG-DE-LIC-002

**The project's own license is clear** · low · Repository · § 31 UrhG (German Copyright Act: rights of use)

- **How:** Reads the license fields of package.json, composer.json, Cargo.toml and pyproject.toml in the root and the license files (LICENSE*, COPYING*, UNLICENSE, REUSE LICENSES/), checks the ids against `data/spdx.yml`, warns when manifests and files name different licenses, and compares MIT, ISC, 0BSD, BSD and Apache-2.0 texts word pair by word pair with `data/license-texts.yml`, with the limit in `data/thresholds.yml`.
- **Fix:** Pick one license, write its SPDX id (for example MIT, GPL-3.0-or-later) into every manifest and add the unchanged license text as LICENSE. Without a license nobody may use the code; that is fine for private code. A technical hint, not legal advice.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/urhg/__31.html), [spdx.org](https://spdx.org/licenses/), [docs.npmjs.com](https://docs.npmjs.com/cli/v11/configuring-npm/package-json) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/project-license)

### LEG-DE-LIC-006

**Every dependency's license is known** · low · Repository · § 31 UrhG (German Copyright Act: rights of use)

- **How:** Lists production dependencies whose lockfile license (`licenses_in_lockfile` in `data/ecosystems.yml`) is missing, UNLICENSED, UNKNOWN, NOASSERTION, `SEE LICENSE IN`, a LicenseRef or no SPDX id from `data/spdx.yml`, and names lockfiles without license data, unreadable lockfiles and package files without a parser (RepoContext.coverage), so a gap is a skip or info, never no finding.
- **Fix:** Look up the license of each listed dependency in its repository or registry. With npm, UNLICENSED means no rights of use. With "SEE LICENSE IN", read the named text. Check ecosystems without license data in their lockfile with a separate tool. A technical hint, not legal advice.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/urhg/__31.html), [spdx.org](https://spdx.org/licenses/), [docs.npmjs.com](https://docs.npmjs.com/cli/v11/configuring-npm/package-json) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/unknown-licenses)

### LEG-DE-LIC-007

**No dependency past a license change** · low · Repository · § 31 (1) UrhG (German Copyright Act: rights of use)

- **How:** Compares the locked version of every production dependency, in every ecosystem, with the first version under a new license in `data/relicensing.yml` (checked entries with their source) and names the old license and an open fork; gives info instead of no finding when a lockfile could not be read.
- **Fix:** Read the new license of the named version. If it does not fit your use, stay on the last version under the old license (without new security fixes) or move to the named fork. A technical hint, not legal advice.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/urhg/__31.html), [spdx.org](https://spdx.org/licenses/BUSL-1.1.html) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/relicensed-dependencies)

### LEG-DE-LIC-008

**Licenses of AI models in use are known** · low · Repository · § 31 (1) UrhG (German Copyright Act); the model's license terms

- **How:** Finds Hugging Face model ids (`org/name`, huggingface.co URLs) in code and configuration outside fixtures, tests, lockfiles and `skip_files`, and model weight files by extension, and maps ids and file names with `data/ai-models.yml` to licenses that forbid commercial use (warn) or set conditions such as a use policy, a user or revenue limit or an attribution (info); weight files without a known name are listed with an unknown license.
- **Fix:** Read the model's license and compare it with your use: keep non-commercial models out of the product; with Llama, for example, show "Built with Llama" and follow the use policy (multimodal Llama 3.2 and Llama 4 models: no license for companies based in the EU). For weights of unknown origin, record source and license. A technical hint, not legal advice.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/urhg/__31.html), [llama.com](https://www.llama.com/llama3_1/license/), [llama.com](https://www.llama.com/llama4/use-policy/), [ai.google.dev](https://ai.google.dev/gemma/terms), [spdx.org](https://spdx.org/licenses/CC-BY-NC-4.0.html) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/ai-model-licenses)

### LEG-DE-REF-001

**Imprint and privacy policy name no repealed laws** · low · Website · DDG and TDDDG (since 14 May 2024), MStV (since 7 Nov 2020), CJEU C-311/18 on the Privacy Shield

- **How:** Searches the imprint and the privacy policy (linked from the start page or its hreflang version in the scan language, using the link words of every language in `lang/*.yml`) for the old names in `data/outdated-laws.yml` (TMG, TTDSG, RStV, Privacy Shield) and ignores a page that also names what applies instead.
- **Fix:** Replace TMG with DDG (imprint: § 5 DDG), TTDSG with TDDDG (§ 25 TDDDG), RStV with MStV (§ 18(2) MStV); base US transfers on the EU-US Data Privacy Framework or standard contractual clauses instead of the Privacy Shield.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ddg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/), [gesetze-bayern.de](https://www.gesetze-bayern.de/Content/Document/MStV), [eur-lex.europa.eu](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62018CJ0311) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/legal/outdated-references)

## Privacy and consent

Cookies, trackers and third parties before consent, the consent banner, and whether the privacy policy names what the site and the code use.

### LEG-EU-CNS-001

**No third-party servers before consent** · high · Website · Art. 6(1) GDPR, § 25 TDDDG, LG München I 3 O 17493/20 (Google Fonts)

- **How:** Records every request to another site (registrable domain by the Public Suffix List in `data/public-suffixes.dat`, so tenants of shared hosts like azurewebsites.net differ) while loading pages without clicks, groups hosts by vendor from `data/third-parties.yml` (else by domain); `consent: required` vendors fail, others warn, and a page that did not load with JavaScript warns instead of no finding.
- **Fix:** Host fonts, scripts and libraries yourself; load embeds (videos, maps) only after a click or consent.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [gesetze-bayern.de](https://www.gesetze-bayern.de/Content/Document/Y-300-Z-BECKRS-B-2022-N-612) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/privacy/third-parties-before-consent)

### LEG-EU-CNS-002

**No cookies before consent** · high · Website · § 25 TDDDG (German Telecommunications Digital Services Data Protection Act), BGH I ZR 7/16 (Cookie-Einwilligung II)

- **How:** Lists cookies and localStorage set while loading the site without clicks, from both loads; matches names against `data/third-parties.yml`, and warns instead of no finding when a page did not load with JavaScript.
- **Fix:** Set only strictly necessary cookies right away, all others only after consent.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [bundesgerichtshof.de](https://www.bundesgerichtshof.de/SharedDocs/Pressemitteilungen/DE/2020/2020067.html) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/privacy/cookies-before-consent)

### LEG-EU-CNS-003

**Consent banner can be rejected on the first layer** · high · Website · § 25 TDDDG, Art. 7(3) GDPR

- **How:** In dialogs, cookie containers and shadow roots of the start page, looks for an accept button (`consent_accept`) without a visible, enabled reject button (`consent_reject`); hidden or disabled controls do not count.
- **Fix:** Offer an equal "Reject all" button right next to "Accept all".
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/privacy/consent-reject)

### LEG-EU-CNS-004

**Optional cookie categories are not preselected** · high · Website · § 25 TDDDG, ECJ C-673/17 (Planet49)

- **How:** Finds ticked, enabled checkboxes whose label is an optional category (`consent_optional`), also in shadow roots.
- **Fix:** Leave statistics, marketing and similar categories unticked by default.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62017CJ0673) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/privacy/consent-preselected)

### LEG-EU-CNS-009

**Tracking ids from the code do not load before consent** · high · Repository + website · § 25(1) TDDDG; Art. 6(1)(a) GDPR

- **How:** Finds tag and account ids of tracking services in the repository's templates, code, config and tracked .env files (`ids` in `data/third-parties.yml`, files in `data/consent-tools.yml`) and looks for each in the URLs the visited pages requested without a click, or in their served code while the vendor was contacted: loaded fails with the line, an id not loaded warns only when neither the site (banner, consent platform) nor the repository (packages, loader scripts in `data/consent-tools.yml`) has a consent tool; warns instead of no finding when a page did not load with JavaScript.
- **Fix:** Load the tag only after consent, for example through the consent tool (script blocking) or Google Consent Mode with default "denied" and no cookies before.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [datenschutzkonferenz-online.de](https://www.datenschutzkonferenz-online.de/media/oh/OH_Digitale_Dienste.pdf) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/privacy/tracking-ids-vs-consent)

### LEG-EU-CNS-010

**Consent tool from the repository is active on the site** · high · Repository + website · § 25(1) TDDDG; Art. 6(1)(a), Art. 7 GDPR

- **How:** Finds a consent tool in the repository (`packages` and loader `scripts` in `data/consent-tools.yml`) and, when the start page shows no banner with an accept button while services with `consent: required` in `data/third-parties.yml` load: fails when the repository loads a hosted platform the site never contacted, warns when the platform loaded or for a self-hosted library; warns instead of no finding when a page did not load with JavaScript.
- **Fix:** Check that the consent tool is part of the deployed build (right environment, domain enabled at the provider, script before the trackers) and that it blocks the trackers until consent.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [datenschutzkonferenz-online.de](https://www.datenschutzkonferenz-online.de/media/oh/OH_Digitale_Dienste.pdf) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/privacy/consent-tool-not-active)

### LEG-EU-CNS-005

**Consent can be changed or withdrawn later** · medium · Website · Art. 7(3) GDPR, § 25 TDDDG

- **How:** When the start page has a consent banner (`consent_accept` in dialogs, cookie containers or shadow roots), looks on the start page outside the banner, then on the privacy policy linked from the start page or its hreflang version in the scan language (using the link words of every language in `lang/*.yml`), for a link or button to the consent settings (`consent_settings`, also by aria-label or title); the scan never clicks, so a widget that appears only after a choice is not seen.
- **Fix:** Offer an always visible link or icon on every page that opens the cookie settings directly, for example "Cookie settings" in the footer.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [datenschutzkonferenz-online.de](https://www.datenschutzkonferenz-online.de/media/oh/20221205_oh_Telemedien_2021_Version_1_1_Vorlage_104_DSK_final.pdf) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/privacy/consent-withdraw-link)

### LEG-EU-CNS-006

**Google tags report no consent before a choice** · medium · Website · § 25 TDDDG, Art. 7 GDPR; Google Consent Mode is no legal requirement but a technical signal

- **How:** Reads the consent parameters of requests to Google measurement and ads endpoints (`data/google-tags.yml`) made before any click: a `gcs` state with ad or analytics storage granted or a TCF string in `gdpr_consent` fails, no readable `gcs` warns, only denied gives no finding; `gcd` is ignored, because Google sends it with or without Consent Mode; warns instead of no finding when a page did not load with JavaScript.
- **Fix:** Set Consent Mode to "denied" with `gtag('consent', 'default', …)` before any Google tag and update it only after the choice in the banner; send a TCF string only after the choice. Or load Google tags only after consent.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [developers.google.com](https://developers.google.com/tag-platform/security/concepts/consent-mode), [developers.google.com](https://developers.google.com/tag-platform/security/guides/consent), [developers.google.com](https://developers.google.com/tag-platform/devguides/gtag-integration), [support.google.com](https://support.google.com/google-ads/answer/10021549), [support.google.com](https://support.google.com/admanager/answer/9999955) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/privacy/google-consent-mode)

### LEG-EU-CNS-007

**Rejecting is as visible as accepting in the consent banner** · medium · Website · § 25 TDDDG, Art. 4(11) and Art. 7 GDPR

- **How:** In the start page's banner with JavaScript, compares the largest visible, enabled accept button (`consent_accept`) with the largest visible, enabled reject button (`consent_reject`), skips when their size cannot be read, and warns when reject has under half the area, under 80 % of the font size, or a WCAG contrast below 3:1 while accept reaches 4.5:1 (thresholds in `data/thresholds.yml`), or when a banner button uses shaming words (`consent_shaming`).
- **Fix:** Show "Reject all" in the same size, font and readability as "Accept all", with a neutral label.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [datenschutzkonferenz-online.de](https://www.datenschutzkonferenz-online.de/media/oh/20221205_oh_Telemedien_2021_Version_1_1_Vorlage_104_DSK_final.pdf), [edpb.europa.eu](https://www.edpb.europa.eu/system/files/documents/2023-01/edpb_20230118_report_cookie_banner_taskforce_en.pdf), [edpb.europa.eu](https://www.edpb.europa.eu/system/files/documents/2023-02/edpb_03-2022_guidelines_on_deceptive_design_patterns_in_social_media_platform_interfaces_v2_en_0.pdf) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/privacy/consent-equal-choice)

### LEG-EU-DSE-004

**Privacy policy names the services the site uses** · medium · Website · Art. 13(1)(e) GDPR

- **How:** For every contacted third-party service, looks for its name (`names` in `data/third-parties.yml`, else its domain) as a whole word in the privacy policy (linked from the start page or its hreflang version in the scan language); warns instead of no finding when a page did not load with JavaScript.
- **Fix:** List every embedded service with purpose and legal basis in the privacy policy.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/privacy/vendors-in-privacy-policy)

### LEG-EU-DSE-005

**Privacy policy names transfers outside the EU** · medium · Website · Art. 13(1)(f), Art. 44 ff. GDPR, ECJ C-311/18 (Schrems II)

- **How:** Takes the company country of the site's own hosting provider from the start page's response headers (`headers`, `country` in `data/hosting.yml`) and of each third-party service (`country` in `data/third-parties.yml`), the IP country from IPinfo only with `ipinfo-token` for what the data does not know (for the own server only info, as it may be an edge server), and for countries outside the EEA (`data/countries.yml`) looks for `third_country` wording in the privacy policy (linked from the start page or its hreflang version in the scan language); whether the policy names the host at all is LEG-EU-DSE-007; warns instead of no finding when a page did not load with JavaScript.
- **Fix:** Name the country and the safeguard for the hosting provider and each service outside the EU/EEA (for example Data Privacy Framework, standard contractual clauses).
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [eur-lex.europa.eu](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62018CJ0311), [eur-lex.europa.eu](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32023D1795), [eur-lex.europa.eu](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62023TJ0553) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/privacy/third-country)

### LEG-EU-DSE-006

**Privacy policy names the services in the code** · medium · Repository + website · Art. 13(1)(e) GDPR

- **How:** Maps the runtime dependencies of every `package.json` (not devDependencies) to services by `packages` in `data/third-parties.yml`, leaves out those the visited pages contacted (`privacy/vendors-in-privacy-policy` covers them), and looks for the rest by `names` as whole words in the privacy policy (linked from the start page or its hreflang version in the scan language); an unreadable `package.json` gives info, never no finding.
- **Fix:** Name every service the application sends data to, also from the server (payment, AI, database, error reports), with purpose, legal basis and the recipient's country in the privacy policy.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/privacy/sdks-in-privacy-policy)

### LEG-EU-DSE-007

**Privacy policy names the hosting provider** · medium · Repository + website · Art. 13(1)(e), Art. 28 GDPR

- **How:** Finds the hosting provider when a deploy file in the repository (`files`, `contains` in `data/hosting.yml`) and a response header of the live start page (`headers` there) agree, then looks for its `names` as whole words in the privacy policy (linked from the start page or its hreflang version in the scan language); one side alone is a skip. Whether a transfer outside the EU/EEA is covered is LEG-EU-DSE-005, which needs no repository.
- **Fix:** Name the hosting provider as processor with address, purpose (serving the site, server logs) and legal basis.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/privacy/hosting-in-policy)

### LEG-EU-DSE-008

**Privacy policy names where forms send their data** · medium · Repository + website · Art. 13(1)(e) and (f), Art. 28, Art. 44 GDPR

- **How:** Finds form backends in the repository's templates, code and config (`forms` in `data/third-parties.yml`, files in `data/consent-tools.yml`) and forms on the visited pages (from the load without JavaScript where the load with JavaScript failed) whose action host the repository names, then looks for each receiver's `names` as whole words in the privacy policy (linked from the start page or its hreflang version in the scan language); a receiver outside the EEA (`data/countries.yml`) without third-country wording gives info.
- **Fix:** Name the form service as recipient (processor) with purpose, legal basis, storage period and country, for a provider outside the EU with the basis of the transfer. Or send the form to your own server.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/privacy/form-receiver)

### LEG-EU-FNT-001

**Google Fonts: where the repository loads them** · medium · Repository + website · Art. 6(1) GDPR; LG München I, 20 Jan 2022, 3 O 17493/20

- **How:** Takes the site's requests to the hosts in `data/fonts.yml` and finds the lines in the repository's templates, styles and code (`files` there; no fixtures, tests, lockfiles, `node_modules` or CSP lines) that name these hosts, and notes installed self-hosting packages or `next/font` imports from the same file; loaded fails with the repository lines, referenced but not loaded gives info, files too large to read rule out no finding; warns instead of no finding when a page did not load with JavaScript.
- **Fix:** Remove the lines found and host the fonts yourself, for example with @fontsource or next/font. When such a package is already installed, the site probably runs an older build or a theme loads the font.
- **Sources:** [gesetze-bayern.de](https://www.gesetze-bayern.de/Content/Document/Y-300-Z-BECKRS-B-2022-N-612), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/privacy/google-fonts-source)

### LEG-EU-CNS-008

**Cookies that need consent live at most 13 months** · low · Website · Art. 5(1)(e) GDPR, § 25 TDDDG

- **How:** Warns when a known tracking cookie (`data/third-parties.yml`) or a cookie of another site set without clicks expires more than 397 days (13 months, `data/thresholds.yml`) after the scan; long-lived own cookies only give info; gives info instead of no finding when a page did not load with JavaScript.
- **Fix:** Limit the lifetime of analytics and advertising cookies to at most 13 months and do not extend it automatically on new visits.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [datenschutzkonferenz-online.de](https://www.datenschutzkonferenz-online.de/media/oh/20221205_oh_Telemedien_2021_Version_1_1_Vorlage_104_DSK_final.pdf), [cnil.fr](https://www.cnil.fr/sites/default/files/2026-01/recommandation_cookies_consolidee.pdf) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/privacy/cookie-lifetime)

## Security

Headers, TLS, exposed files, committed secrets, vulnerable or invented packages, risky workflows and AI agent settings.

### SEC-AGENT-001

**No credentials in AI agent and MCP config** · critical · Repository · Art. 32 GDPR

- **How:** Reads the agent instruction and config files listed in `data/agent-files.yml` (CLAUDE.md, AGENTS.md, .cursorrules, .mcp.json, .cursor/mcp.json, .vscode/mcp.json, .claude/settings.json, ...) line by line and flags keys matching the named patterns of `data/secrets.yml` (with their placeholder and entropy filters), literal values under credential keys (`env`, `headers`, `KEY=value`) and `--api-key`-style arguments; it leaves out `${VAR}` references and placeholders (`placeholder` in `data/agent-files.yml`, also counting sequences in documentation examples), and literal values must meet the length and entropy limits in `data/thresholds.yml`; it shows only the key name and the length, never the value; gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Revoke the key and replace it with a reference such as "env": {"API_KEY": "${API_KEY}"}, or set it as a shell environment variable. Agent files end up in the model's context and in every clone.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [modelcontextprotocol.io](https://modelcontextprotocol.io/docs/2025-11-25/tutorials/security/security_best_practices), [code.claude.com](https://code.claude.com/docs/en/mcp) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/agent-config-secrets)

### SEC-CLIENTKEY-001

**Server keys and admin SDKs stay out of browser code** · critical · Repository · Art. 32 GDPR

- **How:** In files that run in the browser (`"use client"`, Vue or Svelte components, `src/` of a Vite app, server paths left out; `client` in `data/code-paths.yml`) looks for the patterns in `data/insecure-code.yml`: the Supabase `service_role` key or `auth.admin`, `firebase-admin`, the `stripe` server SDK or `STRIPE_SECRET_KEY`, and server secrets such as `DATABASE_URL` or `JWT_SECRET`; skipped without browser code. Secrets under a public prefix are left to `security/secrets`; gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Use admin SDKs and server keys only in server code (API route, server action, edge function). In the browser use the public key (Supabase anon, Stripe publishable) with row level security or server checks. Revoke keys that were shipped.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [supabase.com](https://supabase.com/docs/guides/api/api-keys), [firebase.google.com](https://firebase.google.com/docs/admin/setup), [docs.stripe.com](https://docs.stripe.com/keys), [nextjs.org](https://nextjs.org/docs/app/guides/environment-variables) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/service-key-in-client)

### SEC-DBAI-001

**Database rules do not open data to everyone** · critical · Repository · Art. 32 GDPR

- **How:** Splits `supabase/**/*.sql` into statements and follows `create table` in the public schema, `enable` and `disable row level security` and `drop table` in migration order, so the last statement about a table decides; looks for `if true` and test mode (`request.time < timestamp.date(...)`) in Firebase rules; gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Enable row level security on every table and replace "if true" and test-mode rules with checks on the signed-in user.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [supabase.com](https://supabase.com/docs/guides/database/postgres/row-level-security), [firebase.google.com](https://firebase.google.com/docs/rules/insecure-rules) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/database-rules)

### SEC-DBAI-002

**The database the site uses is secured in the repository** · critical · Repository + website · Art. 32 GDPR

- **How:** Finds the Supabase and Firebase hosts in `data/databases.yml` among the site's requests and the URLs in its served code, then reads the repository's Supabase migrations and Firebase rules like `security/database-rules`: open tables or rules fail, a service used without rules in the repository gives info.
- **Fix:** Enable row level security on every table in a migration, and keep Firebase rules without "if true" or test mode in the repository. Rules that live only in the dashboard cannot be checked.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [supabase.com](https://supabase.com/docs/guides/database/postgres/row-level-security), [firebase.google.com](https://firebase.google.com/docs/rules/insecure-rules) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/database-live)

### SEC-EXP-001

**No private files are public** · critical · Website · Art. 32 GDPR

- **How:** Requests the file paths from `data/probes.yml`; a 200 whose body matches `expect` fails; gives info instead of no finding when a path got no answer.
- **Fix:** Remove the files from the web server or block access to dot files and backups; change any credentials they contain.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/exposed-files)

### SEC-SECRETS-001

**No secrets in the repository** · critical · Repository · Art. 32 GDPR

- **How:** Matches tracked files, including checked-out submodules, except the key and credential files that `security/key-files` reports from `data/key-files.yml`, line by line against the patterns in `data/secrets.yml` (many adapted from gitleaks), each only on lines with one of its keywords, decoding JWT payloads where a pattern names claims (Supabase `service_role` keys) and dropping finds below the entropy in `data/thresholds.yml`, with a placeholder word, or matching a documented example; a random-looking value under a name like secret, password or token is only a warning; nothing leaves the runner, and the report shows only the first 4 characters and the length of each find, and counts the files it could not read (binary, over the `repo` limit in `data/thresholds.yml`, Git LFS pointers); gives info instead of no finding when not a single file could be read or a file is over the `repo` limit or only a Git LFS pointer (binary files stay excluded).
- **Fix:** Revoke found keys right away, then remove them from code and git history and store them as secrets or environment variables.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/secrets)

### SEC-SECRETS-003

**No secrets in the served JavaScript** · critical · Repository + website · Art. 32 GDPR

- **How:** Matches the HTML and scripts the site's own pages serve against the `fail` patterns in `data/secrets.yml` (Supabase `service_role` keys by their JWT claims; placeholders, documented examples and values below the entropy in `data/thresholds.yml` left out), showing only the first 4 characters and the length, then names the public-prefixed variables (`NEXT_PUBLIC_`, `VITE_`, ...) in the repository that likely put it there; files cut at the `code` limits in `data/thresholds.yml` give info, never no finding.
- **Fix:** Revoke the key right away. Never read secret values through NEXT_PUBLIC_, VITE_, REACT_APP_ or similar prefixes; use them only on the server, for example in an API route.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [supabase.com](https://supabase.com/docs/guides/api/api-keys) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/secrets-in-bundle)

### SEC-AGENT-002

**No hidden characters in agent rules and source code** · high · Repository · CRA Art. 13(1) with Annex I Part I(2)(f), integrity of programs and configuration (from 11 Dec 2027); Art. 32 GDPR

- **How:** Reads agent instruction files (`data/agent-files.yml`) and source files and workflows (extensions in `data/hidden-unicode.yml`, test files left out) and flags, by the code point ranges in `data/hidden-unicode.yml`, bidirectional overrides and isolates (Trojan Source, CVE-2021-42574) and Unicode tag characters in both, and zero-width characters, directional marks and variation selector supplements in instruction files; a byte order mark at the start, a zero-width joiner between emoji and tags inside emoji flags are left out, and the hidden text is never shown; gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Open the file in an editor that shows invisible characters, remove them and check who added them; the text may hold hidden instructions for the agent or reordered code.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2024/2847/oj), [nvd.nist.gov](https://nvd.nist.gov/vuln/detail/CVE-2021-42574), [unicode.org](https://www.unicode.org/reports/tr9/), [unicode.org](https://www.unicode.org/charts/PDF/UE0000.pdf) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/agent-config-hidden-unicode)

### SEC-AGENT-004

**AI agents in workflows do not read outside text with privileges** · high · Repository · CRA Art. 13(1) with Annex I Part I(2)(d), protection against unauthorised access (from 11 Dec 2027); Art. 32 GDPR

- **How:** Reads `.github/workflows/*.yml` and, for steps that run an AI agent (actions and command lines in `data/workflow-risks.yml`) under a trigger an outsider can start (issues, comments, `pull_request_target`, ...) without a member check in `if:`, flags outside-controlled `${{ github.event.* }}` expressions (the `untrusted` list of `data/workflow-risks.yml`) in the step's `with:` or `env:`, as a failure when the step has secrets or the token may write, and `allowed_non_write_users: "*"`, as a failure when the token may write one of the `code_write_scopes`; expressions inside `run:` are left to `security/workflow-risks`; gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Do not put issue, comment or pull request text into the agent's prompt, or limit the job to members with if: (github.event.comment.author_association == 'MEMBER'); set permissions to contents: read and allow the agent only the tools it needs.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2024/2847/oj), [docs.github.com](https://docs.github.com/en/actions/reference/security/secure-use), [code.claude.com](https://code.claude.com/docs/en/github-actions) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/agent-workflows)

### SEC-CI-001

**GitHub workflows do not run outside code with privileges** · high · Repository · CRA Art. 13(1) with Annex I Part I, protection against unauthorised access (from 11 Dec 2027)

- **How:** Reads `.github/workflows/*.yml` and flags, with the patterns in `data/workflow-risks.yml`, a checkout of the pull request head under `pull_request_target` or `workflow_run`, outside-controlled `${{ }}` expressions in `run:` or `script:`, downloads piped into a shell, `write-all`, and workflows without `permissions`; gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Hand values like github.event.issue.title to the script via env:; do not check out PR code under pull_request_target; set permissions: contents: read at the top of the workflow; download scripts, verify a checksum, then run them.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2024/2847/oj), [docs.github.com](https://docs.github.com/en/actions/reference/security/secure-use), [docs.github.com](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#permissions) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/workflow-risks)

### SEC-CRED-001

**No default secrets or demo passwords in code** · high · Repository · Art. 32 GDPR

- **How:** Matches code (languages and left-out paths in `data/code-paths.yml`, tests excluded) against `data/insecure-code.yml`: a secret environment variable with a literal fallback (`process.env.JWT_SECRET ?? "secret"`, `os.getenv("SECRET_KEY", "dev")`, `env('APP_KEY', '...')`, `ENV.fetch`), Django's `django-insecure-` key and literal JWT or session secrets fail (a plain `secret:` whose value is the name of a secret variable, such as `secret: "GITHUB_TOKEN"`, is a reference and left out); common demo passwords (`admin123`, `changeme`, ...) as password values warn. Only the variable name is shown; gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Read secrets without a fallback and stop at startup when one is missing. Create demo accounts only in development seeds, with a random password.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [cwe.mitre.org](https://cwe.mitre.org/data/definitions/798.html), [cwe.mitre.org](https://cwe.mitre.org/data/definitions/1392.html), [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/default-credentials)

### SEC-DEBUG-001

**No debug mode in production settings** · high · Repository · Art. 32 GDPR

- **How:** Matches settings, code, Dockerfiles and committed `.env` files (languages and left-out paths in `data/code-paths.yml`; tests, env templates and dev or local settings excluded) against `data/insecure-code.yml`: `DEBUG = True` in Django settings, `APP_DEBUG=true`, `'debug' => true` in Laravel's `config/app.php`, `consider_all_requests_local` in Rails production and Spring actuator `include=*` fail; Flask `debug=True`, GraphQL introspection or console forced on, `display_errors`, `gin.DebugMode` and `NODE_ENV=development` in a Dockerfile warn; gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Turn debug mode off in production and control it with an environment variable that is off by default.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [cwe.mitre.org](https://cwe.mitre.org/data/definitions/489.html), [docs.djangoproject.com](https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/), [flask.palletsprojects.com](https://flask.palletsprojects.com/en/stable/debugging/), [laravel.com](https://laravel.com/docs/12.x/configuration), [apollographql.com](https://www.apollographql.com/docs/apollo-server/api/apollo-server) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/debug-mode)

### SEC-DEPS-001

**No dependencies with known vulnerabilities** · high · Repository · Art. 32 GDPR, CRA Annex I Part I(2)(a) and Part II(2) (from 11 Dec 2027)

- **How:** Sends the package URLs of all locked components to the OSV API and loads details for up to 100 issues, showing the fixed version of the OSV range that contains the installed version (none when no range does); one finding per lockfile that locks the affected version; high and critical issues fail when any lockfile uses the package in production; gives info instead of no finding when a lockfile could not be read or a package file has no parser (`data/ecosystems.yml`).
- **Runs:** only with `vulnerabilities: true` (sends data to api.osv.dev)
- **Fix:** Update the affected packages to at least the fixed version shown.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2024/2847/oj), [osv.dev](https://osv.dev) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/vulnerabilities)

### SEC-ENVEX-001

**.env templates hold no real values** · high · Repository · Art. 32 GDPR

- **How:** Reads committed `.env` templates (`.env.example`, `.env.sample`, ..., in any letter case; `templates` in `data/insecure-code.yml`) and warns for a secret-named variable whose value has letters and digits, no placeholder word and at least the length and Shannon entropy in `data/thresholds.yml`, and for a connection URL with a password to a host that is not local; shows only the variable name, never the value. Known key formats are also found by `security/secrets`; gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Put only placeholders into templates (for example OPENAI_API_KEY=your-key-here). Revoke a real value right away and remove it from the git history.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [cwe.mitre.org](https://cwe.mitre.org/data/definitions/798.html), [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/example-env-values)

### SEC-EXP-004

**No development server or debug build in production** · high · Repository + website · Art. 32 GDPR

- **How:** Looks for traces of a dev server or debug build (`live` in `data/dev-builds.yml`: Vite client, Next.js and webpack HMR, React and Vue development builds, Django DEBUG page, Werkzeug debugger), each only where and in the form the tool emits it (served scripts, HTML, request URLs or error probes), and for dev start commands in deploy files and `package.json` start scripts and debug switches in settings files (`commands`, `settings` there): both sides fail, only the site warns, only a deploy file gives info, and so does a served file of the site cut or not kept at the `code` limits in `data/thresholds.yml`.
- **Fix:** Serve the production build (for example next build and next start, vite build with static hosting, gunicorn instead of runserver) and turn debug mode off (DEBUG=False, APP_DEBUG=false).
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [bsi.bund.de](https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Grundschutz/IT-GS-Kompendium_Einzel_PDFs_2023/06_APP_Anwendungen/APP_3_2_Webserver_Edition_2023.pdf?__blob=publicationFile&v=3) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/dev-build-deployed)

### SEC-LLMKEY-001

**AI API keys stay out of the browser** · high · Repository · Art. 32 GDPR

- **How:** Matches code and `.env` files, templates included (languages and left-out paths in `data/code-paths.yml`, tests excluded), against `data/insecure-code.yml`: `dangerouslyAllowBrowser: true` and AI provider keys under a public prefix (`NEXT_PUBLIC_OPENAI_API_KEY`, `VITE_ANTHROPIC_KEY`, ...) fail; a server AI SDK (`openai`, `@anthropic-ai/sdk`, `@google/genai`, ...) imported in a file that runs in the browser (`"use client"`, Vue or Svelte component, `src/` of a Vite app; `client` in `data/code-paths.yml`) warns; gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Call AI providers only from the server (API route, server action, edge function) and store the key as a secret without a public prefix. Revoke a key that was already shipped.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [platform.openai.com](https://platform.openai.com/docs/api-reference/authentication), [nextjs.org](https://nextjs.org/docs/app/guides/environment-variables), [vite.dev](https://vite.dev/guide/env-and-mode), [cwe.mitre.org](https://cwe.mitre.org/data/definitions/522.html) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/llm-key-in-browser)

### SEC-SECRETS-002

**.env files stay out of git** · high · Repository · Art. 32 GDPR

- **How:** Lists committed `.env*` files, also with several suffixes like `.env.production.local` (templates in any letter case, such as `.env.Example`, and fixtures excluded), and checks that `.gitignore` ignores `.env`; a missing rule is a warning with an `.env` template, a note when a package manifest lies in any folder.
- **Fix:** Add .env to .gitignore; revoke committed values and remove them from the history.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/env-files)

### SEC-SECRETS-004

**Key and database files stay out of git** · high · Repository · Art. 5(1)(f), Art. 32 GDPR

- **How:** Matches the paths of tracked files against `data/key-files.yml` and decides by content where the file is text: a `.pem`, `.key` or `id_rsa` file with a private key block, a PuTTY `.ppk` with private lines, a service account JSON with `private_key`, an `.npmrc`, `.yarnrc.yml` or `.pypirc` with a literal token or password (not `${NPM_TOKEN}`), and a Terraform state with resources fail; a binary `.p12`/`.pfx`, `.sqlite`/`.db` or pg_dump file and an SQL dump with rows (migration version rows alone excluded) warn; public keys, certificates without a key, test, example and template paths, fixtures and vendored code are left out; `security/secrets` skips the files found here, so each gives one finding; gives info instead of no finding when a dump, database or state file is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Remove the file from the repository and add it to .gitignore, revoke the keys and credentials it holds, and remove the file from the git history.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [cwe.mitre.org](https://cwe.mitre.org/data/definitions/540.html), [docs.github.com](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository), [docs.npmjs.com](https://docs.npmjs.com/cli/v10/configuring-npm/npmrc), [developer.hashicorp.com](https://developer.hashicorp.com/terraform/language/state/sensitive-data) · reviewed 2026-11-14 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/key-files)

### SEC-TLS-001

**Site uses HTTPS** · high · Website · Art. 32 GDPR

- **How:** Checks that the start page is HTTPS and that plain `http://` redirects to HTTPS.
- **Fix:** Enforce HTTPS and redirect http:// to https:// with a 301.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/https)

### SEC-TLS-002

**TLS certificate is valid and current** · high · Website · Art. 32 GDPR

- **How:** Opens a TLS connection to the host and reads protocol, trust and expiry date of the certificate, warning 14 days before expiry (`data/thresholds.yml`).
- **Fix:** Renew the certificate automatically (for example Let's Encrypt) and allow only TLS 1.2 and 1.3.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/tls)

### SEC-TLSOFF-001

**Code verifies TLS certificates** · high · Repository · Art. 32 GDPR; BSI TR-02102-2 (certificate validation)

- **How:** Matches code, scripts, workflows, Dockerfiles and `.env` files (languages and left-out paths in `data/code-paths.yml`, tests excluded) line by line against the patterns in `data/insecure-code.yml` that turn certificate checks off: `rejectUnauthorized: false`, `NODE_TLS_REJECT_UNAUTHORIZED=0`, `verify=False`, `InsecureSkipVerify: true` (unless the file sets `VerifyPeerCertificate` or `VerifyConnection`, Go's custom verification), `CURLOPT_SSL_VERIFYPEER` off, `VERIFY_NONE`, `curl -k`, `wget --no-check-certificate`; gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Keep certificate checks on. For own or internal certificates, add the CA (for example NODE_EXTRA_CA_CERTS, verify="/path/ca.pem") instead of turning the check off.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [bsi.bund.de](https://www.bsi.bund.de/DE/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/Technische-Richtlinien/TR-nach-Thema-sortiert/tr02102/tr02102_node.html), [cwe.mitre.org](https://cwe.mitre.org/data/definitions/295.html) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/tls-verification-off)

### SEC-AGENT-003

**AI agents get no blanket permissions** · medium · Repository · CRA Art. 13(1) with Annex I Part I(2)(b), (d) and (j), secure by default, protection against unauthorised access, limited attack surface (from 11 Dec 2027); Art. 32 GDPR

- **How:** Reads the committed agent config files in `data/agent-files.yml` and warns on Claude Code rules that allow every shell command (`Bash`, `Bash(*)`), `bypassPermissions`, `enableAllProjectMcpServers`, Codex with `approval_policy = "never"` and `danger-full-access`, MCP servers started with `npx`, `bunx`, `pnpm dlx` or `uvx` without a fixed version, remote MCP servers over `http://` outside localhost and filesystem servers given `/` or the home folder; in workflows, scripts, package.json and Dockerfiles it warns on flags that turn off every approval (`--dangerously-skip-permissions`, `--yolo`, ...); gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Allow only the commands the agent needs (such as "Bash(npm test)"), skip approvals only in a sandbox or container without secrets, start MCP servers with a fixed version (npx -y package@1.2.3) and connect remote MCP servers only over https://.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2024/2847/oj), [code.claude.com](https://code.claude.com/docs/en/permissions), [code.claude.com](https://code.claude.com/docs/en/settings), [modelcontextprotocol.io](https://modelcontextprotocol.io/docs/2025-11-25/tutorials/security/security_best_practices), [docs.npmjs.com](https://docs.npmjs.com/cli/v11/commands/npx) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/agent-permissions)

### SEC-DEPS-003

**Dependency updates are automated** · medium · Repository · CRA Annex I Part II(2) (from 11 Dec 2027), Art. 32 GDPR

- **How:** Looks for `.github/dependabot.yml` (and which ecosystems it covers), Renovate config, or vulnerability scanners in workflows, as listed in `data/update-tools.yml`.
- **Fix:** Set up Dependabot or Renovate for every ecosystem in use.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2024/2847/oj) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/dependency-updates)

### SEC-DNS-001

**Domain is protected against email spoofing** · medium · Website · Art. 32 GDPR

- **How:** Reads the SPF TXT record of the registrable domain and the DMARC record at `_dmarc.`; flags missing ones, SPF that allows every server (`+all`, `?all`) and DMARC `p=none`.
- **Fix:** Publish SPF and DMARC records; a domain without mail needs only "v=spf1 -all" and "v=DMARC1; p=reject".
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/email-dns)

### SEC-EXP-002

**Error pages reveal no internals** · medium · Website · Art. 32 GDPR

- **How:** Requests the paths from `data/probes.yml`, searches the visible text of the error paths for the traces in `data/leaks.yml`, and the headers of the start page and every probed path for the version headers in `data/leaks.yml` (`server` only with a version number); gives info instead of no finding when no error page answered.
- **Fix:** Turn off error output in production (for example display_errors=0, DEBUG=false) and remove version headers.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [bsi.bund.de](https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Grundschutz/IT-GS-Kompendium_Einzel_PDFs_2023/06_APP_Anwendungen/APP_3_2_Webserver_Edition_2023.pdf?__blob=publicationFile&v=3) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/error-disclosure)

### SEC-EXP-003

**Source maps do not expose the repository's code** · medium · Repository + website · Technical, no single law

- **How:** Follows the `sourceMappingURL` of the site's own scripts (inline maps decoded, others requested on the same site up to `code.max_maps` in `data/thresholds.yml`) and matches each map's `sources` against the repository's files by their path endings (at least two parts, `node_modules` left out); a match warns, more so when the map carries `sourcesContent`; gives info instead of no finding when a map request got no answer, a script of the site was cut or not kept (`code` in `data/thresholds.yml`; third-party files do not count) or `code.max_maps` was reached.
- **Fix:** Turn off source maps in the production build (Next.js productionBrowserSourceMaps, Vite build.sourcemap), or upload them to error tracking only and do not serve them. This matters most when the repository is private.
- **Sources:** [tc39.es](https://tc39.es/ecma426/) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/source-maps)

### SEC-HDR-002

**Cookies use secure flags** · medium · Website · Art. 32 GDPR

- **How:** Checks Secure on every cookie set without login (HTTPS sites, and always with `SameSite=None`) and HttpOnly on cookies whose name looks like a session (`data/cookies.yml`); cookies of other sites only give info; gives info instead of no finding when a page did not load with JavaScript.
- **Fix:** Set cookies with Secure; session cookies also with HttpOnly and SameSite=Lax.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/cookie-flags)

### SEC-HDR-003

**Scripts and stylesheets from other sites carry an integrity hash** · medium · Website · Art. 32 GDPR

- **How:** Lists <script src> and <link rel=stylesheet> elements in the HTML of the site's own pages (load without JavaScript, also where the load with JavaScript failed) that point to another site and have no integrity attribute; for services whose files change under the same URL (`data/subresource-integrity.yml`) it adds how to fix them without a hash.
- **Fix:** Load fixed versions of other sites' files with integrity="sha384-…" and crossorigin="anonymous" (most CDNs show the hash), or host the file yourself. For services that change their file under the same URL, host a pinned copy or accept the risk knowingly.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [w3.org](https://www.w3.org/TR/sri/#resource-integrity), [w3.org](https://www.w3.org/TR/sri/#the-integrity-attribute) · reviewed 2026-11-11 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/subresource-integrity)

### SEC-HDR-005

**CORS does not share answers with credentials to any site** · medium · Website · Art. 32 GDPR

- **How:** Reads the response headers of the site's own pages, also those whose load with JavaScript failed, and fails when Access-Control-Allow-Credentials: true comes with Access-Control-Allow-Origin * or null; it sends no foreign Origin, so a server that mirrors any Origin is not detected.
- **Fix:** Send Access-Control-Allow-Credentials only with a fixed list of trusted origins, never with * or null, and do not copy the Origin from the request unchecked. If the pages need no CORS, leave out both headers.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [fetch.spec.whatwg.org](https://fetch.spec.whatwg.org/#cors-protocol-and-credentials), [fetch.spec.whatwg.org](https://fetch.spec.whatwg.org/#cors-check) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/cors)

### SEC-HDR-006

**Security headers from the repository reach the site** · medium · Repository + website · Art. 32 GDPR

- **How:** Reads the headers that `vercel.json`, `firebase.json`, `netlify.toml`, `_headers` and `.htaccess` set for every path, keeps the security headers in `data/header-configs.yml`, and compares them with the start page's response headers (CSP and Referrer-Policy also from <meta>): a header not sent warns, a different value gives info; nginx, `next.config` and helmet are not read.
- **Fix:** Check that the config is deployed (right folder, right host) and that no proxy or CDN overrides the headers. Then deploy again.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [w3.org](https://www.w3.org/TR/CSP3/) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/headers-deployed)

### SEC-SUPPLY-001

**Dependencies are real, installed packages** · medium · Repository · CRA Art. 13(5) (due diligence for third-party components) with Annex I Part I(2)(a) (from 11 Dec 2027)

- **How:** Reads the direct registry dependencies of package.json, composer.json, pubspec.yaml, Cargo.toml and pyproject.toml (`src/repo/manifests.ts`, `data/packages.yml`) and warns on names the parsed lockfile of that manifest does not contain (never installed, so possibly made up by an AI assistant), and on names one typo away from a popular package or an unscoped copy of a scoped one (lists and allowed look-alikes in `data/packages.yml`, distance and minimum length in `data/thresholds.yml`), also in pinned requirements files; nothing is looked up in a registry; gives info instead of no finding when a lockfile could not be read.
- **Fix:** Check each reported name on the registry's page (publisher, age, downloads), fix typos, then let the package manager rewrite the lockfile (npm install, composer update, cargo update, uv lock).
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2024/2847/oj), [docs.npmjs.com](https://docs.npmjs.com/cli/v11/configuring-npm/package-lock-json), [docs.npmjs.com](https://docs.npmjs.com/threats-and-mitigations) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/hallucinated-packages)

### SEC-SUPPLY-003

**Packages come from verifiable sources** · medium · Repository · CRA Art. 13(5) (due diligence for third-party components) with Annex I Part I(2)(f) (integrity of programs) (from 11 Dec 2027)

- **How:** Reads the download source and hash of every package in the parsed lockfiles (`src/repo/lockfiles.ts`) and fails on sources over `http://` without a hash, warns on package-lock.json, pnpm-lock.yaml and yarn.lock entries from a registry or tarball URL without integrity hash and on git sources without a full commit; warns on git dependencies in package.json, Cargo.toml, pubspec.yaml, pyproject.toml and requirements files that name a branch, tag or nothing instead of a commit (`src/repo/manifests.ts`); checks `.npmrc`, `.yarnrc`, `.yarnrc.yml`, requirements files and pip.conf line by line, failing on `strict-ssl` off, an `http://` registry or `trusted-host` (patterns in `data/install-sources.yml`); fixture paths are left out; gives info instead of no finding when a lockfile or config could not be read.
- **Fix:** Use only https:// registries and indexes, remove strict-ssl and trusted-host (add the CA for own certificates), pin git dependencies to a full commit hash, and let the package manager rewrite the lockfile so every entry has a hash.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2024/2847/oj), [docs.npmjs.com](https://docs.npmjs.com/cli/v11/configuring-npm/package-lock-json), [docs.npmjs.com](https://docs.npmjs.com/cli/v11/using-npm/config), [pip.pypa.io](https://pip.pypa.io/en/stable/cli/pip_install/), [cwe.mitre.org](https://cwe.mitre.org/data/definitions/494.html) · reviewed 2026-11-14 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/install-sources)

### SEC-TLS-003

**No unencrypted resources on HTTPS pages** · medium · Website · Art. 32 GDPR

- **How:** Lists `http://` requests made by pages of an HTTPS site; gives info instead of no finding when a page did not load with JavaScript.
- **Fix:** Load every resource over https://.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/mixed-content)

### SEC-CVD-001

**The project names a contact for vulnerabilities** · low · Repository · CRA Annex I Part II(5) and (6), contact address and vulnerability disclosure (from 11 Dec 2027)

- **How:** Looks for `SECURITY.md` in the root, `.github/` or `docs/` and for `.well-known/security.txt` anywhere outside test fixtures, whose `Contact` and `Expires` fields it reads; skips repositories without a package manifest in any folder outside fixtures.
- **Fix:** Add SECURITY.md with a reporting channel (email or GitHub private vulnerability reporting) and a response time. A SECURITY.md in the organization's .github repository counts too, but is not visible here.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2024/2847/oj), [docs.github.com](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/add-security-policy), [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9116.html) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/security-contact)

### SEC-CVD-002

**security.txt names a contact for vulnerabilities** · low · Website · Technical, no single law

- **How:** Requests `/.well-known/security.txt` (in `data/probes.yml`) and reads its `Contact` and `Expires` fields.
- **Fix:** Publish /.well-known/security.txt with Contact: (email or URL) and Expires: (at most a year ahead), and renew it before it expires.
- **Sources:** [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9116.html) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/security-txt)

### SEC-CVD-003

**The repository's security.txt is live** · low · Repository + website · Technical, no single law

- **How:** Reads the repository's `.well-known/security.txt` outside test fixtures and compares it with the one the site serves at `/.well-known/security.txt` (in `data/probes.yml`): not served, an expired live copy of a current file, or other `Contact` fields warn.
- **Fix:** Ship the file with the build (for example from public/.well-known/) and deploy again, so site and repository name the same contact.
- **Sources:** [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9116.html) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/security-txt-deployed)

### SEC-DEPS-002

**Dependencies are locked and listed in an SBOM** · low · Repository · CRA Annex I Part II(1) (from 11 Dec 2027)

- **How:** Reads all lockfiles (`src/repo/lockfiles.ts`, up to the `repo` limit in `data/thresholds.yml`) for the SBOM the report writes to `rechtzeitig-sbom.cdx.json`, lists manifests without a lockfile in their folder or a parent folder, and never gives no finding when a lockfile gave nothing (too large, Git LFS pointer, invalid), when package files have no parser (`data/ecosystems.yml`) or when no component was found.
- **Fix:** Commit a lockfile for every manifest; keep the SBOM with each release. The CRA covers products with digital elements made available in the EU, usually not pure web services.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2024/2847/oj) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/sbom)

### SEC-DEPS-005

**GitHub Actions are pinned to a commit** · low · Repository · CRA Art. 13(5), due diligence for third-party components (from 11 Dec 2027)

- **How:** Reads `uses:` lines in `.github/workflows/*.yml` and lists actions not pinned to a 40-character commit SHA; gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Use owner/action@<commit-sha> instead of a tag; Dependabot keeps the SHAs current.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2024/2847/oj) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/actions-pinning)

### SEC-DNS-002

**www and non-www addresses both work** · low · Website · Art. 32 GDPR

- **How:** Requests the domain with `www.` added or removed and follows redirects.
- **Fix:** Get a valid certificate for both addresses and redirect one to the other.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/host-variants)

### SEC-HDR-001

**Security headers are set** · low · Website · Art. 32 GDPR

- **How:** Reads the response headers of the start page (HSTS, CSP, X-Content-Type-Options, Referrer-Policy, frame protection), accepts CSP and Referrer-Policy from <meta> tags, which browsers apply too, and HSTS as given for top-level domains in `data/hsts-preload.yml`.
- **Fix:** Set the missing headers in the web server or hosting. CSP and Referrer-Policy also work as <meta> tags; frame-ancestors and nosniff only work as headers.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [w3.org](https://www.w3.org/TR/CSP3/#meta-element), [hstspreload.org](https://hstspreload.org/) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/headers)

### SEC-HDR-004

**Permissions-Policy and Cross-Origin-Opener-Policy are set** · low · Website · Art. 32 GDPR

- **How:** Reads the response headers of the start page for Permissions-Policy and a Cross-Origin-Opener-Policy other than unsafe-none, and names both when they appear only in <meta>, where browsers ignore them, or COOP only as report-only.
- **Fix:** Set Permissions-Policy in the web server and turn off features the site does not use (for example camera=(), microphone=(), geolocation=()), plus Cross-Origin-Opener-Policy: same-origin, or same-origin-allow-popups when the site opens login or payment windows.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [w3.org](https://www.w3.org/TR/permissions-policy/#permissions-policy-http-header-field), [html.spec.whatwg.org](https://html.spec.whatwg.org/multipage/browsers.html#the-coop-headers) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/isolation-headers)

### SEC-SUPPLY-002

**Manifest and lockfile agree** · low · Repository · CRA Art. 13(5) with Annex I Part II(1), an accurate SBOM (from 11 Dec 2027)

- **How:** Warns on lockfiles of two package managers in one folder and a `packageManager` field that names another manager than the lockfile there (managers in `data/packages.yml`), and on dependencies of package.json and Cargo.toml whose locked versions no longer match the manifest: the specifier pnpm recorded, the descriptor in yarn.lock, or for package-lock.json and Cargo.lock a range none of the locked versions meets (`src/repo/semver.ts`); dependencies missing from the lockfile are left to `security/hallucinated-packages`; gives info instead of no finding when a lockfile next to a manifest could not be read, and skips when no manifest has a lockfile.
- **Fix:** Pick one package manager and delete the other lockfiles; after each manifest change let the package manager rewrite the lockfile, and install in CI with npm ci, pnpm install --frozen-lockfile, yarn install --immutable or cargo build --locked.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2024/2847/oj), [docs.npmjs.com](https://docs.npmjs.com/cli/v11/commands/npm-ci), [doc.rust-lang.org](https://doc.rust-lang.org/cargo/commands/cargo-build.html) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/security/lockfile-drift)

## Sustainability

Caching, compression, image formats, lazy loading, pages that work without JavaScript, green hosting.

### SUS-JS-001

**Imprint and privacy policy work without JavaScript** · medium · Website · § 5 DDG (easily recognizable, directly accessible), Art. 12(1) GDPR (easily accessible form)

- **How:** Checks that imprint and privacy links (`imprint`, `privacy`, link words of every language in `lang/*.yml`) exist on the start page with JavaScript off and that the page they lead to (found on the start page or its hreflang version in the scan language) shows at least 100 characters of text without JavaScript; gives info instead of no finding when a linked page was not loaded without JavaScript.
- **Fix:** Deliver the links and texts of the legal pages as static HTML.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ddg/__5.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/sustainability/legal-pages-without-js)

### SUS-CACHE-001

**Own static files may stay in the browser cache** · low · Website · Technical, no single law

- **How:** Loads pages with the browser cache off and lists the site's own scripts, stylesheets, images and fonts (`static` in `data/file-formats.yml`) whose answer has no positive `max-age`, no `immutable` and no future `Expires`, or says `no-store` or `no-cache`.
- **Fix:** Send Cache-Control: public, max-age=31536000, immutable for files with a version or hash in their name, and a shorter max-age for other static files.
- **Sources:** [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#client-side-caching), [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.2.2) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/sustainability/cache-headers)

### SUS-FMT-001

**Images and fonts use efficient formats** · low · Website · Technical, no single law

- **How:** Lists the site's own images in JPEG, PNG or GIF and fonts in TTF or OTF, by Content-Type or else file extension (`data/file-formats.yml`), ignoring favicons and touch icons.
- **Fix:** Serve images as WebP or AVIF (with <picture> and a fallback where needed) and fonts as WOFF2.
- **Sources:** [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#optimized-media), [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#web-font-optimization) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/sustainability/modern-formats)

### SUS-HOST-001

**Site runs on green hosting** · low · Website · Technical, no single law

- **How:** Sends the host name of the start page to the Green Web Foundation API and warns when it has no evidence that the host runs on green energy.
- **Runs:** only with `green-hosting: true` (sends data to api.thegreenwebfoundation.org)
- **Fix:** Pick a host with proven renewable energy, or ask your host to submit its evidence to the Green Web Foundation.
- **Sources:** [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#use-sustainable-hosting), [developers.thegreenwebfoundation.org](https://developers.thegreenwebfoundation.org/api/greencheck/v3/check-single-domain/) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/sustainability/green-hosting)

### SUS-JS-002

**Start page shows content without JavaScript** · low · Website · Technical, no single law

- **How:** Compares the visible text of the start page with JavaScript off and on and warns when less than 20 % of it is shown without JavaScript (`data/thresholds.yml`); skips when one of the two loads failed.
- **Fix:** Deliver content as HTML from the server or at build time.
- **Sources:** [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#progressive-enhancement), [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#static-over-dynamic) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/sustainability/content-without-js)

### SUS-LAZY-001

**Images below the fold load lazily** · low · Website · Technical, no single law

- **How:** Lists images on all visited own pages, loaded with JavaScript, whose top edge lies below the first 1280x720 viewport and that have no `loading="lazy"`, ignoring images under 50x50 pixels (`data/thresholds.yml`) and the data: placeholders that script-based lazy loading shows until scrolling.
- **Fix:** Give images below the first screen loading="lazy", with width and height so nothing jumps. Load images in the first screen without lazy.
- **Sources:** [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#lazy-loading), [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#defer-the-loading-of-non-critical-resources) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/sustainability/lazy-loading)

### SUS-ZIP-001

**Own text files are sent compressed** · low · Website · Technical, no single law

- **How:** Lists the site's own answers with HTTP 200 and a text Content-Type (`compress` in `data/file-formats.yml`: HTML, CSS, JavaScript, JSON, SVG, XML) that have no Content-Encoding, leaving out answers whose Content-Length is below 1 KB (`data/thresholds.yml`).
- **Fix:** Turn on Brotli or gzip for text formats in the web server or CDN (in nginx, for example, gzip on; gzip_types text/css application/javascript image/svg+xml;).
- **Sources:** [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#server-side-compression), [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9110.html#section-8.4) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/sustainability/compression)

## Accessibility

Basics an automated test can find: alt texts, labels, contrast, language, ARIA.

### A11Y-ALT-001

**Images have a text alternative** · medium · Website · BFSG with § 3 BFSGV; EN 301 549 V3.2.1 clause 9.1.1.1 (WCAG 2.1 success criterion 1.1.1)

- **How:** Runs the axe-core rules listed for `accessibility/alt-text` in `data/accessibility.yml` on every visited own page with JavaScript on, inside the browser and without sending anything, and lists images, image buttons, image maps and SVG or ARIA images without a text alternative, with page and CSS selector; it only warns, since the BFSG does not apply to every site; warns instead of no finding when axe-core gave no result on one of these pages, naming the page and the reason (timeout or error).
- **Fix:** Give every informative image an alt attribute that says what it shows, decorative images alt="". Image buttons (input type=image) and image map areas need alt too, SVG and role=img graphics an aria-label or title. Required by the BFSG for e-commerce services to consumers since 28 June 2025, except for microenterprises; useful for every visitor.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsgv/), [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/non-text-content.html) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/accessibility/alt-text)

### A11Y-FORM-001

**Form fields have a label** · medium · Website · BFSG with § 3 BFSGV; EN 301 549 V3.2.1 clause 9.4.1.2 (WCAG 2.1 success criterion 4.1.2)

- **How:** Runs the axe-core rules listed for `accessibility/form-labels` in `data/accessibility.yml` on every visited own page with JavaScript on, inside the browser and without sending anything, and lists input fields, text areas, select boxes and ARIA input fields without an accessible name, with page and CSS selector; it only warns, since the BFSG does not apply to every site; warns instead of no finding when axe-core gave no result on one of these pages, naming the page and the reason (timeout or error).
- **Fix:** Connect every field to a <label for> or give it an aria-label. Required by the BFSG for e-commerce services to consumers since 28 June 2025, except for microenterprises; useful for every visitor.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsgv/), [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/name-role-value.html) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/accessibility/form-labels)

### A11Y-MOTION-001

**Videos that start automatically can be paused** · medium · Website · BFSG with § 3 BFSGV; EN 301 549 V3.2.1 clause 9.2.2.2 (WCAG 2.1 success criterion 2.2.2) and, with sound, clause 9.1.4.2 (WCAG 2.1 success criterion 1.4.2)

- **How:** Lists `<video autoplay>` elements without the controls attribute on all visited own pages, loaded with JavaScript, and names those that are not muted as playing sound; it cannot see the video's length or custom play buttons, so it only warns.
- **Fix:** Do not start videos automatically, or offer the controls attribute or your own pause button. Never play sound automatically. Autoplay also loads data many visitors never watch; preload="none" and a poster image save it.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsgv/), [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/pause-stop-hide.html), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/audio-control.html), [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#user-controlled-media) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/accessibility/autoplay-media)

### A11Y-NAME-001

**Buttons, links and frames have a name** · medium · Website · BFSG with § 3 BFSGV; EN 301 549 V3.2.1 clauses 9.4.1.2 and 9.2.4.4 (WCAG 2.1 success criteria 4.1.2 and 2.4.4)

- **How:** Runs the axe-core rules listed for `accessibility/control-names` in `data/accessibility.yml` on every visited own page with JavaScript on, inside the browser and without sending anything, and lists buttons, links and iframes without an accessible name, such as icon buttons without text, with page and CSS selector; it only warns, since the BFSG does not apply to every site; warns instead of no finding when axe-core gave no result on one of these pages, naming the page and the reason (timeout or error).
- **Fix:** Give buttons and links that only show an icon a visible text or an aria-label, and every iframe a title attribute. Required by the BFSG for e-commerce services to consumers since 28 June 2025, except for microenterprises; useful for every visitor.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsgv/), [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/name-role-value.html), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/link-purpose-in-context.html) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/accessibility/control-names)

### A11Y-STRUCT-001

**Lists, menus and tables are built correctly** · medium · Website · BFSG with § 3 BFSGV; EN 301 549 V3.2.1 clause 9.1.3.1 (WCAG 2.1 success criterion 1.3.1)

- **How:** Runs the axe-core rules listed for `accessibility/aria-structure` in `data/accessibility.yml` on every visited own page with JavaScript on, inside the browser and without sending anything, and lists lists, menus, tables, grids, tabs, trees and other ARIA roles that lack the children or the parent they need, such as a `role=menu` without menu items or an `<li>` outside a list, with page and CSS selector; it only warns, since the BFSG does not apply to every site; warns instead of no finding when axe-core gave no result on one of these pages, naming the page and the reason (timeout or error).
- **Fix:** Give elements with a composite role the children they need: role=menu and menubar need menuitem, tablist needs tab, list needs listitem, table and grid need row; and put every menuitem, tab or listitem inside its matching parent. <ul> and <ol> may only contain <li> directly. Where the role is wrong, remove it instead of adding children. Required by the BFSG for e-commerce services to consumers since 28 June 2025, except for microenterprises; useful for every visitor.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsgv/), [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/info-and-relationships.html), [w3.org](https://www.w3.org/TR/wai-aria-1.2/#mustContain) · reviewed 2026-11-14 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/accessibility/aria-structure)

### A11Y-ARIA-001

**ARIA attributes are valid** · low · Website · BFSG with § 3 BFSGV; EN 301 549 V3.2.1 clause 9.4.1.2 (WCAG 2.1 success criterion 4.1.2)

- **How:** Runs the axe-core rules listed for `accessibility/aria-attributes` in `data/accessibility.yml` on every visited own page with JavaScript on, inside the browser and without sending anything, and lists misspelled or unknown `aria-*` attributes, such as `aria-labeledby`, and attributes with an invalid value, such as `aria-hidden="yes"` or an `aria-controls` that names no element, with page and CSS selector; it only warns, since the BFSG does not apply to every site; warns instead of no finding when axe-core gave no result on one of these pages, naming the page and the reason (timeout or error).
- **Fix:** Fix typos in ARIA attributes (aria-labelledby with two l) and only use values WAI-ARIA allows: true or false for aria-hidden and aria-expanded, existing ids for aria-labelledby, aria-describedby and aria-controls. Screen readers ignore unknown attributes, so the element loses the information it was meant to carry. Required by the BFSG for e-commerce services to consumers since 28 June 2025, except for microenterprises; useful for every visitor.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsgv/), [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/name-role-value.html), [w3.org](https://www.w3.org/TR/wai-aria-1.2/#state_prop_def) · reviewed 2026-11-14 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/accessibility/aria-attributes)

### A11Y-CONTRAST-001

**Text has enough contrast** · low · Website · BFSG with § 3 BFSGV; EN 301 549 V3.2.1 clause 9.1.4.3 (WCAG 2.1 success criterion 1.4.3)

- **How:** Runs the axe-core rules listed for `accessibility/contrast` in `data/accessibility.yml` on every visited own page with JavaScript on, inside the browser and without sending anything, and lists text whose contrast against its background is below 4.5:1 (3:1 for large text), only where axe-core can compute the background; text over images or gradients is left out, with page and CSS selector; it only warns, since the BFSG does not apply to every site; warns instead of no finding when axe-core gave no result on one of these pages, naming the page and the reason (timeout or error).
- **Fix:** Change the text or background color to reach a contrast of at least 4.5:1, or 3:1 for large text (from 24 px, or 18.66 px bold). Required by the BFSG for e-commerce services to consumers since 28 June 2025, except for microenterprises; useful for every visitor.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsgv/), [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/accessibility/contrast)

### A11Y-LANG-001

**Page declares its language** · low · Website · BFSG with § 3 BFSGV; EN 301 549 V3.2.1 clause 9.3.1.1 (WCAG 2.1 success criterion 3.1.1)

- **How:** Reads `<html lang>` of the start page as the server sent it (JavaScript off) and compares it with the chosen language.
- **Fix:** Set the lang attribute on <html>, for example <html lang="de">.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsgv/), [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/language-of-page.html) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/accessibility/page-language)

### A11Y-BP-001

**Landmarks, dialogs and live regions follow WAI-ARIA best practice** · info · Website · No legal basis: Not a WCAG requirement, but WAI-ARIA and HTML recommend it: screen reader users jump by landmarks, recognize dialogs by their name and hear live regions without one interrupting the other.

- **How:** Runs the axe-core rules listed for `accessibility/best-practices` in `data/accessibility.yml`, including its own `custom` rules, on every visited own page with JavaScript on, inside the browser and without sending anything, and lists more than one banner or main landmark, dialogs without an accessible name, `aria-hidden="false"`, and pages with more live regions than `max_live_regions` in `data/thresholds.yml`, with page and CSS selector; it only gives hints; warns instead of no finding when axe-core gave no result on one of these pages, naming the page and the reason (timeout or error).
- **Fix:** Use only one top-level <header> or role=banner and only one visible <main> per page. Give every dialog (<dialog>, role=dialog or alertdialog) a name with aria-labelledby or aria-label. Remove aria-hidden="false"; leaving the attribute out means the same. Collect announcements in as few live regions (aria-live, role=status or alert) as possible.
- **Sources:** [w3.org](https://www.w3.org/TR/wai-aria-1.2/#banner), [w3.org](https://www.w3.org/TR/wai-aria-1.2/#main), [html.spec.whatwg.org](https://html.spec.whatwg.org/multipage/grouping-content.html#the-main-element), [w3.org](https://www.w3.org/TR/wai-aria-1.2/#dialog), [w3.org](https://www.w3.org/TR/wai-aria-1.2/#aria-hidden), [w3.org](https://www.w3.org/TR/wai-aria-1.2/#dfn-live-region) · reviewed 2026-11-14 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/accessibility/best-practices)

## Code quality

Shortcuts that hide problems: hollow tests, neutralized CI, placeholder code, broken suppressions. No legal basis.

### QUAL-CI-001

**CI checks can fail the run** · medium · Repository · No legal basis: A check that never fails reports nothing. Muting tests, linters or scans moves errors into production.

- **How:** In `.github/workflows/*.yml` warns for `continue-on-error: true` and `if: false` on a step or job whose lines name a check (`check_words` in `data/code-quality.yml`, uploads and notifications left out); in scripts, workflows, Makefiles and package.json for `|| true` or `|| exit 0` after a test, lint or audit command, `git commit --no-verify` outside workflows and a test script that does nothing; and for file-wide `@ts-nocheck`, bare `eslint-disable` or `# type: ignore` in the first lines of at least as many files and as large a share as `data/thresholds.yml` sets (languages and left-out paths in `data/code-paths.yml`); gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Let check steps fail when they find errors; suppress known exceptions per rule or line, with a reason.
- **Sources:** [docs.github.com](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax), [cwe.mitre.org](https://cwe.mitre.org/data/definitions/1164.html), [arxiv.org](https://arxiv.org/abs/2510.20270) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/quality/neutralized-ci)

### QUAL-SUPPRESS-001

**Turned-off rules have a reason** · medium · Repository · No legal basis: A turned-off rule stays visible in the report: whoever reads it sees which rule is off, why and until when. Without a reason a green run would prove nothing.

- **How:** Reads `.github/rechtzeitig.yml` in the repository (`src/suppress.ts`) and fails for every entry without a known rule id, a category (not-applicable, false-positive, accepted-risk) or a reason, for reasons that are placeholders (`data/suppressions.yml`) or shorter than `quality/suppressions.min_reason_chars`, for an accepted risk without `expires`, for `expires` that is no real date, lies in the past or more than `max_expiry_days` ahead (`data/thresholds.yml`), for unknown fields and duplicates; such an entry turns nothing off, and a valid one turns its rule into suppressed, which still runs and shows its reason.
- **Fix:** Give every entry under suppress a valid rule id (rule), a category (category: not-applicable, false-positive or accepted-risk) and a reason (reason) that says why the rule does not apply here. An accepted risk needs an expiry date (expires: YYYY-MM-DD) within a year. Renew or remove expired entries.
- **Sources:** [docs.oasis-open.org](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html), [docs.github.com](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/sarif-support-for-code-scanning), [docs.github.com](https://docs.github.com/en/code-security/code-scanning/managing-code-scanning-alerts/resolving-code-scanning-alerts) · reviewed 2026-11-14 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/quality/suppressions)

### QUAL-TEST-001

**Tests can fail** · medium · Repository · No legal basis: A green test run only proves something when the tests can fail. Coding agents have been shown to edit tests until they are green.

- **How:** Reads test files (`tests` in `data/code-paths.yml`) and warns for assertions that compare a constant with itself (`expect(true).toBe(true)`, `assert True`), an assertion inside a try whose catch does nothing, a forced success (`process.exit(0)`, `outcome = "passed"`), test cases in a file without any assertion, `.only` and focused tests, and `--passWithNoTests` in scripts and runner configs (patterns in `data/code-quality.yml`); skipped tests warn above the count and share in `data/thresholds.yml`; gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Make each test check a property of the code that would differ when the code is wrong. Turn skipped and focused tests back on or delete them.
- **Sources:** [arxiv.org](https://arxiv.org/abs/2510.20270), [metr.org](https://metr.org/blog/2025-06-05-recent-reward-hacking/), [anthropic.com](https://www.anthropic.com/research/emergent-misalignment-reward-hacking), [jestjs.io](https://jestjs.io/docs/cli) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/quality/hollow-tests)

### QUAL-STUB-001

**No placeholder code in production paths** · low · Repository · No legal basis: Generated code often looks finished where it only simulates. Finding placeholders shows which features are not real yet.

- **How:** Matches code outside tests, docs, examples and stories (languages and left-out paths in `data/code-paths.yml`), comments included, against `data/code-quality.yml`: `throw new Error("Not implemented")`, `panic("TODO")`, `raise NotImplementedError("TODO")`, `pass  # TODO`, `TODO: implement`, elided code (`// ... rest of the code`), `// In a real app ...`, `// Simulate API call`, lorem ipsum and imports of mock data; info with the files that have most finds first; gives info instead of no finding when one of its files is over the `repo` limit in `data/thresholds.yml` or only a Git LFS pointer.
- **Fix:** Implement each find or take the feature out of the interface until it is real. Keep sample data in tests and stories.
- **Sources:** [cwe.mitre.org](https://cwe.mitre.org/data/definitions/546.html), [cwe.mitre.org](https://cwe.mitre.org/data/definitions/1164.html), [arxiv.org](https://arxiv.org/abs/2510.20270) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.8.0/checks/quality/placeholder-code)
