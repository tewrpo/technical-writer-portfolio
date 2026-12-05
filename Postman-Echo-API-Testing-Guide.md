# Postman Echo API — Testing Guide

This guide explains how to test basic `GET` and `POST` endpoints and validate server responses using **Postman**.

* **Base URL:** `https://postman-echo.com`
* **Authentication:** None required for basic testing endpoints
* **Data Format:** JSON (`application/json`)

---

## Prerequisites

Before running test requests, ensure you have:

* **Postman** installed (desktop app or web client).
* An open **HTTP Request** tab inside a Postman workspace.

---

## 1. Test a `GET` Request (`GET /get`)

Use this endpoint to verify connectivity, query parameters, and request headers.

### Request Configuration

1. Select the **`GET`** HTTP method.
2. Enter the request URL:
   ```text
   [https://postman-echo.com/get](https://postman-echo.com/get)
   ```
3. Open the **Params** tab and add a test query parameter:
   * **Key:** `environment`
   * **Value:** `staging`
4. Click **Send**.

### Expected Response (`200 OK`)

```json
{
  "args": {
    "environment": "staging"
  },
  "headers": {
    "host": "postman-echo.com",
    "accept": "*/*"
  },
  "url": "[https://postman-echo.com/get?environment=staging](https://postman-echo.com/get?environment=staging)"
}
```

### Verification Checklist

* The HTTP response status in the top-right panel is **`200 OK`**.
* The `"args"` object in the response payload contains `"environment": "staging"`.

---

## 2. Test a `POST` Request with JSON Body (`POST /post`)

Use this endpoint to verify sending structured JSON payloads.

### Request Configuration

1. Select the **`POST`** HTTP method.
2. Enter the request URL:
   ```text
   [https://postman-echo.com/post](https://postman-echo.com/post)
   ```
3. Open the **Body** tab, select **raw**, and choose **JSON** from the format dropdown menu.
4. Paste the following JSON payload:

```json
{
  "orderId": "ORD-1024",
  "currency": "EUR",
  "status": "pending"
}
```

5. Click **Send**.

### Expected Response (`200 OK`)

```json
{
  "args": {},
  "data": {
    "orderId": "ORD-1024",
    "currency": "EUR",
    "status": "pending"
  },
  "json": {
    "orderId": "ORD-1024",
    "currency": "EUR",
    "status": "pending"
  },
  "url": "[https://postman-echo.com/post](https://postman-echo.com/post)"
}
```

### Verification Checklist

* The HTTP response status is **`200 OK`**.
* Postman automatically sets the `Content-Type: application/json` header when **raw → JSON** is selected.
* Values inside the returned `"json"` object match the request payload.

---

## Troubleshooting

| Symptom in Postman | Possible Cause | Resolution |
| :--- | :--- | :--- |
| `404 Not Found` | Incorrect endpoint path or typo in the URL. | Verify the URL path (e.g., `/get` instead of `/gets`). |
| `400 Bad Request` | Malformed JSON syntax in the **Body** tab. | Check for missing commas, quotes, or brackets in your JSON payload. |
| *Could not send request* | Network connection issue or blocked proxy. | Verify your internet connection and check Postman's **Settings > Proxy** configuration. |

---

## Author's Note

* **Target Audience:** QA analysts, technical writers, and developers validating REST API endpoints.
* **Validation:** All endpoints and response structures were tested directly in **Postman** against the live Postman Echo service.
* **AI assisted generated file**
