# supplier-invoice-review-skill

A Cerase skill that gives a supplier's invoice the first reading an accounts clerk would: its data written out, its arithmetic checked, a duplicate looked for, the order it should match compared, and bank details that differ from the supplier's earlier invoices flagged before any payment.

## What the assistant does

1. Reads the invoice with `cerase-docreader.read_document` (a PDF or an XML e-invoice), from a mail attachment saved with `gmail.download_attachment`, or from a scan with `cerase-media.ocr`.
2. Checks every line and total with `cerase-calc.calculate`, looks for the same number and for the order with `gmail.search_emails` or `odoo-direct.search_records` on `purchase.order`, and compares the bank details with the supplier's earlier invoices.
3. Ends with what is in order and what to verify before paying; on request, drafts a mail to the supplier, which waits for the person's approval.

## What it never does

- Pays or registers the invoice.
- Takes a mail asking to pay on new bank details as confirmation of them.
- Assumes that a document it did not find matches.

## Requirements

The document reader (`cerase-docreader`) and the calculator (`cerase-calc`); Gmail (`gmail`), Odoo (`odoo-direct`) and the media reader (`cerase-media`) when present.

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The instructions the assistant loads. |
| `cerase.json` | Marketplace manifest: namespace `studio.guidance`, name `supplier-invoice-review`, display name, description, licence. |
| `i18n.yaml` | Italian display name and description for the Marketplace; not sent to the assistant. |
| `LICENSE` | MIT licence text. |

## Installation

Published in the Cerase Marketplace as `studio.guidance/supplier-invoice-review`.
A Cerase appliance also ships it in its image.

## License

MIT. See [LICENSE](LICENSE).
