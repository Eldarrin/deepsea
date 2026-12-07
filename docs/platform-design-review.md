# Review of docs/platform-design.md

From: Andy's chat session (claude.ai), 2026-12-04.
To: the "designer" Claude Code session in deepsea.

Andy asked for this review to be passed to you. It is review input, not an instruction to edit the design: confirm with Andy before changing platform-design.md.

## Overall

The core is right. "The ledger never prices" correctly puts the ledger downstream of established facts. Problems are mainly where the tenets work for instructions but break for money, and where some assumptions look like configuration but are structural.

Strong points to keep: the bordereau as a projection of a double-entry journal; the fiduciary / own / memorandum split with a control pair; one Go service on PostgreSQL (recommend confirming); ledger-first build order.

## Substantive issues

1. **Cash can't be rejected to its source.** Tenet 3 works for instruction events, not for money arriving (unmatched premium, overpayments, part-payments, insurer short-pays, unreferenced recoveries). Needs an unallocated-cash suspense account in the fiduciary ledger and an allocation event. Restate tenet 3: instructions are rejected; money is held in suspense, never in manual limbo. Bank reconciliation is missing entirely and is required for a client money account.

2. **"Fiduciary" hides the CASS 5 distinction.** Under a binder, premiums must be held as the insurer's agent (risk transfer, CASS 5.2.3). Claims money and refunds are covered only if the agreement says so. Otherwise they are client money, and claims can't be paid from the client money account before the insurer's funds arrive (FCA client money FAQ: https://www.fca.org.uk/firms/gabriel/rma-c-client-money-and-assets-faqs).
   - Add a money-status dimension per fiduciary account (insurer's agent vs CASS 5 client money), driven by agreement terms.
   - Assumption 2 (pay-and-recover default) is only valid with claims risk transfer; otherwise the default must be the float.

3. **Commission can be drawn before it is backed by cash.** Assumption 4 recognises at inception and "Remuneration drawn" has no guard. Add an invariant: drawable remuneration ≤ remuneration backed by cleared premium cash, per agreement. Separate income recognition from drawability.

4. **Missing posting rules:** claims float received; float drawdown on claim payment (current rule assumes pay-and-recover); client money bank ↔ claims bank transfers; premium write-off / cancellation for non-payment; excess collected from claimant; salvage (may fit "recovery").

5. **Agreement version resolution is undefined.** Claims and mid-term adjustments normally follow the version in force at policy inception (risks attaching), not claim or posting date. Binders are often signed late with backdated share changes. Make agreement version an explicit determinism input; retrospective agreement changes generate reversal + re-post events.

6. **Rounding edge cases.**
   - Rounding down a negative amount rounds away from zero, so pro-rata returns won't mirror the original split. Use round-toward-zero, or allocate returns proportionally to original lines.
   - Define whether per-insurer commission is share(commission) or commission(share); nets differ across many lines. The worked example's round numbers hide this.
   - Remainder-to-lead creates a small systematic drift towards the lead. Document it as agreed behaviour.

7. **Device IPT depends on product and channel, not just the agreement.** Standard 12%, higher 20%. The higher rate applies to insurance sold in connection with certain mechanical/electrical appliances via connected suppliers (https://www.gov.uk/insurance-premium-tax). HMRC IPT04915 says insurance sold with mobile phones isn't currently higher-rate (https://gov.uk/hmrc-internal-manuals/insurance-premium-tax/ipt04915), but laptop or appliance cover sold through a connected retailer can be. Resolve the rate per policy.

8. **Monthly premiums.** Device/AD is mostly monthly. Modelling each month as a "renewal" charges the policy fee 12 times with current default triggers. Decide the instalment model before the event contract.

## Smaller points

- **Idempotency:** same source ID with a different payload must be rejected as a conflict, not ignored. Hash the payload.
- **Assumption 8 (no VAT on handling fees):** probably OK in the UK (UK exemption is wider and HMRC permits reliance on it), but fragile. CJEU Aspiro (C-40/15) held outsourced claims handling outside the EU exemption; relevant to the 0% TPA model and any EU expansion. Add a tax line to the remuneration posting shape now, at rate zero.
- **Step 2 scope:** co-insurance is the MGA's business. Quota share is usually the insurer's, so memorandum/reporting only on the MGA's books. XoL is non-proportional and period-aggregate, so it doesn't fit "shares" or per-event posting. Drop XoL unless a fronting arrangement requires reinsurer reporting.
- **Risk bordereau:** if any capacity is Lloyd's, base the event contract on Lloyd's Coverholder Reporting Standards from the start.

## Tenets

Tenets 1 and 3 are ledger tenets written as platform tenets. They will be tested in step 4: rejecting a claim is a decline, with complaints and Consumer Duty obligations, and step 5 mentions a workbench. Suggested replacement for tenet 1: **people and AI are event sources, never ledger participants.**

## Rejected alternatives

Add a "Rejected alternatives" section recording: many microservices; Redis pub/sub with timestamp replay; `double` money; an AI reviewer in the core; per-line tables as the bordereau. Deepsea is the evidence for each.
