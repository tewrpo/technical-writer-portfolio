# User Guide — Bulk Import Customer Records via CSV

Import multiple customer records into **Program A** at once using a formatted CSV file instead of creating entries one by one.

* **Target Audience:** Operations specialists, account managers, and workspace administrators
* **Estimated Time:** 5 minutes
* **Document Type:** Task-based end-user guide

---

## Prerequisites

Before starting the import, ensure you have:

* **Editor** or **Administrator** permissions in **Program A**.
* A spreadsheet editor (such as **Microsoft Excel**, **Google Sheets**, or **LibreOffice Calc**) to prepare your CSV file.
* Fewer than **5,000 rows** in a single upload file (larger datasets must be split into separate files).

---

## Step 1: Prepare Your CSV File

1. Sign in to **Program A** and navigate to **Customers > Import**.
2. Click **Download CSV Template** to get a pre-formatted file with the required column headers.
3. Open the template and fill in your customer data using these formatting rules:

| Column Header | Required | Accepted Format | Example |
| :--- | :--- | :--- | :--- |
| `Company_Name` | Yes | Plain text (max 100 characters) | `Northwind Supply Co.` |
| `Contact_Email` | Yes | Valid email address (must be unique) | `ops@northwind-supply.example.org` |
| `Country_Code` | Yes | Two-letter ISO country code | `NL` |
| `Tax_ID` | No | Alphanumeric tax identifier (no spaces) | `NL854120937B01` |
| `Account_Tier` | No | `Standard`, `Growth`, or `Enterprise` | `Growth` |

4. Save the file in **CSV (UTF-8, Comma delimited)** format.

> **Important:** Keep the header row unchanged. Renaming or deleting columns prevents **Program A** from matching your data automatically.

---

## Step 2: Upload and Map Columns

1. Return to **Customers > Import** in **Program A**.
2. Drag and drop your saved `.csv` file into the upload box, or click **Browse Files** to select it from your device.
3. On the **Field Mapping** screen, check that each CSV column aligns with the matching field in **Program A**.
4. Choose how **Program A** handles matching records:
   * **Skip duplicates (Recommended):** Leaves existing customer records untouched when `Contact_Email` already exists.
   * **Update existing records:** Overwrites existing fields with values from the CSV file.
5. Click **Validate File**.

---

## Step 3: Review Validation and Complete Import

1. Check the validation summary showing how many rows are ready to import.
   * If **Program A** flags rows with invalid values, click **Download Error Report**, correct the highlighted cells in your spreadsheet, and upload the file again.
2. Click **Start Import** to run the batch import.

---

## Confirming Import Success

You have completed the import successfully when:
* A confirmation banner displays **"Import complete: [X] records added"**.
* The new customer entries appear under **Customers > Directory**.
* You receive an in-app notification summarizing added, updated, and skipped rows.

---

## Troubleshooting

| Issue | Possible Cause | Solution |
| :--- | :--- | :--- |
| **Accented or non-Latin characters look garbled** | The file was saved with legacy encoding instead of UTF-8. | Save the spreadsheet again as **CSV UTF-8 (Comma delimited)** and re-upload. |
| **"Missing required column" error** | A required header (`Company_Name`, `Contact_Email`, or `Country_Code`) was altered or removed. | Compare row 1 against the Step 1 table or paste your rows into a fresh template. |
| **Import button stays disabled** | File size exceeds 10 MB or contains more than 5,000 rows. | Split the dataset into smaller CSV files with up to 5,000 rows each. |

---

## Author's Note

* **Writing Principles Applied:** Task-based flow (Prepare $\rightarrow$ Map $\rightarrow$ Validate), clear field specification table, duplicate-handling guidance, and practical troubleshooting for common import errors.
* **AI assisted generated document**
