# GROUNDWORK — Success Metrics Framework

**Philosophy:** Metrics are not vanity numbers — they're signals of product-market fit, retention, and monetisation health.

---

## Primary KPIs (Dashboard Metrics)

### 1. Activation Rate
**Definition:** % of signups who connect a bank account within 7 days

**Formula:** (Users who connected bank) / (Total signups) × 100

**Target:** 
- Phase 1 Beta: >50%
- Phase 2 Limited: >45%
- Phase 3 Public: >40% (expect decline as audience broadens)

**Why It Matters:**
- Connecting bank = founder trusting us with data
- If founders don't connect bank, the product has no value
- Low activation = onboarding friction or unclear value prop

**How We Track:**
- Mixpanel event: `bank_connected`
- Cohort analysis: track weekly

**What We Do If It's Low (<50% Phase 1):**
- Quantitative: session recording to see where founders drop
- Qualitative: call 10 dropouts; ask why they didn't connect
- Action: simplify Plaid flow, or add copy explaining trust/security

---

### 2. 7-Day Active Users
**Definition:** % of activated users who log in at least once within 7 days

**Formula:** (Users who logged in days 1–7) / (Activated users) × 100

**Target:**
- Phase 1: >70%
- Phase 2: >70%
- Phase 3: >60%

**Why It Matters:**
- If founders check in after day 1, they're forming a habit
- Low 7-day activity = product doesn't answer their core question

**How We Track:**
- Mixpanel event: `session_started`
- Automatic dashboard alert if drops below 60%

---

### 3. 30-Day Retention
**Definition:** % of day-1 activated users who log in at least once in days 25–30

**Formula:** (Users active in days 25–30) / (Day-1 activated users) × 100

**Target:**
- Phase 1 Beta: >60%
- Phase 2 Limited: >65%
- Phase 3 Public: >60%

**Why It Matters:**
- **Retention = product-market fit signal**
- If 70%+ of founders come back in month 2, the product is sticky
- This is the #1 signal for investor meetings ("retention >70% for first-time founders")

**How We Track:**
- Automated cohort analysis (Mixpanel or custom)
- Weekly reporting

**What We Do If It's Low (<60%):**
- Segment by feature: do scenario users retain better? (If yes, scenario is the hook)
- Exit surveys: "Why did you stop using Groundwork?"
- Iterate on core value prop

---

### 4. NPS (Net Promoter Score)
**Definition:** "How likely are you to recommend Groundwork to a founder friend?" (0–10 scale)

**Formula:** (% promoters [9–10] – % detractors [0–6]) × 100

**Target:**
- Phase 1: >40
- Phase 2: >40
- Phase 3: >45

**Why It Matters:**
- NPS >40 indicates healthy word-of-mouth; founders will recommend you
- Strong signal for viral growth through founder networks
- Captures qualitative satisfaction

**How We Track:**
- In-app pulse survey (monthly)
- Post-session feedback (optional)

**What We Do If It's Low (<35):**
- Call detractors; ask specifically: "What would make you recommend this?"
- Look for pattern (data accuracy? UX friction? missing feature?)
- Fix the pattern

---

### 5. Premium Conversion Rate
**Definition:** % of activated users who upgrade to Premium ($29/month) within 30 days

**Formula:** (Premium subscribers) / (Activated users) × 100

**Target:**
- Phase 2 Limited: >15%
- Phase 3 Public: >18%

**Why It Matters:**
- Direct revenue signal
- If <10% convert, pricing/positioning is wrong (or free tier is too generous)
- If >25% convert, pricing is too low

**How We Track:**
- Stripe data + cohort analysis
- Funnel: free activation → Premium impression → conversion

**What We Do If It's Low (<12%):**
- A/B test upgrade copy ("Unlimited history + team sharing" vs. "Remove uncertainty from your fundraising")
- Check: are free-tier features too generous? (If yes, restrict)
- Call 5 power users; ask why they haven't upgraded

---

### 6. Churn Rate (Monthly)
**Definition:** % of Premium subscribers who cancel in a given month

**Formula:** (Cancelled subscriptions) / (Subscriptions at month start) × 100

**Target:**
- First month: <10% (expect some tire-kickers)
- Months 2–3: <5% (healthy)

**Why It Matters:**
- Low churn = founders get value + stay
- Churn >10% signals the product isn't sticky (founders don't need it)

**How We Track:**
- Stripe webhook: `subscription.cancelled`
- Monthly dashboard

**What We Do If It's High (>8%):**
- Exit surveys for cancellations: "Why are you cancelling?"
- Pattern analysis: do founders churn after landing Series A funding? (Expected — product is for pre-revenue)
- If churn is *before* fundraising, product isn't delivering promised value

---

## Secondary KPIs (Feature Adoption & Engagement)

### 7. Scenario Models Created Per User
**Definition:** Average # of what-if scenarios created per activated user (monthly)

**Target:**
- Phase 2: >0.8 scenarios/user
- Phase 3: >1.2 scenarios/user

**Why It Matters:**
- Scenarios are our differentiation; high adoption = strong moat
- Shows founders are using advanced features, not just the dashboard
- Correlates with Premium conversion (scenario users convert more)

**How We Track:**
- Event: `scenario_created`, `scenario_saved`
- Monthly cohort analysis

---

### 8. Co-founder Dashboard Shares
**Definition:** % of activated users who invite at least one co-founder

**Target:**
- Phase 2: >25%
- Phase 3: >35%

**Why It Matters:**
- Co-founder sharing = team adoption; sticky feature
- Founders who share retain better (team accountability)

**How We Track:**
- Event: `cofounder_invited`, `cofounder_accepted`
- Conversion funnel

---

### 9. Investor Report Generated
**Definition:** % of activated users who generate at least one investor report

**Target:**
- Phase 2: >20%
- Phase 3: >25%

**Why It Matters:**
- Report generation = entering fundraising mode
- Signals product is solving a real investor-prep use case

**How We Track:**
- Event: `report_generated`, `report_exported_pdf`

---

### 10. Session Duration
**Definition:** Average session duration (time spent in app per visit)

**Target:**
- Phase 1: >4 minutes
- Phase 2+: >5 minutes

**Why It Matters:**
- Short sessions = founders check dashboard, bounce (not exploring features)
- Longer sessions = exploration, scenarios, digging into data

**How We Track:**
- Mixpanel session analytics
- Mobile vs. desktop split

---

## Technical KPIs

### 11. Uptime
**Definition:** % of time Groundwork is available and responding (no outages)

**Target:** >99.5%

**Why It Matters:**
- Founders check runway during critical moments (late night, investor calls, hiring decisions)
- If we're down, trust erodes instantly

**How We Track:**
- Monitoring: Datadog / New Relic
- Daily dashboard

**What We Do If It's Low (<99.0%):**
- Post-mortem within 24 hours
- Root cause + fix + prevention plan

---

### 12. Dashboard Load Time (90th Percentile)
**Definition:** Time from page request to financial data visible (seconds)

**Target:** <2 seconds on 4G (90th percentile)

**Why It Matters:**
- Slow dashboard = founders rage-quit
- Financial clarity needs to be instantaneous

**How We Track:**
- Lighthouse / WebPageTest
- Real User Monitoring (RUM)

---

### 13. API Error Rate
**Definition:** % of bank sync requests that fail (Plaid API errors)

**Target:** <1%

**Why It Matters:**
- Failed syncs = stale data = distrust

**How We Track:**
- Plaid webhook logs
- Alert if >0.5%

---

## Cohort Analysis

### Retention by Cohort (Weekly Launch Cohorts)

Track retention separately for each weekly cohort:

| Cohort | Week 1 Activated | 7-day Retention | 30-day Retention | Premium Conv. |
|---|---|---|---|---|
| Beta Week 1 | 15 | 80% | 73% | 27% |
| Beta Week 2 | 18 | 83% | 75% | 29% |
| Beta Week 3 | 12 | 67% | 60% | 17% |
| Beta Week 4 | 20 | 85% | 72% | 24% |

**Why It Matters:**
- Identifies which cohorts are healthier
- Reveals if improvements (UX fixes, new features) lifted retention
- Spots seasonal/timing patterns

---

## Health Check Dashboard (Weekly)

**Every Friday, the team looks at:**

| Metric | Target | Last Week | Trend | Status |
|---|---|---|---|---|
| Activation Rate | >50% | 48% | ↓ | 🟡 Watch |
| 7-day Active | >70% | 71% | → | 🟢 Healthy |
| 30-day Retention | >60% | 62% | ↑ | 🟢 Healthy |
| NPS | >40 | 42 | → | 🟢 Healthy |
| Uptime | >99.5% | 99.8% | → | 🟢 Healthy |
| Premium Conversion | >15% | 16% | ↑ | 🟢 Healthy |
| Churn (Premium) | <5% | 3.2% | ↓ | 🟢 Healthy |

**Red Flags (Immediate Action Needed):**
- Activation rate <40%
- 30-day retention drops >5 percentage points
- NPS drops below 35
- Uptime <99.0%
- Premium churn >10%/month

---

## Metrics by Phase

### Phase 1 Beta (Weeks 1–4)
**North Star:** Does the core product work and keep founders engaged?

| Metric | Target | Why |
|---|---|---|
| Activation (bank connect) | >50% | Proof of trust |
| 7-day activity | >70% | Habit formation |
| NPS | >40 | User satisfaction |
| Uptime | >99.5% | Reliability |

**Go/No-Go Decision:** If 3 of 4 metrics hit, proceed to Phase 2. If not, iterate.

---

### Phase 2 Limited Launch (Weeks 5–8)
**North Star:** Does the accelerator channel work? Is monetisation viable?

| Metric | Target | Why |
|---|---|---|
| 30-day retention | >65% | Sticky product |
| Premium conversion | >15% | Monetisation signal |
| NPS | >40 | Satisfaction maintained |
| Scenario adoption | >0.8 per user | Feature engagement |

**Go/No-Go Decision:** If all 4 metrics hit, proceed to public launch.

---

### Phase 3 Public Launch (Week 9+)
**North Star:** Sustainable growth, retention, and monetisation

| Metric | Target | Why |
|---|---|---|
| Activation rate | >40% | Broader audience = lower % |
| 30-day retention | >60% | Healthy product |
| Premium conversion | >18% | Monetisation at scale |
| NPS | >45 | Viral word-of-mouth |
| Churn (Premium) | <5%/month | Revenue stability |

---

## Metrics We're NOT Tracking (On Purpose)

❌ **DAU (Daily Active Users)** — Founders don't check Groundwork daily; 7-day retention is better signal

❌ **Time-to-Value** — Hard to measure; retention is a better proxy

❌ **Feature Usage %** — We track feature adoption, not usage %; usage % is vanity

❌ **Growth Rate (%) Month-over-Month** — Too early; waiting for PMF before optimizing growth

---

## Metrics Evolution Post-MVP

### Month 3 (July 2026) — CAC & LTV
Once we have paying customers and spending on marketing:

| Metric | Definition |
|---|---|
| CAC (Customer Acquisition Cost) | Total marketing spend / new Premium customers acquired |
| LTV (Lifetime Value) | Average revenue per subscriber × average subscription duration |
| LTV/CAC Ratio | Target: >3:1 (for sustainable growth) |

### Month 6 (September 2026) — Network Effects
- Invitations sent via co-founder sharing
- Viral coefficient: how many users does each founder bring?

---

## Success Criteria: Product-Market Fit Signal

Groundwork achieves PMF when:

✅ **30-day retention >65%** (founders keep coming back)  
✅ **NPS >45** (founders talk about us)  
✅ **Premium conversion >20%** (founders pay for value)  
✅ **Churn <5%/month** (subscribers stay)  
✅ **Scenario adoption >1.5/user** (differentiated feature is sticky)  

If ALL five are true by end of Phase 2, we have PMF and can invest in growth confidently.

---

**Metrics Version:** 1.0  
**Last Updated:** March 24, 2026  
**Next Review:** Weekly during development; monthly post-launch
