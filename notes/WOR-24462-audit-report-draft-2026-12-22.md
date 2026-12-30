> Copy for browsing in the app. The copy of record is worksight-planning-docs `WOR-24462/audit-report-draft-2026-12-22.md`; edit it there. Evidence links open on GitHub.

---
role: qa (audit report draft for JP)
ask: Write the screen-reader audit findings as a consultancy-style report, with steps to reproduce on Windows and iPhone
ticket: WOR-24462, WOR-24464
pr: none
date: 2026-12-22
code_checked: GAPartners/worksight development @ b6111f200f (via prior-art-a11y-2026-12-21.md)
status: partial
---

# WorkSight Elevate: screen-reader audit, P1 and phone flows (draft findings)

| Document control | |
|---|---|
| Product | WorkSight Elevate (`GAPartners/worksight`, development @ b6111f200f) |
| Environment tested | Staging, test client 268 Skynets |
| Audit epic and tickets | WCAG 2.2 AA baseline audit (WOR-24435); the NVDA and JAWS walk (WOR-24462); the VoiceOver and TalkBack walk (WOR-24464) |
| Tested by | Claude session for JP (pre-pass); final passes by JP |
| Test dates | 2026-12-17, 2026-12-21 |
| Report date and version | 2026-12-22, draft 1 |
| Status | Pre-pass leads, to be confirmed with NVDA, JAWS and VoiceOver |

## 1. Summary

**Verdict.** The evaluated sample does not meet WCAG 2.2 level AA. This is a statement about the
pages walked, not a conformance claim for the product: WCAG-EM notes an evaluation of a sample does
not by itself support a claim.

Twenty-four open findings across the seven P1 flows and the four phone flows, plus one mostly
resolved (SR-09) and one withdrawn (SR-W1). Two block a task outright for keyboard users: opening a
client (SR-01) or an employee (SR-16) from their lists. Seven are serious, eleven moderate and four
minor.

Three runs feed this report:
- Orca on Linux against staging (2026-12-17 to 12-29): SR-01 to SR-18.
- NVDA 2026.3.3 with Chrome 159 on Windows 11, and TalkBack 16 with Chrome 159 on an Android 16
  emulator, against staging and the local stack (2026-12-28 and 12-29, JP's laptop session): these
  confirmed or adjusted SR-01 to SR-18 and added SR-19 to SR-25 (sections 4d and 4e).
- JAWS and VoiceOver are not run yet.

| Severity | Count | Findings |
|---|---|---|
| Blocker | 2 | SR-01, SR-16 |
| Serious | 7 | SR-02, SR-10, SR-11, SR-18, SR-20, SR-21, SR-22 |
| Moderate | 11 | SR-03, SR-04, SR-06, SR-08, SR-12, SR-13, SR-14, SR-15, SR-19, SR-23, SR-24 |
| Minor | 4 | SR-05, SR-07, SR-17, SR-25 |
| Mostly resolved | 1 | SR-09 (now a usability note) |
| Withdrawn | 1 | SR-W1 |

## 2. Scope

- **Product:** WorkSight Elevate, modern theme, light scheme.
- **Flows:** the P1 flows for the NVDA and JAWS walk (F01, F02, F04, F07, F08, F10, F11) and the
  phone flows for the VoiceOver and TalkBack walk (F01, F02, F04, F06), from the flow list in the
  audit-suite setup ticket (WOR-24454).
- **Standard:** WCAG 2.2 level AA. The screen-reader cards name 1.3.1, 1.3.2, 2.4.1, 2.4.3, 4.1.2
  and 4.1.3. Failures of other AA criteria seen on the way are reported too, each marked with the
  sibling audit ticket that owns that criterion.
- **Not in scope:** fixing anything. The audit epic (WOR-24435) records findings only; remediation
  epics come after it.

## 3. Method

1. Walk each flow page by page with a screen reader: heading navigation, landmark navigation, Tab
   order from the top, and the flow's own task (sign in, open a message, open a client).
2. On each page, check the DOM for what the screen reader reported: the heading outline, landmarks,
   accessible names, focus position, and where a message is inserted.
3. Record a finding only when the screen reader output and the DOM agree. One false lead was
   dropped this way (SR-P1 in section 5).
4. Locate each finding in the code at `development` so the fix location is real, not guessed.

### Test environment used for this draft

| Item | Value |
|---|---|
| Screen reader | Orca 46.1 (Linux), speech captured from its log and replayed as audio |
| Browser | Chromium from Playwright 1.63, `--force-renderer-accessibility` |
| Widths | Desktop 1280 by 700; phone 390 by 780 with a mobile user agent |
| Environment | Staging, test client 268 Skynets and its test employee (see `test-users.md`), signed in as the QA internal HR account; employee and manager views by impersonation with a logged reason |
| Dates | 2026-12-17 and 2026-12-21 |

### Environment the tickets require for the final record

| Platform | Screen reader | Browser | Ticket |
|---|---|---|---|
| Windows 11 | NVDA, current release | Chrome, current | WOR-24462 |
| Windows 11 | JAWS, current release (a 40-minute demo mode works without a licence) | Chrome, current | WOR-24462 |
| iPhone, current iOS | VoiceOver | Safari | WOR-24464 |
| macOS | VoiceOver | Safari | WOR-24464 |
| Android | TalkBack | Chrome | WOR-24464 |

Record each version in the findings file. The audit runs on the local stack's seed, never on
staging.

### Severity and fix location (from the audit's Decided answers)

- **Blocker:** a person using a keyboard, screen reader, zoom or high contrast cannot finish the task.
- **Serious:** they can finish it only with real difficulty, or they miss information others get.
- **Moderate:** a workaround exists and no information is lost.
- **Minor:** friction with no lost information.
- **Fix location:** DS theme, DS component, or Product code.

### Summary of results by success criterion

Outcome terms are WCAG-EM's (Passed, Failed, Cannot tell, Not checked); the last column uses the
VPAT 2.5 conformance terms, for reuse in an Accessibility Conformance Report later.

| Criterion | Level | Outcome | Findings | VPAT term |
|---|---|---|---|---|
| 1.1.1 Non-text Content | A | Failed | SR-23, SR-25 | Partially Supports |
| 1.3.1 Info and Relationships | A | Failed | SR-04, SR-05, SR-13, SR-14, SR-17 | Does Not Support |
| 1.3.2 Meaningful Sequence | A | Not checked | | Not Evaluated |
| 1.4.10 Reflow | AA | Failed | SR-11 | Does Not Support |
| 2.1.1 Keyboard | A | Failed | SR-01, SR-02, SR-16, SR-18 | Does Not Support |
| 2.4.1 Bypass Blocks | A | Cannot tell | `main` landmark present (SR-P2); skip link not checked | Not Evaluated |
| 2.4.2 Page Titled | A | Failed | SR-12 | Does Not Support |
| 2.4.3 Focus Order | A | Failed | SR-06, SR-15, SR-22 | Partially Supports |
| 2.4.4 Link Purpose (In Context) | A | Failed | SR-03, SR-08 | Partially Supports |
| 2.4.6 Headings and Labels | AA | Failed | SR-04 | Partially Supports |
| 2.4.7 Focus Visible | AA | Failed | SR-06 | Partially Supports |
| 2.4.11 Focus Not Obscured (Minimum) | AA | Failed | SR-10 | Does Not Support |
| 2.5.3 Label in Name | A | Failed | SR-07 | Partially Supports |
| 4.1.2 Name, Role, Value | A | Failed | SR-01, SR-02, SR-03, SR-08, SR-16, SR-18, SR-19, SR-22, SR-24 | Does Not Support |
| 4.1.3 Status Messages | AA | Failed (TalkBack); passed in NVDA and Orca | SR-20, SR-21 | Does Not Support |

### Limitations

- Orca on Linux is not one of the tickets' screen readers. NVDA, JAWS and VoiceOver can phrase
  things differently, so each finding still needs a listen on the real pairing.
- Run on staging, not the local seed. The findings files must be written from the local stack.
- A small sample: the P1 and phone flows only, one test client, one test employee.
- Tab passes were 20 to 28 presses from the top, so content below long side menus was read by
  heading and landmark only.

## 4. Findings

Each finding gives what fails, who it hurts, where it is in the code, what to change, and the
evidence. Steps to reproduce are in section 6. Evidence files are in `evidence-2026-12-21/`.

### SR-01 Client rows cannot be opened by keyboard or screen reader

| Field | Value |
|---|---|
| WCAG | 2.1.1 Keyboard (A); 4.1.2 Name, Role, Value (A) |
| Severity | Blocker |
| Expected | Each client row has a link (or is a focusable row) that Tab reaches and Enter opens, announced with the client name |
| Flow and page | F11, `/clients` (Internal HR) |
| Element | Every row of the client table |
| Fix location | Product code, `apps/worksight` |
| Code | `apps/worksight/app/views/clients/_table.html.slim` (`tr.clickable-row data-href=…`); click handler in `apps/worksight/app/assets/javascripts/_tables.js:4-20` |
| Owner of the criterion | 2.1.1 sits with "Find clickable cards and KPI tiles that are not buttons or links" (WOR-24460); 4.1.2 is in this card |

**What fails.** Each row is a `<tr>` with a `data-href` and a jQuery click handler. It has no link,
no button role, no `tabindex` and no key handler. Tab moves from the column headers straight to the
pagination below the table, and a screen reader announces the row text but offers no way to
activate it.

**User impact.** A screen-reader or keyboard user cannot open a client from the list, which is the
first step of every Internal HR task. The client search may be a workaround; it was not tested.

**Recommendation.** Put a real link in the first cell (the client name) pointing at `data-href`,
and keep the row click as a mouse convenience. That matches the row pattern the design-system
migration already uses (Enter and Space on a focusable row, WOR-12664 plan lines 391-396), but a
link is simpler and announces correctly. The same `clickable-row` pattern appears in about 75 files;
log this once against the pattern, list the client list as the walked instance, and note the count.

**Evidence.** Video `A1` (kept out of the repo: other clients' names), screenshot
[ORCA-001-002-client-rows-and-stars-redacted.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/ORCA-001-002-client-rows-and-stars-redacted.png), Orca Tab log: headers, then "navigation, First
link".

### SR-02 Favourite star is a click-only icon with no name

| Field | Value |
|---|---|
| WCAG | 2.1.1 Keyboard (A); 4.1.2 Name, Role, Value (A) |
| Severity | Serious |
| Expected | A toggle button named "Favourite <client>", reachable by Tab, that announces pressed or not pressed |
| Flow and page | F11, `/clients` |
| Element | Star in the first cell of each row |
| Fix location | Product code |
| Code | `clients/_table.html.slim`, `td.clickable-star.pointer > i.fa-star`, inline `$('.clickable-star').click` handler at the bottom of the file |

**What fails.** The star is an `<i>` icon with a click handler: no button, no name, not focusable.
Its on/off state is shown only by colour and fill.

**User impact.** Screen-reader and keyboard users cannot favourite a client and cannot tell which
clients are favourites.

**Recommendation.** A `<button aria-pressed="true|false" aria-label="Favourite <client name>">` with
the icon inside it marked `aria-hidden`.

**Evidence.** [ORCA-001-002-client-rows-and-stars-redacted.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/ORCA-001-002-client-rows-and-stars-redacted.png).

### SR-03 Breadcrumb home link has no accessible name

| Field | Value |
|---|---|
| WCAG | 4.1.2 Name, Role, Value (A); 2.4.4 Link Purpose (In Context) (A) |
| Severity | Moderate |
| Expected | The first breadcrumb link is announced as "Home, link" |
| Flow and page | F02, F04, F07, F08, F10, F11: every page with the modern breadcrumb |
| Element | Home icon at the start of the breadcrumb |
| Fix location | Product code (passes an empty label to the DS `BreadcrumbItem`) |
| Code | `apps/worksight/app/javascript/application/components/Breadcrumbs/AppBreadcrumbs.tsx:28-33` (`label={item.isHome ? '' : item.title}`) |
| Known before | Yes: logged on WOR-22531 as "there before, not this change" (axe `link-name`) |

**What fails.** The link holds only an `aria-hidden` home icon, so it has no name. Screen readers
fall back to the URL: Orca says "dashboard link" or "clients link".

**Recommendation.** Pass `label="Home"` visually hidden, or `aria-label="Home"` on the link.

**Evidence.** [ORCA-003-breadcrumb-home-manager-dashboard.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/ORCA-003-breadcrumb-home-manager-dashboard.png), [ORCA-003-breadcrumb-home-unnamed-redacted.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/ORCA-003-breadcrumb-home-unnamed-redacted.png), video [`V2`](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/videos/V2-desktop-employee-pages-voice.mp4).

### SR-04 Pay history page has no headings

| Field | Value |
|---|---|
| WCAG | 1.3.1 Info and Relationships (A); 2.4.6 Headings and Labels (AA) |
| Severity | Moderate |
| Expected | The page title is a level 1 heading, and the vouchers sit under a level 2 heading |
| Flow and page | F04, `/clients/:client_id/pay-history/:year` (WSE), desktop and phone |
| Element | The "Pay History" title |
| Fix location | Product code |
| Code | `apps/worksight/app/javascript/application/components/Employees/PayHistory/PayHistoryPage.tsx:63-80` (title passed to MUI `CardHeader`, which renders a styled span) |

**What fails.** The page has no h1 to h6 at all. Pressing H gives "No more headings".

**User impact.** Screen-reader users can't jump to the page title or the year's vouchers, and can't
confirm which page they are on (the document title doesn't help either, SR-12).

**Recommendation.** Render the title as the page's `<h1>` (for example MUI v7 `CardHeader`
`slotProps={{ title: { component: 'h1' } }}`) and give the voucher list an `<h2>`.

**Evidence.** [ORCA-004-pay-history-no-headings.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/ORCA-004-pay-history-no-headings.png), [B1-F04-phone-pay-history.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/B1-F04-phone-pay-history.png), videos [`V2`](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/videos/V2-desktop-employee-pages-voice.mp4), [`V4`](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/videos/V4-phone-employee-pages-voice.mp4).

### SR-05 New hire form skips heading levels

| Field | Value |
|---|---|
| WCAG | 1.3.1 Info and Relationships (A) |
| Severity | Minor |
| Expected | Section titles are level 2 headings under the level 1 "New Hire" |
| Flow and page | F10, `/admin/clients/:client_id/new-hires/new` (HR Admin) |
| Element | "Onboarding Details", "Payroll Details" |
| Fix location | Product code |
| Code | `components/Hires/OnboardingDetailsForm.tsx:200`, `components/Hires/PayrollDetailsForm.tsx:413` (`<h4>`), under the `<h1>` in `components/NewHire/new/NewHireForm.tsx:294` |

**What fails.** The outline goes h1 "New Hire", then h4 "Onboarding Details" and h4 "Payroll
Details", with no h2 or h3.

**Recommendation.** Make the section titles `<h2>`, keeping their look. The preview step's h4 takes
focus on route change (`PreviewForm.tsx:50`), so keep that ref when changing its level.

**Evidence.** [ORCA-005-new-hire-heading-skip.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/ORCA-005-new-hire-heading-skip.png), video [`A2`](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/videos/A2-manager-pages.mp4).

### SR-06 "Close chat" button takes focus while invisible

| Field | Value |
|---|---|
| WCAG | 2.4.3 Focus Order (A); 2.4.7 Focus Visible (AA) |
| Severity | Moderate |
| Expected | Tab never reaches controls of the closed chat panel |
| Flow and page | F01 `/login`, F11 `/clients`, and likely every page with HR Assist |
| Element | "Close chat" button of the HR Assist widget, top right |
| Fix location | DS component (`AiChat` in `@gapartners/ui`), mounted by `features/boostChat/BoostChat.tsx` |
| Owner of the criterion | 2.4.7 sits with "Check focus visibility, keyboard traps and obscured focus" (WOR-24459); 2.4.3 is in this card |

**What fails.** With the chat closed, Tab after "Open HR Assist" lands on a 40 by 40 px "Close
chat" button at the top right that draws nothing and shows no focus ring. Screen readers announce
"Close chat, button" for a control nobody can see.

**User impact.** Keyboard users lose track of focus; screen-reader users hear a control for a panel
that is not open.

**Recommendation.** Unmount the closed panel, or mark it `inert` (or `hidden`) while closed.

**Evidence.** [ORCA-006-sign-in-close-chat-focus.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/ORCA-006-sign-in-close-chat-focus.png), videos [`V1`](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/videos/V1-desktop-sign-in-voice.mp4), [`A3`](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/videos/A3-sign-in-page.mp4).

### SR-07 App switcher names include the avatar letter

| Field | Value |
|---|---|
| WCAG | 2.5.3 Label in Name (A) |
| Severity | Minor |
| Expected | The buttons are announced as "Time & Labor", "Management Portal", "Employee Portal" |
| Flow and page | F02, F07, F08: side menu on every page |
| Element | "Time & Labor", "Management Portal", "Employee Portal" buttons |
| Fix location | Product code |
| Code | `apps/worksight/app/javascript/application/components/Layout/SideNavSsoLinks.tsx:109-111` (`<Avatar>{name.charAt(0)}</Avatar>` inside the link) |
| Owner of the criterion | 2.5.3 is outside this card's list; record it for the audit owner |

**What fails.** The decorative avatar letter is part of the accessible name: "T Time & Labor".
Speech-input users who say "click Time & Labor" may not match.

**Recommendation.** `aria-hidden` on the `Avatar`.

**Evidence.** [ORCA-007-app-switcher-names.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/ORCA-007-app-switcher-names.png), video [`A2`](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/videos/A2-manager-pages.mp4).

### SR-08 Favourites sort link is read as "▲ link"

| Field | Value |
|---|---|
| WCAG | 2.4.4 Link Purpose (In Context) (A); 4.1.2 Name, Role, Value (A) |
| Severity | Moderate |
| Expected | The link is announced as "Sort by favourite", with the sort state on the header |
| Flow and page | F11, `/clients`, first column header |
| Element | Sort link wrapping only the star icon |
| Fix location | Product code |
| Code | `clients/_table.html.slim`, first `th`: `sort_link(...)` wrapping only `i.fas.fa-star` |

**What fails.** The link's only text is the sort arrow, so it is announced as "▲ link", with no
column name and no sort state.

**Recommendation.** Visible or visually hidden text "Sort by favourite", and `aria-sort` on the
`th`.

**Evidence.** Orca Tab log in video `A1` (kept out of the repo).

### SR-09 Inbox message panel has no name and doesn't close with Escape

| Field | Value |
|---|---|
| WCAG | 4.1.2 Name, Role, Value (A); 2.4.3 Focus Order (A) |
| Severity | Moderate |
| Expected | The panel is announced with the message title; Escape or Back returns focus to the message in the list |
| Flow and page | F06, `/clients/:client_id/apps/notifications/inbox?id=…` (WSE), desktop and phone |
| Element | The panel that shows an opened message |
| Fix location | Product code (notifications app; component not yet located) |

**What fails.** Opening a message moves focus to its title, which is good. But the panel has no
name and no dialog or region role, Escape does not close it, and Tab from the title goes straight
to the footer links, skipping any message actions. Focus never returns to the message in the list.

**User impact.** Screen-reader users can read the message but get no clear way back to the list.
On phone there is a visible "Back" link above the title, but Tab from the title moves away from it.

**Recommendation.** Either treat the panel as a named region (`role="region"` with
`aria-labelledby` on the title) with "Back" first in its Tab order, or as a dialog that closes on
Escape and returns focus to the message that opened it.

**Evidence.** [V2-desktop-inbox-message-open.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/V2-desktop-inbox-message-open.png), [V4-phone-inbox-message-open.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/V4-phone-inbox-message-open.png), videos [`V2`](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/videos/V2-desktop-employee-pages-voice.mp4), [`V4`](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/videos/V4-phone-employee-pages-voice.mp4).

### SR-10 Cookie banner covers the focused Email field on phone

| Field | Value |
|---|---|
| WCAG | 2.4.11 Focus Not Obscured (Minimum) (AA, new in 2.2) |
| Severity | Serious |
| Expected | A focused field is never hidden behind the banner |
| Flow and page | F01, `/login`, phone width |
| Element | Email Address field and the "Open HR Assist" button under the OneTrust banner |
| Fix location | Third-party configuration (OneTrust console); loader in `apps/worksight/app/views/layouts/_cookie_policy.html.slim` |
| Owner of the criterion | WOR-24459 (focus visibility and obscured focus) |

**What fails.** At 390 px wide the banner covers the bottom 60 percent of the screen, including the
Email field (field top 348 px, banner top 335 px) while it has focus. The HR Assist button is under
it too.

**User impact.** Sighted keyboard and switch users, and low-vision VoiceOver users, can't see the
field they are typing into until they dismiss the banner.

**Recommendation.** Configure the banner as a smaller bottom bar on narrow screens, or move focus to
the banner first so it is dealt with before sign-in.

**Evidence.** [B0-phone-cookie-banner-covers-email.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/B0-phone-cookie-banner-covers-email.png), [V3-phone-cookie-banner-covers-email.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/V3-phone-cookie-banner-covers-email.png), video [`V3`](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/videos/V3-phone-sign-in-voice.mp4).

### SR-11 Inbox does not reflow at phone width

| Field | Value |
|---|---|
| WCAG | 1.4.10 Reflow (AA) |
| Severity | Serious |
| Expected | At 390 px the inbox shows one column with no sideways scrolling |
| Flow and page | F06, inbox, 390 px |
| Element | Folder list and message list layout |
| Fix location | Product code (notifications app) |
| Owner of the criterion | "Test each key flow at 200% text size and 400% zoom (320 CSS px)" (WOR-24471) |

**What fails.** The folder list keeps about two thirds of the width. Messages squeeze into a column
about 110 px wide with a sideways scrollbar, and an open message wraps one or two words per line.

**User impact.** Phone users, and anyone zoomed to 400 percent on desktop, can barely read the
inbox; VoiceOver users swipe through dozens of one-word lines.

**Recommendation.** Stack the folder list above the messages (or behind a menu) below a breakpoint.

**Evidence.** [B1-F06-phone-inbox.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/B1-F06-phone-inbox.png), [V4-phone-inbox-message-open.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/V4-phone-inbox-message-open.png), video [`V4`](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/videos/V4-phone-employee-pages-voice.mp4).

### SR-12 Every page has the same document title

| Field | Value |
|---|---|
| WCAG | 2.4.2 Page Titled (A) |
| Severity | Moderate |
| Expected | Each page's title names the page, for example "Pay History · WorkSight" |
| Flow and page | All flows |
| Element | `<title>` |
| Fix location | Product code |
| Code | `apps/worksight/app/views/layouts/_html_headers.html.slim:82` (`title = t('common.worksight2')`); one page already sets its own title: `features/leaveAccommodations/caseDetails/useTabTitle.ts` |
| Owner of the criterion | 2.4.2 is outside this card's list; record it for the audit owner |

**What fails.** Every route is titled "WorkSight". The title is the first thing a screen reader
says on page load and the only label in the tab list.

**Recommendation.** Set "<page> · <client> · WorkSight" per route; `useTabTitle.ts` shows the
pattern.

**Evidence.** DOM check on every page walked.


## 4b. Findings added 2026-12-29: the deeper steps of each flow

Walked with Orca on staging on 2026-12-29: sign-out (F01), one pay voucher (F04, desktop and phone),
opening a client (F11), one employee's page (F08) and the new-hire first step (F10). Videos with
voice are kept in the session scratchpad only, because they show staging names and pay figures.

| ID | Criterion | Severity | Flow and page | What fails | Expected |
|---|---|---|---|---|---|
| SR-13 | 1.3.1 Info and Relationships; 2.4.6 Headings and Labels | Moderate | F04, `/clients/:client_id/pay-history/:year/:voucher`, desktop and phone | The voucher page has no h1; its sections "Earnings", "Taxes Withheld", "Deductions" are h6; its four tables have no caption or name | A level 1 heading naming the voucher (pay date), sections as h2, each table named by its section |
| SR-14 | 1.3.1 Info and Relationships | Moderate | F04, pay history list | Each payslip row is a `tr role="button"`, so its cells lose their column headers: it is read as one run of dates and amounts, "Nov …, … -$… -$… $… View Details, push button" | A link or button in the row named by the pay date ("View voucher for Nov 30, 2019"), with the cells left as table cells under their headers |
| SR-15 | 2.4.3 Focus Order | Moderate | F04, opening a voucher and pressing Back | Opening a voucher leaves focus on the page body (Orca says only "WorkSight document web"); Back returns to the list with focus on the body, not the row | Focus moves to the voucher's heading on open, and back to the row that opened it on Back |
| SR-16 | 2.1.1 Keyboard; 4.1.2 Name, Role, Value | Blocker | F08, `/admin/clients/:client_id/employees` | The Employee List rows are the same mouse-only `tr.clickable-row` as SR-01: Tab goes from the headers to the pagination, so no employee's page can be opened by keyboard | As SR-01. Log both under the one `clickable-row` finding, with the client list and the Employee List as walked instances |
| SR-17 | 1.3.1 Info and Relationships; 2.4.6 Headings and Labels | Minor | F08 employee page; F11 client dashboard | The employee page has no h1 (the employee's name is an h2). The client dashboard's h1 is a greeting ("Good Afternoon, …"); the client's name is not a visible heading, and the title is "WorkSight", so a screen-reader user can't confirm which client opened | An h1 naming the employee, and an h1 or h2 naming the client |
| SR-18 | 2.1.1 Keyboard; 4.1.2 Name, Role, Value | Serious (lowered from Blocker after NVDA: Shift+Tab reaches Log Out) | F01, the account menu (avatar, top right), every page | The avatar button has no `aria-haspopup` or `aria-expanded`; opening the menu is silent; the `role="menu"` has no menu items; Tab leaves the menu after its first line; "Account Settings" and "Merge Accounts" are `li tabindex="-1"`; "Log Out" was reached only by browse-mode arrows, nine presses down | A keyboard user can Tab or arrow to every item, including Log Out; the button announces that it opens a menu |

Passed on 2026-12-29:
- Sign-out lands on the sign-in page and Orca reads "Signed out successfully".
- "Paystub is being created" is announced when Download Paystub is pressed.
- The voucher reflows into cards at 390 px with no sideways scrolling.
- New-hire fields announce their labels and required state ("EMAIL entry … required").

Not testable this way:
- New-hire error messages: a bad email shows no error on blur, so errors appear only on submit, and F10 does not submit.
- Sign-out as the WSE through impersonation: the impersonated account menu has no Log Out. Use the persona on the local stack.

Noise, not a failure: each react-select dropdown on the new-hire form has a hidden `role="log"` live
region (18 on the page), which Orca reads as "log" in browse mode. Note it only if NVDA or JAWS also
read it.

## 4c. Test users for each flow

Use the local seed for the tickets' record, and staging where the local seed can't show the step.

| Flow | Local stack (the tickets' record) | Staging (dry runs, and steps the local seed can't show) |
|---|---|---|
| F01 sign in and sign out | `persona-employee@gnapartners.com` on the classic sign-in page (FusionAuth and the modern login are off in the suite's seed) | Sign-in page signed out with a made-up email for the error; sign-out with your own QA account, because an impersonated account menu has no Log Out |
| F02 employee dashboard, F06 inbox | `persona-employee@gnapartners.com` | Impersonate user 19327 (switch Role to Employee at desktop width) or user 11397 |
| F04 pay history and one voucher | **Not testable yet**: the fake PrismHR has no pay vouchers ("Not yet: Pay vouchers…" in `infra/prismhr-fake/README.md`); record "not run: no vouchers in the fake" in Coverage | **Impersonate user 11397 (employee 14124), client 268, year 2019.** Client 268's only payslips on staging are 9, all dated 2019-11-30; 2021 to 2026 are empty for every 268 employee |
| F07 client dashboard, F08 Employee List and one employee | `persona-client-manager@gnapartners.com` (the seed grants Employee Maintenance and New Hire Entry) | Impersonate user 19327 (Manager role) |
| F10 new hire, first step | **Redirects to the Employee List on the local seed** (the fake PrismHR returns no pay group code, per the suite README) | Impersonate user 19327; fill the first step with made-up values and never press Next |
| F11 client list and opening a client | `playwright-admin@gnapartners.com` | Your QA account (Internal HR); open "Skynets" by mouse, because rows can't be opened by keyboard (SR-01) |

The seed's shared password is printed in persona-seed's `RESULT` line and exported by `run.sh` as
`A11Y_AUDIT_PASSWORD`; it is never written in a file.


## 4d. Findings added from NVDA and TalkBack (SR-19 to SR-25)

Found by JP's laptop session with NVDA on Windows and TalkBack on the Android emulator. Full records,
with what each screen reader said: `qa/WOR-24462-WOR-24464-walk-2026-12-28.md` (NVDA and TalkBack,
first run), `qa/WOR-24464-talkback-local-2026-12-29.md` (TalkBack, local stack) and
`qa/WOR-24462-WOR-24464-staging-2026-12-29.md` (NVDA and TalkBack on staging, JP's call).

| ID | Criterion | Severity | Flow and page | What fails | Code | Expected |
|---|---|---|---|---|---|---|
| SR-19 | 4.1.2 Name, Role, Value | Moderate | F01, `/login`, password step | The show-password eye button has no name: NVDA says "button", TalkBack "Button" | `features/authentication/PasswordForm.tsx:165` (`IconButton`, no `aria-label`) | "Show password, button" / "Hide password", with its state |
| SR-20 | 4.1.3 Status Messages | Serious | F01, `/login` (newer page) | TalkBack says nothing when sign-in fails, though the error is on screen; a test alert on the same page was spoken, so the fault is in our page. NVDA and Orca do read it | Error is a `role="alert"` mounted with its text (`features/authentication/IdpEmailStep.tsx:121-125`); `IdpSignInForm.tsx:935-942` already has a persistent `role="status"` region | The error is spoken once, without moving focus |
| SR-21 | 4.1.3 Status Messages | Serious | F01, `/login` (classic page, the one the local suite uses) | "Invalid email, password…" and "Signed out successfully": the page reloads, focus goes to Email, and the message above it is never spoken | `app/views/shared/_toast.html.slim:10` has no `role` | The message is spoken on arrival |
| SR-22 | 2.4.3 Focus Order; 4.1.2 Name, Role, Value | Serious | F02, employee dashboard | The "Attention" dialog about assigned tasks opens unannounced, has no accessible name, and focus stays on the page behind it (44 controls come before it) | `dashboards/partials/_workflow_assignment_modal.html.slim:1` | Focus moves into the named dialog and returns on close |
| SR-23 | 1.1.1 Non-text Content | Moderate | F02, My Team tile | People are read as initials only ("OC", "AR"); the full name is an `aria-label` on a plain `div`, which TalkBack ignores | `MyTeamTileContent.tsx:84` | Each person is read by full name |
| SR-24 | 4.1.2 Name, Role, Value | Moderate | F01, classic `/login` | The arrow that expands a system message is read as ", link" with no name | `devise/sessions/_notification_messages.html.slim:11`, `:24` | A named control ("Show message") |
| SR-25 | 1.1.1 Non-text Content | Minor | F01, classic `/login` | The G&A logo is read as "Unlabelled, Image, G&A_Logo" | `app/assets/images/logos/gna_login_logo.svg:9` | Alt text, or hidden if decorative |
| SR-W1 | withdrawn | | | TalkBack "Edit box" lead: plain, correctly labelled test fields read the same on this emulator, so it is not ours | | |

SR-21, SR-24 and SR-25 apply only where the classic sign-in page is on (the local suite, not
staging). SR-22 and SR-23 did not come up for staging user 11397, who has no assigned tasks or team.

## 4e. What NVDA and TalkBack did with SR-01 to SR-18

| ID | NVDA (Windows, Chrome) | TalkBack (Android, Chrome) | Now |
|---|---|---|---|
| SR-01 Client rows | Tab never reaches a row; in browse mode the row reads "clickable" and Enter opens the client | not in scope | **Blocker for keyboard users without a screen reader.** NVDA users have a workaround, but nothing says the row is a link |
| SR-02 Favourite star | Reads only "clickable"; no name, no Tab stop | not in scope | Confirmed, Serious |
| SR-03 Breadcrumb home | "dashboard, visited, link" | "dashboard, link" | Confirmed, Moderate |
| SR-04 Pay History headings | "no next heading" | "Pay History" is plain text | Confirmed, Moderate |
| SR-05 New Hire levels | level 1, then level 4 twice | not in scope | Confirmed, Minor |
| SR-06 "Close chat" focus | "Close chat, button" with the chat closed | not reached by swiping | Confirmed on desktop, Moderate |
| SR-07 App switcher names | "T Time & Labor, button" | not checked | Confirmed, Minor |
| SR-08 Favourites sort link | "column 1, ▲, link" | not in scope | Confirmed, Moderate |
| SR-09 Inbox message panel | "Reading pane, region", title as heading, next stop "Message actions"; Escape does not close it | "heading 2, In Reading pane"; Back returns to the list | **Mostly resolved.** The rest is a usability note: the panel sits beside the list and is not a dialog |
| SR-10 Cookie banner | not checked at phone width | covers 37 of the Email field's 56 px at 411 px wide; with the keyboard open the typing line is hidden | Confirmed, Serious. At 411 px part of the field shows, so 2.4.11 is strictly failed only at 390 px |
| SR-11 Inbox on a phone | not checked | folders 249 px, messages 161 px of 411; no message title visible, though TalkBack reads them | Confirmed, Serious |
| SR-12 Page titles | "WorkSight - Google Chrome" everywhere | "Chrome: WorkSight" | Confirmed, Moderate |
| SR-13 Voucher headings | only three, all level 6 | same | Confirmed, Moderate |
| SR-14 Payslip rows | with arrows each cell is a nameless "button"; with Tab the row is one run of figures | on a phone each payslip is a labelled card | Confirmed on desktop, Moderate |
| SR-15 Focus on voucher open and Back | both leave focus on the page body, nothing spoken | reads the whole voucher on open | Confirmed on desktop, Moderate |
| SR-16 Employee List rows | none can take focus; Tab goes from the last header to "Prev" | not in scope | Confirmed, Blocker by keyboard (NVDA browse-mode Enter works, as SR-01) |
| SR-17 No heading naming the person or client | "No next heading at level 1" on the employee page; level 1 is the greeting on the client dashboard | not in scope | Confirmed, Minor |
| SR-18 Account menu | "button" only, opening is silent, no menu items, arrow keys do nothing; Shift+Tab as the first key reached Log Out | its two switches have no names; Log Out easy to reach by swiping | **Lowered to Serious** |
| SR-P1 Sign-in error | read in full | silent | Fails in TalkBack: SR-20 (newer page), SR-21 (classic page) |

## 5. Checked and passed

| ID | What | Result |
|---|---|---|
| SR-P1 | Sign-in error "Invalid email, password, or account is locked" (4.1.3) | **Overturned by TalkBack, now SR-20 and SR-21.** Orca and NVDA read it in full; TalkBack on Android did not. Confirm in JAWS and VoiceOver |
| SR-P2 | One `<main>` on every page (1.3.1, 2.4.1) | Present on every page walked |
| SR-P3 | New hire form field labels (4.1.2) | Every field has a label or `aria-label` |

### Usability notes (not WCAG failures)

- Sign-in: "Next" stays disabled until an email is typed, so Tab skips it and screen-reader users
  don't learn it exists until then.
- Inbox on phone: "Back" sits above the message title; reaching it means swiping backwards.
- Dashboard widgets are many level 2 headings with no grouping; heading navigation works but is long.

## 6. Steps to reproduce

Before you start, on any platform:

1. Use the local stack and its seed, as the tickets require. Sign in as the persona the flow names:
   WSE for F01, F02, F04, F06; HR Admin for F07, F08, F10; Internal HR for F11. Personas are in
   WOR-24454's flow table; until it lands, staging's test client 268 works for a dry run.
2. Close or reject the cookie banner first, except for SR-10.
3. Note the screen reader, browser and OS versions for the findings file.

### See it without a screen reader: desktop (Chrome on Windows)

Use these to look at each finding with your own eyes before the screen-reader pass. Most failures
are about what a screen reader is told, so the "see it" step is often Chrome DevTools rather than
the page itself. Open DevTools with F12, pick the element with the arrow tool (Ctrl+Shift+C), and
open the **Accessibility** tab next to Styles: it shows the element's computed **Name** and
**Role**. Turning on "Enable full-page accessibility tree" there shows the whole tree a screen
reader gets.

| Finding | What to do | What you see if it fails | Screenshot |
|---|---|---|---|
| SR-01 | On `/clients`, click in the page, press Tab repeatedly and watch the focus ring | The ring moves from the column headers straight to the pagination; no row ever gets a ring. Inspect a row: a `tr.clickable-row` with `data-href`, no link inside | [ORCA-001-002-client-rows-and-stars-redacted.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/ORCA-001-002-client-rows-and-stars-redacted.png) |
| SR-02 | Same Tab pass; then inspect a star | Stars never get a focus ring; the Accessibility tab shows no button role and no name | same |
| SR-03 | Inspect the home icon at the start of the breadcrumb | Accessibility tab: role link, **Name** empty | [ORCA-003-breadcrumb-home-manager-dashboard.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/ORCA-003-breadcrumb-home-manager-dashboard.png) |
| SR-04 | On Pay History, run `document.querySelectorAll('h1,h2,h3,h4,h5,h6').length` in the Console | `0`. "Pay History" looks like a title but inspects as a `span` | [ORCA-004-pay-history-no-headings.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/ORCA-004-pay-history-no-headings.png) |
| SR-05 | On New Hire, inspect "Onboarding Details" | It is an `h4` straight under the page's `h1` | [ORCA-005-new-hire-heading-skip.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/ORCA-005-new-hire-heading-skip.png) |
| SR-06 | On `/login`, click in the page, Tab past the Email field and "Open HR Assist", then press Tab once more | The focus ring disappears: nothing on screen looks focused. In the Console, `document.activeElement` shows the "Close chat" button at the top right | [ORCA-006-sign-in-close-chat-focus.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/ORCA-006-sign-in-close-chat-focus.png) |
| SR-07 | Inspect "Time & Labor" in the side menu | Accessibility tab **Name**: "T Time & Labor" | [ORCA-007-app-switcher-names.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/ORCA-007-app-switcher-names.png) |
| SR-08 | On `/clients`, inspect the sort arrow above the star column | **Name**: "▲" only | none (client list video kept out of the repo) |
| SR-09 | Open the inbox, click a message, press Tab, then Escape | Focus jumps to the footer links; Escape leaves the message open | [V2-desktop-inbox-message-open.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/V2-desktop-inbox-message-open.png) |
| SR-10 | DevTools device toolbar (Ctrl+Shift+M), pick a 390 by 844 phone, open `/login` in a new incognito window, click the Email field | The cookie banner covers the field you are typing in | [V3-phone-cookie-banner-covers-email.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/V3-phone-cookie-banner-covers-email.png) |
| SR-11 | Same device toolbar, or zoom Chrome to 400 percent at a 1280 px window, open the inbox | Folders take most of the width; messages sit in a narrow column with a sideways scrollbar | [B1-F06-phone-inbox.png](https://github.com/JPGrefaldo/worksight-planning-docs/blob/main/WOR-24462/evidence-2026-12-21/screenshots/B1-F06-phone-inbox.png) |
| SR-12 | Hover the browser tab on several pages, or open the tab search (Ctrl+Shift+A) | Every tab is called "WorkSight" | none |

### See it without a screen reader: iPhone (Safari)

Only some findings show on an iPhone without VoiceOver, because the rest are about names and
headings that a sighted user doesn't see.

| Finding | What to do | What you see if it fails |
|---|---|---|
| SR-10 | In a private Safari tab, open `/login` and tap the Email field | The cookie banner covers most of the screen, including the field; the keyboard opens under it |
| SR-11 | Sign in as the WSE persona and open Inbox in portrait | Folders keep about two thirds of the width; messages squeeze into a narrow column you must scroll sideways; an open message wraps a word or two per line |
| SR-12 | Open three or four WorkSight pages in tabs, then open the tab overview | Every tab is titled "WorkSight" |
| SR-06 and focus order | Optional: pair a Bluetooth keyboard and turn on Settings, Accessibility, Keyboards, Full Keyboard Access; press Tab on `/login` | The focus ring vanishes after "Open HR Assist", as on desktop |
| Names and headings (SR-03, SR-04, SR-05, SR-07, SR-08) | Not visible on iPhone without VoiceOver. To inspect from a Mac: on the iPhone turn on Settings, Safari, Advanced, Web Inspector; connect it to a Mac; in Mac Safari choose Develop, then the iPhone, then the page; use the Node panel's Accessibility section | Same Name and Role results as Chrome DevTools above |

### Windows: NVDA with Chrome

Setup: install NVDA from nvaccess.org. The NVDA key is Insert (or Caps Lock if you set it). Turn
on the Speech Viewer (NVDA menu, Tools, Speech viewer) so you can copy what NVDA said into the
finding.

Keys used below: **H** next heading, **D** next landmark, **K** next link, **B** next button,
**Tab** next focusable, **NVDA+F7** elements list, **NVDA+Space** browse or focus mode,
**NVDA+T** read the title, **NVDA+Tab** read the focused control.

| Finding | Steps | Fails if |
|---|---|---|
| SR-01 | 1. Open `/clients` as Internal HR. 2. Press Tab through the filters and column headers. 3. Keep pressing Tab. 4. In browse mode, arrow down onto a client row and press Enter. | Tab jumps from the last header to the pagination, and Enter on a row does nothing |
| SR-02 | 1. On `/clients`, arrow to the first cell of a row. 2. Press B to find buttons. | The star is not announced as a button and has no name; B skips it |
| SR-03 | 1. Open any page with a breadcrumb, for example the dashboard. 2. Press D until the breadcrumb, or K to the first breadcrumb link. | NVDA says "dashboard link" or "clients link" instead of "Home" |
| SR-04 | 1. Open Pay History as WSE. 2. Press H. 3. Open NVDA+F7 and choose Headings. | "No next heading"; the headings list is empty |
| SR-05 | 1. Open New Hire as HR Admin. 2. Press 1, then 2, then 4. | 2 finds nothing; 4 finds "Onboarding Details" |
| SR-06 | 1. Open `/login` with the chat closed. 2. Tab past the Email field to "Open HR Assist". 3. Press Tab once more. 4. Press NVDA+Tab. | NVDA says "Close chat, button" and nothing on screen has focus |
| SR-07 | 1. Open the side menu. 2. Tab to "Time & Labor". | NVDA says "T Time & Labor" |
| SR-08 | 1. On `/clients`, press K through the column headers. | The first header link is read as "▲" or "up arrow" with no column name |
| SR-09 | 1. Open the inbox as WSE. 2. Tab to a message and press Enter. 3. Press Tab. 4. Press Escape. | Tab goes to the footer; Escape does not close the message; focus does not return to the list |
| SR-10 | Phone-width finding. On Windows, set Chrome to 400 percent zoom or open DevTools device mode at 390 by 844, load `/login` without accepting cookies, and Tab to the Email field. | The banner covers the field that has focus |
| SR-11 | Phone-width finding. Chrome at 400 percent zoom (1280 px window equals 320 CSS px), open the inbox. | Messages squeeze into a narrow column with a sideways scrollbar |
| SR-12 | On each page, press NVDA+T. | NVDA says "WorkSight" on every page |

### Windows: JAWS with Chrome

Setup: install JAWS from Freedom Scientific; without a licence it runs for 40 minutes, then needs
a restart. The JAWS key is Insert.

Keys used below: **H** next heading, **R** next region, **Tab**, **Insert+F6** headings list,
**Insert+F7** links list, **Insert+F5** form fields list, **Insert+T** read the title,
**Insert+Z** virtual cursor on or off, **Insert+Tab** read the focused control.

| Finding | Steps | Fails if |
|---|---|---|
| SR-01 | As NVDA, then open Insert+F7: the list has no client names | Rows are not links and cannot be opened |
| SR-02 | On `/clients`, press B or open the button list (Insert+Ctrl+B) | No favourite button for any row |
| SR-03 | Insert+F7 on any page with a breadcrumb | The first link is listed by its URL, not "Home" |
| SR-04 | Insert+F6 on Pay History | "No headings" |
| SR-05 | Insert+F6 on New Hire | Levels go 1, 4, 4 |
| SR-06 | Tab past "Open HR Assist" on `/login`, then Insert+Tab | "Close chat button" with nothing visible focused |
| SR-07 | Tab to the app switcher | "T Time & Labor" |
| SR-08 | Insert+F7 on `/clients` | A link named only "▲" |
| SR-09 | As NVDA | Same |
| SR-12 | Insert+T on each page | "WorkSight" every time |

### iPhone: VoiceOver with Safari

Setup: Settings, Accessibility, VoiceOver, on. Set Settings, Accessibility, Accessibility Shortcut
to VoiceOver so a triple-click of the side button turns it on and off. To copy speech for a
finding, turn on Settings, Accessibility, VoiceOver, Caption Panel.

Gestures used below: **swipe right or left** next or previous item; **double-tap** activate;
**rotor** (two-finger twist) to choose Headings, Links, Form Controls, Landmarks, then **swipe
down or up** to move by that item; **two-finger swipe up** read all from the top; **two-finger
scrub** (a Z shape) to go back or dismiss; **three-finger swipe** to scroll.

WOR-24464 covers F01, F02, F04 and F06 on phone. Steps for the other findings are included so they
can be checked on iPhone too, but they are optional for that ticket.

| Finding | Steps | Fails if |
|---|---|---|
| SR-03 | 1. Open the dashboard as WSE. 2. Rotor to Links. 3. Swipe down to the first breadcrumb link. | VoiceOver says "dashboard, link" (or reads the URL) instead of "Home" |
| SR-04 | 1. Open Pay History. 2. Rotor to Headings. 3. Swipe down. | "Headings" is missing from the rotor, or swiping finds none |
| SR-06 | 1. Open `/login`. 2. Swipe right from the Email field past "Open HR Assist". | VoiceOver lands on "Close chat, button" while the chat is closed |
| SR-07 | 1. Open the menu (top left). 2. Swipe to the app switcher. | "T, Time & Labor" |
| SR-09 | 1. Open the inbox. 2. Swipe to a message and double-tap. 3. Swipe right from the title. 4. Two-finger scrub. | Swiping skips message actions; the scrub does not close the message or return to the list |
| SR-10 | 1. Load `/login` without accepting cookies. 2. Swipe to the Email field and double-tap to edit. | The VoiceOver focus outline is drawn under the banner; the field can't be seen |
| SR-11 | 1. Open the inbox in portrait. 2. Two-finger swipe up to read all. | The message list is a narrow column; an open message is read in one or two word chunks; content scrolls sideways |
| SR-12 | 1. Open any page and listen to the first thing read, or tap the tab switcher. | The page is announced as "WorkSight" every time |
| SR-01, SR-02, SR-05, SR-08 | Internal HR and HR Admin desktop flows: not in WOR-24464. If checked, rotor to Links on `/clients` | Client rows are not links; the star and sort icons have no useful names |
| SR-P1 | 1. Enter a made-up email, Next. 2. Type a wrong password, Log In. | Fails (SR-20, SR-21) if VoiceOver does not read "Invalid email, password, or account is locked"; TalkBack did not |

## 7. Next steps

1. Run the NVDA, JAWS and VoiceOver passes with section 6 on the local stack once the audit-suite
   setup lands, and copy confirmed rows into the two findings files with versions.
2. Decide how SR-01 is logged: once against the `clickable-row` pattern (recommended) or per table.
3. Raise SR-01 as a bug now if it should not wait for the remediation epics.
4. Hand SR-07, SR-10, SR-11 and SR-12 to the audit owner or the sibling tickets named above.

## 8. References

- W3C, WCAG-EM 2.0: https://www.w3.org/TR/WCAG-EM-2/ (steps; report contents in 5.1, AT and browser versions in 5.2)
- W3C WAI report template: https://www.w3.org/WAI/test-evaluate/report-template/
- ITI VPAT 2.5Rev (WCAG edition), conformance terms: https://www.itic.org/policy/accessibility/vpat
- Deque impact levels: https://docs.deque.com/auditor/2.29/en/impact_levels
- WebAIM, severity ratings: https://webaim.org/blog/severity-ratings/
- WebAIM screen reader user survey 10 (AT and browser pairings): https://webaim.org/projects/screenreadersurvey10/
- GOV.UK, testing with assistive technologies: https://www.gov.uk/service-manual/technology/testing-with-assistive-technologies
- A full public audit report (Digital Accessibility Centre, for a UK government service): https://flood-map-for-planning.service.gov.uk/files/accessibility-report-2025-03.pdf
- NVDA key commands: https://download.nvaccess.org/documentation/keyCommands.html
- Apple, VoiceOver gestures on iPhone: https://support.apple.com/guide/iphone/use-voiceover-gestures-iph3e2e2281/ios
- Our research notes: `research/wcag-audit-report-practice-2026-12-22.md`; code locations: `prior-art-a11y-2026-12-21.md`; evidence: `evidence-2026-12-21/README.md`
