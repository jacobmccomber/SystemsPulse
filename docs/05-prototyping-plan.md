# Prototyping Plan — Strategy, Architecture, and Build Sequence

This document defines how the design in [04-design-plan.md](04-design-plan.md) becomes a prototype, in stages that each serve a specific validation purpose from [01-validation.md §6](01-validation.md). The governing rule: **every prototyping hour buys either a validation answer or reusable product code — never demo theater that gets thrown away silently.**

## 1. Fidelity ladder

Four stages, each with a consumer, a question it answers, and an exit criterion.

| Stage | Weeks | What it is | Who consumes it | Question it answers | Exit criterion |
|---|---|---|---|---|---|
| **P0 — Concept screens** | 1–2 | Static high-fidelity mockups of 4 hero screens | Discovery interviewees | "Does this framing land? What's missing?" | 10+ interview reactions captured; hero screens revised once |
| **P1 — Clickable prototype** | 2–4 | Linked flows for morning triage + action lifecycle | Design-partner prospects (LOI conversations) | "Would you run your Monday through this?" | 3 LOI conversations run against it; triage flow validated or revised |
| **P2 — Working web prototype** | 4–10 | Real app, real scoring/detection/action logic, synthetic data, no live integrations | Design partners (closing), usability sessions | "Is the loop usable and habit-forming?" | Demo closes ≥1 design partner; triage task completable by a cold user in <10 min |
| **P3 — Integration-ready pilot** | 10–16 | Live connectors + CSV fallback, deployed to first design partner | First pilot brand | "Does it work on real data, and do they act through it?" | Pilot success criteria from 01 §6 measurable |

P0 and P1 run **in parallel with discovery interviews** (01 §6 weeks 1–8) — the prototype is an interview instrument, not a sequel to interviews.

### P0 — Concept screens (4 hero screens)

Executive command center, Location detail (with driver waterfall), Action Center queue, Reconciliation alert detail — the four screens that carry the differentiation thesis. Built as static screens with realistic Evergreen data (§5). Tooling: whichever is fastest for the team — Figma frames or coded static pages with the real component styling; if coded, they seed the P2 component library. Show in interviews *after* open-ended pain questions, never before (don't lead the witness).

### P1 — Clickable prototype

Links P0 screens plus ~6 supporting screens (alert feed, action detail, location list, franchisee home, compliance registry, score settings) into two walkable journeys: **morning triage** (§4.2 of the design plan) and **action lifecycle** (§4.3). Scripted, not free-roam. Kill rule: cap P1 at two weeks of effort — polish invested here is polish thrown away, since P2 rebuilds in code.

### P2 — Working web prototype

The real application minus live ingestion. Everything downstream of CONNECT is production-intent code: normalization, scoring engine, detection rules, action lifecycle, outcome checks, all screens from the design plan. Ingestion is faked via **mock connector adapters** that replay the synthetic dataset through the same adapter interface real connectors will implement (§4). This is the single most important architectural decision in the prototype: it makes P2 → P3 a connector-writing exercise, not a rebuild, and it makes demos deterministic.

### P3 — Integration-ready pilot build

Real connectors in this order (self-serve API access first, per 03 §1): **Jobber → QuickBooks Online → CallRail → Google Business Profile**, plus **CSV ingestion** with mapping UI, plus **ServiceTitan built against recorded API fixtures** (developer-program application submitted at week 1; if approval lands, swap fixtures for live calls — the adapter interface is identical either way). Auth hardening, per-role access enforcement, deployment to the first design partner with their real location roster.

## 2. Recommended stack (P2/P3)

Prototype-grade choices, chosen for speed with a credible path to production; re-evaluate at production hardening, not before.

| Layer | Choice | Rationale |
|---|---|---|
| App framework | **Next.js (App Router) + TypeScript**, single repo | One deployable for app + API routes; typed end to end; hires easily |
| UI | **Tailwind CSS + shadcn/ui** | Fast, owns-the-code component base to implement the §7 design tokens and 15-component inventory |
| Charts | **Recharts** | Covers every chart type in the dataviz standards (lines w/ reference areas for benchmark bands, bars, sparklines) without a licensing or learning tax |
| Database | **Postgres + Prisma** | Relational fits the franchise data model; Prisma migrations keep the schema legible as it evolves |
| Multi-tenancy | Row-scoped `brand_id` on every table, enforced in a data-access layer (single DB) | Correct isolation posture from day one without infrastructure overhead; schema-per-tenant is a production decision, not a prototype one |
| Background jobs | **pg-boss** (Postgres-backed queue) | Sync runs, score recomputation, outcome checks, notification dispatch — without adding Redis/infra to a prototype |
| Auth | **Auth.js** with email magic-link + role/tenant claims | Franchisee users must not require password ceremony; roles per design plan §3.3 |
| Notifications | Email via Resend; Slack via incoming webhooks (summaries + deep links only) | Matches MVP notification scope; Teams deferred |
| Deploy | **Vercel + Neon (managed Postgres)**; seeded preview environments | Every branch gets a demo URL with fresh Evergreen data — sales demos and usability tests never share mutable state |
| Testing | Vitest (scoring/detection engines), Playwright (triage + action-lifecycle journeys) | The engines are the trust surface — they get real unit coverage; the two hero journeys get E2E coverage |

## 3. Repository structure

```
/app                  # Next.js routes (franchisor app, franchisee portal, api)
/src
  /domain             # Pure logic, no framework imports — the product's brain
    /model            # Brand, Region, FranchiseeEntity, Location, MetricObservation,
                      # Score, Alert, Action, Requirement, SourceAuthority
    /scoring          # Deterministic score engine (config-driven weights, bands, cohorts)
    /detection        # Rule engine: threshold, trend, reconciliation, freshness rules
    /outcomes         # Baseline capture + review-window outcome checks
  /connectors
    /contract         # Connector adapter interface + normalization contract
    /mock             # Replay adapters over synthetic dataset (P2)
    /jobber /qbo /callrail /gbp /servicetitan   # Real adapters (P3)
    /csv              # CSV ingestion + mapping templates
  /notifications      # Email/Slack dispatch (summary + deep-link payloads)
/components           # Design-system components (§7 inventory) + screens
/jobs                 # pg-boss workers: sync, score, detect, outcome-check, notify
/seed                 # Evergreen synthetic-data generator (deterministic, seedable)
/e2e                  # Playwright journeys
```

`/src/domain` stays framework-free and fully unit-tested — it is the code that must survive past the prototype.

## 4. Architecture: the loop as code

```
CONNECT      ConnectorAdapter.pull(window) → RawRecord[]
NORMALIZE    Adapter.normalize(raw) → MetricObservation[] (canonical metrics,
             source-tagged, location-mapped via EntityMapping)
             SourceAuthority resolves which source wins per data domain;
             disagreements above tolerance emit ReconciliationCandidate
SCORE        ScoreEngine.compute(location, config, cohort) → Score
             (per-dimension driver contributions persisted, so the driver
             waterfall UI reads stored explanations, not recomputations)
DETECT       RuleEngine.evaluate(observations, scores) → Alert[]
             rule types: threshold | trend | reconciliation | freshness
ACT          Action lifecycle state machine (design plan §4.3), notification
             dispatch, escalation timers
MEASURE      On action close + review-window end: OutcomeCheck compares
             driving metric vs stored baseline → recovered | partial | not
```

Key contracts:

- **ConnectorAdapter interface** — `pull`, `normalize`, `healthcheck`, `entityCandidates` (for mapping). Mock and real adapters are indistinguishable to everything downstream. New integration = new adapter, nothing else changes (this operationalizes 02 §3's "adding a domain means adding connectors and rules").
- **MetricObservation** — `{location, metric, value, period, source, ingestedAt}`; append-only; scores and rules read observations, never raw source payloads.
- **Explanations are stored, not derived.** Score computation persists each driver's value, benchmark, and point contribution — the "no naked numbers" principle depends on this being cheap to render.
- **Score config is versioned** with effective dates (design plan §5.9's trust requirement).

## 5. Synthetic data: "Evergreen Home Services"

The demo dataset is a product artifact, not filler — it must survive scrutiny from operators who know real numbers.

- **Shape:** ~40 locations, 3 regions, ~30 franchisee entities (incl. 3 multi-unit owners), cohort mix (8 locations <18 months old), 18 months of daily/weekly history across jobs, bookings, calls, invoices, recognized revenue, reviews, spend (CSV-style), compliance requirements.
- **Embedded narratives** (each maps to a beat in the demo script §6):
  1. *The decliner:* Location "Mesa South" slides 82→66 over 60 days — missed-call rate rises first, booking conversion follows, then review sentiment; staffing note in history. The causal ordering must be visible in the charts.
  2. *The reconciliation catch:* "Tempe Central" shows an 11% ops-vs-accounting revenue gap opening 3 months ago (franchisee changed bookkeepers — chronic, growing).
  3. *The compliance cluster:* 6 locations with insurance certs expiring inside 30 days, 2 already expired, 1 belonging to a franchisee who also owns the declining location.
  4. *The benchmark star:* "Scottsdale North" — top performer whose driver profile (answer rate 96%, conversion 55%) sets the cohort P75 used in benchmark bands.
  5. *The proof of the loop:* one **already-completed** action pair in history — a call-handling review at "Gilbert East" whose driving metric recovered in its review window (outcome: recovered), and one that didn't (outcome: not recovered → follow-up action). The Action Center opens with the moat already demonstrated.
  6. *Ambient realism:* seasonality (HVAC summer peak), weekly cadence, noise, a few benign data gaps.
- **Generator:** one seedable deterministic script (`/seed`) with narrative parameters as config; regenerable on every deploy so every demo and test starts from identical state. Fictional names/geographies only; no real-brand data ever enters demo environments.

## 6. The 10-minute design-partner demo

Scripted against the embedded narratives; ends on the habit, not the dashboard.

1. **(1 min)** Command center: "Here's your Monday morning. Two locations moved, three alerts, one approval waiting."
2. **(2 min)** The decliner: click Mesa South's alert → driver waterfall → the missed-calls-first story in the charts. "You'd have found this in six weeks from the royalty report. Here it's day four."
3. **(2 min)** Create the action live: pre-filled from the alert, assign to the field consultant, 21-day review window, Slack notification fires on screen.
4. **(2 min)** The reconciliation catch: Tempe Central's $13.5K/month gap. "This is real money your royalty calc is missing. Nobody else surfaces this."
5. **(1.5 min)** Compliance registry: the insurance cluster → bulk evidence request to 6 locations in two clicks.
6. **(1.5 min)** Close on the loop: Gilbert East's completed action with **outcome: recovered**. "The system doesn't just find problems — it tells you whether the fix worked. This is what replaces the Monday spreadsheet." Show the Action Center outcome-rate strip.

## 7. Milestones and sequencing

| Week | Workstream | Deliverable | Exit gate |
|---|---|---|---|
| 1–2 | P0 + foundations | 4 hero mockups; repo + design tokens + Evergreen generator v1; ServiceTitan dev-program application submitted | Hero screens used in ≥3 interviews |
| 2–4 | P1 | Clickable triage + action-lifecycle journeys | Used in ≥3 LOI conversations; ≤2 weeks spent, hard stop |
| 4–6 | P2 core | Domain model, scoring + detection engines (unit-tested), mock adapters replaying Evergreen | Engines pass fixture tests; scores/alerts match narrative expectations exactly |
| 6–8 | P2 surfaces | Command center, location list/detail, alert detail, Action Center + lifecycle, notifications | Internal demo run end-to-end; Playwright journeys green |
| 8–10 | P2 complete | Compliance registry, franchisee portal, score settings + impact preview, integration-health (mock), demo polish | **Gate: demo closes a design partner; cold-user triage <10 min in usability tests** |
| 10–12 | P3 connectors I | Jobber + QuickBooks adapters live; CSV ingestion + mapping UI; entity-mapping resolution queue | Real brand's data flowing for ≥10 locations |
| 12–14 | P3 connectors II | CallRail + GBP adapters; ServiceTitan fixture adapter (or live if approved); onboarding wizard + consent board | Design partner onboarding completable without hand-holding on ≥1 franchisee-owned system |
| 14–16 | P3 pilot | Auth/role hardening, escalations, instrumentation (§8), deploy to design partner | **Gate: pilot live; 01 §6 success criteria being measured** |

Staffing assumption: 1–2 full-stack engineers + design support (or one AI-assisted builder); adjust timeline linearly, not scope.

## 8. Testing, instrumentation, and learning plan

- **Per-stage usability sessions** (3–5 users each at P1, P2-complete): participants = franchise ops people and field consultants from the interview pool, *not* teammates. Task scenarios: "It's Monday morning — find what needs attention and do something about it"; "Prep for a visit to Mesa South"; "You're the franchisee — complete your assigned task." Measures: triage completion <10 min, time-to-comprehension of the driver waterfall (<60 sec to correctly answer "why did this score drop?"), task-completion without prompting, franchisee-view sentiment (does it read as help or surveillance? — verbatims).
- **Engine correctness:** scoring and detection engines tested against hand-computed fixture expectations from the Evergreen narratives (Mesa South must score 66±1 with missed-calls as top negative driver — the demo depends on it).
- **Accessibility pass per stage:** axe automated run + manual keyboard-only triage walkthrough (design plan §10).
- **P2+/pilot instrumentation** (the kill/pivot sensors from 01 §6, built in before the pilot, not after): time-to-first-insight per brand; % of alerts actioned/snoozed/dismissed (dismiss-rate >50% on a rule type = rule tuning signal); % of actions acknowledged within 7 days (target ≥60%); field-consultant weekly active sessions (target ≥3/week); Action-Center-vs-dashboard session ratio — **the thesis metric**: if pilots view dashboards but don't run actions, the accountability-layer thesis is failing and the 01 §6 pivot conversation triggers.

## 9. Prototype scope guardrails

Not built at any prototype stage (mirrors 03 §1 and design plan §11): live Google/Meta Ads APIs (spend arrives via CSV), ADP/BambooHR, LMS connectors, Zendesk, HubSpot, review responding or any marketing write-action, Teams/Slack interactive approval cards (notifications are summary + link only), workforce screens, AI recommendation generation (the interfaces exist behind a feature gate; deterministic copy ships), native mobile apps, SSO/SCIM, schema-per-tenant isolation.

**Change control during design-partner work:** partner requests land in a backlog with a one-line rationale; nothing enters P2/P3 scope unless it blocks the CONNECT→MEASURE loop for the pilot. The weekly build review is the only place scope changes.

## 10. Prototyping-specific risks

| Risk | Mitigation |
|---|---|
| Demo data reads as fake to operators who know real numbers | Narrative generator reviewed by a home-services operator before first demo; seasonality/noise built in; fix ridiculed numbers immediately |
| ServiceTitan program approval slips past P3 | Fixture-built adapter + Jobber-first pilot brand selection; approval is an accelerator, not a dependency |
| P1 polish over-investment | Two-week hard cap; P1 is disposable by declaration |
| Entity mapping (external accounts ↔ locations) is harder than planned | It always is — usability-test the mapping screen at P2 with mock candidates; budget week 10–12 explicitly for the resolution queue |
| Design-partner scope creep | §9 change-control rule |
| Synthetic-to-real shock (real data is dirtier than Evergreen) | CSV validation preview + freshness/confidence machinery is built in P2 against *deliberately corrupted* generator variants (missing weeks, duplicate invoices, unmapped locations) |

## 11. Definition of done for the prototyping phase

The prototyping phase ends when: (1) one design partner is live on P3 with ≥10 locations and ≥3 connected systems; (2) the 01 §6 pilot success criteria are being measured by built-in instrumentation; (3) the P2 usability gates passed (cold-user triage <10 min, driver-waterfall comprehension <60 sec); and (4) `/src/domain` — model, scoring, detection, outcomes — is unit-tested and framework-free, ready to carry into the production build regardless of what the pilot teaches us about everything else.
