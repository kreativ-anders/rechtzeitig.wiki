<!-- Generated from checks/**/rule.yml of rechtzeitig v0.10.0 by npm run docs. Edit those, not this page. -->

Basics an automated test can find: alt texts, labels, contrast, language, ARIA. 9 checks, most severe first. All groups: [Checks](Checks).

## A11Y-ALT-001

**Images have a text alternative** · medium · Website · BFSG with § 3 BFSGV; EN 301 549 V3.2.1 clause 9.1.1.1 (WCAG 2.1 success criterion 1.1.1)

- **How:** Runs the axe-core rules listed for `accessibility/alt-text` in `data/accessibility.yml` on every visited own page with JavaScript on, inside the browser and without sending anything, and lists images, image buttons, image maps and SVG or ARIA images without a text alternative, with page and CSS selector; it only warns, since the BFSG does not apply to every site; warns instead of no finding when axe-core gave no result on one of these pages, naming the page and the reason (timeout or error).
- **Fix:** Give every informative image an alt attribute that says what it shows, decorative images alt="". Image buttons (input type=image) and image map areas need alt too, SVG and role=img graphics an aria-label or title. Required by the BFSG for e-commerce services to consumers since 28 June 2025, except for microenterprises; useful for every visitor.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsgv/), [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/non-text-content.html) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/accessibility/alt-text)

## A11Y-FORM-001

**Form fields have a label** · medium · Website · BFSG with § 3 BFSGV; EN 301 549 V3.2.1 clause 9.4.1.2 (WCAG 2.1 success criterion 4.1.2)

- **How:** Runs the axe-core rules listed for `accessibility/form-labels` in `data/accessibility.yml` on every visited own page with JavaScript on, inside the browser and without sending anything, and lists input fields, text areas, select boxes and ARIA input fields without an accessible name, with page and CSS selector; it only warns, since the BFSG does not apply to every site; warns instead of no finding when axe-core gave no result on one of these pages, naming the page and the reason (timeout or error).
- **Fix:** Connect every field to a `<label for>` or give it an aria-label. Required by the BFSG for e-commerce services to consumers since 28 June 2025, except for microenterprises; useful for every visitor.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsgv/), [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/name-role-value.html) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/accessibility/form-labels)

## A11Y-MOTION-001

**Videos that start automatically can be paused** · medium · Website · BFSG with § 3 BFSGV; EN 301 549 V3.2.1 clause 9.2.2.2 (WCAG 2.1 success criterion 2.2.2) and, with sound, clause 9.1.4.2 (WCAG 2.1 success criterion 1.4.2)

- **How:** Lists `<video autoplay>` elements without the controls attribute on all visited own pages, loaded with JavaScript, and names those that are not muted as playing sound; it cannot see the video's length or custom play buttons, so it only warns.
- **Fix:** Do not start videos automatically, or offer the controls attribute or your own pause button. Never play sound automatically. Autoplay also loads data many visitors never watch; preload="none" and a poster image save it.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsgv/), [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/pause-stop-hide.html), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/audio-control.html), [w3.org](https://www.w3.org/TR/web-sustainability-guidelines/#user-controlled-media) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/accessibility/autoplay-media)

## A11Y-NAME-001

**Buttons, links and frames have a name** · medium · Website · BFSG with § 3 BFSGV; EN 301 549 V3.2.1 clauses 9.4.1.2 and 9.2.4.4 (WCAG 2.1 success criteria 4.1.2 and 2.4.4)

- **How:** Runs the axe-core rules listed for `accessibility/control-names` in `data/accessibility.yml` on every visited own page with JavaScript on, inside the browser and without sending anything, and lists buttons, links and iframes without an accessible name, such as icon buttons without text, with page and CSS selector; it only warns, since the BFSG does not apply to every site; warns instead of no finding when axe-core gave no result on one of these pages, naming the page and the reason (timeout or error).
- **Fix:** Give buttons and links that only show an icon a visible text or an aria-label, and every iframe a title attribute. Required by the BFSG for e-commerce services to consumers since 28 June 2025, except for microenterprises; useful for every visitor.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsgv/), [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/name-role-value.html), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/link-purpose-in-context.html) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/accessibility/control-names)

## A11Y-STRUCT-001

**Lists, menus and tables are built correctly** · medium · Website · BFSG with § 3 BFSGV; EN 301 549 V3.2.1 clause 9.1.3.1 (WCAG 2.1 success criterion 1.3.1)

- **How:** Runs the axe-core rules listed for `accessibility/aria-structure` in `data/accessibility.yml` on every visited own page with JavaScript on, inside the browser and without sending anything, and lists lists, menus, tables, grids, tabs, trees and other ARIA roles that lack the children or the parent they need, such as a `role=menu` without menu items or an `<li>` outside a list, with page and CSS selector; it only warns, since the BFSG does not apply to every site; warns instead of no finding when axe-core gave no result on one of these pages, naming the page and the reason (timeout or error).
- **Fix:** Give elements with a composite role the children they need: role=menu and menubar need menuitem, tablist needs tab, list needs listitem, table and grid need row; and put every menuitem, tab or listitem inside its matching parent. `<ul>` and `<ol>` may only contain `<li>` directly. Where the role is wrong, remove it instead of adding children. Required by the BFSG for e-commerce services to consumers since 28 June 2025, except for microenterprises; useful for every visitor.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsgv/), [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/info-and-relationships.html), [w3.org](https://www.w3.org/TR/wai-aria-1.2/#mustContain) · reviewed 2026-11-14 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/accessibility/aria-structure)

## A11Y-ARIA-001

**ARIA attributes are valid** · low · Website · BFSG with § 3 BFSGV; EN 301 549 V3.2.1 clause 9.4.1.2 (WCAG 2.1 success criterion 4.1.2)

- **How:** Runs the axe-core rules listed for `accessibility/aria-attributes` in `data/accessibility.yml` on every visited own page with JavaScript on, inside the browser and without sending anything, and lists misspelled or unknown `aria-*` attributes, such as `aria-labeledby`, and attributes with an invalid value, such as `aria-hidden="yes"` or an `aria-controls` that names no element, with page and CSS selector; it only warns, since the BFSG does not apply to every site; warns instead of no finding when axe-core gave no result on one of these pages, naming the page and the reason (timeout or error).
- **Fix:** Fix typos in ARIA attributes (aria-labelledby with two l) and only use values WAI-ARIA allows: true or false for aria-hidden and aria-expanded, existing ids for aria-labelledby, aria-describedby and aria-controls. Screen readers ignore unknown attributes, so the element loses the information it was meant to carry. Required by the BFSG for e-commerce services to consumers since 28 June 2025, except for microenterprises; useful for every visitor.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsgv/), [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/name-role-value.html), [w3.org](https://www.w3.org/TR/wai-aria-1.2/#state_prop_def) · reviewed 2026-11-14 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/accessibility/aria-attributes)

## A11Y-CONTRAST-001

**Text has enough contrast** · low · Website · BFSG with § 3 BFSGV; EN 301 549 V3.2.1 clause 9.1.4.3 (WCAG 2.1 success criterion 1.4.3)

- **How:** Runs the axe-core rules listed for `accessibility/contrast` in `data/accessibility.yml` on every visited own page with JavaScript on, inside the browser and without sending anything, and lists text whose contrast against its background is below 4.5:1 (3:1 for large text), only where axe-core can compute the background; text over images or gradients is left out, with page and CSS selector; it only warns, since the BFSG does not apply to every site; warns instead of no finding when axe-core gave no result on one of these pages, naming the page and the reason (timeout or error).
- **Fix:** Change the text or background color to reach a contrast of at least 4.5:1, or 3:1 for large text (from 24 px, or 18.66 px bold). Required by the BFSG for e-commerce services to consumers since 28 June 2025, except for microenterprises; useful for every visitor.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsgv/), [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html) · reviewed 2026-11-08 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/accessibility/contrast)

## A11Y-LANG-001

**Page declares its language** · low · Website · BFSG with § 3 BFSGV; EN 301 549 V3.2.1 clause 9.3.1.1 (WCAG 2.1 success criterion 3.1.1)

- **How:** Reads `<html lang>` of the start page as the server sent it (JavaScript off) and compares it with the chosen language.
- **Fix:** Set the lang attribute on `<html>`, for example `<html lang="de">`.
- **Sources:** [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsg/), [gesetze-im-internet.de](https://www.gesetze-im-internet.de/bfsgv/), [etsi.org](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/03.02.01_60/en_301549v030201p.pdf), [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/language-of-page.html) · reviewed 2026-11-04 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/accessibility/page-language)

## A11Y-BP-001

**Landmarks, dialogs and live regions follow WAI-ARIA best practice** · info · Website · No legal basis: Not a WCAG requirement, but WAI-ARIA and HTML recommend it: screen reader users jump by landmarks, recognize dialogs by their name and hear live regions without one interrupting the other.

- **How:** Runs the axe-core rules listed for `accessibility/best-practices` in `data/accessibility.yml`, including its own `custom` rules, on every visited own page with JavaScript on, inside the browser and without sending anything, and lists more than one banner or main landmark, dialogs without an accessible name, `aria-hidden="false"`, and pages with more live regions than `max_live_regions` in `data/thresholds.yml`, with page and CSS selector; it only gives hints; warns instead of no finding when axe-core gave no result on one of these pages, naming the page and the reason (timeout or error).
- **Fix:** Use only one top-level `<header>` or role=banner and only one visible `<main>` per page. Give every dialog (`<dialog>`, role=dialog or alertdialog) a name with aria-labelledby or aria-label. Remove aria-hidden="false"; leaving the attribute out means the same. Collect announcements in as few live regions (aria-live, role=status or alert) as possible.
- **Sources:** [w3.org](https://www.w3.org/TR/wai-aria-1.2/#banner), [w3.org](https://www.w3.org/TR/wai-aria-1.2/#main), [html.spec.whatwg.org](https://html.spec.whatwg.org/multipage/grouping-content.html#the-main-element), [w3.org](https://www.w3.org/TR/wai-aria-1.2/#dialog), [w3.org](https://www.w3.org/TR/wai-aria-1.2/#aria-hidden), [w3.org](https://www.w3.org/TR/wai-aria-1.2/#dfn-live-region) · reviewed 2026-11-14 · [code](https://github.com/kreativ-anders/rechtzeitig/tree/v0.10.0/checks/accessibility/best-practices)
