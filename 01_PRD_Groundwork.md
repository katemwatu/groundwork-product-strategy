# GROUNDWORK — Product Requirements Document
## Financial Clarity for Pre-Revenue Founders

**Version:** 1.0  
**Date:** March 2026  
**Status:** Go-to-Market Ready  

---

## Executive Summary

**Groundwork** is a financial management platform purpose-built for pre-revenue founders navigating the most uncertain phase of startup life. It consolidates fragmented financial data (runway, burn rate, funding needs), provides clarity on cash position in real-time, and answers the question founders ask most: *"How long do we have?"*

Distributed through accelerators, VC networks, and founder communities, Groundwork becomes the financial operating system for the pre-revenue ecosystem — turning anxiety into data-driven clarity.

**Target Market:** Pre-revenue founders (0–12 months post-founding)  
**Go-to-Market:** Accelerators, VC firms, founder networks  
**Business Model:** B2B SaaS (sold to accelerators/VCs as founder benefit; freemium for individual founders)  

---

## Problem Statement

### Founder Pain Points

**1. Runway Opacity**
Founders have a rough sense of their cash burn but no single source of truth. Runway calculations happen in scattered spreadsheets, mental math, and late-night anxiety spirals. The answer to "how long do we have?" changes depending on who you ask and when.

**2. Fragmented Financial Data**
Financial information lives across multiple sources: bank accounts, investor spreadsheets, expense tracking apps, credit cards. No unified view. Founders waste time aggregating data instead of thinking strategically.

**3. Fundraising Readiness Blindness**
Most founders don't know when they're actually fundraising-ready. They lack visibility into what numbers investors will ask about and how to track them proactively. By the time they need the data, it's too late.

**4. Burn Rate Invisibility**
Monthly burn varies wildly (hiring, marketing, unexpected costs). Founders don't have predictive visibility into burn trajectory. They can't answer: "If we hire this person, when does our runway shrink to 3 months?"

**5. Co-founder Financial Misalignment**
No shared financial dashboard means co-founders operate with different mental models of the company's financial health. This breeds stress and conflict at exactly the moment founders need alignment most.

### Market Opportunity

**Size:** ~500K pre-revenue founders globally in active accelerators and VC-backed cohorts  
**Willingness to pay:** Founders value clarity over cost at this stage; accelerators pay for founder value-add  
**Competitive gap:** Existing fintech solutions (Wave, Stripe) are built for stable, revenue-generating businesses. They don't address the pre-revenue founder's core anxiety: runway and cash survival.

---

## Product Vision

**Tagline:** "Financial clarity when it matters most."

**Core Promise:** Groundwork gives pre-revenue founders one source of truth for their financial health — showing them exactly how long they have, how fast they're burning, and what decisions move that needle. No spreadsheets. No guessing. Shared clarity with co-founders.

**Primary Use Cases:**
1. Check runway at a glance (dashboard landing page)
2. Model "what-if" scenarios (hiring, spending changes)
3. Prepare for investor conversations with clean financial narratives
4. Share financial health with co-founders in real-time

---

## Key Features (MVP)

### 1. Financial Snapshot Dashboard
**What it does:** Single screen showing the four numbers founders care about most:
- Current cash position (bank + unclaimed funding)
- Monthly burn rate (7-day, 30-day, 90-day rolling average)
- Runway in months (cash / average monthly burn)
- Funding target vs. raised to date

**Why it matters:** Founders can answer "how long do we have?" in 5 seconds instead of 5 hours of spreadsheet work.

**Acceptance Criteria:**
- Bank connections sync automatically (Plaid integration)
- Burn rate calculates automatically from transaction categorisation
- Runway updates in real-time as data changes
- Dashboard loads in <2 seconds on mobile and desktop

### 2. Transaction Categorisation & Insights
**What it does:** 
- Auto-categorise business transactions (salary, software, marketing, infrastructure, legal/admin, other)
- Manual override for edge cases
- Spending breakdown by category (pie chart, trend over time)
- Flag unusual spending patterns

**Why it matters:** Burn rate is meaningless without visibility into *where* money is actually going. Founders need to see which cost drivers are killing them.

**Acceptance Criteria:**
- 90%+ automatic categorisation accuracy on common business expenses
- Users can manually recategorise transactions
- Category breakdown shows YTD and MoM comparison
- Anomaly alerts trigger if spending in any category jumps >40% MoM

### 3. What-If Scenario Modelling
**What it does:**
- "If I hire this person at $X salary, my runway shrinks to Y months"
- "If I cut marketing spend by 30%, runway extends by Z weeks"
- Model hiring, spending changes, or revenue assumptions (even conservative estimates)
- Compare multiple scenarios side-by-side

**Why it matters:** Founders make decisions in a vacuum without seeing financial consequences. Scenario modelling makes trade-offs visible and defensible to co-founders and investors.

**Acceptance Criteria:**
- Users can model hiring scenarios (salary, benefits, payroll tax)
- Users can model spending changes (by category or line item)
- Runway impact shows immediately
- Users can save and compare up to 5 scenarios
- Scenarios can be shared with co-founders via link

### 4. Co-founder Financial Dashboard
**What it does:**
- Shared, read-only financial view for co-founders and key stakeholders
- Each viewer can see the core dashboard but cannot edit data
- Audit trail: who viewed it, when, what questions they asked
- Optional: co-founders can add notes/questions directly on the dashboard

**Why it matters:** Removes financial anxiety from co-founder relationships. Shared clarity = aligned decisions.

**Acceptance Criteria:**
- Primary founder can invite co-founders via email
- Co-founders see real-time data (synced within 2 hours of bank transaction)
- Permissions are granular (view-only by default; optional comment access)
- Share link includes permission level and expiration date option

### 5. Investor Readiness Report
**What it does:**
- Auto-generates a clean, one-page financial narrative:
  - Cash position and runway
  - Burn trajectory (is it accelerating or improving?)
  - Use of funds (where is the money going?)
  - Fundraising needs (how much longer can you run; what's the ask?)
- Export as PDF or share via link
- Tracks version history (when reports were generated, what changed)

**Why it matters:** Founders spend hours prepping investor meetings. This report answers 80% of the financial questions investors will ask before the meeting even starts.

**Acceptance Criteria:**
- Report generates in <10 seconds
- PDF export is clean, branded, printable
- Report includes 90-day and 180-day runway projections
- Users can annotate/add narrative context to the report
- Report version history is timestamped

### 6. Bank Connection & Data Privacy
**What it does:**
- Secure OAuth connection via Plaid (read-only access to transactions)
- No passwords stored; Plaid handles authentication
- Clear data privacy policy: Groundwork reads transaction data but doesn't store it longer than 90 days for ML purposes
- GDPR and SOC 2 compliant

**Why it matters:** Founders need to trust Groundwork with their most sensitive financial data. Security and transparency are non-negotiable.

**Acceptance Criteria:**
- Plaid OAuth flow completes in <30 seconds
- Users can disconnect bank access at any time
- Data is encrypted in transit and at rest
- No transaction data is shared with third parties
- Privacy policy is clear and non-legal-ese

---

## Out of Scope (MVP)

- Accounting software integration (Wave, Xero) — Phase 2
- Expense forecasting based on historical patterns — Phase 2
- Automated monthly emails/alerts — Phase 1.1
- Mobile app (web-responsive only for MVP) — Phase 2
- Investor profile matching or outreach — Phase 3
- Tax filing or bookkeeping features — Post-MVP

---

## Success Metrics (First 90 Days Post-Launch)

| Category | Metric | Target | Why It Matters |
|---|---|---|---|
| **Adoption** | Accelerators integrated | 5+ | Proof of B2B distribution channel |
| **Adoption** | Founders activated (unique logins) | 500+ | Volume proof; word-of-mouth indicator |
| **Engagement** | Weekly active users | 40%+ of registered | Habit formation / stickiness |
| **Engagement** | Avg. session duration | >5 min | Showing founders stay, not just bounce |
| **Engagement** | Scenario models created | 1.5+ per founder | Use of advanced features |
| **Retention** | 30-day retention rate | >65% | Natural cohort retention |
| **Satisfaction** | NPS (Net Promoter Score) | >40 | Founder satisfaction; strong enough to recommend |
| **Product** | Bank sync success rate | >95% | Plaid connection reliability |
| **Product** | Uptime | >99.5% | Availability (founders check during decision moments) |

---

## Phased Rollout

### Phase 1: Closed Beta (Weeks 1–4)
- 50 founders from partner accelerators
- Focus: Financial Snapshot, Transaction Categorisation, Bank Sync
- Feedback: Is the core value proposition clear? Does the math work?
- Gate: >4.0/5.0 NPS and zero critical security issues

### Phase 2: Limited Launch (Weeks 5–8)
- 250 founders across 10 accelerators
- Add: What-If Scenarios, Co-founder Dashboard
- Feedback: Do teams use it together? Are scenarios saving them time?
- Gate: >60% 7-day retention and >40% NPS

### Phase 3: Public Launch (Week 9+)
- Open to all founders
- Add: Investor Readiness Report
- Distribution: Accelerator partnerships, founder communities, content

---

## Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| **Data security breach** | Existential; founders won't share financial data if not fully trusted | SOC 2 Type II certification before public launch; penetration testing; clear privacy policy; zero-knowledge architecture where possible |
| **Bank sync failures** (Plaid outage) | Founders can't access fresh data during critical moments | Fallback manual upload option; offline dashboard shows cached data; SLA monitoring with Plaid |
| **Burn rate calculation errors** | If the core metric is wrong, everything breaks | Triple-check categorisation logic; invite 5 CFO advisors to validate calculations; automated tests for edge cases (multi-currency, transfers, dividends) |
| **Low adoption through accelerators** | B2B distribution channel fails | Lock in partnerships early; build customizable branding for accelerators; measure adoption metrics per accelerator to identify what works |
| **Founder churn post-funding** | Founders leave platform once they have revenue | Design an upgrade path to early-revenue features; offer integration with Wave/Xero for seamless graduation |

---

## Go-to-Market Strategy

### Channel 1: Accelerator Partnerships
- Partner with 5–10 accelerators (Y Combinator, Techstars, 500 Global, local EU accelerators)
- Offer white-label dashboard or co-branded version
- Provide financial literacy content for accelerator curriculum
- Track activation and retention per accelerator

### Channel 2: VC Network Distribution
- Partner with VC firms to offer Groundwork as a founder benefit for portfolio companies
- VCs can track portfolio financial health aggregate (anonymised)
- Investors see early warning signals (excessive burn, runway risk)

### Channel 3: Founder Communities
- Launch with Product Hunt
- Content marketing: "Financial clarity for pre-revenue founders" (blog, Twitter, LinkedIn)
- Referral program: Founders who invite co-founders/friends get extended trial

---

## Pricing Model (90-Day Strategy)

**MVP Launch:** Freemium
- **Free Tier:** Financial Snapshot + Transaction Categorisation (bank sync limited to 3 months history)
- **Paid Tier ($29/month):** Unlimited history + Scenario Modelling + Co-founder Sharing + Investor Report

**Rationale:** Freemium removes friction for discovery; paid tier captures power users and teams that need advanced features.

**Alternative (Post-MVP):** Accelerators pay per-founder seat (~$50–100/month bulk licensing). Individual founders remain free/freemium.

---

## Success Definition (Post-MVP)

Groundwork has succeeded if:
1. ✅ Founders default to Groundwork when they need to answer "how long do we have?"
2. ✅ Accelerators bundle it as part of their founder programme
3. ✅ Co-founders reference the dashboard in team meetings ("The runway dashboard says...")
4. ✅ Investors ask founders: "Did you model this in Groundwork?"
5. ✅ >50% of early users upgrade to paid tier or share with co-founder (network effect)

---

**Approved by:** [Product Owner]  
**Next review:** Week 8 (beta feedback incorporation)
