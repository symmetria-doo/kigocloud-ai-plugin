---
name: potrazivanja-i-obveze
description: "Who owes the company and whom it owes, from the Kigo.Cloud module Potrazivanja i obveze (debtors, supplier invoices to pay, cash flow)"
---

1. Call `get_receivables_summary`. If it answers that the module is not switched on, say that the administrator
   switches it on by opening Klijenti > Potrazivanja i obveze once in Kigo.Cloud, and stop. If the tool is not
   listed, the access was made before the module came to the connector: the user connects the connector again.
2. When the user gave nothing after the command: show in a few lines what customers owe (open, overdue, how late) and what is owed to
   suppliers (open, overdue, due in 7 days). Then call `list_debtors` with `state` overdue and show the ten
   customers that owe the most.
3. When the user gave a name or OIB after the command: call `list_partners` with that `search`, then `get_partner` for the partner the user
   means (ask if more than one fits). Show what is owed both ways and the open invoices with days overdue. For the
   movements of a customer in a year use `get_customer_card`.
4. If the user asks what to pay: `list_payables`, overdue first. If the user asks about the coming weeks:
   `cash_flow_forecast` (Business package).
5. Offer `/podsjetnici-kupcima` for the overdue customers. Nothing is sent or changed by this command.
