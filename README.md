# LeanScale RevOps Plugins and Skills

**End-to-end GTM Claude Code plugins for LeanScale clients.**

Install once. Get updates centrally. Replace the busywork the rev org used to do manually with structured, AI-augmented workflows that run on top of the tools every client already pays for (Salesforce / HubSpot, Gong / Fireflies, Slack, the SEP, etc.).

12 plugins. 81 skills. Sourced from a first-principles catalog of GTM problems with industry-validated data behind each.

---

## Architecture

```
                            ┌───────────────────────────────────────┐
                            │   leanscale-business-fundamentals        │
                            │   Positioning · ICP · Narrative ·     │
                            │   Pricing · Org · Growth Model        │
                            │   (CEO-level advisory layer)          │
                            └─────────────────┬─────────────────────┘
                                              │
                                              ▼
   ┌────────────────────────────────────────────────────────────────────────────────┐
   │                              T H E   F U N N E L                                │
   ├────────────────────────────────────────────────────────────────────────────────┤
   │                                                                                │
   │  LEAD GEN                                                                      │
   │  ┌──────────────────────────┐    ┌──────────────────────────┐                  │
   │  │   leanscale-marketing-ops   │    │  leanscale-signals-ci-geo   │                  │
   │  │  Scoring · Routing ·     │    │  Intent signals ·        │                  │
   │  │  Attribution · RT enrich │◀──▶│  Competitive intel ·     │                  │
   │  │  Triggers · Re-engage    │    │  GEO/AI search · Content │                  │
   │  │  Lead/nurture reporting  │    │                          │                  │
   │  └────────────┬─────────────┘    └────────────┬─────────────┘                  │
   │               │                                │                                │
   │               ▼                                ▼                                │
   │  ┌──────────────────────────┐    ┌──────────────────────────┐                  │
   │  │     leanscale-outbound      │    │       leanscale-sdr         │                  │
   │  │  Lists · Personalization │    │  Inbound enrichment ·    │                  │
   │  │  Cadences · Deliver. ·   │    │  Outreach · Triage ·     │                  │
   │  │  Reply intent            │    │  Meeting followup        │                  │
   │  └────────────┬─────────────┘    └────────────┬─────────────┘                  │
   │               │                                │                                │
   │               └────────────────┬───────────────┘                                │
   │                                ▼                                                │
   │  CONVERSION                                                                    │
   │  ┌──────────────────────────────────────────┐    ┌──────────────────────────┐  │
   │  │        leanscale-sales-execution            │    │    leanscale-deal-desk      │  │
   │  │  SDR→AE handoff · Pre-call prep ·       │    │  Approval checks ·       │  │
   │  │  On-request enrichment · Discovery +     │◀──▶│  Contract structuring ·  │  │
   │  │  Objection coaching · Multi-thread ·     │    │  Rep coaching ·          │  │
   │  │  Post-call + long-term followup ·        │    │  Strategy validation     │  │
   │  │  AE→CS handoff                           │    │                          │  │
   │  └────────────────────┬─────────────────────┘    └──────────────────────────┘  │
   │                       │                                                         │
   │                       ▼                                                         │
   │  FULFILLMENT + RETENTION                                                       │
   │  ┌──────────────────────────────────────────┐                                  │
   │  │       leanscale-customer-success            │                                  │
   │  │  Kickoff · TTV · Activation · Status ·   │                                  │
   │  │  Feature adoption · Scope · Churn risk · │                                  │
   │  │  Health score · CS reporting             │                                  │
   │  └────────────────────┬─────────────────────┘                                  │
   │                       │                                                         │
   │                       ▼                                                         │
   │  EXPANSION                                                                     │
   │  ┌──────────────────────────────────────────┐                                  │
   │  │           leanscale-expansion               │                                  │
   │  │  Renewal management · Upsell/cross-sell ·│                                  │
   │  │  Reference program · Case studies ·      │                                  │
   │  │  Referrals · Champion job change ·       │                                  │
   │  │  Expansion reporting                     │                                  │
   │  └──────────────────────────────────────────┘                                  │
   │                                                                                 │
   └────────────────────────────────────────────────────────────────────────────────┘
                                              │
                       ┌──────────────────────┼──────────────────────┐
                       ▼                      ▼                      ▼
            ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────────┐
            │ leanscale-crm-      │  │  leanscale-revops-  │  │   leanscale-sales-ops   │
            │ hygiene          │  │  cro             │  │  Forecasting ·       │
            │ Activity ·       │  │  Daily Gong ·    │  │  Territory · Quota · │
            │ Stage accuracy · │  │  Forecast stage· │  │  Comp · Reporting ·  │
            │ Dedupe ·         │  │  Churn signals · │  │  S→P + S→M feedback ·│
            │ Enrichment ·     │  │  Pipeline health │  │  W/L · ABS · Qual ·  │
            │ Account hierarchy│  │                  │  │  Coaching · Library  │
            └──────────────────┘  └──────────────────┘  └──────────────────────┘
                     │                     │                       │
                     └─────────────────────┴───────────────────────┘
                                        │
                                        ▼
                                CRM data backbone
                              (everything runs on this)
```

---

## How to install (for client teams)

```bash
# 1. One-time: register the marketplace
/plugin marketplace add LeanScaleTeam/LeanScale-RevOps-Plugins-and-Skills

# 2. Install whichever plugins are relevant to your team
/plugin install leanscale-marketing-ops@leanscale-marketplace
/plugin install leanscale-deal-desk@leanscale-marketplace
/plugin install leanscale-customer-success@leanscale-marketplace
# ...etc
```

On first run, each plugin tells you which connectors it needs (Salesforce, Slack, Gong, etc.) and walks you through wiring them up.

To pull updates when Yaseen publishes new versions:

```bash
/plugin update <plugin>@leanscale-marketplace
# or enable auto-update in /plugin settings
```

---

## Plugin catalog

The funnel goes top-to-bottom. The supporting plugins on the side (`crm-hygiene`, `revops-cro`, `sales-ops`) run cross-cutting.

### 1) 🧭 `leanscale-business-fundamentals` — strategic, advisory layer above the funnel

Sold to founders / CEOs. Higher-touch, higher-priced, lower volume. These are prerequisites — if positioning or ICP is broken, the funnel plugins won't compound on top of weak foundations.

**Skills (7):**
- **`positioning-audit`** — Audits a company's positioning using the April Dunford framework (competitive alternatives, unique attributes, value, best-fit customers, category). Use in CEO 1:1, pre-relaunch, or when reps describe the product differently and demos don't convert.
- **`icp-market-selection-strategic`** — Makes the CEO-level decision on which segment(s) to target — distinct from tactical CRM ICP fields. Use in board prep, segment-expansion debate, or when growth is stuck across diffuse segments.
- **`product-strategy-audit`** — Audits the product strategy to check whether the roadmap is anchored to a thesis or built reactively from request inboxes. Use when product feels like a feature list, feature adoption is low, or pre-fundraise.
- **`narrative-builder`** — Builds a macro narrative (Andy Raskin 5-act structure) that powers sales, marketing, recruiting, and fundraising from one source. Use pre-fundraise, post-positioning-shift, or when every function speaks a different language.
- **`pricing-packaging-audit`** — Audits pricing tiers, packaging structure, and willingness-to-pay against how customers actually buy and expand. Use when sales discounts heavily, customers want to upgrade but can't, or pricing hasn't been revisited in 2+ years.
- **`gtm-org-design`** — Designs the GTM org structure — roles, reporting lines, hiring sequence — based on the actual motion and bottleneck, not org chart inertia. Use pre-fundraise, post-scale-change, or when "everyone's overwhelmed but we don't know what to hire."
- **`growth-model-builder`** — Builds a math-based growth model (marketing spend × conversion math × sales capacity = revenue) so plans are stress-testable and board commitments aren't guesses. Use pre-fundraise, annual planning, or mid-year re-forecast.

**Why this matters (data):**
- Weak positioning is the #1 root cause of slow B2B growth (April Dunford / Forrester)
- Companies that concentrate GTM on a single segment grow ~2x faster years 1-3 (a16z / Bowery)
- 1% pricing improvement = ~11% profit lift (ProfitWell)
- 30%+ of B2B sales orgs have structural inefficiencies depressing productivity 10-25% (Bridge Group)

**Metrics it moves:** Win rate · Deal size · NRR · CAC payback · Quota attainment variance

---

### 2) 📥 `leanscale-marketing-ops` — cross-channel lead gen + nurture ops

The plumbing between lead capture and the SDR motion. Without this, scoring/routing/triggers/nurture all run on garbage.

**Skills (8):**
- **`lead-scoring`** — Scores inbound leads by fit and intent so reps work the best ones first. Runs real-time on lead-create (paired with enrichment), in batch re-scores, and on quarterly recalibration when win/loss patterns shift.
- **`lead-routing-sla`** — Routes inbound leads to the right rep within SLA and enforces the SLA across the team. Runs real-time on lead-create, weekly as an SLA report, and on territory changes.
- **`attribution-channel-roi`** — Computes multi-touch attribution and channel ROI in a way both marketing and sales trust. Runs for monthly/quarterly channel reviews, budget reallocation, and board prep.
- **`inbound-lead-enrichment-realtime`** — Enriches inbound leads at form submission with a sub-30-second waterfall across enrichment providers so routing and scoring run on complete data. Fires on the lead-created event only — batch backfill belongs to `enrichment-backlog`.
- **`behavioral-trigger-detection`** — Detects high-intent behavioral signals (pricing-page views, repeat visits, demo hits, content downloads, email engagement spikes) and triggers the right next action. Runs continuously across the warm database and after campaign launches.
- **`cold-lead-reengagement`** — Wakes up dormant leads in the database — segments, targets, and re-engages with relevance. Runs quarterly, after product/positioning changes, or when net-new acquisition cost balloons.
- **`lead-gen-reporting`** — Produces the standing weekly/monthly lead gen report — volume, quality, source mix, MQL/SQL conversion, cost per stage. Auto-runs Monday AM and for leadership/board reviews.
- **`lead-nurture-reporting`** — Reports on nurture program performance — database engagement health, nurture-to-MQL conversion, program-level effectiveness. Use monthly or before investing in more nurture content.

**Why this matters (data):**
- Leads contacted within 5 min are 9x more likely to convert vs 30+ min (Inside Sales / Velocify)
- Median B2B first-touch time sits at ~42 hours — far past the conversion window
- Companies with lead scoring see 192% higher conversion to opportunity (Aberdeen)
- 76% of marketers struggle to attribute revenue accurately to specific channels (Salesforce)
- 25-30% of B2B lead databases go inactive within 12 months (HubSpot)

**Metrics it moves:** Lead-to-opp conversion · Speed-to-lead · Marketing ROI clarity · CAC · Database engagement rate

---

### 3) 📤 `leanscale-outbound` — outbound sales motion

Separate from `leanscale-sdr` (which handles inbound). Outbound has its own list-building, personalization, multi-channel, deliverability, and reply-handling pain.

**Skills (5):**
- **`target-account-list-building`** — Builds a clean, enriched, prioritized outbound target account list from ICP criteria — eliminating the manual list-pulling reps spend ~21% of their time on. Use weekly, on segment expansion, on stale-list audits, or for rep onboarding.
- **`outbound-personalization`** — Drafts genuinely personalized cold outreach (not token spam) at scale. Use when drafting Tier A first-touch, refreshing an underperforming sequence, or running ABM personalization across 10-50 named accounts. Draft-only — enforced by the `draft-not-send` hook.
- **`multi-channel-cadence`** — Designs and orchestrates multi-channel cadences (email + LinkedIn + phone) that book 3-5x more meetings than email-only. Use when building a new sequence, refreshing a stale one, or unblocking an email-only rep.
- **`email-deliverability`** — Monitors and protects outbound email deliverability — domain reputation, spam-folder placement, warm-up health, bounce rate. Runs weekly, on sudden reply-rate drops, on new sender warm-up, and post-incident.
- **`reply-handling-intent-detection`** — Parses and classifies outbound replies (positive / negative / OOO / future) and routes them — instead of reps manually triaging 30+ min/day. Runs real-time on every reply to an outbound cadence.

**Why this matters (data):**
- Reps spend ~21% of time on research and list-building (Salesforce State of Sales)
- Generic outbound: ~1% reply rates; personalized: 2-5x lift (Outreach / SalesLoft)
- Multi-channel cadences book 3-5x more meetings than email-only
- 17% of legitimate B2B emails land in spam silently (Validity / Litmus)

**Metrics it moves:** Outbound reply rate · Meetings booked per rep · Rep selling time · Inbox placement rate

**Critical:** v1 is **draft-only** — hook blocks any tool that would actually send. Reps review and send from their own inbox.

---

### 4) 📧 `leanscale-sdr` — inbound SDR workflows

The inbound equivalent of `leanscale-outbound`. Lead lands → enriched → triaged → personalized first-touch drafted → meeting followup.

**Skills (4):**
- **`lead-enrichment`** — Enriches an inbound lead with firmographic data, contact info, recent news, and account context. Runs whenever a new lead lands, before any outreach is drafted.
- **`personalized-outreach-email`** — Drafts a personalized first-touch email from the enriched lead. Draft-only — the rep sends from their own inbox (enforced by the `draft-not-send` hook).
- **`inbound-lead-triage`** — Scores and routes a new lead: priority, owner, next action. Runs in real-time on lead-create or in batch over the overnight queue; also used for re-routing when an owner is OOO.
- **`meeting-scheduler-followup`** — Owns the full post-booking lifecycle: confirmation + pre-read on schedule, recap + next-steps on hold, reschedule sequence on no-show, re-engagement at 14d+ silence.

**Why this matters (data):**
- 71% of B2B leads are wasted because they aren't contacted fast enough (HBR)
- Personalization beyond tokens lifts reply rates 2-5x
- 80% of B2B sales need 5+ followups, yet 44% of reps give up after one (Marketing Donut)

**Metrics it moves:** Lead-to-opp conversion · Speed-to-first-touch · Meeting book rate · Cadence-exit accuracy

---

### 5) 🤝 `leanscale-sales-execution` — mid-funnel conversion

The execution layer between SDR-qualified meeting and closed-won. Closes the gaps where deals stall, slip, or die.

**Skills (9):**
- **`sdr-ae-handoff`** — Packages an SDR-qualified meeting into a high-quality handoff briefing for the AE so the AE doesn't re-discover what the SDR already learned. Auto-triggers on calendar event creation when an SDR books a meeting.
- **`pre-call-prep`** — Auto-generates a pre-call brief (account, contacts, prior conversations, recommended angle) for every scheduled customer/prospect meeting. Triggers 24h and 1h before each meeting, or on ad-hoc request.
- **`on-request-enrichment`** — Ad-hoc, rep-triggered research on an account, contact, tech stack, or org chart mid-deal — distinct from scheduled pre-call prep. Use when a rep asks "research X" and the standard brief didn't cover it.
- **`discovery-quality-coach`** — Coaches reps on discovery quality by analyzing recent calls — question depth, follow-up "why" patterns, pain quantification. Runs post-call for reps being coached, in 1:1 prep, and on cohort analysis.
- **`objection-handling-coach`** — Maintains the team's objection library, surfaces top recurring objections, and coaches reps with prepared responses. Refreshes weekly, runs post-loss when the loss reason is an objection, and on new-rep onboarding.
- **`multi-threading-tracker`** — Tracks how many stakeholders each opp has engaged, flags single-threaded deals, and recommends additional people to bring in. Runs weekly during pipeline review and before forecast calls.
- **`post-call-followup`** — Drafts a high-quality post-call recap + next-steps email within 30 min of call end so reps keep momentum without burning admin time. Auto-triggers after every external call once the transcript is available.
- **`long-term-followup`** — Keeps cold / "not now" prospects warm until they're ready to buy — instead of letting them disappear and re-buy from a competitor. Use for closed-lost-no-decision, "ask me Q4" prospects, and 6+ month dormant deals.
- **`ae-cs-handoff`** — Packages a closed-won deal into a complete handoff briefing for CS — context, promises made, stakeholders, success criteria. Auto-triggers on opp status → closed-won, before CS kickoff.

**Why this matters (data):**
- Top reps ask 11-14 questions per disco call; bottom reps 4-6 (Gong) — depth of pain identified is the #1 predictor of close
- Enterprise buying groups average 6-10 people (Gartner); single-threaded deals close at ~half the rate
- 80% of B2B sales require 5+ followups
- 60% of qualified deals end in "no decision" — momentum loss between touches is the primary driver
- 60-80% of closed-lost deals eventually buy — rarely from the rep who let them cool

**Metrics it moves:** Win rate · Cycle time · Average deal size · Win-back rate · Stage conversion

---

### 6) 💰 `leanscale-deal-desk` — approval, structuring, rep coaching at the close

Mid-funnel commercial layer. Built for the deal-desk-running RevOps lead.

**Skills (4):**
- **`deal-approval-check`** — Checks whether a proposed deal meets current approval criteria, pulling recent patterns rather than a static rulebook. Runs when a rep submits a deal for approval, on the daily deal-desk queue, and for forecast hygiene pressure-testing — gray-area cases hand off to the `deal-desk-reviewer` subagent. Every decision is written to a durable audit trail by the `approval-audit-log` hook.
- **`contract-structurer`** — Helps reps structure contracts by pulling payment terms, billing terms, and discount levers so deals close on the cheapest lever that solves the actual constraint — a discount is the last lever, not the first. Use when a customer wants a discount, can't pay annual, needs net-60/90, or has a hard budget cap.
- **`rep-contract-coach`** — Socratically coaches reps on contract mechanics (cost vs. payment terms vs. billing terms, when to pull which lever) so they internalize the framework instead of being handed finished structures. Use when a rep asks "how do I get this approved", reaches for a discount when payment terms would solve it, or during new-rep onboarding.
- **`deal-strategy-validator`** — Validates a rep's deal strategy against historical wins, current-quarter approval patterns, and known playbooks — pressure-testing self-reported confidence with CRM and call-transcript evidence. Use as a pre-deal-desk gut check, during forecast review, and on stalled deals.

**Plus** `deal-desk-reviewer` subagent for gray-area judgment ("today I approve, tomorrow I don't" cases).

**Why this matters (data):**
- Up to 20% of B2B deals slip or die in contracting/procurement (McKinsey)
- Most "price" objections are value-framing or payment-terms problems, not real cost problems
- Approval criteria drift quarter-to-quarter — static rulebooks don't work

**Metrics it moves:** Quote-to-close cycle time · Discount discipline · Approval bar consistency · Rep contract literacy

**Hook:** PostToolUse audit log writes every approval decision + reasoning to durable trail (compliance + training data).

---

### 7) 🧹 `leanscale-crm-hygiene` — the operational backbone

The plumbing every other plugin depends on. Garbage CRM = garbage everywhere downstream (reports, forecasts, AI output, segmentation).

**Skills (5):**
- **`activity-capture`** — Auto-captures call notes, next steps, and activity logs to CRM after every meeting using existing call transcripts (Gong / Fireflies / Zoom) — instead of relying on reps to enter manually. Runs continuously as a background process.
- **`stage-accuracy`** — Detects when opps are in the wrong pipeline stage based on actual evidence and flags them for cleanup. Use weekly, before forecast review, on stage-definition recalibration, or when AI scoring/forecasting models degrade.
- **`deduplication`** — Detects and merges duplicate CRM records (accounts + contacts) using fuzzy matching that catches what rules-based tools miss. Runs as a continuous background scan, on one-time cleanup of an existing messy CRM, and pre-migration.
- **`enrichment-backlog`** — Batch-enriches existing CRM records missing firmographic, contact, or tech-stack data. Scheduled monthly overnight, before big segmentation/scoring exercises, after ICP redefinition, and on post-migration cleanup — distinct from real-time `inbound-lead-enrichment-realtime`.
- **`account-hierarchy-mapping`** — Maps legal entities (Acme US, Acme Europe, Acme Holdings, subsidiaries) to a single customer relationship so account-level reporting doesn't double-count. Use during account audits, after customer M&A activity, before NRR/wallet-share reporting, and on territory disputes.

**Why this matters (data):**
- Reps spend 65-70% of their time on non-selling activity, much of it CRM admin (Salesforce)
- ~70% of CRM data decays or goes stale within a year of entry (HubSpot / Gartner)
- 10-30% of B2B CRM records are duplicates
- Industry forecast accuracy in B2B SaaS averages ~50% — largely a CRM data quality problem
- Clay publicly identifies account-entity mapping as an unsolved B2B GTM problem

**Metrics it moves:** Forecast accuracy · Rep selling time · Pipeline coverage reliability · Account-level reporting accuracy

---

### 8) 🌱 `leanscale-customer-success` — onboarding through ongoing through risk

Renewal-protective layer. Covers the 4 phases: kickoff → activation → ongoing delivery → support → health monitoring.

**Skills (9):**
- **`kickoff-quality`** — Standardizes and quality-checks the kickoff experience — the first touch after deal close that sets the relationship tone. Auto-triggers from `ae-cs-handoff` at deal close; also used to audit existing kickoffs for 90-day churn patterns.
- **`time-to-value-tracker`** — Tracks time-to-first-value per customer and flags onboarding that's running long. Runs continuously from kickoff through first-value milestone, in monthly cohort review, and pre-renewal.
- **`activation-monitor`** — Detects whether customers hit their defining activation behavior in the first 30 days and fires re-engagement if not. Runs continuously for every customer in their first 90 days post-close.
- **`status-visibility`** — Generates proactive status updates to customers on a defined cadence so they don't have to chase. Runs continuously per customer; triggered by milestones, blockers, or any customer asking "what's the status".
- **`feature-adoption`** — Detects under-adopted high-value features and triggers in-product / CSM nudges to drive deeper product usage. SaaS-specific. Runs continuously per customer; cohort reports monthly and pre-renewal.
- **`scope-management`** — Tracks and bills scope expansion in services engagements — converting "quick favors" into change orders. Services-specific. Runs continuously per active engagement, on every out-of-SOW request, and pre-renewal.
- **`churn-risk-detection`** — Detects churn risk 60-90 days early by aggregating behavioral, support, engagement, and contact-level signals across systems. Runs continuously with real-time signal ingestion; weekly CS health review and pre-QBR/pre-renewal.
- **`health-score-calibration`** — Calibrates the customer health score against actual churn outcomes so green customers don't surprise-churn and red customers don't waste CSM cycles. Quarterly mandatory cadence; on-demand when score accuracy is questioned.
- **`product-fulfillment-reporting`** — Produces a unified customer health, delivery quality, and operational performance report — joined across the 4-7 tools that fragment the picture. Use for weekly CS standup, monthly leadership review, and quarterly board prep.

**Why this matters (data):**
- 23% of B2B churn is attributed to poor onboarding (HubSpot); 35-50% traces to first-90-days experience overall (Gainsight)
- Companies with TTV under 24h have 60%+ higher activation (Userpilot / Mixpanel)
- Activated users are 5-10x more likely to retain (Amplitude)
- 87% of customers cite proactive communication as a top retention factor (Zendesk)
- The average SaaS product has ~80% of features used by <10% of users (Pendo)
- 60-70% of churn is predictable 90+ days in advance from behavioral signals (Gainsight)
- 52% of services projects experience scope creep >25% (Standish Group)

**Metrics it moves:** Gross retention · NRR · Time-to-value · Activation rate · CSAT/NPS · Save rate

---

### 9) 📊 `leanscale-revops-cro` — CRO/RevOps daily view

Built for Yaseen specifically — "how LeanScale runs RevOps for clients" packaged so client CROs and revenue leaders get the same daily view.

**Skills (4):**
- **`daily-cro-gong-summary`** — Delivers an end-of-day Slack summary of today's recorded calls — surfacing only the ones that mattered (deals at risk, wins, problems), not every routine call. Runs on a scheduled EOD cron and on-demand for the CRO.
- **`forecast-stage-validator`** — Validates that open opportunities are in the correct forecast stage based on exit-criteria evidence, catching stage inflation before the CRO commits to numbers. Use during forecast review prep, pre-commit calls, and after stage definition changes.
- **`churn-signal-scan`** — Scans customer accounts for churn signals — usage drops, support escalations, champion departures, negative call sentiment. Runs weekly, pre-QBR, after major product issues or pricing changes, and as the renewal-cohort 90-day window approaches.
- **`pipeline-health-report`** — Generates a pipeline health report panel — coverage, velocity, stage conversion, age, source mix — instead of letting reps and CROs anchor on coverage ratio alone. Runs weekly, pre-board update, and on mid-quarter recalibration.

**Plus** `revops-analyst` subagent for open-ended business questions.

**Metrics it moves:** Pipeline coverage clarity · Forecast accuracy · Time to course-correct · ARR at risk visibility

---

### 10) 📈 `leanscale-expansion` — NRR engine

Grow existing accounts + leverage them as a growth channel. Includes the highest-ROI motion in modern B2B sales: **champion job change play**.

**Skills (8):**
- **`renewal-management`** — Runs renewals as a structured commercial process with 90-day-out preparation, stakeholder alignment, and upsell options — not a reactive call. Auto-triggers 90 days before every renewal date.
- **`upsell-opportunity-detection`** — Detects customers ready to expand (more seats, higher tier) before they ask — usage hitting limits, capacity ceilings, adoption patterns. Runs continuously; surfaces top opportunities weekly and pre-QBR / pre-renewal.
- **`cross-sell-opportunity-detection`** — For multi-product companies, detects customers using Product A who fit Product B based on usage, role, industry, and peer benchmark signals. Runs continuously; surfaces weekly digest and pre-QBR.
- **`reference-program-activation`** — Maintains an active, fatigue-aware, segmented reference customer pool so sales never scrambles for references last minute. Continuous candidate identification + weekly fatigue check + on-demand when AE requests references.
- **`case-study-production`** — Turns wins into case studies systematically by capturing the story at peak enthusiasm, not 6 months later when memory has decayed. Triggers on outcome milestones, on renew-plus-grow, on public mentions, and quarterly for 5+ new case studies.
- **`referral-program`** — Systematically asks happy customers for referrals, tracks them, and rewards referrers — closing the gap between 83% willingness and 29% actual referrals. Continuous candidate identification; triggered post-renewal, post-expansion, and post-positive-NPS.
- **`champion-job-change-play`** — Detects when a champion at a current customer takes a new role at a different company, then runs both plays — protect the original account, pursue the new company. Runs continuously via LinkedIn + enrichment signal.
- **`expansion-reporting`** — Standing report on NRR, GRR, renewal forecast, and expansion pipeline — locked metric definitions agreed across finance, CS, and sales. Use monthly and quarterly, in board prep, and pre-fundraising.

**Why this matters (data):**
- 30-50% of renewals are influenced by competitive alternatives — structured renewal motions lift retention 10-20 points
- Usage-driven expansion outperforms time-based campaigns by 3-5x (Gainsight / Vitally)
- Existing customers cost 5-25x less to sell to than new (Bain)
- 92% of B2B buyers trust peer recommendations more than vendor claims (TechTarget / Gartner)
- Referred customers have 16% higher LTV and 18% lower churn (Wharton) — 83% are willing to refer but only 29% do (the gap is **asking**)
- 80%+ of B2B buyers want a case study in their industry before serious engagement (CMI)

**Metrics it moves:** NRR · GRR · Cross-sell attach rate · Referral-sourced pipeline · Reference utilization · Win rate on competitive deals

---

### 11) 🛰️ `leanscale-signals-ci-geo` — AI-native plays

Things that didn't exist 18 months ago. Operationalized intent signals + competitive intelligence + AI search optimization (GEO) + content systems.

**Skills (6):**
- **`signal-based-gtm-engine`** — Operationalizes intent + buying signals into a "signal → play" matrix that actually runs — instead of signals sitting in dashboards. Continuous real-time routing; weekly review of signal-to-outcome data.
- **`competitive-intelligence-scan`** — Tracks competitor messaging, positioning, pricing, and feature launches systematically to keep sales/marketing armed with current battle cards. Runs weekly; on-demand after a competitive loss, pre-pricing change, or new competitor entry.
- **`geo-ai-search-monitor`** — Monitors and influences how the brand shows up in AI search engines (ChatGPT, Perplexity, Claude, Google AI Overviews) — entity authority, structured data, citations. Runs weekly; on category-defining content launches and when traditional SEO traffic declines.
- **`content-strategy-topic-selection`** — Picks content topics buyers actually search for, that align with commercial intent, and that we can credibly own — not topics the team finds interesting. Use quarterly for content calendar; on-demand for one-off planning.
- **`content-distribution`** — Multiplies reach of every piece of content via systematic distribution + repurposing — instead of publish-and-pray. Auto-triggers on every new content publish; weekly audit for undistributed pieces.
- **`content-to-pipeline-conversion`** — Wires content pages to capture leads via contextual CTAs, gated assets, and exit-intent offers so traffic turns into pipeline. Use on new publishes (build CTA path before launch), audits of high-traffic/low-conversion pages, and after ICP shifts.

**Why this matters (data):**
- Companies that operationalize intent signals see 2-3x higher conversion on flagged accounts (6sense / Bombora)
- Clay publicly admits signal aggregation is still "too noisy, not actionable" — the unsolved problem is **prioritization and play-routing**
- Companies with formal CI win 41% more competitive deals (Crayon)
- Gartner projects 25%+ of search traffic shifts from traditional to AI engines by 2026
- 90%+ of pages on the internet get zero organic search traffic (Ahrefs)
- Best-in-class teams spend 50%+ of content time on distribution, not production (Animalz / Ross Simmonds)

**Metrics it moves:** Signal-to-action conversion rate · Win rate in competitive deals · AI search citation rate · Content-sourced pipeline

---

### 12) 🧮 `leanscale-sales-ops` — the meta-layer

Forecasting, design, comp, reporting, feedback systems, win/loss, ABS, qualification, coaching, library. The systems that surround the sales motion.

**Skills (12):**
- **`forecasting`** — Generates sales forecasts from actual deal signals (stage, age, activity, sentiment) — not rep gut feel. Use weekly for commit calls, monthly for board prep, quarterly for plan validation, and pre-end-of-quarter landing prediction.
- **`sales-territory-design`** — Designs or rebalances sales territories based on opportunity, capacity, and rules of engagement — not seniority or politics. Use annually/semi-annually, after significant hiring, on segment-focus shifts, or when ownership disputes increase.
- **`quota-target-setting`** — Sets sales quotas from territory capacity + conversion math — not "last year + 20%." Use in annual planning, mid-year re-plans, post-territory-redesign, and for new segment/product launches.
- **`sales-compensation-design`** — Designs sales comp plans that drive the right behaviors — not the wrong ones, and not so complex no one understands them. Annual refresh; on strategic mix shifts, when reps optimize the wrong things, or pre-fundraise.
- **`sales-reporting`** — Standing weekly/monthly sales report — pipeline coverage, conversion, cycle time, win rate, rep attainment — locked as a single source of truth instead of contested Excel files. Use weekly for leadership, monthly for board, pre-forecast call.
- **`sales-product-feedback`** — Systematically captures sales-floor signal (feature requests, lost-deal reasons, product feedback) and routes it to product in structured form. Continuous capture after every deal/call; monthly digest to product; quarterly roadmap planning.
- **`sales-marketing-feedback`** — Closes the loop between sales floor and marketing — what messaging works, what doesn't, which materials get used, which campaigns source real pipeline. Use monthly in the sales-marketing sync and post-campaign reviews.
- **`win-loss-analysis`** — Systematic post-deal analysis on wins AND losses to surface what's actually driving outcomes — beyond the forced-dropdown loss reason in CRM. Continuous post-deal capture; quarterly synthesis to leadership; single-deal deep dive on major losses.
- **`account-based-selling`** — Runs orchestrated multi-channel plays against named target accounts — instead of a solo rep grinding one tactic at a time. Use for top-tier ICP accounts, pre-launch into new verticals, and quarterly named-account planning.
- **`sales-qualification-adherence`** — Enforces qualification methodology (MEDDIC / MEDDPICC / BANT) across deals so stages mean something and forecasts are trustworthy. Use weekly during pipeline review and pre-forecast call — for mature B2B orgs (less mature orgs use `crm-hygiene::stage-accuracy`).
- **`sales-coaching-at-scale`** — Coaches every rep on every call without requiring manager time on every call — AI-led coaching that surfaces the moments humans should review. Runs continuously after every recorded call; weekly synthesis to managers.
- **`call-review-coaching`** — Curates the team's best calls — wins, great discoveries, masterful objection handling — into a structured library for cross-rep learning. Weekly curation; used for new-rep onboarding and manager coaching sessions.

**Why this matters (data):**
- 78% of orgs miss quarterly forecast by >10% (Gartner)
- Only ~50-60% of B2B reps hit quota — sign of poorly calibrated targets
- Well-designed territories lift quota attainment by 10-20% (Alexander Group)
- Comp plan misalignment is the #1 cited reason for sales performance issues (WorldatWork)
- Sales coaching is the #1 driver of rep quota attainment (CSO Insights) — but managers can't review 50+ calls/week
- Win/loss programs lift win rates 15-30% in year one (Klue / Crayon)
- ABS-run accounts close at 2-3x the rate of standard outbound (ITSMA / TOPO)
- Sales-marketing misalignment costs ~10% of annual revenue (HubSpot / Marketo)

**Metrics it moves:** Forecast accuracy · % reps hitting quota · Win rate · Rep ramp time · Cycle time · Quota attainment variance

---

## How the plugins compose

The plugins are designed to **layer**. A typical implementation order at a new client:

1. **Foundation first** — `leanscale-crm-hygiene` (everything else needs clean data)
2. **Diagnostic** — `leanscale-business-fundamentals` if positioning / ICP looks broken
3. **Top of funnel** — `leanscale-marketing-ops` + `leanscale-signals-ci-geo`
4. **Lead motions** — `leanscale-sdr` and/or `leanscale-outbound` depending on motion
5. **Conversion** — `leanscale-sales-execution` + `leanscale-deal-desk`
6. **Retention** — `leanscale-customer-success`
7. **Growth** — `leanscale-expansion`
8. **Cross-cutting** — `leanscale-revops-cro` + `leanscale-sales-ops` for the leadership view

You don't have to install all 12 — most client engagements start with 2-4 and grow into more.

## Tags

Every skill is tagged either **revenue driver** (provable short-payback revenue impact — sells well outcome-based) or **operational** (improves operations/efficiency/quality — sells as productized fixed-fee).

The matrix in each plugin README shows the tag for every skill.

---

## Architectural notes

### Plugin / skill / hook / subagent

Each plugin is a folder containing:

- `.claude-plugin/plugin.json` — manifest + hook registration
- `skills/<skill-name>/SKILL.md` — the workflow (read live at runtime)
- `agents/<subagent>.md` — judgment-heavy delegated reasoning
- `hooks/*.sh` — deterministic guardrails (`verify-connectors`, `draft-not-send`, `approval-audit-log`)
- `README.md` — plugin-level docs

### Why hooks matter

The marketplace ships three kinds of hooks across plugins:

1. **`verify-connectors`** — every plugin checks required connectors before any skill runs. Prevents the worst failure mode: skills running on missing data and silently lying.
2. **`draft-not-send`** (in `leanscale-outbound` + `leanscale-sdr`) — hard-blocks tool calls that would actually send emails or create calendar invites in v1. The skill instruction "draft only" can be ignored by the model under pressure; the hook can't.
3. **`approval-audit-log`** (in `leanscale-deal-desk`) — PostToolUse writes every approval decision + reasoning to durable JSONL audit trail. Compliance + future training data.

### Hook state in v0.1

The `verify-connectors.sh` hook ships in every plugin but is intentionally a **no-op** in v0.1 — it returns `continue` regardless of state. The real connector-status check logic lives behind a `TODO:` marker because the check is client-specific: which MCP/auth pattern Salesforce, Slack, Gong, etc. expose differs per stack.

When you install your first plugin at a real client, fill in the connector check for THEIR stack — that's the highest-leverage hook upgrade, because it prevents the worst failure mode (skills running on missing data and silently hallucinating reports).

The `draft-not-send.sh` and `approval-audit-log.sh` hooks ARE fully functional and active immediately.

### Cache model

Plugins run from a **cache**, not the source folder. Edits to source don't propagate live — always `/plugin update` after changes. (This is the opposite of skills, which read live every session.)

---

## Local dev workflow

```bash
# Clone the repo locally
git clone https://github.com/LeanScaleTeam/LeanScale-RevOps-Plugins-and-Skills.git
cd LeanScale-RevOps-Plugins-and-Skills

# Register the local folder as a marketplace
/plugin marketplace add "$(pwd)"

# Install a plugin to test
/plugin install leanscale-deal-desk@leanscale-marketplace

# Edit files in source...
# Then refresh the cache (plugins read from cache, not live source)
/plugin update leanscale-deal-desk@leanscale-marketplace
```

When ready to share with a client:

```bash
# Push to GitHub
git push origin main

# Client installs from GitHub
/plugin marketplace add LeanScaleTeam/LeanScale-RevOps-Plugins-and-Skills
/plugin install <plugin>@leanscale-marketplace
```

