---
name: uplate-s-izvoda
description: "Pair the payments from the bank statements that Kigo.Cloud did not connect by itself, each after your yes"
---

1. Call `get_bank_statement_state`. If it answers that the module Potrazivanja i obveze is not switched on, say that
   the administrator switches it on by opening Klijenti > Potrazivanja i obveze once in Kigo.Cloud, and stop. Say
   when the last statement came and from where; if it is not fresh or the access to a bank ends soon, say so.
2. Call `list_bank_payments` (with `search` set to what the user gave after the command, if anything). Show the payments of `confirm` first: date,
   payer, amount, the invoice Kigo suggests with what matched, and `why_not_connected`. Then the payments of
   `unknown` (no invoice found): date, payer, amount, reference and description.
3. For the payments the user agrees with and whose suggestion has `can_confirm_here` true, call
   `connect_bank_payment` with `id_transaction` and the `id_pos` and `year` of the suggested invoice, or with
   `all_suggested` true when the suggestion is several invoices together. Never call it without a clear yes; one
   yes may cover the listed payments. A payment by an offer whose invoice is not issued yet is confirmed on the
   screen Uplate in Kigo.Cloud.
4. For the payments of `unknown`, and where the suggestion looks wrong, find the invoice yourself:
   - `cod_payout` true is a payout of cash on delivery by the courier for many parcels: leave it out, its
     specification is loaded in Kigo.Cloud on Danas or Uplate.
   - A number in the reference or description: `list_receivable_invoices` with `search` (925/P1/1 or 925/P1) and
     `state` all; it may also be an offer or an advance invoice (`list_documents`, `document_type` 2 or 30,
     `pos_number`). Compare the customer and the amount.
   - The payer: `search` with the name, words in any order. The payer is often not the buyer (family, the owner,
     a leasing company).
   - The amount: `list_receivable_invoices` with `amount`. The amount alone proves nothing when several invoices
     have it.
   - A larger sum: the invoices named in the description, or open invoices of the customer whose sum is exactly the
     payment.
   Show the pairs in one table with the reason and how sure it is (certain, likely, not found). After a yes call
   `match_bank_payment` with `id_transaction`, `id_pos` and `year`, once per invoice with its `amount` when one
   payment pays several. What remains can stay as a prepayment (`keep_payment_as_prepayment`). A payment that is
   not from a customer (a loan, a refund, a transfer between own accounts) is set aside with
   `set_bank_payment_aside` after a yes. An offer without an invoice: after a yes
   issue the invoice from it (`create_invoice_from_offer`) and connect the payment to the new invoice; without the
   right to issue invoices this is done in the window of the payment on Uplate in Kigo.Cloud.
5. Never mark an invoice paid for a payment from a statement (`set_document_pay_status`): the payment is connected,
   so Kigo.Cloud knows which payment paid it. At the end list what was connected and what is left.
