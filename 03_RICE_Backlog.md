# GROUNDWORK — Prioritised Backlog (RICE Scoring)

**RICE Formula:** (Reach × Impact × Confidence) / Effort

**Scoring Guide:**
- **Reach:** How many users affected (0–100)
- **Impact:** Magnitude of benefit (3=massive, 2=high, 1=medium, 0.5=small, 0.25=tiny)
- **Confidence:** How sure we are (100%, 75%, 50%)
- **Effort:** Engineering weeks required

**Threshold:** RICE >100 = High Priority (MVP or P1)

---

## MVP Backlog — Phase 1 (Weeks 1–8)

### P0 — PHASE 1 CORE (Must Ship)

| Rank | Feature | Reach | Impact | Conf. | Effort | RICE | Rationale |
|---|---|---|---|---|---|---|---|
| 1 | Financial Snapshot Dashboard (US-101) | 100 | 3 | 100% | 8w | **375** | Core value prop; all founders need this |
| 2 | Bank Connection via Plaid (US-601) | 100 | 3 | 100% | 6w | **500** | Without this, no data; blocks everything |
| 3 | Transaction Categorisation (US-201) | 100 | 2 | 75% | 10w | **150** | Insight layer; makes burn rate meaningful |
| 4 | What-If Scenario Modelling (US-301) | 80 | 2 | 75% | 12w | **100** | Differentiation; what Wise flagged as missing complexity |
| 5 | Co-founder Dashboard (US-401) | 60 | 2 | 75% | 8w | **90** | Team alignment; retention signal |
| 6 | Investor Readiness Report (US-501) | 70 | 2 | 75% | 8w | **105** | Use case clarity; founder narrative |

**Phase 1 Effort:** ~52 engineering weeks (~3 engineers × 4 months)

---

### P1 — PHASE 1.1 POLISH (Week 9–12)

| Rank | Feature | Reach | Impact | Conf. | Effort | RICE | Rationale |
|---|---|---|---|---|---|---|---|
| 7 | Runway Alert Thresholds (US-102) | 100 | 1 | 100% | 2w | **200** | Proactive messaging; simple to build |
| 8 | Spending Trend Chart (US-202) | 80 | 1 | 75% | 4w | **60** | Insight deepening; modest effort |
| 9 | Revenue Assumption Modelling (US-303) | 60 | 1 | 50% | 3w | **30** | "Nice to have"; low confidence on demand |
| 10 | Co-founder Audit Trail (US-402) | 60 | 0.5 | 75% | 2w | **45** | Trust signal; minor feature |

**Phase 1.1 Effort:** ~11 engineering weeks

---

## POST-MVP BACKLOG — Phase 2+

### P2 — GROWTH & EXPANSION (Month 5+)

| Feature | Reach | Impact | Conf. | Effort | RICE | Target Phase |
|---|---|---|---|---|---|---|
| Mobile App (Native iOS/Android) | 100 | 2 | 50% | 16w | **100** | Phase 2 |
| Xero/Wave Accounting Integration | 40 | 2 | 60% | 8w | **60** | Phase 2 |
| Automated Monthly Email Digest | 80 | 1 | 75% | 3w | **120** | Phase 1.1 (actually easy) |
| Advanced Forecasting (ML-based burn prediction) | 50 | 2 | 40% | 12w | **67** | Phase 3 |
| Investor Profile Matching | 30 | 2 | 30% | 6w | **30** | Phase 3 |
| Tax Planning Module | 20 | 2 | 50% | 8w | **25** | Phase 3 |

---

## Trade-off Analysis: Why We're Building This Order

### Why Dashboard + Bank First?
- **RICE: 375 and 500** — No product exists without data connectivity
- **Founder urgency:** "How long do I have?" is the question that keeps founders awake
- **De-risks everything:** If data sync fails, all downstream features fail

### Why Categorisation Before Scenarios?
- **Scenarios depend on categorised data** — If transactions aren't categorised, spend scenarios are garbage
- **RICE 150 vs. 100** — Categorisation is higher impact per effort
- **Founder mental model:** Founders need to understand burn rate *before* they model hiring

### Why Scenarios in MVP (Not Phase 2)?
- **This is our differentiation** — Existing fintech solutions have dashboards. Nobody has scenario modelling for pre-revenue founders.
- **RICE: 100** — Justifies inclusion even at 12 weeks effort
- **Wise feedback:** You need to show strategic thinking, not just dashboards. Scenarios prove it.

### Why Co-founder Sharing in MVP?
- **Retention signal** — Founders who share with co-founders stay engaged longer
- **Team use case** — Pre-revenue founders are small teams; sharing should be native, not bolted-on
- **RICE: 90** — On the bubble but high strategic value

### Why Investor Report in MVP?
- **Use case clarity** — We can tell co-founder stories to investors
- **RICE: 105** — Justifies it
- **Go-to-market hook** — "Pitch-ready in one click" is a strong B2B message to accelerators

---

## RISK-ADJUSTED RICE

**If Plaid Integration Takes Longer Than Expected (+2 weeks):**

| Feature | Original Effort | Risk-Adjusted Effort | Impact on RICE |
|---|---|---|---|
| Bank Connection | 6w | 8w | 500 → 375 (still P0) |
| Categorisation | 10w | 10w | 150 (unchanged; doesn't depend on Plaid speed) |

**Mitigation:** Fallback manual CSV upload (low priority, Phase 1.1) to avoid blocker.

---

## Sprint Planning Template (First Sprint: Weeks 1–2)

**Sprint Goal:** "Auth system and Plaid integration working; first founder can log in and connect bank account"

| Story | Points | Assignee | Dependency |
|---|---|---|---|
| US-601 (Plaid Auth) | 8 | Backend Lead | None (blocking) |
| User Signup/Auth | 5 | Backend | Must complete before US-601 |
| Dashboard UI Shell | 3 | Frontend | Placeholder; no data yet |
| Data Model: Transactions | 5 | Backend | Plaid connection |
| Figma Design System | 2 | Design | Foundation for all UI |

**Sprint Total:** 23 points / 4-week target = 5.75 points/week velocity (conservative ramp-up)

---

## Success Criteria for Phase 1 Completion

Before moving to Phase 1.1, must achieve:

- ✅ 50 beta testers activated (bank connected, 2+ sessions each)
- ✅ 90%+ Plaid sync success rate
- ✅ Dashboard loads <2s on 4G
- ✅ NPS >40 from beta group
- ✅ Zero critical security issues in penetration test
- ✅ 60%+ 7-day retention rate

---

## Effort Estimation Notes

**Why Effort Estimates Are Weeks (Not Story Points)?**
- RICE framework uses effort in weeks for real-world resourcing clarity
- Easier to communicate to non-technical stakeholders: "This takes 8 weeks with 2 engineers"

**Assumptions Built Into Estimates:**
- Team = 1 Backend Lead (senior) + 1 Junior Backend + 1 Frontend + 1 Designer + 1 QA
- Backend language: Node.js or Python (fast API iteration)
- Frontend: React (component library already exists or using shadcn/ui)
- No procurement delays; infrastructure (AWS, Plaid) contracts already signed

**Worst-Case Adjustment Factor:** +20% for unknown unknowns (applied to 10+ effort estimates)

---

## Backlog Maintenance (Weekly Review)

Every Friday, reassess:
1. Have any features entered the backlog that change RICE scores?
2. Are any in-progress features taking longer than estimated? (If +20%, escalate)
3. Have any beta feedback findings changed assumptions?
4. Should any P2 features move to P1 based on accelerator demand signals?

---

**Backlog Version:** 1.0  
**Last Updated:** March 24, 2026  
**Next Review:** March 31, 2026 (post-beta feedback)
