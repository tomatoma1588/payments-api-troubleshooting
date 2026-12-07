# Client API Troubleshooting Cases

> **Note:** These are sample support cases created for practice and portfolio demonstration. No real merchant data is used.

---

## Case 1: Merchant Receives `401 Unauthorized` When Creating a Payment

### Incoming Client Request
> *"Hi team, we just switched our checkout integration to production, and every `POST /api/v1/payments` request now fails with HTTP `401 Unauthorized`. It worked fine in sandbox yesterday. Can you check what is wrong on your side?"*

### 1. Clarifying Questions for the Merchant
- Which **Merchant ID / Public Key** are you passing in the request headers?
- Can you share the **request timestamp** and **`X-Request-Id`** (if returned) for one of the failed calls (without sharing your private secret key)?
- Did you update both the **base URL** and the **API credentials** when switching from sandbox to production?

### 2. Internal Checks
- Look up the merchant's production account status to confirm live credentials are active.
- Check API gateway authentication logs for the merchant's IP / Merchant ID around the reported time.
- Identify the specific `401` sub-reason in logs (e.g., *sandbox key used on production host* vs. *HMAC signature mismatch*).

### 3. Probable Root Cause
The merchant updated the endpoint URL from sandbox to production (`api.gateway.example.com`) but is still signing requests with **sandbox API keys** (or vice versa), causing authentication to fail immediately at the gateway layer.

### 4. Client Response
> Hi [Name],
>
> Thank you for reaching out. I checked our authentication logs for your account and can confirm that your production credentials are active, and the gateway is functioning normally.
>
> However, the failed requests hitting our production endpoint are still being authenticated with your **sandbox API credentials**, which causes the gateway to reject them with `401 Unauthorized`.
>
> To resolve this, please ensure that:
> 1. Your production environment configuration uses your **live Public Key and Secret Key** (rather than the sandbox pair).
> 2. There are no leading/trailing spaces or cached environment variables from your staging setup.
>
> Please try sending a test transaction after updating the credentials and let us know if you need any further assistance.
>
> Best regards,  
> Technical Support Team

---

## Case 2: Payment Approved, but Merchant Website Did Not Receive Webhook

### Incoming Client Request
> *"A customer paid for order `#ORD-8492` about 20 minutes ago. We see the payment as `approved` in your dashboard, but our website never unlocked the subscription because we didn't get the webhook. Why wasn't it sent?"*

### 1. Clarifying Questions for the Merchant
- What is the exact **webhook callback URL** configured on your side for payment status updates?
- Have there been any recent **firewall, WAF (e.g., Cloudflare), or SSL certificate** changes on your server?
- Are your server access logs showing any incoming `POST` requests from our webhook IP addresses around the transaction timestamp?

### 2. Internal Checks
- Locate order `#ORD-8492` in the payment logs and verify that a webhook event (`payment.approved`) was generated.
- Open the **webhook delivery log** for `#ORD-8492` to inspect:
  - Target callback URL;
  - HTTP response status returned by the merchant's server (e.g., `403`, `500`, or connection timeout);
  - Retry schedule and current retry attempt count.

### 3. Probable Root Cause
Our webhook dispatcher attempted delivery immediately after approval, but the merchant's endpoint returned **`403 Forbidden` (blocked by WAF/firewall)** or timed out (`504`), causing the webhook to enter the retry queue instead of being processed by their backend.

### 4. Client Response
> Hi [Name],
>
> Thank you for sharing the order ID. I checked the delivery logs for `#ORD-8492` and confirmed that the payment was approved and our system dispatched the `payment.approved` webhook to your configured endpoint (`https://example.com/webhooks/payments`).
>
> However, your server responded with **HTTP `403 Forbidden`** (likely blocked by a firewall or WAF rule), so the notification could not be processed. Our system automatically retries failed webhooks with exponential backoff, which is why the update has not reached your application yet.
>
> Next steps to resolve this:
> 1. Please allowlist our webhook outbound IP addresses in your firewall/WAF configuration and ensure your endpoint accepts `POST` requests with `Content-Type: application/json` and returns `200 OK`.
> 2. Once updated, let us know and we can manually re-trigger the webhook for `#ORD-8492` right away.
>
> Best regards,  
> Technical Support Team

---

## Case 3: Customer Reports a Duplicate Charge

### Incoming Client Request
> *"One of our customers says they were charged $49.00 twice for the same order (`#ORD-9104`). In our system we only see one order. Did your API charge the card twice?"*

### 1. Clarifying Questions for the Merchant
- Did your backend send **more than one `POST /payments` request** for order `#ORD-9104` (for example, after a network timeout or double-click on checkout)?
- Were both requests sent with the **same `order_id` / `Idempotency-Key`**, or did your system generate a new ID on retry?
- Can you share the **timestamps** of the payment request(s) from your application logs?

### 2. Internal Checks
- Search transaction logs by `order_id`, customer email, card BIN/last 4 digits, and amount (`$49.00`) within a 15-minute window.
- Determine whether there are:
  - **Two separate `payment_id` records** (meaning two distinct API calls were submitted without idempotency protection), OR
  - **One `approved` payment and one `voided`/`failed` authorization hold** (which appears as "pending" on the customer's bank statement and drops off automatically).

### 3. Probable Root Cause
The merchant's checkout client or backend retried a timed-out `POST /payments` request using a **newly generated `order_id`**, creating two separate approved transactions instead of triggering idempotency deduplication.

### 4. Client Response
> Hi [Name],
>
> I investigated the transactions for `$49.00` associated with this customer and found **two separate approved payments** in our system:
> - `pay_1001` (Order ID: `#ORD-9104`) at `14:02:11 UTC` — `approved`
> - `pay_1002` (Order ID: `#ORD-9104-retry`) at `14:02:19 UTC` — `approved`
>
> Because the second API request was submitted 8 seconds later with a different `order_id`, our gateway treated it as a new transaction rather than a duplicate retry.
>
> **Recommended actions:**
> 1. **Refund the duplicate:** You can issue a full refund for `pay_1002` via the dashboard or `POST /api/v1/refunds` so the funds return to the customer.
> 2. **Prevent future duplicates:** Keep the exact same `order_id` (or `Idempotency-Key`) when retrying timed-out requests, and check the payment status via `GET /api/v1/payments/{id}` before creating a new charge.
>
> Please let me know once you've reviewed this or if you'd like any help processing the refund.
>
> Best regards,  
> Technical Support Team
