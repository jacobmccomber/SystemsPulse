# Systems Pulse — Improved Concept

This document revises the original concept based on the findings in [01-validation.md](01-validation.md). The core idea survives intact; what changes is focus, sequencing, and the treatment of score trust and legal risk.

## 1. Positioning (revised)

**Old framing:** "the operating control plane / always-on command center for a franchise brand."

**Revised framing:**

> Systems Pulse is the **accountability layer** for franchise networks. It watches every location across the systems the brand already uses, tells the franchisor who needs help and why, creates the follow-up work, and proves whether the intervention worked.

Why the change: "command center" describes a dashboard, and dashboards are the commoditized part of this market (Zeewise, FranchiseBlast, ServiceTitan rollup reporting all sell dashboards). "Accountability layer" names the thing nobody sells: the connection between *knowing* and *fixing*. Every demo, every sales conversation, and every roadmap decision should be testable against one question — *does this help the franchisor close the loop, or just look at data?*

The elevator version for a franchisor: **"Fire the Monday spreadsheet. Keep the accountability."**

## 2. Beachhead ICP

Serve one buyer extremely well before generalizing:

**Emerging home-services franchisors (HVAC, plumbing, electrical, cleaning, restoration, landscaping) with roughly 20–150 locations, whose brand standardizes on ServiceTitan or Jobber.**

Why this beachhead wins:

- **Homogeneous stacks.** The brand mandates the field-service platform, so one integration covers every location. The nightmare version of this product — normalizing 40 different POS systems — is deferred by vertical choice.
- **Contractual data tailwind.** In ServiceTitan franchise deployments, the franchisor typically owns the customer data and can be granted access across franchisee accounts under ServiceTitan's own terms. Day-one data access is a signature, not a per-franchisee OAuth campaign.
- **Rich, decision-grade data.** Jobs, bookings, close rates, missed calls, technician capacity, average ticket — home services generates exactly the operational signals the Pulse Score needs.
- **Underserved buyer.** FranConnect is priced and implemented for enterprise brands; emerging franchisors run on spreadsheets and portal-hopping. The CEO or VP Ops is the buyer, the sales cycle is weeks not quarters, and the pain is personal (they build the spreadsheet themselves).
- **Expansion path is obvious.** Same playbook extends to other field-service verticals (pest control, garage doors, pool service), then to fitness/health brands, then food — each expansion is a data-model exercise on a proven loop, not a new product.

**Who the MVP does *not* serve:** food-service brands (POS fragmentation), 500+ unit enterprises (procurement cycles, FranConnect's home turf), and single-unit operators (not the buyer).

## 3. Product architecture: one loop, six stages

Everything in the original concept's 13 modules reorganizes into a single pipeline. Modules are stages of the loop, not standalone products.

```
CONNECT → NORMALIZE → SCORE → DETECT → ACT → MEASURE
```

1. **Connect** — integrations + CSV/report ingestion, with an integration-health dashboard (connection status, last sync, data freshness per location). Broken pipes are shown, never silently tolerated.
2. **Normalize** — the franchise-specific data model: brand → region → franchisee entity → location, with source-of-truth rules per data domain (§5).
3. **Score** — the Pulse Score (§4), computed deterministically, explainable to the franchisee level.
4. **Detect** — threshold rules, trend rules, reconciliation alerts, compliance gaps. Deterministic first; AI summarizes and explains, never silently decides.
5. **Act** — the Action Center: every detection can become an assigned, deadlined, trackable task (evidence request, corrective action, coaching visit, budget review) routed via app, email, or Slack/Teams (summaries and links only — no sensitive data in chat).
6. **Measure** — every action closes with an outcome check: did the driving metric recover in the review window? This stage is the moat (§7).

The original concept's modules map onto this loop as **views** (executive command center, location dashboard, franchisee portal are lenses on the same data) and **domains** (compliance, marketing, reputation, workforce are data domains flowing through the same six stages). This reframing is what keeps the product buildable: adding a domain means adding connectors and rules, not building a new module.

## 4. Pulse Score — design principles

The score is the product's public face and its biggest political risk inside a franchise system. Design constraints, in priority order:

1. **Explainable or dead.** Every score must decompose, on click, into its inputs: "Operations 71: booking conversion 38% (cohort median 47%) −6 pts; missed calls 31% (threshold 15%) −8 pts…" A franchisee who can't see *why* will dispute the score in the franchise advisory council, and a disputed score is an ignored score.
2. **Cohort fairness built in.** New locations (<18 months) score against ramp curves, not against mature stores. Market size, seasonality, and territory density enter the benchmark, not the raw comparison. Publish the cohort rules to the network.
3. **Anti-gaming by construction.** Prefer inputs the franchisee can't unilaterally edit (system-of-record transactions, call logs, review platforms) over self-reported data. Where self-reporting is unavoidable, pair it with a verifying signal and flag divergence.
4. **Score the trend, not just the level.** A 66 rising from 58 needs different treatment than a 66 falling from 82. Alerts key on deltas and trajectories.
5. **Launch with four dimensions, not six.** Financial, Operations, Marketing, Customer at launch — these have automatable, trustworthy inputs in the beachhead stack. **Compliance** joins when the compliance workflow has real usage (its early inputs are partly manual, and a score built on stale manual data poisons trust in the whole number). **Workforce** joins last, aggregate-only (§6).
6. **The franchisee sees their own score first.** Ship the franchisee view in the MVP: their score, drivers, peer benchmarks (anonymized), and open tasks. A score franchisees use for self-management is an asset; a score used only to rank them from above is a grievance. This also solves the consent problem — connecting accounts is what gets the franchisee their own analytics.

## 5. Source-of-truth & reconciliation engine

Unchanged in substance from the original — it is the strongest technical idea in the concept — with two sharpenings:

- **Reconciliation is a feature, not plumbing.** The alert "Location 014 shows $118,400 in ServiceTitan but $104,900 in QuickBooks for June — 11% over threshold" is *the demo*. It finds real money and real errors in week one, before any score has accumulated history. Lead sales conversations with it.
- **Divergence drives data quality upstream.** Franchisee bookkeeping chaos (nonstandard charts of accounts, delayed entry) is the #1 practical obstacle to trustworthy financials. Reconciliation alerts convert that from a hidden data-quality problem into visible, assignable work ("Location 022's QuickBooks hasn't recorded revenue in 19 days — request bookkeeping catch-up"). The product improves the data it depends on.

Default authority map for the beachhead (franchisor-configurable): ServiceTitan/Jobber for jobs, invoices, and operational revenue; QuickBooks/Xero for recognized revenue and P&L; CallRail for call attribution; Google Business Profile for reviews; DocuSign for signature status.

## 6. Legal guardrails (new section — absent from the original)

Franchise law shapes this product more than any competitor does.

- **Joint-employer exposure.** Franchisor influence over franchisee employees' working conditions is the trigger for joint-employer liability, a live concern in 2026. Therefore the Workforce domain ships **aggregate-only** (headcount, role coverage ratios, turnover rate, vacancy duration — never individual employee records, schedules, discipline, or pay decisions), **opt-in per brand**, and never generates actions directed at individual franchisee employees. "Location 031 is below minimum staffing coverage" is a brand-standard signal; "terminate technician X" must be impossible to express in the system.
- **Vicarious liability and recommendation phrasing.** Recommendations must read as brand-standard conformance and franchisee-owned decisions ("Location 022 is below the brand's call-answer standard; recommended: franchisee reviews call handling"), not operational directives from the franchisor. Templates for actions and playbooks should be reviewed by franchise counsel once, then reused.
- **Data ownership and consent.** The franchise agreement's technology and data clauses determine what the franchisor may ingest. Product implication: per-domain consent flags at the location level, and an onboarding artifact (a standard tech-clause rider) that Systems Pulse provides brands to adopt at signing/renewal. This turns a legal obstacle into an onboarding accelerant.
- **FDD discipline.** Network performance data may inform Item 19 financial performance representations. Systems Pulse should make exporting audited-quality aggregates easy while clearly labeling non-audited data — a small feature that franchise CFOs and counsel will love and competitors ignore.

## 7. The moat: outcome-measured playbooks

Aggregation is commoditized. Scores are copyable. The durable asset is the **closed-loop dataset**: which interventions, applied to which problem signatures, actually moved the metric.

- Every action carries a driving metric and a review window; closure records whether the metric recovered.
- Over time this yields playbook efficacy data no competitor has: "for missed-call spikes at 20–50 unit HVAC brands, call-handling retraining recovered booking conversion within 21 days in 64% of cases; ad-spend pauses alone did not."
- That dataset compounds across customers (anonymized, cohort-level), makes recommendations genuinely better than a consultant's intuition, and is the long-term justification for the AI layer — AI trained on *what worked*, not just AI summarizing dashboards.

This is also the retention story: switching away from Systems Pulse means abandoning the network's accumulated accountability history — every corrective action, every compliance trail, every outcome.

## 8. What is deliberately cut or deferred (and why)

| Original module | Disposition | Reason |
|---|---|---|
| Franchise development / HubSpot pipeline | Defer | Different buyer motion (development team ≠ ops team); FranConnect and ClientTether own it; adds a CRM surface to a v1 that needs focus |
| Zendesk support intelligence | Defer | Real but secondary signal; revisit when brands ask |
| BambooHR / ADP workforce | Defer, then aggregate-only | ADP partner program alone is a multi-month gate (sandbox stage → participation agreement → security review); joint-employer design work must precede it |
| LMS / training integration | Defer; track training compliance as manual/CSV checklist items in v1 | "Pilot customer's LMS" is a one-off integration; generalize later |
| Review response / marketing automation | Never (in current form) | SOCi and Birdeye own multi-location reputation execution; Systems Pulse ingests reputation *signals* and stays read-only on marketing |
| Slack/Teams two-way workflows | Simplify to notifications + deep links in v1 | Approval cards in chat are polish, not wedge |
| Six-dimension score | Four dimensions at launch | See §4.5 |

Nothing here is abandoned as vision — the long-term "operating system for franchise network management" stands. But the vision is earned one loop at a time, and each addition must join the CONNECT→MEASURE pipeline rather than bolt on a new module.

## 9. Revised one-sentence definition

> Systems Pulse is the accountability layer for franchise brands: it connects the systems the network already runs on, scores every location with numbers franchisees can trust, reconciles the systems that disagree, turns risk into assigned work, and measures whether the fix actually worked.
