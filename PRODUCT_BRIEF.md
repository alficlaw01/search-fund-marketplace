# Product Brief — Search Fund Marketplace (The Pitch)

## Vision
The infrastructure layer for UK SME generational wealth transfer. A marketplace connecting retiring business owners with search fund operators and roll-up shops — starting simple, evolving into the end-to-end platform for the entire acquisition process.

## The Problem
The UK has 3.5 million SME owners over 55. Most have no succession plan. Meanwhile, a growing community of search fund operators and roll-up shops are desperately hunting for quality deal flow. The platforms connecting them are ancient (Daltons, BusinessesForSale.com), built for trade buyers, and speak none of the language of financial buyers.

Searchers manage their entire process across Gmail, Excel, Dropbox, and WhatsApp. It's chaos. Nobody has built the right tool.

## Phase 1 MVP — The Marketplace
**Goal:** Prove supply (sellers) and demand (buyers) exists. Generate first revenue.

### Core Features
- **Seller listings** — business name, sector, location, revenue, EBITDA, asking price, brief description, contact CTA
- **Searcher profiles** — verified buyers, investment thesis, fund size, sectors of interest
- **Search & filter** — by sector, geography, revenue range, deal size
- **Expression of interest** — searcher contacts seller via platform (not direct email)
- **Searcher subscription** — £200-400/month to access listings and contact sellers
- **Seller listing** — free or low-cost to list

### What's NOT in v1
- Document tooling
- Financing integration
- Legal docs
- Advisor directory
- AI analysis
- Deal room

### Tech Stack
- Next.js frontend
- Supabase (database + auth)
- Stripe (subscriptions)
- Resend (email notifications)
- Vercel (hosting)

### Success Metrics (90 days)
- 20+ active seller listings
- 10+ paying searcher subscribers
- 3+ introductions facilitated
- 1 deal in progress

## Phase 2 — Full Search Fund Platform
- AI-powered CIM analysis (upload a CIM, get instant summary + red flags)
- Deal pipeline management for searchers
- Advisor directory (lawyers, accountants, brokers)
- Document templates (LOI, NDA, term sheets)
- Financing guide + lender directory
- Community forum

## Phase 3 — Infrastructure Layer
- Financing marketplace (GGS applications, debt fund placements)
- Legal document automation
- 1% marketplace fee on closed transactions
- Data business (deal flow analytics, valuation benchmarks)

## Revenue Model
| Phase | Revenue Stream | Est. Monthly |
|-------|---------------|-------------|
| 1 | Searcher subscriptions (£300/month × 50 users) | £15k |
| 2 | Subscriptions + premium features | £50k |
| 3 | Subscriptions + 1% deal fees | £200k+ |

## Go-To-Market
### Seller acquisition
- Partner with mid-tier UK accountancy firms (they have hundreds of retiring SME owner clients)
- LinkedIn outreach to business owners 55+ in target sectors (services, B2B, recurring revenue)
- Business broker partnerships (they want more buyers)
- Content marketing: "Is your business ready to sell?" guides

### Buyer acquisition
- Searchfunder community (largest search fund community globally)
- LBS, IESE, HBS alumni networks (most UK searchers come from these)
- LinkedIn targeting: ex-consultants/bankers 28-40 considering entrepreneurship
- Direct outreach to known UK searchers and roll-up operators

## Pain Points to Solve First
1. Searchers can't find enough quality UK deal flow
2. Sellers don't know search funds exist as a buyer type
3. No platform speaks the language of both sides
4. The process from listing to LOI is entirely manual and fragmented

## Competitive Positioning
"The only marketplace built specifically for financial buyers acquiring UK SMEs."

## Founding Story
Jason Bennett, PE analyst at Clayton, Dubilier & Rice, built this because he saw the fragmentation firsthand. The tool he wished existed.

## Technical Architecture (v1)
```
Frontend: Next.js + Tailwind (Vercel)
Database: Supabase (PostgreSQL)
Auth: Supabase Auth
Payments: Stripe
Email: Resend
File storage: Supabase Storage (for listing documents)
```

## Team
- Jason Bennett — CEO/Founder
- Alfi — CTO/Orchestrator
- Benito — Backend Engineer
- Pixel (TBD) — Frontend Engineer
- Scout — Commercial Intelligence
