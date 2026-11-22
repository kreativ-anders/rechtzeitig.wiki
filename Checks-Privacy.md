<!-- Generated from checks/**/rule.yml of rechtzeitig v0.10.0 by npm run docs. Edit those, not this page. -->

Cookies, trackers and third parties before consent, the consent banner, and whether the privacy policy names what the site and the code use. 16 checks, most severe first. All groups: [Checks](Checks).

## LEG-EU-CNS-001

**No third-party servers before consent** · high · Website · Art. 6(1) GDPR, § 25 TDDDG, LG München I 3 O 17493/20 (Google Fonts)

- **How:** Records every request to another site (registrable domain by the Public Suffix List in `data/public-suffixes.dat`, so tenants of shared hosts like azurewebsites.net differ) while loading pages without clicks, groups hosts by vendor from `data/third-parties.yml` (else by domain); `consent: required` vendors fail, others warn, and a page that did not load with JavaScript warns instead of no finding.
- **Fix:** Host fonts, scripts and libraries yourself; load embeds (videos, maps) only after a click or consent.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [gesetze-bayern.de](https://www.gesetze-bayern.de/Content/Document/Y-300-Z-BECKRS-B-2022-N-612) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/privacy/third-parties-before-consent)

## LEG-EU-CNS-002

**No cookies before consent** · high · Website · § 25 TDDDG (German Telecommunications Digital Services Data Protection Act), BGH I ZR 7/16 (Cookie-Einwilligung II)

- **How:** Lists cookies and localStorage set while loading the site without clicks, from both loads; matches names against `data/third-parties.yml`, and warns instead of no finding when a page did not load with JavaScript.
- **Fix:** Set only strictly necessary cookies right away, all others only after consent.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [bundesgerichtshof.de](https://www.bundesgerichtshof.de/SharedDocs/Pressemitteilungen/DE/2020/2020067.html) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/privacy/cookies-before-consent)

## LEG-EU-CNS-003

**Consent banner can be rejected on the first layer** · high · Website · § 25 TDDDG, Art. 7(3) GDPR

- **How:** In dialogs, cookie containers and shadow roots of the start page, looks for an accept button (`consent_accept`) without a visible, enabled reject button (`consent_reject`); hidden or disabled controls do not count.
- **Fix:** Offer an equal "Reject all" button right next to "Accept all".
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/privacy/consent-reject)

## LEG-EU-CNS-004

**Optional cookie categories are not preselected** · high · Website · § 25 TDDDG, ECJ C-673/17 (Planet49)

- **How:** Finds ticked, enabled checkboxes whose label is an optional category (`consent_optional`), also in shadow roots.
- **Fix:** Leave statistics, marketing and similar categories unticked by default.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62017CJ0673) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/privacy/consent-preselected)

## LEG-EU-CNS-009

**Tracking ids from the code do not load before consent** · high · Repository + website · § 25(1) TDDDG; Art. 6(1)(a) GDPR

- **How:** Finds tag and account ids of tracking services in the repository's templates, code, config and tracked .env files (`ids` in `data/third-parties.yml`, files in `data/consent-tools.yml`) and looks for each in the URLs the visited pages requested without a click, or in their served code while the vendor was contacted: loaded fails with the line, an id not loaded warns only when neither the site (banner, consent platform) nor the repository (packages, loader scripts in `data/consent-tools.yml`) has a consent tool; warns instead of no finding when a page did not load with JavaScript.
- **Fix:** Load the tag only after consent, for example through the consent tool (script blocking) or Google Consent Mode with default "denied" and no cookies before.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [datenschutzkonferenz-online.de](https://www.datenschutzkonferenz-online.de/media/oh/OH_Digitale_Dienste.pdf) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/privacy/tracking-ids-vs-consent)

## LEG-EU-CNS-010

**Consent tool from the repository is active on the site** · high · Repository + website · § 25(1) TDDDG; Art. 6(1)(a), Art. 7 GDPR

- **How:** Finds a consent tool in the repository (`packages` and loader `scripts` in `data/consent-tools.yml`) and, when the start page shows no banner with an accept button while services with `consent: required` in `data/third-parties.yml` load: fails when the repository loads a hosted platform the site never contacted, warns when the platform loaded or for a self-hosted library; warns instead of no finding when a page did not load with JavaScript.
- **Fix:** Check that the consent tool is part of the deployed build (right environment, domain enabled at the provider, script before the trackers) and that it blocks the trackers until consent.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [datenschutzkonferenz-online.de](https://www.datenschutzkonferenz-online.de/media/oh/OH_Digitale_Dienste.pdf) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/privacy/consent-tool-not-active)

## LEG-EU-CNS-005

**Consent can be changed or withdrawn later** · medium · Website · Art. 7(3) GDPR, § 25 TDDDG

- **How:** When the start page has a consent banner (`consent_accept` in dialogs, cookie containers or shadow roots), looks on the start page outside the banner, then on the privacy policy linked from the start page or its hreflang version in the scan language (using the link words of every language in `lang/*.yml`), for a link or button to the consent settings (`consent_settings`, also by aria-label or title); the scan never clicks, so a widget that appears only after a choice is not seen.
- **Fix:** Offer an always visible link or icon on every page that opens the cookie settings directly, for example "Cookie settings" in the footer.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [datenschutzkonferenz-online.de](https://www.datenschutzkonferenz-online.de/media/oh/20221205_oh_Telemedien_2021_Version_1_1_Vorlage_104_DSK_final.pdf) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/privacy/consent-withdraw-link)

## LEG-EU-CNS-006

**Google tags report no consent before a choice** · medium · Website · § 25 TDDDG, Art. 7 GDPR; Google Consent Mode is no legal requirement but a technical signal

- **How:** Reads the consent parameters of requests to Google measurement and ads endpoints (`data/google-tags.yml`) made before any click: a `gcs` state with ad or analytics storage granted or a TCF string in `gdpr_consent` fails, no readable `gcs` warns, only denied gives no finding; `gcd` is ignored, because Google sends it with or without Consent Mode; warns instead of no finding when a page did not load with JavaScript.
- **Fix:** Set Consent Mode to "denied" with `gtag('consent', 'default', …)` before any Google tag and update it only after the choice in the banner; send a TCF string only after the choice. Or load Google tags only after consent.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [developers.google.com](https://developers.google.com/tag-platform/security/concepts/consent-mode), [developers.google.com](https://developers.google.com/tag-platform/security/guides/consent), [developers.google.com](https://developers.google.com/tag-platform/devguides/gtag-integration), [support.google.com](https://support.google.com/google-ads/answer/10021549), [support.google.com](https://support.google.com/admanager/answer/9999955) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/privacy/google-consent-mode)

## LEG-EU-CNS-007

**Rejecting is as visible as accepting in the consent banner** · medium · Website · § 25 TDDDG, Art. 4(11) and Art. 7 GDPR

- **How:** In the start page's banner with JavaScript, compares the largest visible, enabled accept button (`consent_accept`) with the largest visible, enabled reject button (`consent_reject`), skips when their size cannot be read, and warns when reject has under half the area, under 80 % of the font size, or a WCAG contrast below 3:1 while accept reaches 4.5:1 (thresholds in `data/thresholds.yml`), or when a banner button uses shaming words (`shaming`, shared with `legal/confirmshaming`).
- **Fix:** Show "Reject all" in the same size, font and readability as "Accept all", with a neutral label.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [datenschutzkonferenz-online.de](https://www.datenschutzkonferenz-online.de/media/oh/20221205_oh_Telemedien_2021_Version_1_1_Vorlage_104_DSK_final.pdf), [edpb.europa.eu](https://www.edpb.europa.eu/system/files/documents/2023-01/edpb_20230118_report_cookie_banner_taskforce_en.pdf), [edpb.europa.eu](https://www.edpb.europa.eu/system/files/documents/2023-02/edpb_03-2022_guidelines_on_deceptive_design_patterns_in_social_media_platform_interfaces_v2_en_0.pdf) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/privacy/consent-equal-choice)

## LEG-EU-DSE-004

**Privacy policy names the services the site uses** · medium · Website · Art. 13(1)(e) GDPR

- **How:** For every contacted third-party service, looks for its name (`names` in `data/third-parties.yml`, else its domain) as a whole word in the privacy policy (linked from the start page or its hreflang version in the scan language); warns instead of no finding when a page did not load with JavaScript.
- **Fix:** List every embedded service with purpose and legal basis in the privacy policy.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-03 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/privacy/vendors-in-privacy-policy)

## LEG-EU-DSE-005

**Privacy policy names transfers outside the EU** · medium · Website · Art. 13(1)(f), Art. 44 ff. GDPR, ECJ C-311/18 (Schrems II)

- **How:** Takes the company country of the site's own hosting provider from the start page's response headers (`headers`, `country` in `data/hosting.yml`) and of each third-party service (`country` in `data/third-parties.yml`), the IP country from IPinfo only with `ipinfo-token` for what the data does not know (for the own server only info, as it may be an edge server), and for countries outside the EEA (`data/countries.yml`) looks for `third_country` wording in the privacy policy (linked from the start page or its hreflang version in the scan language); whether the policy names the host at all is LEG-EU-DSE-007; warns instead of no finding when a page did not load with JavaScript.
- **Fix:** Name the country and the safeguard for the hosting provider and each service outside the EU/EEA (for example Data Privacy Framework, standard contractual clauses).
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [eur-lex.europa.eu](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62018CJ0311), [eur-lex.europa.eu](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32023D1795), [eur-lex.europa.eu](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62023TJ0553) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/privacy/third-country)

## LEG-EU-DSE-006

**Privacy policy names the services in the code** · medium · Repository + website · Art. 13(1)(e) GDPR

- **How:** Maps the runtime dependencies of every `package.json` (not devDependencies) to services by `packages` in `data/third-parties.yml`, leaves out those the visited pages contacted (`privacy/vendors-in-privacy-policy` covers them), and looks for the rest by `names` as whole words in the privacy policy (linked from the start page or its hreflang version in the scan language); an unreadable `package.json` gives info, never no finding.
- **Fix:** Name every service the application sends data to, also from the server (payment, AI, database, error reports), with purpose, legal basis and the recipient's country in the privacy policy.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/privacy/sdks-in-privacy-policy)

## LEG-EU-DSE-007

**Privacy policy names the hosting provider** · medium · Repository + website · Art. 13(1)(e), Art. 28 GDPR

- **How:** Finds the hosting provider when a deploy file in the repository (`files`, `contains` in `data/hosting.yml`) and a response header of the live start page (`headers` there) agree, then looks for its `names` as whole words in the privacy policy (linked from the start page or its hreflang version in the scan language); one side alone is a skip. Whether a transfer outside the EU/EEA is covered is LEG-EU-DSE-005, which needs no repository.
- **Fix:** Name the hosting provider as processor with address, purpose (serving the site, server logs) and legal basis.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/privacy/hosting-in-policy)

## LEG-EU-DSE-008

**Privacy policy names where forms send their data** · medium · Repository + website · Art. 13(1)(e) and (f), Art. 28, Art. 44 GDPR

- **How:** Finds form backends in the repository's templates, code and config (`forms` in `data/third-parties.yml`, files in `data/consent-tools.yml`) and forms on the visited pages (from the load without JavaScript where the load with JavaScript failed) whose action host the repository names, then looks for each receiver's `names` as whole words in the privacy policy (linked from the start page or its hreflang version in the scan language); a receiver outside the EEA (`data/countries.yml`) without third-country wording gives info.
- **Fix:** Name the form service as recipient (processor) with purpose, legal basis, storage period and country, for a provider outside the EU with the basis of the transfer. Or send the form to your own server.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-09 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/privacy/form-receiver)

## LEG-EU-FNT-001

**Google Fonts: where the repository loads them** · medium · Repository + website · Art. 6(1) GDPR; LG München I, 20 Jan 2022, 3 O 17493/20

- **How:** Takes the site's requests to the hosts in `data/fonts.yml` and finds the lines in the repository's templates, styles and code (`files` there; no fixtures, tests, lockfiles, `node_modules` or CSP lines) that name these hosts, and notes installed self-hosting packages or `next/font` imports from the same file; loaded fails with the repository lines, referenced but not loaded gives info, files too large to read rule out no finding; warns instead of no finding when a page did not load with JavaScript.
- **Fix:** Remove the lines found and host the fonts yourself, for example with @fontsource or next/font. When such a package is already installed, the site probably runs an older build or a theme loads the font.
- **Sources:** [gesetze-bayern.de](https://www.gesetze-bayern.de/Content/Document/Y-300-Z-BECKRS-B-2022-N-612), [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/privacy/google-fonts-source)

## LEG-EU-CNS-008

**Cookies that need consent live at most 13 months** · low · Website · Art. 5(1)(e) GDPR, § 25 TDDDG

- **How:** Warns when a known tracking cookie (`data/third-parties.yml`) or a cookie of another site set without clicks expires more than 397 days (13 months, `data/thresholds.yml`) after the scan; long-lived own cookies only give info; gives info instead of no finding when a page did not load with JavaScript.
- **Fix:** Limit the lifetime of analytics and advertising cookies to at most 13 months and do not extend it automatically on new visits.
- **Sources:** [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/ttdsg/__25.html), [datenschutzkonferenz-online.de](https://www.datenschutzkonferenz-online.de/media/oh/20221205_oh_Telemedien_2021_Version_1_1_Vorlage_104_DSK_final.pdf), [cnil.fr](https://www.cnil.fr/sites/default/files/2026-01/recommandation_cookies_consolidee.pdf) · reviewed 2026-11-21 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/privacy/cookie-lifetime)
