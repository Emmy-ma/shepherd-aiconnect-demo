# Shepherd Creative × TensorPass AI Connect

A product-design demo built for Emmanuel Ayomide's TensorPass Product Designer
application: a polished, single-file marketing site for Shepherd Creative with
**TensorPass AI Connect** integrated as a themed popup chat that answers from
the real service list.

Live demo: [project link] *(add after publishing)*
Author: Emmanuel Ayomide, Shepherd Creative, Lagos, Nigeria
GitHub: [GitHub username]

## What this is

AI Connect is TensorPass's open-source SDK
(https://github.com/tensorpass/aiconnect) that runs a site's AI chat on each
visitor's own ChatGPT, Claude or Gemini account through AI Wallet. The site
pays nothing per answer and holds no provider key.

This project shows how a designer integrates it into a real client-style site
without a framework, a build step, or an MCP server.

## Integration (the whole thing)

One element and one script tag, exactly as documented:

```html
<aiconnect-chat variant="popup" data-aic-theme="dark"
  system="You are the assistant for Shepherd Creative..."></aiconnect-chat>

<script src="https://cdn.jsdelivr.net/npm/@tensorpass/aiconnect-elements@0.1/dist/aiconnect-elements.js"
  data-site-key="tpk_..." defer></script>
```

### Add your site key

1. Sign in at https://plan.tensorpass.app/sites and create a key for your
   domain (or run `npx @tensorpass/aiconnect site-key your-domain.example`).
2. Replace `tpk_REPLACE_WITH_YOUR_SITE_KEY` in `index.html` with the public
   `tpk_...` key. It is public by design and belongs in page code.
3. The key works on your domain and on `http://localhost` at any port, so the
   demo runs locally before deployment.
4. To be listed in the TensorPass app's Explore, publish
   `tensorpass-key=tpk_...` at `https://<domain>/.well-known/tensorpass-site.txt`
   or as a `_tensorpass.<domain>` TXT record.

### Grounded answers without a server

A static site can give the chat tools through the element's `tools` property.
This demo registers one tool, `search_services`, backed by the same service
data shown on the page (services, portfolio links, booking link). The system
prompt instructs the assistant to search before recommending, and never to
invent prices, results or testimonials. That keeps the chat honest and turns
it into a guided path to the booking call instead of a generic chatbot.

### Theming

The chat inherits the site's black and gold identity through the documented
`--aic-*` CSS tokens, set on `:root` and repeated under
`[data-aic-theme="dark"]` as the README directs for dark values:

```css
--aic-font: "Inter", system-ui, sans-serif;
--aic-ink: #ffffff;
--aic-surface: #141310;
--aic-border: #3a3320;
--aic-accent: #c9a227;
--aic-accent-ink: #0a0a0a;
```

## Design decisions

- **Popup variant:** help stays one tap away and never competes with the
  primary conversion path (the booking call). A full-page chat would bury
  the offer; an inline panel would fight the hero.
- **The chat is explained, not hidden:** a dedicated section tells visitors
  the assistant answers from the real services, on their own AI account, and
  suggests a first question. First-run education is where most chat widgets
  lose people.
- **Brand continuity:** black background, gold accents, white text
  throughout, including inside the chat via the theme tokens, so the widget
  reads as part of the product, not a third-party bolt-on.
- **Conversion-safe system prompt:** pricing questions route to a booked
  call; the assistant cannot quote numbers it does not have.
- **No invented proof:** portfolio links are the real Shepherd Creative,
  CRM and Shepherd Interiors sites. No testimonials or results are claimed.
- **Accessible, responsive, zero build:** semantic HTML, one file, works on
  any static host (GitHub Pages, Netlify, Cloudflare Pages, Vercel).

## Run it

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Visitors connect an AI account through AI Wallet (browser extension or the
TensorPass app); with a site key, visitors without a wallet can also get
free answers where available, per the SDK documentation.

## Files

- `index.html` — the complete site and integration
- `README.md` — this file
- `tensorpass-reply-draft.md` — draft application reply (not part of the repo)

## Credit

AI Connect SDK by TensorPass, Apache-2.0. Site design and integration by
Emmanuel Ayomide, Shepherd Creative.
