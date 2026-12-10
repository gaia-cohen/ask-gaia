# Ask Gaia · portfolio site

Personal portfolio of Gaia Cohen with a chat agent that answers questions about her from verified facts only.

- Live: https://gaiacohen.netlify.app
- Repo: github.com/gaiacohenn/ask-gaia (Netlify auto-deploys every push to main)
- Talk to Gaia in Hebrew. Write all site copy in English.

## Files
- `index.html` · the whole site in one file: CSS, the KB object, the deterministic TOOLS, the keyword router (Instant mode), SYSTEM and SCHEMAS (Conversational mode), and the GSAP scroll animations (design "E · Agent build", `<html data-v="e">`).
- `netlify/functions/chat.mjs` · Gemini proxy at `/api/chat`. Env var `GEMINI_API_KEY` is set in Netlify. Never print or commit the key.
- `netlify.toml`, `Gaia_Cohen_CV.pdf`, `invoice-demo.mp4` + `invoice-demo.jpg` (demo recording on sample data).
- `favicon.svg` (G monogram), `gaia.webp` (Gaia's cutout photo beside "Why Gaia"), `img/hni-1..6.webp` (Base44 campaign slides carousel, from her LinkedIn carousel PDF).
- The Tal card plays an excerpt of a real Retell test call as text (in the script at the end of `index.html`). The caller's name is changed and the phone number removed; keep it that way.

## Rules for content
- Never invent facts about Gaia. Every claim on the site and in the KB must come from her.
- Never use em dashes anywhere.
- Keep Edikted confidential data off the site: supplier and carrier names, delay percentages, dollar amounts, thresholds, colleagues, internal IDs, the invoice app URL. Charts use illustrative data and say so.
- The shift scheduler is for "a small business with three ice cream shops". Never say family.
- PWR House may be named. Do not show the Wonderful airport assignment.
- Gaia is fast and hungry for work. Never frame her as slow or junior.

## Rules for code
- If you change the KB, TOOLS, SYSTEM or SCHEMAS in `index.html`, copy the same SYSTEM and TOOLS into `netlify/functions/chat.mjs` in the same commit, or the live chat drifts from the page.
- Animations use GSAP 3.12.5 + ScrollTrigger from cdnjs. On touch devices reveals are one-shot (`rise()` with `once:true` and `clearProps`) because iOS Safari leaves stale tiles behind scrubbed transforms. Keep it that way.
- After any layout change check mobile (390px wide): `document.documentElement.scrollWidth` must equal the viewport width.
- Netlify credits are limited: every push is a deploy. Batch changes into one commit and push only when Gaia says so.
