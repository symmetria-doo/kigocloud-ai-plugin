---
name: kigo-cloud
description: How the tools of the Kigo.Cloud connector fit together, for questions about a Kigo.Cloud account (Croatian invoicing, retail, stock, vehicle service and online booking program) - items and stock, customers and suppliers, invoices, offers and payments, sales reports, e-invoices, receivables and payables, bookings, the event calendar, service jobs and complaints. Use when the user asks about their Kigo.Cloud data or wants an offer, invoice, customer, item, booking or calendar event made, or an invoice cancelled, in Kigo.Cloud.
---

# Kigo.Cloud

Kigo.Cloud is an invoicing, retail and service program used in Croatia. The connector reads and, with a key that
may write, changes the data of one business unit (poslovnica) of one company. Amounts are in EUR. OIB is the
Croatian tax number (11 digits). Users often write in Croatian; the words they use are listed at the end.

## What the connector does and does not do

- It reads almost everything the account has: items, customers and suppliers, invoices and offers with payments,
  sales, stock and warehouse documents, gift vouchers, advances, e-invoices, recurring invoices, receivables and
  payables, bookings, the event calendar, vehicle service jobs, complaints, company data and working hours.
- With a key that may write it makes and changes offers, sends documents to e-mail, changes payment statuses, makes
  customers, items, item groups, bookings and calendar events, and approves,
  rejects or marks paid received e-invoices.
- With a key that may issue invoices it also issues an invoice and cancels it in full or in part. These are
  fiscal documents: they are fiscalized at once and can not be changed afterwards.
- With a key that may send e-invoices it also sends an issued invoice to the buyer as an e-invoice, on its own or
  right after the invoice is issued. That is fiscal too and uses one e-invoice of the package.
- With a key that may send reminders it also sends the payment reminder of Potraživanja i obveze to customers by
  e-mail (`send_payment_reminder`). It goes out at once: show the customers, invoices and amounts first and call
  only after a clear yes.
- With a key that may confirm payments it also connects a payment from a bank statement to the invoice Kigo
  suggests (`connect_bank_payment`), as the button Potvrdi on Uplate. Show the payment, the invoice and the amount
  first and call only after a clear yes. An invoice is never marked paid for a payment from a statement.
- With a key that has the work permissions of Potraživanja i obveze it also does what the screens of the module do:
  `record_invoice_payment` (a payment by hand), `use_customer_credit` and `return_credit_note`, `mark_invoices_done`,
  `match_bank_payment` (a payment from a statement with any invoice) and `unlink_bank_payment`,
  `keep_payment_as_prepayment`, `set_bank_payment_aside`, `mark_bank_lines_done`, `import_bank_statement` and
  `fetch_bank_statements`, `send_customer_statement` (the card, and the IOS from Standard), and from the Standard
  package the statement rules (`list_bank_rules`, `add_bank_rule`, `remove_bank_rule`), compensations
  (`get_compensation`, `create_compensation`, `cancel_compensation`), `preview_payment_reminders` and
  `stop_payment_reminders`, supplier invoices entered by hand (`save_supplier_invoice`, `delete_supplier_invoice`,
  `set_supplier_invoice_paid`, `mark_supplier_invoice_done`) and payments out (`list_payouts`, `connect_payout`,
  `unlink_payout`). `get_invoice_payments` shows the payments of one invoice and what the customer has to its good.
  Each of these changes the books of the module or sends an e-mail: say what will change and call only after a
  clear yes.
- It never makes advances. Those are made in Kigo.Cloud itself.
- Only the tools that the API key and the package allow are listed. Tools for vehicle service, complaints and
  online booking need the Business package and the module turned on; stock and warehouse documents need the
  Standard package, e-invoices work in every package; the tools of receivables and payables need the module Potraživanja i obveze turned
  on: the summary, invoices, customer card, a reminder and the payments from the statements in every package,
  debtors, suppliers, partners and the list of reminders from Standard, the forecast in Business. An access made before 16 December 2026 does
  not have them: the user makes a new key or connects the connector again.

## Finding things

- **What waits today**: `get_next_steps` shows a window with received e-invoices to approve, overdue unpaid
  invoices, sent offers without an answer, payment reminders due, supplier invoices to pay and payments from the
  bank statements waiting for a yes, each with a count and the oldest documents. Start there when the user
  asks what to do or where things stand; the commands of the plugin (`/podsjetnici-kupcima`, `/eracuni-za-odobrenje`,
  `/ponude-bez-odgovora`, `/potrazivanja-i-obveze`, `/uplate-s-izvoda`) go through one step.
- **An item**: `list_items` with `search` (text in code, name or barcode). With an exact code use
  `get_item_by_code`. The `id` of the answer is the `id_item` other tools take.
- **Stock**: `stock_of_item` for one item in every warehouse; `stock_list` for a whole warehouse
  (`list_warehouses` gives the warehouses).
- **A customer or supplier**: `find_client_by_oib` when there is an OIB; otherwise `list_clients` with `search`.
  `partner` separates suppliers. `get_client_by_code` takes the company's own code of the client.
- **Who owes and what to pay** (module Potraživanja i obveze): `get_receivables_summary` for the totals,
  `list_debtors` for customers who owe (most owed first), `list_receivable_invoices` for invoices with what is still
  open, the last reminder and a rejected e-invoice, `get_customer_card` for the invoices and payments of one
  customer in a year with the running balance, `list_payables` for supplier invoices with IBAN and payment
  reference, `list_partners` and `get_partner` for what is owed both ways, `list_payment_reminders` for reminders
  due today, in the next 7 days and held back, `cash_flow_forecast` (Business) for money in and out in the next
  five weeks. `send_payment_reminder` sends the reminder of the module for the invoices (`id_pos` and `year` from
  `list_payment_reminders` or `list_receivable_invoices`) after a clear yes. `list_bank_payments` gives the payments
  from the bank statements that Kigo did not connect by itself, with the invoice it suggests and why it did not
  connect it alone; `get_bank_statement_state` says when the last statement came. `connect_bank_payment` confirms a
  suggestion after a clear yes. For a payment without a suggestion find the invoice by the number in the
  description, the payer or the exact amount (`list_receivable_invoices` with `search` or `amount`), show the pair
  with the reason and connect it with `match_bank_payment` after a clear yes, once per invoice when one payment pays
  several; the command `/uplate-s-izvoda` has the whole procedure.
- **A customer on the phone**: `find_customer_by_phone` (online booking) compares the last 7 digits.
- **Documents**: `list_documents` filters by buyer (`id_client`), payment status, number and type (invoice,
  offer, order, advance). `get_document` gives the lines, buyer, payment and the fiscal codes. Payments recorded on a
  document are in `list_document_payments`; whether it was e-mailed is in `document_email_status`.
- **IDs and codes** that other tools ask for (units, VAT rates, countries, languages, KPD codes, notes, employees,
  payment cards, service types and locations, vehicle makes and models, complaint types) come from
  `get_code_list`; its `index` list says which list gives which ID.

## Reports

- `sales_report` gives the totals of a period, per employee and per item group, the same sums as the screen
  Promet; `sales_per_item` gives the same period per item. A period stays within one year.
- Reports, stock lists, gift voucher lists and advances have a low limit per minute. An answer with HTTP 429 says
  after how many seconds the next call is accepted; asking for the same thing again right away does not help.
- Lists come in pages (`page`, `page_size`, at most 100 rows). `total_items` or `itemCount` tells whether more
  pages exist. Some lists take `modified_since` to fetch only what changed.

## Making things

Confirm with the user what will be made before calling a tool that writes, and show the result afterwards.

- **Offer**: `create_offer` with the customer (`client`), the lines (`items`, by item code with quantity; an
  unknown code makes a new item) and the code of the employee who makes it (`employee_code`, in Kigo.Cloud called PIN).
  It only says which employee is written on the document and is not a password: ask the user for it and go on. The
  offer is not fiscalized.
- **Change an offer**: `update_offer` with the offer `id` and `employee_code`. `items` replaces all lines, so read the offer
  with `get_document` first and send the whole new list (kept lines with their new quantity, price or discount, and
  the new ones). Buyer, note and dates change without `items`. Only offers of this year; an invoice is never changed.
- **Send by e-mail**: `send_document_email` sends an invoice or offer with its PDF to the buyer (or to `email`).
  It goes out at once; confirm the address with the user first.
- **PDF**: `get_document` gives `pdf_url` and `app_url`, links the user opens in Kigo.Cloud while signed in.
- **Invoice from an offer**: `create_invoice_from_offer` with the offer `id` and `employee_code`; the lines, prices and
  buyer are those of the offer and the invoice is linked with it. Show the offer (`get_document`), the payment and the
  due date and call after a clear yes. Then, when the user wants it, connect the payment (`match_bank_payment`) and
  send the invoice (`send_document_email`), or send it as an e-invoice with `send_einvoice` true.
- **Invoice**: `create_invoice`, when there is no offer, takes the same customer, lines and employee code as an offer, plus `payment` (T bank
  transfer, G cash, K card with `id_payment_card`, O other). It is fiscalized at once and the stock goes down.
  Before the call show the user the buyer, every line with quantity and price, the total and the payment, and
  call only after a clear yes. Send `internal_number` (for example the order number) so a repeated call does not
  issue a second invoice.
- **E-invoice**: `create_invoice` with `send_einvoice` true sends the invoice as an e-invoice right after it is
  issued; `send_einvoice` sends an invoice issued earlier. `einvoice` (or the arguments of `send_einvoice`) may give
  the invoice type, the business process and references such as the order number; without them the defaults are used.
  Say so in the confirmation before the call. When the invoice is issued but the e-invoice does not go out,
  `einvoice_send` says why. Its status later: `get_sent_einvoice` with `id_pos`, or `einvoice` in `get_document`.
- **Cancel an invoice**: `cancel_invoice` cancels the whole invoice (storno, a new fiscalized document with
  negative amounts). `partial_cancel_invoice` returns only some items: read the invoice with `get_document`, send
  each returned `id_item` with its quantity; an invoice paid as O needs `refund_payment`. Its answer lists what
  can still be returned. Both need the employee code and a clear yes from the user first.
- **Payment status**: `set_document_pay_status` with an ID from `get_code_list` `pay_statuses` (paid, accepted
  offer...). It records no payment and changes nothing else on an issued invoice.
- **Item groups**: `create_category` and `update_category`.
- **Customer or item**: `create_client`, `create_item`; `update_client` and `update_item` change only the fields
  sent. An item price is given with VAT.
- **Booking** (Business, online booking on): `booking_config` (rules, locations, required fields) ->
  `list_booking_services` -> `find_free_booking_slots` -> `create_booking` with a free time from the slots ->
  `confirm_booking` or `reject_booking` when the business must confirm. `reschedule_booking` and `cancel_booking`
  change it later; `list_closed_days` shows closures and absences.
- **Calendar event**: `create_calendar_event` with title and start (end defaults to one hour later, `all_day`
  for a whole day, optional client, colour and e-mail `reminder`). `list_calendar_events` shows a period of up to
  93 days with every type of event; only events with `editable: true` change with `update_calendar_event` and
  `delete_calendar_event`, the others belong to a service job, a booking or assembly.
- **Received e-invoices**: `approve_received_einvoice` or `reject_received_einvoice` while the status is delivered
  (a rejection is also reported to the Tax Administration); `mark_received_einvoice_paid` with the amount paid.

## Formats

- Dates `YYYY-MM-DD`, times `HH:MM`, date and time `YYYY-MM-DD HH:MM`, in the time zone of Croatia.
- Decimal numbers with a dot.
- Documents have a number such as `94/POSL2/1` (number / business premises / device); the `id_pos` of a document
  is what the tools take.
- An error answer starts with the HTTP status and carries a message that says what was wrong.

## Words users use

| Croatian | Meaning in the tools |
|---|---|
| artikl, usluga, šifra | item, service, code |
| grupa | item group (category) |
| kupac, dobavljač, partner | customer, supplier (client) |
| račun, R1/R2 | invoice |
| ponuda | offer |
| narudžba | order |
| predujam, avans | advance invoice |
| uplata, plaćeno, djelomično plaćeno | payment, pay status |
| potraživanja, dužnik, duguje | receivables, debtor, owes |
| obveze, račun dobavljača, platiti | payables, supplier invoice, to pay |
| kartica kupca, kartica partnera, saldo | customer card, partner card, balance |
| opomena, podsjetnik na plaćanje | payment reminder |
| prognoza, novčani tok | cash flow forecast |
| promet | sales |
| zaliha, stanje skladišta, skladište | stock, warehouse |
| primka, izdatnica, međuskladišnica, otpis | warehouse documents (receipt, issue note, transfer, write-off) |
| eRačun, primljeni, poslani | e-invoice, received, sent |
| ponavljajući račun | recurring invoice |
| poklon bon, vrijednosni kupon | gift voucher |
| rezervacija, termin | booking, time slot |
| kalendar događaja, događaj | event calendar, event |
| servis vozila, radni nalog, prijem | vehicle service job, service order |
| reklamacija | complaint |
| poslovnica, lokacija | business unit, service location |
| PDV | VAT |
| OIB | Croatian tax number |
