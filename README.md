# Gaia Cohen - portfolio site (Ask Gaia)

Live: https://gaiacohen.netlify.app (Netlify project connected to github.com/gaiacohenn/ask-gaia)

Static page (`index.html`) plus one Netlify Function (`netlify/functions/chat.mjs`) that proxies the chat to the Gemini API.

## Environment variables (Netlify -> Site configuration -> Environment variables)
- `GEMINI_API_KEY` - required. From https://aistudio.google.com/apikey
- `GEMINI_MODEL` - optional. Defaults to `gemini-3.5-flash-lite` (free tier: 15 requests/min, 500/day on this project), falling back to `gemini-3.1-flash-lite`.
- `ALLOWED_ORIGIN` - optional, `https://gaiacohen.netlify.app`. Blocks calls from other sites.

## How it behaves
- If the function is configured, the chat opens in Conversational mode (Gemini picks the tools; the tools, which run in the browser, own the facts).
- If the key is missing or the free quota is used up, it falls back to Instant mode automatically.

## Updating the content
Edit the `KB` object in `index.html`, then push to GitHub; Netlify redeploys automatically.
If you change tools, the prompt or tool descriptions, update `SYSTEM` and `TOOLS` in `chat.mjs` too.
