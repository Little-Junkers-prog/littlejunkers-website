# Little Junkers Website V2 — Change Log

Append a dated entry for every customer-experience/code/content change. Include before/after, rationale, files and routes, tests (with actual results or not run), unresolved dependencies and rollback/review gate. Older evidence remains in git history and dated docs; this log starts November 28, 2026 and does not claim to reconstruct earlier changes.

## 2026-11-28 — CX governance and checkout V1 design (review branch)

Base main: `377e57a7c1d1cd4b71721d050badaaa352c4acf9`. Owner direction from November 28 ZIP review and conversion recommendations; no merge/cutover authorized.

| File | Before → after | Reason |
| --- | --- | --- |
| PROJECT-CHARTER.md | Added §12 | Owner-endorsed trust/conversion direction and guarded design scope. |
| AGENTS.md | Added mandatory CX standard and change-log gate | Prevent future agent regressions. |
| DESIGN.md | Added CX acceptance requirements | Preserve existing brand/template/mobile rules while improving buying decisions. |
| STRATEGY-ARCHIVE.md | Added §30; retained historical decisions | Explicitly document new direction without silently overriding §20.7. |
| docs/TIER-1-PAGE-SPECS.md | Added cross-cutting route gate | Preserve existing SEO/page purpose and add trust acceptance criteria. |
| docs/design/BOOKING-FLOW-DESIGN-SPEC.md | Added cross-reference only | Preserve Rev 2 and separate draft Rev 3. |
| docs/CUSTOMER-EXPERIENCE-STANDARD.md | New | Five principles, route and checkout requirements, evidence, measurement, change control. |
| docs/design/CUSTOMER-CHECKOUT-V1.md | New | Candidate screen/copy contract, edge cases, decisions and release gates. |
| CHANGELOG.md | New | Append-only traceability. |

Validation: source charter, archive, ADRs and existing design inspected; this documentation commit has no transaction/data changes. Prototype and source page revisions tracked in subsequent entries. No local build yet. Rollback: revert this commit on review branch; no changes to main or live systems.


## 2026-11-28 — Core conversion revisions (review branch)

| File | Change / rationale |
| --- | --- |
| app/page.tsx | Outcome-led hero, low-commitment estimate, early authentic reviews link, qualified dates, secondary comparison. |
| app/[slug]/SizePage.tsx | Canonical three-day price on all three size pages, preserve selected size through fee lookup, explain extra charges. |
| components/ZipCheck.tsx | Preserve size and location; discard stale request responses and saved estimates when editing; truthful support promise. |
| app/service-areas/page.tsx | Explain split-city fees; preserve validated product size in server-rendered lookup fallback. |
| components/ZipContext.tsx | Clear saved area and saved query together on change ZIP. |
| app/pricing/page.tsx | Shared PlanLink retains location context rather than resetting it. |
| lib/faqs.ts | Canonical three-day FAQ pricing; no implied calendar/payment capability or automatic extension. |
| components/PriceTable.tsx | Article rate table uses canonical three-day price rather than presenting legacy tier menu. |
| scripts/check-experience.mjs | Regressions for canonical pricing, trust proof, stale responses and size handoff. |
| CHANGELOG.md | Append revision record. |

Validation: source-level changes; CI and browser verification pending; container git clone blocked by DNS. No production rates, reservations, payment, policy, URL or main-branch changes. Revert this commit to undo.


## 2026-11-28 — Remaining conversion surfaces and audit

| File | Change / rationale |
| --- | --- |
| components/PriceCards.tsx | Clarify conditional costs. |
| components/PinkBinExperience.tsx | Set estimate expectations, explain weight vs volume and distinguish excess weight. |
| app/about-us/page.tsx | Genuine reviews link, human help, no claim of active online booking. |
| app/faq/page.tsx | Truthful in-site estimate CTA while payment is not enabled. |
| app/blog/page.tsx | Truthful in-site estimate CTA while payment is not enabled. |
| app/blog/[slug]/page.tsx | Truthful in-site estimate CTA while payment is not enabled. |
| app/what-can-i-put-in-a-dumpster/page.tsx | Retain material and safety rules; remove implication of verified dates. |
| app/compare/page.tsx | Emphasize comparable inclusions and evidence. |
| components/ComparisonTool.tsx | Optional comparison retains customer selections and estimates. |
| app/[slug]/CityPage.tsx | Explain inclusions and estimate status across seven city pages; preserve URLs, local proof, schema. |
| app/plan/page.tsx | Truthful metadata; 31+ days go to existing manual quote lane rather than clamping. |
| app/not-found.tsx | Clear recovery without unsupported popularity claim. |
| docs/phase-2/CX-CONVERSION-AUDIT-2026-11-28.md | Route-by-route audit with findings, disposition, deferred work and verification limitations. |
| CHANGELOG.md | Append revision record. |

Scope: shared templates only; retain seven city URLs, legal text, navigation and transaction contracts. Source-level review; build/CI/browser pending. No production changes. Revert commit to undo.


## 2026-11-28 — Customer checkout V1 interactive design candidate

| File | Change / rationale |
| --- | --- |
| docs/design/checkout-v1/index.html | Interactive, isolated guided/quick size, schedule, details, review/payment simulation and confirmation; responsive sticky summary. |
| docs/design/checkout-v1/model.js | Explicit example prices/ZIPs/dates, fail-closed missing rates and unverified dates; no network. |
| docs/design/checkout-v1/styles.css | Brand-led responsive layout, visible focus, reduced motion, desktop/mobile summaries. |
| docs/design/checkout-v1/README.md | Local review and test instructions; mock data boundary. |
| scripts/check-checkout-v1.mjs | Model edge cases, script parsing, no network/real submission checks. |
| .github/workflows/experience-check.yml | Run new fixture checks alongside existing gates. |
| CHANGELOG.md | Append revision record. |

Verification: Local JavaScript fixture smoke checks and inline script parsing passed; full Node test/CI/browser pending. Owner review required; no live route, backend or payment changes; preserve PR #14. Revert commit to undo.

## 2026-11-28 — Checkout V1.1: mandatory pre-payment agreement

Owner direction: scrollable agreement with explicit digital acceptance before payment. Current approved public terms and Rev 3 unchanged. Research and draft only; no production migration, legal publication or real transaction.

| File | Change / rationale |
| --- | --- |
| PROJECT-CHARTER.md | Mandatory payment gate and agreement copy. |
| AGENTS.md | Read gate spec before checkout edits; no bypass. |
| docs/CUSTOMER-EXPERIENCE-STANDARD.md | Acceptance criteria. |
| docs/design/CUSTOMER-CHECKOUT-V1.md | Revision 1.1 flow and release gates. |
| docs/design/PREPAYMENT-AGREEMENT-GATE.md | Server contract, DocuSeal reconciliation, research, owner/counsel questions and safety gates. |
| docs/design/RENTAL-AGREEMENT-DRAFT-v1.1.md | Full draft using existing November 16 terms and local market/legal research. |
| docs/design/checkout-v1/agreement.js | Identical draft review fixture. |
| docs/design/checkout-v1/index.html | Full scrollable text, explicit acceptance, payment disabled until accepted, edit invalidation, print/save and confirmation guidance. |
| docs/design/checkout-v1/model.js | Local fixture fingerprint and acceptance gates; not production security. |
| docs/design/checkout-v1/styles.css | Focusable scroll panel, print presentation and mobile sizing. |
| docs/design/checkout-v1/README.md | Review instructions. |
| scripts/check-checkout-v1.mjs | Regression for scroll vs assent, changed order, text parity and offline isolation. |
| CHANGELOG.md | Append this record. |

Validation: Code Mode JS fixture smoke checks and inline-script parse passed (unaccepted/read-only denied; accepted matching order allowed; changed signer/size denied). Full Node CI and browser/assistive technology verification pending. No public legal, Stripe, Supabase, DocuSeal, production or main changes; all new terms require owner/counsel approval. Roll back by reverting this commit.

## 2026-11-28 — Checkout V1.2: owner policy decisions and unpaid inventory protection

| File | Change |
| --- | --- |
| docs/design/RENTAL-AGREEMENT-DRAFT-v1.2.md | New draft; preserve v1.1 and public terms. |
| docs/design/RENTAL-POLICY-DECISIONS-2026-11-28.md | Owner decisions, verified read-only fee and photo evidence, hold timing discrepancy, implementation gates and open items. |
| docs/design/PREPAYMENT-AGREEMENT-GATE.md | Current policy cross-reference and expiry gate. |
| docs/design/CUSTOMER-CHECKOUT-V1.md | Revision 1.2 requirements and scope. |
| docs/design/checkout-v1/agreement.js | Matching v1.2 text/version. |
| docs/design/checkout-v1/model.js | Version fallback updated; old acceptance no longer matches. |
| docs/design/checkout-v1/index.html | Prominent policy disclosures ahead of agreement. |
| docs/design/checkout-v1/README.md | Scope and review guidance. |
| scripts/check-checkout-v1.mjs | Version and new clause regression checks. |
| PROJECT-CHARTER.md | Mandatory unpaid reservation protection and current policy register. |
| AGENTS.md | Agent policy guard. |
| docs/CUSTOMER-EXPERIENCE-STANDARD.md | Clear disclosure and expiry requirements. |
| CHANGELOG.md | Append revision record. |

Validation: Draft/fixture parity, versioned acceptance and inline script syntax smoke checks passed. Full CI, browser and operational tests not run. Read-only Supabase query verified rates and rental photo coverage; booking code inspected. No DB, fee, legal publication, Stripe, refund, actual hold, agreement provider, production or main changes. Owner must confirm exact payment deadline, refund time anchor/fee details, counsel and implementation approval. Revert commit to undo.

## 2026-11-28 — Supabase-native agreement decision and authorized fee configuration

| File | Change |
| --- | --- |
| docs/design/SUPABASE-NATIVE-RENTAL-AGREEMENTS.md | Verified storage inventory, proposed immutable agreement/acceptance and document-link contract, fee configuration and live billing blocker. |
| docs/design/RENTAL-POLICY-DECISIONS-2026-11-28.md | Record subsequent authorized production fee/rule writes and supersede stale config status. |
| docs/design/PREPAYMENT-AGREEMENT-GATE.md | Native signature decision supersedes vendor choice. |
| docs/design/CUSTOMER-CHECKOUT-V1.md | Canonical storage and fee integration requirements. |
| PROJECT-CHARTER.md | Owner direction and release gate. |
| AGENTS.md | Prevent hardcoded fees or external provider dependency. |
| CHANGELOG.md | Append revision record. |

Production configuration only, explicitly authorized: inserted active unauthorized_relocation $25 flat, inserted active overweight_charge_increment_tons 0.5 tons with ceil, updated disposal fee notes only. $99 and $79 per-ton rates preserved. Three configuration_audit_log entries written and re-read; boundary calculations using stored values passed. First attempted atomic write failed SQL type matching, no partial changes; corrected transaction succeeded. Existing private rental-agreements bucket and RLS enabled document tables verified; zero rental agreement objects/index rows/links observed. No DDL, customer record, payment, charge, legal publication, production deploy or main merge. Existing live Admin scale-dump whole-ton calculation remains blocker; plan separate integration PR. DB rollback requires explicit authorized configuration reversal; git revert only affects docs.

## 2026-11-28 — Checkout V1.3: reuse existing rules and approve cancellation anchor

Owner confirms existing hold/unpaid reservation rules and daily rates, approves 24-hour cutoff from start of agreed delivery window. Read-only Supabase verification: general hold 30 min; CSR lead 3 days and minimum grace 120 min; daily_overage $30/day all active tiers. Admin deadline service inspected; fixed timeout recommendation withdrawn. Booking/availability resolver mismatch still requires integration verification; no new configuration or fee changes.

Files: new docs/design/RENTAL-AGREEMENT-DRAFT-v1.3.md (prior drafts retained); docs/design/checkout-v1/agreement.js, model.js, index.html (matching version, cutoff and fingerprint); scripts/check-checkout-v1.mjs (new version and cutoff guards); policy register, native agreement spec, prepayment gate, checkout spec, PROJECT-CHARTER.md and AGENTS.md (canonical rules and approved decision); CHANGELOG.md (this entry). Validation: draft/fixture parity, local acceptance gate smoke checks and inline script syntax passed. Full CI, visual, legal and operational testing pending. No production writes, charges, schema changes, deploy or merge. Revert commit to undo docs/prototype only.
