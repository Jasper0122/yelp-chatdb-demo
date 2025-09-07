# Frontend Guide

The project ships a minimal HTML/JS UI in `frontend.html` rendered by the backend at `/`.

## Structure
- Chat area (`#chat`) where user/bot messages are appended
- Quick prompts buttons for example queries
- Input form (`#input-form`) with text field and submit button
- Actions section with shortcuts (chat history, view wishlist)

## Interaction Flow

1. User enters text or clicks a quick prompt.
2. `sendMessage(text)` posts to `/search` with JSON: `{ query, session_id }`.
3. Backend responds with a `status` field which determines UI rendering:
   - **complete**: render `summary` text and a list of `results` with images, rating, address, price
   - **wishlist**: render HTML or string message returned by wishlist handlers
   - **incomplete**: render `followup` prompt asking for missing info
   - **chat/history**: render HTML/text for chat or recent history

Snippet:
```javascript
const res = await fetch('/search', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ query: text, session_id: 'test-frontend' }),
});
const data = await res.json();
```

## Wishlist UI

- Wishlist items are rendered as rows with thumbnail, link, and remove button.
- Clicking a remove button issues a new NL request: `remove <name> from my wishlist`, which triggers wishlist intent in the backend.

```javascript
document.addEventListener('click', (e) => {
  if (e.target.classList.contains('remove-btn')) {
    const name = e.target.closest('.wishlist-item')?.querySelector('.wish-link')?.textContent;
    if (name) {
      sendMessage(`remove ${name} from my wishlist`);
    }
  }
});
```

## Running Locally

- Start backend: `uvicorn app.main:app --reload`
- Open `http://127.0.0.1:8000/`

## Tips

- Ensure `.env` contains `OPENAI_API_KEY` and `YELP_API_KEY` for end-to-end functionality.
- MongoDB must be accessible at `MONGO_URI` (defaults to local).