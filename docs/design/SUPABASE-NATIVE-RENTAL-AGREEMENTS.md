# Supabase-native rental agreement and acceptance — owner direction, November 28, 2026

**Decision:** Supabase is the canonical store for versioned rental terms, order-specific acceptance and associated evidence. Use a first-party clickwrap (key-terms summary, full agreement one tap away, unchecked agreement box; see booking spec L22), not an external signature subscription, for standard rental checkout. Google Workspace eSignature is an optional fallback for separately negotiated documents only if needed; entitlement not verified. Do not build a Google or DocuSeal dependency into standard checkout. Preserve any historical externally signed evidence; no provider account deletion or contract migration by assumption.

## Verified existing infrastructure

Read-only inspection of the production schema after the authorized fee changes:
- Private Storage bucket `rental-agreements` exists; zero objects observed.
- `business_documents` supports storage bucket/path, type, status, searchable text, metadata, signed_at, signature_status, source system and external document ID. Zero rows using rental-agreements observed.
- `business_document_links` supports linked record type/id, document role and status. Zero links with linked_record_type = rental observed. RLS enabled on both document tables; policies and server access still need verification. Do not infer from these counts that historic agreements do not exist elsewhere.
- `booking_holds.contract_version` identifies the unified checkout API contract, not a legal agreement version. `booking_holds.metadata` and `rentals.metadata` are mutable, insufficient as the only evidence of assent. No dedicated public agreement/acceptance table found in the inspected schema.
- Reuse `job_photos.rental_id` and existing private job-media. Attach delivery/pickup evidence separately after acceptance; never rewrite signed text/hash.

## Proposed schema contract (no DDL applied)

Review with Admin OS/booking owners before migration. Names provisional; use existing canonical IDs and avoid a second general document library.

1. `rental_agreement_versions`: immutable published version ID/version label, locale, status (draft/approved/retired), full exact terms, SHA-256 of canonical UTF-8 bytes, materials policy version, approved_by, approved_at, effective_at, created_at. Store v1.2 as draft until counsel and owner approve. Editing a published version creates another version. No production checkout may use a draft.
2. `rental_agreement_acceptances`: append-only acceptance ID; agreement version/hash; canonical quote revision and immutable order snapshot including terms rendered to customer, fee schedule, locale, applicable material rules, signer name/authority and customer/contact reference; securely session-bound hold reference; server-generated accepted_at UTC, exact acceptance statement and action, proportionate request/session evidence, idempotency reference. Store exact order-specific content plus hash. Restrict access, retention and erasure subject to legal hold; no direct anon writes or public reads. No full card numbers or unnecessary sensitive data.
3. Link acceptance to verified rental/payment through an immutable association or separately recorded lifecycle events; do not alter accepted snapshot. Material edits require new acceptance, not modification of an old one. Keep an auditable state/void/supersession trail. Server verifies the matching current acceptance before allowing any payment, including wallets/CSR links, and at finalization. Enforce hold expiration and idempotency.
4. Generate retainable PDF or equivalent document from exact accepted snapshot; use private `rental-agreements` bucket, existing `business_documents` and `business_document_links` to associate it to the rental. Provide authorized download and receipt reference. Do not require PDF render success to erase or mutate the authoritative acceptance; retry generation idempotently. No public URLs, no unsigned agreement masquerading as signed.
5. Internal CSR and manual lanes use attributable customer acceptance or an approved equivalent assisted signing process, not a staff tick box asserting assent. Customer name and signature intent are required; optional typed-name field only if needed for authority/attribution. A drawing of a handwritten signature is unnecessary for standard clickwrap.

## Activation gates

Counsel approves legal language, consumer e-record disclosures where applicable, electronic consent, retention and customer copy procedures. Security review includes table grants, RLS, server/session ownership checks, cross-rental access, private Storage policies, short-lived authorized access, immutable record enforcement, changes to quote/version, direct API bypass, expired holds, duplicate payment, payment failures, historical version retention, accessibility and bilingual parity. Admin must be able to retrieve the accepted agreement and linked photos. Test every channel in safe environment; no production schema or payment change authorized in this documentation pass.

Reference: Georgia UETA O.C.G.A. 10-12-5, -7, -8, -9, -12; E-SIGN 15 USC 7001 (https://www.law.cornell.edu/uscode/text/15/7001); Google Workspace eSignature overview https://support.google.com/docs/answer/12315692. Legal review required; not a compliance certification.

## Fee and rule source of truth

Fees are monetary rate rows in `public.fees`; numerical billing policies are structured `public.business_rules` rows. The quote/acceptance snapshots preserve the actual values accepted, not a re-resolved current fee. On November 28, 2026 the owner explicitly authorized configuration writes. The following were verified after the successful write:
- `fees.unauthorized_relocation`: $25 flat, active; incident-specific only, never an automatic checkout surcharge.
- `fees.weight_overage_disposal`: $99 per_ton unchanged; notes now reference the structured rule.
- `fees.weight_overage_prepay`: $79 per_ton unchanged.
- `business_rules.overweight_charge_increment_tons`: numeric_value 0.5, unit tons, text_value ceil, active. It is a billing increment, not a discount, per-unit rate or payment proration.
- Three configuration_audit_log rows (create fee, create business rule, update existing fee notes) verified. No customer, rental, payment, or agreement records written.

Verification directly from stored values: excess pounds 0,1,1000,1001,2000,2001 => billable tons 0,0.5,0.5,1,1,1.5 => charges $0,$49.50,$49.50,$99,$99,$148.50. No live charge created.

**Important blocker:** Admin OS main at b5446a2b9f27efa5bf6b6ddb8b76dae1862bf958, pages/api/driver/scale-dump.js still computes Math.ceil(overageTons - 1e-9) and reads current included_tons / fee.amount, not the accepted snapshot or structured increment. October 7 whole-ton migration exists in repo, but its whole-ton rule is absent in the inspected live table; prior overweight_charge_prorate_enabled = 0 remains untouched. Do not announce that billing now uses half tons. Admin/booking integration needs a separate review PR: read accepted order version/allowance and rate; calculate exact positive excess and ceil to configured increment (including prepaid allowance); verify partial payments only affect balance; avoid retroactive changes; handle legacy rentals with version-appropriate terms, missing config and idempotent charge generation. Add incident-specific unauthorized relocation fee mapping and review fee consumers so new fee does not become an automatic surcharge. Cancellation percentage/notice anchor, unpaid deadlines and approved additional-day rate still require separate canonical policy configuration and implementation. No fee changes by hardcoded copy.

Rollback of DB config, if specifically authorized, should use the three audited before/after records; revert of this documentation commit alone will not undo production configuration. Do not delete fee/rule once referenced by accepted transactions.

## Owner confirmation — existing configuration governs

See [policy register](RENTAL-POLICY-DECISIONS-2026-11-28.md) for verified existing 30-minute hold setting, CSR 3-day lead and 120-minute minimum grace, resolver discrepancies and $30/day active daily_overage. Preserve existing deadline service rather than create fixed replacement. 24-hour cutoff from scheduled delivery-window start approved; 75% late pre-delivery refund remains. Use current [draft v1.3](RENTAL-AGREEMENT-DRAFT-v1.3.md) for design review. No new production configuration or schema changes.
