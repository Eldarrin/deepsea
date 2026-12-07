# Device scheme rule set (first overlay)

Status: carried over unchanged from revision 5 of `platform-design.md`, where these rules were written as part of the core. Section numbers are kept from that revision.

These are scheme rules, not engine design. They will be re-expressed as overlay data once the overlay format is defined (see `platform-design.md`, section 6).

Points here that the core design has since superseded:

| In this file | Now |
|---|---|
| A single currency | Every amount is a quantity of a named asset; entries balance per asset. |
| Bank accounts, cash matching and bank reconciliation in the ledger | The banking satellite. The engine keeps one control account per external holding. |
| Float, pay-and-recover and settlement rules in the ledger | The funding satellite, with account constraints declared by the overlay. |
| Settlement equal to a period balance | Open items, discharged item by item. |
| A claim attaches by loss date | The attachment rule is set by the overlay. |
| A term is monthly or annual | A term is any dated interval. |
| IPT amount and rate | A list of taxes and levies. |
| Remuneration goes to the MGA | Any beneficiary party. |
| A source calls and is answered immediately | Outcomes are a stream back to each source. |

## 5. Ledgers and chart of accounts

Every journal line carries a ledger dimension:

- **Fiduciary**: money held for, or owed to, insurers, policyholders and claimants.
- **Own**: the MGA's own income and office bank account.
- **Memorandum**: written premium and claim reserves. These are the insurers' figures, not the MGA's, but the bordereaux report them, so they are posted as balanced statistical entries.

Fiduciary lines also carry a **money status**, set by the agreement's risk-transfer terms: held as the insurer's agent, or held as client money. The status determines which movements are permitted (section 6).

The fiduciary and own ledgers are linked by a control pair: "due to office" (fiduciary) and "due from client money" (own).

| Ledger | Account | Sub-ledger by |
|---|---|---|
| Fiduciary | Client money bank | |
| Fiduciary | Claims bank | |
| Fiduciary | Premium receivable | Debtor (policyholder, scheme partner or finance provider) |
| Fiduciary | Claims recoverable from insurers | Insurer |
| Fiduciary | Remuneration charged to insurers | Insurer; tagged commission, policy fee, claim fee or tax |
| Fiduciary | Unallocated cash (suspense) | Payer, where known |
| Fiduciary | Gross premium payable to insurers | Insurer |
| Fiduciary | IPT payable to insurers | Insurer |
| Fiduciary | Claims float held from insurers | Insurer |
| Fiduciary | Claims payable | Claimant or supplier |
| Fiduciary | Due to office | |
| Own | Office bank | |
| Own | Due from client money | |
| Own | Commission income | Agreement |
| Own | Policy handling fee income | Agreement |
| Own | Claim handling fee income | Agreement |
| Own | Tax on remuneration | Agreement |
| Memorandum | Gross written premium / contra | Insurer |
| Memorandum | Outstanding claim reserve / reserve movement | Insurer |
| Memorandum | Claims paid to date / contra | Insurer |

The net amount owed to an insurer is gross premium payable, plus IPT payable, plus claims float held, less remuneration charged, less claims recoverable.

## 6. Posting rules

Amounts "per insurer" are split by the pinned agreement version's shares. Zero amounts post no lines.

### Premium

| Event | Debit | Credit |
|---|---|---|
| Inception or renewal (section 7) | Premium receivable (gross + IPT) | Gross premium payable per insurer; IPT payable per insurer |
| | Memo: written premium contra | Memo: gross written premium per insurer |
| | Remuneration items triggered by the event: see section 8 | |
| Adjustment, additional premium | As inception, on the delta | As inception, on the delta |
| Adjustment, return premium; cancellation | Inception lines reversed for the returned amount. Commission is clawed back pro rata. Fees follow their refund rule. | |

Premium events carry the IPT amount and the IPT rate. The rate depends on product and sales channel and is resolved upstream; the ledger only records it for the bordereau.

### Cash

| Event | Debit | Credit |
|---|---|---|
| Cash received, matched | Client money bank | Premium receivable |
| Cash received, unmatched | Client money bank | Unallocated cash |
| Cash allocated | Unallocated cash | Premium receivable |
| Suspense returned to payer (aged) | Unallocated cash | Client money bank |
| Remuneration drawn | Fiduciary: due to office. Own: office bank | Fiduciary: client money bank. Own: due from client money |
| Insurer settlement, MGA pays | Gross premium payable; IPT payable | Remuneration charged; claims recoverable (if net); client money bank for the balance |
| Insurer settlement, insurer pays | Client money bank | Remuneration charged; claims recoverable |
| Transfer between client money bank and claims bank | Receiving bank | Paying bank |

Remuneration may be drawn only to the extent it is backed by cleared cash: allocated premium cash for remuneration taken from premium, or insurer settlement for remuneration the insurer pays. Recognising income and being allowed to draw it are separate.

### Claims

| Event | Debit | Credit |
|---|---|---|
| Claim reserve set or changed | Memo: reserve movement per insurer | Memo: outstanding reserve per insurer |
| Claims float received | Claims bank | Claims float held per insurer |
| Claim payment approved, pay-and-recover | Claims recoverable per insurer | Claims payable |
| Claim payment approved, float | Claims float held per insurer | Claims payable |
| | Memo (both models): outstanding reserve per insurer | Memo: claims paid to date per insurer |
| Claim payment made | Claims payable | Claims bank |
| Recovery, salvage or excess received | Claims bank | Claims recoverable per insurer, or claims float held per insurer |

Permitted movements depend on money status:

- Pay-and-recover is available only where the agreement transfers risk for claims money. Otherwise the float model applies.
- Under the float model, a claim payment that exceeds the float held is rejected.
- Transfers between the two bank accounts are permitted only where the agreement allows them.

## 7. Premium models

The premium model is an agreement term. It sets the policy term and how the premium is paid.

| Model | Policy term | Premium written | Receivable | Events |
|---|---|---|---|---|
| Monthly | One month | At the start of each term, for that month | One month at a time | Inception, then a renewal each month |
| Annual, paid monthly (12-month credit agreement) | Twelve months | In full at the start of the term | Full annual amount, collected by instalment | Inception; instalment cash is ordinary cash receipts against the receivable; renewal at twelve months |
| Annual, paid annually | Twelve months | In full at the start of the term | Full annual amount | Inception; renewal at twelve months |

A renewal is the start of a new policy term, whatever its length. A fee triggered by renewal is therefore charged every month on a monthly policy. An agreement that does not want that leaves renewal out of the fee's triggers.

Fees charged per month in force need a monthly trigger even when no premium is written that month. The policy source emits a "month in force" event for each policy each month; it carries no premium.

## 8. MGA remuneration

Each agreement version carries zero or more remuneration items.

| Item | Basis | Triggered by | On return premium or reversal |
|---|---|---|---|
| Commission | % of gross premium excluding IPT; may be 0% | Any event that writes premium | Clawed back pro rata |
| Policy handling fee | Fixed amount per policy | Configurable: inception, renewal, adjustment, cancellation, or month in force | Kept by default |
| Claim handling fee | Fixed amount per claim | Configurable; default claim opened | Kept by default |

Every remuneration item posts the same way. The tax line is present on every item and is zero today.

| Ledger | Debit | Credit |
|---|---|---|
| Fiduciary | Remuneration charged per insurer (amount + tax) | Due to office |
| Own | Due from client money | The matching income account; tax on remuneration |

### Worked example

Gross premium 100.00, IPT 12.00, insurers A and B at 60/40.

| Fiduciary line | Commission 20% | 0% plus 5.00 policy fee |
|---|---|---|
| Dr Premium receivable | 112.00 | 112.00 |
| Cr Gross premium payable, A / B | 60.00 / 40.00 | 60.00 / 40.00 |
| Cr IPT payable, A / B | 7.20 / 4.80 | 7.20 / 4.80 |
| Dr Remuneration charged, A / B | 12.00 / 8.00 | 3.00 / 2.00 |
| Cr Due to office | 20.00 | 5.00 |
| Net owed to A / B excluding IPT | 48.00 / 32.00 | 57.00 / 38.00 |

Own ledger: Dr due from client money, Cr commission income 20.00 in the first case; Cr policy handling fee income 5.00 in the second.

### TPA model

A pure TPA may never handle the premium. The **premium collection** term covers this: MGA collects, or insurer collects. If the insurer collects, premium events post only the memorandum written premium and any remuneration, with no receivable and no premium payable. "Remuneration charged" then runs as a debt owed by the insurer, and the statement shows the insurer paying the MGA.

## 9. The agreement record

An agreement is the scheme or binder held as data. Every posting cites exactly one agreement version, and the posting rules read nothing about the agreement from anywhere else.

Pinning per policy term is decided. The rest of this section is proposed and not yet confirmed.

### Identity and versions

| Field | Definition |
|---|---|
| Agreement ID | Assigned by the platform and never reused. |
| Reference | The binder or scheme reference (the UMR where capacity is Lloyd's). Unique. |
| MGA entity | Whose books. Fixed for the life of the agreement. |
| Currency | Fixed for the life of the agreement. |
| Version number | Sequential within the agreement. |
| Effective from | The policy term start date from which this version applies. |
| Recorded at | When the version entered the platform. |
| Content hash | A hash of the version's terms, quoted on every journal entry that used it. |

- A version carries every term, not a delta, and is immutable.
- A version enters as an event, like any other: it is idempotent, and an invalid version is rejected whole with a reason code. Versions are seeded by hand in step 1 and captured by a form in step 2.
- **Resolution.** A policy term starting on date D pins the most recently recorded version whose effective-from date is on or before D. The same rule covers ordinary and backdated versions.
- **Unit of pinning.** The pin belongs to the policy term, which an inception or a renewal starts. Adjustments, cancellations and claims use the pin of the term they relate to. A claim is placed in a term by its loss date.
- **Backdated versions.** When a newly recorded version changes the answer for a policy term already pinned, the platform re-pins it and generates the reversal and re-post events in the open period.
- **Run-off.** A policy term starting outside the agreement period is rejected. Adjustments, cancellations and claims on terms already pinned continue after the period ends.

### Terms

| Term | Values | Constraint |
|---|---|---|
| Insurers and shares | One or more insurers, each with a share and a settlement reference; one is the lead | Shares are decimal fractions to six places, each above zero, summing to exactly 1. Exactly one lead. |
| Agreement period | First and last policy term start dates accepted | Effective-from is not after the last date. |
| Products | The product codes the agreement accepts | A premium event for any other product is rejected. |
| Premium model | Monthly; annual paid monthly; annual paid annually | One per version. It sets the policy term. |
| Premium collection | MGA collects; insurer collects | |
| Premium debtor | Policyholder; scheme partner; finance provider | Absent when the insurer collects. Finance provider only with annual paid monthly (open item 1). |
| Money status | Insurer's agent or client money, set separately for premium, refunds and claims money | |
| Claims funding | Pay-and-recover; float | Pay-and-recover requires claims money held as insurer's agent. |
| Bank transfers | Permitted or not, between the client money bank and the claims bank | |
| Bank accounts | The client money bank and claims bank ledger accounts the agreement uses | Both must exist. |
| Settlement basis | Net; gross | |
| Premium settlement trigger | As written; as collected | Absent when the insurer collects. Open item 2. |
| Settlement terms | Days after period end by which the statement balance is due | |
| Reporting period | Calendar month; calendar quarter | |
| Bordereaux | Which of risk, premium and claims are produced, and days after period end they are due | |
| Uncollectable premium | Borne by the insurers by share; borne by the MGA | Open item 3. |
| Remuneration items | Zero or more | See below. |

Each remuneration item (section 8) carries:

| Field | Values | Constraint |
|---|---|---|
| Type | Commission; policy handling fee; claim handling fee | |
| Rate or amount | A rate for commission; a fixed amount for a fee | Rate from 0 to 1. Amount not negative. |
| Triggers | The event types that charge it | At most one item per type and trigger. |
| Refund rule | Clawed back pro rata; kept; refunded in full | |
| Tax rate | Zero today | |

### Not in the record

| Item | Where it lives |
|---|---|
| IPT rate | On each premium event, resolved upstream per policy. |
| Underwriting authority, rating, wording and limits | Enrolment (step 3). |
| Claims authority limits | Claims workflow (step 4). |
| Suspense ageing days | A platform setting. Unallocated cash does not belong to an agreement until it is allocated. |

### Example

The first case of the worked example in section 8, as a version:

| Term | Version 1 |
|---|---|
| Insurers and shares | A 0.600000 (lead); B 0.400000 |
| Premium model | Annual paid annually |
| Premium collection | MGA collects |
| Premium debtor | Policyholder |
| Money status | Premium and refunds: insurer's agent. Claims money: client money |
| Claims funding | Float |
| Bank transfers | Not permitted |
| Settlement basis | Net |
| Premium settlement trigger | As written |
| Reporting period | Calendar month |
| Remuneration items | Commission, rate 0.20, on any event that writes premium, clawed back pro rata, tax 0 |

## 10. The event contract

The event contract is the only way anything enters the ledger. This section is proposed and not yet confirmed. It is a logical contract; the transport is decided with the architecture.

### Envelope

Every event carries:

| Field | Set by | Definition |
|---|---|---|
| Source | Source | A registered source system. |
| Source event ID | Source | Unique within the source. Source and source event ID together are the idempotency key. |
| Event type | Source | One of the types below. |
| Contract version | Source | The version of this contract the event was written to. |
| Event date | Source | The date the fact happened. Not in the future. |
| Agreement ID | Source | Required on every type except unmatched cash. |
| Payload | Source | The fields the event type requires. Every amount carries its currency. |
| Payload hash | Platform | A hash of the payload in canonical form. |
| Sequence number | Platform | Assigned on acceptance. The journal is a function of the accepted events in sequence order. |
| Received at | Platform | When the event arrived. |

The source never supplies the agreement version. The platform resolves it from the policy term (section 9).

### Outcomes

Every event gets exactly one of three answers, immediately:

| Outcome | When | Effect |
|---|---|---|
| Accepted | The event passes every check | Posted. The answer carries the sequence number and the journal entry. |
| Replay | Same idempotency key, same payload hash as an accepted event | Nothing is posted. The original answer is returned. |
| Rejected | Any check fails | Nothing is posted. The answer carries one reason code and the field that failed. |

- A rejected event is logged but leaves no state in the ledger and does not use up its source event ID. The source may send the same ID again once the cause is fixed.
- Events are never held to wait for something else. An event that refers to a policy, term, claim or payment the ledger does not yet know is rejected, and the source sends it again later. Delivery order is the source's responsibility.
- Checks run in a fixed order, so the same bad event always gets the same reason code: schema, source, idempotency, references, agreement, amounts, state and limits.

### Instructions and money

Tenet 3 divides the event types in two:

- **Instructions** can be rejected: policy, claim, agreement and payment-out events.
- **Money received** cannot. A receipt that fails matching is still accepted, and the unmatched amount is posted to unallocated cash. A receipt is rejected only if it is malformed or names a bank account the ledger does not hold.

### Event types

Policy and premium. All carry policy reference and term number.

| Type | Required fields | Notes |
|---|---|---|
| Policy incepted | Term start and end, product code, gross premium, IPT amount and rate, debtor reference, risk attributes | Starts term 1 and pins the agreement version. |
| Policy renewed | As inception | Starts the next term and pins again. The term must follow the previous one without gap or overlap. |
| Policy adjusted | Effective date, signed gross premium delta, signed IPT delta, IPT rate, changed risk attributes | |
| Policy cancelled | Effective date, return gross premium, return IPT, reason | The return is supplied, not calculated. It cannot exceed the premium written for the term. |
| Month in force | Month | Carries no premium. Charges only fees triggered by month in force. |

Risk attributes are a product-specific payload. The ledger checks them against the schema registered for the product code, stores them, and reports them on the risk bordereau.

Cash.

| Type | Kind | Required fields | Notes |
|---|---|---|---|
| Cash received | Money | Bank account, bank transaction reference, value date, amount, payer where known, policy reference and term number where known | Matched only on an exact policy and term reference. Allocated up to the amount outstanding; any excess goes to unallocated cash. |
| Cash allocated | Instruction | The original cash event, policy reference and term number, amount | Moves unallocated cash to a receivable. Rejected if it exceeds the unallocated or the outstanding amount. |
| Suspense returned | Platform | The original cash event, amount | Generated by the ageing rule. |
| Remuneration drawn | Instruction | Amount | Rejected if it exceeds remuneration backed by cleared cash. |
| Settlement paid to insurer | Instruction | Insurer, reporting period, amount, bank transaction reference | Rejected unless the amount equals the statement balance for a closed period. |
| Settlement received from insurer | Money | Insurer, reporting period, amount, bank transaction reference | Applied to the statement balance. A shortfall stays due; an excess goes to unallocated cash. |
| Bank transfer | Instruction | Paying account, receiving account, amount | Rejected unless the agreement permits transfers. |

Claims. All carry claim reference.

| Type | Kind | Required fields | Notes |
|---|---|---|---|
| Claim opened | Instruction | Policy reference, loss date | The loss date places the claim in a policy term. Rejected if no term covers it. |
| Claim reserve set | Instruction | Outstanding reserve | The new total, not the movement. The ledger posts the difference. |
| Claims float received | Money | Insurer, amount, bank transaction reference | |
| Claim payment approved | Instruction | Payment reference, payee, amount | Under the float model, rejected if it exceeds the float held. |
| Claim payment made | Instruction | Payment reference, bank transaction reference, value date | The amount is the approved amount. |
| Recovery received | Money | Kind (recovery, salvage or excess), amount, bank transaction reference | |
| Claim closed | Instruction | | Sets the outstanding reserve to zero. |
| Claim reopened | Instruction | Outstanding reserve | No second claim handling fee. |

Agreement and correction.

| Type | Kind | Required fields | Notes |
|---|---|---|---|
| Agreement version recorded | Instruction | Every term in section 9 | |
| Event reversed | Instruction | The original event's source and source event ID, reason | Posts the mirror of the original entry in the open period. An event can be reversed once. Reversing a money event requires the bank transaction reference of the returned payment. |
| Term re-pinned | Platform | Policy reference, term number, new agreement version | Generated when a backdated agreement version changes a term's pin. Posts the reversal and re-post. |

Platform events have the platform as their source and are generated by rule. They go through the same checks and the same journal as any other event.

### Reason codes

| Code | Meaning |
|---|---|
| `SCHEMA_INVALID` | A field is missing or badly formed, or the event type or contract version is unknown. |
| `SOURCE_UNKNOWN` | The source is not registered. |
| `DUPLICATE_CONFLICT` | The idempotency key was accepted before with a different payload. |
| `EVENT_DATE_IN_FUTURE` | The event date is after the day it was received. |
| `REFERENCE_UNKNOWN` | A policy, term, claim, payment or original event is not known to the ledger. |
| `AGREEMENT_UNKNOWN` | The agreement ID is not known. |
| `AGREEMENT_INVALID` | An agreement version breaks a constraint in section 9. |
| `NO_VERSION_IN_FORCE` | The term starts outside the agreement period, or before any version is effective. |
| `PRODUCT_NOT_ACCEPTED` | The agreement does not accept the product code. |
| `TERM_INVALID` | The term length does not match the premium model, or the term does not follow the previous one. |
| `LOSS_DATE_NOT_COVERED` | No policy term covers the loss date. |
| `CURRENCY_MISMATCH` | An amount is not in the agreement's currency. |
| `AMOUNT_INVALID` | An amount has the wrong sign or too many decimal places, or a return exceeds what was written. |
| `NOT_PERMITTED` | The agreement's terms do not allow the movement. |
| `FLOAT_INSUFFICIENT` | A claim payment exceeds the float held. |
| `DRAW_EXCEEDS_BACKED` | A draw exceeds remuneration backed by cleared cash. |
| `SETTLEMENT_MISMATCH` | A settlement does not equal the statement balance, or the period is not closed. |
| `STATE_INVALID` | The event does not fit the current state: a cancelled term, a closed claim, a payment already made, an event already reversed. |

### What the ledger remembers

To check and pin events the ledger keeps a register built only from accepted events: policies and their terms with pins and premium written, claims with their term and reserve, and payments with their status. It holds nothing a source could not have told it.

## 11. Bordereaux and statement

| Output | Reads |
|---|---|
| Risk bordereau | Policy attributes carried on premium events (policy reference, insured, item, cover dates), joined to the memorandum written-premium lines |
| Premium bordereau | Gross premium, IPT and rate, each remuneration component and net, per insurer, from the period's movement on the fiduciary accounts |
| Claims bordereau | Paid in period, reserve movement, outstanding and recoveries per insurer, from the memorandum, claims recoverable and claims float accounts |
| Statement | Closing balance of each insurer's sub-ledgers |

If any capacity is Lloyd's, the event contract's risk fields follow the Lloyd's Coverholder Reporting Standards from the start.

