# Fix: change counted as money collected and refunded; gateway reversals missing from the ledger

> Two money reads said something the money did not do. Found by the 2026-12-17 accounting audit.
> Branch `205_fix/honest-collected-and-gateway-reversals`. No migration. Frontend pair: frontst
> story 180 (`180_fix/honest-ledger-profit-labels`) brings the mock API in line.

## 1. `/reports/revenue`: counter change inflated `collected` and `refunded`

### What happened

An in-store tender is recorded for the full amount handed over, and the change goes back as an
EXECUTED cash `refund` (`RefundService.createExecutedChangeInTx`). `/reports/revenue` summed every
payment and every executed refund, so the change was counted on both sides:

```
sale 150, paid with a 200 note
            collected   refunded   refund rate
before        200.00      50.00       25 %   (the Cash card's alarm tone)
after         150.00       0.00        0 %
```

Net cash (`collected − refunded`) was always right; the two gross figures and the client's refund
rate were wrong for every shop that takes notes.

### Fix

```
collected(bucket) = Σ over payments received in the bucket of (amount − change handed back from it)
refunded(bucket)  = Σ EXECUTED refunds executed in the bucket, except change
change            = refund.credit_note_id IS NULL AND refund.notes = 'counter change'
```

- The change comes off the **tender's own bucket** (correlated on `refund.payment_id`), so a
  hand-back that straddles a bucket edge can never leave a bucket negative.
- The marker is the one the drawer count already reads (`stories/cash_shift.md`). It now lives once,
  on `Refund.COUNTER_CHANGE_NOTE`, used by the writer and both readers.
- The exclusion is NULL-safe (`notes IS DISTINCT FROM`): most refunds carry no note.
- `collected − refunded` is unchanged for every window, so nothing downstream moves.

## 2. Ledger: a Paymob-side refund or void never reached the journal

### What happened

`PaymobWebhookService.recordReversal` writes a gateway-verified DEBIT `payment_transaction` and, when
legal, reduces the payment. It mints no `refund` row. The poster's only money-out template reads
`refund`, and the receipt template reads CREDITs only, so the reversal posted nothing: 1020 (card
receivable) and 2100 (customer deposits) stayed overstated by the amount the gateway took back.

### Fix

One more template, no write-site edit:

| Source / event | Dated | Legs |
|---|---|---|
| RECEIPT / REVERSED — VERIFIED DEBIT `payment_transaction` that no `refund` row owns | `occurred_at` | DR 2100 · CR cash-by-rail |

A DEBIT a refund executed is linked from `refund.payment_transaction_id` in the same transaction, so
it posts through REFUND / EXECUTED exactly as before and never through this template. Existing
reversals post on the next catch-up; no entry already posted changes.

What the deposits cross-check in `/ledger/health` then says:

| Webhook outcome | Payment | Check |
|---|---|---|
| payment reduced | `unallocated` dropped by the amount | agrees (it was red before) |
| no payment on file, or already allocated ("needs a credit note") | untouched | **disagrees by the amount** until a human resolves it — the app still holds money the gateway took back |

### Known limit

Resolving an already-allocated reversal with a CreditNote-backed refund executes a second DEBIT, so
the rail would be credited twice. Binding that refund to the gateway's DEBIT is a separate slice.

## Tests

- `ReportReadsIT.revenue_counterChangeComesOffCollected_andIsNeverARefund` — the 200-note case, a
  real refund the same day, and a direct refund under another note.
- `ReportReadsIT.revenue_sumsInvoicedCollectedRefunded_…` (existing) pins that a note-less refund
  still counts.
- `GeneralLedgerIT.gatewayReversal_postsAgainstTheRailAndTheDeposit` — posts once, 1020 and 2100
  both 60 after a 40 reversal on 100, health ok.
- `GeneralLedgerIT.gatewayReversalNothingAbsorbed_stillPosts_andTheDepositsCheckSaysSo`.
- `LedgerTemplatesTest` (chart / both-sides / unique-key guards) covers the new template.
- Regression: `CashShiftIT`, `SplitTenderIT`, `CounterReturnIT`, `PaymobWebhookIT` green.
