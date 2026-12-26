# Project 11 – Executive GRC Dashboard

**Scenario:** Northstar Community Health (fictional) | **Role:** Associate GRC Analyst | **Tools:** LibreOffice Calc, OpenProject CE, Git, Markdown/CSV, diagrams.net | **Timebox:** 3–4 working days

## Objective
Build a management-level view of open risks, high-risk findings, control status, overdue remediation, evidence collection, compliance progress and risk trends using synthetic project data.

## Step-by-step
1. Confirm audience, reporting period, decisions required and metric definitions with the sponsor.
2. Identify source-of-truth registers: risk, control matrix, evidence register, POA&M and vendor assessment.
3. Define each metric's numerator, denominator, status rules, refresh date and owner.
4. Reconcile source IDs and remove duplicate findings/actions before aggregation.
5. Calculate counts in LibreOffice Calc using filters, COUNTIF/COUNTIFS, pivot tables or equivalent.
6. Separate status from effectiveness: “implemented” is not automatically “effective.”
7. Display missing/late data transparently; do not convert unknown into zero or green.
8. Add trends only when at least two comparable reporting periods exist; the supplied trend file is illustrative synthetic history.
9. Write a short narrative: what changed, why it matters, decision needed, owner and due date.
10. Validate figures with source owners and document refresh date and limitations.
11. Export a redacted PDF/image for portfolio only if it contains synthetic data; preserve editable CSV/ODS sources.

## Metric definitions
- Open risks: risk records not formally closed.
- High-risk findings: open findings rated High/Critical using approved criteria.
- Control implementation: implemented controls divided by assessed applicable controls; show Not Assessed separately.
- Overdue remediation: open actions past approved target date as of report date.
- Evidence validation: validated evidence items divided by all requested/received items; report missing separately.
- Compliance progress: completed in-scope assessment activities / planned activities, not a certification percentage.
- Risk trends: movement in comparable risk scores/status over successive reporting periods.

## Files
- `dashboard-metrics.csv`: metric definitions and calculation approach.
- `dashboard-source-data.csv`: synthetic roll-up data.
- `risk-trend-history.csv`: illustrative quarterly history.
- `dashboard-build-guide.md`: Calc instructions and executive narrative.
- `illustrative-executive-dashboard.svg`: scenario visual mockup.

## Completion criteria
Every displayed number reconciles to a source register; formulas and definitions are documented; unknowns and limitations are visible; trend claims use comparable periods; management decisions are explicit.


## Scenario visual
![Illustrative executive dashboard overview](scenario-visuals/05-executive-dashboard-overview.svg)

See [dashboard source data](dashboard-source-data.csv), [metric definitions](dashboard-metrics.csv), [trend history](risk-trend-history.csv) and the [full dashboard mockup](illustrative-executive-dashboard.svg). All metrics are synthetic and should be recalculated from the working registers before use.


## Reconciliation note
The sample dashboard source file is a synthetic snapshot dated 25 December 2026. It shows 10 open risks, 4 high/critical findings, 2 implemented controls, 7 partially implemented controls, 2 not implemented controls, 6 not assessed controls, 4 validated evidence records, 8 partially validated records and 8 unavailable records. Recalculate these metrics from source registers after changing any sample records.
