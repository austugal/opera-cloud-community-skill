# Portugal fiscal source and validation reference

Reviewed 2026-12-04. This is an original research and validation aid, not the Oracle support guide or a production configuration.

## Authoritative country source

[Portugal — Oracle Hospitality OPERA Cloud Fiscal Reference Guide](https://iccp.custhelp.com/app/answers/answer_view/a_id/1002413): **DOC2114, document version 58.0, published 13 November 2026**, legacy MOS 2629862.1. The source's internal revision history labels the same dated update **1.42**. Metadata was read from user-supplied copies. Version 58.0 identifies the document revision, not the OPERA release. Obtain the applicable authorised copy before using exact settings or procedures.

The source covers OPERA Cloud, OPERA Fiscal Integration Solution and Reporting and Analytics. The previously recorded Localization Center link ending in 1015409 is a navigation/reference destination; 1002413 is the supplied Portugal guide itself.

## Use the source by task

| Task | What to locate and verify |
|---|---|
| Configuration | Country mode; control name/type/value; required versus recommended marker; dependencies; role task |
| Deposits and credits | Tax and ledger movement; posting account; maturity; automatic credit; refund and cancellation exceptions |
| Documents | Folio type, numbering, source transaction, signature, ATCUD, QR and output template |
| SAF-T | Installed template, date range, encoding, mapping domain, tax/exemption/payment values and reconciliation |
| AR | Invoice versus receipt, receipt numbering, language template and existing receipt history |
| Fiscal integration | OPERA/OFIS/partner boundary, payload, offline behaviour, errors and delivery evidence |
| Guest reporting | Current authorised receiver, export specification and acceptance response |
| Reporting | Data source, filters, totals, document links and reproducible reconciliation |

## Corrections to older knowledge notes

Do not treat VAT rate markers and exemption-reason codes as interchangeable. Do not prescribe an invented country-control group or manual signature-certificate installation. Do not select a simplified invoice solely from its amount without checking the workflow, controls, payment exclusions and available user choice. Do not recreate every export after every upgrade; identify the change requiring a template refresh and preserve the existing definition.

Do not infer a future Portuguese invoicing mandate from the expiry date of an earlier temporary provision. Verify the law applicable to the transaction date separately from product configuration. No current legal deadline or tax rate is certified by this research note.

## Evidence discipline

Read the relevant source section and its exceptions, not just its settings table. Preserve document revision and product release separately. Where old and new descriptions conflict, report the discrepancy and seek the applicable Oracle clarification; do not silently combine behaviours. Distinguish documented behaviour, proposed acceptance tests and observed tenant results.

Record expected and actual output for each test, including the original transaction and downstream acknowledgement. A generated PDF, a visible QR or a successful export is not proof of end-to-end acceptance. No tenant test was performed for this reference.

The full source is retained in the private knowledge archive; this distributed reference contains no raw support attachment, customer data or credentials.
