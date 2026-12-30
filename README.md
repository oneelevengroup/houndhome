# Hound & Home — Website

Boutique dog daycare, boarding, and training in Ararat, VA. Lead-generation
marketing site built to the spec in [`CLAUDE.md`](./CLAUDE.md) (the OEG build brief).

## Stack

- **[Astro](https://astro.build) 4** + **[Tailwind CSS](https://tailwindcss.com) 3** — static, fast, SEO-friendly
- Self-hosted fonts: **Marcellus** (display) + **DM Sans** (body) via `@fontsource`
- **No backend.** Dynamic pieces are third-party embeds (HoneyBook, Calendly, Brevo)
- Deploys on **Vercel** (auto-detects Astro; build `astro build`, output `dist/`)

## Develop

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # outputs dist/
npm run preview  # preview the production build
```

## Project shape

```
src/
  data/        site.ts (NAP + embed URLs), services.ts, faq.ts, testimonials.ts
  components/  Header, Footer, HousePhoto + HouseRow (signature rooflines), ProgramFinder,
               InquiryForm (texts Taylor until HoneyBook is connected),
               EmbedSlot, EmailSignup, CTASection, PageHero, LineIcon
  layouts/     BaseLayout.astro (SEO meta, JSON-LD schema, fonts, reveal)
  pages/       index, about, services/ (+ [program].astro), investment,
               gallery, testimonials, faq, booking, contact, privacy, terms, 404
public/
  assets/brand/  logo + icon  ·  favicons  ·  robots.txt
```

## Before launch — wire these up

All live in **`src/data/site.ts`** unless noted. They are clearly marked and the
UI hides or swaps each piece until it is set, so visitors never see a placeholder.
Placeholder testimonials and Meet the Pack dogs never render: add real quotes
(`placeholder` removed) and real `image` paths and they appear on their own.

### Coming-soon phase (current)

`/` serves the standalone **coming-soon landing** (`src/pages/index.astro`) — no
nav, borzoi loader, Typeform lead capture. The full site is built and lives at
`/home`, `/about`, `/services`, etc. (kept `noindex` on `/home` for now) so we
keep building behind the landing.

- **Lead form:** paste the client's Typeform URL into `site.ts` `embeds.typeform`.
  Until then the landing shows a phone fallback.
- **To launch the full site:** move `src/pages/home.astro` back to
  `src/pages/index.astro` (replacing the landing), revert the `Home` nav href in
  `site.ts` from `/home` to `/`, and remove the `noindex`.

| What | Where | Notes |
|------|-------|-------|
| Typeform lead form (landing) | `site.ts` `embeds.typeform` | Coming-soon capture |
| Domain / canonical URL | `astro.config.mjs` `site`, `site.ts` `url`/`domain` | Once domain is secured (§9) |
| Brand email | `site.ts` `email` | Currently a placeholder |
| Instagram handle | `site.ts` `instagram` | Move from "Taylor Trains Doodles" (§9) |
| HoneyBook inquiry form | `site.ts` `embeds.honeybookInquiry` | Booking step 1 |
| HoneyBook contact form | `site.ts` `embeds.honeybookContact` | Contact page |
| Calendly scheduler | `site.ts` `embeds.calendly` | Booking step 2 |
| Brevo email capture | `site.ts` `embeds.brevoSignup` | Footer + inline offers |
| Real photos | swap into `src/pages/gallery.astro` photos list, `<HousePhoto src="…" />` | Brand shoot pending (§9) |
| Service-area towns | `BaseLayout.astro` schema `areaServed` | Confirm with Taylor (§9) |
| Reversed (cream) logo | header on teal | Post-launch (§9) |
| Privacy / Terms copy | `pages/privacy.astro`, `pages/terms.astro` | OEG to provide |

## Notes for OEG

- Service status is data-driven: flip a program's `status: 'soon'` → `'live'` in
  `src/data/services.ts` to launch daycare/boarding without touching markup.
- Logo assets are raster. Vectorize to SVG post-launch (§2).
- Voice: no em-dashes anywhere (OEG standard); warm, never "alpha."

---
*One Eleven Group · oneelevengroup.net*
