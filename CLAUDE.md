# Velonyx Systems — Claude Code Handoff

**Local working tree:** `/Users/apple/Cursor-Claude/`
**GitHub:** [`carlitolamar1989/velonyx-portfolio`](https://github.com/carlitolamar1989/velonyx-portfolio) (default branch: `main`)
**Live site:** `https://velonyxsystems.com` / `https://www.velonyxsystems.com`
**Subdomain (RETIRED 2026-06-16):** `gdk.velonyxsystems.com` is being taken down — the 6 in-site demos (`/demos/*`) replace it. The hero "Explore the Live Demo" button now routes to `/demos/tax/` (Benjamin Lewis). Do not re-link the gdk subdomain.
**Founder/Operator:** Carlos Glover ([admin@velonyxsystems.com](mailto:admin@velonyxsystems.com), (877) 317-8643, San Diego CA)

> **Last updated: 2026-06-13.** This file was significantly rewritten after the June audit
> because the previous version was stale (it still described the $3,000 Founding Member model,
> a Stripe checkout funnel, a hero video, and a `for-barbers.html` page — none of which match
> the current site). If something here disagrees with the code, trust the code and fix this file.

---

## ⚠️ Repo hygiene — local clone drifts behind `origin/main`

Recent site work has been landing through GitHub PRs (#22–#39). The local clone is easy to leave
several commits behind, which means editing stale files. **Always `git pull` before starting work**
and verify `git rev-list --left-right --count main...origin/main` shows `0 0`.

---

## What this site is

A marketing site for **Velonyx Systems**. As of **June 16, 2026** the site is **repositioned** around
an aspirational, worldwide message: the hero is *"The Future of Business Runs on AI."* — eyebrow
*"The businesses that embrace AI win,"* subhead *"A custom AI that works while you do."* The buyer is
**any business owner, anywhere in the world** (no industry/geo targeting); the pitch is empowerment, not
fear. Core promise (flyer wording, Dec 2026): *"We build your website and put AI inside it."* The AI
does **four jobs** — answers calls and messages, books appointments, takes orders, follows up — inside
the apps customers already use (Instagram, Facebook, WhatsApp, text messages, your website, phone).

> **⚠️ Retired framing — do NOT reintroduce:** "Never Miss Another Lead" and all fear/loss language
> ("leads slip," "78% first to respond," "losing money"); home-services / trades targeting (HVAC,
> plumbing, electrical, garage doors, "under a sink/truck" + those keywords + JSON-LD `serviceType`);
> San Diego / local / `geo.*` meta (areaServed is now "Worldwide"). The 6 demo cards (Garage Door
> Kings, etc.) stay — they're intentional cross-industry *examples* that prove the AI works for any business.
>
> **✅ Ownership IS current messaging (corrected 2026-12-11).** "After 12 payments, you own it. The code,
> the data, everything." is printed on the flyers and must stay on the site. An older version of this
> note said the ownership wording was retired — that was stale. Keep it aspirational (what you gain),
> not fear-based (no "stop renting" scare lines).

### 📄 The printed flyers are the source of truth (2026-12-11)
Two flyers are in the field (general Velonyx flyer + food truck flyer). They send people to
velonyxsystems.com and **1-877-317-8643**. The site, the AI and the billing must say what the flyers say.
- **Prices:** Essentials $129 · Growth $229 · Elite $499 a month for 12 payments. No setup fee. After 12
  payments it's yours, or **$70 / $150 / $225** a month and we keep running it. (Elite was $350 before
  2026-12-11 — if you see $350 anywhere, it's stale.)
- **Elite year-one numbers did not change (decided 2026-12-11):** build part $149 a month, pay in full
  $5,200, 3 × $1,734, early payoff = months left × $149. In year one $499 = $149 build + $350 service; the
  Care plan after 12 payments is $225. The "350" inside the SOW's year-one split is correct, not stale.
  **The Elite Care plan ($225) still includes the monthly AI-made video and the 500 phone minutes** (Carlos,
  2026-12-11). The contract pages now say the price after 12 payments is "the Care plan price in your SOW
  (never more than the Service Portion)", and carry an order-taking and payments clause (client is the
  merchant of record; Velonyx is not a payment processor). That wording went live 2026-12-11 on Carlos's
  instruction; it has not been reviewed by a lawyer yet. Before/after: `docs/flyer-match-2026-12-11/HOLD-ITEMS.md`.
- **Founders' Offer:** "for our first clients. Half off your first 6 months." Growth $114, Elite $249 for
  months 1–6. In return: a case study and a testimonial. **Never show a seat/spot count anywhere.**
  Essentials is not part of it. AI video stays Elite-only (or the $200/mo add-on).
- **Order taking:** "Online order taking" is in Growth; Elite adds "Books appointments and takes orders by
  phone"; Essentials has none. Order taking, the kitchen screen and the payment hookup are **built for each
  client** — say "we build it for you" and "we integrate with your payment system"; never imply it is a
  switch that is already on.
- **Food trucks are a campaign, not the company.** Page: `/industries/food-trucks/`. The Carlito's Way demo
  (`/demos/foodtruck/`) is a sample site: English only, no real payment, no kitchen screen — never promise
  the demo does those. Never name or link the private client order-taking demo on the public site.
- **Spanish ("English y español" is on the food truck flyer):** chat and text messages answer in Spanish
  today (tested 2026-12-11). A Spanish-and-English phone line that stays in the caller's language was built
  and tested 2026-12-11 on the private client demo's own phone relay; it is **not in the master platform
  template yet**, so the 877 line still speaks English and offers to continue in Spanish by text. Site copy
  says "we set up your phone line in both languages" (a build step). Don't claim the 877 line speaks
  Spanish until the template has it.
- **This repo is PUBLIC on GitHub.** Never copy files from the private platform projects into it.
- **Word rules:** always "portable web app" (never "PWA"); channels are "Instagram, Facebook, WhatsApp, and
  text messages" (never "Messenger"); the feature is "take over the conversation, then pass it back to AI";
  say "the Elite package" (never "Go Elite"); no company logos for the apps — names as text.

Underneath the message, the actual product is the same **custom platform**: branded website + AI chatbot
+ AI voice agent + lead automation + booking + payments + customer financing + SMS + an owner dashboard.

The site exists to:
1. Capture leads via the floating lead-form widget and route serious prospects to **book a call**.
2. Showcase the 6 in-site live demos under `/demos/*` (the old `gdk.velonyxsystems.com` subdomain is retired).
3. Provide an "in-bio" landing at `/connect/` for QR-code / DM / SMS sharing.

### ✅ Positioning alignment (resolved 2026-06-16)
The old title/meta/JSON-LD vs. body mismatch is **fixed** — the `<title>`, meta description, keywords,
OG/Twitter, and all JSON-LD now carry the unified "The Future of Business Runs on AI" / worldwide /
AI-system message. Next marketing step on Carlos's list: **SEO + organic content** built around this
new positioning (rank for "AI for business / custom AI system," not local/trades terms).

---

## Funnel & pricing (current)

**Funnel = book a free consultation first.** Primary CTAs open the floating lead-form widget
(`data-vx-form-open`) → POSTs a lead. `book.html` is the booking step — an inline **Calendly** embed
(`calendly.com/admin-velonyxsystems/30min`).
- `checkout.html` holds the **live Stripe Payment Links** (monthly, year in full, 3 payments, AI Video).
  The full table of links is in `docs/PRICING-2026-08.md` §6. Carlos creates and changes Stripe by hand —
  **never change anything in Stripe from code or a session.**

**Pricing (three packages — homepage `#pricing`, `checkout.html`, `core/pricing.ts` in the platform):**
**Essentials $129 · Growth $229 · Elite $499 a month for 12 payments, no setup fee.** After 12 payments the
client owns it, or pays **$70 / $150 / $225** a month (the Care plan) and Velonyx keeps running it. Optional
**AI Video add-on $200/mo**. Full detail: `docs/PRICING-2026-08.md`. Retired, stale if seen: "$700 build +
$70/mo", "$1,200 build + $400/mo", Elite "$350", "$3,000 Founding Member", "$197/$347/$497", "first two
clients / 2 seats".

---

## Lead capture plumbing

- **Floating lead-form widget:** `assets/velonyx-lead-form.js`, opened by any `data-vx-form-open` element.
  POSTs to the conversational endpoint `…/form-turn` with a fallback to the leads endpoint:
  `https://jyo775chsk.execute-api.us-east-1.amazonaws.com/leads`.
- **Lead payload shape** (reused by `sms-opt-in.html`): `{ firstName, lastName, phone, email, service, description }`;
  success when the JSON response has `success: true`.
- **Floating AI demo widget:** `assets/velonyx-ai-demo-widget.js` — a self-contained scripted/canned
  conversation that demos the product. No live backend.
- **Orphaned code:** `index.html` still contains the old two-step `bookingForm`/`bookingOverlay` modal +
  `openBooking()`, which is **defined but never called** (superseded by the widget). Safe to remove when
  convenient; left in place for now to avoid risk.

---

## Tech stack

| Layer | Tool | Notes |
|---|---|---|
| Markup | Static HTML5 | No framework, no build step |
| Styling | Vanilla CSS, `:root` custom properties | Inline in `<style>` blocks (homepage `<style>` is large) |
| JS | Vanilla JS | GSAP + ScrollTrigger via CDN (homepage only, deferred) |
| Fonts | Google Fonts — Space Grotesk + DM Sans | Non-blocking preload + onload swap; `<noscript>` fallback |
| Hosting | GitHub Pages | Auto-deploy on push to `main` via `.github/workflows/deploy.yml` (~20–30s) |
| Domain | `velonyxsystems.com` (apex) | CNAME at root; DNS at Namecheap |
| Booking | Calendly inline | `book.html` |
| Payments | Stripe Payment Links | Live on `checkout.html` (table in `docs/PRICING-2026-08.md` §6). Carlos edits Stripe by hand |
| Analytics | GA4 (`G-F838ZEJ22J`) + Meta Pixel (`1486954096175579`) | Gated by CCPA cookie consent (`assets/cookie-consent.js`) |
| Marketing banner | `assets/urgency-banner.js` | Thin fixed top banner. Space is reserved pre-paint (`body.vx-banner-active` + `#vx-banner-reserve` styles) to avoid CLS |

---

## Folder structure (current)

```
Cursor-Claude/                        ← velonyx-portfolio repo
├── index.html                        Homepage (AI lead-capture hero; static AI-helpdesk image bg)
├── checkout.html                     Offer page — CTA books a call (noindex; NOT in sitemap)
├── book.html                         Calendly inline booking (the real conversion step)
├── financing.html                    BNPL explainer — CTAs book a call
├── privacy.html, terms.html, msa.html, sow.html, sms-terms.html, sms-opt-in.html, refund-policy.html
├── 404.html                          Brand-styled 404
├── sitemap.xml, robots.txt, CNAME, favicon.ico, humans.txt, contact.vcf
├── connect/index.html                "Link in bio" landing
├── assets/
│   ├── hero-bg-ai-helpdesk.webp / -1440.webp   Homepage hero background (LCP element)
│   ├── velonyx-lead-form.js          Floating lead-form widget (data-vx-form-open)
│   ├── velonyx-ai-demo-widget.js     Floating scripted AI demo
│   ├── urgency-banner.js             Top marketing banner
│   ├── cookie-consent.js             CCPA banner — gates GA4 + Meta Pixel
│   ├── marketing-config.js           Pixel/GA4 IDs
│   ├── motion/hero-slide-{1,2,3}.{webm,mp4}    Remotion motion clips (3-image story bar; preload=none)
│   ├── hero-slide-{1,2,3}.webp       Posters for the motion clips
│   ├── vs-logo-shield-512.webp       Brand mark (hero/logo). NOTE: vs-logo-shield-clean.png is 404 — don't reference it
│   ├── vs-logo-monogram.{webp,png}   Nav mark
│   ├── gdk-preview.{webp,png}        Homepage portfolio screenshot of gdk.velonyxsystems.com (<picture>, WebP primary)
│   └── velonyx_hero_web.mp4          Old hero video — no longer used on the homepage (kept in repo)
├── demos/garage/                     GDK static demo (live operational demo is on the gdk subdomain)
├── demos/smp/                        Second demo
├── client-demos/, platform/          Legacy / learning-lab (unused on live; see platform/README.md)
├── remotion/                         Remotion workspace for the motion-graphics pipeline
├── docs/                             Audit, perf, decision, and summary docs
├── scripts/refresh-gdk.sh            One-command GDK demo screenshot refresh ("refresh GDK")
└── CLAUDE.md                         This file
```

### Sibling working directories (NOT inside this repo)

| Path | What it is |
|---|---|
| `/Users/apple/Cursor-Claude-trades-template/` | Next.js + Supabase + Stripe + Twilio portal foundation. Deployed at `gdk.velonyxsystems.com`. The `gdk` demo is a **separate codebase** — don't fix gdk bugs by editing this repo. |
| `/Users/apple/Cursor-Claude-external/` | Cloned third-party SDKs (e.g. `notebooklm-py`). |
| `/Users/apple/Cursor-Claude-archive/` | Old Lambda handler backups. |

---

## Guides (SEO content engine, added 2026-08-29)

- Articles live at `/guides/<slug>/`; index at `/guides/`. Written as Markdown in
  `docs/guides-src/NN-slug.md` (front-matter: title/titleHtml/slug/description/subtitle/
  heroLabel/datePublished/readMinutes, plus heroImage/heroAlt/heroW/heroH — site-root path to a
  featured image that becomes the on-page hero, the og:image/twitter:image, and the Article
  schema image; a `## FAQ` section with `### question` blocks becomes FAQPage JSON-LD
  automatically). Build with `node scripts/build-guides.mjs` (needs `npm i marked`), then commit
  BOTH the .md and the generated guides/ HTML **and /llms.txt** (the builder regenerates it — a
  plain-text site overview for AI assistants, llmstxt.org format; deploy.yml copies it).
  Every new article MUST have a heroImage (brand look: deep navy/black, gold, violet, no text
  overlays, landscape ~16:9).
- House rules for new articles: plain English, no fear-framing, no trades targeting, no invented
  statistics, competitor prices only with "as of <month year>, per vendor pricing pages",
  one-line disclosure when Velonyx appears in a comparison. Five cornerstones shipped 2026-08-29
  (cost, do-they-work, vs-answering-service, rent-vs-own, smith-ai-cost).
- FAQPage schema also on ownership.html + financing.html (generated from their markup).

## Compliance & consent

- **CCPA cookie banner** on every public page (`assets/cookie-consent.js`); GA4 + Meta Pixel only fire
  after explicit accept (`localStorage.velonyx_cookie_consent === 'accepted'`).
- **Legal pages** live + linked from every footer: privacy, terms, msa, sow, sms-terms, sms-opt-in, refund-policy.
- **SMS consent:** `sms-opt-in.html` has a non-pre-checked SMS consent checkbox + a separate privacy/terms
  checkbox, and (as of the June audit) the form actually submits to the leads API. Keep STOP/HELP language intact.
- **robots.txt:** allows root; disallows `/platform/portal/`, `/platform/admin/`; points to sitemap.

---

## Common operations

- **Deploy:** push to `main` → GitHub Actions deploys in ~20–30s. Verify `curl -sI https://velonyxsystems.com/`.
- **Refresh the GDK screenshot:** `bash scripts/refresh-gdk.sh` (or say "refresh GDK").
- **Wire the new Stripe links (when Carlos provides them):** set the link as the CTA on `checkout.html`
  (replacing the `/book.html` interim CTA + the "link is being prepared" note), and update any pay CTAs.
- **Sitemap:** keep `checkout.html` OUT of `sitemap.xml` (it's `noindex`). `for-barbers.html` was deleted —
  don't re-add it.

---

## Performance notes

- Mobile is the dominant profile (QR / DM / SMS shares). The legal/utility pages score 85–100.
- **Homepage perf FIXED 2026-08-29** (mobile Lighthouse 45 → 88; LCP 5.4→3.4s, TBT 1,000→80ms,
  SI 14.7→4.5s, CLS 0): (1) `velonyx-live-chat.js` (1.7s of script) now lazy-loads after
  window.load+1.5s or first scroll/touch — do NOT put it back on plain defer; (2) hero is a single
  `<img srcset>` with **no preload tag on purpose** — a preload made Chrome download BOTH size
  candidates (measured); do not re-add one; (3) aurora/particles start paused, `body.vx-anim` added
  after load+1s; (4) video posters are WebP; (5) deploy workflow minifies `home.css` in the artifact
  only (source stays readable). Measure with `npx lighthouse` before/after any perf-touching change.
- See `docs/AUDIT_2026-06-13.md` for the full June audit and `docs/PERF_AUDIT_SWEEP.md` for the May baseline.

---

## Pointers for future sessions

1. `git pull` first (the local clone drifts behind `origin/main`).
2. The flyers are the source of truth for prices and wording (see "The printed flyers are the source
   of truth"). Never change Stripe yourself; give Carlos click-by-click steps instead.
3. **Edit the root files** (`index.html`, etc.) — there's no mirror folder.
4. Follow established perf patterns: WebP-first with `<picture>` fallback, the preload+onload+noscript
   font pattern, defer JS where possible.
5. Be careful with first-paint JS on the homepage (see Performance notes / PR #39).
6. Close every page with the motto **"Your Legacy, Engineered With Precision."**
