# UAT Integration Scenario — OrderSync (System A to System B)

End-to-end User Acceptance Testing (UAT) guide designed for **Business Analysts (BAs)** to validate order synchronization between **System A** (Order Management / ERP) and **System B** (Billing & Invoicing Service) using mock data and **Postman**.

* **Test Owner:** Business Analyst (UAT Execution)
* **Integration Scope:** Automated invoice generation in System B upon order confirmation in System A
* **Test Environment:** Sandbox (`https://api.sandbox-system-b.example.com/v1`)
* **Authentication:** API Key (`X-API-Key` header)
* **Data Format:** JSON (`application/json`)

---

## 1. UAT Scenario Overview & Business Rules

### Scenario ID: `UAT-INT-001` — Confirmed B2B Order Synchronization
Verify that when a Business Analyst or operations user confirms a valid B2B customer order in **System A**, the order payload is transmitted to **System B**, an official invoice is automatically generated, and confirmation is returned to **System A** without manual intervention.

### Business Rules Under Test
1. **Status Trigger:** Synchronization occurs **only** when an order reaches `CONFIRMED` status in System A.
2. **Data Integrity:** Customer VAT details, line-item quantities, unit prices, and currency must map accurately from System A to System B.
3. **Financial Calculation:** System B must accurately calculate the total invoice amount (`quantity * unitPrice`) and issue the invoice (`status: "ISSUED"`).
4. **Duplicate Prevention (Idempotency):** Re-sending the same order confirmation event must not generate a duplicate invoice.

### End-to-End UAT Flow

```mermaid
sequenceDiagram
    autonumber
    actor BA as Business Analyst (UAT)
    participant SysA as System A (Mock Order Data)
    participant SysB as System B (Billing Sandbox)

    BA->>SysA: Prepare confirmed mock order (ORD-MOCK-2026-01)
    BA->>SysB: Simulate System A webhook via Postman (POST /invoices)
    SysB->>SysB: Validate business rules, VAT & line-item totals
    SysB-->>BA: 201 Created (invoiceId: INV-MOCK-9901, status: "ISSUED")
    BA->>SysA: Verify order sync status = SYNCED & invoiceId linked
```

---

## 2. Mock Test Data & Field Mapping

Use the following fictional B2B dataset to execute the UAT scenario. All identifiers are synthetic sandbox values.

| Business Attribute | System A (Mock Source) | System B (Target Field) | Mock Value Used in Test | Validation Rule |
| :--- | :--- | :--- | :--- | :--- |
| **Origin System** | `order.source_id` | `sourceSystem` | `"SYSTEM_A"` | Identifies source application. |
| **Order Number** | `order.id` | `externalOrderId` | `"ORD-MOCK-2026-01"` | Must match original order reference. |
| **Customer ID** | `account.id` | `customer.customerId` | `"CUST-MOCK-774"` | Active B2B customer profile. |
| **EU VAT Number** | `account.vat_number` | `customer.taxId` | `"HR99887766554"` | Valid 2-letter country prefix + digits. |
| **Product SKU 1** | `order.items[0].sku` | `lineItems[0].sku` | `"ERP-SEAT-ANNUAL"` | 3 units @ `200.00 EUR` = `600.00 EUR`. |
| **Product SKU 2** | `order.items[1].sku` | `lineItems[1].sku` | `"ONBOARD-PKG-01"` | 1 unit @ `150.00 EUR` = `150.00 EUR`. |
| **Expected Total** | `order.grand_total` | `totalAmount` | `750.00` | Calculated automatically by System B. |
| **Currency** | `order.currency` | `currency` | `"EUR"` | Supported ISO 4217 currency. |

---

## 3. Step-by-Step UAT Execution (Postman)

Follow these steps to simulate the integration event and verify that System B accepts and processes the mock order.

### Step 1: Set Up the Postman Request
1. Open **Postman** and create a new **HTTP Request**.
2. Set the HTTP method to **`POST`**.
3. Enter the System B sandbox endpoint URL:
   ```text
   [https://api.sandbox-system-b.example.com/v1/invoices](https://api.sandbox-system-b.example.com/v1/invoices)
   ```

### Step 2: Configure Authentication & Tracking Headers
Open the **Headers** tab and add the following sandbox credentials and tracking ID:

| Key | Value | Purpose |
| :--- | :--- | :--- |
| `Content-Type` | `application/json` | Declares JSON payload format. |
| `X-API-Key` | `sbx_uat_test_key_2026` | Authorizes the test request in System B Sandbox. |
| `Idempotency-Key` | `uat-mock-uuid-2026-0001` | Uniquely identifies this UAT transaction to prevent duplicates. |

### Step 3: Submit the Mock Order Payload
1. Open the **Body** tab, select **raw**, and choose **JSON** from the dropdown menu.
2. Paste the mock order JSON payload representing System A's output:

```json
{
  "sourceSystem": "SYSTEM_A",
  "externalOrderId": "ORD-MOCK-2026-01",
  "customer": {
    "customerId": "CUST-MOCK-774",
    "taxId": "HR99887766554"
  },
  "lineItems": [
    {
      "sku": "ERP-SEAT-ANNUAL",
      "quantity": 3,
      "unitPrice": 200.00
    },
    {
      "sku": "ONBOARD-PKG-01",
      "quantity": 1,
      "unitPrice": 150.00
    }
  ],
  "currency": "EUR"
}
```

3. Click **Send**.

---

## 4. Confirming Integration Success (UAT Sign-Off Criteria)

To mark scenario **`UAT-INT-001`** as **PASSED**, confirm all three verification checkpoints below.

### Checkpoint 1: API Response Confirmation (`201 Created`)
Verify that Postman receives an HTTP **`201 Created`** response with the following JSON confirmation from System B:

```json
{
  "invoiceId": "INV-MOCK-9901",
  "externalOrderId": "ORD-MOCK-2026-01",
  "status": "ISSUED",
  "totalAmount": 750.00,
  "currency": "EUR",
  "createdAt": "2026-12-05T14:45:00Z"
}
```

### Checkpoint 2: Cross-System Business Verification Checklist

| Verification Item | Expected Result | Pass / Fail |
| :--- | :--- | :--- |
| **HTTP Status Code** | Returns `201 Created` (confirms payload passed all schema and business rules). | `[ ] Pass` |
| **Order Reference Match** | `externalOrderId` in response equals `"ORD-MOCK-2026-01"`. | `[ ] Pass` |
| **Invoice Generation** | System B returns a unique `invoiceId` (`"INV-MOCK-9901"`) with `status: "ISSUED"`. | `[ ] Pass` |
| **Financial Accuracy** | `totalAmount` equals `750.00` (`(3 * 200.00) + (1 * 150.00)`). | `[ ] Pass` |
| **System A Callback / UI** | Order `ORD-MOCK-2026-01` in System A displays sync status `SYNCED` and stores reference `INV-MOCK-9901`. | `[ ] Pass` |

### Checkpoint 3: Duplicate Protection Check (Negative / Retry Test)
1. Click **Send** again in Postman using the exact same payload and `Idempotency-Key` (`uat-mock-uuid-2026-0001`).
2. Confirm that System B returns **`200 OK`** and the **exact same `invoiceId` (`INV-MOCK-9901`)** rather than creating a second invoice.

---

## 5. Common UAT Rejection Reasons (Troubleshooting)

If System B does not return `201 Created`, use this table to identify which business rule failed:

| HTTP Status | Error Code | Failed Business Rule | Corrective Action |
| :--- | :--- | :--- | :--- |
| `400 Bad Request` | `INVALID_SCHEMA` | Mandatory field missing or incorrect data type in mock JSON. | Compare JSON keys against Section 2 mock data table. |
| `401 Unauthorized` | `INVALID_API_KEY` | Sandbox `X-API-Key` missing or placed in the wrong Postman tab. | Ensure `X-API-Key` is entered under **Headers**, not **Params**. |
| `409 Conflict` | `IDEMPOTENCY_MISMATCH` | Reused `uat-mock-uuid-2026-0001` after editing mock order quantities or prices. | Change `Idempotency-Key` to a new unique string (e.g., `uat-mock-uuid-2026-0002`). |
| `422 Unprocessable Entity` | `BUSINESS_RULE_VIOLATION` | Invalid EU VAT format (`taxId`), zero/negative `unitPrice`, or unsupported currency. | Verify `taxId` starts with a 2-letter country code and `currency` is `"EUR"`. |

---

## Author's Note

* **Target Audience:** Business Analysts and QA leads executing User Acceptance Testing (UAT) on B2B system integrations.
* **Approach:** Combines functional business rules, mock dataset mapping, Postman execution steps, and a formal UAT sign-off checklist to verify end-to-end integration success.
* **AI assisted generated document**
