  # HTTP Status Codes Troubleshooting Guide (Payment APIs)

Reference guide for diagnosing API integration and transaction processing issues between a merchant's backend and a payment service provider (PSP).

**Important:** An HTTP status code alone does not conclusively identify which party is responsible for an issue. The actual cause may originate from the merchant's integration, the PSP, an upstream provider, or an intermediary component. Treat the suggested investigation areas below as starting points, not confirmed ownership. Review request and response details, timestamps, trace IDs, and relevant logs before assigning responsibility.

## Status Code Diagnostic Matrix

| Status Code | Meaning | Likely Responsible Party / First Investigation Area | What to Check Internally | What to Ask the Merchant |
| **200 OK / 201 Created** | Request succeeded | — | Confirm the payment object was created and check whether business status is `approved` or `declined` (an HTTP `200` can still contain a business decline). | Share the `payment_id` or `order_id` if the business outcome differs from expectations. |
| **400 Bad Request** | Malformed syntax or invalid payload parameters | Merchant | Inspect gateway validation logs for the specific rejected field (e.g., invalid currency code, negative/zero amount, wrong data type). | Provide the exact request payload (with sensitive card data masked) and timestamp. |
| **401 Unauthorized** | Missing or invalid authentication / signature | Merchant | Check auth logs to distinguish between an invalid API key, wrong environment key (`sandbox` vs. `live`), or an HMAC signature mismatch. | Confirm which public key/merchant ID was used, whether the `Authorization` / signature header is present, and how the signature payload is serialized. |
| **403 Forbidden** | Authenticated, but access to the resource/action is denied | Merchant / PSP | Check merchant account permissions, enabled payment methods, and IP allowlisting settings. | Confirm the outbound server IP address and whether the requested payment method/currency is enabled for their account. |
| **404 Not Found** | Endpoint or resource ID does not exist | Merchant | Verify whether the requested route exists in the current API version or if the `order_id` belongs to another merchant/environment. | Share the full request URL, HTTP method (`POST` vs. `GET`), and environment base URL. |
| **422 Unprocessable Entity** | Valid JSON syntax, but fails business logic rules | Merchant | Check business validation rules (e.g., refund amount exceeds captured amount, invalid state transition). | Provide the `payment_id` and intended operation so we can verify its current lifecycle state. |
| **429 Too Many Requests** | Rate limit exceeded | Merchant | Review request volume per second/minute for the merchant's API key and check for retry loops. | Ask if they experienced a traffic spike or implemented retries without backoff; recommend exponential backoff. |
| **500 / 502 / 503 / 504** | Gateway error or upstream acquirer timeout | Identify the component that generated the error (merchant infrastructure, PSP, or upstream provider) | Check internal error logs, trace IDs, and acquirer/bank latency at the exact timestamp. | Provide the `X-Request-Id` / trace ID and timestamp; advise checking transaction status via `GET` before retrying to avoid duplicates. |

## Key Operational Notes for Payment Support

- **HTTP Status vs. Payment Status:** A `200 OK` means the API call was processed, not necessarily that the card was charged. Always inspect `status` (`approved` vs. `declined`) and `decline_code` in the JSON body.
- - **Safe Retries:** Never blindly retry `POST /payments` after a `500` error or `504` timeout, as the upstream bank may have already processed the transaction. If the API supports idempotency, use the same `Idempotency-Key` when retrying the same logical operation, following the provider's documentation. An `order_id` identifies the merchant's order but does not automatically prevent duplicate payment requests.
- **Environment Mismatch:** One of the most common causes of `401` and `404` during onboarding is sending `sandbox` credentials to the `production` URL (or vice versa).
