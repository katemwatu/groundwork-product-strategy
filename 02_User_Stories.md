# GROUNDWORK — User Stories & Acceptance Criteria

**Epic:** MVP Launch - Financial Clarity for Pre-Revenue Founders

---

## EPIC 1: Financial Snapshot Dashboard

### US-101: As a founder, I want to see my current financial health in one view so that I can answer "how long do I have?" in seconds, not hours.

**User Story:**
Sarah is a pre-revenue founder 6 months into her startup. She checks her cash balance in the bank app but has no idea how that translates to runway. She opens Groundwork, and in 5 seconds sees:
- Cash position: €45,000
- Burn rate (30-day avg): €8,500/month
- Runway: 5.3 months
- Funding raised: €100K / target €250K

This gives her immediate clarity: she has ~5 months to reach product-market fit or raise more money.

**Acceptance Criteria:**

| Criterion | Definition | Test Case |
|---|---|---|
| AC1 | Dashboard displays cash position (synced from bank via Plaid, accurate within 2 hours) | User connects bank account; dashboard updates within 2 hours of new transaction |
| AC2 | Dashboard displays burn rate as 7-day, 30-day, and 90-day rolling average | User makes 5 transactions; 30-day burn calculates correctly based on categorised spending |
| AC3 | Runway calculation = Cash Position / Average Monthly Burn, displayed in months (e.g., "5.3 months") | Runway value matches manual calculation to 2 decimal places |
| AC4 | Funding progress bar shows raised vs. target (e.g., €100K / €250K) | User can manually enter funding target; bar displays accurate percentage |
| AC5 | Dashboard loads in <2 seconds on 4G mobile and desktop (measured at 50th, 90th percentile) | Lighthouse performance score >85 |
| AC6 | All four metrics (cash, burn rate, runway, funding) update in real-time when data changes | User adds transaction in dashboard; dependent metrics recalculate within <500ms |
| AC7 | Design is clean, mobile-responsive, and uses visual indicators (green/yellow/red) for runway health | At >12 months runway: green; 6–12 months: yellow; <6 months: red |

**Story Points:** 13  
**Priority:** P0 (Core value prop)

---

### US-102: As a founder, I want to see when my runway will hit critical thresholds (3 months, 1 month) so that I can plan fundraising timing proactively.

**Acceptance Criteria:**
- AC1: System flags when projected runway <3 months (orange alert)
- AC2: System flags when projected runway <1 month (red alert)
- AC3: Alerts appear on dashboard and in optional email notification (if user opts in)
- AC4: Alert includes recommended action: "3 months of runway left — typical fundraising takes 3–4 months. Time to start conversations?"

**Story Points:** 5  
**Priority:** P1 (Phase 1.1)

---

## EPIC 2: Transaction Categorisation & Burn Insights

### US-201: As a founder, I want my transactions to be automatically categorised (salary, software, marketing, infrastructure, legal, other) so that I understand where my money is actually going.

**User Story:**
Zain connects his bank account to Groundwork. The system sees 47 transactions from the past month. Instead of manually tagging each one, the system auto-categorises them:
- Salaries: €6,000 (2 team members)
- Stripe processing fees: €800 (categorised as infrastructure)
- Figma, AWS, Notion: €400 (software)
- HubSpot, ads, content: €1,200 (marketing)
- Lawyer retainer: €300 (legal)
- Random other stuff: €800

Now Zain sees his burn breakdown and realizes marketing is eating 14% of his burn, and he questions whether that ROI is there yet.

**Acceptance Criteria:**

| Criterion | Definition | Test Case |
|---|---|---|
| AC1 | System achieves >90% accuracy on auto-categorisation for top 200 merchant names (Stripe, AWS, Figma, etc.) | Feed system 1,000 real transactions; >900 categorised correctly |
| AC2 | Users can manually recategorise transactions; system learns from corrections | User recategorises 5 transactions; next 10 similar transactions auto-categorise to the correction |
| AC3 | Category spending shows MoM and YTD comparison (e.g., "Marketing: €1,200 this month vs €800 last month, +50%") | System calculates and displays trend correctly |
| AC4 | Pie chart shows spending breakdown by category, sortable by amount | User can click any category to drill into transactions |
| AC5 | System flags anomalies: if any category jumps >40% MoM, alert user with "Marketing spending up 50% this month — new campaign?" | Trigger test: set marketing spend +50% from previous month |
| AC6 | Transfer transactions (internal, between accounts) are excluded from burn calculation | Test: user transfers €5K between two connected accounts; burn rate unchanged |
| AC7 | Edge cases handled: salary transfers marked as salary not random spending; reimbursements marked separately | Test multiple edge cases |

**Story Points:** 13  
**Priority:** P0 (Core insight)

---

### US-202: As a founder, I want to see a historical trend of my spending by category so I can spot patterns and identify cost drivers.

**Acceptance Criteria:**
- AC1: Spending trend chart shows last 90 days by category
- AC2: User can toggle category on/off to compare combinations
- AC3: Trend shows both absolute amount and % of total burn
- AC4: User can export trend data as CSV

**Story Points:** 8  
**Priority:** P1

---

## EPIC 3: What-If Scenario Modelling

### US-301: As a founder, I want to model hiring scenarios (e.g., "If I hire a €60K/year engineer, my runway shrinks to X months") so that I can make defensible hiring decisions without spreadsheet hell.

**User Story:**
Emma has 6 months of runway. She wants to hire a senior engineer at €60K/year plus 25% benefits + payroll tax. She opens Groundwork's scenario builder:
- Current runway: 6 months
- Model: Add €75K/year all-in cost for engineer
- Result: New runway = 4.2 months
- Emma can now have a real conversation with her co-founders: "If we hire now, we have 4.2 months to hit milestones that justify Series A conversations."

**Acceptance Criteria:**

| Criterion | Definition | Test Case |
|---|---|---|
| AC1 | User can create a hiring scenario specifying: job title, salary, benefits %, payroll tax %, start date | User creates scenario: Engineer, €60K, 25% benefits; system calculates all-in cost |
| AC2 | System automatically calculates total cost = Salary × (1 + benefits % + payroll tax %) | System shows €60K → €79.5K all-in for 25% benefits + 15% tax |
| AC3 | New runway displays immediately = (Current cash - new monthly burn) / new monthly burn | User verifies calculation matches manual math |
| AC4 | User can model up to 5 different hiring scenarios simultaneously (e.g., "Hire 1 eng", "Hire 1 eng + 1 PM", "Hire 1 eng + 1 PM + 1 growth") | Create 5 scenarios; UI shows all 5 with comparison |
| AC5 | Scenarios can be saved with a name ("Aggressive hiring", "Conservative", etc.) | User names scenario; persists after logout |
| AC6 | Scenarios can be shared with co-founders via read-only link (co-founders see modelled runway impact but can't edit) | User generates share link; co-founder views scenario without editing capability |
| AC7 | Scenario comparison shows side-by-side: current runway vs. Scenario A vs. Scenario B | Visual comparison clear and legible |

**Story Points:** 13  
**Priority:** P0 (Differentiation)

---

### US-302: As a founder, I want to model spending changes (e.g., "If I cut marketing by 30%, runway extends by X weeks") so that I can stress-test my burn against market conditions.

**Acceptance Criteria:**
- AC1: User can select a spending category and specify a % reduction or dollar amount
- AC2: System recalculates burn and runway based on new spending level
- AC3: Impact is clear: "Cutting marketing by 30% extends runway by 6 weeks"

**Story Points:** 8  
**Priority:** P1

---

### US-303: As a founder, I want to model revenue assumptions (conservative estimate) so I can test how even small revenue changes extend runway.

**Acceptance Criteria:**
- AC1: User can enter a monthly revenue assumption (e.g., €2K MRR in month 5, €5K in month 6)
- AC2: System subtracts revenue from burn: effective burn = gross burn - revenue
- AC3: Runway recalculates: cash / (gross burn - revenue)

**Story Points:** 5  
**Priority:** P1 (Phase 1.1)

---

## EPIC 4: Co-founder Financial Dashboard

### US-401: As a co-founder, I want to see shared, real-time financial data so that my team and I are operating from the same mental model of our cash situation.

**User Story:**
Priya and Aman are co-founders. Priya is fundraising; Aman is heads-down building. Without a shared dashboard, they argue about runway estimates: Priya thinks they have 4 months; Aman thinks 7. They add Groundwork. Aman invites Priya as a co-founder. Now both see the same dashboard in real-time:
- Both see: Cash €45K, Burn €8.5K/month, Runway 5.3 months
- No more guessing. No more conflict. Shared clarity = aligned decisions.

**Acceptance Criteria:**

| Criterion | Definition | Test Case |
|---|---|---|
| AC1 | Primary founder can invite co-founders via email | Primary founder enters co-founder email; co-founder receives invite link |
| AC2 | Co-founder accepts invite; gains access to read-only financial dashboard | Co-founder clicks link, sees same dashboard as primary founder |
| AC3 | Co-founder view is real-time (synced within 2 hours of new bank transaction) | Primary founder adds transaction; co-founder sees updated dashboard within 2 hours |
| AC4 | Co-founder has read-only access; cannot modify data or invite other users | Co-founder attempts to edit transaction; action blocked with "Read-only access" message |
| AC5 | Optional: co-founders can add notes/comments directly on dashboard (e.g., "Marked €3K for lawyer retainer next week") | Co-founder adds comment; primary founder sees it on next visit |
| AC6 | Primary founder can remove co-founder access at any time | Primary founder revokes access; co-founder loses dashboard access immediately |
| AC7 | Share link includes permission level and optional expiration date (e.g., "View until March 31") | Primary founder generates link; link works only until expiration |

**Story Points:** 13  
**Priority:** P0 (Team alignment)

---

### US-402: As a primary founder, I want to see an audit trail (who viewed, when) so that I know my financial data is being accessed responsibly.

**Acceptance Criteria:**
- AC1: System logs each view: timestamp, co-founder name, session duration
- AC2: Primary founder can view audit trail in settings
- AC3: Audit trail persists for 90 days

**Story Points:** 5  
**Priority:** P1

---

## EPIC 5: Investor Readiness Report

### US-501: As a founder, I want to auto-generate a clean, one-page financial narrative for investor conversations so that I'm not prepping spreadsheets the night before a meeting.

**User Story:**
Marcus has a meeting with a VC partner tomorrow. He needs to show his financial position clearly. He logs into Groundwork, clicks "Generate Investor Report", and gets a one-page PDF showing:
- **Cash Position & Runway:** €120K cash, €15K burn/month, 8 months runway
- **Burn Trajectory:** Burn stable over last 90 days (not accelerating — good sign)
- **Use of Funds:** 65% salaries, 20% software/infra, 15% marketing
- **Funding Ask:** We've raised €300K to date. For our next phase, we're targeting €800K Series A.

He downloads the PDF, brands it with his logo, and walks into the VC meeting confident. The investor asks questions Marcus anticipated, and he's ready.

**Acceptance Criteria:**

| Criterion | Definition | Test Case |
|---|---|---|
| AC1 | Report generates in <10 seconds | User clicks "Generate Report"; PDF ready in <10 seconds |
| AC2 | PDF includes: cash position, runway (current, 90-day projection), burn rate, use of funds (%), funding raised vs. target | Check PDF has all 5 sections |
| AC3 | PDF is clean, branded, printable (white background, black text, no janky spacing) | Generate PDF; review design quality |
| AC4 | User can add narrative context (e.g., "We're focused on product-market fit before scaling. Burn is intentional.") | User edits narrative; appears in PDF |
| AC5 | PDF export is shareable via email or link (not logged-in required to view) | User shares link; recipient views PDF without login |
| AC6 | Report version history: timestamp of when each report was generated; can revert to previous versions | User generates report on day 1 and day 10; can view both versions |
| AC7 | Projection logic is transparent: report includes footnote explaining assumptions (e.g., "Assumes 30-day average burn continues") | Check footnote accuracy |

**Story Points:** 13  
**Priority:** P0 (Investor use case)

---

## EPIC 6: Bank Connection & Security

### US-601: As a founder, I want to securely connect my bank account via OAuth (no passwords stored) so that I trust Groundwork with my financial data.

**Acceptance Criteria:**

| Criterion | Definition | Test Case |
|---|---|---|
| AC1 | OAuth flow via Plaid completes in <30 seconds | User initiates Plaid auth; redirects back to Groundwork in <30 seconds |
| AC2 | No passwords or sensitive credentials stored in Groundwork database | Audit: verify logs show only OAuth tokens, not credentials |
| AC3 | User can disconnect bank access at any time; data is not retained | User clicks "Disconnect"; Plaid token revoked; verify no residual data |
| AC4 | Data encrypted in transit (HTTPS) and at rest (AES-256) | Security audit confirms encryption standards |
| AC5 | Privacy policy clearly states: "We read your transactions but don't sell them or share with third parties" | Review privacy policy legibility |
| AC6 | System complies with GDPR (data retention <90 days for ML purposes) | Verify data deletion logic runs automatically |
| AC7 | SOC 2 Type II certification roadmap is public (launching before public beta) | Publish security commitment |

**Story Points:** 13  
**Priority:** P0 (Trust)

---

## Release Readiness Checklist

Before moving from beta → limited launch → public, all user stories in an epic must meet:

- ✅ All acceptance criteria met
- ✅ No critical bugs (P0/P1)
- ✅ Performance targets met (<2s load time, <500ms calc)
- ✅ Security audit passed
- ✅ 5+ beta testers have validated the workflow (NPS >4/5)

---

**Document Version:** 1.0  
**Last Updated:** March 24, 2026
