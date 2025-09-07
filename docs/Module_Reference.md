# Module Reference

This document describes the public functions, classes, and main components of the backend. Module paths are relative to `app/`.

## `main`

- `index() -> str`
  - Returns the `frontend.html` contents.

- `search(payload: dict, request: Request) -> dict`
  - Accepts JSON with `query` and optional `session_id`.
  - Routes intents: search, wishlist actions, chat history, smalltalk, etc.
  - Returns one of: `{ "status": "complete"|"incomplete"|"wishlist"|"chat"|"history", ... }`

- `extract_wishlist_note(text: str) -> str`
  - Extracts quoted note in text like: `... to say "best ramen"`.

- Wishlist helpers:
  - `_render_wishlist() -> str`: HTML snippet of current wishlist
  - `_wishlist_add(sess, name: str, note: str, parsed, user_input) -> dict`
  - `_wishlist_delete(name: str) -> str`
  - `_wishlist_update_note(name: str, note: str) -> str`

- Routes:
  - `GET /` `index()`
  - `POST /search` `search()`
  - `GET /wishlist` `wishlist_html()`
  - `POST /wishlist/confirm/{rid}` `wishlist_confirm()`

Example (programmatic call):
```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)
resp = client.post('/search', json={"query": "Find sushi in New York", "session_id": "test"})
print(resp.json())
```

## `wishlist`

Public functions used by higher layers:

- `add_to_wishlist(restaurant_name: str, note: str = "", user_id="default", cand_id: str | None = None) -> str | dict`
  - Adds a restaurant to the wishlist by name or by candidate id. Returns success message string, or an `{status: 'ambiguous', followup, candidates}` dict if multiple matches.

- `delete_from_wishlist(restaurant_name: str, user_id="default") -> str`
  - Removes a restaurant if present.

- `update_note(restaurant_name: str, new_note: str, user_id="default") -> str`
  - Updates the wishlist note for a restaurant.

- `get_wishlist(user_id="default") -> str`
  - Returns a markdown-like string of current wishlist with links.

- API route:
  - `GET /wishlist` via `router.get("/wishlist") -> view_wishlist()` returns `get_wishlist()`.

Examples:
```python
from app.wishlist import add_to_wishlist, get_wishlist

print(add_to_wishlist("Shake Shack", note="best burgers"))
print(get_wishlist())
```

## `db`

- `coll`: MongoDB collection for restaurants (cached from Yelp). Indexed by `location`, `categories`, `rating`.
- `wishlist_coll`: MongoDB collection for wishlists. Indexed by `restaurant_name`.
- `conversations_coll`: MongoDB collection for conversation logs. Indexed by `timestamp`.

Usage:
```python
from app.db import coll
print(coll.find_one({}))
```

## `cache_utils`

- `load_from_cache(text: str) -> dict | None`
  - Returns cached canonical + intent if present, with in-memory hit stats.

- `save_to_cache(raw_text: str, canonical: str, analysis: str, intent: str) -> None`
  - Appends a JSON line to `intent_cache.jsonl` at the repo root.

Notes:
- Canonicalization normalizes case, punctuation, numbers, and drops stop words.

## `config`

Environment loader. Reads `.env` and exposes:
- `YELP_API_KEY: str | None`
- `MONGO_URI: str`
- `OPENAI_API_KEY: str | None`

## `yelp`

- `search_yelp(q: dict, limit=5) -> list[dict]`
  - Calls Yelp Fusion API with `term` from `q['categories']` and `location` from `q['location']`.
  - Returns list of businesses. Rating filters should be applied locally.

Example:
```python
from app.yelp import search_yelp
results = search_yelp({"categories": "ramen", "location": "Los Angeles"}, limit=3)
print(len(results))
```

## `nlp`

- `classify_query_type(text: str) -> str`
  - Intent classification pipeline: cache → regex → GPT JSON output. Returns label among: `wishlist_add|wishlist_delete|wishlist_update|wishlist_view|search|chat_history|smalltalk|clarification`.

- `extract_name_from_canonical(canonical: str) -> str`
  - Extracts restaurant name from canonical command.

- `parse_nl_query(text: str) -> dict`
  - Returns `{ parsed, missing, followup, original }` by prompting GPT to extract `location`, `categories`, `rating`, `price`.

Example:
```python
from app.nlp import parse_nl_query
print(parse_nl_query("Find sushi in SF"))
```

Implementation notes:
- GPT calls require `OPENAI_API_KEY`.
- If parsing fails, `parse_nl_query` falls back with default missing fields and a friendly follow-up prompt.