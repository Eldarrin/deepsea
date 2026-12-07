# Device scheme (test overlay)

Status: a hypothetical scheme, written to test the overlay format in `platform-design.md`, section 6. It is the second test, after `overlay-professional-indemnity.md`. Its rules are not the point. Section 5 lists what the test found.

The rules as first written, before the platform was split into engine, satellites and overlays, are kept in `archive/device-rules-revision-5.md`.

The scheme: mobile device cover for a bank's account holders. One policy per account holder, on a monthly term that renews each month from the bank's feed. The bank pays the premium for everyone in one sum each month. The insurer pays the MGA a fee per policy per month and a fee per claim. Claims are small and many: a replacement from the MGA's own stock, or a supplier payment, funded from a float each insurer keeps topped up. The account holder pays an excess. A "gold" tier is a different product code.

Where professional indemnity stressed value, this stresses volume: for a million account holders, a million renewals a month.

## 1. Accounts

Declared by the base overlay: the three ledgers, a control account per external holding, suspense, due to office, due from client money.

Declared by this overlay:

| Account | Ledger | Kept by | Items | Constraint |
|---|---|---|---|---|
| Premium receivable | Fiduciary | Debtor | Yes, one per debtor and bill month | |
| Premium payable | Fiduciary | Insurer | Yes | |
| Tax payable | Fiduciary | Insurer, tax code | Yes | |
| Remuneration charged | Fiduciary | Insurer, kind | Yes | |
| Claims float held | Fiduciary | Insurer | | Never overdrawn, per insurer |
| Claims payable | Fiduciary | Payee | Yes, one per supplier and month | |
| Excess receivable | Fiduciary | Claim | Yes | |
| Fee income, by kind | Own | Agreement | | |
| Stock supplied | Own | Agreement | | |
| Written premium / contra | Memorandum | Insurer | | |
| Outstanding reserve / movement | Memorandum | Claim | | |
| Paid to date / contra | Memorandum | Insurer | | |

## 2. Agreement terms and subjects

| Agreement term | Type |
|---|---|
| One section, with insurers and shares | Engine's own |
| Products accepted | List of codes |
| Premium collection | MGA collects; insurer collects |
| Premium debtor | Party |
| Remuneration items | List of records: kind, trigger, rate or amount, refund rule |
| Stock price list | List of records: item, amount |
| Suspense ageing days | Whole number |

| Subject | Attributes | States |
|---|---|---|
| Policy | Last term end, product | In force, cancelled |
| Policy term (engine's own) | | In force, expired, cancelled |
| Claim | Loss date | Open, closed |
| Payment | Payee, amount | Instructed, made, returned |

## 3. Event types

| Event | Kind | From | What it does |
|---|---|---|---|
| Policy incepted, policy renewed | Instruction | Policy source | Starts a term. Writes premium; adds it to the debtor's bill for the month where the MGA collects. Charges each remuneration item whose trigger matches. |
| Policy cancelled | Instruction | Policy source | Reverses the returned premium, and each remuneration item according to its refund rule. |
| Month in force | Instruction | Policy source | Charges only the remuneration items triggered by a month in force. |
| Bill paid | Fact | Banking | Discharges a debtor's bill. Falls back to suspense. |
| Float received | Fact | Banking | Adds to an insurer's float. |
| Claim opened | Instruction | Claims source | Opens a claim. Attaches it to the term whose start and end contain the loss date. Charges the claim fee. |
| Reserve set | Instruction | Claims source | Posts the difference between the new reserve and the old. |
| Claim fulfilled from stock | Instruction | Claims source | Charges the float and credits the office, at the price supplied. |
| Claim payment instructed | Instruction | Claims source | Charges the float and adds to the supplier's payable for the month. |
| Supplier paid | Fact | Banking | Discharges a supplier's payable. |
| Excess received | Fact | Banking | Discharges the claim's excess item and returns the amount to the float. |
| Claim closed | Instruction | Claims source | Moves the claim's state and releases any reserve. |

Timed rules:

- At each month end, close every bill and supplier payable for the month and set its due date.
- When a suspense item is older than the ageing days, generate a "suspense return due" event for banking to act on.

## 4. Two event types in full

Illustrative notation, as in the main design.

```yaml
event: policy_renewed
kind: instruction
subject: { policy: in_force }
attachment: starts_policy_term
sets: [policy.last_term_end, policy.product]
fields:
  term_start: date, required
  term_end:   date, required
  product:    code, required
  bill_month: month, required
  gross:      amount, required
  taxes:      list of { code, amount }
checks:
  - term_start == policy.last_term_end          # TERM_INVALID
  - product in term.products                    # PRODUCT_NOT_ACCEPTED
movements:
  - when:   term.premium_collection == mga_collects
    amount: gross
    ledger: fiduciary
    debit:  { account: premium_receivable, party: term.premium_debtor, adds_to_item: [term.premium_debtor, bill_month] }
    credit: { account: premium_payable, split: section }
  - amount: gross
    ledger: memorandum
    debit:  { account: written_premium_contra }
    credit: { account: written_premium, split: section }
  - for_each: term.remuneration_items
    when:   item.trigger == renewal and item.kind == fee
    name:   fee
    amount: item.amount
    ledger: fiduciary
    debit:  { account: remuneration_charged, split: section, tags: { kind: item.kind } }
    credit: { account: due_to_office }
```

```yaml
event: claim_fulfilled_from_stock
kind: instruction
subject: { claim: open }
fields:
  item:   code, required
  amount: amount, required
checks:
  - amount == term.stock_price_list(item)        # PRICE_MISMATCH
movements:
  - amount: amount
    ledger: fiduciary
    debit:  { account: claims_float_held, split: section }      # constraint rejects if a float is short
    credit: { account: due_to_office }
  - amount: amount
    ledger: own
    debit:  { account: due_from_client_money }
    credit: { account: stock_supplied }
```

## 5. What the test found

What held without change:

- Monthly terms, each pinned when it starts, and a tier change taking effect at renewal.
- Claims attached by loss date, using the same mechanism professional indemnity used for date made.
- The float, as a "never overdrawn" constraint per insurer.
- Replacement from the MGA's own stock, as two movements through the control pair.
- The MGA collecting or the insurer collecting, as a condition on a movement.
- A renewal checked against the previous term, by keeping the last term end on the policy.

Where the format broke, and the change made to it:

| # | Problem | Change |
|---|---|---|
| 1 | The bank pays one sum for a million policies, and a supplier is paid once for thousands of claims. An open item per policy or per claim cannot be discharged that way. | A movement may add to an item named by a key, such as debtor and month, until the item is closed. |
| 2 | Fees are a list in the agreement, and each event charges the ones whose trigger matches. Repetition only ran over lists on the event. | A movement may be repeated over a list in the agreement's terms as well. |

What was unclear and is now stated:

| # | Point | Rule |
|---|---|---|
| 3 | A split had to name its section, but this agreement has only one. | Where an agreement has one section, a split need not name it. |

What it showed about the engine, not the format:

| # | Point | Effect |
|---|---|---|
| 4 | A million renewals arrive in one feed. One log entry per event would make consensus the bottleneck. | A source may submit a batch. The log stores it as one entry, and each event in it still gets its own outcome. |
| 5 | At a hundred million events a year, building the journal from an empty start is too slow for a new region. | The engine takes snapshots: its state at a log position, with a hash. A region starts from a snapshot, and regions compare hashes to prove they agree. |
| 6 | The risk bordereau names a million insured people every month. | Decided after this test: the log holds references only. The engine's bordereau carries figures and references, and the reporting satellite joins the names for delivery. |
| 7 | This scheme wants its own book, for volume. The MGA's fee income then sits in a different book from its other schemes. | Answered in section 4.8 of the main design: the fee income stays in the book of the scheme that earned it, and the entity's accounts are a projection across its books. |

Scheme questions from the earlier revision that remain open, and now belong to this overlay or to the funding satellite: who funds instalments on an annual policy paid monthly; whether insurers are settled on premium written or collected; who bears uncollectable premium.
