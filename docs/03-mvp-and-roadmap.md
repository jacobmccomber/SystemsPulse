# MVP Scope & Roadmap

The original concept's MVP list was directionally right (integration frameworks, Pulse Score, Action Center, source-of-truth rules, integration health, AI-gated) but still too wide. This version cuts to the smallest product that proves the thesis: **a franchisor will run accountability through the platform, not just look at it.**

## 1. MVP: one loop, five integrations, one vertical

**Target user:** VP Franchise Ops / founder at a 20–150 unit home-services brand, plus their field consultants and franchisees.

**Definition of done for the MVP:** a design-partner brand connects ≥3 systems for ≥10 locations, receives its first insight it didn't already have within 14 days, and closes ≥60% of generated actions through the Action Center.

### In scope

**Platform core**
- Multi-tenant hierarchy: brand → region → franchisee entity → location.
- Franchise data model with per-domain source-of-truth rules and reconciliation alerts (configurable authority map, % thresholds).
- Integration health dashboard: per-location connection status, last sync, data freshness. Stale data visibly degrades score confidence rather than silently corrupting it.

**Integrations (tier 1 — chosen for self-serve API access, no gatekeeping partner program)**
1. **ServiceTitan** (apply to developer program immediately; timeline risk is real, so build against the API contract with recorded fixtures while approval is pending) — jobs, bookings, invoices, estimates, cancellations, technicians.
2. **Jobber** — same domain, covers the non-ServiceTitan half of the beachhead; public API with straightforward OAuth.
3. **QuickBooks Online** — recognized revenue, P&L summary, A/R. (Xero deferred: minority share in US home services.)
4. **CallRail** — calls, missed calls, attribution.
5. **Google Business Profile** — rating, review volume/velocity, response rate.

**Universal fallback:** CSV upload + emailed-report ingestion with per-brand mapping templates. Unglamorous, but it means *no prospect is ever blocked by a missing connector*, and it seeds future integration priorities from real usage.

**Pulse Score v1**
- Four dimensions: Financial, Operations, Marketing, Customer (see doc 02 §4).
- Fully deterministic, fully decomposable, cohort-aware (new vs. mature locations at minimum).
- Brand, region, franchisee-entity, and location rollups.

**Detection v1 (deterministic only)**
- Threshold and trend rules on score drivers (booking conversion, missed-call rate, review velocity, revenue delta).
- Reconciliation alerts (ops revenue vs. accounting revenue; calls vs. recorded leads).
- Data-freshness alerts.

**Action Center v1**
- Alert → task with assignee, deadline, driving metric, and review window.
- Task types: evidence request, corrective action, coaching follow-up, data-quality fix, budget review recommendation.
- Notifications: email + Slack/Teams messages containing summaries and deep links only.
- Outcome check at close: driving metric recovered / partially / not — recorded, always.

**Compliance-lite**
- Manual + CSV-tracked requirement registry (insurance certificates, agreement dates, training attestations) with expiry alerts and evidence-request tasks.
- DocuSign **metadata** integration only (envelope status, completion dates) — enough for "6 franchisees haven't signed the amendment" without becoming a document-management system.

**Franchisee view**
- Own score with drivers, anonymized peer benchmarks, open tasks, deadlines. This is the consent carrot (doc 02 §4.6).

**AI layer**
- Recommendation/explanation interfaces designed in, feature-gated until API credentials are supplied (per the original concept). Deterministic rule output must read well enough that the product is complete without it.

### Explicitly out of MVP

Meta/Google Ads APIs (app review overhead; ingest spend via CSV in v1), ADP/BambooHR, LMS, Zendesk, HubSpot, SharePoint/Google Drive, NPS tools, review responding, marketing write-actions, approval-card chat workflows, Workforce and Compliance score dimensions.

## 2. Pricing & go-to-market

- **Model:** franchisor-paid, per-location per-month. Anchor **$75–150/location/month** with a platform minimum (~$1,500/mo) — a 50-unit brand lands at ~$45–90K/year, well under a FranConnect enterprise deployment and roughly the cost of a fraction of one ops analyst doing the spreadsheet work manually.
- **Why franchisor-paid:** the franchisor is the buyer with the pain and the contractual leverage; charging franchisees creates a per-unit sales motion and poisons the score's neutrality.
- **Land:** design partners → paid pilots (never free — see validation plan) → case study with a named metric ("caught $340K in unreconciled revenue in the first quarter").
- **Expand:** more locations as the brand grows (pricing scales automatically), then adjacent domains (compliance, workforce) as paid tiers, then adjacent verticals.
- **Channel (later):** franchise consultants/brokers and the ServiceTitan marketplace listing (turns the biggest overlap risk into a distribution channel).

## 3. Roadmap

**Phase 0 — Validation (weeks 1–8, parallel with build)**
Discovery interviews, 3 design-partner LOIs, ServiceTitan developer-program application submitted, franchise-counsel review of the action/recommendation template language. Kill/pivot gates per [01-validation.md §6](01-validation.md).

**Phase 1 — MVP (months 1–4)**
The scope in §1. Ship to design partners at month ~3; measure the definition-of-done criteria for a full quarter.

**Phase 2 — Prove the loop (months 4–9)**
- Outcome measurement hardened: playbook templates with efficacy tracking (the moat, doc 02 §7).
- Compliance graduates to a score dimension once ≥3 brands actively run the requirement registry.
- Google Ads + Meta Ads read-only integrations (start app reviews early in phase 1).
- Xero; NPS/survey ingestion.
- 10 paying brands; net revenue retention as the north-star metric.

**Phase 3 — Deepen and widen (months 9–18)**
- Workforce domain, aggregate-only, opt-in, counsel-reviewed (ADP partner program initiated at phase 2 start given its multi-stage timeline; BambooHR sooner — simpler API).
- LMS integrations generalized from the pilot customer's system.
- Zendesk support intelligence; HubSpot franchise-development pipeline (separate buyer motion, so only when pulled by existing customers).
- Second vertical (adjacent field-service categories first).
- AI recommendation layer promoted from explanation to next-best-action, trained on accumulated outcome data — differentiated precisely because phase 2 recorded what worked.

**Phase 4 — The operating system (18+ months)**
The original long-term vision — morning briefing, playbooks that measurably work, brand-wide standard enforcement, franchise development readiness — now earned: every capability is another domain flowing through the same CONNECT → NORMALIZE → SCORE → DETECT → ACT → MEASURE pipeline with a defensible outcome dataset underneath it.

## 4. Build-order rationale (one paragraph)

Everything in phase 1 exists to produce one demo and one habit. The demo: connect a brand's systems and, within two weeks, show the franchisor a reconciliation discrepancy or an at-risk location they did not already know about. The habit: the Monday spreadsheet is replaced by the Action Center queue. If the MVP produces the demo but not the habit, the thesis is wrong and the pivot (BI tool, compliance tool, or vertical analytics) should be chosen deliberately — which is exactly what the pilot success criteria in the validation plan are designed to detect.
