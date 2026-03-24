# GROUNDWORK — Release Plan & Roadmap

**Timeline:** 16 weeks to public launch  
**Target Launch:** Week of June 9, 2026  

---

## Phase 1: Closed Beta (Weeks 1–4) | April 2026

**Goal:** Validate core product with 50 hand-picked founders from partner accelerators

### Inclusions
- Financial Snapshot Dashboard
- Bank Connection (Plaid)
- Transaction Categorisation
- Co-founder Sharing (read-only)
- Basic What-If Scenarios (hiring & spending only)

### Exclusions
- Investor Report (Phase 2)
- Revenue Modelling (Phase 1.1)
- Audit Trail (Phase 1.1)
- Mobile App (Phase 2)

### Success Criteria to Proceed
- ✅ 40+ of 50 beta testers complete onboarding (80% conversion)
- ✅ 25+ connect bank account (50% trust signal)
- ✅ Plaid sync success rate >95%
- ✅ NPS >40 (promoters outnumber detractors)
- ✅ Zero critical bugs / security issues found
- ✅ Dashboard load time <2s on 4G (90th percentile)

### Key Feedback Loops
- Daily Slack channel for beta feedback
- Weekly 1:1 calls with 10 early adopters (user research)
- Daily monitoring: session duration, feature usage, error logs

### Risks This Phase
- Plaid integration delays (3rd party dependency)
  - **Mitigation:** Manual CSV upload fallback (low polish, high reliability)
- Co-founders don't trust sharing their financial data
  - **Mitigation:** Clear privacy policy; SOC 2 commitment; live security audit results
- Categorisation accuracy <90%
  - **Mitigation:** Invite 5 CFO advisors to review; refine merchant list weekly

---

## Phase 2: Limited Launch (Weeks 5–8) | May 2026

**Goal:** Expand from 50 → 250 founders across 10 accelerators; add Investor Report

### New Inclusions
- Investor Readiness Report (auto-generated PDF)
- Revenue Assumption Modelling
- Runway Alert Thresholds
- Spending Trend Charts
- Co-founder Audit Trail

### Distribution Channel Activation
- Partner launch with 10 accelerators (Techstars, 500 Global, local EU programs)
- Each accelerator co-brands dashboard or white-labels it
- Accelerators promote to their cohorts (built-in demand)

### Success Criteria to Proceed to Public
- ✅ 150+ of 250 activate (60% conversion from accelerator audience)
- ✅ 30-day retention >65%
- ✅ NPS >40 maintained or improved
- ✅ Scenario models created by >30% of users (adoption of differentiated feature)
- ✅ Investor Report downloaded by >20% of users
- ✅ Zero critical bugs in Phase 2 features

### Launch Activities
- Product Hunt launch (Friday, May 17)
- Founder-focused content: "3 founders share their Groundwork stories" (blog + Twitter threads)
- Accelerator co-marketing: each accelerator posts to their network

### Financial Runway Decision Point
- Limited launch gives us **4-week runway** to evaluate monetisation fit
- If 30-day retention <50% or NPS <35, pause and iterate
- If metrics hit targets, proceed to public launch

---

## Phase 3: Public Launch (Week 9+) | June 2026

**Goal:** Open to all founders globally; sustainable growth

### Channel Mix
- Accelerators (proven channel from Phase 2) — 40% of new signups
- Product Hunt + indie hacker communities — 30%
- Organic content + SEO — 20%
- VCs handing out to portfolio companies — 10%

### Monetisation Activation
- **Public Tier (Free):** Dashboard + Categorisation + 3-month history
- **Premium Tier ($29/month):** Unlimited history + Scenarios + Co-founder Sharing + Reports
- Target: 20%+ conversion to Premium (based on Phase 2 learnings)

### Success Metrics (First Month of Public)
- ✅ 1,000+ signups
- ✅ 30%+ activation (connect bank)
- ✅ 20%+ of activated convert to Premium
- ✅ 30-day retention >60%
- ✅ NPS >40

---

## Phase 1.1: Polish & Resilience (Weeks 9–12) | June 2026

**Parallel to Public Launch — Operational Hardening**

### Deliverables
- Automated monthly email digest ("Your monthly financial health check")
- Advanced error handling (what happens if Plaid goes down?)
- Performance optimization: dashboard load <1.5s
- GDPR compliance audit + certification path
- Backup & disaster recovery testing

### No New Features — Only Reliability

This phase is about proving we can run a production service reliably for 1,000+ founders who trust us with financial data.

---

## Phase 2+: Growth & Expansion (Months 6+) | July 2026 onward

### Priority 2 (Months 6–8)
- Mobile app (iOS/Android)
- Xero/Wave integration (for founders who already use accounting software)
- Team collaboration features (multiple team members viewing dashboard)

### Priority 3 (Months 9–12)
- ML-based burn prediction ("If this trajectory continues...")
- Tax planning module
- Investor matching (connect pre-revenue founders with interested VCs)

---

## Marketing Roadmap (Parallel to Development)

### Pre-Launch (Weeks 1–4)
- Silent build; no external marketing
- Internal founder advisors testing; gathering testimonials
- Founding partner agreement with 3 key accelerators

### Phase 1 Beta (Weeks 1–4)
- Email to founder networks: "We're building financial clarity for pre-revenue founders — join beta?"
- Twitter/LinkedIn: "Building Groundwork — join 50 founders stress-testing financial clarity"
- Accelerator co-marketing: each accelerator promotes to their cohort

### Phase 2 Launch (Weeks 5–8)
- **Product Hunt:** Featured launch; target #1 Product of the Day
- **Content:** "3 founders share their financial clarity journeys" (blog post + 3 x 2-min founder videos)
- **Press:** TechCrunch, VentureBeat (startup finance angle)
- **Community:** Indie Hackers, Hacker News launch posts
- **Partnerships:** Each accelerator co-posts about Groundwork to their audience

### Phase 3 Public (Week 9+)
- Sustained content marketing: "Financial clarity for founders" blog (weekly)
- Twitter: Founder financial health tips + Groundwork mentions (daily)
- LinkedIn: Thought leadership on founder cash management (2x/week)
- Referral program: "Invite a co-founder, both get 1 month free"

---

## Engineering Roadmap by Phase

### Phase 1 (Weeks 1–4) — Core Infrastructure & Auth
| Sprint | Focus | Deliverable |
|---|---|---|
| 1–2 | Auth + Plaid setup | User signup, OAuth flow, Plaid connection |
| 3–4 | Data layer | Transaction ingestion, categorisation pipeline |
| 5–6 | Dashboard UI | Financial Snapshot shell + real data |
| 7–8 | Co-founder sharing | Permission model + read-only view |

### Phase 2 (Weeks 5–8) — Advanced Features
| Sprint | Focus | Deliverable |
|---|---|---|
| 9–10 | Scenarios | What-if builder + recalculation engine |
| 11–12 | Investor Report | Report generator + PDF export |
| 13–14 | Alerts | Threshold monitoring + email notifications |
| 15–16 | Polish & testing | Performance, security audit, bug fixes |

### Phase 3 (Week 9+) — Production Hardening
- Disaster recovery testing
- Load testing (1,000 concurrent users)
- Backup & replication strategy
- Monitoring & alerting infrastructure

---

## Dependency Timeline

```
Week 1 ──→ Auth System Ready ────────────────────────────┐
                                                          ├──→ Dashboard Live
                                                          ↓
Week 1 ──→ Plaid Integration Ready ──→ Data Ingestion ──┤
                                                          ├──→ Phase 1 Beta (Week 5)
Week 2 ──→ Database Schema Ready ──────────────────────┤
                                                          ↓
Week 3 ──→ Frontend Components Ready ──────────────────┘

Week 5 ──→ Scenario Engine Ready ──→ Scenario UI ──→ Phase 2 Beta (Week 9)

Week 7 ──→ Report Generator ─────→ PDF Export ────────→ Phase 2 Beta (Week 9)

Week 9 ──→ Performance Optimization ──→ Security Audit → Public Launch (Week 13)
```

**Critical Path:** Plaid Integration (6 weeks) is the longest lead item. If this slips, entire timeline slips.

---

## Go / No-Go Decisions

### End of Phase 1 (Week 4) — Decision: Proceed to Phase 2 Limited Launch?

| Metric | Go Threshold | Status | Decision |
|---|---|---|---|
| NPS | >40 | TBD at week 4 | GO if met |
| Activation (bank connect) | >50% | TBD | GO if met |
| Retention (7-day) | >60% | TBD | GO if met |
| Critical bugs | 0 | TBD | GO if none |

**If Any Metric Misses:** Delay Phase 2; iterate on core value prop for 2 weeks.

---

### End of Phase 2 (Week 8) — Decision: Proceed to Public Launch?

| Metric | Go Threshold | Status | Decision |
|---|---|---|---|
| 30-day retention | >65% | TBD | GO if met |
| Premium conversion | >15% | TBD | GO if met |
| NPS | >40 | TBD | GO if met |
| Churn rate | <5%/month | TBD | GO if met |

**If Any Metric Misses:** Extend Limited Launch; don't go public until metrics stabilize.

---

## Launch Day Checklist (Week 9)

### 48 Hours Before
- [ ] Performance test: 1,000 concurrent users
- [ ] Backup & replication verified
- [ ] Monitoring alerts configured
- [ ] On-call rotation scheduled
- [ ] Customer support templates written
- [ ] Crisis comms plan drafted

### 24 Hours Before
- [ ] Database backups tested
- [ ] Email notifications tested
- [ ] Analytics tracking verified
- [ ] Marketing assets final review
- [ ] Press kit / TechCrunch embargoed stories ready
- [ ] Social media posts scheduled

### Launch Day (7 AM UTC)
- [ ] Announce on Twitter / LinkedIn / Product Hunt
- [ ] Accelerator partners post simultaneously
- [ ] Founder testimonials go live
- [ ] Content blog post + founder stories published
- [ ] Monitoring dashboard live; on-call team standing by

### Launch Day +24h
- [ ] Monitor crash rate, error logs, support tickets
- [ ] Track signups, activation, Premium conversion
- [ ] Update Product Hunt comments
- [ ] Prepare Day 2 metrics summary

---

## Success Definition at Each Phase

| Phase | Success = |
|---|---|
| **Beta** | Proof of concept works; founders trust us with data; core features solve the problem |
| **Limited Launch** | Repeatable channel through accelerators; 20%+ upgrade to Premium; 30-day retention >65% |
| **Public** | 1,000+ founders activated within 30 days; sustainable monetisation signal; NPS >40 |

---

**Roadmap Version:** 1.0  
**Last Updated:** March 24, 2026  
**Next Review:** Weekly during development
