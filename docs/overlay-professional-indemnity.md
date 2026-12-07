# Professional indemnity scheme (test overlay)

Status: a hypothetical scheme, written to test the overlay format in `platform-design.md`, section 6. It is not a real product and its rules are not the point. Section 5 lists where the format broke.

The scheme: professional indemnity written by the MGA for a panel of co-insurers, in layers. Premiums are in tens of thousands and arrive through a broker, who keeps brokerage. Claims attach by the date they are made. A claim is funded by a cash call on each insurer for its share. Payouts are in millions and need two signatures above a threshold. Forms are taken by hand, so every instruction is keyed and signed by a named person.

## 1. Accounts

Declared by the base overlay: the three ledgers (fiduciary, own, memorandum), a control account per external holding, suspense, due to office, due from client money, commission income.

Declared by this overlay:

| Account | Ledger | Kept by | Items | Constraint |
|---|---|---|---|---|
| Premium receivable | Fiduciary | Debtor | Yes | |
| Premium payable | Fiduciary | Insurer | Yes | |
| Brokerage charged | Fiduciary | Insurer | | |
| Remuneration charged | Fiduciary | Insurer | | |
| Tax payable | Fiduciary | Payee, tax code | Yes | |
| Cash call receivable | Fiduciary | Insurer, claim | Yes | |
| Claim funds called | Fiduciary | Claim | | |
| Claim funds received | Fiduciary | Insurer, claim | | Never overdrawn, per insurer and claim |
| Claims payable | Fiduciary | Payee, claim | Yes | |
| Written premium / contra | Memorandum | Insurer, section | | |
| Claim cost to fund | Fiduciary | Claim | | |
| Outstanding reserve / movement | Memorandum | Insurer, claim, section, category | | |
| Paid to date / contra | Memorandum | Policy term, section | | |

Dimensions added: section (the layer), category (indemnity, defence costs, claimant costs), tax code.

## 2. Agreement terms and subjects

| Agreement term | Type |
|---|---|
| Sections, each with insurers and shares | Engine's own |
| Commission rate | Rate |
| Premium due days | Whole number |
| Cash call due days | Whole number |
| Two-signature threshold | Amount, one per asset |
| Limit asset | Asset |

| Subject | Attributes | States |
|---|---|---|
| Policy term (engine's own) | Retroactive date; reporting end; limit and excess per section | In force, expired, cancelled |
| Claim | Date made, loss date | Notified, open, settled, closed |
| Payment | Payee, amount | Instructed, made, returned |

## 3. Event types

| Event | Kind | From | What it does |
|---|---|---|---|
| Policy incepted, policy renewed | Instruction | Policy source | Starts a policy term and sets its attributes. Writes premium per section, with brokerage, taxes and commission. |
| Premium adjusted | Instruction | Policy source | The same movements on a signed difference. |
| Term extended | Instruction | Policy source | Moves the term's end date or its reporting end. |
| Premium received | Fact | Banking | Discharges a premium receivable item. Falls back to suspense. |
| Claim made | Instruction | Claims source | Opens a claim. Attaches it to the term whose start and reporting end contain the date made. Rejected if the loss date is before the retroactive date. |
| Reserve set | Instruction | Claims source | Posts the difference between the new reserve and the old, per section and category. |
| Claim payment approved | Instruction | Claims source | Opens a payable to the payee. Addressed to funding, which is how funding learns a call is needed. |
| Cash call raised | Instruction | Funding | Opens one item per insurer for its share of the call. |
| Cash call received | Fact | Banking | Discharges an insurer's item and marks that insurer's funds as received for the claim. |
| Payment instruction | Instruction | Funding | Commits the payable for payment, out of funds received. Addressed to banking. Rejected if any insurer has not funded its share, or if the section's limit would be exceeded. Two signatures above the threshold. |
| Claim payment made | Fact | Banking | Discharges the payable. |
| Claim closed, claim reopened | Instruction | Claims source | Moves the claim's state. |

Timed rule: when a premium receivable item passes its due date, generate a "premium overdue" event. It posts nothing; funding and the bordereau read it.

## 4. Two event types in full

Illustrative notation, as in the main design.

```yaml
event: policy_incepted
kind: instruction
attachment: starts_policy_term
sets: [retroactive_date, reporting_end, limit, excess]
fields:
  debtor:   party, required
  due_date: date, required
  sections: list of { section, gross: amount, brokerage: amount, limit: amount, excess: amount }
  taxes:    list of { code, payee: party, amount }
movements:
  - for_each: sections
    amount: gross
    ledger: fiduciary
    credit: { account: premium_payable, split: section }
    debit:
      - { part: brokerage, account: brokerage_charged, split: section }
      - { part: remainder, account: premium_receivable, party: debtor, opens_item: { due: due_date } }
  - for_each: sections
    name:   commission
    amount: gross * term.commission_rate
    ledger: fiduciary
    debit:  { account: remuneration_charged, split: section }
    credit: { account: due_to_office }
  - for_each: taxes
    amount: amount
    ledger: fiduciary
    debit:  { account: premium_receivable, party: debtor, opens_item: { due: due_date } }
    credit: { account: tax_payable, party: payee, tags: { tax_code: code } }
```

```yaml
event: payment_instruction
kind: instruction
roles: { from: funding, for: banking }
subject: { claim: open }
commits_item: claims_payable
signatures: { default: 1, raised_to: 2, when: amount > term.two_signature_threshold }
fields:
  section:      section, required
  category:     category, required
  payee:        party, required
  amount:       amount, required
  limit_amount: amount in term.limit_asset, required
checks:
  - paid_to_date(policy_term, section) + limit_amount <= policy_term.limit(section)   # LIMIT_EXCEEDED
movements:
  - amount: amount
    ledger: fiduciary
    debit:  { account: claim_funds_received, split: section }    # constraint rejects an unfunded share
    credit: { account: claim_cost_to_fund }                      # debited when the payment was approved
  - amount: limit_amount
    ledger: memorandum
    debit:  { account: paid_to_date_contra }
    credit: { account: paid_to_date, tags: { section: section } }
```

## 5. What the test found

What held without change:

- Movements. Every rule above is balanced by construction.
- Claims attached by date made, by naming a different date field.
- Several liability. The "never overdrawn" constraint on funds received, kept per insurer and claim, stops a payment until every insurer has funded its share. No special rule was needed.
- Cash calls and part payment, as open items.
- Two signatures above a threshold.
- Facts falling back to suspense.

Where the format broke, and the change made to it:

| # | Problem | Change to the format |
|---|---|---|
| 1 | Brokerage has to come off the broker's debt, and it must be worked out on the whole premium before the split. One debit and one credit per movement could not do both. | One side of a movement may be divided into parts. One part is the remainder, so the sides still balance by construction. |
| 2 | A policy has several layers and several taxes. Fields were single values. | A field may be a list of records. A movement or check may be repeated for each entry. This is bounded by the event's own content; it is not a general loop. |
| 3 | "Split by the section's shares" did not say which section. | A split names its section, from a field. |
| 4 | The retroactive date, the reporting end and each layer's limit belong to the policy, not the agreement. There was nowhere to keep them. | A subject has attributes, declared by the overlay, set by events, and kept per dimension where needed. |
| 5 | An extension moves the term's end. An extended reporting period means claims attach after cover has ended. | An event may change a term's dates. Attachment names the two term dates that bound it. |

What was unclear and is now stated:

| # | Point | Rule |
|---|---|---|
| 6 | A reserve can fall and a premium adjustment can be a return. | A negative amount posts the movement the other way round. |
| 7 | A split side that opens items. | It opens one item per party. |
| 8 | What a constraint or a balance is measured over. | Both name the dimensions they are held over. |

Corrected after the end-to-end walk-through:

| # | Problem | Correction |
|---|---|---|
| 10 | The payment instruction came first and was rejected for lack of funds, and nothing told funding that a cash call was needed. | The claims source approves the payment, which opens the payable and is addressed to funding. Funding raises the call, and only then sends the payment instruction. |
| 11 | Reserves were kept per claim, so an insurer's bordereau would have had to work out its share. | Reserves are split by insurer in the journal. A projection never calculates. |

A consequence of the engine never converting:

| # | Point | Effect |
|---|---|---|
| 9 | A limit is in one asset and a payment may be in another. The engine cannot compare them. | An amount-typed term is given per asset. Where a payment erodes a limit in another asset, the source supplies the equivalent as a second amount, and the overlay posts it to the memorandum ledger. The rate used stays outside the engine. |
