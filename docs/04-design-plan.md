# Design Plan — Product & UX

This document specifies the design of the Systems Pulse application to the level a designer or engineer can build from. It covers the MVP surface defined in [03-mvp-and-roadmap.md](03-mvp-and-roadmap.md) and encodes the product principles and legal guardrails from [02-improved-concept.md](02-improved-concept.md). The build sequence for turning this design into a prototype is in [05-prototyping-plan.md](05-prototyping-plan.md).

## 1. Design goals and principles

Every design decision should be testable against these five principles, in priority order:

1. **Action-first.** Every screen answers three questions in this order: *who needs help, why, and what do we do about it.* If a screen shows data but offers no path to an action, it is a report, not Systems Pulse. The "create action" affordance is present anywhere a problem is visible.
2. **No naked numbers.** Every score, alert, and benchmark decomposes on interaction. A user must never be more than one click from "why is this number what it is." This is the trust requirement from 02 §4.1 made into a UI rule.
3. **Honest data.** Freshness, confidence, and source are always visible. Stale or missing data visibly degrades what's built on it (grayed scores, confidence badges) rather than silently blending in. Reconciliation disagreements are surfaced, never averaged away.
4. **Calm density.** The primary users live in this product daily. Prefer information-dense, low-chrome layouts (tables, small multiples, compact cards) over dashboard theatrics. Motion and color are reserved for state changes and severity, never decoration.
5. **Franchisee-safe framing.** The franchisee sees the same underlying data as the franchisor, presented as self-management, not surveillance: "your score, your drivers, your peers (anonymized), your tasks." Language rules in §9 apply everywhere.

## 2. Users and primary jobs

| Persona | Primary jobs in the product | Frequency | Primary surface |
|---|---|---|---|
| **VP Ops / founder** (buyer) | Morning triage; Monday network review; approve/assign escalations; watch outcome trends | Daily | Command center, Alerts, Action Center |
| **Field consultant** | Prep for location visits; track follow-ups for their territory; close actions with evidence | Daily | Location detail, Action Center (filtered to territory) |
| **Franchisee / operator** | See own score and drivers; complete assigned tasks; compare against peers; submit evidence | Weekly + on notification | Franchisee portal |
| **Brand admin** (often same person as VP Ops early) | Connect systems; map locations; configure score weights, thresholds, source-of-truth rules; manage users | Setup + occasional | Settings, Integrations, Onboarding wizard |

Design implication: the franchisor app optimizes for **daily triage speed**; the franchisee portal optimizes for **clarity and low friction on rare visits**; settings optimize for **guided correctness** (an admin misconfiguring score weights damages trust network-wide, so configuration flows include previews of impact).

## 3. Information architecture

### 3.1 Sitemap (franchisor app)

```
Systems Pulse (brand-scoped workspace)
├── Home — Executive command center
├── Locations
│   ├── List (score grid: sort/filter/cohort/region)
│   └── Location detail
│       ├── Overview (score decomposition, trends)
│       ├── Metrics (per-dimension drill-down)
│       ├── Actions & history
│       └── Data sources (per-location connection status)
├── Actions (Action Center)
│   ├── Queue (mine / team / all, by status)
│   └── Action detail (incl. outcome check)
├── Alerts
│   ├── Feed (severity, type, state)
│   └── Alert detail (incl. reconciliation view)
├── Compliance
│   ├── Requirement registry (by requirement / by location)
│   └── Requirement detail (evidence, expiry, history)
├── Integrations
│   ├── Connections & health
│   └── CSV / report ingestion (upload + mapping templates)
└── Settings
    ├── Score configuration (weights, bands, cohort rules) + impact preview
    ├── Detection rules (thresholds, trends, reconciliation tolerances)
    ├── Source-of-truth map (authority per data domain)
    ├── Organization (regions, territories, franchisee entities, locations)
    ├── Users & roles
    └── Notifications (email / Slack / Teams routing)
```

### 3.2 Franchisee portal (scoped subset, same app, role-gated)

```
My Location(s)
├── Home — My Pulse (score, drivers, trend, anonymized peer benchmark)
├── My Tasks (assigned actions, evidence submission)
├── My Metrics (own data only, all four dimensions)
└── My Compliance (requirements, expiries, upload evidence)
```

Multi-unit owners see a mini location-list scoped to their entities.

### 3.3 Role-visibility matrix

| Surface | Brand admin | VP Ops | Field consultant | Franchisee |
|---|---|---|---|---|
| Command center | ✔ | ✔ | territory-scoped variant | ✖ |
| All locations | ✔ | ✔ | territory only | own only |
| Peer locations' identities in benchmarks | ✔ | ✔ | ✔ (territory) | ✖ (anonymized) |
| Action Center (all) | ✔ | ✔ | territory | own tasks only |
| Compliance registry | ✔ | ✔ | territory | own only |
| Integrations & health | ✔ | read | read | own connections only |
| Settings / score config | ✔ | read | ✖ | ✖ |

### 3.4 Navigation model

Persistent left rail (collapsible) with the seven top-level areas; global header with brand switcher (future multi-brand), search (locations, franchisees, actions), and an alert bell. Breadcrumbs on drill-down. Every entity (location, action, alert, requirement) has a stable URL — deep links are the payload of all notifications (02 §3.5: chat gets summaries and links only).

## 4. Core UX flows

### 4.1 Brand onboarding and connection (admin, wizard)

1. **Brand profile** — name, vertical, regions/territories (CSV import or manual).
2. **Location roster** — import locations + franchisee entities (CSV template); assign to regions and owners.
3. **Connect systems** — per system: franchisor-level OAuth where the brand holds credentials (ServiceTitan enterprise, GBP org account); per-franchisee consent where accounts are franchisee-owned (QuickBooks). For franchisee-owned systems the wizard generates **batch consent invitations**: personalized links emailed to each franchisee, tracked on a consent board (invited / connected / declined / no response) with reminder scheduling. The invitation leads with the franchisee benefit: "connect to get your own live dashboard and peer benchmarks."
4. **Entity mapping** — match external identities (ServiceTitan business units, QuickBooks company files, CallRail companies, GBP listings) to Systems Pulse locations. Auto-match by name/address with confidence scores; manual resolution queue for the rest. *This mapping screen is the highest-risk usability moment of onboarding — test it early (05 §8).*
5. **Score setup** — start from the vertical's default weights/bands/cohort rules; show a **preview against already-synced data** ("with these weights, your network scores 58–91, median 74") before committing.
6. **First-sync progress** — visible backfill progress per source; the wizard ends by surfacing the first three insights found ("2 reconciliation alerts, 1 location below booking-conversion threshold") — time-to-first-insight is a product KPI (01 §6), so the design celebrates it.

States: every step savable and resumable; connection failures show remediation guidance, not raw errors.

### 4.2 Morning triage (VP Ops, daily loop)

1. Open Home → **What changed** strip on top: new alerts since last visit, score movers (±3+ points), actions awaiting approval, overdue actions.
2. Click an alert → alert detail: what fired, driving metric chart with threshold line, affected location context (score trend, open actions, recent history — "has this happened before?").
3. One-click paths from alert detail: **Create action** (pre-filled from alert: type, location, driving metric, suggested assignee from territory map, review window), **Snooze** (with required reason + duration), **Dismiss** (required reason; dismissals feed rule-tuning).
4. Created action → notification dispatched → alert state moves to "actioned," linked to the action for lifecycle tracking.

Target: a 40-location network triaged in under 10 minutes. Measure this in usability tests.

### 4.3 Action lifecycle (all roles)

```
Draft → Assigned → In progress → Evidence submitted → Closed → Outcome check (auto, after review window)
```

1. **Create** — from an alert (pre-filled) or manually. Required: location, type, assignee, deadline, driving metric + review window (defaulted by type; can be "none" for pure compliance tasks).
2. **Notify** — assignee gets email/Slack summary + deep link. Franchisee assignees land in the portal task view.
3. **Work & evidence** — assignee updates status, adds comments/files (insurance cert, call-recording review notes). Evidence requests specify what artifact is expected.
4. **Close** — closer records disposition (done / done differently / won't do + reason).
5. **Outcome check** — at review-window end, the system compares the driving metric against its pre-action baseline and records **recovered / partial / not recovered** on the action, automatically. Surfaced on the action, the location history, and aggregated in outcome reporting. This step is the moat (02 §7) and must feel effortless — zero extra user work.

Overdue escalation: configurable — reminder at T-2 days, escalation notification to the assignee's manager/VP Ops at deadline+N.

### 4.4 Reconciliation investigation (VP Ops / finance-minded admin)

1. Reconciliation alert: "Location 014: ServiceTitan invoiced $118,400 vs QuickBooks recognized $104,900 for June — 11.4% gap (tolerance 5%)."
2. Alert detail shows a **two-column comparison**: each side's total, record counts, sync freshness, and the month-by-month gap history (is this chronic or new?).
3. Drill-down: largest contributing records where matching is possible (unmatched invoices by amount/date); where record-level matching isn't possible, show side-by-side monthly series.
4. Resolution paths: **Create data-quality action** (assign bookkeeping catch-up to franchisee), **Adjust tolerance** (admin-gated), **Mark explained** (required note, e.g. "timing: deposits recognized in July" — recurs next period if gap persists).

### 4.5 Franchisee task completion (franchisee, notification-driven)

1. Email/portal notification → My Tasks → task detail: what's asked, why (linked driver/standard, phrased per §9), deadline, evidence expected.
2. Upload/submit → confirmation → status visible to assigner. No dead ends: every task detail shows who to contact with questions.

### 4.6 CSV fallback ingestion (admin)

1. Integrations → CSV ingestion → pick data domain (financials, marketing spend, training roster, compliance attestations).
2. Upload → column-mapping screen with saved per-brand templates → validation preview (rows parsed, rows rejected + why, locations matched/unmatched) → commit.
3. Committed data enters the same normalize→score pipeline with source tag `csv:<template>`; freshness tracking applies (an expected-monthly CSV that's 45 days old degrades confidence like a broken API sync).

## 5. Screen specifications

For each screen: purpose, layout, content, states, primary actions. All screens desktop-first (§8.4).

### 5.1 Executive command center (Home)

- **Purpose:** answer "what changed, who needs help, what needs my decision" in one screen.
- **Layout:** three bands. (1) **What changed** strip — new alerts, score movers, pending approvals, overdue actions as four compact stat tiles with deep links. (2) **Network pulse** — brand score tile (big number + 90-day sparkline + confidence badge) beside a region comparison row (small multiples: score + trend per region) and dimension summary (four dimension tiles, each with network median + distribution strip). (3) **Attention lists** — two side-by-side ranked tables: *Locations at risk* (score, 30-day delta, top negative driver, open-action count) and *Actions needing attention* (awaiting approval / overdue).
- **States:** first-run (pre-data) shows onboarding progress instead; degraded-data shows per-tile confidence badges; empty attention lists celebrate ("no locations below threshold — network stable").
- **Primary actions:** click-through everywhere; create action from any at-risk row.

### 5.2 Location list

- **Purpose:** the sortable, filterable score grid — the fair-comparison surface.
- **Layout:** dense table; columns: location, region, franchisee entity, cohort badge (new/mature), Pulse Score (band-colored chip + 30-day delta arrow), four dimension mini-scores, top negative driver (text), open actions, data freshness dot. Filters: region, cohort, score band, franchisee entity, "has stale data," "has open compliance gaps." Saved views (e.g., "my territory," "new stores").
- **States:** stale-data rows show grayed score chips with tooltip ("Score confidence low: QuickBooks last synced 21 days ago").
- **Primary actions:** row click → location detail; multi-select → bulk action creation (e.g., evidence request to 12 locations with expiring insurance).

### 5.3 Location detail

- **Purpose:** the complete operating profile; the field consultant's visit-prep page.
- **Layout:** header (name, region, franchisee entity + other locations owned, cohort badge, score chip + delta, freshness summary). Tab 1 **Overview**: score decomposition — four dimension rows, each expanding to a **driver waterfall** (each driver: current value, cohort benchmark, points contribution +/−, 90-day sparkline); right rail: open actions, recent alerts, upcoming compliance expiries, last visit notes. Tab 2 **Metrics**: full charts per dimension (trend lines with benchmark bands, threshold annotations). Tab 3 **Actions & history**: timeline of alerts, actions, outcomes for this location — "what have we tried and did it work." Tab 4 **Data sources**: per-source connection status, last sync, per-domain authority (read-only view of the source-of-truth map as it applies here).
- **States:** each dimension renders independently — a broken QuickBooks connection grays only Financial, with remediation link.
- **Primary actions:** create action (context-prefilled), export visit-prep brief (print/PDF of overview + open items).

### 5.4 Action Center — queue

- **Purpose:** replace the Monday spreadsheet; the accountability work queue.
- **Layout:** left: filters (status, assignee, location, type, overdue, awaiting approval). Main: grouped list (by status default; by assignee or location toggle). Each card: title, location chip, assignee avatar, deadline (relative, red when overdue), driving metric + review window, status. Top strip: counts by status + median days-to-close + outcome-rate summary (recovered/partial/not, trailing 90 days) — the loop's health, always visible.
- **Primary actions:** open detail; inline status change; bulk reassign.

### 5.5 Action detail

- **Purpose:** single source of truth for one piece of accountability work.
- **Layout:** header (title, status stepper: draft→assigned→in progress→evidence→closed→outcome). Body: description, origin alert link, driving metric chart **with action-creation date annotated** and review window shaded; evidence thread (comments + files); audit trail. Footer after close: outcome panel — baseline vs review-window value, verdict badge (recovered/partial/not), link to "similar past actions and their outcomes" (playbook memory, 02 §7).
- **States:** overdue banner; awaiting-approval banner with approve/return controls for approvers.

### 5.6 Alert detail (incl. reconciliation view)

- **Purpose:** from "something fired" to "I understand it and acted" in one screen.
- **Layout:** what fired (rule, in plain language: "Missed-call rate 31% exceeded 15% threshold for 2 consecutive weeks"); driving chart with threshold line and firing window highlighted; location context strip (score, trend, open actions, prior occurrences of this alert type); reconciliation alerts swap the chart for the two-column comparison of §4.4. Footer: Create action / Snooze / Dismiss (reasons required), prior handling of similar alerts.

### 5.7 Compliance registry

- **Purpose:** who owes what, what's expiring, what's missing — without email chasing.
- **Layout:** matrix view toggle: **by requirement** (rows = requirements: insurance cert, signed amendment, training attestation; columns = summary counts: compliant / expiring ≤30d / expired / missing / evidence pending) and **by location** (rows = locations, columns = requirements, cells = status dots). Requirement detail: per-location list with evidence links, expiry dates, DocuSign envelope status where applicable, action history.
- **Primary actions:** bulk evidence request (creates actions + notifications); add/edit requirement (admin); export compliance report (CSV/PDF for counsel/renewals).

### 5.8 Integration health

- **Purpose:** honest plumbing status; broken pipes are shown, never silently tolerated (02 §3.1).
- **Layout:** per-source cards (logo, status: healthy / degraded / broken / pending-approval, last successful sync, records last 24h, locations covered vs expected); below, per-location connection matrix (rows = locations, columns = sources, cells = freshness dots) — instantly shows "6 locations never connected QuickBooks." CSV ingestion status appears as sources here too.
- **Primary actions:** reconnect (re-OAuth), send/remind consent invitation, view sync log, open mapping resolution queue (unmatched entities badge).

### 5.9 Score settings (admin)

- **Purpose:** configure without breaking trust.
- **Layout:** four dimension panels — weights (sum-to-100 slider group), driver list per dimension with per-driver weight/threshold, score bands (excellent/healthy/watch/at-risk boundaries), cohort rules (new-location ramp duration, ramp benchmark curve). Right rail, always visible: **live impact preview** — network score distribution before/after, top 5 locations whose band would change. Publishing a change requires a note; changes are versioned and the effective-date is annotated on all historical score charts (a score that silently redefines itself is a trust-killer).
- **Primary actions:** save draft, preview, publish (with note), view change history.

### 5.10 Franchisee home ("My Pulse")

- **Purpose:** self-management view; the consent carrot (02 §4.6).
- **Layout:** own score (big, band-colored, 90-day trend); "what's moving your score" — top 3 positive and top 3 negative drivers with plain-language explanations and anonymized cohort comparison ("your booking conversion: 38%; similar locations: 47%"); My Tasks summary; upcoming compliance expiries. No network rankings, no other locations' identities, no punitive language (§9).
- **Primary actions:** open tasks, drill into own metrics, upload evidence.

### 5.11 Onboarding wizard

Specified as flow §4.1; visually a full-screen stepped wizard with progress rail, resumable, each step independently completable.

## 6. Pulse Score visualization system

One visual grammar for the score at every altitude:

| Altitude | Rendering |
|---|---|
| Brand | Large numeral + band color + 90-day sparkline + confidence badge |
| Region | Small-multiple tiles (numeral, delta arrow, mini-sparkline) in a comparable row |
| Location (in lists) | Score chip: band-colored pill containing numeral + delta arrow |
| Dimension | Four fixed-order tiles (Financial, Operations, Marketing, Customer) — order never changes, so users build spatial memory |
| Driver | Waterfall row: driver name, current value, benchmark, signed point contribution bar, sparkline |

Rules:

- **Level + trend always together.** A score never renders without its delta/sparkline (02 §4.4: a falling 66 ≠ a rising 66). Movers are defined by delta, not level.
- **Bands, not gradients.** Four named bands with fixed boundaries from score settings. Band colors are the *only* place score-semantic color appears; all other charts use neutral series colors so severity color retains meaning.
- **Confidence is part of the number.** Freshness/completeness of inputs renders as a badge (● full / ◐ partial / ○ low) beside every score; low-confidence scores desaturate. Tooltip enumerates which inputs are stale/missing.
- **Cohort badge adjacent to score** wherever cross-location comparison is possible (new-store scores are never visually interleaved with mature-store scores without the badge).
- **Benchmarks render as bands, not lines** (cohort P25–P75 shaded region behind the location's line) so "normal range" is visible, not just the median.

## 7. Design system foundations

- **Tokens:** neutral-first palette; one brand accent (interactive elements); four score-band colors chosen to remain distinguishable under color-vision deficiency — blue-green for excellent/healthy end, amber and a red-violet for watch/at-risk (never pure red/green adjacency), always paired with the band name or icon shape (redundant encoding). Semantic tokens for severity (info/warn/critical) reused by alerts and freshness. Light and dark themes from the same token set; charts read correctly in both.
- **Typography:** single sans family; tabular figures mandatory in all tables/tiles; type scale ~12/13/14/16/20/28; dense line heights in tables.
- **Spacing/density:** 4px base grid; default density compact (tables ~36px rows); franchisee portal uses comfortable density (~44px) — different audiences, different rhythm.
- **Dataviz standards:** line charts for time series (with threshold/annotation support), horizontal bars for cross-location comparison, waterfall bars for driver contributions, dot matrices for status grids (compliance, connections), sparklines everywhere a trend accompanies a number. No pies, no gauges, no 3D. Tooltips show exact values + date + source tag. All charts must degrade gracefully to "insufficient data" states rather than plotting misleading partial series.
- **Component inventory (build order for the prototype):** ScoreChip, DimensionTile, DriverWaterfallRow, SparklineStat, ConfidenceBadge, CohortBadge, FreshnessDot, AlertBanner, ActionCard, StatusStepper, BenchmarkBand chart wrapper, StatusDotMatrix, EntityMappingRow, ConsentBoard, StatTile. These 15 components cover ~90% of the screens above.

## 8. Platform and responsive strategy

1. **Desktop-first web app** — triage and configuration are desktop jobs.
2. **Tablet-friendly location detail and Action Center** — field consultants work from tablets on site visits; these two surfaces must be fully usable at 768px+.
3. **Mobile-readable franchisee portal and notifications** — franchisees will open tasks from phone email; task detail and evidence upload must work at 375px. Full mobile apps are out of scope for the prototype.
4. Print/PDF stylesheet for the visit-prep brief and compliance export.

## 9. Content and tone guidelines (legal guardrails as copy rules)

These rules encode 02 §6 and apply to all system-generated text — alerts, recommendations, task templates, notifications:

1. **Brand-standard framing, franchisee-owned remedies.** ✅ "Location 022 is below the brand's call-answer standard (69% vs 85% standard). Recommended: franchisee reviews call handling process." ❌ "Tell dispatcher to answer faster." ❌ Any text that names or targets an individual franchisee employee.
2. **Recommendations recommend; they never instruct operations.** System verbs: *review, assess, submit, provide evidence, schedule a discussion*. Forbidden verbs toward franchisee staff: *hire, fire, discipline, schedule, assign* (the system cannot express employment actions — enforced by template design, not just guideline).
3. **Data speaks in observations, not accusations.** ✅ "QuickBooks shows no recorded revenue for 19 days." ❌ "Franchisee has failed to do bookkeeping."
4. **Every claim carries its evidence.** Alert copy always includes metric, value, threshold/benchmark, and period — no vibes.
5. **Franchisee-facing copy is developmental.** "What's moving your score" not "violations"; "peer range" not "you rank 34th of 40."
6. All action/playbook templates get one franchise-counsel review pass before pilot (03 phase 0), then are reused.

## 10. Accessibility

WCAG 2.1 AA target: full keyboard navigation of tables and queues (triage without a mouse), visible focus states, ARIA landmarks per nav region, 4.5:1 contrast in both themes, redundant encoding for all state colors (icon/label + color), chart data available as accessible tables (also serves export), reduced-motion respect. Test with axe + manual keyboard pass per prototype stage (05 §8).

## 11. Traceability

Every screen above maps to an MVP capability in 03 §1 (no screen exists for deferred scope); every P2 build item in 05 maps back to a screen or flow here. The not-designed list matches 03's not-building list: no ads-management UI, no review-response composer, no workforce screens, no chat approval cards, no AI chat surface (the AI layer, when enabled, renders as explanation text within existing alert/score components — it gets no new surface in the MVP).
