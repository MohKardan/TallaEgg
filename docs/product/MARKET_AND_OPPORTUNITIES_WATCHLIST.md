# Market, Competitor & Startup Opportunities Watchlist

Living reference for tracking:
1. **Startup credits, developer free tiers, and founder programs** relevant to TallaEgg's stack (`.NET 9`, SQL Server, Telegram Bot, future Web/Mobile clients, AI tooling).
2. **Competitors and market/regulatory movements** in Iranian digital gold trading and global RWA/tokenized gold.

> **Scope note:** This document is a tracking and research index, not a product decision or commitment. Product direction remains governed by [`DIRECTION.md`](DIRECTION.md) and [`docs/decisions/`](../decisions/README.md).

---

## 1. Startup Opportunities & Credits Watchlist

### 1.1 Practical Free Tiers for Individual / MVP Stage

When operating without a registered company or external investor, **Developer Free Tiers** are the most realistic starting point:

| Service | Tier / Allowance | Key Notes & Constraints |
|---|---|---|
| **Cloudflare Free & Workers AI** | Free tier + `10,000 Neurons/day` | No company registration required. Note: as of Dec 2026, Startup Program credits no longer cover Workers AI for new users, but the standalone free tier remains. |
| **GroqCloud** | Free API tier (rate-limited) | Fast LLM inference; no company or investor intro required. |
| **OpenRouter** | Free models via personal account | Access to multiple free LLM endpoints; per-model terms apply. |
| **GitHub Free / Pages** | Free tier | Source hosting, Actions minutes, static hosting. |

> **Sanctions & regional compliance note:** Most US-based cloud and AI providers enforce export-control and regional restrictions for Iran-based operations. Always verify current terms of service before relying on any provider for production workloads.

### 1.2 Self-Serve Startup Credit Programs (No Investor Intro Required)

These programs accept direct applications without a VC/accelerator referral, though most require a registered private company, an active domain, and a supported jurisdiction:

| Program | Max Credit / Benefit | Main Requirements |
|---|---|---|
| **Cloudflare for Startups** | Up to `$10,000` (1 year, entry tier) | Bootstrapped, `< $1M` raised, active product/domain |
| **Microsoft for Startups Founders Hub** | Up to `$150,000` Azure + OpenAI/GitHub | Private for-profit company in an Azure-supported region (high stack fit for `.NET 9` + SQL Server) |
| **Google for Startups Cloud Program (Start)** | Up to `$2,000` (Scale: up to `$200k`–`$350k` AI Track) | Active MVP, custom domain email, supported GCP region |
| **AWS Activate Founders** | `$1,000`–`$5,000` (Portfolio: up to `$200k`) | Self-funded, active company website, paid AWS billing plan |
| **Notion for Startups** | 1–3 months free (Business + Notion AI) | New non-paying customer |
| **JetBrains for Startups** | 50% off up to 10 IDE licenses (up to 5 years) | Private company `< 5` years old, verifiable online presence |
| **Sentry for Startups** | Up to `$5,000` | `< 2` years old, `< $5M` VC funding, new paid customer |
| **NVIDIA Inception** | Tech support, hardware discounts, partner cloud credits | No equity required |

### 1.3 Curated GitHub Sources to Monitor

- `tayyabakmal1/free-startup-credits`
- `Awesome-llms-labs/awesome-startup-credits`
- `eferrares/awesome-startup-resources`
- `marietta-a/Opportunities-for-Tech-Founders`
- `doanbactam/awesome-builder-programs`
- `yumaheymans/startupperks-open-dataset`
- `CreditVault/creditvault`
- `mnfst/awesome-free-llm-apis`
- `ClawLabsAI/free-ai-models`

### 1.4 Startup Ecosystems, Accelerators & VC Resources to Monitor

- **Andreessen Horowitz (a16z):** `https://a16z.com/` — Market theses, fintech/RWA trends, and founder programs.
- **Y Combinator (YC):** `https://www.ycombinator.com/` — Startup School, Request for Startups (RFS), batch trends, and accelerator deals.
- **The Residency:** `https://www.livetheresidency.com/` — Founder residency, builder community, and early-stage opportunities.

### 1.5 Deal & Offer Channels

- **Tools Deals Hub (Telegram):** `https://t.me/toolsdealshub` — SaaS, AI, and developer tool deals/offers.

---

## 2. Competitors & Market Watchlist

The full 90-competitor baseline across 10 categories is documented in [`docs/business/business-proposal-v1.6.0.md`](../business/business-proposal-v1.6.0.md#L431-L592). Below is the active operational watchlist.

### 2.1 Direct Iranian Digital Gold Competitors

| Competitor | Positioning & Key Features | Signals to Watch |
|---|---|---|
| **MelliGold (ملی‌گلد)** | Physical gold backing, cooperation with Bank Kargoshaei, ~0.5% fee, Enamad & guild licenses | Fee/spread changes, physical delivery thresholds |
| **Talasea (طلاسی)** | Micro-investing, "Zarbin" market analytics, **installment/credit gold purchase** via lendtech partners, early Central Bank Nazer connection | Credit/BNPL partnerships, user acquisition campaigns |
| **Daric (داریک)** | "Smart precious metals warehouse", Ministry of Industry (MIMT) sandbox, custodial storage at Bank Kargoshaei, ~0.5% base fee, Central Bank Nazer | Sandbox graduation, silver/other metals expansion |
| **Technogold (تکنوگلد)** (`https://technogold.gold/`) | 24/7 online molten gold trading, tiered fee structure by user level | App UX updates, tiered pricing changes |
| **WallGold (وال‌گلد)** | Online molten gold trading platform | Pricing, liquidity, marketing |
| **Other Domestic Players & Tech Providers** | Milli (میلی), Talaeen (طلاین), Goldika (گلدیکا), Zarinex/Zarminex, Hamrah Gold, DigiGold, Bank Mellat/Refah gold apps, Gold ETFs (Agah, Mofid), Goldefi (`https://goldefi.ir`), Goldab (`https://goldab.ir/`), AramGold (`https://aramgold.ir/`), ZarPlus (`https://zar.plus/`), TalaMoein (`https://www.talamoein.com/`), VeysiGold (`https://veysigold.ir/`), Zarwan (`https://zarwan.ir/`), ParsianSoftGroup (`https://parsiansoftgroup.com/`) | Consolidation, bank-backed entrants, ETF inflows, software/infra providers |

### 2.2 Key Market & Regulatory Signals to Track

1. **Central Bank "Nazer" System (سامانه ناظر بانک مرکزی):** Real-time reserve/liability matching to prevent fractional/unbacked selling. Track which competitors connect and how it affects user trust.
2. **Fee vs. Spread Models:** Most domestic platforms charge ~0.5% explicit fee; TallaEgg currently uses zero commission with spread revenue ([decision 002](../decisions/002-commission-is-zero-revenue-is-the-spread.md), [DIRECTION.md](DIRECTION.md)).
3. **National Internet Resilience:** Telegram-only bots fail during international internet disruptions; track when competitors' web/mobile apps gain advantage (see [`ROADMAP.md`](../architecture/ROADMAP.md)).
4. **Global RWA & Tokenized Gold Benchmarks:** `PAXG` (Paxos Gold), `XAUt` (Tether Gold), `Ondo Finance`, `Securitize` for long-term product and custody patterns.
