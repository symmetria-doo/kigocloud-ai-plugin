---
name: podsjetnici-kupcima
description: "Remind customers of overdue unpaid Kigo.Cloud invoices by e-mail, one by one, each after your yes"
---

1. If the tool `send_payment_reminder` is listed, the module Potrazivanja i obveze sends the reminders: call
   `list_payment_reminders` and show the rows of `due_today` (number, customer, amount, days late, which reminder);
   if the user gave a number of days after the command, keep only the rows at least that many days late. Rows of `held_back` say
   why no reminder goes. For the rows the user approves, call `send_payment_reminder` with their `id_pos` and
   `year`: the module sends its own reminder text with the invoice and records it. Never send without a clear yes;
   one yes may cover the listed rows. Then go to step 6. If the tool answers that the module is not switched on, go
   on with step 2.
2. Call `get_next_steps` with `limit` 20 and take the step `overdue_invoices`. If the user gave a number of days after the command,
   keep only the invoices at least that many days late.
3. Show the list: number, customer, amount, days late, e-mail of the customer. Invoices without a customer or an
   e-mail can not be reminded: list them apart, so the user can call those customers.
4. Write one short, polite reminder text in Croatian (the invoice number, the amount, the due date, a request to pay
   or to ignore the message if it is already paid) and show it.
5. For each invoice the user approves, call `send_document_email` with the invoice `id_pos` and the reminder as
   `message` (the invoice PDF goes with it). Never send without a clear yes; one yes may cover the listed invoices.
6. If the user says an invoice is already paid, offer `set_document_pay_status` with the paid status
   (`get_code_list` `pay_statuses`).
7. At the end list what was sent and what was left.
