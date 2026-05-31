# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Trello Power-Up** that adds a "Duplicate By Hours" button to Trello cards. It is a pure static frontend — no build system, no package manager, no framework. The actual card duplication logic lives in a separate Cloudflare Worker backend at `https://trello-duplicator.will-f86.workers.dev/`.

## Architecture

The Power-Up consists of two HTML files served as static assets:

- **`index.html`** — The Power-Up manifest/connector. Loaded by Trello to register capabilities. Initializes the `card-buttons` capability, which injects the "Duplicate By Hours" button on every card. When clicked, it fetches the card ID via the Trello SDK and opens `trigger.html` as a popup.

- **`trigger.html`** — The popup UI. Reads `cardId` from the URL query string, POSTs it as JSON to the Cloudflare Worker, then displays the response status to the user.

**Data flow:**
```
Trello card button click
  → index.html opens trigger.html popup with ?cardId=<id>
  → trigger.html POSTs { cardId } to Cloudflare Worker
  → Worker handles duplication, returns JSON response
  → trigger.html displays result to user
```

## Development

No build step required. Edit HTML files directly.

To test locally, you need to serve the files over HTTPS (Trello requires HTTPS for Power-Up URLs). Use a tunneling tool such as `ngrok`:

```bash
npx serve .          # or any static server on a local port
ngrok http <port>    # expose via HTTPS tunnel
```

Then register the ngrok URL as the Power-Up connector URL in your Trello Power-Up settings (https://trello.com/power-ups/admin).

## Key Conventions

- The Trello SDK is loaded from `https://p.trellocdn.com/power-up.min.js` — do not bundle or self-host it.
- `index.html` uses `TrelloPowerUp.initialize({...})` for the connector page.
- `trigger.html` uses `TrelloPowerUp.iframe()` to initialise the iframe context (required even if no SDK methods are called).
- The backend Worker URL is hardcoded in `trigger.html`. If the Worker is redeployed to a different URL, update the `fetch(...)` call there.
