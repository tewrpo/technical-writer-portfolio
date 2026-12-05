# Error Message Audit & Log Triage — Error 500 (Before & After)

A case study demonstrating how pairing clear UI error microcopy with a traceable **Reference ID** enables Business Analysts (BAs) and support teams to diagnose `500 Internal Server Error` incidents from backend logs.

* **Scope:** `500 Internal Server Error` during B2B invoice submission
* **Audience:** End-users, Business Analysts, L1/L2 Support, and Developers

---

## 1. User-Facing UI Message (Before & After)

### Before (Generic Error)
```text
Error 500: An unexpected error occurred while processing your request. Please try again later or contact support if the problem persists.
```
* **Issues:** Hides transaction state (users do not know if data was saved), encourages duplicate retries, and lacks a tracking ID for log lookup.

### After (Rewritten UI Message)
> **Unable to submit invoice (Error 500)**  
> A temporary server issue interrupted your request. Your invoice remains in **Draft** status and no changes were saved.
>
> **Next steps:**
> 1. Wait **1–2 minutes** and select **Submit Invoice** once.
> 2. If the issue persists, contact support with Reference ID: `ERR-500-20261205-8841`.

* **Improvements:** Confirms safe rollback (`Draft` state), prevents duplicate submissions, and exposes `ERR-500-20261205-8841` for direct log correlation.

---

## 2. Backend Application Log (Captured Automatically)

Sensitive stack traces stay hidden from the UI and are recorded in the backend log under the matching `referenceId`:

```json
{
  "timestamp": "2026-12-05T14:52:18.412Z",
  "level": "ERROR",
  "service": "billing-invoice-service",
  "httpStatus": 500,
  "referenceId": "ERR-500-20261205-8841",
  "userContext": {
    "tenantId": "TENANT-HR-402",
    "orderId": "ORD-2026-8841"
  },
  "errorDetail": {
    "code": "UPSTREAM_PDF_TIMEOUT",
    "message": "Read timed out after 5000ms calling 'tax-fiscalization-gateway' (POST /v2/sign-invoice).",
    "retryable": true
  }
}
```

---

## 3. Business Analyst (BA) Log Triage

### Scenario Analysis (`ERR-500-20261205-8841`)
Reviewing the escalated log entry allows the BA to isolate the issue without developer intervention:

* **Root Cause:** External dependency (`tax-fiscalization-gateway`) exceeded the `5000ms` timeout threshold (`UPSTREAM_PDF_TIMEOUT`). User input and internal billing logic were valid.
* **Business Impact:** Transaction rolled back cleanly (`"retryable": true`). Order `ORD-2026-8841` remains safely in `Draft` without duplicate fiscalization risk.
* **Action Item:** Verify gateway latency at `14:52 UTC` and log a backlog requirement to increase the timeout limit or implement asynchronous queue retries.

### Common `Error 500` Root-Cause Matrix

| Root-Cause Category | Typical Log Indicator | Functional Cause | BA / QA Triage Action |
| :--- | :--- | :--- | :--- |
| **Upstream Service Timeout** | `UPSTREAM_TIMEOUT`, `504` | External API (tax, payment, ERP) responded too slowly or was unreachable. | Check external status; evaluate retry or timeout rules. |
| **Database Lock / Timeout** | `DB_CONNECTION_TIMEOUT`, `Deadlock` | Peak load exhausted connection pool or concurrent jobs locked a record. | Review peak-hour concurrency and transaction locking. |
| **Unhandled Edge Case** | `NullPointerException`, `TypeError` | Missing optional field or unexpected data combination bypassed validation. | Reproduce with `userContext` payload; tighten input rules. |
| **Resource Exhaustion** | `OutOfMemoryError`, `WorkerTerminated` | Large batch export or file upload exceeded server memory limits. | Define pagination or maximum payload size requirements. |
| **Config / Release Mismatch** | `SSLHandshakeException`, `ColumnNotFound` | Expired certificate, missing environment variable, or incomplete DB migration. | Escalate to DevOps / Release Engineering immediately. |

---

## Author's Note

* **Skills Demonstrated:** UX error microcopy, correlation ID design, structured log documentation, and cross-functional root-cause analysis.
* **AI assisted generated document**
