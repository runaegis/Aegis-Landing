# Aegis landing page

Marketing landing page for **Aegis** (https://runaegis.co), the control plane for AI agents in production.

## What this is

One self-contained static file: **`index.html`**. All CSS and JS are inline. There is **no build step and no install** required. It is plain HTML.

## Requirements

- **Nothing to install.** No Node, no npm, no bundler, no framework.
- No backend, no environment variables, no secrets.
- At runtime the page pulls a few assets from CDNs, so it needs internet access:
  - Google Fonts (Geist, Geist Mono) from `fonts.googleapis.com`
  - Brand/tool icons from `cdn.simpleicons.org`

## Run locally

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8090
# then open http://localhost:8090
```

(`npx serve .` works too.)

## Deploy (any static host)

This is a static site. Use these settings on any host:

- **Framework preset:** Other / Static
- **Build command:** none (leave empty)
- **Output / publish directory:** repo root (`.`)

### Vercel
```bash
npx vercel --prod
```
When prompted: framework **Other**, build command **empty**, output directory **`.`**.

### Netlify / Cloudflare Pages / GitHub Pages
Connect the repo (or drag-drop the folder). Publish directory `.`, no build command.

## Links already wired

- Primary CTA "Get started for free" and nav "Start free" / "Sign in" -> `https://app.runaegis.co/`
- "Book a demo" -> `https://cal.com/runaegis/30min`
- Footer "Contact" and email -> `mailto:hello@runaegis.co`

## Known TODO before launch

These footer links are intentional placeholders (`href="#"`) waiting on real URLs:
**Roadmap, Docs, Changelog, System status, Security, About, Careers**, and the social links (**X, GitHub, LinkedIn**). The top-nav **Docs** link also still needs a destination. Point these at real pages before going live.
