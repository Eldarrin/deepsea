# Insurance platform design

Status: draft, design only. No code has been written against this document.
Last updated: 2026-12-07 (revision 21: take-on walked through; loading and going live added to section 4.8).

This is the working design for the successor to the Deepsea experiment in this repository. Deepsea began as an event-driven geocluster that took a policy feed and a claims feed and produced a bordereau. This design keeps that shape.

Revision 5 mixed the platform with the rules of one scheme. Those rules are kept in `archive/device-rules-revision-5.md`. This document is the platform.

## 1. Tenets

1. **People and AI are event sources, never ledger participants.** Nobody approves, corrects or reviews inside the engine. A person or a model can only submit an event, which is processed like any other.
2. **Deterministic core.** The same events in the same order always produce the same journal, bordereaux and statements, in every region.
3. **Instructions are rejected; facts are recorded.** An instruction that cannot be processed is rejected to its source with a reason code. A fact about the outside world, such as money arriving, cannot be rejected; what cannot be matched is held in suspense and leaves it by a rule.
4. **The engine never prices, converts or pays.** Events carry their amounts. The engine derives only what the agreement defines. Conversion and payment happen outside it.
5. **Nothing is edited.** Corrections are reversals plus new entries. Closed periods never change.

The wording of tenets 3 and 4 is widened in this revision and is not yet confirmed.

## 2. Shape

```
policy source  --+                                   +--> bordereaux, statements
claims source  --+--> signed events --> ENGINE ------+--> outcomes to each source
banking        --+                  log > journal    +--> open items, expected balances
funding        --+                  > open items             (read by banking and funding)
                                         ^
                                overlays: rules as data, carried in the log
```

| Part | What it is |
|---|---|
| **Engine** | The core. A geo-replicated event log, the journal built from it, the open items, the agreements, and the projections, of which the bordereau is the first. It holds no money and connects to nothing outside itself. |
| **Satellite** | A separate system with its own state and its own outside connections. It talks to the engine only by sending events and reading what the engine publishes. Banking and funding are satellites. So are the policy and claims sources. |
| **Overlay** | The rules of a scheme or product, as versioned data carried in the log: event types, posting rules, accounts, agreement terms, checks and layouts. |

A scenario tests the platform by one question: can it be added as an overlay or a satellite without changing the engine?

## 3. Decisions

| Topic | Decision |
|---|---|
| Whose books | The MGA's. |
| Language | Go. |
| Engine | The geocluster's engine is core. |
| Bordereau | Core. It is a projection of the journal. |
| Banking and funding | Satellites. |
| Currencies and assets | Many, including crypto. Handling them is an off-system problem: the engine records quantities of named assets and never converts. |
| Agreement version | Pinned per policy term. Every policy has a term and is renewable at the end of it. |
| Money | Decimal amounts. No floating point. |
| Product scope | The engine is product-neutral. |
| Personal data | The log holds references only. The data a reference points to is held in a satellite. |
| Books | One book per scheme or programme. A scheme cannot span books, so one log's throughput is the ceiling for one scheme. |
| Replication | A consensus library built into the engine, with one Raft group per book. The library is etcd-io/raft; consensus is never written here. The engine supplies the transport and the storage, shared across books. |
| Holdings | A bank account or wallet belongs to one book. Each scheme has its own, and the MGA's office accounts sit in a book of their own. |

Proposed and not yet confirmed:

- Overlays are data carried in the log, not code modules (section 6).

Superseded: a single currency on day one; one service on one PostgreSQL database; bank reconciliation inside the platform.

## 4. The engine

### 4.1 Books and the log

- A **book** is the unit of ordering and of balance. An MGA entity has one or more books. Section 4.8 says what goes in one.
- Each book has one ordered log of submitted events, replicated across regions by consensus. An event can be submitted in any region.
- An event's sequence number is its position in the log. Its timestamp is set by the log, never by a node's clock.
- Everything else in the engine is a pure function of the log. Two regions holding the same log hold the same journal.
- Books are independent, so a high-volume book and a low-volume book do not slow each other.
- The engine takes snapshots: its state at a log position, with a hash. A region can start from a snapshot instead of from an empty log, and regions compare hashes to prove they agree.
- Each book takes from its entity the calendar that its dates and period ends use.
- Time enters the engine only as an event. The end of each day in the book's calendar is an event in the log, and any rule that depends on time passing fires on it.

Consensus makes each write slower than a single database would. That is the accepted cost of the geocluster.

Whatever replicates the log has to provide the following. The choice of technology is open item 1.

| # | Requirement |
|---|---|
| 1 | One total order per book, append only. |
| 2 | An entry has a position only once a majority of the book's regions hold it durably. |
| 3 | A submission is taken in any region. |
| 4 | With one region lost, no positioned entry is lost and the book goes on taking entries. |
| 5 | One place at a time supplies the timestamp and the day-end entries. |
| 6 | Snapshots, and a new region brought up from one. |
| 7 | The set of regions is changed by an entry in the log. |
| 8 | Many independent books on the same machines. |
| 9 | Reading from any region, from any earlier position. |

### 4.2 Event intake

Every event carries:

| Field | Set by | Definition |
|---|---|---|
| Source | Source | A registered satellite or other source. |
| Source event ID | Source | Unique within the source. With the source, it is the idempotency key. |
| Signature | Source | The source signs the event. |
| Book | Source | The book the event is for. |
| Event type and payload | Source | Defined by the overlay. |
| Event date | Source | The date the fact happened. |
| Payload hash | Engine | A hash of the payload in canonical form. |
| Sequence number and timestamp | Engine | From the log. |

Checking happens in two stages:

- **At the edge.** An event that is malformed, or whose signature does not verify, is refused at once and never enters the log. The source corrects it and sends it again.
- **In the log.** Every other event is appended, and then checked in log order against the state at that position. An outcome is therefore a function of the log, and every region gives the same one. A rejection cannot be decided before the event is ordered, because it depends on what came before.

Every event that enters the log gets exactly one outcome:

| Outcome | When | Effect |
|---|---|---|
| Accepted | The event passes every check | Posted. |
| Replay | Same idempotency key and same payload hash as an accepted event | Nothing is posted. The original outcome is returned. |
| Rejected | Any check fails | Nothing is posted. The outcome carries one reason code and the field that failed. |

- Outcomes are a stream back to each source. The engine also tells each source the last event it accepted from it, so a source can catch up exactly.
- The same key with a different payload is rejected as a conflict.
- A rejected event does not use up its source event ID.
- Events are never held to wait for another event. Delivery order is the source's responsibility.
- A source may submit a batch of events. The log stores the batch as one entry. Each event in it is checked in order and gets its own outcome. A batch has a maximum size and is signed once, as a whole.
- Checks run in a fixed order, so the same bad event always gets the same reason code.
- An overlay may require more than one signature on an event type, for example above an amount. The signers are still event sources.
- An event names every person, organisation and document by a reference. A reference is an opaque key issued by a satellite, which holds what it points to. The log carries no names, addresses, contact details or free text.

### 4.3 The journal

- Append-only double entry.
- Every amount is a quantity of a named asset. Each asset is registered with its decimal precision.
- An entry balances within each ledger and within each asset.
- Which ledgers and accounts exist is defined by the overlay.
- Every line carries its dimensions: party, agreement version, policy term, claim where there is one, and any further dimensions the overlay defines.
- An entry has an event date and a posting period (section 4.9).
- A reversal mirrors the lines of the original entry exactly. It is not recalculated under the overlay or agreement version now in force.
- An overlay may declare a constraint on an account, such as "never negative". An instruction that would breach it is rejected.
- The engine never adds or compares amounts of different assets. Where a limit is in one asset and a payment in another, the source supplies the equivalent as a second amount. The rate stays outside the engine.

### 4.4 Open items

This subsection is proposed and not yet confirmed.

An open item is one amount that a party owes the book, or the book owes a party, until it is discharged. The engine tracks each one from the entry that opened it to the entry that closed it.

**What an item carries.**

| Field | Definition |
|---|---|
| Item ID | The book, the sequence number of the entry that opened it, and the line. Never reused. |
| Account and party | The item-bearing account it sits on and the party it is with. |
| Direction | Owed to the book, or owed by it. |
| Asset and amount | One asset. The amount opened, the amount still outstanding, and the amount committed to a payment not yet made. |
| Due date | Set when the item is opened or fixed. |
| Key | Optional. Names an item that many events add to, such as debtor and month. |
| State | Accumulating, open, part discharged, discharged or cancelled. |

**How an item is opened.**

- By a movement on an item-bearing account. A split side opens one item per party.
- A keyed item is accumulating: later movements with the same key add to it, and a negative amount reduces it. An event or a timed rule then fixes it, which sets its due date and stops additions.

**How an item is discharged.** Only by a movement that names it, for no more than is outstanding.

| Way | Kind | What happens |
|---|---|---|
| Payment | Fact, from banking | Names one or more items and the amount for each. One receipt can discharge many items. |
| Set-off | Instruction | Discharges an item owed to the book against an item owed by it, for the same amount. Same party, same asset, same book. This is how a net settlement is made: set off, then pay the remainder. |
| Replacement | Instruction | Discharges an item and opens one or more new ones for the same total. Covers a write-off, a debt passed to another party and a changed due date. |
| Allocation | Instruction | Discharges a suspense item against another item. |

- Part discharge is always allowed. The item stays open for the rest.
- An accepted payment instruction commits the amount it names. A committed amount cannot be instructed or set off again. The payment made discharges it; a failed payment releases it. This is what stops an item being paid twice.
- An instruction that names an unknown item, or more than is outstanding, is rejected.
- A fact that does the same is accepted, and the amount that cannot be applied goes to suspense.
- Suspense is itself an item-bearing account. Money that cannot be placed is an item owed to a payer not yet known.

**Reversal.** Reversing the entry that opened an item cancels what is outstanding. For what was already discharged, it opens an opposite item, because that money is now owed back.

**Assets.** An item is in one asset and is discharged in that asset. Where it is settled in another, banking reports the conversion as a fact and then the payment.

**The rule that keeps items true.** An item-bearing account can be moved only by a movement that opens, adds to or discharges an item. So the outstanding items on an account always add up to its balance (invariant 4).

**What is read from items.**

- A statement is a projection: a party's items at a date, with what opened each one, its due date and what is outstanding, and the items discharged in the period. It also shows the party's balances on accounts that carry no items, such as a float. It has one total per asset.
- Overdue is worked out at each day end from the due date. Timed rules can act on it.
- The engine publishes every item as it is opened, changed and discharged. Banking uses that to match money; funding uses it to decide what to fund.

### 4.5 Agreements

- An agreement is the scheme, binder or slip held as data. Its terms are defined by the overlay.
- A version carries every term, is immutable, and has a content hash.
- A policy term is any dated interval. A term starting on date D pins the most recently recorded version whose effective-from date is on or before D.
- A take-on event may state the version a term pins, where the outgoing system pinned it differently. No other event may. A later backdated version still re-pins it by the rule.
- Adjustments, cancellations and claims use the pin of the term they attach to. The rule that attaches a claim to a term, such as date of loss or date the claim was made, is set by the overlay.
- A backdated version re-pins the terms it affects and generates the reversal and re-post in the open period. The engine works through the affected terms as generated events, in a fixed order, after the version is accepted. Until it has finished, the book carries a qualification.
- An agreement version has one or more sections, each with its own parties and shares.
- Within a section, shares sum to exactly 1. A split is rounded toward zero at the asset's precision and the remainder goes to the lead.

### 4.6 Projections

- A projection is a reproducible reading of the journal.
- The bordereau is a projection for one agreement, counterparty, period and type. Its layout is defined by the overlay.
- Statements and expected balances are projections too.
- A projection selects, groups and adds journal lines. It never calculates a share or a rate. Those are worked out once, in the journal, so a projection cannot disagree with it.
- A projection carries figures and references, and a hash. The names are joined to it outside the engine, for delivery. The hash lets the recipient check that the figures delivered are the engine's.

### 4.7 What the engine does not hold

| Item | Where it lives |
|---|---|
| Money, bank connections, wallets, custody | Banking satellite. |
| Conversion between assets, and rates | Banking satellite. A conversion reaches the engine as a fact with two legs. |
| Matching receipts to open items | Banking satellite. |
| Reconciliation to bank or chain | Banking satellite, against the expected balances the engine publishes. |
| How an obligation is funded | Funding satellite. |
| Pricing, rating, underwriting and claims decisions | Policy and claims sources. |
| Documents | Outside. An event carries a document's reference and hash. |
| Personal data | The satellite that issued the reference. Erasing it there leaves a reference in the log that points to nothing. |

### 4.8 Books in full

One book per scheme, the limit that a scheme cannot span books, and one book per holding are decided. The rest of this subsection is proposed and not yet confirmed.

**What a book is.** A book is declared by the MGA, not derived from anything. One rule decides where its edges go:

> What must be checked together must be booked together.

An overlay cannot read another book, because another log's position is not defined at the moment an event is checked. So anything that one check, one constraint or one open item spans has to sit in one book.

| Belongs to exactly one book, for life | Can appear in many books |
|---|---|
| An agreement, with every version of it | A party, by its reference |
| Its policies, terms, claims and payments | An asset |
| Its open items | A satellite |
| A float, a limit or anything else a constraint guards | |
| An external holding: a bank account or wallet | |

In practice a book is a scheme or programme: the professional indemnity programme is one book, the bank's device scheme another. A book belongs to one MGA entity.

**What a book declares when it is opened.** The opening entry of its log names:

| Item | Rule |
|---|---|
| Entity | The MGA entity it belongs to. |
| Calendar | Taken from the entity, so that all of an entity's books close on the same period ends. |
| Close lag | The number of days after a period end at which the period is cut off (section 4.9). |
| First period | The first period the book keeps. Nothing posts to an earlier period and nothing is reported for one. |
| Regions | The regions that hold its log. An odd number, at least three, so the book survives the loss of one. |
| Governors | The governors, their keys, and the threshold for each class of governance event (section 4.10). |
| Base overlay | Installed as the next entry. |

**Everything a book depends on is in its own log.** Overlays, agreement versions and the registration of each source and its signing key are all events in the book. A book never has to ask anything outside itself in order to check an event. A satellite that serves several books registers with each.

**Moving an amount between books.** Two logs cannot commit together, so a transfer has two legs:

| Leg | Where | Kind | What it posts |
|---|---|---|---|
| Out | Sending book | Instruction, can be rejected | Credits an inter-book account for the receiving book and opens an in-transit item. |
| In | Receiving book | Fact, generated by the engine from the sending book's log | Debits the matching inter-book account. If it cannot be applied, the amount goes to suspense. |

- The in leg carries the sending book and its sequence number as its idempotency key, so it is applied exactly once however often it is delivered.
- Until the in leg is applied, the transfer shows as in transit in the sending book.
- This moves a balance, not money. Money moving between two holdings is two banking facts, one in each book.

**Holdings.** A holding belongs to one book, because its balance can only be confirmed against one control account. A scheme therefore has its own bank accounts or wallets, and the MGA's office accounts sit in a book of their own. A receipt that banking cannot place goes to suspense in the holding's book.

**Money that arrives in the wrong book.** When a receipt in one book is for an item in another, banking reports it where it arrived. That book posts it to the inter-book account, and the engine generates the in leg for the other book, carrying the items it discharges. So the out leg of a transfer can be started by a fact as well as by an instruction.

**The entity's view.** An entity's accounts are a projection across its books at a period end: the books are added together and the inter-book accounts cancel. It needs every book closed for the period. The MGA's own income stays in the book of the scheme that earned it.

**Loading and going live.** A book is opened in a loading state and is taken live by a governance event.

| | While loading | Once live |
|---|---|---|
| Events accepted | Governance events, facts from banking, and the event types an overlay marks as allowed before live | All |
| Timed rules | Do not run | Run at each day end |
| Instructions | Not published to any satellite | Published |

- Going live is refused unless every account the base overlay marks as a take-on clearing account is at zero.
- A book that starts empty goes live at once. The loading state exists for a book that takes on business already in force.
- A book abandoned while loading is closed. It has published no instruction, so nothing outside it has acted on it.

**Taking on business in force.** This is done by a migration source, in a role the base overlay declares, sending the overlay's take-on event types. The engine rules it relies on:

| Point | Rule |
|---|---|
| Dates | Take-on entries are dated at the first day of the first period. Original dates are carried as fields. |
| Agreement versions | Recorded before any term, in order of effective date. Where the outgoing system pinned a term differently from the rule, the take-on event states the version (section 4.5). |
| Balances | Brought forward through a take-on clearing account in each ledger and asset. Each insurer's amount is stated by the source, not split by the engine, so it matches the outgoing system to the penny. |
| Open items | Opened for what is outstanding, with the original due date. |
| Holdings | Banking reports each holding's opening balance as a fact, and then confirms it. |
| Proof | The clearing accounts end at zero, and a control event states the outgoing system's balance for each account. The control event is rejected unless every one agrees with the journal. |
| First bordereau | Take-on lines carry a dimension, so a projection shows them as brought forward and not as the period's movement. |
| Payments in flight | A payment the outgoing system instructed arrives as an unexplained movement and is allocated to its item. No instruction for it exists in the new book, so it cannot be paid twice. |
| Personal data | Loaded into the satellites first. They issue the references the take-on events carry. |

**Closing a book.** A book with no open items and every agreement run off takes a final snapshot and becomes read-only.

**Known limits.**

- An agreement cannot be spread across books, so one log's throughput is the ceiling for one scheme.
- An agreement cannot move to another book.
- A bank account or wallet cannot be shared by two schemes.
- An insurer's float shared by two schemes forces them into one book, or the float is kept as two.

### 4.9 Periods, close and bordereau versions

This subsection is proposed and not yet confirmed.

**Periods.** A book's periods are calendar months in its entity's calendar. An agreement's reporting period is a whole number of them, such as a quarter.

**Which period an entry posts to.** Every entry keeps its event date and is given a posting period:

- the period its event date falls in, if that period is still open;
- otherwise the earliest open period.

So a late event never alters a closed period. It posts into an open one and still shows its original date.

**Close is driven by time, not by a person.** Each book declares a close lag in days.

| Step | When | Effect |
|---|---|---|
| Period end | The day-end event for the last day of the period | The next period opens. For the length of the lag, two periods are open. |
| Cut-off | The day-end event that falls the lag after period end | The period closes. Nothing posts to it again. |

Cut-off always happens. It never waits for anything, so a period cannot be left open because something is missing.

**Qualifications.** What is missing at cut-off is recorded against the period, not hidden and not allowed to block it:

- a holding with no confirmed balance as at period end;
- a holding in discrepancy;
- a transfer between books still in transit;
- a re-pin still being worked through;
- an instruction with no answer;
- anything further an overlay declares.

A qualification can be lifted by a later event, such as a confirmation that arrives late. That changes the qualification and never the figures.

**What close produces.** At cut-off the engine takes a snapshot and produces the period's projections, each with a hash, and publishes them: the bordereaux, the statements and the expected balances. Each carries the period's qualifications.

**Bordereau versions.** A closed period never changes, so a bordereau is never corrected in place. There are two bases:

| Basis | Reads | Changes afterwards |
|---|---|---|
| Reported | Entries by posting period. | Never. Final at cut-off. A later correction appears in a later period's bordereau, showing the original date. |
| Restated | Entries by event date, as known at a named later close. | Never. Each later close gives a new restated view; the earlier ones stay as they were. |

A bordereau is identified by book, agreement, counterparty, type, period, basis, the close it is known as at, and layout version. Two bordereaux with the same identity have the same hash.

- A new layout gives a new layout version of the same figures.
- A backdated agreement version posts its reversal and re-post into an open period. The reported bordereau for the old period stays as issued; a restated one shows the new shares.
- A projection taken before cut-off is provisional. It is labelled with its log position and is not a bordereau.
- Whether an agreement produces a bordereau for a period with no movement is set by the overlay.

**The entity's close.** An entity's accounts for a period can be projected once every one of its books has cut off that period.

### 4.10 Governance and keys

This subsection is proposed and not yet confirmed.

Some events change the book itself, not the business in it. An overlay cannot say who may send them, because they come before the overlay or contain it. The engine governs these directly.

**Governors.** A book has a set of governors. Each is a person, named by reference, with a registered key. A governance event is accepted only if it carries the signatures of enough governors in force at its position in the log. Governors are event sources like anyone else (tenet 1); the engine only counts and checks signatures.

**Governance events and thresholds.** The opening entry sets a threshold, a number of governors, for each class:

| Class | Events |
|---|---|
| Governors | Add or remove a governor; change a threshold. |
| Overlays | Install a base or scheme overlay version. |
| Sources | Register or retire a satellite, a signer or a key; register a holding against a banking satellite. |
| Book | Take the book live; change its regions or its close lag; close it. |

Everything else is business and is governed by the overlay: which role may send each event type and how many signatures it needs. That includes recording an agreement version.

**The opening entry.** It is the root of trust, because nothing comes before it to check it against.

- It names the entity, calendar, close lag, regions, governors and thresholds, and is signed by every governor it names.
- The book's identity is the hash of its opening entry. Anyone reading a book checks that hash against the one they expect.
- Creating a book at all is an act of whoever operates the cluster. It is outside the book.

**Separation.** A key registered as a governor cannot also be registered as a source or signer in the same book. Those who set the rules do not operate under them.

**Keys.**

| Point | Rule |
|---|---|
| What is registered | A reference, a public key, its algorithm, and a role or governor status. The engine never holds a private key. |
| What is signed | The event in canonical form, including the book's identity and the source event ID. A signature cannot be reused in another book. |
| Several signatures | Collected outside the engine. An event arrives complete; the engine never holds one that is part signed. |
| Rotation | A source replaces its own key by an event signed with the old one. |
| Retirement | Governors retire a key by a governance event. From that position, events signed with it are rejected. |
| A key found to be compromised | Events it signed before retirement stay in the journal. They are corrected by reversal, like any other error (tenet 5). |

Whether a key is valid is part of the book's state, so the check that counts is the one made in log order. The check at the edge is a convenience.

**Regions.** A change of regions is a governance event. Once it is accepted, the engine makes the matching change to the book's consensus group.

**Known limit.** If too few governors remain to reach a threshold, the book carries on operating but can no longer be governed. Setting thresholds below the number of governors guards against one lost key. Recovery beyond that is not designed.

## 5. Satellites

A satellite:

- is a registered source that signs its events;
- sends events and reads outcomes and projections, and has no other access to the engine;
- holds its own state and its own outside connections;
- runs in whichever region its outside connection requires;
- can be replaced without changing the engine;
- holds the data behind every reference it issues, in the country that data has to stay in, and is where that data is erased.

| Satellite | Does | Sends the engine |
|---|---|---|
| Banking | Holds the connections to banks, custodians and wallets. Matches receipts to open items. Reconciles its holdings against the engine's expected balances. | Receipts, payments made, returned payments, conversions, reconciliation breaks. |
| Funding | Decides how open items are funded: cash calls, floats, premium credit, settlement runs. | Instructions that create or discharge items. |
| Policy source | Enrolment and policy administration (build step 3). | Policy events. |
| Claims source | Claims workflow (build step 4). | Claim events. |
| Reporting | Joins names to the engine's bordereaux and statements and delivers them. | The fact that each was delivered. |

The engine keeps one control account per external holding. Its balance is what the engine expects the holding to be.

The rest of this section is the satellite contract. It is proposed and not yet confirmed.

### 5.1 Registration and roles

- A satellite registers in each book it serves, by a governance event that gives its role and its signing key (section 4.10).
- A person whose signature an overlay requires is registered in the book in the same way: by reference, with a key and the satellite they act through.
- Roles are declared by the base overlay. Banking, funding, policy source, claims source and reporting are the usual ones, and a scheme may declare others. The engine knows one thing about a role: whether it holds holdings. A book may have several satellites in one role, such as one banking satellite per bank.
- Each external holding belongs to one book and is registered there against one banking satellite. Only that satellite reports facts on it.
- An overlay says, for each event type, which roles may send it and which role, if any, must act on it. An event from a role that may not send it is rejected.

### 5.2 What the engine publishes

Everything published is derived from the log, carries its log position, and is the same in every region. A satellite keeps a cursor and reads on from it.

| Feed | Contents | Read by |
|---|---|---|
| Outcomes | For each event a source submitted: accepted, replay or rejected, with the reason code. | That source only. |
| Items | Each item as it is opened, added to, fixed, discharged or cancelled. | Banking, funding. |
| Instructions | Each accepted event that a role must act on. | The role named. |
| Balances | The control account for each external holding, and any other account an overlay marks as published, such as a float. | Banking, for its holdings. Funding. |
| Projections | Bordereaux and statements, with their hashes. | Reporting. |

### 5.3 Satellites coordinate only through the engine

- No satellite instructs another. Funding does not ask banking to pay; it sends the engine a payment instruction, and banking acts on it only once the engine has accepted and published it.
- So every payment out of a holding traces to a signed, accepted event in the log, or to a timed rule in an overlay that was itself installed by one.
- Resolving a reference is the one direct call between satellites. It is a lookup, and it changes nothing in the engine.

An instruction that needs action outside the engine has three steps:

| Step | Event | Kind | Effect |
|---|---|---|---|
| Instructed | From funding or a source | Instruction | Checked and accepted. Published to the role that must act. |
| Done | From the acting satellite | Fact | Discharges the item or records the result. |
| Failed | From the acting satellite | Fact | Returns things to how they stood before the instruction. |

A timed rule can raise an event when an instruction has had neither answer for too long.

### 5.4 What banking sends

All are facts.

| Event | Carries |
|---|---|
| Receipt | Holding, asset, amount, the bank's reference, value date, and the items it discharges with an amount for each. What is not placed goes to suspense. |
| Payment made | The instruction it answers, the bank's reference, value date. |
| Payment failed or returned | The instruction it answers, the bank's reference. |
| Conversion | The two legs: holding, asset and amount given, and holding, asset and amount received. |
| Charge | Holding, asset, amount. A cost the bank or network took. |
| Opening balance | Holding, asset, amount, the date it is as at. What a holding already held when it was registered. |
| Unexplained movement | Holding, asset, amount, the bank's reference. Money that moved with no instruction and no known payer. It goes to suspense. |
| Holding confirmed | Holding, asset, the date it is as at, the actual balance, and the last bank reference included. |

Reconciliation is banking's work. It reports every movement as one of the facts above, and then confirms the balance. The engine compares the confirmed balance with its control account as at that date, counting entries by their event date, and records the holding as agreed or as in discrepancy. An overlay may refuse payment instructions on a holding that is in discrepancy.

### 5.5 What funding sends

All are instructions, so all can be rejected.

| Event | Does |
|---|---|
| Cash call | Opens an item on each party called. |
| Payment instruction | Names the items to pay, singly or as a run. Published to banking. |
| Set-off | Discharges items against each other (section 4.4). |
| Replacement | Reschedules an item, writes it off or passes it to another party (section 4.4). |
| Transfer or conversion instruction | Asks banking to move money between holdings or assets. Banking answers with the fact. |

Funding decides; the engine checks; banking acts. The rules funding uses to decide are its own.

### 5.6 Guarantees

| From | Guarantee |
|---|---|
| Engine | Published records are in log order, never change, and can be read again from any earlier cursor, in any region. |
| Engine | Every submitted event gets exactly one outcome. |
| Satellite | It keeps its own durable record of what it has sent and can send any of it again. Sending twice is harmless. |
| Banking | It reports every movement on its holdings, whether or not it understands it. |
| Banking | It moves money out only on an instruction published by the engine. |

### 5.7 Outage and replacement

- If a satellite stops, the engine carries on. Facts wait at the bank, and the holding's last confirmation grows old, which is visible.
- A satellite is replaced by registering a new one and retiring the old key, both as events. The new one reads from the old one's cursor.

## 6. Overlays

An overlay defines, for a scheme or product:

- event types and their fields;
- posting rules and the accounts and ledgers they use;
- the agreement's terms and their allowed values;
- checks, limits, account constraints and signature requirements;
- the rule that attaches a claim to a term;
- dimensions on journal lines;
- projection layouts;
- reason codes beyond the engine's own.

An overlay obeys three rules:

1. **Versioned and carried in the log.** Installing an overlay version is an event. Every region therefore switches rules at the same point in the sequence, and every journal entry cites the overlay version that produced it.
2. **Checked on load.** An overlay that could post an unbalanced entry or break an invariant is rejected when it is installed.
3. **No reach into the engine.** An overlay cannot change intake, the journal, open items or the invariants.

Two hypothetical schemes have been written in the format to test it: `overlay-professional-indemnity.md` and `overlay-device-scheme.md`.

The rest of this section is the overlay format. It is proposed and not yet confirmed. It describes what an overlay says, not how it is written down; the notation in the example is illustrative.

### 6.1 Base and scheme overlays

- A book has one **base overlay**. It declares what the book's schemes share: ledgers, assets, shared accounts, the control account for each external holding, and the roles a satellite or signer can be registered in.
- A book has one **scheme overlay** for each kind of agreement. An agreement names its scheme overlay.
- A scheme overlay can use what the base declares and add its own. It cannot redefine it.

### 6.2 What an overlay declares

| Part | What it says |
|---|---|
| Accounts | Name, ledger, the dimensions its sub-ledger is kept by, whether it carries open items, and any constraint (never negative, never positive) with the dimensions the constraint is held over. The base overlay marks which accounts are take-on clearing accounts. |
| Dimensions | Extra tags for journal lines, each with its allowed values. |
| Agreement terms | Each term's name, type and allowed values, whether it is required, and which terms depend on which. |
| Subjects | The things events are about, such as a claim or a payment, each with its states, the event types that move it between them, and its attributes. An attribute is set by an event and may be kept per dimension, such as a limit per section. |
| Event types | See 6.3. |
| Timed rules | A condition tested at each day end, and the event it generates when true. |
| Projection layouts | Columns, grouping and filters over accounts and dimensions. |
| Reason codes | The codes its checks return. |

The engine itself knows one subject, the policy term, because pinning needs it. An overlay may add attributes to it. Every other subject is declared by an overlay.

### 6.3 An event type

| Part | What it says |
|---|---|
| Kind | Instruction or fact (tenet 3). |
| Roles | Which satellite roles may send it, and which role, if any, must act on it (section 5.1). |
| Fields | Name, type and whether required. The types are a closed list: amount, rate, whole number, date, month, code, asset, reference, hash, and a list of records of these. There is no free-text type. An amount field carries its asset. |
| Subject | Which subject the event is about, the state the subject must be in, and the attributes the event sets. |
| Attachment | Whether the event starts a policy term, changes a term's dates, or attaches to an existing term. To attach, it names one of its own dates and the two term dates that must contain it. A take-on event type that starts a term may state the version it pins. |
| Before live | Whether the event type is accepted while the book is loading (section 4.8). |
| Signatures | How many, and the condition that raises the number. |
| Checks | Comparisons between values, each with the reason code returned when it fails. |
| Movements | See 6.4. |
| Fallback | For a fact only: the suspense account that takes the amount when a check fails. A fact is never rejected by an overlay check. |

### 6.4 Movements

A posting rule is a list of movements, not a list of journal lines. A movement is one amount, debited to one account and credited to another in the same ledger. Every movement balances by construction, so the engine does not have to prove that an overlay balances.

| Part of a movement | What it says |
|---|---|
| Amount | An expression (6.5). The asset comes from the field it is built on. |
| Ledger | One ledger. A transfer between ledgers is two movements of the same amount. |
| Debit and credit | For each side: the account, the party, and whether the amount is split across the section's shares. |
| Open item | Whether the movement opens an item (with its due date), adds to an item named by a key, or discharges one, and in which way (section 4.4). |
| Dimensions | The tags to put on the lines. |
| Condition | When the movement applies. |

- **Splits.** A split names its section, from a field; where the agreement has one section it need not. It is done by the engine's own rounding rule (section 4.5), so the parts always sum to the amount. A split side that opens items opens one per party.
- **Divided sides.** One side of a movement may be divided into parts. One part is the remainder, so the sides still balance by construction. This lets an amount be worked out on the whole before it is split.
- **Repetition.** A movement or a check may be repeated for each entry of a list, either a list field of the event or a list term of the agreement. This is bounded by their content; it is not a general loop.
- **Sign.** A negative amount posts the movement the other way round.

### 6.5 Values and expressions

An expression may read only:

- a field of the event;
- a term of the pinned agreement version;
- an attribute of the event's subject or of its policy term;
- the balance of an account over named dimensions; in a check, though not in a movement, the account may be named by a field;
- an amount named earlier in the same event.

It may add, subtract, multiply by a rate, and take a proportion (a × b ÷ c). A condition may compare two values or test that a field is present.

It may not loop, read anything outside the engine, read the time of day, or read another policy or claim. It may not add or compare amounts of different assets. The engine does all rounding.

### 6.6 Checks when an overlay is installed

| Check | Rejected if |
|---|---|
| References | An account, term, field, dimension, subject or state is used but not declared. |
| Types | An expression mixes types or assets, or a rate is applied to something that is not an amount. |
| Fields | A field, attribute or dimension has a type outside the closed list. This is what keeps personal data out of the log. |
| Ledgers | A movement names accounts in two ledgers. |
| Items | A movement touches an item-bearing account without saying which item it opens, adds to or discharges. |
| Splits | A side is split where the agreement has no section to split by. |
| Subjects | A state cannot be reached, or an open item can never be discharged by any event type. |
| Facts | A fact event type has a check but no fallback. |
| Base | A scheme overlay redefines something the base declares. |
| Continuity | An account with a balance, a subject state in use, or an agreement version in force would no longer be valid. |

Account constraints cannot be proven in advance. They are enforced when an event is posted.

### 6.7 Versions

- The overlay version in force at an event's position in the log is the one applied to it.
- Earlier entries keep the version they cite. A replay applies each version from the point it was installed.
- An agreement version is checked against the overlay in force when it is recorded. The continuity check keeps it valid afterwards.

### 6.8 Example

Premium written with commission, for an agreement with two insurers. Illustrative notation only.

```yaml
event: premium_written
kind: instruction
attachment: starts_policy_term
fields:
  gross:    amount, required
  debtor:   party, required
  due_date: date, required
movements:
  - amount: gross
    ledger: fiduciary
    debit:  { account: premium_receivable, party: debtor, opens_item: { due: due_date } }
    credit: { account: premium_payable, split: section_shares }
  - name:   commission
    amount: gross * term.commission_rate
    ledger: fiduciary
    debit:  { account: remuneration_charged, split: section_shares }
    credit: { account: due_to_office }
  - amount: commission
    ledger: own
    debit:  { account: due_from_client_money }
    credit: { account: commission_income }
```

## 7. Invariants

1. Every entry balances within each ledger and each asset.
2. Shares within a section sum to the whole.
3. A projection's totals equal the journal movement it reads.
4. On an account that carries items, a party's outstanding items equal its balance.
5. Replaying an event posts nothing; a conflicting replay is rejected.
6. A closed period never changes.
7. The journal is a function of the log. Every region holding the same log holds the same journal.
8. Every entry cites one agreement version and one overlay version, by hash.
9. An account constraint declared by an overlay is never breached.
10. The engine publishes an expected balance for every external holding.
11. The log names every person, organisation and document only by a reference.
12. Everything a book's journal depends on is in that book's log.
13. Between any two books, once every transfer is delivered, the inter-book accounts are equal and opposite.
14. Every outcome and everything published is a function of the log.
15. A period is always cut off on time. What was missing is recorded as a qualification.
16. Two bordereaux with the same identity have the same hash.
17. Every governance event carries the signatures of enough governors in force at its position.
18. No key is both a governor and a source in the same book.
19. Before a book is live it runs no timed rule and publishes no instruction.

## 8. Build order

| Step | Scope |
|---|---|
| 1a | The engine and a first overlay, to a bordereau and a statement. |
| 1b | The banking and funding satellites. |
| 2 | Co-insurance: the agreement form and its data. Reinsurer reporting comes later. Excess of loss is out of scope. |
| 3 | A simple enrolment, as a policy source. |
| 4 | A simple claims workflow, as a claims source. |
| 5 | Identify where AI belongs. |

## 9. Test scenarios

| Scenario | What it stresses |
|---|---|
| Device cover for a bank's account holders | Volume: one policy per account holder, monthly terms, small claims, replacement in kind. |
| Professional indemnity | Value: premiums in tens of thousands, payouts in millions, forms taken by hand, claims attached by date made, layers, cash calls, long run-off. |
| Taking on an in-force book | A book that does not start empty: policy terms already running, agreement versions with past effective dates, open items and reserves brought forward, event dates before the book's first period, and proof that the opening position ties to the system it came from. Walked through; see section 4.8 and open item 7. |

## 10. Assumptions not yet confirmed

1. Timestamps and sequence come only from the log.
2. A rejected event does not use up its source event ID.
3. Events are never held for a missing predecessor.
4. A split is rounded toward zero and the remainder goes to the lead.
5. Layers are modelled as sections of an agreement version.
6. A book has one base overlay and one scheme overlay per kind of agreement (section 6.1).
7. A posting rule is a list of movements, each balanced by construction (section 6.4).
8. Time enters the engine only as a day-end event (section 4.1).
9. The regulatory points raised in `platform-design-review.md` have not been checked against their sources.

## 11. Open items

1. **Replication.** Built-in consensus with etcd-io/raft is decided. Still open: how many regions, and the two requirements below that its documentation did not confirm. The two established Go libraries were compared from their own documentation on 2026-12-07:

   | | etcd-io/raft | hashicorp/raft |
   |---|---|---|
   | Provides | The consensus algorithm only | Consensus, a network transport, a snapshot store and a state machine interface |
   | We supply | Transport, storage, applying entries | The state machine; a log store from a separate repository |
   | Membership | One change at a time; learners and joint consensus | Add voter, add non-voter, demote, remove |
   | Stated status | "Stable and feature complete"; v3.7.0, June 2026 | v1.8.0, September 2026 |
   | Listed users | etcd, CockroachDB, TiKV, Dgraph | Consul |
   | Licence | Apache 2.0 | MPL 2.0 |

   Not confirmed from either library's documentation: bringing up a new region from a snapshot (requirement 6), and how well each runs many groups in one process (requirement 8). Requirements 5 and 9 are ours to build with either.
2. **Books.** Proposed in section 4.8. Not designed: a scheme too large for one log, and moving an agreement from one book to another.
3. **Personal data.** Decided: references only. Two points remain. A reference with dates and amounts beside it may still count as personal data while a satellite can resolve it; this has not been checked with counsel. And a satellite cannot erase a person who still has an open item; that rule belongs to the satellite.
4. **Overlay format.** Tested on paper against two schemes. Professional indemnity changed it in five places and the device scheme in two. The notation overlays are written in is not decided.
5. **Signatures.** Registration, rotation and retirement of keys are proposed in section 4.10. Still open: the signature algorithm, and how people and satellites hold their private keys, which is outside the engine.
6. **Earlier scheme questions.** The five open items of revision 5 (instalment funder, settlement on written or collected premium, uncollectable premium, suspense ageing, excess) now belong to the device overlay and the funding satellite.
7. **Taking on an in-force book.** Walked through the design; the result is in section 4.8 (loading and going live). A take-on needed five additions: a loading state before a book goes live, a declared first period, a stated pin on take-on events, an opening balance fact for a holding, and a check that can name its account by a field. Everything else was expressible as an overlay's take-on event types. Not designed: taking a portfolio into a book that is already live, and how a parallel run against the outgoing system is operated.
8. **Who governs a book.** Proposed in section 4.10. Not designed: what happens when too few governors remain to reach a threshold.
9. **Roles.** Settled as a proposal: roles are declared by the base overlay (sections 5.1 and 6.2). A sanctions screening satellite, for example, is a declared role that reports a fact; the fact moves a subject's state, and a payment instruction requires that state. No new mechanism is needed.
10. **Trying an overlay before it is installed.** This is tooling outside the book, not a question about the design. Moved to section 12.
11. **Export.** No export format is stated for a book: its log, its overlays and its snapshots, in a form another system could read without the engine. The log holds typed fields and overlays are data, so this follows once the overlay notation is fixed (item 4).
12. **Service levels.** No numbers are set: events per second for one book, time from submission to outcome, or time for a region to recover from a snapshot. One log's throughput is the stated ceiling for a scheme (section 4.8), but the ceiling has no figure. The scenarios give a target: the device scheme's million renewals in an hour is about 300 events a second. Capacity can only be measured, by the same prototype that must confirm the two requirements under item 1.

## 12. Next design work

The engine is now designed in outline, on paper. What remains:

1. Confirm or change the proposals: the overlay format (section 6), books beyond the decided rule (4.8), open items (4.4), the satellite contract (5), period close (4.9) and governance (4.10).
2. Build a small prototype on etcd-io/raft to confirm the two unverified requirements and measure capacity (open items 1 and 12).
3. Fix the overlay notation (open item 4), and then the export format (open item 11).
4. Overlay trial tooling. The install checks (section 6.6) prove an overlay is well formed, not that it posts what was intended. Because the journal is a function of the log, a candidate overlay version can be applied to a copy of a book's log from a snapshot and its projections compared with the live ones, outside the book. The same comparison serves a parallel run against the outgoing system during a take-on.

A professional indemnity claim and a device month have been walked end to end through the design. Revision 15 carries the corrections that walk produced.

## 13. Rejected alternatives

| Alternative | Why rejected |
|---|---|
| Many microservices sharing the ledger | The journal needs one order. Satellites are separate, but only the engine writes the journal. |
| Redis pub/sub with timestamp replay | Delivery is not durable and replay by timestamp is not exact. Replaced by a replicated log and a per-source cursor. |
| `double` for money | Rounding errors. Replaced by decimal. |
| An AI or human reviewer inside the core | Contradicts tenet 1. |
| A table of bordereau lines as the system of record | The bordereau cannot be proven to tie to anything. Replaced by a projection of a double-entry journal. |
| One service on one database | Cannot be the geocluster. |
| Bank reconciliation and conversion inside the engine | Ties the engine to particular banks, currencies and rails. Moved to the banking satellite. |
| Overlays as code modules | Every region would need the same release at the same point in the log. |
| A distributed SQL database under the log | The core would depend on a product, its licence and its cost. |
| A replicated log service | Stretching one across regions is its hard case, and snapshots and many small logs are not its shape. |
