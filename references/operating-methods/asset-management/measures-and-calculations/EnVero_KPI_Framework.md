[Home](../../../../README.md) · [Reference index](../../../README.md)

> Reading copy of the company source. Its scope and status remain unchanged.

# EnVero KPI library

> **Source document**\
> **What it is for:** Define every measure EnVero uses in asset management service design, by formula identity, and point to its exact calculation and thresholds.\
> **Status:** Reference. The working measures library; formula conflicts, thresholds and execution keep their recorded review statuses.\
> **Part of:** [Asset management methods](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/asset-management/README.md), paired with the [calculation specification](EnVero_Calculation_Spec.md)

**13 October scoped definitions — K570/K571:** Recorded approvals (original reference outside this batch: `../_control/metric-conventions-rulings-2026-10-13.json`) settle nonpositive-prior NOI display at F-R07/F-P17 and the operating-cash/contribution/distribution distinction at F-D05. The owning calculation sections carry the exact definitions; this does not approve historical targets or demonstrate a running calculator.

**Working adaptation v0.6 · Reviewed 7 October 2026 · Service Lead / EV-009.**
Matthew reports prior approval of the supplied KPI set and has authorized the EnVero name and editorial cleanup. All supplied metric occurrences remain visible below. This is a useful library for service design; detailed formula conflicts, thresholds, cadence, package inclusion and execution still have the statuses recorded in the [review](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/asset-management/measures-and-calculations/evidence/KPI-AND-CALCULATION-REVIEW.md>).

**Current definition update:** K269 resolves the GPR / Total Potential Rent naming distinction. Use the [owning calculation definition](<EnVero_Calculation_Spec.md#current-rent-definitions--k269>). K267–K274 also qualify initial review depth and defer account mapping; the answer record (original reference outside this batch: `../_control/service-financial-answers-2026-10-06.json`) preserves exact scope. Retained legacy formula/threshold text is not authority to bypass these choices.

**K292–K297 update, 7 October:** Exact scoped rulings (original reference outside this batch: `../_control/lease-economics-answers-2026-10-07.json`) approve the linked concession views, documented strategy spot checks and required physical/economic occupancy comparison. [F-R06](<EnVero_Calculation_Spec.md#f-r06>) owns the corrected no-double-vacancy calculation. K403 now selects income basis as the primary [F-O02](<EnVero_Calculation_Spec.md#f-o02>) view; client source/account mapping remains a gate. Offline fixture evidence (original reference outside this batch: `../_control/lease-economics-formula-checks-2026-10-07.json`) checks selected expressions and guards, not an operating engine.

**K298–K306 update, 7 October:** The renewal/marketing rulings (original reference outside this batch: `../_control/leasing-retention-answers-2026-10-07.json`) settle matched renewal cohorts, the current expiration rule and calendar and lag-aware marketing outcomes. F-O05/F-O07/F-O10 below own the method requirements; exact input/calculation tests remain. K299 requires the dedicated trade-out section (original reference outside this batch: `LEASING-RETENTION-REVIEW.md#dedicated-lease-trade-out-section`); its additional conventions are still proposed.

**K307–K312 update, 7 October:** Owner answers (original reference outside this batch: `../_control/tradeout-turnover-answers-2026-10-07.json`) confirm monthly trade-out source, visible difficult cases, distinct resident/lease categories and dual rent comparisons. F-O08 now preserves requested monthly/YTD turnover; K313 subsequently approves the actual move-out method; exact technical boundaries remain. No property data or implementation was tested.

**K313–K315 update, 7 October:** Scoped answers (original reference outside this batch: `../_control/unit-downtime-answers-2026-10-07.json`) approve actual monthly/YTD move-out-based turnover and narrow routine turn work. F-O08 owns the turnover definition; deeper supported-loss investigation applies proportionately. No standard make-ready duration/cost, whole procedure or live test is inferred.

## How to use this library

One formula ID is reused by many cards and views. The source-row IDs below identify occurrences, not unique KPIs, workflows or tasks. A repeated view does not create another executable task. Keep definitions here, calculation detail in the linked specification, current scoped thresholds in [09_threshold-register.md](<../service-cards/09_threshold-register.md>), and work performed/evidence in the relevant work instance outside this business-planning library. No resident-level records belong here.

The legacy “Tier 1 / Tier 2” labels described data availability and build priority. They are not the EnVero 0.50%, 0.75% or 1.00% service packages. Exact task-to-tier mapping remains in the existing service review. Fund/investor capabilities are optional scoped work; energy-efficiency metrics do not adopt the separate energy opportunity.

Every output needs the metric and formula version, reporting period/as-of date, source revision, accounting and denominator basis, units, actual versus scenario status, missing inputs, and review/release evidence. A label or high score does not establish verified performance.

## Retained metric catalogue

The service links are proposed routing, not completed child-task equivalence or new scope approval. Legacy numerical alerts and source cadence are preserved in the comparison register; they are not copied here as a second policy list.


### Category 1 — Revenue Performance

| Source occurrence | Metric / ownership question | Calculation | Candidate service |
|---|---|---|---|
| KPI-S3-L199 | **Loss to lease** — Where do comparable base rents differ from the market reference, separately from concessions and turn costs? | [F-R01](<EnVero_Calculation_Spec.md#f-r01>) | SV-06 |
| KPI-S3-L200 | **New-lease trade-out** — What rent change did replacement leases achieve? | [F-R02](<EnVero_Calculation_Spec.md#f-r02>) | SV-05, SV-06 |
| KPI-S3-L201 | **Renewal trade-out** — What rent change did renewals achieve? | [F-R02b](<EnVero_Calculation_Spec.md#f-r02b>) | SV-05, SV-06 |
| KPI-S3-L202 | **Blended trade-out** — What is the combined pricing result, with both cohorts still visible? | [F-R02c](<EnVero_Calculation_Spec.md#f-r02c>) | SV-06 |
| KPI-S3-L203 | **Effective versus face rent** — What is the monthly rent after allocating contractual concessions? | [F-R03](<EnVero_Calculation_Spec.md#f-r03>) | SV-06 |
| KPI-S3-L204 | **Concession burn-off timeline** — When do actual concession obligations and cash effects change? | [F-R04](<EnVero_Calculation_Spec.md#f-r04>) | SV-06, SV-04 |
| KPI-S3-L205 | **Downward trade-out — face rent** — What share of comparable lease events reduced face rent? | [F-R05](<EnVero_Calculation_Spec.md#f-r05>) | SV-06 |
| KPI-S3-L206 | **Downward trade-out — net-effective rent** — Are concessions concealing negative lease economics? | [F-R05b](<EnVero_Calculation_Spec.md#f-r05b>) | SV-06 |
| KPI-S3-L207 | **Rental revenue per available unit** — What rental income is produced per total unit, separately from other income? | [F-R06](<EnVero_Calculation_Spec.md#f-r06>), [F-R06b](<EnVero_Calculation_Spec.md#f-r06b>) | SV-03 |
| KPI-S3-L208 | **Same-store NOI growth** — How did comparable properties perform against the same prior period? | [F-R07](<EnVero_Calculation_Spec.md#f-r07>) | SV-03, SV-02 |
| KPI-S3-L209 | **Ancillary revenue per unit** — Which ancillary programs generate income, with what adoption and cost? | [F-R08](<EnVero_Calculation_Spec.md#f-r08>) | SV-11 |
| KPI-S3-L210 | **Utility recovery rate** — How does statement utility reimbursement compare with utility expense, and what do separately supported collections show? | [F-R09](<EnVero_Calculation_Spec.md#f-r09>) | SV-11 |
| KPI-S3-L211 | **Gross potential rent** — What rent potential and contractual rent base are we using? | [F-R10](<EnVero_Calculation_Spec.md#f-r10>) | SV-03, SV-06 |
| KPI-S3-L212 | **Gain to lease** — Which occupied leases exceed supported market rent and face renewal risk? | [F-R11](<EnVero_Calculation_Spec.md#f-r11>) | SV-06 |
| KPI-S3-L213 | **Rental income leakage** — What reduces rent potential, without double-counting accounting loss and opportunity? | [F-R13](<EnVero_Calculation_Spec.md#f-r13>) | SV-03, SV-06 |
| KPI-S3-L214 | **Concession burn rate** — What concession balance remains and how quickly is it used? | [F-R12](<EnVero_Calculation_Spec.md#f-r12>) | SV-06, SV-04 |
| KPI-S3-L215 | **Other income as share of EGI** — How does ancillary income contribute to revenue and compare with budget? | [F-R15](<EnVero_Calculation_Spec.md#f-r15>) | SV-11 |

### Category 2 — Occupancy & Retention

| Source occurrence | Metric / ownership question | Calculation | Candidate service |
|---|---|---|---|
| KPI-S3-L220 | **Physical occupancy** — How many units are occupied, with the full denominator and exclusions visible? | [F-O01](<EnVero_Calculation_Spec.md#f-o01>) | SV-05 |
| KPI-S3-L221 | **Economic occupancy** — How does reconciled net rental income after applicable rental deductions compare with market potential and physical occupancy, with supported cash collections shown separately? | [F-O02](<EnVero_Calculation_Spec.md#f-o02>) | SV-03, SV-07 |
| KPI-S3-L222 | **Leased percentage / forward pipeline** — Which distinct units have signed lease coverage, including future move-ins? | [F-O03](<EnVero_Calculation_Spec.md#f-o03>) | SV-05 |
| KPI-S3-L223 | **Occupied-unit economic exposure — separate views** — What do the existing collections, rent-gap and concession views show, with actual dollars and linked follow-through? No combined shadow-vacancy score (EXPOSURE-VIEWS-R01). | [F-O04](<EnVero_Calculation_Spec.md#f-o04>) | SV-07, SV-06 |
| KPI-S3-L224 | **Shadow vacancy — forward pipeline** — Which units face an uncovered upcoming vacancy or marketing gap? | [F-O04b](<EnVero_Calculation_Spec.md#f-o04b>) | SV-05 |
| KPI-S3-L225 | **Lease expiration concentration** — Where do expirations bunch in calendar and rolling windows? | [F-O05](<EnVero_Calculation_Spec.md#f-o05>) | SV-05 |
| KPI-S3-L226 | **At-risk revenue** — What forward revenue exposure is supported under stated assumptions? | [F-O06](<EnVero_Calculation_Spec.md#f-o06>) | SV-06, SV-07 |
| KPI-S3-L227 | **Renewals and retention** — Show actual signed-renewal, confirmed continuation, departure, transfer and unresolved counts for the same expiration cohort; keep renewal acceptance distinct from retention. | [F-O07](<EnVero_Calculation_Spec.md#f-o07>) | SV-05 |
| KPI-S3-L228 | **Renewal versus new-lease rent change** — Is retention pricing diverging from replacement-lease pricing? | [F-R02](<EnVero_Calculation_Spec.md#f-r02>), [F-R02b](<EnVero_Calculation_Spec.md#f-r02b>) | SV-06 |
| KPI-S3-L229 | **Turnover rate** — Show actual monthly move-outs / firm reporting-month total residential units, with counts visible; retain clearly labeled YTD counts/rate and monthly history. No average-inventory denominator. | [F-O08](<EnVero_Calculation_Spec.md#f-o08>) | SV-05, SV-10 |
| KPI-S3-L230 | **Average days vacant** — How long is the complete move-out-to-move-in gap, separately from actual make-ready time? | [F-O09](<EnVero_Calculation_Spec.md#f-o09>) | SV-05, SV-10 |
| KPI-S3-L231 | **Leasing velocity and lead volume** — How do inquiries, qualified leads, applications and leases change across time? | [F-O10](<EnVero_Calculation_Spec.md#f-o10>), [F-O13](<EnVero_Calculation_Spec.md#f-o13>) | SV-05 |
| KPI-S3-L232 | **Lead-to-lease conversion** — How effectively do comparable qualified-lead cohorts become leases? | [F-O10](<EnVero_Calculation_Spec.md#f-o10>) | SV-05 |
| KPI-S3-L233 | **Net Promoter Score** — What does resident feedback say, with sample size and survey bias visible? | GAP-NPS (specification gap) | SV-10, SV-09 |
| KPI-S3-L234 | **Inquiry response time** — How quickly are inquiries meaningfully answered, including unanswered cases? | [F-O11](<EnVero_Calculation_Spec.md#f-o11>) | SV-05, SV-09 |
| KPI-S3-L235 | **Pre-leasing depth** — How much specific upcoming lease exposure is covered by signed leases? | [F-O12](<EnVero_Calculation_Spec.md#f-o12>) | SV-05 |

### Category 3 — Expense Management

| Source occurrence | Metric / ownership question | Calculation | Candidate service |
|---|---|---|---|
| KPI-S3-L240 | **NOI versus budget** — What explains favorable and adverse operating variances? | [F-E01](<EnVero_Calculation_Spec.md#f-e01>) | SV-03, SV-02 |
| KPI-S3-L241 | **Operating expense ratio** — How much revenue is consumed by operating expense on a consistent basis? | [F-E02](<EnVero_Calculation_Spec.md#f-e02>) | SV-03, SV-08 |
| KPI-S3-L242 | **Controllable / non-controllable variance** — Which changes reflect markets, owner decisions or PM execution? | [F-E03](<EnVero_Calculation_Spec.md#f-e03>) | SV-08, SV-09 |
| KPI-S3-L243 | **Expense per unit by category** — Where are expenses unusual after matching period, asset and accounting basis? | [F-E04](<EnVero_Calculation_Spec.md#f-e04>) | SV-03, SV-08 |
| KPI-S3-L244 | **Maintenance cost per unit** — What do maintenance costs and their drivers show? | [F-E04](<EnVero_Calculation_Spec.md#f-e04>) | SV-10, SV-08 |
| KPI-S3-L245 | **Work-order close time** — How quickly are issues actually resolved, by priority? | [F-E05](<EnVero_Calculation_Spec.md#f-e05>) | SV-10, SV-09 |
| KPI-S3-L246 | **Work-order cost per unit** — What is work-order cost, including emergency versus routine work? | GAP-WO-COST (specification gap) | SV-10, SV-08 |
| KPI-S3-L247 | **Turn cost efficiency** — How do comparable completed turns perform against their scope and budget? | [F-E06](<EnVero_Calculation_Spec.md#f-e06>) | SV-10 |
| KPI-S3-L248 | **Insurance cost per unit** — What explains insurance expense and renewal changes? | [F-E12](<EnVero_Calculation_Spec.md#f-e12>) | SV-14 |
| KPI-S3-L249 | **Bad-debt expense** — What losses were recognized, separately from amounts still owed? | [F-E07](<EnVero_Calculation_Spec.md#f-e07>) | SV-07, SV-03 |
| KPI-S3-L250 | **Marketing cost per lease** — Does marketing spending produce qualified lease outcomes? | [F-E11](<EnVero_Calculation_Spec.md#f-e11>) | SV-05, SV-06 |
| KPI-S3-L251 | **Delinquency rate** — What rent balance remains outstanding at the stated date? | [F-E08](<EnVero_Calculation_Spec.md#f-e08>) | SV-07 |
| KPI-S3-L252 | **Delinquency aging** — How old are outstanding charges and how is that exposure changing? | [F-E09](<EnVero_Calculation_Spec.md#f-e09>), [F-E09b](<EnVero_Calculation_Spec.md#f-e09b>) | SV-07 |
| KPI-S3-L253 | **Rent collection rate** — What billed rent was collected, with current and prior-period receipts distinguished? | [F-E10](<EnVero_Calculation_Spec.md#f-e10>) | SV-07 |
| KPI-S3-L254 | **Maintenance backlog age** — What unresolved maintenance is aging, and who owns the response? | [F-E13](<EnVero_Calculation_Spec.md#f-e13>) | SV-10, SV-09 |
| KPI-S3-L255 | **Collections cure rate** — Which opening delinquent balances actually resolved and which remain on plans? | [F-E14](<EnVero_Calculation_Spec.md#f-e14>) | SV-07 |
| KPI-S3-L256 | **Eviction rate and timeline** — What is the documented status and duration of legal collection cases? | [F-E15](<EnVero_Calculation_Spec.md#f-e15>) | SV-07, SV-15 |
| KPI-S3-L257 | **Write-off dollars and optional matched-opening-balance rate** — What was written off, and what portion of the same opening overdue balance does it represent? Keep all actual dollars and later recoveries visible (WRITEOFF-OPENING-R01). | [F-E16](<EnVero_Calculation_Spec.md#f-e16>) | SV-07 |

### Category 4 — Capital & CapEx

| Source occurrence | Metric / ownership question | Calculation | Candidate service |
|---|---|---|---|
| KPI-S3-L262 | **CapEx reserve coverage** — Are supported reserve balances sufficient against the applicable requirement? | [F-C01](<EnVero_Calculation_Spec.md#f-c01>) | SV-04, SV-12 |
| KPI-S3-L263 | **Reserve runway** — How long can eligible reserves support the relevant capital schedule? | [F-C02](<EnVero_Calculation_Spec.md#f-c02>) | SV-04, SV-12 |
| KPI-S3-L264 | **CapEx per unit** — What capital was invested per unit in the stated period and project class? | GAP-CAPEX-PU (specification gap) | SV-12 |
| KPI-S3-L265 | **Project budget burn and progress** — How do paid and committed costs compare with budget and verified progress? | [F-C03](<EnVero_Calculation_Spec.md#f-c03>) | SV-12 |
| KPI-S3-L266 | **CapEx yield** — What supported net operating improvement followed the capital investment? | [F-C04](<EnVero_Calculation_Spec.md#f-c04>) | SV-12 |
| KPI-S3-L267 | **Deferred maintenance backlog** — What identified work remains, at what cost and urgency? | GAP-BACKLOG (specification gap) | SV-10, SV-12 |
| KPI-S3-L268 | **Reserve funding rate** — Were required deposits actually made on the contractual schedule? | [F-C06](<EnVero_Calculation_Spec.md#f-c06>) | SV-04, SV-13 |
| KPI-S3-L269 | **CapEx return by project type** — Which kinds of projects produced supported net benefits? | [F-C07](<EnVero_Calculation_Spec.md#f-c07>) | SV-12 |
| KPI-S3-L270 | **Property condition index** — What is the condition of building systems, with underlying observations visible? | [F-C08](<EnVero_Calculation_Spec.md#f-c08>) | SV-10, SV-12 |

### Category 5 — Debt & Capital Stack

| Source occurrence | Metric / ownership question | Calculation | Candidate service |
|---|---|---|---|
| KPI-S3-L275 | **DSCR** — Does the property cover debt service on the exact reported, contract and scenario bases? | [F-D01](<EnVero_Calculation_Spec.md#f-d01>) | SV-13 |
| KPI-S3-L276 | **DSCR covenant proximity** — What ratio and dollar cushion remains before the actual covenant boundary? | [F-D02](<EnVero_Calculation_Spec.md#f-d02>) | SV-13 |
| KPI-S3-L277 | **Projected 90-day DSCR** — What do known commitments and stated assumptions imply for near-term coverage? | [F-D03](<EnVero_Calculation_Spec.md#f-d03>) | SV-13, SV-04 |
| KPI-S3-L278 | **Debt yield** — What income supports each dollar of the defined debt balance? | [F-D04](<EnVero_Calculation_Spec.md#f-d04>) | SV-13 |
| KPI-S3-L279 | **Loan maturity proximity** — What financing deadlines require action and what is the current readiness? | GAP-MATURITY (specification gap) | SV-13 |
| KPI-S3-L280 | **Refinance readiness** — What loan proceeds are supportable and what equity, terms and evidence would be required? | GAP-REFI (specification gap) | SV-13, SV-18 |
| KPI-S3-L281 | **Operating cash yield on contributed equity (cash-on-cash source alias)** — What operating cash was generated relative to documented owner contributions, separately from actual distributions? | [F-D05](<EnVero_Calculation_Spec.md#f-d05>) | SV-17, SV-18 |
| KPI-S3-L282 | **Break-even occupancy** — At what occupancy does the selected cash or covenant break-even occur? | [F-D06](<EnVero_Calculation_Spec.md#f-d06>) | SV-13, SV-02 |
| KPI-S3-L283 | **Break-even rent** — What monthly rent supports the selected obligations at the stated occupancy? | [F-D07](<EnVero_Calculation_Spec.md#f-d07>) | SV-13, SV-02 |
| KPI-S3-L284 | **Expense ceiling** — How much expense headroom remains on the chosen covenant basis? | [F-D08](<EnVero_Calculation_Spec.md#f-d08>) | SV-13, SV-08 |
| KPI-S3-L285 | **Combined stress DSCR** — How resilient is coverage under explicitly chosen simultaneous shocks? | [F-S01](<EnVero_Calculation_Spec.md#f-s01>) | SV-13, SV-02 |
| KPI-S3-L286 | **Operating covenant compliance** — Which actual loan obligations are met, unresolved or approaching their deadlines? | [F-D16](<EnVero_Calculation_Spec.md#f-d16>) | SV-13 |
| KPI-S3-L287 | **LTV** — What leverage is implied by supported appraisal and separately labeled modeled values? | [F-D09](<EnVero_Calculation_Spec.md#f-d09>), [F-D14](<EnVero_Calculation_Spec.md#f-d14>) | SV-13, SV-18 |
| KPI-S3-L288 | **Debt-yield proximity** — How close is debt yield to the applicable covenant or separately labeled refinance target? | [F-D13](<EnVero_Calculation_Spec.md#f-d13>) | SV-13 |
| KPI-S3-L289 | **Interest coverage** — How well does income cover interest for a matching period and debt scope? | [F-D12](<EnVero_Calculation_Spec.md#f-d12>) | SV-13 |
| KPI-S3-L290 | **Projected NOI at maturity** — What operating scenarios support the future financing decision? | [F-D15](<EnVero_Calculation_Spec.md#f-d15>) | SV-13, SV-02 |

### Category 6 — Early Warning Indicators

| Source occurrence | Metric / ownership question | Calculation | Candidate service |
|---|---|---|---|
| KPI-S3-L297 | **Projected 90-day DSCR — early-warning view** — Show the same metric in the early-warning view; do not create a second formula. | [F-D03](<EnVero_Calculation_Spec.md#f-d03>) | SV-13 |
| KPI-S3-L298 | **At-risk revenue — early-warning view** — Show the same exposure and assumptions in the early-warning view. | [F-O06](<EnVero_Calculation_Spec.md#f-o06>) | SV-06, SV-07 |
| KPI-S3-L299 | **Leasing velocity decay** — Is demand or conversion weakening, with the causes distinguished? | [F-O13](<EnVero_Calculation_Spec.md#f-o13>) | SV-05 |
| KPI-S3-L300 | **Downward trade-out trend** — Is the share of rent reductions rising on a consistent cohort and basis? | [F-R05](<EnVero_Calculation_Spec.md#f-r05>), [F-R05b](<EnVero_Calculation_Spec.md#f-r05b>) | SV-06 |
| KPI-S3-L301 | **Delinquency aging trajectory** — Is aged exposure improving or worsening, in dollars and meaningful percentages? | [F-E09](<EnVero_Calculation_Spec.md#f-e09>), [F-E09b](<EnVero_Calculation_Spec.md#f-e09b>) | SV-07 |
| KPI-S3-L302 | **Expiration concentration — early-warning view** — Reuse the expiration calendar and rolling-window measure. | [F-O05](<EnVero_Calculation_Spec.md#f-o05>) | SV-05 |
| KPI-S3-L303 | **DSCR proximity — early-warning view** — Reuse the contract-specific cushion and its evidence. | [F-D02](<EnVero_Calculation_Spec.md#f-d02>) | SV-13 |
| KPI-S3-L304 | **Break-even occupancy cushion** — What occupancy and whole-unit margin remains above the selected break-even? | [F-D06](<EnVero_Calculation_Spec.md#f-d06>), [F-O01](<EnVero_Calculation_Spec.md#f-o01>) | SV-13, SV-05 |
| KPI-S3-L305 | **Reserve runway — early-warning view** — Reuse the reserve schedule and supported availability limits. | [F-C02](<EnVero_Calculation_Spec.md#f-c02>) | SV-04 |
| KPI-S3-L306 | **Supply pipeline impact** — What competitive deliveries, timing and absorption could affect the property? | GAP-SUPPLY (specification gap) | SV-06 |
| KPI-S3-L307 | **Maturity proximity — early-warning view** — Reuse the financing obligation and action record. | GAP-MATURITY (specification gap) | SV-13 |
| KPI-S3-L308 | **Concession escalation rate** — Is concession depth increasing, on which window and lease cohort? | [F-R16](<EnVero_Calculation_Spec.md#f-r16>) | SV-06 |
| KPI-S3-L309 | **Competitive concession spread** — How do equivalent subject and competitor concessions compare? | [F-M03](<EnVero_Calculation_Spec.md#f-m03>) | SV-06 |
| KPI-S3-L310 | **Lead-volume decline index** — Are qualified inquiries falling against the stated comparison window? | [F-O13](<EnVero_Calculation_Spec.md#f-o13>) | SV-05 |

### Category 7 — Portfolio-Level Aggregates

| Source occurrence | Metric / ownership question | Calculation | Candidate service |
|---|---|---|---|
| KPI-S3-L315 | **Portfolio revenue per available unit** — What is the weighted portfolio rental-income result, with total-income companion? | [F-P01](<EnVero_Calculation_Spec.md#f-p01>) | SV-03, SV-17 |
| KPI-S3-L316 | **Portfolio operating expense ratio** — What is total matched expense divided by total matched revenue? | [F-E02](<EnVero_Calculation_Spec.md#f-e02>) | SV-03, SV-17 |
| KPI-S3-L317 | **MOIC** — What realized proceeds plus supported residual equity value relate to invested equity? | [F-P02](<EnVero_Calculation_Spec.md#f-p02>) | SV-17, SV-18 |
| KPI-S3-L318 | **IRR** — What return is implied by the actual dated cash-flow series and stated residual value? | [F-P03](<EnVero_Calculation_Spec.md#f-p03>) | SV-17, SV-18 |
| KPI-S3-L319 | **Portfolio DSCR risk distribution** — Where is portfolio coverage exposure concentrated? | [F-P04](<EnVero_Calculation_Spec.md#f-p04>) | SV-13, SV-17 |
| KPI-S3-L320 | **Portfolio at-risk revenue** — How much non-duplicated forward exposure is present across included assets? | [F-O06](<EnVero_Calculation_Spec.md#f-o06>) | SV-17 |
| KPI-S3-L321 | **Disposition readiness** — How do hold, sell and refinance choices compare after costs, timing and uncertainty? | GAP-DISPOSITION (specification gap) | SV-18 |
| KPI-S3-L322 | **NOI momentum** — What comparable operating trends require explanation and action? | GAP-MOMENTUM (specification gap) | SV-03, SV-17 |
| KPI-S3-L323 | **Revenue efficiency score** — Could a clearly defined score help prioritize revenue work without hiding components? | GAP-REV-SCORE (specification gap) | SV-06 |
| KPI-S3-L324 | **Operational drag index** — What supported cost follows operating problems, without attributing every gap to the PM? | GAP-DRAG (specification gap) | SV-09, SV-10 |
| KPI-S3-L325 | **LP MOIC attribution bridge** — What supported drivers explain returns and the limits of EnVero attribution? | [F-P10](<EnVero_Calculation_Spec.md#f-p10>) | SV-17 |
| KPI-S3-L326 | **Distribution timeliness** — Were agreed distributions delivered on their applicable schedule? | GAP-DIST-TIME (specification gap) | SV-17 |
| KPI-S3-L327 | **Investor response time** — Were investor questions substantively answered within the agreed engagement? | GAP-LP-RESPONSE (specification gap) | SV-17 |
| KPI-S3-L328 | **Distribution coverage** — Can eligible available cash support the proposed or required distribution? | [F-P09](<EnVero_Calculation_Spec.md#f-p09>) | SV-04, SV-17 |
| KPI-S3-L329 | **Cash flow after debt service** — What period cash-flow measure remains after debt service and stated reserves? | [F-P07](<EnVero_Calculation_Spec.md#f-p07>) | SV-04, SV-03 |
| KPI-S3-L330 | **Preferred-return coverage** — How does the chosen period cash-flow basis compare with agreement-specific preferred accrual? | [F-P08](<EnVero_Calculation_Spec.md#f-p08>) | SV-17 |
| KPI-S3-L331 | **Equity multiple attribution detail** — Retain detailed return drivers within the shared attribution workflow. | [F-P10](<EnVero_Calculation_Spec.md#f-p10>) | SV-17 |
| KPI-S3-L332 | **Debt maturity ladder** — What debt matures in each forward window and year? | [F-P16](<EnVero_Calculation_Spec.md#f-p16>) | SV-13, SV-17 |
| KPI-S3-L333 | **Portfolio same-store NOI growth** — How did the consistent comparison pool perform? | [F-P17](<EnVero_Calculation_Spec.md#f-p17>) | SV-03, SV-17 |
| KPI-S3-L334 | **Investor reporting completeness** — Were all applicable reporting obligations delivered on time and at required scope? | [F-P14](<EnVero_Calculation_Spec.md#f-p14>) | SV-17 |
| KPI-S3-L335 | **Underwriting variance** — What explains actual results against original underwriting and approved revisions? | [F-P15](<EnVero_Calculation_Spec.md#f-p15>) | SV-02, SV-18 |

### Category 8 — Vendor Management & Procurement

| Source occurrence | Metric / ownership question | Calculation | Candidate service |
|---|---|---|---|
| KPI-S3-L340 | **Vendor contract renewal proximity** — What renewal, termination and notice dates require decisions? | [F-V01](<EnVero_Calculation_Spec.md#f-v01>) | SV-08 |
| KPI-S3-L341 | **Vendor billing compliance** — Do reviewed charges match the agreed scope, quantities, rates and changes? | [F-V02](<EnVero_Calculation_Spec.md#f-v02>) | SV-08 |
| KPI-S3-L342 | **PM fee verification** — Does the fee match the actual contract basis, minimums and adjustments? | [F-E17](<EnVero_Calculation_Spec.md#f-e17>) | SV-08, SV-09 |

### Category 9 — Compliance & Regulatory

| Source occurrence | Metric / ownership question | Calculation | Candidate service |
|---|---|---|---|
| KPI-S3-L347 | **Open regulatory violations** — Which actual violations remain unresolved and what obligations govern them? | [F-L01](<EnVero_Calculation_Spec.md#f-l01>) | SV-15 |
| KPI-S3-L348 | **License and permit deadlines** — Which applicable permissions and inspections need timely action? | [F-L02](<EnVero_Calculation_Spec.md#f-l02>) | SV-15 |
| KPI-S3-L349 | **Insurance adequacy and renewal** — What coverage gaps or renewal exposures need specialist and AM attention? | [F-L04](<EnVero_Calculation_Spec.md#f-l04>) | SV-14 |
| KPI-S3-L350 | **LIHTC compliance measure** — For applicable assets, what specialist-supported compliance findings remain? | [F-L03](<EnVero_Calculation_Spec.md#f-l03>) | SV-15 |

### Category 10 — Market Intelligence

| Source occurrence | Metric / ownership question | Calculation | Candidate service |
|---|---|---|---|
| KPI-S3-L355 | **Comp-set rent premium / discount** — How does like-for-like subject pricing compare with supported competitors? | [F-M01](<EnVero_Calculation_Spec.md#f-m01>) | SV-06 |
| KPI-S3-L356 | **Absorption relative to new supply** — Is net occupancy demand keeping pace with additions to the market? | [F-M02](<EnVero_Calculation_Spec.md#f-m02>) | SV-06 |
| KPI-S3-L357 | **Net-effective rent comp delta** — What is the concession-adjusted pricing difference for comparable units and terms? | [F-M04](<EnVero_Calculation_Spec.md#f-m04>) | SV-06 |

### Category 11 — ESG & Operational Resilience

| Source occurrence | Metric / ownership question | Calculation | Candidate service |
|---|---|---|---|
| KPI-S3-L362 | **Energy use intensity** — What annual energy use per gross floor area warrants efficiency investigation? | [F-G01](<EnVero_Calculation_Spec.md#f-g01>) | SV-11, SV-12 |
| KPI-S3-L363 | **Prepayment cost** — What estimated and quoted exit costs affect the financing decision? | [F-D17](<EnVero_Calculation_Spec.md#f-d17>), [F-S03](<EnVero_Calculation_Spec.md#f-s03>) | SV-13, SV-18 |
| KPI-S3-L364 | **Cumulative unpaid preferred return** — What agreement-specific accrued preference remains unpaid? | [F-P11](<EnVero_Calculation_Spec.md#f-p11>) | SV-17 |
| KPI-S3-L365 | **Waterfall / promote position** — Where does the agreement-specific distribution waterfall stand? | [F-P12](<EnVero_Calculation_Spec.md#f-p12>) | SV-17 |
| KPI-S3-L366 | **Capital calls versus distributions** — Show calls issued, contributions actually received and distributions paid separately; label any optional ratio by its actual numerator. | [F-P13](<EnVero_Calculation_Spec.md#f-p13>) | SV-17 |

## Additional calculation capabilities preserved

These source formulas extend the framework table. They are retained, not silently treated as redundant or as new service commitments.

- [F-R14](<EnVero_Calculation_Spec.md#f-r14>) — Net-Effective Rent (NER) as Standalone Portfolio Metric.
- [F-C05](<EnVero_Calculation_Spec.md#f-c05>) — Replacement Reserve Contribution.
- [F-D10](<EnVero_Calculation_Spec.md#f-d10>) — LTV Covenant Proximity.
- [F-D11](<EnVero_Calculation_Spec.md#f-d11>) — Fully Amortizing DSCR (IO Loans Only).
- [F-D18](<EnVero_Calculation_Spec.md#f-d18>) — Covenant Days-to-Breach (Trend Extrapolation).
- [F-P05](<EnVero_Calculation_Spec.md#f-p05>) — Yield on Cost.
- [F-P06](<EnVero_Calculation_Spec.md#f-p06>) — Implied Cap Rate.
- [F-V03](<EnVero_Calculation_Spec.md#f-v03>) — PM Report Delivery Cycle Time.
- [F-S02](<EnVero_Calculation_Spec.md#f-s02>) — Rate Scenario DSCR (Floating-Rate Assets Only).
- [F-FA01](<EnVero_Calculation_Spec.md#f-fa01>) — Distribution Waterfall Execution.
- [F-FA01-A](<EnVero_Calculation_Spec.md#f-fa01-a>) — European / whole-fund cascade.
- [F-FA01-B](<EnVero_Calculation_Spec.md#f-fa01-b>) — American / deal-by-deal cascade.
- [F-FA02](<EnVero_Calculation_Spec.md#f-fa02>) — Preferred-Return Accrual Schedule.
- [F-FA03](<EnVero_Calculation_Spec.md#f-fa03>) — Capital-Account Roll-Forward.
- [F-FA04](<EnVero_Calculation_Spec.md#f-fa04>) — Capital-Call Pro-Rata Allocation.
- [F-FA05](<EnVero_Calculation_Spec.md#f-fa05>) — Tax Allocation (K-1 Inputs).
- [F-FA06](<EnVero_Calculation_Spec.md#f-fa06>) — Clawback (GP-Promote True-Up at Wind-Down).
- [F-FA07](<EnVero_Calculation_Spec.md#f-fa07>) — Return Metrics (DPI, RVPI, TVPI, net/gross LP IRR & MOIC).

## Composite and early-warning views

Retain Asset Health Score, Leasing Pressure Index, Covenant Risk Index, Operational Execution Score and Revenue Capture Efficiency as provisional, unvalidated index designs. Their component/weight evidence and conflicts are in the review register. OES does not replace the established manager scorecard. Show components and exceptions even where an aggregate is calculated.

The early-warning view reuses the underlying metrics. It should help the Asset Manager review actionable exposure; it does not guarantee prediction lead time or authorize notices, funds movement, filings or messages. Proposed refresh modes are event-triggered, scheduled and on-request; exact cadence depends on scope, source availability and actual obligations.

## Service routing

| ID | Existing service area |
|---|---|
| SV-01 | Owner mandate, onboarding and baseline |
| SV-02 | Asset business plans, budgets and portfolio strategy |
| SV-03 | Financial performance and reporting integrity |
| SV-04 | Cash, liquidity and reserve planning |
| SV-05 | Residential leasing, renewals and unit availability |
| SV-06 | Rent positioning, market intelligence and revenue strategy |
| SV-07 | Receivables, payment behavior and bad-debt oversight |
| SV-08 | Operating expenses, contracts and vendor value |
| SV-09 | Property-manager accountability and action closure |
| SV-10 | Property condition, maintenance and resident-service oversight |
| SV-11 | Utilities, recoveries and ancillary income |
| SV-12 | Capital planning and owner oversight of projects |
| SV-13 | Debt obligations, lender readiness and refinancing support |
| SV-14 | Insurance, casualty and risk coordination |
| SV-15 | Compliance, property-tax and obligation coordination |
| SV-16 | Commercial and mixed-use lease oversight |
| SV-17 | Owner reporting and optional investor/JV support |
| SV-18 | Valuation, hold/refinance/sell and disposition coordination |

A metric fitting an area does not prove that area has a complete task catalogue. Commercial leases, property tax, legal reviews and other non-KPI work retain their existing review queues. Both Excel catalogues and the monthly-workflow crosswalk remain separate source obligations.


**Current scoped refinement — K403–K405, 8 October:** Exact rulings (original reference outside this batch: `../_control/sr03-revenue-control-answers-2026-10-08.json`) settle the primary income-based occupancy view and distinguish pure LTL, realized gap capture and full lease economics. Definition/fixture check (original reference outside this batch: `../_control/sr03-economic-occupancy-check-2026-10-08.json`) is a bounded specification check, not an implemented engine or full-source acceptance.
