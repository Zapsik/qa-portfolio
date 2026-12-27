# API Testing — Practice Notes

> Portfolio sample based on public practice APIs (e.g. JSONPlaceholder). Not a client project.

## What I check in API testing

- Status codes for success, validation, auth, and not-found cases
- Response body structure, required fields, and data types
- Error messages are clear and do not leak internal details
- Pagination, filtering, and sorting behaviour
- Idempotency and side effects of POST / PUT / DELETE
- Response time stays within agreed limits

## Example checks (JSONPlaceholder)

| # | Request | Expected |
|---|---|---|
| 1 | `GET /posts/1` | `200`, body has `id`, `userId`, `title`, `body` |
| 2 | `GET /posts/99999` | `404` |
| 3 | `POST /posts` with title/body/userId | `201`, response echoes the created fields |
| 4 | `GET /posts?userId=1` | `200`, every item has `userId = 1` |
| 5 | `DELETE /posts/1` | `200` |

Tools I use for this work: Postman, Swagger, browser DevTools, Charles Proxy.
