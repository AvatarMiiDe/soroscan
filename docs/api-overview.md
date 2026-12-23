# API Overview

SoroScan provides a dual-interface API to interact with indexed Soroban data. You can use our REST API for standard CRUD
operations and our GraphQL API for complex, deeply nested queries.

## API Versioning and Compatibility

SoroScan maintains separate REST surfaces for different consumers. New TypeScript SDK-facing endpoints belong under
`/v1`; dashboard-only endpoints stay under `/api/ingest`. Existing unversioned legacy routes are frozen for
compatibility. See [ADR 0009](adrs/0009-api-versioning-v1-and-api-ingest.md) for the decision and its consequences.

| Route set | Consumers | Pagination | Error format |
|---|---|---|---|
| `/api/ingest/*` | Dashboard and Python SDK | Where enabled, page-number DRF envelope: `count`, `next`, `previous`, `results` | Standard DRF errors, typically `detail` or field-keyed validation messages |
| `/v1/*` | TypeScript SDK | Cursor-based `items`, `pageInfo`, and `totalCount` | New endpoints use `code`, `message`, and optional `details`; the TypeScript SDK normalizes API errors to `SoroScanError` |
| Existing unversioned routes | Existing clients and integrations | Existing route-specific behavior | Existing route-specific behavior; frozen |

## REST API

The `/api/ingest/` REST API is used by the dashboard and Python SDK. The `/v1/` REST API is the TypeScript SDK-facing
surface; pagination and error contracts for both are summarized above.

### Base URL

```
https://api.soroscan.io/api/ingest/
```

### Authentication

Most endpoints require an API Key passed in the `Authorization` header:

```
Authorization: Bearer <your-api-key>
```

### Core Resources

- **Contracts**: `/contracts/` — List and manage tracked contracts.
- **Events**: `/events/` — Query contract events with filtering metadata.
- **Webhooks**: `/webhooks/` — Subscribe to real-time event notifications.

---

## GraphQL API

For more advanced use cases, our GraphQL API allows you to fetch exactly the data you need in a single request.

### Endpoint

```
https://api.soroscan.io/graphql/
```

### Sample Query

```graphql
query GetContractWithEvents($id: String!) {
  contract(id: $id) {
    name
    description
    events(first: 10) {
      edges {
        node {
          eventType
          ledger
          txHash
        }
      }
    }
  }
}
```

### Query Complexity Limits

Queries are scored for estimated cost and rejected before execution if they exceed the configured limit — see the
[GraphQL Query Complexity guide](api-reference/graphql-query-complexity.md) for how scoring works and how to stay under
it.

### Evolving the Schema

Adding fields, deprecating fields, renaming types, and versioning strategy for the GraphQL schema are covered in the
[GraphQL Schema Migration Guide](api-reference/graphql-schema-migration.md).

---

## Status Codes

| Code  | Meaning                                                    |
| ----- | ---------------------------------------------------------- |
| `200` | **Success** — Request completed successfully.              |
| `201` | **Created** — Resource successfully created.               |
| `400` | **Bad Request** — Validation error or malformed input.     |
| `401` | **Unauthorized** — Missing or invalid API key.             |
| `404` | **Not Found** — Resource does not exist.                   |
| `429` | **Too Many Requests** — Rate limit exceeded.               |
| `500` | **Server Error** — Internal issue in the SoroScan backend. |

---

## Rate Limiting

By default, the API is limited to:

- **60 requests per minute** for public endpoints.
- **500 requests per minute** for authenticated users.

All throttled endpoints return standard rate-limit headers:

```http
RateLimit-Limit: 500
RateLimit-Remaining: 432
RateLimit-Reset: 1714508459
```

- `RateLimit-Limit`: Total requests allowed in the active window.
- `RateLimit-Remaining`: Requests left in the active window.
- `RateLimit-Reset`: Unix timestamp when the current window resets.

If you need higher limits, please contact us at [support@soroscan.io](mailto:support@soroscan.io).
