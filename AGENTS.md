# Little Junkers Website — Agent Start Instructions

## Mandatory first step

Before proposing, editing, generating, committing, reviewing, or refactoring any code, content, routes, SEO, analytics, security, pricing presentation, Spanish localization, Randy integration, comparison features, marketplace features, redirects, schema, or deployment configuration in this repository:

1. Read `PROJECT-CHARTER.md` and `STRATEGY-ARCHIVE.md` in full.
2. Treat it as the active strategic baseline unless a newer explicitly approved governing document supersedes a specific decision.
3. Review any newer project scope, architecture decisions, migration matrix, security standard, analytics specification, and changelog referenced there.
4. Do not silently undo an approved decision.
5. If a requested change conflicts with the strategy archive, identify the conflict before implementation and obtain a clear decision on which direction supersedes the existing roadmap.

Existing Odoo pages, prototypes, old branches, and historical code are reference material only unless current approved documentation says otherwise.

The strategic objective is to build Little Junkers as a secure, bilingual, conversion-first Customer Experience Platform — not to recreate the Odoo website.

## Booking lives in the website

See [ADR-CX-004](docs/decisions/ADR-CX-004-in-site-booking.md): every booking CTA stays in the site. Never link customers to the booking app; reuse its server contracts instead of copying them.

## Current approved shopping architecture

See [ADR-CX-002](docs/decisions/ADR-CX-002-shopping-hub-architecture.md): homepage shopping hub plus **retained dedicated SEO/intent pages**. Concept copy is not final. Days Plus 3–30 total days; 31+ human quote. Phase 1 website branch must not create real holds or charges before pricing/Fleet/CSR/checkout integration is separately approved and verified.

## Mandatory customer experience / conversion gate (November 28, 2026)

After the charter/archive, read [docs/CUSTOMER-EXPERIENCE-STANDARD.md](docs/CUSTOMER-EXPERIENCE-STANDARD.md), [DESIGN.md](DESIGN.md), and the relevant page spec. For checkout work also read [docs/design/CUSTOMER-CHECKOUT-V1.md](docs/design/CUSTOMER-CHECKOUT-V1.md) and the existing booking-flow spec; V1 is a review candidate, not a silent override of prior locks or production authorization. Apply the five principles and page-level acceptance criteria. Use verified data, retain direct/contextual booking and optional guidance, and do not invent reviews, rates, slots, policies or conversion lift. No user-facing developer notes beyond a separate preview indicator. Never create a parallel transaction engine. Preserve all existing checks; add focused checks for changed contracts. Every PR must append an entry to CHANGELOG.md with each changed file, before/after and reason, scope/guardrails, checks run/not run, open questions and rollback/approval gate. Do not merge or cut over without explicit owner approval.

## Pre-payment rental agreement gate

Read [docs/design/PREPAYMENT-AGREEMENT-GATE.md](docs/design/PREPAYMENT-AGREEMENT-GATE.md) before editing checkout, Stripe/holds, agreements or assisted payment paths. No payment may be initiated unless the server has attributable acceptance for the exact current agreement and order revision. Scroll completion alone is not consent. Keep full terms retainable, invalidate stale acceptance, preserve existing DocuSeal/consent contracts until explicitly reconciled; draft text is not effective policy.

## Rental policy enforcement

Read [docs/design/RENTAL-POLICY-DECISIONS-2026-11-28.md](docs/design/RENTAL-POLICY-DECISIONS-2026-11-28.md) and current v1.2 draft. Do not use superseded draft v1.1 policy wording, invent payment deadlines or hardcode active charges. Expired unpaid holds/orders cannot block inventory or authorize payment/dispatch; verify canonical payment state and transactional release. Preserve accepted agreement snapshot and existing photo evidence.

## Canonical signatures and fees

Follow [docs/design/SUPABASE-NATIVE-RENTAL-AGREEMENTS.md](docs/design/SUPABASE-NATIVE-RENTAL-AGREEMENTS.md). No external signing dependency for standard rental checkout. Preserve existing signed records, use immutable versioned native acceptance and private agreement files. Fees and business rules live in Supabase; never treat a configured rule as implemented until every relevant billing consumer has been verified. Do not change historical accepted fee schedules or publish draft terms.

## Existing rules, current agreement draft

Use [draft v1.3](docs/design/RENTAL-AGREEMENT-DRAFT-v1.3.md) and latest confirmation in the [policy register](docs/design/RENTAL-POLICY-DECISIONS-2026-11-28.md). The existing Supabase hold and unpaid-reservation rules govern; preserve their canonical resolver and server deadline. Existing daily_overage is verified $30/day; distinguish prepaid Days Plus. 24-hour cutoff from agreed delivery-window start approved. No guessed rates, new timers, retroactive changes or production writes.
