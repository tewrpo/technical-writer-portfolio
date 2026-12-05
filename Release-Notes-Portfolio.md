# Release Notes — Program A (v2.4.0)

* **Release Date:** December 5, 2026
* **Version:** `2.4.0`
* **Audience:** Workspace administrators, operations teams, and API integrators

---

## Highlights

Version `2.4.0` introduces automated CSV validation reports, improves order synchronization reliability between **Program A** and **System B**, and resolves a character-encoding issue during bulk imports.

---

## New Features

* **Downloadable CSV Validation Reports:** When a bulk customer import flags invalid rows, users can now download a row-by-row `.csv` error summary directly from the **Customers > Import** screen instead of manually scanning large spreadsheets.
* **Webhook Signature Verification Header:** Outgoing webhook payloads now include an `X-Signature-SHA256` header so receiving endpoints can verify payload authenticity.

---

## Improvements

* **Faster Order Sync Retries:** Increased the upstream timeout threshold from `5s` to `10s` for invoice synchronization requests to **System B**, reducing `Error 500` timeout failures during peak traffic hours.
* **Clearer API Error Responses:** `422 Unprocessable Entity` responses now return the exact failing field path (for example, `customer.taxId`) alongside a link to the validation reference guide.

---

## Bug Fixes

* **Fixed UTF-8 Character Corruption in CSV Exports:** Resolved an issue where accented and non-Latin characters in `Company_Name` appeared garbled when opening exported customer lists in spreadsheet editors.
* **Fixed Duplicate Invoice Submission on Double-Click:** Disabled the **Submit Invoice** button immediately after the first click to prevent accidental duplicate requests while a transaction is processing.

---

## Known Issues

* **Large CSV Uploads (4,500–5,000 rows):** Validation may take up to 15 seconds on files approaching the 5,000-row limit. A progress indicator is scheduled for release `2.4.1`.

---

## Author's Note

* **Writing Principles Applied:** Outcome-focused release summaries, clear categorization (*New Features*, *Improvements*, *Bug Fixes*, *Known Issues*), and user-centric phrasing that explains *why* each change matters rather than listing raw commit messages.
* **AI assisted generated document**
