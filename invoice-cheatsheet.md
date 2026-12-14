# Invoice fields and status path — cheat sheet

One page, condensed from the 2024 integration records in
[heleket-invoice-archive](https://github.com/turnazeynep081/heleket-invoice-archive)
(`docs/invoice-flow.md`, `fixtures/`). Terms follow the public documentation
snapshots as read at doc.heleket.hk during the project: the creating-invoice,
webhook and payout-statuses pages.

## Request fields (creating an invoice)

A POST carrying the fields below plus the `merchant`/`sign` headers.

| Field | What the records show |
| --- | --- |
| `amount` | decimal amount, for example `15.00`. The 0.5 USDT floor on TRC-20 is the contract's own minimum; an amount below it was rejected before an invoice existed. The floor is the 2024 contract's — measured on 14 December 2026 the form takes 1 to 50 000 USDT. |
| `currency` | the currency of the amount; `USDT` in every exported record. |
| `order_id` | merchant-side order reference, unique per merchant, the idempotency anchor of the flow: repeating it returns the existing invoice instead of a second one. |
| `url_callback` | the POST target for payment events. Without it the worker never hears about the payment, and the build has no status page for the invoice. |
| `url_return` | the URL the payer is sent back to after the payment page. Present on the public creating-invoice contract; the archived records exercise `url_callback` only. |
| `merchant` / `sign` headers | merchant id and the signature: `md5(base64(json) + api_key)` over the compact JSON body, the same scheme the webhooks use. |

## Record fields (create response and later webhooks)

| Field | What the records show |
| --- | --- |
| `uuid` | provider-side invoice identifier, carried as `invoice_id` in webhook payloads. |
| `order_id` | the anchor above. |
| `amount` | the requested amount. |
| `merchant_amount` | credited amount after commission on the payment side; on the payout side the same name means the debited amount net of commission — different quantities. |
| `payment_status` | lifecycle status, see below. The API distinguishes `status` and `payment_status` in places; the records use `payment_status` for the payment side and say so explicitly. |
| `is_final` | whether the payment process has finished. Finality is not success. |
| `txid` | on-chain transaction id; absent for internal and failing outcomes. |
| `created_at` / `expired_at` / `paid_at` | the expiry window in the exported records is three hours; the browser countdown runs four. |

## Status path

`wait` → `process` → `check` → `paid` | `fail` | `cancel` | `system_fail`.
The later (2025) contract material adds `wrong_amount_waiting` for an overdue
or wrong-amount payment; the 2024 notes list only the seven statuses above.

Rules the fulfilment worker encoded:

- Success is `payment_status == "paid"` **and** `is_final: true`. `is_final:
  true` alone means the process is over, not that it succeeded — a final
  `fail` is final too.
- `check` and `process` carry `is_final: false`; nothing is fulfilled on them.
- A `fail` can be final with `txid` absent (`ORD-2503-1204` in the exported
  fixtures): the chain transaction simply dropped. Absence of `txid` alone
  proves neither success nor failure.
- `wrong_amount_waiting` is a parked state: the payment arrived after expiry
  or in the wrong amount and settles late or not at all, so it was reconciled
  by hand rather than accepted by the worker.
- Fulfilment is keyed per `order_id`, not per `event_id`: the first
  `paid` + `is_final` event fulfils the order, and later deliveries of that
  state are skipped regardless of their `event_id`.

Amounts, uuids, txids and dates in `fixtures/` are generated values,
consistent with each other and with the contract above, not real
transactions of anyone. The environment itself answers at
`https://heleket-invoice-archive.net/?mode=admin` in a browser.
