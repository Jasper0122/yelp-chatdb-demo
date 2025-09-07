---
title: REST API Reference
description: Endpoints for Yelp ChatDB FastAPI backend with examples
---

# REST API Reference

Base URL: `http://localhost:8000`

All responses are JSON unless otherwise noted.

## GET `/`
Returns the HTML frontend.

- Response: `text/html`

Example:
```bash
curl -s http://localhost:8000 | head -n 20
```

## POST `/search`
Execute a natural language query. Supports restaurant search and wishlist operations via intent detection.

- Request body (JSON):
  - `query` (string, required): User's natural language input
  - `session_id` (string, optional): Correlates conversation context

Possible responses (status):
- `complete`: Search completed with `results` and `summary`
- `incomplete`: Missing fields; contains `followup` question
- `wishlist`: Wishlist message/HTML
- `chat` | `history`: Simple message/HTML

Example: basic search
```bash
curl -s -X POST http://localhost:8000/search \
  -H 'Content-Type: application/json' \
  -d '{"query":"Find sushi in New York","session_id":"demo-1"}' | jq .
```

Example: wishlist add
```bash
curl -s -X POST http://localhost:8000/search \
  -H 'Content-Type: application/json' \
  -d '{"query":"add Shake Shack to my wishlist","session_id":"demo-1"}' | jq .
```

Notes:
- When intent is `search`, results may come from MongoDB cache first; otherwise the Yelp API is used as a fallback and cached.
- When fields like `location` or `categories` are missing, the API returns `status: "incomplete"` with a `followup` prompt.

## GET `/wishlist`
Returns the wishlist HTML snippet for rendering in the UI.

- Response: `text/html`

Example:
```bash
curl -s http://localhost:8000/wishlist
```

## POST `/wishlist/confirm/{rid}`
Confirms adding a candidate restaurant to the wishlist (when multiple matches were found).

- Path params:
  - `rid` (string): Restaurant ObjectId

- Response (JSON):
  - `msg` (string)

Example:
```bash
curl -s -X POST http://localhost:8000/wishlist/confirm/665f7a9b2f0b5a5b9b6a1234 | jq .
```

### Response Schemas (illustrative)

`/search` (status: complete)
```json
{
  "status": "complete",
  "source": "mongo|yelp",
  "summary": "string",
  "results": [
    {
      "_id": "string",
      "name": "string",
      "rating": 4.5,
      "address": "string",
      "price": "$$",
      "img": "https://...",
      "url": "https://...",
      "lat": 34.05,
      "lng": -118.24
    }
  ]
}
```

`/search` (status: incomplete)
```json
{
  "status": "incomplete",
  "followup": "Which city are you looking in?"
}
```

`/search` (status: wishlist)
```json
{
  "status": "wishlist",
  "msg": "✅ Foo added to your wishlist."
}
```

