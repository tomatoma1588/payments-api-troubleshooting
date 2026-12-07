# Payments API Troubleshooting & Postman Practice

A practical portfolio project focused on REST API testing, HTTP status code analysis, authentication, and troubleshooting common issues in payment integrations.

The project demonstrates basic API testing skills with Postman, automated response validation, and structured technical documentation for simulated payment-related support cases.

> **Disclaimer:** This is an educational portfolio project. All client cases, merchant identifiers, credentials, and payment scenarios are fictional. No real payment systems or customer data are involved.

## Project Objectives

- Practice testing REST APIs using Postman.
- Understand HTTP methods, status codes, headers, and JSON responses.
- Test Basic Authentication and Bearer Token authentication.
- Automate basic API response validation with Postman test scripts.
- Develop a structured approach to investigating common payment integration issues.
- Practice documenting technical findings and communicating with clients in English.

## Repository Structure

```text
payments-api-troubleshooting/
├── README.md
├── postman/
│   ├── api-practice.postman_collection.json
│   └── practice.postman_environment.json
└── docs/
    ├── status-codes-guide.md
    └── client-cases.md
```

## Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Postman | API requests, testing, and response inspection |
| REST API | Practicing HTTP-based client-server communication |
| HTTP | Understanding methods, status codes, and headers |
| JSON | Working with request and response payloads |
| JavaScript | Writing automated Postman test scripts |
| Git & GitHub | Version control and project documentation |

## API Testing

The Postman collection is divided into three sections.

### 1. REST API Basics (CRUD)

Practiced the main HTTP methods using the JSONPlaceholder test API:

| Method | Purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Create a resource |
| PUT | Update a resource |
| DELETE | Delete a resource |

Automated tests validate expected status codes, response body properties, and response time.

**Note:** JSONPlaceholder is a mock API. Write and delete operations return simulated responses and do not persist changes to a real database.

### 2. HTTP Status Codes

Practiced handling common HTTP responses using httpbin:

- `200 OK` — successful request
- `400 Bad Request` — invalid request
- `401 Unauthorized` — missing or invalid authentication
- `403 Forbidden` — request is understood but access is not permitted
- `404 Not Found` — requested resource does not exist
- `429 Too Many Requests` — rate limit exceeded
- `500 Internal Server Error` — server-side error

The collection uses dedicated httpbin status endpoints to test how different HTTP responses appear in Postman.

**Important:** These requests simulate specific HTTP status codes. They do not reproduce the underlying business logic or root cause of each error.

### 3. Authentication

Practiced two common authentication mechanisms:

- **Basic Authentication** — username and password.
- **Bearer Token Authentication** — access token provided in the `Authorization` header.

Test scenarios include valid credentials, incorrect credentials, and missing authorization headers.

## Automated Testing

Postman test scripts are used to validate API responses automatically.

Examples of implemented checks:

- Expected HTTP status code
- Response body structure and required fields
- Response time thresholds
- Successful JSON parsing

Environment variables are used to manage base URLs, test credentials, and request parameters without hardcoding them into every request.

## Payment API Troubleshooting

The `docs/` directory contains two technical documents.

### HTTP Status Codes Guide

A practical reference explaining common HTTP errors, possible causes, investigation steps, and useful diagnostic information.

It covers:

- Authentication and authorization errors
- Invalid requests and missing resources
- Rate limiting
- Server and gateway errors
- Request IDs, timestamps, logs, and other diagnostic details

### Simulated Client Support Cases

Three fictional payment integration scenarios:

1. **401 Authentication Error** — investigating failed payment requests caused by incorrect or mismatched credentials.
2. **Missing Webhook Notification** — investigating a situation where a payment is approved but the merchant does not receive the corresponding webhook.
3. **Duplicate Payment Investigation** — analyzing repeated payment requests and distinguishing duplicate transactions from authorization holds.

Each case includes a problem description, investigation steps, possible causes, and an example of a professional client response in English.

## Key Takeaways

Through this project, I practiced:

- Working with REST API requests and JSON payloads.
- Inspecting HTTP responses and identifying common error categories.
- Configuring authentication in Postman.
- Writing automated API tests using JavaScript.
- Using environment variables to organize API testing.
- Structuring technical investigations based on available evidence.
- Documenting troubleshooting procedures and communicating technical findings in English.

## How to Run

1. Clone or download this repository.
2. Open Postman.
3. Import `postman/api-practice.postman_collection.json`.
4. Import `postman/practice.postman_environment.json`.
5. Select the imported environment.
6. Run the requests individually or execute the full collection.

The project uses public testing services:

- [JSONPlaceholder](https://jsonplaceholder.typicode.com/)
- [httpbin](https://httpbin.org/)

No API keys or real payment credentials are required.

---

**Project type:** Personal portfolio project  
**Focus:** Junior Technical Analyst / Technical Support  
**Status:** Completed
