# Villa Vick's: website and digital menu

Responsive website for **Villa Vick's**, a burger, pizza and grill restaurant in Itapecuru-Mirim (Maranhão, Brazil), with the full menu, a table-side digital menu and direct WhatsApp contact.

**[View live](https://villa-vicks.joaomarcelo7730.workers.dev)** · [Leia em português](README.pt-BR.md)

**Stack:** React 19 · TypeScript · Vite 8 · Tailwind CSS 4 · GSAP · Cloudflare Workers (static assets)

The site content is in Brazilian Portuguese, since it serves local customers.

## What the site delivers

- **Animated intro:** a kraft-paper tear reveals the brand, with smooth scrolling.
- **Full menu:** 66 dishes (burgers, pizzas and grill) with photos.
- **Table digital menu:** a standalone page generated at build time, meant to be opened by QR code in the dining room.
- **Static map:** OpenStreetMap tiles recolored to the brand palette and served as a WebP image (about 50 KB) instead of an embedded map.
- **WhatsApp per section:** links with a pre-filled message for burgers, pizzas and grill.
- **Mobile first:** designed for the Instagram and WhatsApp in-app browsers, with touch-optimized controls.
- **Local SEO:** `sitemap.xml`, `robots.txt`, `404.html`, `LocalBusiness` schema (JSON-LD) and Open Graph tags.

## Engineering decisions

**Stable viewport height.** The mobile address bar shows and hides and makes the page "jump". `src/lib/stable-vh.ts` records the smallest and largest heights seen and exposes the CSS variables `--vh` and `--svh`, respecting `prefers-reduced-motion`.

**Map as an image.** `scripts/build-map.mjs` downloads the tiles, recolors them to the brand palette and outputs WebP. It loads with no third-party requests and works offline; clicking opens directions in Google Maps.

**Build-time pages.** `scripts/build-cardapio.mjs` generates the table-menu HTML and `scripts/finalize-dist.mjs` produces `robots.txt`, `sitemap.xml` and `404.html`, so the deployed site is 100% static.

## Running locally

```bash
npm install
npm run dev          # dev server at http://localhost:5173
npm run typecheck    # type checking
npm run build        # types, build, SEO files and table menu
npm run preview      # build + local Cloudflare server (wrangler dev)
npm run deploy       # build + deploy
```

## Structure

```
src/
  components/    Header, HeroIntro, Sections, MenuShowcase, MobileOrderBar, MapEmbed...
  lib/           stable-vh, whatsapp, menu-store, scroll-to, gsap...
  data/          menu, contacts and metadata (site.ts)
  hooks/
  index.css      custom properties and animations
scripts/
  build-map.mjs          map images (OpenStreetMap to WebP)
  build-cardapio.mjs     digital menu HTML page
  build-assets.mjs       image optimization
  finalize-dist.mjs      robots.txt, sitemap and 404.html
docs/                    local SEO analysis
```

## Development with AI agents

The project was built with coding agents (Claude Code). The repository keeps what guides the agent: UI design, local SEO and web performance skills in `.agents/skills` and `.claude/skills` (versions pinned in `skills-lock.json`), plus the local SEO analysis in `docs/`. The loop is: define behavior and content, let the agent implement, then verify with `npm run typecheck`, `npm run build` and in the browser before deploying.

## Credits

Portfolio project by [João Marcelo](https://github.com/jmarcelosn1): websites for local businesses.
