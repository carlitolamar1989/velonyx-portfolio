# Velonyx Pricing — v3 (2026-08-16), updated to match the printed flyers 2026-12-11

> **2026-12-11 — flyer match.** The two printed flyers are the source of truth. Changes in this file:
> **Elite after 12 payments is $225/mo** (was $350); the **Founders' Offer is "for our first clients"**
> with **no seat count anywhere**; **order taking** added (Growth: online order taking · Elite: orders by
> phone); prepaid year after year 1 for Elite is $2,250. **Decided 2026-12-11 (Carlos said go ahead;
> the no-change option stands):** the Elite build portion ($149), pay-in-full ($5,200), 3 × $1,734 and
> early payoff (months left × $149) stay exactly as they were. In year one $499 = $149 build + $350 service;
> after 12 payments the Care plan is $225. **The Elite Care plan keeps the monthly AI-made video and the
> 500 phone minutes** (Carlos, 2026-12-11). Stripe: Carlos creates the new $225 Elite service price + link by hand (§6).

**Status:** APPROVED by Carlos 2026-08-16 and LIVE on velonyxsystems.com (homepage #pricing, checkout, financing, JSON-LD), in `core/pricing.ts`, and in the SOW template. Changes from v3 proposal: Founders' Offer applies to **Growth and Elite**; Growth badged "Most popular"; annual 10-for-12 offered after year 1; **No third-party BNPL** — Affirm/Afterpay/Klarna exclude B2B and Stripe has no US B2B pay-later method as of Aug 2026 (Capchase Pay was withdrawn); financing is built in via Stripe: monthly plan, or annual price paid at once or in 3 monthly payments at 0% (Stripe subscription-schedule installments).

## The idea in one line
No big upfront fee. One monthly price for 12 months (the build is spread into it, 0% from Velonyx). After 12 payments the price drops to the service price — or take the system and go, it's yours. Pay the year up front and get two months free.

## 1. Plans

| | **Essentials** | **Growth** (most popular) | **Elite** |
|---|---|---|---|
| **Monthly, months 1–12** | **$129/mo** | **$229/mo** | **$499/mo** |
| — build portion | $59 | $79 | $149 |
| — service portion (year 1 split; for Elite this is the year-one split only; the Care plan after 12 payments is $225, see note at top) | $70 | $150 | $350 |
| **After 12 payments** — the Care plan (or own it and leave) | **$70/mo** | **$150/mo** | **$225/mo** (flyer price, set 2026-12-11; was $350 from 2026-08-16 and $400 before that) |
| **Pay year 1 in full — 2 months free** | **$1,400** (save $148) | **$2,400** (save $348) | **$5,200** (save $788) |
| Cancel early (months 1–12) | remaining build months × $59 | × $79 | × $149 |
| What's in it (flyer wording) | Custom website · AI chat on your website, day and night · books appointments and texts confirmations · portable web app: every conversation in one inbox · take over the conversation, then pass it back to AI · monthly report in plain English · same-day support · 300 AI conversations a month | + AI on text messages · AI on Instagram, Facebook and WhatsApp · **online order taking** · automatic follow-ups · alerts by push, text and email · 1,000 conversations and 1,000 texts a month | + AI answers your phone, day and night · **books appointments and takes orders by phone** · 1 AI-made video every month · 500 phone minutes a month |
| After year 1 | you own it | you own it | you own it |

- **Price lock:** the monthly rate never rises during the first 12 months.
- **Care plan (named 2026-09-11):** the month-13+ service price. Covers hosting, security updates, the AI usage in the plan, same-day support, and improvements. Same-day support is included in every plan from day one.
- **Channel wording (standing rule, 2026-09-11):** customer-facing copy says "Instagram, Facebook, WhatsApp, and text messages" — never "Messenger". WhatsApp is a Growth feature (moved from Elite 2026-09-11).
- **Annual after year 1** (optional): 10 months' price for 12 ($700 / $1,500 / $2,250).
- **Order taking (2026-12-11):** built around each client's business — the ordering flow, the kitchen screen (paid orders only) and the hookup to the client's own payment system are part of that client's build, not a switch in the product. Site and AI wording: "we build it for you" and "we integrate with your payment system".
- **AI Video add-on:** $200/mo, standalone or on any plan (unchanged).
- **Single channel / custom (e.g., WhatsApp only, Facebook only, voice only):** contact Carlos for a quote. Internal floor so the packages stay the better deal: single messaging channel from **$199/mo**, voice-only from **$349/mo**, 12-month term, no ownership transfer on standalone channels. Say on the site: "Most businesses find a full plan is the better deal."

## 2. Ways to pay

1. **Monthly plan (default)** — Velonyx finances the build at 0% into 12 payments. Card on file via Stripe. This is the headline: *no upfront, no interest, own it in a year.*
2. **Pay in full** — 2 months free (~10–13% off). Card, Apple Pay, Google Pay.
3. **Annual in 3 payments** — same 2-months-free price split into three monthly card payments (Essentials 3 × $467 · Growth 3 × $800 · Elite 3 × $1,734), 0% interest, no credit check; implemented as a Stripe subscription that stops after 3 payments (Stripe's own recommended "installment plan" mechanism).

**Why no Affirm/Afterpay/Klarna (verified 2026-08-16):** all three prohibit B2B on Stripe; Stripe's current pay-later list has no US B2B method (Capchase Pay withdrawn; Billie/Mondu/Kriya are EU/UK only); off-Stripe B2B lenders (Credit Key, Resolve, Two) require wholesale volume. Business buyers who want outside financing can use a business credit card (0% intro offers) at checkout — we accept cards + ACH.

## 3. Founders' Offer — for our first clients

**Growth or Elite at half price for six months.** (AI Video perk removed 2026-09-11 — video is Elite-only or the $200/mo add-on.)
- Growth: months 1–6 **$114/mo** (instead of $229) · Elite: months 1–6 **$249/mo** (instead of $499)
- Months 7–12: regular rate ($229 / $499); video optional at $200
- After 12 payments: $150 / $225 — or take ownership
- Value: Growth **$690 off**, Elite **$1,500 off** year 1. Standard 12-month term (build portion $79 / $149 if they leave early).
- In return: a case study + testimonial + logo/portfolio permission, and 30-minute feedback call at month 3.
- Public wording (flyers, 2026-12-11): **"Founders' Offer: for our first clients. Half off your first 6 months."** Never publish or say a seat/spot count — on the site, in the pop-up, or from the AI. If someone asks how many are left, the answer is "it's for our first clients" plus an invitation to book a free consultation. Carlos decides privately who gets it (the Stripe promotion code can still carry its own redemption limit). Essentials is not part of the offer.
- If a founder wants to pay in full: Carlos quotes (suggest $3,900).

## 4. Why these numbers (research, Aug 2026)

- **Market bands:** chat-only tools $39–99/mo; chat + SMS + DMs + booking $99–299/mo (Goodcall $79–249, GoHighLevel ≈$194 with AI Employee, My AI Front Desk $99, Dialzara $99–199); done-for-you with voice $297–997/mo (AgentZap $295–899 + $499 setup, Podium + AI ≈$500–800/mo on annual contracts, WildRun $497–997). Human receptionists $250–2,100/mo. Setup fees are uncommon (Birdeye $500–1,500, AgentZap $499).
- **Ownership:** no competitor transfers ownership — ever. That is the differentiator; keep it in the headline.
- **Annual discount norm:** ~2 months free (GoHighLevel, Podium, most SaaS: 10–20%). We match at 2 months.
- **Financing structure:** amortizing a setup fee into 12 payments with an early-exit balance equal to the unpaid build cost is standard and holds up in California for business customers (Civ. Code §1671(b) — the balance is real cost, not a penalty).
- **Our cost reality (live data):** ~11¢ per AI conversation + text; ~$12/mo fixed per client (database + number). Essentials clears ~$110/mo in year 1 and ~$55 after; Growth ~$200 / ~$130; Elite ~$430 / ~$280 before video time. Healthy at every tier.

## 5. Where this shows up once approved
Homepage `#pricing` (three cards + "ways to pay" strip + founders' callout), `checkout.html`, `financing.html` (Affirm/Afterpay described truthfully), JSON-LD offers, `core/pricing.ts` (buildUsd/monthlyUsd already aligned; add payInFull), SOW template numbers, `terms.html §10` example figures.

## 6. Stripe Payment Links (created by Carlos 2026-08-23; each verified in-browser: product + price)

| Product | Link | Verified | Wired on checkout.html |
|---|---|---|---|
| 1 Essentials — Monthly $129/mo | https://buy.stripe.com/14AdRbbnD7Sy0bs9CGcs80f | ✅ | ✅ `essentials-monthly` |
| 2 Growth — Monthly $229/mo | https://buy.stripe.com/fZu4gB63j7SyaQ6eX0cs80g | ✅ | ✅ `growth-monthly` |
| 3 Elite — Monthly $499/mo | https://buy.stripe.com/8x27sN63jegW9M2dSWcs80h | ✅ | ✅ `elite-monthly` |
| 4 Essentials — Annual at once $1,400 | https://buy.stripe.com/14AaEZ2R7egW3nEbKOcs80j | ✅ | ✅ `essentials-full` |
| 5 Growth — Annual at once $2,400 | https://buy.stripe.com/14A8wR2R78WC8HYbKOcs80k | ✅ | ✅ `growth-full` |
| 6 Elite — Annual at once $5,200 | https://buy.stripe.com/28E6oJajzgp40bseX0cs80l | ✅ | ✅ `elite-full` |
| 7 Essentials — Annual, 3 payments $467/mo ×3 | https://buy.stripe.com/8x26oJ0IZa0G3nEbKOcs80s | ✅ per month (remade 8/23; old …80m deactivated) | ✅ `essentials-full3` |
| 8 Growth — Annual, 3 payments $800/mo ×3 | https://buy.stripe.com/dRm28t4Zf4Gm0bs16acs80t | ✅ per month (remade 8/23; old …80n deactivated) | ✅ `growth-full3` |
| 9 Elite — Annual, 3 payments $1,734/mo ×3 | https://buy.stripe.com/bJe5kF63j1uae2ibKOcs80u | ✅ per month (remade 8/23; old …80o deactivated) | ✅ `elite-full3` |
| 10 AI Video add-on $200/mo | https://buy.stripe.com/9B6dRbdvL3Cif6m16acs80i | ✅ | ✅ `aivideo-sub` |
| 11 Essentials — Service (13+) $70/mo | https://buy.stripe.com/bJedRbajzfl0aQ62aecs80p | ✅ | — (send at month 13) |
| 12 Growth — Service (13+) $150/mo | https://buy.stripe.com/7sYaEZajz7Sy4rI6qucs80q | ✅ (no terms checkbox) | — |
| 13 Elite — Service (13+) **$225/mo** | **NEW LINK PENDING** — Carlos creates the $225 price + link in Stripe (steps given 2026-12-11) and pastes it here. The old link …80r (previous Elite service price) must be turned off. | ⏳ | — |

Status 2026-08-23: limit-3 CONFIRMED by Carlos on links 7–9; old …80m/n/o deactivated; promo codes confirmed ON (Growth/Elite/AI Video); customer portal link ACTIVE: https://billing.stripe.com/p/login/6oU3cx0IZfl0e2i6qucs800 (wired: NEXT_PUBLIC_STRIPE_PORTAL_URL on flagship → portal Settings 'Manage or cancel', + cancel links on checkout/financing). LAST STEP: Carlos creates a restricted Stripe key (Prices/Products/Invoices/Customers: Read · Subscriptions: Write · Webhook Endpoints: Write) and runs scripts/wire-billing.sh. Optional: terms checkbox on links 12–13.
