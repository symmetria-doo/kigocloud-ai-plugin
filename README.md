# KigoCloud for AI assistants

Kigo.Cloud is an invoicing, retail, stock, vehicle service and online booking program used by companies in Croatia.
This plugin connects an AI assistant to a Kigo.Cloud account through its MCP server, `https://app.kigo.cloud/mcp`,
and adds skills that explain how its tools fit together.

The first use opens the Kigo.Cloud login. The administrator of the account allows access, read only or read and
write, on the screen Pristup za AI asistenta. Every access is listed with the API keys of the account and can be
revoked there.

## Install

- **Antigravity**: `agy plugin install https://github.com/symmetria-doo/kigocloud-ai-plugin`
- **Gemini CLI**: `gemini extensions install https://github.com/symmetria-doo/kigocloud-ai-plugin`
- **Cursor and Grok Build**: load this repository as a plugin
- **Any other client with remote MCP servers**: add `https://app.kigo.cloud/mcp`, sign in with OAuth

## Skills

- `kigo-cloud`: how the tools of the connector fit together
- `sljedeci-koraci`: what waits today
- `podsjetnici-kupcima`: reminders of overdue invoices by e-mail
- `eracuni-za-odobrenje`: received e-invoices to approve or reject
- `ponude-bez-odgovora`: sent offers without an answer
- `potrazivanja-i-obveze`: who owes the company and whom it owes
- `uplate-s-izvoda`: payments from the bank statements to pair with invoices

The skills tell the assistant to ask you before each change or e-mail. Whether it asks every time depends on the
assistant. To rule out changes, allow read only access.

## What it sends and fetches

Only the connector talks to a server: it calls the Kigo.Cloud server of the account with the access the
administrator allowed, and gets back the data of that account (items, customers, documents, reports, stock,
bookings and the rest). The plugin runs no code on your computer.

With a key that may issue invoices the connector also issues an invoice, new or from an existing offer, and cancels it in
full or in part. The assistant asks which employee issues it (the PIN in Kigo.Cloud, a mark of the employee and not a
password). These
are fiscal documents that can not be changed afterwards, so the skill tells the assistant to ask for your yes first. With a key that
may send e-invoices it also sends an issued invoice as an e-invoice. With a key that may
confirm payments it connects a payment from a bank statement to the invoice Kigo suggests.
In Potrazivanja i obveze it also does what the screens of the module do: it records a payment by
hand, uses a credit note or a prepayment, marks invoices done, makes a compensation, sends the IOS, leaves an
invoice out of reminders, enters a supplier invoice and connects a payment out, as far as the key and the package
allow. Advances are not made
through the connector; that is done in Kigo.Cloud itself.

## Requirements

A Kigo.Cloud account on any package. Each tool works as the package has its screen: e-invoices in every package, stock
and warehouse documents from Standard, vehicle service, complaints and online booking from Business. More: https://www.kigocloud.com, questions: info@kigocloud.com.

## License

MIT, see LICENSE.

