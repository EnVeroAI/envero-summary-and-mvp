[Return to Monthly Review](../../../../README.md)

> Reading copy of the company source. Its scope and status remain unchanged.

# EnVero calculation specification

> **Source document**\
> **What it is for:** Set out exactly how each measure in the asset management measures library is calculated, under its retained formula identity.\
> **Status:** In progress. A working draft specification; not an implemented calculation engine.\
> **Part of:** [Asset management methods](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/asset-management/README.md), paired with the [measures library](EnVero_KPI_Framework.md)

**Working specification · Base cleanup v0.6,7 October; scoped method updates through15 October2026. Retained formula IDs; not an implemented engine.**

This is the cleaned calculation working draft linked to the [KPI library](<EnVero_KPI_Framework.md>). It preserves every supplied formula entry, including optional fund-administration capabilities. Exact original prose, algorithms, worked examples and exclusions remain in the source archive; per-entry locators and dispositions are in the [review register](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/asset-management/measures-and-calculations/evidence/review-register.json>).

## Contents

Sections of this document:

- [Current rent definitions — K269](EnVero_Calculation_Spec.md#contents-current-rent-definitions-k269)
- [Rules governing this draft](EnVero_Calculation_Spec.md#contents-rules-governing-this-draft)
- [Formula entries](EnVero_Calculation_Spec.md#contents-formula-entries)
- [Shared procedures retained for detailed specification](EnVero_Calculation_Spec.md#contents-shared-procedures-retained-for-detailed-specification)
- [From a metric to an executable workflow](EnVero_Calculation_Spec.md#contents-from-a-metric-to-an-executable-workflow)

Formulas, by family, in the order they appear:

**Revenue performance: the F-R formulas (20)**

| Formula | Name | Entry |
|---|---|---|
| F-R01 | Loss to Lease (LTL) | [Go to F-R01](EnVero_Calculation_Spec.md#f-r01) |
| F-R02 | New-Lease Trade-Out | [Go to F-R02](EnVero_Calculation_Spec.md#f-r02) |
| F-R02b | Renewal Trade-Out | [Go to F-R02b](EnVero_Calculation_Spec.md#f-r02b) |
| F-R02c | Blended Trade-Out (Blended Lease Rate Change) | [Go to F-R02c](EnVero_Calculation_Spec.md#f-r02c) |
| F-R03 | Effective Rent vs. Face Rent | [Go to F-R03](EnVero_Calculation_Spec.md#f-r03) |
| F-R04 | Concession Burn-Off Timeline | [Go to F-R04](EnVero_Calculation_Spec.md#f-r04) |
| F-R05 | Downward Trade-Out Rate | [Go to F-R05](EnVero_Calculation_Spec.md#f-r05) |
| F-R05b | Downward Trade-Out Rate, Net-Effective | [Go to F-R05b](EnVero_Calculation_Spec.md#f-r05b) |
| F-R06 | Revenue Per Available Unit (RevPAU) | [Go to F-R06](EnVero_Calculation_Spec.md#f-r06) |
| F-R06b | RevPAU (Total Revenue Basis) — Companion | [Go to F-R06b](EnVero_Calculation_Spec.md#f-r06b) |
| F-R07 | Same-Store NOI Growth | [Go to F-R07](EnVero_Calculation_Spec.md#f-r07) |
| F-R08 | Ancillary Revenue per Unit | [Go to F-R08](EnVero_Calculation_Spec.md#f-r08) |
| F-R09 | Utility Recovery Rate — verified covered period | [Go to F-R09](EnVero_Calculation_Spec.md#f-r09) |
| F-R10 | Gross Potential Rent (GPR) | [Go to F-R10](EnVero_Calculation_Spec.md#f-r10) |
| F-R11 | Gain-to-Lease (GTL) | [Go to F-R11](EnVero_Calculation_Spec.md#f-r11) |
| F-R12 | Concession Burn Rate (Months to Full Burn-Off) | [Go to F-R12](EnVero_Calculation_Spec.md#f-r12) |
| F-R13 | Rental Income Leakage (% of GPR) | [Go to F-R13](EnVero_Calculation_Spec.md#f-r13) |
| F-R14 | Net-Effective Rent (NER) as Standalone Portfolio Metric | [Go to F-R14](EnVero_Calculation_Spec.md#f-r14) |
| F-R15 | Other Income as % of EGI | [Go to F-R15](EnVero_Calculation_Spec.md#f-r15) |
| F-R16 | Concession Escalation Rate | [Go to F-R16](EnVero_Calculation_Spec.md#f-r16) |

**Occupancy and retention: the F-O formulas (14)**

| Formula | Name | Entry |
|---|---|---|
| F-O01 | Physical Occupancy | [Go to F-O01](EnVero_Calculation_Spec.md#f-o01) |
| F-O02 | Economic Occupancy — explicit basis | [Go to F-O02](EnVero_Calculation_Spec.md#f-o02) |
| F-O03 | Leased Percentage (Forward Pipeline) | [Go to F-O03](EnVero_Calculation_Spec.md#f-o03) |
| F-O04 | Occupied-unit economic exposure: separate views | [Go to F-O04](EnVero_Calculation_Spec.md#f-o04) |
| F-O04b | Shadow Vacancy — Forward Pipeline | [Go to F-O04b](EnVero_Calculation_Spec.md#f-o04b) |
| F-O05 | Lease Expiration Concentration | [Go to F-O05](EnVero_Calculation_Spec.md#f-o05) |
| F-O06 | At-Risk Revenue (90-Day Forward) | [Go to F-O06](EnVero_Calculation_Spec.md#f-o06) |
| F-O07 | Renewal Rate | [Go to F-O07](EnVero_Calculation_Spec.md#f-o07) |
| F-O08 | Turnover Rate: Monthly and Year to Date | [Go to F-O08](EnVero_Calculation_Spec.md#f-o08) |
| F-O09 | Average Days Vacant (ADV) | [Go to F-O09](EnVero_Calculation_Spec.md#f-o09) |
| F-O10 | Lead-to-Lease Conversion Rate | [Go to F-O10](EnVero_Calculation_Spec.md#f-o10) |
| F-O11 | Leasing Team Inquiry Response Time | [Go to F-O11](EnVero_Calculation_Spec.md#f-o11) |
| F-O12 | Pre-Leasing Depth | [Go to F-O12](EnVero_Calculation_Spec.md#f-o12) |
| F-O13 | Lead Volume Decline Index | [Go to F-O13](EnVero_Calculation_Spec.md#f-o13) |

**Expense management: the F-E formulas (18)**

| Formula | Name | Entry |
|---|---|---|
| F-E01 | NOI vs. Budget | [Go to F-E01](EnVero_Calculation_Spec.md#f-e01) |
| F-E02 | Operating Expense Ratio (OER) | [Go to F-E02](EnVero_Calculation_Spec.md#f-e02) |
| F-E03 | Controllable vs. Non-Controllable Expense Variance | [Go to F-E03](EnVero_Calculation_Spec.md#f-e03) |
| F-E04 | Expense Per Unit (EPU) by Category | [Go to F-E04](EnVero_Calculation_Spec.md#f-e04) |
| F-E05 | Work Order Close Time | [Go to F-E05](EnVero_Calculation_Spec.md#f-e05) |
| F-E06 | Turn Cost Efficiency | [Go to F-E06](EnVero_Calculation_Spec.md#f-e06) |
| F-E07 | Bad Debt Expense | [Go to F-E07](EnVero_Calculation_Spec.md#f-e07) |
| F-E08 | Delinquency Rate | [Go to F-E08](EnVero_Calculation_Spec.md#f-e08) |
| F-E09 | Delinquency Aging Curve | [Go to F-E09](EnVero_Calculation_Spec.md#f-e09) |
| F-E09b | Delinquency 60+ Rate-of-Change | [Go to F-E09b](EnVero_Calculation_Spec.md#f-e09b) |
| F-E10 | Rent Collection Rate | [Go to F-E10](EnVero_Calculation_Spec.md#f-e10) |
| F-E11 | Marketing Cost per Lease | [Go to F-E11](EnVero_Calculation_Spec.md#f-e11) |
| F-E12 | Insurance Cost per Unit | [Go to F-E12](EnVero_Calculation_Spec.md#f-e12) |
| F-E13 | Maintenance Request Backlog Age | [Go to F-E13](EnVero_Calculation_Spec.md#f-e13) |
| F-E14 | Collections Cure Rate | [Go to F-E14](EnVero_Calculation_Spec.md#f-e14) |
| F-E15 | Eviction Rate and Eviction Timeline | [Go to F-E15](EnVero_Calculation_Spec.md#f-e15) |
| F-E16 | Write-Off Rate | [Go to F-E16](EnVero_Calculation_Spec.md#f-e16) |
| F-E17 | PM Management Fee Rate | [Go to F-E17](EnVero_Calculation_Spec.md#f-e17) |

**Capital and capital expenditure: the F-C formulas (8)**

| Formula | Name | Entry |
|---|---|---|
| F-C01 | CapEx Reserve Coverage | [Go to F-C01](EnVero_Calculation_Spec.md#f-c01) |
| F-C02 | Reserve Runway | [Go to F-C02](EnVero_Calculation_Spec.md#f-c02) |
| F-C03 | CapEx Burn Rate by Project | [Go to F-C03](EnVero_Calculation_Spec.md#f-c03) |
| F-C04 | CapEx Yield | [Go to F-C04](EnVero_Calculation_Spec.md#f-c04) |
| F-C05 | Replacement Reserve Contribution | [Go to F-C05](EnVero_Calculation_Spec.md#f-c05) |
| F-C06 | Reserve Funding Rate | [Go to F-C06](EnVero_Calculation_Spec.md#f-c06) |
| F-C07 | CapEx ROI by Project Type (with Control Group) | [Go to F-C07](EnVero_Calculation_Spec.md#f-c07) |
| F-C08 | Property Condition Index (PCI Score) | [Go to F-C08](EnVero_Calculation_Spec.md#f-c08) |

**Debt and capital stack: the F-D formulas (18)**

| Formula | Name | Entry |
|---|---|---|
| F-D01 | DSCR | [Go to F-D01](EnVero_Calculation_Spec.md#f-d01) |
| F-D02 | DSCR Covenant Proximity (Dual % Cushion + $ Margin) | [Go to F-D02](EnVero_Calculation_Spec.md#f-d02) |
| F-D03 | Projected 90-Day DSCR | [Go to F-D03](EnVero_Calculation_Spec.md#f-d03) |
| F-D04 | Debt Yield | [Go to F-D04](EnVero_Calculation_Spec.md#f-d04) |
| F-D05 | Operating cash yield on contributed equity (historical alias: Cash-on-Cash Return) | [Go to F-D05](EnVero_Calculation_Spec.md#f-d05) |
| F-D06 | Break-Even Occupancy | [Go to F-D06](EnVero_Calculation_Spec.md#f-d06) |
| F-D07 | Break-Even Rent | [Go to F-D07](EnVero_Calculation_Spec.md#f-d07) |
| F-D08 | Expense Ceiling | [Go to F-D08](EnVero_Calculation_Spec.md#f-d08) |
| F-D09 | Loan-to-Value (LTV) | [Go to F-D09](EnVero_Calculation_Spec.md#f-d09) |
| F-D10 | LTV Covenant Proximity | [Go to F-D10](EnVero_Calculation_Spec.md#f-d10) |
| F-D11 | Fully Amortizing DSCR (IO Loans Only) | [Go to F-D11](EnVero_Calculation_Spec.md#f-d11) |
| F-D12 | Interest Coverage Ratio (ICR) | [Go to F-D12](EnVero_Calculation_Spec.md#f-d12) |
| F-D13 | Debt Yield Covenant Proximity | [Go to F-D13](EnVero_Calculation_Spec.md#f-d13) |
| F-D14 | LTV (Current, Mark-to-Market) | [Go to F-D14](EnVero_Calculation_Spec.md#f-d14) |
| F-D15 | Projected NOI at Maturity | [Go to F-D15](EnVero_Calculation_Spec.md#f-d15) |
| F-D16 | Operating Covenant Compliance Checklist | [Go to F-D16](EnVero_Calculation_Spec.md#f-d16) |
| F-D17 | Yield Maintenance / Prepayment Penalty | [Go to F-D17](EnVero_Calculation_Spec.md#f-d17) |
| F-D18 | Covenant Days-to-Breach (Trend Extrapolation) | [Go to F-D18](EnVero_Calculation_Spec.md#f-d18) |

**Portfolio-level aggregates: the F-P formulas (17)**

| Formula | Name | Entry |
|---|---|---|
| F-P01 | Portfolio RevPAU | [Go to F-P01](EnVero_Calculation_Spec.md#f-p01) |
| F-P02 | MOIC (Per Asset and Portfolio) | [Go to F-P02](EnVero_Calculation_Spec.md#f-p02) |
| F-P03 | IRR (Per Asset and Portfolio) | [Go to F-P03](EnVero_Calculation_Spec.md#f-p03) |
| F-P04 | Portfolio DSCR Risk Distribution | [Go to F-P04](EnVero_Calculation_Spec.md#f-p04) |
| F-P05 | Yield on Cost | [Go to F-P05](EnVero_Calculation_Spec.md#f-p05) |
| F-P06 | Implied Cap Rate | [Go to F-P06](EnVero_Calculation_Spec.md#f-p06) |
| F-P07 | Cash flow after debt service and stated reserves (historical alias: CFADS) | [Go to F-P07](EnVero_Calculation_Spec.md#f-p07) |
| F-P08 | Preferred Return Coverage | [Go to F-P08](EnVero_Calculation_Spec.md#f-p08) |
| F-P09 | GP/LP Distribution Coverage Ratio | [Go to F-P09](EnVero_Calculation_Spec.md#f-p09) |
| F-P10 | LP Equity Multiple Bridge / Attribution | [Go to F-P10](EnVero_Calculation_Spec.md#f-p10) |
| F-P11 | LP Cumulative Unpaid Preferred Balance | [Go to F-P11](EnVero_Calculation_Spec.md#f-p11) |
| F-P12 | Waterfall / Promote Position Tracker | [Go to F-P12](EnVero_Calculation_Spec.md#f-p12) |
| F-P13 | Capital Call vs. Distribution Ratio | [Go to F-P13](EnVero_Calculation_Spec.md#f-p13) |
| F-P14 | LP Reporting Package Completeness Rate | [Go to F-P14](EnVero_Calculation_Spec.md#f-p14) |
| F-P15 | Underwriting Variance Analysis | [Go to F-P15](EnVero_Calculation_Spec.md#f-p15) |
| F-P16 | Portfolio Debt Maturity Ladder | [Go to F-P16](EnVero_Calculation_Spec.md#f-p16) |
| F-P17 | Portfolio Same-Store NOI Growth | [Go to F-P17](EnVero_Calculation_Spec.md#f-p17) |

**Vendor management and procurement: the F-V formulas (3)**

| Formula | Name | Entry |
|---|---|---|
| F-V01 | Contract Renewal Proximity | [Go to F-V01](EnVero_Calculation_Spec.md#f-v01) |
| F-V02 | Vendor Billing Compliance Rate | [Go to F-V02](EnVero_Calculation_Spec.md#f-v02) |
| F-V03 | PM Report Delivery Cycle Time | [Go to F-V03](EnVero_Calculation_Spec.md#f-v03) |

**Compliance and regulatory: the F-L formulas (4)**

| Formula | Name | Entry |
|---|---|---|
| F-L01 | Open Regulatory Violation Count | [Go to F-L01](EnVero_Calculation_Spec.md#f-l01) |
| F-L02 | License & Permit Expiration Proximity | [Go to F-L02](EnVero_Calculation_Spec.md#f-l02) |
| F-L03 | LIHTC Compliance Rate | [Go to F-L03](EnVero_Calculation_Spec.md#f-l03) |
| F-L04 | Insurance Adequacy & Renewal Calendar | [Go to F-L04](EnVero_Calculation_Spec.md#f-l04) |

**Market intelligence: the F-M formulas (4)**

| Formula | Name | Entry |
|---|---|---|
| F-M01 | Comp Set Rent Premium / Discount | [Go to F-M01](EnVero_Calculation_Spec.md#f-m01) |
| F-M02 | Submarket Absorption Rate vs. New Supply | [Go to F-M02](EnVero_Calculation_Spec.md#f-m02) |
| F-M03 | Competitive Concession Spread | [Go to F-M03](EnVero_Calculation_Spec.md#f-m03) |
| F-M04 | Net-Effective Rent Comp Delta | [Go to F-M04](EnVero_Calculation_Spec.md#f-m04) |

**Environmental, social and governance, and operational resilience: the F-G formulas (1)**

| Formula | Name | Entry |
|---|---|---|
| F-G01 | Energy Use Intensity (EUI) | [Go to F-G01](EnVero_Calculation_Spec.md#f-g01) |

**Scenarios: the F-S formulas (3)**

| Formula | Name | Entry |
|---|---|---|
| F-S01 | Worst-Case Scenario DSCR | [Go to F-S01](EnVero_Calculation_Spec.md#f-s01) |
| F-S02 | Rate Scenario DSCR (Floating-Rate Assets Only) | [Go to F-S02](EnVero_Calculation_Spec.md#f-s02) |
| F-S03 | Defeasance / Prepayment Cost Estimate | [Go to F-S03](EnVero_Calculation_Spec.md#f-s03) |

**Fund administration: the F-FA formulas (9)**

| Formula | Name | Entry |
|---|---|---|
| F-FA01 | Distribution Waterfall Execution | [Go to F-FA01](EnVero_Calculation_Spec.md#f-fa01) |
| F-FA01-A | European / whole-fund cascade | [Go to F-FA01-A](EnVero_Calculation_Spec.md#f-fa01-a) |
| F-FA01-B | American / deal-by-deal cascade | [Go to F-FA01-B](EnVero_Calculation_Spec.md#f-fa01-b) |
| F-FA02 | Preferred-Return Accrual Schedule | [Go to F-FA02](EnVero_Calculation_Spec.md#f-fa02) |
| F-FA03 | Capital-Account Roll-Forward | [Go to F-FA03](EnVero_Calculation_Spec.md#f-fa03) |
| F-FA04 | Capital-Call Pro-Rata Allocation | [Go to F-FA04](EnVero_Calculation_Spec.md#f-fa04) |
| F-FA05 | Tax Allocation (K-1 Inputs) | [Go to F-FA05](EnVero_Calculation_Spec.md#f-fa05) |
| F-FA06 | Clawback (GP-Promote True-Up at Wind-Down) | [Go to F-FA06](EnVero_Calculation_Spec.md#f-fa06) |
| F-FA07 | Return Metrics (DPI, RVPI, TVPI, net/gross LP IRR & MOIC) | [Go to F-FA07](EnVero_Calculation_Spec.md#f-fa07) |

<a id="contents-current-rent-definitions-k269"></a>
## Current rent definitions — K269

**Owner clarification, 6 October 2026.** Gross Potential Rent means market potential / Gross Market Rent Potential. Total Potential Rent is market potential plus the source's signed Gain/Loss to Lease adjustment (equivalently, subtract a loss and add a gain). Vacancy and other rental adjustments follow on the reviewed statement. Preserve labels, periods and signs; do not subtract the same loss twice.

Sanitized illustration: $100,000 market potential plus a $4,500 loss shown as -$4,500 produces $95,500 Total Potential Rent, before vacancy and subsequent adjustments. These are different named lines, not two alternative definitions of GPR. The relevant twelve-month source page confirms this structure; its exact locator and review limits are in the owner-answer record (original reference outside this batch: `../_control/service-financial-answers-2026-10-06.json`).

The statement's market potential is a reported figure, not independent proof of current achievable market rent. Retain current market/lease comparison analysis separately. Source-native labels may vary across PMs; a later mapping must explicitly identify them. The old occupied-contractual-plus-vacant-market calculation must not be called GPR or treated as identical to a statement subtotal without reconciliation. F-R10 now has a15 October technical contract; its source binding and runtime tests remain open; the naming clarification does not approve all denominator choices, net-effective-rent rules or old unit-level algorithms.

**Review depth and phasing:** K270 retains deeper revenue/collections bridges when useful and readily supported; do not force full reconstruction every routine month. K271 defers comprehensive cross-property account mapping; preserve native categories and flag noncomparability now. K272 keeps reported NOI separate from supported analytical adjustments. K273 retains category review and targeted ledger expansion. K274 starts with lightweight supported market comparisons and retains fuller benchmarking for later. Cash timing/alerts follow K267–K268 and the linked service component. These choices do not make missing support zero or excuse material unexplained differences.

**K292–K297 update, 7 October:** Exact scoped rulings (original reference outside this batch: `../_control/lease-economics-answers-2026-10-07.json`) approve the linked concession views, documented strategy spot checks and required physical/economic occupancy comparison. [F-R06](EnVero_Calculation_Spec.md#f-r06) owns the corrected no-double-vacancy calculation. K403 now selects income basis as the primary [F-O02](EnVero_Calculation_Spec.md#f-o02) view; client source/account mapping remains a gate. Offline fixture evidence (original reference outside this batch: `../_control/lease-economics-formula-checks-2026-10-07.json`) checks selected expressions and guards, not an operating engine.

**K298–K306 update, 7 October:** The renewal/marketing rulings (original reference outside this batch: `../_control/leasing-retention-answers-2026-10-07.json`) settle matched renewal cohorts, the current expiration rule and calendar and lag-aware marketing outcomes. F-O05/F-O07/F-O10 below own the method requirements; exact input/calculation tests remain. K299 requires the dedicated trade-out section (original reference outside this batch: `LEASING-RETENTION-REVIEW.md#dedicated-lease-trade-out-section`); its additional conventions are still proposed.

**K307–K312 update, 7 October:** Owner answers (original reference outside this batch: `../_control/tradeout-turnover-answers-2026-10-07.json`) confirm monthly trade-out source, visible difficult cases, distinct resident/lease categories and dual rent comparisons. F-O08 now preserves requested monthly/YTD turnover; K313 subsequently approves the actual move-out method; exact technical boundaries remain. No property data or implementation was tested.

**K313–K315 update, 7 October:** Scoped answers (original reference outside this batch: `../_control/unit-downtime-answers-2026-10-07.json`) approve actual monthly/YTD move-out-based turnover and narrow routine turn work. F-O08 owns the turnover definition; deeper supported-loss investigation applies proportionately. No standard make-ready duration/cost, whole procedure or live test is inferred.

<a id="contents-rules-governing-this-draft"></a>
## Rules governing this draft

- Published numbers must come from reproducible calculations with traceable inputs and a recorded formula version. AI may help prepare/review code and explanations, but an unsupported model answer is not calculation evidence.
- Match periods and bases. Separate accounting actuals, cash receipts, contractual covenant tests and scenario assumptions. Debt terms and signed agreements determine contractual tests; a scenario default does not.
- Missing required evidence stops the dependent calculation. Continue independent work and retain the specific question, owner and next action. Never silently turn null into zero or omit excluded units/accounts.
- Treat forecasts and modeled valuations as estimates even when their arithmetic is deterministic. Completeness, verification and estimation are separate facts.
- Existing current scoped decisions and [threshold register](<../service-cards/09_threshold-register.md>) govern at their actual approved scope. Imported thresholds, weights and ranges are comparison candidates until reconciled. Lessons cannot silently change owner policy.
- Use actual contract terms for fund, loan, lease and fee calculations. LPA silence does not authorize a standard pref, promote, catch-up or clawback term. Human release and actual delegation remain in force.
- Table/field names below are proposed logical input names inherited from the source. They do not assert that a database, integration, API, agent team or software module exists.
- This draft does not alter the protected monthly engine or AMR engine, does not adopt a service tier and does not authorize external actions.

<a id="contents-formula-entries"></a>
## Formula entries

**Retained source math** below is a reviewed candidate, not a tested implementation. **Revision required** removes disputed algorithms from the current instruction path while preserving their complete original locators. **Proposed correction** is explicit technical draft wording, not a new owner approval. Every entry still needs its workflow-specific input contract, edge cases, acceptance fixtures and approval before release.

<a id="f-r01"></a>
### F-R01 — Loss to Lease (LTL)

**15 October draft input and aggregation contract applying K404.** Maintain two separate outputs: (1) the statement's signed gain/loss-to-lease bridge, retaining its account labels, population and reporting period; and (2) a dated analytical base-rent opportunity for matched occupied leases. Do not replace the statement figure with an independently estimated market mark. Market evidence quality/date, unit type, condition, amenities, lease term and rent basis determine comparability; asking rent is labeled and is not achieved rent.

For each eligible matched unit, use one monthly base/face market reference M and the corresponding in-place contractual monthly base/face rent I at the same observation date. Preserve the original unit/lease identifiers and source versions in the restricted property evidence location. Do not use effective rent after concessions for this pure face-rent comparison. Restricted units use legally/contractually applicable rent bounds; unrestricted market rent does not establish a collectible increase on an affordable or restricted lease.

```text
Monthly_Below_Market_Gap_i = max(M_i - I_i, 0)
Monthly_Above_Market_Exposure_i = max(I_i - M_i, 0)
Monthly_Net_Face_Rent_Gap = sum(M_i - I_i)
```

Sum individual dollar gaps, and show gross below-market opportunity and above-market exposure separately so they do not disappear in a net figure. Group by compatible unit type and property, then aggregate matched dollars over the disclosed population. Do not average unit percentages. Vacant units, unsupported market references, incompatible dates/bases and duplicate leases are separate coverage exceptions, not zero-rent occupied units or automatic upside. Missing units remain visible in counts; conclusions are explicitly limited to matched units. A twelve-times current monthly gap is an **annualized current rent gap**, not next year's realizable revenue or NOI. Actual capture requires lease timing, feasible increases, market changes and the full renewal/relet economics already governed by F-R02/F-R02b. No concession, turn cost, vacancy or credit loss is silently incorporated into pure loss-to-lease; use the linked economics for the recommendation.

**Approved LTL-DISPLAY-R01, 15 October:** Dollar-first main view shows matched current monthly base-rent total, matched comparable market monthly base-rent total, their dollar gap and percentage below market. Optional detail shows the rent increase needed to reach that same reference. Example: current$1,900; market$2,000; gap$100/month;5% below market; optional5.26% increase needed. For an aggregate signed gap G=sum(M-I), main percentage=G/sum(M)*100 and optional increase percentage=G/sum(I)*100, only with supported positive denominators and the identical matched population. Above-market net results are labeled above market rather than a negative below-market opportunity. Separate gross below-market and above-market cohorts as already specified, with their own matched current/market totals and denominators; a net result must not hide offsetting exposure. Do not average unit percentages, mix whole-property totals with partial-cohort gaps, or make an unsupported unit look like zero rent. Show matched unit count and excluded/missing population. Keep actual statement rent totals distinct from this matched analytical view. Annualized current gap remains a run-rate illustration, not guaranteed capture.

**Earlier source comparison retained below.** Use the current scoped method above; historical candidate/revision notes do not override it.

**Source:** calculation lines 326–378. **Findings:** KR01

**Current direction K404, 8 October:** Keep the statement signed gain/loss-to-lease bridge separate from an independently dated market opportunity. Pure LTL compares consistent base/face rents; it does not deduct concessions, turn costs or other operating costs. Market evidence establishes the reference and changing it must remain visible. Keep asking, achieved and effective measures labeled. Below-market upside and above-market exposure are distinct; no guaranteed capture. Full input/aggregation/edge-case contracts remain to specify. The historical net-effective LTL input map below is preserved comparison evidence, not the current pure-LTL definition.

**Revision required — original algorithm removed from current execution guidance.**

- KR01: Apply the current rent definitions above (K269): GPR is market potential; Total Potential Rent reflects signed gain/loss to lease. Preserve source labels/signs and actual units. Review each ratio denominator explicitly and do not count a loss twice. Unit-level gain/loss and net-effective-market algorithms remain unresolved where source findings apply; deeper revenue bridges follow K270.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Market_Rent_Asking` | `market_rents` table | `avg_asking_rent` by unit type, current period |
| `Market_Concession_Value` | `market_rents` table | `avg_concession_value` by unit type (nullable — drives the PARTIAL gate) |
| `Market_Lease_Term_Mos` | `market_rents` table | `avg_lease_term_months` by unit type (default 12 when null) |
| `Market_Rent_Source` | `market_rents` table | `source` (e.g., `'market_survey'`, `'hello_data'`, `'costar'`) — required on every output |
| `Market_Rent_Vintage` | `market_rents` table | `as_of_date` — required on every output |
| `InPlace_Rent_Avg` | `rent_roll` | Average of `current_lease_rate` for occupied units by unit type |
| `Occupied_Units` | `rent_roll` | Count of rows where `status = 'occupied'` by unit type |

**Review dependencies:** KR01. Do not bypass these by treating the retained code block as final.

<a id="f-r02"></a>

### F-R02 — New-Lease Trade-Out

**15 October owner rulings applied:** TRADEOUT-R01/R02 (original reference outside this batch: `../_control/tradeout-rulings-2026-10-15.json`) select combined matched-rent growth and actual signing-month reporting. Keep original PM grouping and effective-date income timing separately; verify actual source definitions before normalization. Monthly change times12 is a full-year equivalent, not actual earned revenue.

**Source:** calculation lines 379–411. **Findings:** KR04. **Current requirements:** K307–K310.

Use the monthly trade-out report as a starting source and verify same-unit prior/new lease identity, lease category, reporting period, date convention and rate basis against supporting records. Distinguish incoming-resident leases from continuing-resident renewals and label transfers/first leases. Receipt of a monthly report does not prove the events use effective-month or signing-month grouping.

K309 requires two comparisons: prior final contractual monthly base rent versus the new starting base rent, and separately labeled average net-effective rent over each lease’s actual full term using F-R03. Actual schedules, concessions and terms must support both sides. Missing prior terms/concessions produce a precise limitation; do not substitute zero concessions. Dollar and percentage changes retain their exact baseline; zero or missing baseline cannot produce a valid percentage.

K308 removes automatic reliance on the historical more-than 90-day-vacancy exclusion. Keep all events visible and show comparable subsets with reasons/counts. Renovation, long vacancy, transfers, first leases and missing prior records need explicit treatment. Visibility does not imply eligibility for every calculated comparison.

The former source’s exclusion, market-gap capture formula and platform input map remain at the immutable source locator. They are not approved production code. TRADEOUT-R01/R02 settle aggregation and signing-month direction; actual report field/date mapping and fixtures remain. Link actual turn costs and vacancy to the K300 decision comparison; a positive rent change does not establish net gain or causation.

**K405 market-gap capture — technical contract, 15 October:** This is a comparison of **contracted rent improvement against the earlier supported opportunity**, not proof of cash collected, NOI improvement or EnVero/PM causation. The approved method remains dollars first. Reuse the actual signing-month cohort under TRADEOUT-R02 and the same-unit lease matching from this section; renewals and incoming residents remain separate. Do not project the matched result across unchanged leases or the entire rent roll.

For each eligible matched lease, retain three dated, source-linked monthly face-rent amounts: **B** = the prior lease's comparable contractual base rent used in the original opportunity; **T** = the supported achievable target recorded at that original assessment; **A** = the actual executed new rent on that same basis. Keep the original target version; do not replace it after seeing the achieved rent. If the underlying prior rent, unit condition, lawful rent limit, term or basis has changed, reconcile it or qualify/block that comparison. A newly available market quote may explain the result but does not rewrite the original target.

- Original supported opportunity per matched lease = T − B.
- Contracted improvement secured = A − B. This can be negative.
- Remaining difference from the original target = T − A. A negative result means the target was exceeded; it is not automatically a further opportunity or a mistake.
- For a compatible cohort whose individual supported opportunities are positive, capture percentage = sum(A − B) / sum(T − B) × 100. Sum dollars first; do not average unit percentages or weight by unit count. Do not clamp negative results or values above 100%.
- Zero/negative opportunity, unsupported targets, changed condition, missing prior rent or mixed bases remain visible in the all-event trade-out/dollar view with counts and reasons. They are not silently dropped from service coverage. Do not manufacture a capture ratio by offsetting above-market exposure against below-market upside or by excluding a disappointing achieved result. Mixed or unreconciled opportunity populations use dollars and an explanation; they do not require an invented percentage.
- Monthly/YTD/portfolio totals recompute from unique eligible signed lease events, not averages of percentages or duplicate monthly snapshots. Preserve property, unit, old/new lease identity, renewal/incoming/transfer category, signed/effective dates, target source/date/version, rent basis, term, eligibility reason and revision/cancellation status. Material cancellations/revisions visibly reconcile the comparable cohort under TRADEOUT-R02.
- Report the matched event count and counts excluded from this percentage, total prior/target/achieved monthly rents, supported opportunity dollars, achieved change dollars and remaining difference. Useful unit-type detail sits below that concise summary. Face-rent capture is the default interpretation of the K404/K405 market gap. Do not relabel it net-effective: a separate full-term net-effective comparison requires supported prior, target and new terms/concessions on a compatible basis under F-R03.
- Actual concessions, vacancy, turn costs and other option-specific costs remain in the shared renewal/relet economics; they are not subtracted from the face-rent capture numerator. Show their economic implication alongside it. Monthly rent change ×12 is an annualized rate at unchanged terms, not earned calendar-year revenue. Effective dates and actual schedules control a dated income forecast.
- Missing or conflicting inputs: name the affected comparison and ask for the original opportunity version, lease terms/signing evidence or source correction. Publish supported partial dollars with coverage limits; no zero fill, reconstructed favorable target, automatic PM-blame or universal capture target.

**Example (synthetic):** B totals $4,000; original T totals $4,300; actual signed A totals $4,150. Contracted increase $150/month; original opportunity $300/month; capture 50%; remaining difference $150/month. The $1,800 annualized increase is not proof of $1,800 earned or collected. The full concession/turn-cost comparison can favor another choice despite positive face-rent growth.

This completes the written input/aggregation contract at existing K405/TRADEOUT scope, with synthetic checks recorded in market-gap contract and cases (original reference outside this batch: `../_control/market-gap-contract-2026-10-15.json`). Actual source mapping, application implementation, independent execution tests and demonstrated reliability remain open. No new client target, service entitlement or owner decision is created.

**Build-handoff detail — 14 October (technical draft):** Trade-out and renewal strategy reuse CALC-LEASE-CHOICE-001, not a second pricing model. Its technical draft now defines common-horizon rent/credit timing, incremental costs, conditional break-even derivation and realistic expected-result cases. TRADEOUT-R01/R02 subsequently settle aggregation/signing-month direction; this remains a specification, not an executable model. Shared derivation, source treatment and representative cases (original reference outside this batch: `../_control/leasing-economics-followthrough-2026-10-14.json`).

<a id="f-r02b"></a>

### F-R02b — Renewal Trade-Out

**15 October owner rulings applied:** TRADEOUT-R01/R02 (original reference outside this batch: `../_control/tradeout-rulings-2026-10-15.json`) select combined matched-rent growth and actual signing-month reporting. Keep original PM grouping and effective-date income timing separately; verify actual source definitions before normalization. Monthly change times12 is a full-year equivalent, not actual earned revenue.

**Source:** calculation lines 412–439. **Findings:** KR04. **Current requirements:** K307–K310.

Identify continuing-resident renewals separately from incoming-resident leases, transfers and extensions. Reuse F-R02’s source/date/comparability controls and F-R03’s actual-term concession method. K309 requires prior final base rent versus renewed starting base rent, plus the separately labeled full-term average net-effective comparison. This is a pricing outcome; F-O07 separately measures matched renewal-cohort retention.

The monthly report supplies starting evidence, not an assumed event convention. Preserve signed/effective dates and the reported period; inspect source grouping and reconcile it to the owner-selected signing-month convention. Missing prior terms stay unresolved. No automatic exclusion, unsupported target, market-gap capture rate or implemented calculation is adopted. Use TRADEOUT-R01 combined matched-rent weighting. The original algorithm and field map remain preserved at lines 412–439 of the immutable source.

<a id="f-r02c"></a>

**K299 coverage requirement:** See the dedicated trade-out section (original reference outside this batch: `LEASING-RETENTION-REVIEW.md#dedicated-lease-trade-out-section`). K308 rejects automatic90-day exclusion; K309 approves the dual comparison bases. K307 requires the monthly report, whose exact event-date basis remains to inspect. TRADEOUT-R01/R02 settle aggregation/signing-month direction; actual-source technical fixtures remain.

### F-R02c — Blended Trade-Out (Blended Lease Rate Change)

**Source:** calculation lines 440–468. **Findings:** KR04

**15 October selected reporting method — TRADEOUT-R01, signing month under TRADEOUT-R02.**

Selected primary method: use the change in combined matched monthly rents, with dollar change, dollars per matched event and eligible count. Show incoming-resident and renewal results separately; combined results are optional. Calculate face and F-R03 full-term monthly net-effective comparisons on their own supported cohorts. Neither measures actual collected revenue or net turnover profit.

```text
Pooled_change_pct = 100 * sum(new_basis - prior_basis) / sum(prior_basis)
Average_dollar_change = sum(new_basis - prior_basis) / count(eligible_pairs)
```

Only comparable, supported pairs enter a calculation; show excluded/unknown counts and reasons. A nonpositive or missing denominator yields no percentage. Use unrounded values until presentation. Aggregate months/properties from the underlying current eligible pairs, not an average or sum of published percentages. Use actual signing dates and a stated reporting year. Actual source mapping/date ambiguity must be resolved before normalization; effective dates still drive income timing.

Example: $1,000→$1,100 and $3,000→$3,000 produce a $100 combined increase on $4,000, or 2.5%, and $50 per matched event. Equal-event average percentage is 5%; it answers a different question. The historical count-weighted formula below is appropriate only for an explicitly defined equal-event mean built from compatible group means, not automatically for the change in combined rent.

**Historical candidate formula — retained for comparison, not the selected combined-rent headline:**

```text
Blended_TradeOut_pct =
  ( (NewLease_TradeOut_pct × Count_NewLeases) + (Renewal_TradeOut_pct × Count_Renewals) )
  ÷ (Count_NewLeases + Count_Renewals)
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `NewLease_TradeOut_pct`, `Count_NewLeases` | F-R02 | Period new-lease trade-out and qualifying event count |
| `Renewal_TradeOut_pct`, `Count_Renewals` | F-R02b | Period renewal trade-out and event count |

**Review dependencies:** KR04. Do not bypass these by treating the retained code block as final.

<a id="f-r03"></a>
### F-R03 — Effective Rent vs. Face Rent

**Source:** calculation lines 469–493. **Findings:** KR03. **Current requirement:** K292, 7 October 2026.

Use the actual contractual rent schedule over the supported lease term, less rent concessions counted once, to derive the analytical average monthly base rent. For a constant rent and a known term this reduces to the retained face-rent-minus-concession-per-month identity. Stepped rents require their actual schedule. Fractional-term day conventions must be stated and verified rather than invented.

Show the dated contractual credits/discounts remaining separately. Analytical spreading does not predict when a credit occurs or prove cash collection. Keep non-rent incentives and refundable deposits separate. Missing terms, ambiguous credit treatment or already-net source rates require clarification before the dependent result.

The presentation requirement is approved; complete input mapping, rounding conventions, edge cases and operational validation remain. The original algorithm and input table remain in the immutable original at the stated lines.

<a id="f-r04"></a>

**K292:** The dated contractual-credit view is approved alongside F-R03 analytical average economics; complete calendar/source fixtures and timing implementation remain pending.

### F-R04 — Concession Burn-Off Timeline

**Source:** calculation lines 494–518. **Findings:** KR03

**15 October technical draft under K292 — dated credits and analytical allocation remain separate.**

Use the existing SV06-G2 contractual schedule, with source/version, lease identity, credit amount, actual scheduled date or condition, and posting evidence. Reuse that schedule in SV06-G3; no additional routine form or card.

- For each concession, establish current executed terms and amendments. Identify credits applied, credits still scheduled and overdue/unresolved credits separately. A missing posting is not proof the entitlement disappeared; a reversal may reopen the case.
- Sum remaining supported credits from that schedule. Keep contingent or disputed amounts/dates visible without inventing dates or treating unknown amounts as zero. Do not describe analytical unamortized concessions as a contractual liability.
- Display dated future credits by useful period, overdue items separately, and the last known scheduled credit date for the identified lease population. If dates or leases are missing, label coverage and incompleteness. This is not a forecast of concessions on future unsigned leases.
- Keep F-R03 full-term net-effective rent separate. Spreading concession cost across a term is an analytical comparison, not the date credits cease or evidence of collection. Stepped rents and verified partial-period conventions use actual terms; no assumed free-month conversion.
- Reconcile amended terms and postings to prevent double-counting replaced credits or discounts already netted in rent. Preserve the old version and refresh affected comparisons through the existing case.

**Illustration:** a twelve-month lease at $2,400 with $4,800 credited in the first two months has $2,000 monthly net-effective rent and a $400 analytical monthly allocation. After both credits are posted, future promised credits are zero although ten months of analytical allocation total $4,000. Those ten months are not a contractual burn-off forecast. If a due credit was not posted, show it as unresolved instead.

The original algorithm remains preserved at the source locator. Eight expected-result cases and dependencies (original reference outside this batch: `../_control/service-continuation-2026-10-15.json`) specify the handoff; source extraction and implemented workflow tests remain open.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Lease_Start_Date` | `rent_roll` | `lease_start_date` |
| `Concession_Period_Months` | `rent_roll` | `concession_free_months` |
| `Concession_Value` | `rent_roll` | `total_concession_value` |
| `Lease_Term_Months` | `rent_roll` | `lease_term_months` |

**Review dependencies:** KR03. Do not bypass these by treating the retained code block as final.

<a id="f-r05"></a>

**K299 coverage requirement:** See the dedicated trade-out section (original reference outside this batch: `LEASING-RETENTION-REVIEW.md#dedicated-lease-trade-out-section`). K308 rejects automatic90-day exclusion; K309 approves the dual comparison bases. K307 requires the monthly report, whose exact event-date basis remains to inspect. Aggregation and technical fixtures remain.

### F-R05 — Downward Trade-Out Rate

**Source:** calculation lines 519–542. **Findings:** KR04

**15 October technical correction — supported matched population only.**

```text
Face_downward_share_pct = 100 * count(eligible face-rent pairs with new < prior)
                         / count(eligible face-rent pairs)
```

Use K309's prior final and new starting contractual monthly base rent. Unknown/noncomparable events stay visible outside the denominator, with reasons; they cannot be treated as non-declines. No eligible pairs means unavailable, not zero. Show count and coverage against received source events; separately identify cancelled/superseded records so duplicates do not inflate the source count. Keep renewal/incoming and meaningful unit-type detail. This is a count-based decline share, distinct from F-R02c's proposed rent-dollar-weighted change. Signing-month direction is settled by TRADEOUT-R02; no normalization from unsupported dates. Historical all-events denominator is superseded by this supported-pair correction; original source remains preserved.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| Lease events in period | `lease_events` | All rows where `event_date` is within the period |
| `new_rate` | `lease_events` | `new_lease_rate` |
| `prior_rate` | `lease_events` | `prior_lease_rate` |

**Review dependencies:** KR04. Do not bypass these by treating the retained code block as final.

<a id="f-r05b"></a>

**K299 coverage requirement:** See the dedicated trade-out section (original reference outside this batch: `LEASING-RETENTION-REVIEW.md#dedicated-lease-trade-out-section`). K308 rejects automatic90-day exclusion; K309 approves the dual comparison bases. K307 requires the monthly report, whose exact event-date basis remains to inspect. TRADEOUT-R01/R02 settle aggregation/signing-month direction; actual-source technical fixtures remain.

### F-R05b — Downward Trade-Out Rate, Net-Effective

**Source:** calculation lines 543–581. **Findings:** KR04

**15 October technical correction — reuse F-R03 actual schedules and the eligible NER cohort.**

```text
NER_downward_share_pct = 100 * count(eligible NER pairs with new_term_monthly_NER < prior_term_monthly_NER)
                        / count(eligible NER pairs)
```

Compute each side using F-R03 actual full-term contractual schedules and supported concessions once. A constant face rent minus average concessions is only the flat-rent special case; stepped rent requires its full schedule. Missing concessions or lease terms are not zero and prevent this pair's NER comparison. Retain supported face results and state the missing evidence. No eligible NER pairs means unavailable.

NER and face cohorts may differ: display each eligible count and coverage. For direct comparisons of their decline shares, offer the same intersecting eligible cohort or clearly disclose the mismatch. Eight supported face pairs with two declines means25%; five supported NER pairs with two declines means40%—neither is2/10 just because ten events were supplied. This does not show that concessions caused the difference across unmatched populations. Preserve original-source math at its locator, source event identities and limitations; use the TRADEOUT-R02 signing-month convention after actual-source validation.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| Lease events in period | `lease_events` | All rows where `event_date` within period and `prior_lease_rate` not null |
| `event_concession_value`, `prior_concession_value` | `lease_events` / `rent_roll` | Concession dollars on the new and prior leases (nullable) |
| `lease_term_months`, `prior_lease_term_months` | `lease_events` / `rent_roll` | Lease terms for amortizing concessions |

**Review dependencies:** KR04. Do not bypass these by treating the retained code block as final.

<a id="f-r06"></a>
### F-R06 — Revenue Per Available Unit (RevPAU)

**Source:** calculation lines 582–604 and historical service entry STR-033. **Findings:** KR01/KR02. **Correction:** K295, 7 October 2026. This is the current owning formula for the statement-linked rental-income bridge; the historical STR-033 formula is superseded for use.

```text
Total_Potential_Rent = Market_Potential_Rent + Gain_Loss_to_Lease_Signed
Net_Rental_Income = Total_Potential_Rent + Signed_Rental_Adjustments_Sum
Rental_Income_Per_Total_Unit = Net_Rental_Income / Total_Residential_Units
```

`Market_Potential_Rent` is the statement's full market potential under K269. `Gain_Loss_to_Lease_Signed` preserves the source sign: add a gain, subtract a loss. `Signed_Rental_Adjustments_Sum` contains each supported rental adjustment exactly once, such as vacancy, concessions and applicable credit-loss/other rental adjustments. Deductions are negative. Include only components actually belonging to the statement's net rental subtotal under its reporting basis. Do not also deduct receivable balances or a separate estimate of nonpayment already reflected in those lines.

**Required safeguards before use**

- Do not multiply full potential by physical occupancy in this statement bridge. Vacancy is already represented by its adjustment line. A modeled occupied-rent approach is a separate scenario and must not deduct that vacancy again.
- Give every included adjustment its source/version/period and component identity. Do not include a subtotal with its constituent lines, the same component through multiple files, or a discount already included in a net rate. Ambiguous overlap blocks the dependent result; do not silently drop a record just because amounts match.
- If starting from an already-net source subtotal, reconcile its composition and use it directly. Do not pass it off as market potential or reapply its included deductions.
- Reconcile the calculated net rental income to the reported rental subtotal, with any residual shown and investigated. An unexplained residual is not a balancing adjustment.
- All amounts must share the property/residential population, period and accounting basis. Keep ancillary/commercial income out of a residential rental-only numerator unless a separately defined metric explicitly includes it. Inventory changes require a reviewed period denominator before per-unit comparison.
- Missing required components are unavailable, not zero. Confirm a real zero. Nonpositive unit counts prevent a per-unit result.
- Reported rental income is not automatically cash collected. Use the separate supported receipt measure for a collection-based view.

Example: 200,000 full potential, zero gain/loss to lease, 20,000 vacancy and 10,000 concessions yields 170,000 net rental income. No occupancy multiplier is applied. Dividing by 100 units gives 1,700 per total unit for that same month. This is a synthetic illustration, not a property result.

Use a basis-specific label, such as rental income per total residential unit. Do not claim a universal NERPAU industry standard or adopt the historical top-quartile target. The correction and bounded checks do not establish production implementation or whole-library validation.

<a id="f-r06b"></a>
### F-R06b — RevPAU (Total Revenue Basis) — Companion

**Source:** calculation lines 605–620. **Findings:** KR02. **Dependency update:** K295 / F-R06.

```text
Total_Income_Per_Total_Unit = (Net_Rental_Income + Other_Income_Same_Basis) / Total_Residential_Units
```

Use the reconciled F-R06 rental amount plus non-overlapping other income for the same permitted population, period and accounting basis. Separately label this total-income companion; it is not a rental-only occupancy measure. Do not combine rental cash receipts with accrual other income or add an ancillary category already included in a source subtotal. Mixed-use allocation and inventory-change denominators remain explicit mapping requirements. The original source and field assumptions remain at the stated locator. No whole formula-library approval follows.

<a id="f-r07"></a>
### F-R07 — Same-Store NOI Growth

**16 October same-store input contract under K570.** Freeze the disclosed property/entity comparison pool for both matching periods and its version. Require supported NOI for each included property in each period on the stated compatible account/basis treatment. Keep acquisitions, dispositions, unavailable periods and material changes visible with inclusion/exclusion reasons; do not add a new property to one side or delete a poorly performing property without disclosure. Show supported partial-pool results only as partial. Major redevelopment, unit changes or changed operating scope require an explicit comparability explanation or separately labeled cohort, not an invented same-store normalization. Preserve reported NOI before any separately supported analytical adjustment, and apply the same adjustment rules to both periods. Actual business explanation (market, owner choice or PM execution) needs evidence; arithmetic alone proves none of those causes. K570's nonpositive-prior convention remains unchanged. The later NOI-BUDGET-R01 percentage treatment was approved for budget comparisons and does not silently amend year-over-year reporting.


**Source:** calculation lines 621–644. **Findings:** KR21. **Current presentation ruling:** K570.

**Approved reporting convention; detailed source mapping and implementation remain to be verified.**

```text
NOI_Dollar_Change = Current_Period_NOI - Prior_Year_Same_Period_NOI
If compatible current and prior NOI are supported and Prior_Year_Same_Period_NOI > 0:
    SS_NOI_Growth_Percent = NOI_Dollar_Change / Prior_Year_Same_Period_NOI * 100
If supported prior NOI <= 0:
    SS_NOI_Growth_Percent = not meaningful
If required evidence is missing or the comparison is incompatible:
    affected result = unavailable, with the missing evidence or incompatibility identified
```

Show both NOI dollars, the dollar change and improvement / deterioration / no change. Compare the same property population, periods and compatible accounting basis. Retain excluded properties and incomplete coverage visibly; missing NOI is not zero. Do not flip the denominator to its absolute value to manufacture a positive-base percentage. F-P17 owns portfolio aggregation.

**Required inputs:** supported NOI for both periods, the disclosed comparison-property list and the reason for additions/exclusions or normalization. The historical acquisition/disposition field map is preserved at the source locator; it is not proof of a complete or compatible cohort.

**Review dependencies:** KR21; K570 settles the nonpositive-baseline display only. No universal growth target or quarterly investor-report inclusion follows. Retain formula/source versions with outputs; production implementation and representative client-data tests remain open.

<a id="f-r08"></a>
### F-R08 — Ancillary Revenue per Unit

**Source:** calculation lines 645–665. **Findings:** KR02

**Historical source math — use the scoped technical clarification below; retained for comparison, not independent execution guidance.**

```text
Ancillary_RevPU = Total_Ancillary_Revenue ÷ Total_Units
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Total_Ancillary_Revenue` | `gl_normalized_actuals` | Sum of revenue lines tagged `subcategory IN ('PARKING','STORAGE','PET','TECH','RUBS','OTHER_ANCILLARY')` |
| `Total_Units` | `properties` | `total_unit_count` |

**Review dependencies:** KR02. Do not bypass these by treating the retained code block as final.

**15 October technical clarification under UC09-01–05 and existing financial population rules.**

Define the included non-rent categories, source accounts, period, accounting basis and property population. Preserve parking, storage, pet, telecom and other streams separately where useful. Utility reimbursement is already part of F-R09; if included in an ancillary total, identify it and do not count the same dollars twice in combined income or benefit views. Keep commercial rent and other excluded categories explicit. A refundable deposit is not assumed earned ancillary revenue.

For a constant supported total residential-unit population, ancillary revenue per unit for the stated period = included reconciled revenue / total units. Label the actual period; divide by verified complete months only for a separately labeled average monthly measure. Per occupied unit, per participating household and per rentable item are different optional denominators, not silent substitutes. Changing inventory or incomplete periods require a stated reviewed exposure method; show supported dollars and counts when it is unresolved.

For a programme, distinguish physical capacity, available/eligible inventory, assigned/used inventory, billed accounts and actual payments. Any participation percentage names its specific denominator. One-time fees, recurring income, collectible amounts and received cash remain distinct. Gross income is not net benefit: use UC09's permitted-cost/collection/occupancy and capital comparison without assuming near-zero marginal cost, universal fee conversion or a programme-count target. Original illustrative arithmetic2200×65%×18×12 equals308880 of hypothetical annual gross revenue, not demonstrated NOI or demand. Actual mapping and verification remain open.

<a id="f-r09"></a>
### F-R09 — Utility Recovery Rate — verified covered period

**Source:** original calculation lines 666–686, preserved in the immutable intake. **Current direction:** K611 and K629, 13 October 2026. **Findings:** KR02. Written convention; account mapping and operating validation remain.

```text
Utility_Recovery_pct = Sum(Statement_Reimbursement_Income_For_Verified_Period)
                     / Sum(Utility_Expense_For_Same_Verified_Period) * 100
```

K629 requires evidence that the reimbursement and expense cover the same underlying service months and cost scope, not merely an equal number of statement months or rows. Prefer six complete matched months; a supported shorter comparison, including two months, is acceptable. One two-month bill covers two months when its evidence establishes that coverage. Do not pick a shorter period simply to hide poor recovery.

Use bill/service dates, recovery billing/allocation records and statement reconciliation to identify exact covered dates and amounts. Preserve accounting basis, source account/amount/version and original posting dates. When posting dates lag service coverage, show a separately labeled reconciled service-period comparison with a bridge to the raw statements; never silently move amounts in the books or invent accruals/allocations. Reliable evidence of the billing process can establish alignment without routinely rebuilding every resident charge.

Show both dollar totals and the ratio of sums, never an average of monthly percentages. Keep original monthly figures and material recent gaps/spikes visible; add a supported 12-month comparison where useful for seasonality. **T-R19 in 09_threshold-register.md owns the numerical floor/goal.** Explain common-area/special charges, actual limits, credits and category scope; do not quietly remove expense to improve recovery. Do not include a subtotal and its components twice.

If correspondence or completeness cannot be established, any raw statement ratio is provisional/unmatched, not a confirmed recovery result or proof that the owner target is met. State what period evidence is missing, seek the PM records and retain the gap in the existing case. Do not conceal an unmatched newest month by silently ending the headline earlier.

Statement income is not necessarily cash collected. Use actual supported receipts for a separately labeled cash view, and explain which service periods those receipts relate to; do not label GL income as cash. Missing data is unknown, not zero. Known zero reimbursement is zero; nonpositive total cost cannot support the standard ratio. A known zero-cost month can be part of a complete supported multi-month period, but has no valid standalone ratio. Do not cap a supported ratio at 100% to hide timing, fees, credits or mapping issues.

Use CARD-UTILITY-RECOVERY-001 for authority, permitted methods, practical improvements and PM/AM follow-through. The ratio does not prove permission to charge residents or that all cost is recoverable. The original ambiguous GL-as-collected mapping and prior sections remain in the immutable source and ruling history. No source or formula ID is deleted; actual account/period configuration and representative operating tests remain open.

**Build-handoff detail — 14 October, technical draft supporting UC01/UC04:** Reuse existing evidence/period records; this is not another monthly form or model. For each included utility category/account, retain the property, cost/reimbursement source line and version, signed amount, accounting basis, posting date, supported service interval and evidence establishing that interval. Identify original/replacement/credit relationships and whether a reimbursement amount is statement income, resident billing or verified receipt. Store only the references/aggregates needed here; resident-level source records stay in their appropriate restricted evidence location. A PM explanation of the actual billing cycle may support the match; rebuild resident allocations only when a material inconsistency needs it.

Treat a proposed interval as complete only when all included cost and recovery categories cover that same interval without unexplained gaps/overlap. Equal numbers of months can still refer to different months or different utility categories. Do not prorate a partly overlapping bill solely by days unless an appropriate evidenced allocation is established; otherwise use an actually supported common interval and expose the uncovered period. Keep the latest-period gap visible alongside any older complete comparison. Reconcile each included/excluded adjustment to source totals; a credit for an earlier interval does not become current operating improvement.

Optional deeper detail, when useful: net statement utility cost equals the matched expense total less matched statement reimbursement income; label it statement net cost, not unrecovered collectible debt. For constant reconciled total units and complete matched months, an optional average monthly per-unit net cost divides net cost by total units and the number of covered months. Label this average, preserve selected-month dollars, and use F-E04 for the distinct annualized YTD convention. Changed unit populations or partial months require a reviewed denominator treatment; do not invent one or substitute occupied units silently. A cash collection percentage requires attributable receipts and the matching billed-charge cohort, cutoff, credits and write-offs. Missing cohort detail means no asserted collection percentage, rather than mixing cash receipts from old balances with current charges. None of these displays creates permission to charge residents or a compulsory deeper analysis.

For an actually authorized new recovery opportunity, the existing UC09-03/UC04-04 comparison retains first-year and steady-state timing: eligible charges, actual collection experience, vacancy/ramp assumptions, setup/installation and administration costs, credits and ongoing fees. Distinguish statement-income effect, cash timing and one-time capital outlay. Do not add increased reimbursements and reduced utility expense as two benefits for the same dollars, or capitalize a gross revenue projection as verified net NOI. This is a conditional comparison within the agreed assignment, not a new programme in either recurring package.

Exact source-condition treatment and representative handoff cases (original reference outside this batch: `../_control/utility-source-followthrough-2026-10-14.json`) retain normal, missing-period, revised-credit and conflicting-completion examples. Arithmetic and written-method review do not establish extraction accuracy or end-to-end operation. Actual client mappings and representative source-file tests remain open.

<a id="f-r10"></a>
### F-R10 — Gross Potential Rent (GPR)

**15 October technical contract under K269/K403/K404.** Statement GPR means the source's market potential for the stated financial period and residential population. Preserve that exact subtotal, source label/sign, account population and version. Total potential rent then reflects the signed gain/loss-to-lease bridge; do not recreate GPR using occupied contract rents plus vacant market rents and call that market potential. A unit-level reconstruction, when useful and adequately sourced, sums applicable market base rent over the same unit/time population, with documented day/proration convention, inventory changes and restrictions. Compare it with the statement subtotal and explain differences; a snapshot times12 is not an observed annual statement total. Separate independent market evidence and current matched occupied-lease opportunity in F-R01. Do not treat restricted/offline units or missing market fields as ordinary zero-rent units, and do not impose an unapproved inventory exclusion. Missing coverage qualifies the reconstruction instead of replacing a supported statement subtotal.

**Earlier source comparison retained below; superseded method/default warnings are historical.** Current contract above controls the scoped technical direction; implementation and actual-source tests remain open.

**Source:** calculation lines 687–711. **Findings:** KR01

**Revision required — original algorithm removed from current execution guidance.**

- KR01: Apply the current rent definitions above (K269): GPR is market potential; Total Potential Rent reflects signed gain/loss to lease. Preserve source labels/signs and actual units. Review each ratio denominator explicitly and do not count a loss twice. Unit-level gain/loss and net-effective-market algorithms remain unresolved where source findings apply; deeper revenue bridges follow K270.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| Occupied lease rates | `rent_roll` | `current_lease_rate` where `status = 'occupied'` |
| Vacant-unit market rent | `market_rents` + `rent_roll` | `market_rent` by unit type for vacant units |

**Review dependencies:** KR01. Do not bypass these by treating the retained code block as final.

<a id="f-r11"></a>
### F-R11 — Gain-to-Lease (GTL)

**16 October current dependency resolution under K404 and LTL-DISPLAY-R01.** The written pure base-rent contract is now supplied by F-R01. For the identical supported occupied-unit cohort, above-market exposure dollars = sum(max(in-place monthly base rent minus comparable market monthly base rent,0)). Show that cohort's matched in-place and market totals and the percentage above market using the positive matched market total as denominator. Preserve the separate below-market cohort and net signed view; do not cancel the exposure silently. An annualized monthly gap is not a predicted revenue loss. No market concession, turn cost or vacancy expense enters this pure face-rent comparison; full effective renewal/relet economics remain separate.

The historical net-effective expression below is not the current execution method. Its input-definition hold is resolved at written-specification scope only; actual market/unit/date/source matching and implementation tests remain. Missing comparability prevents an unqualified result, and above-market rent is not itself evidence a resident will leave or an instruction to reduce rent. Reuse the existing market-rent/lease-choice views and one source mapping, not another client dashboard.


**Historical K404 hold on the retained net-effective expression (current base-rent replacement is above):** The retained gain-to-lease expression consumes a net-effective market rent against in-place face rent. It cannot serve as the current pure gain/loss-to-lease view without a like-for-like base-rent contract; retain any separate effective-economics comparison under its own label. This is an actual calculation-input dependency, not merely a mention of F-R01.

**Source:** calculation lines 712–738. **Findings:** KR01

**Retained source math — candidate specification, not validated code.**

```text
# Per occupied unit where InPlace_Rent > Market_Rent_NetEffective:
GTL_dollars = Sum_of(InPlace_Rent − Market_Rent_NetEffective) for units where InPlace_Rent > Market_Rent_NetEffective
GTL_pct = GTL_dollars ÷ Sum_of(Market_Rent_NetEffective for those units) × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `InPlace_Rent` | `rent_roll` | `current_lease_rate` for occupied units |
| `Market_Rent_NetEffective` | F-R01 | Net-effective market rent by unit type |
| Market source + vintage | `market_rents` | `source`, `as_of_date` (required on output, per A1) |

**Review dependencies:** KR01. Do not bypass these by treating the retained code block as final.

<a id="f-r12"></a>
### F-R12 — Concession Burn Rate (Months to Full Burn-Off)

**Source:** calculation lines 739–763. **Findings:** KR03

**15 October clarification — F-R04 owns the actual dated concession schedule.**

Do not estimate months until contractual credits end by dividing an unamortized analytical balance by average monthly allocation. Report remaining scheduled credits, overdue/unresolved credits and known final credit dates from F-R04, with the same coverage limits. No second calculation or extra routine dashboard metric is required.

**Historical formula, retained only for comparison — not current execution guidance:**

```text
Outstanding_Concession_Obligation = Sum_of(remaining_concession_value across all active leases)
Monthly_Concession_Burn = Sum_of(Concession_Value ÷ Lease_Term_Months across active leases with concessions)
Concession_Burn_Rate_Months = Outstanding_Concession_Obligation ÷ Monthly_Concession_Burn
```

Its input map below describes unamortized dollars, so the historical obligation label must not be reused as evidence of contractual amounts owed. Any future analytical allocation view must be labeled separately; it cannot replace dated credits or establish an accounting treatment. Stable F-R12 identity and original source remain preserved.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `remaining_concession_value` | `rent_roll` | Unamortized concession dollars remaining per lease |
| `Concession_Value`, `Lease_Term_Months` | `rent_roll` | `total_concession_value`, `lease_term_months` |

**Review dependencies:** KR03. Do not bypass these by treating the retained code block as final.

<a id="f-r13"></a>
### F-R13 — Rental Income Leakage (% of GPR)

**15 October technical contract — rental bridge, not proof of avoidable loss.** Reuse the source-reconciled F-R06 rental bridge and F-O02 economic occupancy for the same period, accounting basis and residential population. This removes the old dependency on net-effective loss-to-lease plus a separate concession line. If both supported statement market potential and comparable net residential rental income are available:

```text
Net_Rental_Difference = Statement_Market_Potential - Comparable_Net_Residential_Rental_Income
Net_Rental_Difference_Percent = Net_Rental_Difference / Statement_Market_Potential * 100
```

Require positive supported market potential. Reconcile the signed difference to gain/loss-to-lease, vacancy, concessions, applicable bad debt/credit loss and other rental adjustments once. Show favorable above-market offsets and unexplained residuals separately. Do not use the independent F-R01 market-gap estimate as another deduction from the statement bridge; do not count AR balances, cash-collection timing or turn costs as additional rental losses. Gross deductions and the signed net difference are distinct. A negative difference can reflect above-market rent or accounting effects; investigate rather than clamp to zero. The legacy heading remains for traceability, but client output should say rental-income bridge/difference until evidence identifies an avoidable leakage issue. The ratio alone does not prove loss recoverability, PM fault, savings or NOI benefit. Missing/incompatible mappings prevent an unqualified result.

**Earlier source comparison retained below; superseded method/default warnings are historical.** Current contract above controls the scoped technical direction; implementation and actual-source tests remain open.

**K404 value-dependency hold:** The retained leakage input map expects net-effective LTL and also has a concession line. Reconcile with F-R01/F-R06 before use so concessions cannot enter twice; no executable leakage formula is approved by K404. This is an actual calculation-input dependency, not merely a mention of F-R01.

**Source:** calculation lines 764–790. **Findings:** KR01

**Revision required — original algorithm removed from current execution guidance.**

- KR01: Apply the current rent definitions above (K269): GPR is market potential; Total Potential Rent reflects signed gain/loss to lease. Preserve source labels/signs and actual units. Review each ratio denominator explicitly and do not count a loss twice. Unit-level gain/loss and net-effective-market algorithms remain unresolved where source findings apply; deeper revenue bridges follow K270.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Vacancy_Loss`, `Concession_Loss` | F-E01 / `gl_normalized_actuals` | EGI reduction components |
| `Bad_Debt` | F-E07 | Bad debt written off for the period |
| `LTL_dollars` | F-R01 | Net-effective loss-to-lease dollars |
| `GPR_RentRoll` | F-R10 | Gross potential rent |

**Review dependencies:** KR01. Do not bypass these by treating the retained code block as final.

<a id="f-r14"></a>
### F-R14 — Net-Effective Rent (NER) as Standalone Portfolio Metric

**Source:** calculation lines 791–806. **Findings:** Shared input, period, threshold and verification rules apply.

**Historical source math — use the scoped technical clarification below; retained for comparison, not independent execution guidance.**

```text
NER_portfolio = Sum_of(Face_Rent − Concession_Value ÷ Lease_Term_Months) ÷ Occupied_Units   (per F-R03)
NER_Growth = (NER_current − NER_prior_period) ÷ NER_prior_period × 100
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**15 October technical correction — match the analytical lease population to its denominator.**

Use F-R03 to calculate each included lease's supported full-term average monthly base rent from its actual rent schedule less rent concessions once. For a clearly named cohort of distinct eligible leases/units, cohort average monthly NER = sum of those supported per-lease monthly amounts / count of those same included leases/units. Reconcile duplicate events, replacements, partial terms and missing concession data first. Do not divide a sum from signed leases, all rent-roll records or a partial sample by an unrelated occupied-unit count. This is analytical lease economics, not period rental income, cash collected or revenue per available unit.

Name whether this is an as-of active-lease view or a signed-event cohort. Preserve first leases, renewals, incoming residents and transfers as applicable. Compare growth only across a disclosed comparable population/rent basis or explain mix changes; use positive supported prior average for a meaningful percentage. Trade-out growth continues to use matched-pair aggregate rents under TRADEOUT-R01, not this average across different populations. Do not silently substitute this metric for the owner's trade-out method. Missing lease terms/credits qualify the supported subset and remain visible; actual-source binding and edge-case tests remain open.

<a id="f-r15"></a>
### F-R15 — Other Income as % of EGI

**16 October technical contract under UC08/UC09 and current income reconciliation.** Define the actual report's eligible other-income categories and its effective-gross-income denominator explicitly, on the same property/population, accounting basis and period. Numerator categories included in total operating income must be present in that denominator once. Do not substitute market potential/GPR for effective income or mix collected cash with accrued income without a labeled reconciliation. Capital contributions, borrowing and sale proceeds are not ordinary other operating income. Preserve utility reimbursement and other categories separately where useful, with gross receipts versus associated costs clearly labeled. Compute other income/positive supported EGI ×100, showing both dollar totals and sources; zero, negative or missing denominator gives no meaningful rate. A high share does not prove good performance or profitability: rental weakness, timing and one-time items may change it. Portfolio rate uses summed compatible dollars, not an average of property ratios. No target percentage or new recurring deliverable is adopted.


**Source:** calculation lines 807–821. **Findings:** Shared input, period, threshold and verification rules apply.

**Retained source math — candidate specification, not validated code.**

```text
Other_Income_pct_EGI = Total_Other_Income ÷ EGI × 100
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

<a id="f-r16"></a>
### F-R16 — Concession Escalation Rate

**15 October technical contract under the existing concession schedule and comparable-cohort requirements.** For each explicitly matched new/renewal cohort, use F-R03's full-term contractual gross base rent and qualifying rent concessions. Concession depth = sum(qualifying concession dollars) / sum(gross contractual base rent for those same leases/terms) times100, with a positive supported denominator. Compare compatible periods, lease terms and unit/condition mixes or disclose their differences. Show lease counts, actual concession dollars, depth for each cohort and the change in percentage points. A percentage growth in concession dollars is a different optional measure; it needs a positive prior dollar base and must not hide changed cohort size. A move from zero concessions to a positive amount shows newly introduced concessions and dollars/depth, not an infinite escalation percentage. Keep scheduled credits, posted accounting amounts and analytical amortization separate. No default12-month term, mandatory threshold or invented annual concession conversion.

**Earlier source comparison retained below; superseded method/default warnings are historical.** Current contract above controls the scoped technical direction; implementation and actual-source tests remain open.

**Source:** calculation lines 822–838. **Findings:** KR03

**Revision required — original algorithm removed from current execution guidance.**

- KR03: Separate contractual payment schedule, remaining promised credits and analytical monthly NER allocation. Support actual concession timing; compare equal lease terms/windows/units. Do not equate eight free weeks with 3% annual concession depth.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**Review dependencies:** KR03. Do not bypass these by treating the retained code block as final.

<a id="f-o01"></a>
### F-O01 — Physical Occupancy

**Source:** calculation lines 845–865. **Findings:** KR04/KR06. **Current requirement:** K294/K295, 7 October 2026.

```text
Physical_Occupancy = Occupied_Residential_Units / Total_Residential_Units * 100
```

Show an explicit as-of date and reconcile distinct unit IDs across the whole residential inventory. Keep vacant-ready, vacant-not-ready/offline, model/employee use and signed future move-ins visible as separate dimensions; overlapping tags must not be summed as disjoint units. A signed future move-in is not physical occupancy. Preserve whole-property counts; a useful rentable-adjusted view must state exclusions and reasons. Commercial space is separately defined.

Compare with F-O02 economic occupancy using clearly labeled dates, periods and bases. A period-end physical snapshot is not silently treated as the month's average physical occupancy. Missing or contradictory unit states remain visible; denominator and applicable classification rules must be resolved for a reliable result. Numerical targets, full mapping and operational testing remain open.

<a id="f-o02"></a>
### F-O02 — Economic Occupancy — explicit basis

**Source:** calculation lines 866–888; former title 'True Economic Occupancy'. **Findings:** KR01/KR02. **Current requirement:** K295, 7 October 2026. Comparing physical and economic occupancy is required, not an optional later extra. The original metric is retained; 'true' must not conceal a choice of accounting basis.

Technical basis-specific expressions for reconciliation:

```text
Economic_Occupancy_Income_Basis = Net_Rental_Income / Market_Potential_Rent * 100
Economic_Occupancy_Collection_Basis = Supported_Rental_Cash_Receipts / Market_Potential_Rent * 100
```

Use the same stated property/residential population and financial period. The income-based expression uses the F-R06 reconciled statement rental amount. The collection-based expression needs actual supported rental receipts, returns and reversals; a GL label containing 'collected' does not establish receipt evidence. State whether receipts include older arrears or advance payments and explain timing effects; do not invent attribution where records cannot support it. Ancillary income must not inflate either rental-only numerator.

The statement market potential is the K269 reference for this comparison. A separately sourced market model is a labeled scenario, not a silent denominator substitute. K403 selects statement-income basis as the primary monthly display. Client-specific mapping remains to reconcile; cash receipts remain a separately supported companion. K295/K403 do not allow an unlabeled choice between income and receipts. Do not silently switch bases when data is missing. Show the missing-input reason where a required comparison is unavailable. Nonpositive potential prevents the ratio; do not cap a supported value at 100% to hide advance/prior-period receipts or mapping issues.

**K403 deduction check:** F-R06 is the sole rental-bridge owner. Starting from statement market potential, apply signed gain/loss to lease and each supported vacancy, rent-concession, rental bad-debt/credit-loss and other rental adjustment once under the reporting basis. Starting from an already-net subtotal does not justify deducting them again. No additional deduction of outstanding AR already reflected in that subtotal. Turn costs, operating expenses, CapEx and debt service belong in separate economics/cash/return measures, not this rental ratio. Ancillary/commercial revenue cannot inflate it. Map employee/model-unit discounts and other non-revenue classifications explicitly; if booked elsewhere or unclear, reconcile with accounting and disclose the limitation rather than silently change the books or assert complete deductions. This is EnVero's explicit income-basis convention, not a claim that every published economic-occupancy definition is identical.

Show the difference from physical occupancy in percentage points with its period/date caveat and supported drivers: vacancy value, below-market lease pricing, concessions, collection loss, timing or other evidenced adjustments. Different unit values and a snapshot-versus-period comparison can also affect the gap. Do not label the entire gap PM execution failure or cash loss.

A primary-source historical example uses recognized rental revenue rather than receipts and defines its own potential denominator: [Washington REIT, Q4 2016 supplemental definitions](https://www.sec.gov/Archives/edgar/data/104894/000010489417000011/q42016supplemental.htm). This demonstrates why the basis must be explicit; it is not an adopted current EnVero benchmark or formula authority.

<a id="f-o03"></a>
### F-O03 — Leased Percentage (Forward Pipeline)

**15 October technical contract under CARD-OCCUPANCY-001 and KR04.** Distinguish physical occupancy as of a date, signed leasing pipeline, and forecast occupancy at a future target date. Use distinct residential units and actual signed lease records; an application marked approved is not a signed lease. For a clearly labeled current leased-position view, count unique units that are currently occupied or have a supported noncancelled signed future lease in the explicitly selected window. Count a unit once even if the outgoing resident and a future signed lease both appear; show notice exposure, future start dates and units without replacement separately. This combined view is not proof of future occupancy.

For a forecast target date, reconstruct each unit's supported expected occupancy from move-out, move-in and lease-event dates rather than adding all signed move-ins to today's occupied count. Show uncertain plans, cancellations, overlapping records and unconfirmed timing as exceptions. Divide by the supported total residential inventory for that date; any offline-adjusted view is separately labeled. Do not apply the old source60-day default as policy. Unknown inventory or material unresolved duplicate/conflicting unit records prevents an unqualified percentage. Retain signed pipeline counts separately from the forecast, and preserve historical cutoff/version when revised data arrives.

**Earlier source comparison retained below; superseded method/default warnings are historical.** Current contract above controls the scoped technical direction; implementation and actual-source tests remain open.

**Source:** calculation lines 889–908. **Findings:** KR04

**Revision required — original algorithm removed from current execution guidance.**

- KR04: Use distinct unit/lease IDs and explicit as-of dates, eligible cohorts, numerator/denominator/exclusion counts. Keep whole-property and operational offline-adjusted occupancy separate. Distinguish actual make-ready duration, open vacancy age and completed vacancy duration. Treat estimated lease term as an assumption, never contractual fact.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Occupied_Units` | `rent_roll` | Count where `status = 'occupied'` |
| `Signed_Future_MoveIns` | `rent_roll` | Count where `status = 'approved'` and `move_in_date ≤ today + 60 days` |
| `Total_Units` | `properties` | `total_unit_count` |

**Review dependencies:** KR04. Do not bypass these by treating the retained code block as final.

<a id="f-o04"></a>
### F-O04 — Occupied-unit economic exposure: separate views

**Approved EXPOSURE-VIEWS-R01, 16 October.** Use separate existing views, not the historical combined shadow-vacancy score. Preserve current physical vacancy (F-O01), dated forward leasing exposure (F-O04b/F-O12), overdue balances and collection status (F-E08/F-E09 and COL), comparable base-rent gaps (F-R01/F-R11), and concessions (F-R03/F-R04). Show actual dollar amounts, relevant units/cohorts, source periods and material gaps. These are different questions; do not add overlapping exposures as a new loss total, label occupied units physically vacant, or infer uncollectibility, departure or resident fault from a cutoff. Link meaningful issues to the existing case and supported recommendation. No useful underlying information, optional detail or follow-through is removed.

**Explicit source disposition:** Retain original formula identity, lines909–946 and the historical input map below as comparison evidence. The composite and its60-day/80%/10% classification defaults are not adopted. The old net-effective dependency does not govern current execution; the separate rent-gap view consumes current F-R01. Actual source matching and later implementation tests remain required. This resolves the earlier owner-choice hold at presentation/specification scope only.


**Historical K404 hold resolved at written-specification scope by EXPOSURE-VIEWS-R01 above.** Original composite is non-adopted source evidence; no classification threshold follows.

**Source:** calculation lines 909–946. **Findings:** KR04

**Historical non-adopted composite — reference evidence only, not current execution guidance.**

```text
EconomicDrag_Count = Count of units where status = 'occupied' AND any of:
  (a) eviction_filing_active = TRUE                                  (in eviction)
  (b) delinquency_days_outstanding > 60 AND balance > 0             (60+ delinquent — likely uncollectable)
  (c) lease_rate < (Market_Rent_NetEffective × 0.80)
        AND below_market_rationale IS NULL                          (MTM materially below market, undocumented)
  (d) concession_period_active = TRUE
        AND net_current_rent ≤ (Market_Rent_NetEffective × 0.10)    (full-concession / near-zero net rent now)

EconomicDrag_Pct = EconomicDrag_Count ÷ Total_Units × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| Eviction status | `rent_roll` joined `delinquency_aging` | `eviction_filing_active` |
| Delinquency status | `rent_roll` joined `delinquency_aging` | `days_outstanding > 60` AND `balance > 0` |
| Below-market threshold | `market_rents` (F-R01) + `rent_roll` | `current_lease_rate < (Market_Rent_NetEffective × 0.80)` |
| Below-market rationale | `rent_roll` | `below_market_rationale` (nullable — NULL means undocumented) |
| Concession / net rent now | `rent_roll` | `concession_free_months_remaining > 0`; `net_current_rent` |

**Review dependencies:** KR04. Do not bypass these by treating the retained code block as final.

<a id="f-o04b"></a>
### F-O04b — Shadow Vacancy — Forward Pipeline

**16 October technical contract under occupancy S1–S3, FUN and KR04.** Keep this as a dated forward leasing/exposure view, separate from current physical vacancy. Pin the as-of date and chosen window; identify distinct units and actual dated notice, vacancy, availability/readiness, marketing, signed renewal/replacement and expected possession events. One unit may have several tags but is counted once in an overall distinct-unit total. Show category counts with overlap disclosed instead of summing them blindly. A future signed lease is not current occupancy or proof a unit is ready. A missing renewal offer is not confirmed intent to vacate; distinguish confirmed departure, unresolved renewal outcome, actual vacancy and marketing/readiness concern. Preserve changed/cancelled agreements and missing status evidence. If a whole-property rate is used, retain supported total residential units and show numerator coverage; a partial operational denominator is a separately labeled view. No automatic renewal probability, shadow-vacancy classification or extra recurring task follows. Reuse actual occupancy, leasing and case records.


**Source:** calculation lines 947–981. **Findings:** KR04

**Retained source math — candidate specification, not validated code.**

```text
ForwardPipeline_Count = Count of units where any of:
  (a) notice_to_vacate = TRUE AND NOT re_leased
        (NTV with no signed replacement lease)
  (b) status = 'available_to_rent' AND marketing_status != 'marketed'
        (ATR not yet marketed)
  (c) known_roll_to_vacancy = TRUE
        (lease expiring in window with renewal_offer_status IN ('declined','not_offered')
         and no replacement lease signed)

ForwardPipeline_Pct = ForwardPipeline_Count ÷ Total_Units × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| Notice-to-vacate / re-lease status | `rent_roll` / `lease_events` | `notice_to_vacate`, replacement-lease flag |
| ATR marketing status | `rent_roll` | `status = 'available_to_rent'`, `marketing_status` |
| Roll-to-vacancy | `rent_roll` / `lease_events` | `lease_end_date` in window, `renewal_offer_status`, replacement-lease flag |

**Review dependencies:** KR04. Do not bypass these by treating the retained code block as final.

<a id="f-o05"></a>
### F-O05 — Lease Expiration Concentration

**Source:** calculation lines982–1017. **Findings:** KR04, KR06. **Current decisions:** K30/T-R04, K302 and EXPIRATION-R01 (original reference outside this batch: `../_control/expiration-denominator-ruling-2026-10-15.json`),15 October2026.

**Owner-selected denominator: total residential units.** At a dated property snapshot, concentration = distinct current fixed-term residential lease expirations in the applicable rolling45-calendar-day window / reconciled total residential units ×100. Vacant residential units remain in the denominator. Active-lease count, occupied units and commercial space count are not substitutes. With100 residential units,80 active fixed-term leases and13 expirations, the result is13%, not16.25%.

Retain the existing limit: no more than15% in any45-day window. A value above15% is flagged; exactly15% is within the numeric limit when evidence is complete. A calendar window includes its start date and the following44 days; a date45 days after the start is outside it. Evaluate rolling windows across the covered forward12-month horizon, including the horizon boundaries; do not substitute monthly buckets. State source coverage where a full window extends beyond available dates. A maximum can occur at an expiration date; retain tested start/end dates and the limiting window.

Use the reconciled inventory and distinct current contractual records at the stated as-of date. Apply verified effective amendments/renewals once and retain superseded dates/history; do not count both the replaced and current expiration. Preserve original contractual term mix, month-to-month exposure, notices, signed renewals/move-ins and forecast departures as distinct views. An expiration is not a certain move-out. Material inventory changes, shared-unit/nonstandard lease records and conflicting dates require explicit reconciliation rather than a silent denominator change.

Show numerator, denominator, percentage, window endpoints, snapshot and known missing/conflicting records. Missing expiration dates or an unsupported/nonpositive denominator prevent an unqualified pass. Supported results may be shown with the affected coverage limitation; unknown dates are not zero expirations. No contract dates may be changed to flatten the chart.

The original source's90-day and30-day algorithms remain historical candidates at the immutable source locator. The earlier active-fixed-term denominator was a proposal and is not adopted. Synthetic method fixtures accompany EXPIRATION-R01; actual source binding, production implementation and operating tests remain open.

<a id="f-o06"></a>
### F-O06 — At-Risk Revenue (90-Day Forward)

**15 October technical scenario contract under the existing lease-choice, collections and forward cash requirements.** Retain a dated forward revenue-exposure view, including a90-day scenario where useful; do not install the source's weekly cadence,70% downward-tradeout probability,25% cure assumption,5% rent test or arbitrary30-day month. Define the actual start/end dates and a supported baseline for that horizon. Compare explicitly stated renewal, re-leasing, rent, vacancy, concessions and collection scenarios on the same unit/time population. Use F-R02/R03 and the lease-choice method for rent/concessions/turn economics; show non-revenue turn costs separately.

Calculate scenario future rental revenue minus baseline future rental revenue for the matching horizon and show signed dollar difference. Optional percent uses the same supported positive baseline revenue and horizon, not one month's EGI against three months of exposure. An expired lease without a renewal offer is uncertain, not automatically a low-probability renewal. No probability-weighted expected loss without a defensible applicable basis and explicit assumption. Opening overdue AR is a stock: show its recovery/cash scenarios separately from future earned rent, and combine only in a reconciled cash forecast that counts each receipt/exposure once. Use alternative scenarios/ranges when probabilities are unavailable. Do not claim an adverse case will occur or attribute it to PM execution without evidence. Missing lease dates, terms, inventory or collection links qualify only affected components; retain coverage and next evidence requests.

**Earlier source comparison retained below; current technical contract above supersedes incompatible source defaults. Implementation and actual-source tests remain open.**

**Source:** calculation lines 1018–1042. **Findings:** Shared input, period, threshold and verification rules apply.

**Revision required — original algorithm removed from current execution guidance.**


The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

<a id="f-o07"></a>
### F-O07 — Renewal Rate

**Approved RENEWAL-OUTCOME-R01, 16 October.** Use the same original scheduled-expiration group and a pinned observation cutoff. Keep actual counts visible: original cohort; signed fixed-term same-unit renewals; confirmed month-to-month or short-extension same-unit continuations; actual departures; internal transfers; nonoffers and unresolved outcomes. Count the same lease/household episode once in an outcome category at that cutoff; retain status revisions and their evidence. An unexpired old lease, unsigned proposal or missing record does not prove a continuation.

Headline same-unit retention = confirmed signed renewals plus confirmed same-unit continuations, divided by the original supported expiration cohort, times100. Show its numerator/denominator and continuation types. Internal transfers are separately visible as retained at the property, not same-unit renewals; any property-level retention view must label its added transfer count. Do not remove nonoffers or unresolved cases merely to improve the rate; show relevant reasons and coverage. Offer acceptance remains a separate view using valid signed offered renewals and their same eligible offer group, not unrelated signing-month activity. Replacements/counteroffers must not multiply the original offer episode. Missing or zero eligible denominator is respectively unavailable or not applicable, not100%.

Example:20 expirations;12 fixed-term renewals;3 confirmed month-to-month continuations;4 departures;1 unresolved. Show12 renewals,15/20 confirmed same-unit retention =75%, including3 month-to-month, and1 unresolved. Actual renewal economics/trade-out still follow the signed agreement and approved signing-period method; retention is not a rent-change calculation. Preserve actual counts and dated source evidence in the existing leasing record, not a new tracker.


**Source:** calculation lines 1043–1061. **Finding:** KR04. **Current decision:** K298.

Track the same scheduled-expiration group from offers through signed renewals, departures and unresolved decisions. Show month-to-month continuations, nonoffers and exclusions with their reasons. Overall retention and offer acceptance are separate outputs; segment by unit type where useful. Retain original expiration-cohort membership and signed/effective/move-out dates so later revisions cannot rewrite past results invisibly.

Do not divide renewals signed this month by an unrelated set of expirations this month. The historical input table’s event-month filtering is preserved at the immutable source, not current execution guidance. The current RENEWAL-OUTCOME-R01 above supplies the reporting convention; bind actual unresolved/extension/transfer/nonoffer evidence before production use and display counts and coverage. Full ratio fixtures, exact property mapping and operational acceptance remain pending.

<a id="f-o08"></a>
### F-O08 — Turnover Rate: Monthly and Year to Date

**Approved TURNOVER-MONTH-COUNT-R01, 16 October; later clarification controls.** Use the firm supported total residential unit count for the reporting month, with its reporting cutoff/as-of date and inventory source explicit. Do not use the proposed average-inventory or time-weighted denominator. Monthly move-out count / that monthly total residential unit count ×100 gives monthly turnover. Count actual qualifying move-out events once; retain legitimate repeated episodes and separately identified internal transfers under the existing K313 scope. A same-unit renewal is not a move-out. Vacant units remain part of total residential inventory; occupied-unit count is not the denominator.

Keep the month, actual move-out count, actual total residential units and percentage visible together. For example,10 move-outs and120 units for the reporting month =8.33%, explicitly showing10/120; do not substitute110 average units. If the unit total differs from the previous report, show the change and reason where known; do not quietly rewrite old monthly rates with today's count. A source cutoff mismatch or contradictory inventory is an input gap requiring clarification, not a reason to invent an average. Missing/zero inventory prevents a valid percentage while supported event counts remain visible.

Preserve K311's actual year-to-date tracking as supporting monthly-report context: cumulative qualifying move-out events since the stated year start and the corresponding monthly history. Where presenting the cumulative rate, label it YTD move-outs per reporting-month residential units, using that same firm monthly count; show both counts, coverage and inventory changes. Do not average monthly rates, add monthly percentages across differing unit populations or annualize YTD. A changed-population YTD rate is a stated current-inventory comparison, not proof of constant historical exposure. This applies the owner's monthly-count clarification to the existing reporting views; it does not change the separate expense-per-unit original/final comparison.


**Source:** calculation lines 1062–1082. **Finding:** KR04. **Current requirement:** K311.

Required outputs are turnover percentage for the actual reporting month, actual year-to-date period, and retained trends. Keep numerator counts, unit denominator, dates, coverage and calculation basis visible. Do not substitute the former annualized rate, add monthly percentages without reconciling the population, or infer YTD completeness from the current month’s report.

**Method approved at K313 scope:** count supported actual move-out events during the relevant period against the defined residential-unit population, with internal transfers and reasons separately visible. A same-unit renewal is not a move-out. Keep repeat genuine events distinct from duplicate records. Show incomplete history as partial; bind actual year start, unit-count changes, the approved reporting-month denominator and legitimate same-unit multiple turnovers before execution.

For a fixed, fully covered unit population, the fixed-population period rate is period move-out events divided by that unit count, times100. YTD uses cumulative qualifying events since the stated year start, without annualizing. TURNOVER-MONTH-COUNT-R01 above resolves the changed-inventory presentation using the reporting-month firm count; event identity, source cutoff and year-boundary mapping still require fixtures. The previous average-exposure proposal was not adopted.

The source’s annualized expression remains at its immutable locator for optional later evaluation. Annualized/trailing12 views cannot replace the requested actual periods. Turnover is distinct from renewal acceptance, physical occupancy, make-ready duration and completed vacancy duration. Full input mapping and fixtures remain.

<a id="f-o09"></a>

**K198/K314/K315:** Completed vacancy duration differs from actual make-ready time and open vacancy age. Routine units follow standard-turn treatment; renovation/major damage and consequential exceptions require notice/detail. Never invent missing actual dates or treat a routine classification as completion. Loss estimates require supported comparisons; ordinary cases do not require a full deep dive.

### F-O09 — Average Days Vacant (ADV)

**Source:** calculation lines 1083–1105. **Findings:** KR04, KR06

**Historical source math — use the scoped technical clarification below; retained for comparison, not independent execution guidance.**

```text
ADV = Sum_of(Movein_Date − Moveout_Date) for all units that turned in the period ÷ Count_of_units_that_turned
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Moveout_Date` | `lease_events` | `event_date` where `event_type = 'moveout'` |
| `Movein_Date` | `lease_events` | `event_date` where `event_type = 'movein'` for the same unit, next event after moveout |

**Review dependencies:** KR04, KR06. Do not bypass these by treating the retained code block as final.

**15 October technical clarification under TURN-01–06 and K198/K314/K315.**

Pair each actual vacancy episode's confirmed start and end for the same unit. Preserve source event definitions: resident departure, legal possession, work readiness, lease signature, lease commencement and actual occupancy are not interchangeable. The primary completed-vacancy calculation requires the applicable start/end definition to be recorded; a planned or signed lease cannot prove actual end of vacancy. If possession and recorded move-out differ materially, show the difference and resolve the intended measure with PM/AM rather than invent a date.

For a disclosed cohort of completed episodes using one verified day convention, ADV = sum of completed vacancy durations / number of those episodes. State the cohort-selection event and period. Repeated genuine vacancies of one unit are separate episodes; duplicate records are not. Show counts, missing/unmatched episodes and unit-type context. Current open vacancy age and make-ready time are separate views, so open long vacancies do not disappear merely because ADV uses completed episodes. Do not average property means to obtain portfolio ADV; aggregate underlying durations and counts.

Calendar elapsed days can be used when that is the documented source convention; inclusive/exclusive day treatment must be consistent and explicit before applying a target. Negative/reversed intervals are exceptions, not zero days. Same-day and timestamp/timezone treatment require source-specific checks. Compare only with the approved property target for the same measure; no universal Monday cycle or1.5x trigger. A dollar-loss scenario needs supported rent, actual exposure/turnover and a stated counterfactual; days alone do not establish savings. Missing definitions remain an input/configuration gap, not a completed calculation.

<a id="f-o10"></a>
### F-O10 — Lead-to-Lease Conversion Rate

**15 October technical matching contract under FUN-01–06 and MKT-01–06.** Use the PM's documented stage definitions and stable prospect/household/application/lease links, retaining source event IDs and correction history. Distinct stages need not occur in a forced sequence. Deduplicate repeated messages/status exports using supported IDs; do not infer that two similar names are the same person. Transfers, joint applicants, multiple inquiries and multiple signed/cancelled leases need explicit record links; preserve unmatched rows and counted populations without importing resident-level data into this planning folder.

For a selected origin cohort and fixed observation cutoff, stage conversion = distinct eligible origin-cohort entities reaching the specified outcome by cutoff / distinct eligible entities in that same origin cohort. Disclose origin event/window, qualification rule, outcome definition, observed time and counts. Signed lease and actual move-in are separate outcomes. Keep cancellations/withdrawals and immature cases visible. Activity totals in a calendar month remain a different view; a lease signed this month from an earlier lead cannot be divided into this month's unrelated leads to imply conversion. Zero eligible origins gives no ratio, while zero observed outcomes with a known eligible cohort gives zero observed conversion with its age caveat.

For cost per outcome, use matched campaign/service-period spending and supported attributed outcomes. Retain first, assisted, multiple and unknown source labels. A documented exclusive or fractional attribution convention must reconcile allocated spend/outcomes back to the same total; do not count one lease fully for several channels and then sum them as unique leases. Channel results lacking reliable cost or attribution remain qualified. Cost with zero outcomes is displayed as spend with no observed result, not a finite cost-per-lease. Compare equal observation ages and later collection/early-departure evidence where supported. This supports recommendations, not causal proof or automatic campaign changes. Implementation must bind actual source IDs and test missing, duplicate, cancelled, delayed and revised events; no universal attribution window or model is adopted.

**Earlier source comparison retained below; superseded method/default warnings are historical.** Current contract above controls the scoped technical direction; implementation and actual-source tests remain open.

**Source:** calculation lines 1106–1125. **Finding:** KR04. **Current decisions:** K305/K306.

Match distinct prospects and their dated events across inquiry, tour, application, signed lease and actual move-in stages. Document stage/qualification definitions with the PM using permitted criteria. Reconcile campaign costs to invoiced/posted/service periods, preserve multiple/unknown source attribution and avoid counting one prospect/lease twice in aggregate totals.

The former same-period leases-divided-by-qualified-leads formula and automatic toured-or-applied qualification are preserved at the immutable source locator; they are not current execution instructions. A calendar-month activity view may coexist but must not imply matched conversion. Compare cohorts at a stated observation age and mark immature outcomes; actual lag governs rather than forcing a one- or two-month shift. Matthew reports existing source tracking and often later-month outcomes; the actual records/integration have not been verified here.

Show supported cost per signed lease and per actual move-in alongside counts and later collection/early-departure outcomes. With no outcomes, show spend and no observed result rather than divide by zero; missing attribution is not zero cost or zero conversion. Exact matching, stage deduplication, attribution convention, observation windows and representative fixtures remain to specify. No automatic budget, applicant or resident decision.

<a id="f-o11"></a>
### F-O11 — Leasing Team Inquiry Response Time

**15 October technical contract under FUN-01/03 and proportionate PM oversight.** Measure elapsed time from a supported inquiry timestamp to a supported first substantive response, with event identity, channel and time zone. Keep automated acknowledgments distinguishable from responses that address the inquiry; do not infer response content from a timestamp alone. A confirmed response before the recorded inquiry indicates a link/time issue requiring reconciliation, not negative response time. Keep repeated contacts and responses tied to the underlying inquiry; don't turn one exported status into multiple observations.

Show valid responded count, median and useful distribution/long-tail detail, plus unanswered count and age at the observation cutoff. An average of answered cases alone must not imply all inquiries were handled. Missing timestamps and unlinked responses remain coverage gaps. Calendar elapsed time is distinct from a working-hours measure; a working-hours variant requires the actual applicable schedule/time zone and must disclose it. Do not invent a universal response SLA, exclude weekends silently, or rank teams with materially different coverage/channels/periods. Investigation remains high-level and concern-triggered under existing service scope; this does not introduce continuous staff surveillance.

**Earlier source comparison retained below; superseded method/default warnings are historical.** Current contract above controls the scoped technical direction; implementation and actual-source tests remain open.

**Source:** calculation lines 1126–1146. **Findings:** KR04, KR21

**Revision required — original algorithm removed from current execution guidance.**

- KR04: Use distinct unit/lease IDs and explicit as-of dates, eligible cohorts, numerator/denominator/exclusion counts. Keep whole-property and operational offline-adjusted occupancy separate. Distinguish actual make-ready duration, open vacancy age and completed vacancy duration. Treat estimated lease term as an assumption, never contractual fact.
- KR21: Annualize eligible flows only; ratios use matched operands and stocks retain an as-of date. Preserve actual, YTD and selected-month displays under the scoped monthly decisions. Track completeness, estimation and verification separately. Retain original runs and allow separately versioned restatements with a reason. Define null, zero, no-debt, partial-cohort, precision and insufficient-history handling per formula.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Inquiry_Timestamp` | `crm_leads` | `created_at` |
| `First_Response_Timestamp` | `crm_leads` | `first_response_at` (NULL if no response yet) |

**Review dependencies:** KR04, KR21. Do not bypass these by treating the retained code block as final.

<a id="f-o12"></a>
### F-O12 — Pre-Leasing Depth

**16 October technical contract under occupancy S1–S3, FUN and KR04.** Specify the observation date and future window before calculating. Freeze the eligible distinct-unit cohort: supported units vacant or with lease expiry in that window, under the stated inventory/source scope. Keep expiring occupied and already-vacant subgroups visible. Numerator is distinct eligible units covered by a valid signed renewal/replacement/future lease for the relevant opening or expiration, not the raw count of lease rows. A renewal and replacement record for the same unit cannot count twice; conflicting agreements require correction. Do not include leases for units outside the denominator, or remove a unit from the frozen denominator merely because it was preleased. Expose contracts beginning after an expected vacancy gap and actual readiness concerns; signed coverage does not prove uninterrupted occupancy. Calculate covered distinct eligible units/eligible distinct units ×100, with both counts and exclusions. No eligible units means not applicable; missing inventory/status evidence means unavailable or explicitly partial. Do not use an application or verbal commitment as signed coverage. The view supplements actual/forward occupancy, not a new occupancy definition or universal preleasing target.


**Source:** calculation lines 1147–1161. **Findings:** KR04

**Retained source math — candidate specification, not validated code.**

```text
PreLeasing_Depth = Signed_Future_Leases_for_Window ÷ Units_Expiring_or_Vacant_in_Window × 100
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**Review dependencies:** KR04. Do not bypass these by treating the retained code block as final.

<a id="f-o13"></a>
### F-O13 — Lead Volume Decline Index

**16 October technical contract under FUN-01–06 and KR04.** Use the confirmed PM/source definition of qualified leads and deduplicated supported prospect events. Define the property's week boundaries, time zone, channels and scope. Compare a complete selected week with the same-length preceding completed weeks; the source four-week mean is an optional labeled comparison window, not a newly mandatory cadence or alert rule. Exclude the selected week from its own baseline. Incomplete history or changed source/qualification rules must be disclosed, not filled with zeros. For a supported positive baseline, change = (current count minus baseline mean)/baseline mean ×100; label negative as decline and positive as increase, with both counts. Zero baseline gives no defined percentage; distinguish an observed zero from unavailable data. If comparing partial weeks, use explicitly matching elapsed coverage rather than full-week totals. Explain availability, unit types, seasonality, campaign lag and source changes before blaming execution. Existing concern-driven investigation and PM-led marketing responsibilities remain; no automatic budget/pricing action or external software adoption.


**Source:** calculation lines 1162–1177. **Findings:** KR04

**Retained source math — candidate specification, not validated code.**

```text
Lead_Volume_Decline_Index = (Qualified_Leads_this_week − Qualified_Leads_trailing_4wk_avg)
                           ÷ Qualified_Leads_trailing_4wk_avg × 100
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**Review dependencies:** KR04. Do not bypass these by treating the retained code block as final.

<a id="f-e01"></a>
### F-E01 — NOI vs. Budget

**Source:** original calculation lines 1184–1230. **14 October technical reconciliation:** draft input/calculation method supporting K269/K271/K272, K355, K369, K549, K570 and K631. This supplies the missing method; it does not adopt a new accounting policy, universal threshold, lender convention or operating implementation.

**Start with reported results.** Retain statement NOI exactly as reported, its entity/property population, accounting basis, period and source version. Separately recompute the subtotal from the included source operating-income and expense lines; show any difference rather than silently replacing the reported number. Preserve native account mappings and excluded/ambiguous lines under K271. Do not count a subtotal and its children together. Loan proceeds, owner contributions and sale proceeds are not treated as operating revenue in the analytical comparison; actual statement classifications remain visible for reconciliation.

For the analytical operating-income basis, use reconciled net rental income (F-R06) plus supported other operating income, including relevant commercial/ancillary income. Do not subtract vacancy, concessions or bad debt again if already reflected in the source rental subtotal. GPR means market potential; preserve signed gain/loss to lease before subsequent deductions. Do not replace a sourced subtotal with an incomplete reconstruction. Missing material inputs qualify or stop the affected result, not all independent analysis.

For a comparable analytical NOI, distinguish operating expenses from financing, depreciation/amortization, capital work and reserve transfers. Keep property taxes/insurance/management expense in their actual supported operating treatment; classification uncertainty goes to accounting under FI-04/CAP-POL-01. A one-time expense is not automatically capitalizable or an approved add-back. Preserve reported NOI and a separate signed bridge for each supported analytical adjustment, its reason, evidence, period and reviewer under K272. Neither a draft adjustment nor a corrected classification proves operating improvement or changes fee, covenant or distribution authority.

```text
Recomputed_Statement_NOI = Sum(Included_Statement_Operating_Income) - Sum(Included_Statement_Operating_Expense)
Reconciliation_Difference = Recomputed_Statement_NOI - Reported_Statement_NOI
Analytical_NOI = Reported_Statement_NOI + Sum(Supported_Signed_Analytical_Adjustments)
NOI_Budget_Dollar_Variance = Comparable_Actual_NOI - Comparable_Approved_Budget_NOI
When comparable approved budget NOI > 0:
    NOI_Budget_Variance_Percent = NOI_Budget_Dollar_Variance / Comparable_Approved_Budget_NOI * 100
    NOI_Budget_Attainment_Percent = Comparable_Actual_NOI / Comparable_Approved_Budget_NOI * 100
```

Variance and attainment are different labels: $90,000 against $100,000 is -10% variance and90% attainment. Positive variance means higher NOI, not necessarily a sustainable improvement. **Approved display — NOI-BUDGET-R01, 15 October:** Show dollars and percentage for a nonzero budget. For a negative budget, percentage improvement/deterioration = (actual NOI minus budget NOI) / absolute budget NOI times100. Label that base explicitly; it is not ordinary division by a negative budget or budget attainment. A budgeted loss of $20,000 versus an actual loss of $10,000 reads **$10,000 better than budget / 50% smaller loss than anticipated in budget**. A larger loss is worse than budget. A loss-to-profit change states both amounts and improvement relative to the budgeted loss; do not describe more than100% improvement simply as a smaller remaining loss. At zero budget, show the dollar change and **percentage not applicable**; do not divide by zero. K570’s separate prior-period-growth convention remains unchanged. Portfolio comparisons use sums over the same disclosed population, not averaged property percentages.

**Explain the movement, not merely the ratio.** Use the original approved budget, amendments, forecast and original underwriting as distinct dated comparisons. Select the relevant comparison; do not silently replace the budget with the latest forecast. For matched account scope, income changes contribute with their sign and expense increases reduce NOI. Sum nonoverlapping line/category contributions to the NOI change; show any unexplained residual. Preserve rent/rate, occupancy/vacancy, concessions, bad debt, ancillary income and major expense drivers when supported. A detailed rent/volume decomposition requires compatible populations and an explicit interaction treatment; do not add overlapping rent, occupancy and concession estimates to a line-item bridge. Monthly supported explanations feed quarterly/strategy review without a duplicate compulsory report. Separate market conditions, owner funding/decisions, source timing/classification and PM execution before assigning cause. Supported recommendations and follow-through use FI-05/07/08 and the shared case.

**Known missing costs:** Use K549's concise PM submission section for unposted invoices, completed work not yet billed, disputes and significant deferred work, with amount/timing or explicit uncertainty. Do not certify completeness from silence, invent zero expense or assume deferred work is already a liability. A revised ledger reruns affected comparisons and retains prior versions.

**Cash and lender boundaries:** NOI is not usable bank cash or an authorization to distribute. Reserve-based cash-flow views, actual debt service and lender tests remain in their own formulas/actual agreements. Do not revive the original universal NCF/agency-test claim, misnamed after-debt CFADS expression or4% imputed management-fee default. A supported lender/underwriting adjustment must be separately labeled and drawn from the applicable requirement; it does not alter reported P&L.

**Input contract:** entity/property population; source line IDs and sign convention; period and cash/accrual basis; original statement NOI; income/expense subtotals and scope; budget version/approval and corresponding lines; adjustment evidence/reviewer; incomplete or revised inputs; comparative baseline/source dates. Same-store growth remains F-R07/F-P17 with its existing K570 convention. No new normalized chart of accounts or routine reconstruction requirement.

**Checks and remaining work:** Reproduce source subtotal, budget dollars, variance/attainment labels, signed bridge and portfolio sums. Keep unsupported causes as hypotheses. The linked NOI source review (original reference outside this batch: `../_control/noi-package-followthrough-2026-10-14.json`) contains bounded synthetic checks and explicit source/configuration gaps. Representative extraction and end-to-end service tests remain for the implementation and test environment.


**16 October technical completion of SPEC-NOI-ATTRIBUTION-01 — optional explanation, not causal attribution.** Keep the signed, nonoverlapping account/category bridge above as the main view. Use deeper price/quantity/cohort detail only when it adds useful explanation and the underlying records support it. No new card, recurring report, PM score, mandatory target or package entitlement is introduced.

For one reconciled income or expense component that actually equals rate times quantity, define base-period rate r0 and quantity q0, and comparison-period rate r1 and quantity q1. Use a consistent unit of measure, time basis, currency, source scope and accounting treatment; unequal periods require separately labeled normalization, not silent changes to reported results. Quantity must represent the supported exposure being priced (for example, billed service quantities or compatible unit-months), not an unrelated occupancy snapshot. Then the exact arithmetic bridge is:

```text
Rate effect        = (r1 - r0) * q0
Quantity effect    = r0 * (q1 - q0)
Combined effect    = (r1 - r0) * (q1 - q0)
Component change   = Rate effect + Quantity effect + Combined effect
                   = r1*q1 - r0*q0
```

The combined effect is the portion arising because both inputs changed. Show it separately in optional detail; do not assign it entirely to pricing, leasing, the PM or EnVero. For income, these signed changes contribute directly to NOI. For an expense measured as positive cost, reverse each contribution's sign when showing its NOI effect. Preserve signed source adjustments and reconcile them before applying that cost convention. A mathematical explanation does not prove who caused an outcome.

Use a stable matched cohort or calculate the identity for comparable units/categories and sum the contributions. Keep new/removed properties, units, services and meaningful mix changes separate. A higher portfolio average rent caused by adding expensive units is not automatically rent growth on existing units. With compatible positive quantity totals, an optional mix split within a fixed supported cohort can use qit = Qt*wit (Qt is total quantity and wit is cohort share): quantity effect at base rates = (Q1-Q0)*sum(ri0*wi0); mix effect at base rates = Q1*sum(ri0*(wi1-wi0)). Together these equal sum(ri0*(qi1-qi0)). Retain the separate summed rate and combined effects above. If either total is zero, rates are missing for an entrant/exit, or the cohort is not comparable, use separately labeled cohort entry/exit or unallocated change instead of inventing a rate/share. A known zero quantity is different from a missing quantity. Do not calculate unsupported percentage changes from zero bases.

Reconcile the modeled component to its actual statement line in each period. Any difference caused by postings, accruals, concessions, credits, proration, unknown inputs or other effects remains a separately explained adjustment or explicit unexplained residual. Example: actual line change minus the supported model change is the line residual. If a line already nets concessions/bad debt, do not deduct them again. Vacancy, concessions, loss to lease, turn costs and collections timing retain their existing distinct definitions. No unit-level model replaces a supported statement subtotal merely because it looks more detailed.

The optional driver breakdown explains an existing line contribution; it is not an additional contribution to add on top of that same line in the NOI bridge. Sum actual nonoverlapping income changes less expense changes once. Reconcile that total, classification/basis adjustments and an explicit residual to the reported NOI change. Preserve reported versus adjusted NOI and original versus revised budget/forecast as separate comparisons. Do not annualize observed results or claim verified savings without the separate period, timing and outcome evidence.

**Inputs and stop/ask contract:** bind property/entity and matched population, base/comparison periods, source versions, account-to-component mapping, signs, quantity unit and exposure, rate definition, actual totals, cohort membership/entry/exit, known adjustments and responsible reviewer. Each driver needs a source or an explicit analytical assumption. Missing/conflicting inputs stop only the affected decomposition; show the supported line change and the precise missing information, next responsible person and remaining uncertainty. Material corrections invalidate affected driver views and downstream totals; retain prior versions and recompute the affected scope. The concise owner view may show only the useful explanation and recommendation, with methods and sources on demand.

**Validation boundary:** the accompanying `noi-attribution-method-2026-10-16.json` records synthetic arithmetic checks and designed missing/contradictory/revised-input cases. Real-source binding and implementation tests remain open under SPEC-NOI-INPUT-01 and this gap; this is not a deployed analytics engine or a claim of independently verified causal savings.

<a id="f-e02"></a>
### F-E02 — Operating Expense Ratio (OER)

**Source:** original calculation lines 1231–1263; retained Playbook PB1-050 and Practitioner PB5-022. **14 October technical reconciliation:** explicit candidate calculation method for the existing expense/income comparison; not a new owner approval, account policy or implemented engine. K271 preserves source-native categories and deferred full normalization; K369 preserves insightful major-category contributions; SC02 governs basis and provenance. Original algorithms and their reserve conventions remain preserved at the source locator.

```text
OER_Excluding_Replacement_Reserve = Operating_Expense_Excluding_Replacement_Reserve / Matched_Operating_Income * 100
OER_Including_Replacement_Reserve = (Operating_Expense_Excluding_Replacement_Reserve + Matched_Replacement_Reserve_Expense) / Matched_Operating_Income * 100
Portfolio_OER = Sum(Comparable_Expense) / Sum(Comparable_Operating_Income) * 100
```

Use a single documented property/population, period, accounting basis and reserve treatment. Derive matched operating income from reconciled statement income and its approved account scope, with rental income using F-R06 where relevant; do not rebuild it from GPR with omitted gain/loss to lease or double deductions. Identify included operating/other-income categories and mixed-use allocations explicitly. Financing proceeds, capital contributions and sale proceeds are not operating income. Confirm actual accounting classifications rather than silently normalizing unlike accounts.

The reserve-including view is an optional explicitly defined comparison when relevant, not a mandatory second KPI on every report. Use only the reserve amount applicable to the same reporting period and chosen convention; do not add an annual reserve to one month's expense or add a reserve already in the numerator. A reserve transfer is not automatically an operating expense. An actual lender test follows its own definitions in DI02; the historical blanket assumption that all lender contexts use one reserve convention is not adopted. Primary reserve treatment/account scope still needs the applicable property/report configuration, not a guessed default.

Missing inputs, an unresolved material scope mismatch or a nonpositive income denominator prevent a reliable ratio; report the reason and available dollars. Real expense credits retain their supported sign. Recompute portfolio ratios from sums of comparable inputs, never an unweighted average of property percentages. Show major category dollars, change drivers and useful per-unit detail alongside the ratio. A rising ratio alone does not prove PM failure; lower income, timing, classification or deferred work can change the interpretation. No historical class range or automatic percentage alert becomes a current target.

**Required input contract before implementation:** source lines/account scope, accounting period/basis, included properties, reserve amount/treatment and whether already included, income reconciliation, mixed-use treatment and comparison-period compatibility. Preserve originals, omissions and qualifications. The existing F-E01/NOI definition work remains separately unfinished; this expression does not certify its inputs.

**Verification:** bounded synthetic arithmetic and refusal examples are in the source-follow-through record (original reference outside this batch: `../_control/financial-kpi-source-followthrough-2026-10-14.json`). These do not establish production code, source extraction or operational correctness.


<a id="f-e03"></a>
### F-E03 — Controllable vs. Non-Controllable Expense Variance

**Source:** calculation lines 1264–1283. **Findings:** KR20

**Retained source math — candidate specification, not validated code.**

```text
Controllable_Variance_pct = (Actual_Controllable_Opex − Budget_Controllable_Opex) ÷ |Budget_Controllable_Opex| × 100
Non_Controllable_Variance_pct = (Actual_Non_Controllable − Budget_Non_Controllable) ÷ |Budget_Non_Controllable| × 100
```

**Review dependencies:** KR20. Do not bypass these by treating the retained code block as final.

**14 October interpretation guard:** These retained percentage expressions are candidate comparisons, not permission to label whole categories outside management influence. Distinguish external rate/market effects from controllable quantities, contract terms, procurement, tax-review options and owner decisions. Support that explanation with evidence; do not presume PM blame or innocence from a category label. Use matched periods/scope, dollars first, positive supported budget denominators for meaningful percentages; missing, zero or negative baselines require an explicit limitation. This denominator treatment is a draft technical convention pending configuration. An expense increase is positive expense variance but a negative contribution to the NOI bridge; label direction. No new target or blanket source grouping is adopted.


<a id="f-e04"></a>
### F-E04 — Expense Per Unit (EPU) by Category

**Source:** calculation lines 1284–1305. **Findings:** Shared input, period, threshold and verification rules apply.

**Retained source math — candidate specification, not validated code.**

```text
EPU_by_category = Total_Expense_in_Category ÷ Total_Units
EPU_Annualized = EPU_by_category × (12 ÷ Months_in_Period)
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| Expense by category | `gl_normalized_actuals` | Grouped by `account_subcategory` |
| `Total_Units` | `properties` | `total_unit_count` |

**14 October period/population clarification:** Keep selected-month expense per total applicable unit distinct from annualized YTD expense per total applicable unit. For a constant, reconciled unit population and complete months, the retained annualization is YTD expense / units × 12 / complete YTD months. Label it annualized YTD, not an annual forecast. Compare matching category, accounting basis, population and periods; annualizing a seasonal or unusual expense does not make it a comparable peer cost. An unknown month is not zero or a complete month.

For changed unit inventory or included properties, use the original-versus-final comparison adopted below under EPU-BASELINE-FINAL-R01; the earlier open population-treatment choice is now resolved at that scope. Reject nonpositive/missing units or period length. Keep category totals, underlying useful lines, selected month, YTD dollars and coverage visible; missing category mapping remains explicit under K271. Preserve all major categories, including separate repairs/maintenance and insurance where available, without adopting old payroll, landscaping or annual-cost bands. Geography, condition, scale and service level matter before treating a benchmark as comparable (K606). Use existing FI-06 and PF-01–05; no new recurring report or card.


**16 October owner ruling — EPU-BASELINE-FINAL-R01.** The main comparison is the original unit population against the new actual full-unit population, with annualized expense per unit for each. Use the actual final count for current reporting going forward; do not substitute a blended original/new denominator as the primary view. An optional month-by-month ramp-up view can show the units added and corresponding expenses as the property or portfolio builds up. The earlier proposed time-weighted aggregate is retained only as an unadopted proposal in the review record.

For each selected original/current comparison period, show the supported expense total, covered months, corresponding unit count and expense per unit. For a complete single month, annualized expense per unit = that month's matched expense / that month's applicable units ×12. For a supported multi-month period with a constant corresponding population, use expense / units ×12 / complete months. Keep actual monthly/YTD totals and period labels; annualized recent spending is not proof of stabilized costs or a full-year forecast. Where timing/seasonality makes a single month unrepresentative, disclose that and use a supported comparable period or separately labeled estimate rather than silently smoothing the inputs.

The current/final view uses expenses corresponding to the new full population. Do not spread old partial-population expenses over the new final denominator and call that an observed cost reduction. If only mixed ramp-up YTD expenses are available and they cannot be separated reliably, retain those actual totals and state that the before/final comparison needs matched period evidence. A prospective full-population scenario may be useful but is labeled as an estimate with its assumed expenses; a planned, unbuilt unit count is not current actual inventory. Vacancy does not remove a unit from total inventory. Material mixed-use allocations, acquisitions/exits or permanent inventory changes need supported scope and dates.

Show total expense movement alongside per-unit movement so scale and unit-cost changes are both visible. Use the existing major-category/line-item view; AI assembles/calculates and drafts supported explanations under AI-WORK-R01. The AM reviews material comparability issues and conclusions. No automatic claim of improved efficiency, new card or extra monthly checklist.

<a id="f-e05"></a>
### F-E05 — Work Order Close Time

**Source:** calculation lines 1306–1330. **Findings:** KR19

**Retained source math — candidate specification, not validated code.**

```text
WO_Close_Time = Resolution_Date − Submission_Date (calendar days)
Avg_Close_Time = Sum_of_close_times ÷ Count_of_closed_WOs_in_period
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Submission_Date` | `work_orders` | `created_at` |
| `Resolution_Date` | `work_orders` | `resolved_at` |
| Priority | `work_orders` | `priority` |

**Review dependencies:** KR19. Do not bypass these by treating the retained code block as final.

**16 October current technical contract under MEX-03–05 and KR19.** Keep PM work-order detail with PM; use this optional metric only when useful to the included material-exception/trend review and adequate records are supplied. Pin the reporting cutoff and property/priority/work-type population. For each distinct supported work order resolved during the selected reporting period, elapsed resolution time is the actual supported resolution timestamp minus original submission timestamp, in calendar elapsed days. Preserve time zone; date-only inputs give date precision, not invented hours. Show count and useful distribution/long-tail detail alongside any mean. Unknown, cancelled, duplicate, administratively closed and reopened items must be distinguishable; a status label alone does not prove restoration. For a reopened issue, retain original age and separate repair episodes instead of silently resetting the problem's age. Show unresolved count/age separately under F-E13: a fast average among resolved jobs must not imply the backlog is healthy. Missing/negative/contradictory dates are exclusions with reasons, not zero days. Response time and resolution time remain separate. No universal SLA, grace period, audit of all PM work orders or causal vendor blame is introduced.

<a id="f-e06"></a>
### F-E06 — Turn Cost Efficiency

**Owner-approved starting approach — 1 December 2026.** Show the cost of the homes actually made ready during the reporting month alongside the turn-related costs recorded in the accounts for that month. For the primary cost-per-turn view, use costs attributable to the same identified completed-home cohort, including separately identified supported estimates where costs are not yet final, divided by that cohort's completed-turn count. Label the result provisional when supported estimates or unresolved cost gaps affect it; show the cost dollars and completed count. Do not divide ledger spending across several different turn cohorts blindly by this month's completions.

**Approved illustration:** four completed turns with $4,000 of recorded costs attributable to those turns plus $800 of supported estimates show a provisional $4,800 total and $1,200 per completed turn. Keep the separately reported $6,000 of monthly ledger spending visible and explain its different turn population and timing; it is not a second amount to add to the cohort cost.

Keep missing staff costs, late bills, unfinished work and major upgrades visible. Preserve the distinction between routine make-ready, damage and elective renovation, and between physical cost per completed turn and full retention-versus-reletting economics. This approval sets the starting approach and its limits; it does not settle every cost allocation, completion rule, benchmark or implementation detail. Missing evidence is not zero cost. If there are no supported completed turns, retain the dollar and work-status information without inventing a cost-per-completed-turn ratio. The technical draft and historical comparison below retain their existing standing.

**Source:** calculation lines 1331–1352. **Findings:** KR18

**Retained source math — candidate specification, not validated code.**

```text
Avg_Turn_Cost = Total_Turn_Cost_in_Period ÷ Count_of_turns_in_period
Turn_Cost_Variance_pct = (Avg_Turn_Cost − Asset_Benchmark_Turn_Cost) ÷ Asset_Benchmark_Turn_Cost × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| Turn costs | `work_orders` | Sum of `actual_cost` where `work_order_type = 'UNIT_TURN'` in period |
| `Asset_Benchmark_Turn_Cost` | `asset_benchmarks` | `benchmark_turn_cost` (operator-configured per asset class/vintage) |

**Review dependencies:** KR18. Do not bypass these by treating the retained code block as final.

**Build-handoff detail — 14 October (technical draft):** For physical cost per completed turn, link costs to the same identified turn cohort and expose missing or later invoices. A monthly ledger expense total may cover other cohorts and must not be divided blindly by this month's completions. Show that reconciliation when material. Distinguish routine make-ready, damage and elective renovation, and distinguish physical cost per turn from full retention-versus-reletting economics. No bespoke investigation for every standard turn. Shared derivation, source treatment and representative cases (original reference outside this batch: `../_control/leasing-economics-followthrough-2026-10-14.json`).

<a id="f-e07"></a>
### F-E07 — Bad Debt Expense

**16 October technical clarification under COL-02/04 and KR13.** Report bad-debt expense, actual authorized write-offs, later recoveries and open receivables separately with their own source accounts, dates and accounting basis. A bad-debt expense subtotal is not automatically the list of written-off accounts. Retain each write-off and authorization at the restricted property record, link later gross recovery, fees and net receipts, and prevent duplicate income. Any loss-to-rent ratio must name its chosen numerator and same-period supported rent denominator. Reuse the source-reconciled F-R10 market-potential definition when that is the agreed denominator; the historical occupied-contract-plus-vacant-market construction below does not redefine it. A write-off/opening-delinquency comparison is a separate cohort measure, not the same ratio. Until the actual category mapping and denominator are established, show supported dollars and the missing definition rather than silently selecting one. No new ratio target or accounting policy is adopted.

**Earlier source comparison retained below; current clarification above governs incompatible definitions. Actual-source implementation/tests remain open.**

**Source:** calculation lines 1353–1373. **Findings:** KR01, KR13

**Retained source math — candidate specification, not validated code.**

```text
Bad_Debt_Rate = Bad_Debt_Written_Off ÷ GPR_RentRoll × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Bad_Debt_Written_Off` | `gl_normalized_actuals` | Sum of `account_subcategory = 'BAD_DEBT'` for the period |
| `GPR_RentRoll` | Computed per FUP-05 | `Sum_of(lease_rate for occupied) + Sum_of(market_rent for vacant)` from `rent_roll` joined `market_rents` |

**Review dependencies:** KR01, KR13. Do not bypass these by treating the retained code block as final.

<a id="f-e08"></a>
### F-E08 — Delinquency Rate

**16 October technical clarification under C1–C5, COL-02 and the current income definitions.** Start with dated positive unpaid rental exposure and explicit account-status coverage. Keep other charges, former/applicant/future accounts and credits visible as separately labeled groups; an all-charge AR total is not a rent-only numerator. For a supported delinquency-to-monthly-market-potential comparison, name the business as-of, reference financial month, residential population and F-R10 denominator. This is a stock-to-monthly-rent exposure ratio, not a collection rate or percent of residents who failed to pay. An older debt stock may exceed one month's rent. Do not net unrelated-account credits against positive exposure, substitute zero for missing records, or infer full population from a manually maintained DQ list. Preserve property-specific review triggers under K412; no historical threshold is promoted.

**Earlier source comparison retained below; current clarification above governs incompatible definitions. Actual-source implementation/tests remain open.**

**Source:** calculation lines 1374–1392. **Findings:** KR01

**Retained source math — candidate specification, not validated code.**

```text
Delinquency_Rate = Total_Outstanding_Rent_Balance ÷ Gross_Potential_Rent × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Total_Outstanding_Rent_Balance` | `delinquency_aging` | Sum of `balance_outstanding` for all active delinquent accounts |
| `Gross_Potential_Rent` | `gl_normalized_actuals` | Current month GPR |

**Review dependencies:** KR01. Do not bypass these by treating the retained code block as final.

<a id="f-e09"></a>
### F-E09 — Delinquency Aging Curve

**16 October technical clarification under COL-01/02 and source-population controls.** Preserve the source aging-bucket definitions, as-of date and signed amounts. Determine whether buckets are mutually exclusive (for example0–30,31–60,61–90,over90) or cumulative (30+,60+,90+) before adding them. Never add overlapping cumulative buckets. Source bucket placement is not an exact invoice overdue date, and the first missed-payment date does not age every later charge. Keep positive exposure and credits/prepayments separately visible; an older gross-aging subtotal can overlap and exceed a net balance before allocation. Label bucket share of eligible debt and bucket-to-rent exposure as distinct optional views with their own supported positive denominator. Match actual source account rows across reports only with documented account/lease identity at the restricted property location; unit number or sheet row alone is not that identity.

**Earlier source comparison retained below; current clarification above governs incompatible definitions. Actual-source implementation/tests remain open.**

**Source:** calculation lines 1393–1423. **Findings:** KR01, KR21

**Retained source math — candidate specification, not validated code.**

```text
For each aging bucket (current, 30+, 60+, 90+):
  Balance_in_bucket = Sum_of_outstanding_balances where days_outstanding is in that range
  Bucket_pct = Balance_in_bucket ÷ GPR × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `days_outstanding` | `delinquency_aging` | `days_since_first_missed_payment` |
| `balance_outstanding` | `delinquency_aging` | `total_balance_owed` |

**Review dependencies:** KR01, KR21. Do not bypass these by treating the retained code block as final.

<a id="f-e09b"></a>
### F-E09b — Delinquency 60+ Rate-of-Change

**16 October technical clarification under COL-02/04/06 and SC05.** Compare the same defined aging bucket, account scope and supported observation dates. Show both balances and dollar change. For a positive prior balance, percentage change=(current-prior)/prior*100. Zero prior with a positive current balance is newly present exposure, with no percentage; zero-to-zero is no exposure; incompatible or missing populations do not establish a trend. Identify balances aging into or out of the defined bucket separately from receipts/applied payments, new charges, credits, authorized write-offs, transfers and other signed adjustments in the movement bridge where supported. Passage of time can increase an older bucket while total AR is unchanged; it is not a new charge, cash event or accounting correction. A decrease is not proof of cash recovery; a booked write-off legitimately changes receivables and is shown as a bridge component rather than silently removed from accounting history. Source revisions are corrections, not another month of performance. Preserve unallocated residuals and recheck revised-source outputs.

**Earlier source comparison retained below; current clarification above governs incompatible definitions. Actual-source implementation/tests remain open.**

**Source:** calculation lines 1424–1448. **Findings:** Shared input, period, threshold and verification rules apply.

**Retained source math — candidate specification, not validated code.**

```text
RoC_60plus_MoM = (Balance_60plus_current_month − Balance_60plus_prior_month) ÷ Balance_60plus_prior_month × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Balance_60plus_current_month` | `delinquency_aging` | 60+ bucket balance, current month (prepay credits and booked write-offs excluded) |
| `Balance_60plus_prior_month` | `delinquency_aging` | 60+ bucket balance, prior month (same exclusions) |

<a id="f-e10"></a>
### F-E10 — Rent Collection Rate

**16 October technical clarification under COL-02, C1–C5 and KR02.** For collection of a defined charge cohort, numerator is supported rent receipts applied to those same eligible charges through the stated cutoff; denominator is the supported eligible rent charges, not an assumed GPR-minus-vacancy proxy. Separate current-period rent, prior-period arrears recovery, prepayments, non-rent receipts and unapplied money. A cash-received-during-month divided by monthly-charges view may be informative but is a different timing ratio; label it and explain arrears/prepayment effects rather than call it the share of that cohort collected. No double counting applied prepayments or treating credits/write-offs/promises as collected cash. Show numerator, denominator, coverage and date; zero eligible charges gives no percentage. Reconcile relevant ledger applications and authorized payment/clearing evidence; recorded/applied receipt and cleared bank cash are distinct when unsettled or reversed. Use F-E14 for opening-debt cure rather than a competing formula. Routine PM collections remain unchanged.

**Earlier source comparison retained below; current clarification above governs incompatible definitions. Actual-source implementation/tests remain open.**

**Source:** calculation lines 1449–1467. **Findings:** KR02

**Retained source math — candidate specification, not validated code.**

```text
Rent_Collection_Rate = Total_Rent_Collected_in_Period ÷ Total_Rent_Charged_in_Period × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Total_Rent_Collected` | `gl_normalized_actuals` | Sum of `subcategory = 'BASE_RENT_COLLECTED'` |
| `Total_Rent_Charged` | `gl_normalized_actuals` | Sum of `subcategory = 'GROSS_POTENTIAL_RENT'` − `subcategory = 'VACANCY_LOSS'` |

**Review dependencies:** KR02. Do not bypass these by treating the retained code block as final.

<a id="f-e11"></a>
### F-E11 — Marketing Cost per Lease

**16 October technical clarification under MKT-01–06.** Preserve the financial-period spend total and separately attribute supported cost to the relevant campaign/service period and sufficiently observed prospect cohort. Cost per signed lease=matched cost/matched qualifying signed leases; cost per actual move-in uses actual move-ins from the same cohort and observation cutoff. Show both counts and lag/observation age; retained spending with no outcomes has no finite cost-per-outcome result, not zero cost. A same-calendar-month spend/lease ratio is descriptive and cannot by itself rank channels when leads convert later. First-touch, assisted, multiple and unknown attribution stay explicit; do not fully credit the same cost/outcome to several channels and add the results. Include supported cancellations, concessions and later payment quality at comparable ages through existing cards, without demographic inference. PM runs campaigns; EnVero supplies analysis and recommendations, with strategy/spending decisions governed by the actual mandate. No new attribution policy or minimum sample threshold is silently chosen.

**Earlier source comparison retained below; current clarification above governs incompatible definitions. Actual-source implementation/tests remain open.**

**Source:** calculation lines 1468–1488. **Findings:** KR21

**Retained source math — candidate specification, not validated code.**

```text
Marketing_Cost_per_Lease = Total_Marketing_Spend_in_Period ÷ Leases_Signed_in_Period
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Total_Marketing_Spend` | `gl_normalized_actuals` | Sum of `account_subcategory = 'MARKETING'` |
| `Leases_Signed` | `lease_events` | Count where `event_type = 'new_lease'` in period |

**Review dependencies:** KR21. Do not bypass these by treating the retained code block as final.

<a id="f-e12"></a>
### F-E12 — Insurance Cost per Unit

**16 October technical contract under DI09, F-E04 and EPU-BASELINE-FINAL-R01.** Separate (a) annual policy premium/cost comparison, (b) recognized expense for the financial reporting period and (c) cash paid or financed installments. A full annual premium posted/paid in one month is not a monthly premium to multiply by12. Show policy term, included properties/coverages, allocation, adjustments, relevant taxes/fees and whether financing interest is separate. Compare like scope, deductibles, limits, exclusions and retained risk with qualified input; cheaper price alone is not better coverage. Use the corresponding supported unit population. Original-versus-final unit-cost presentation follows F-E04; actual final count applies going forward with matched expenses. Policy renewal changes and midterm additions/removals need their actual effective periods and supported allocation; do not count the same premium again through installments. Unsupported period treatment prevents an unqualified annualized comparison. This is cost analysis, not an adequacy determination, vendor standard or new insurance practice.


**Source:** calculation lines 1489–1508. **Findings:** Shared input, period, threshold and verification rules apply.

**Retained source math — candidate specification, not validated code.**

```text
Insurance_CPUnit = Total_Insurance_Premiums ÷ Total_Units
Insurance_CPUnit_Annualized = Insurance_CPUnit × (12 ÷ Months_in_Period)
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Total_Insurance_Premiums` | `gl_normalized_actuals` | Sum of `account_subcategory = 'INSURANCE'` |
| `Total_Units` | `properties` | `total_unit_count` |

<a id="f-e13"></a>
### F-E13 — Maintenance Request Backlog Age

**Source:** calculation lines 1509–1527. **Findings:** KR19

**Retained source math — candidate specification, not validated code.**

```text
Avg_Backlog_Age = Sum_of(today − created_at) for all open work orders ÷ Count_of_open_work_orders
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| Open work orders | `work_orders` | All rows where `status NOT IN ('resolved','closed','cancelled')` |
| `created_at` | `work_orders` | `created_at` |

**Review dependencies:** KR19. Do not bypass these by treating the retained code block as final.

**16 October current technical contract under MEX-03–05.** Use a pinned as-of timestamp, not the computer's current date when reproducing an older review. From the supported status/event history, identify the distinct unresolved work orders at that cutoff. Age = cutoff minus original supported submission; keep cancellation, recurrence/reopening, duplicate and unknown states visible. A later resolved date does not remove an item from an earlier backlog snapshot. Report open count, age distribution/oldest material items and any mean for the same known-date population, separately showing unknown-date count and record coverage. With a confirmed empty backlog, report zero open items and no applicable average age; missing records do not establish an empty backlog. Negative ages prompt date/link correction. Do not infer safety compliance or permission to wait from age or an average. Reuse the same material issue/case rather than creating an overdue card for every source row.

<a id="f-e14"></a>
### F-E14 — Collections Cure Rate

**15 October technical contract under KR13 and COL-01/02/04/06.** Freeze the opening delinquency cohort, eligible balance, accounting date and observation cutoff. Keep dollars and accounts as separate views. Trace cash actually received and applied to that opening debt; exclude new charges, credit-only clearing, authorized write-offs, unsupported adjustments and promised assistance from paid-cure dollars. Reconcile opening debt into cash recovered, credits/corrections, write-offs and remaining opening debt; late reversals change the version and reopen affected conclusions. Do not label a cleared ledger balance as collected money without payment evidence.

Show (a) paid recovery of opening debt = supported cash applied to opening debt / opening eligible delinquent dollars, and (b) fully paid-cured account count / opening eligible delinquent account count. If retaining the source's dollar-weighted fully-cured view, its numerator is opening balances of accounts whose opening debt was fully paid by cutoff; label it distinctly from partial dollar recovery and show current account status separately. A performing payment plan is another status, not a completed cure. Zero opening debt means not applicable. Missing matching records means qualified or unavailable, not zero recovery. Use the agreed PM/property observation window; do not introduce the source30-day demand window or silently replace missing demand dates with a different measure. A high cure rate does not by itself prove healthy collections or excuse rising debt. This specifies an existing analytical capability; routine PM collection work and proportionate AM oversight remain unchanged.

**Earlier source comparison retained below; current technical contract above supersedes incompatible source defaults. Implementation and actual-source tests remain open.**

**Source:** calculation lines 1528–1553. **Findings:** KR13

**Revision required — original algorithm removed from current execution guidance.**

- KR13: Keep loss-to-rent, write-offs-to-opening-delinquency, paid cures and performing payment-plan outcomes distinct. Preserve opening cohort and matching dates; reconcile actual accounting treatment.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| Opening delinquent balances | `delinquency_aging` | Balances flagged delinquent at period start |
| Cure events | `delinquency_aging` / `collections_status` | `resolved_date`, `demand_notice_date`, `balance_cleared` |

**Review dependencies:** KR13. Do not bypass these by treating the retained code block as final.

<a id="f-e15"></a>
### F-E15 — Eviction Rate and Eviction Timeline

**16 October technical contract under COL-01–06 and KR19.** Retain factual, PM/counsel-confirmed case stages. The legacy active-filing ratio is a snapshot share, not a period eviction incidence rate: distinct currently occupied units with supported active filings divided by supported occupied units at the same as-of date. Show both counts and the label; filings for other/unknown occupancy states remain separately visible rather than disappearing. Multiple filings/records do not multiply one unit in the snapshot. Missing case/occupancy evidence prevents an unqualified share; zero occupied denominator gives no ratio. A filing does not establish possession recovery, a loss amount or legal entitlement to proceed.

For completed-case elapsed time, use explicitly defined supported notice/start and actual possession-recovery dates for the same distinct completed cases; preserve the precision available. Show case count and useful range alongside any average, with unresolved cases and their ages separately visible. Date differences are descriptive, not prescribed legal deadlines, guaranteed timing or permission to wait. Cancellations, settlements and possession without adjudicated eviction have distinguishable outcomes. No legal strategy, blanket60-day classification, automatic notice/filing or new resident-level business-folder dataset is adopted. PM handles routine case administration; AI summarizes material patterns and gaps for AM review.


**Source:** calculation lines 1554–1585. **Findings:** KR19

**Retained source math — candidate specification, not validated code.**

```text
# (1) Eviction Rate
Eviction_Rate = Count_of_occupied_units_with_active_eviction_filing ÷ Occupied_Units × 100

# (2) Eviction Timeline
Avg_Eviction_Timeline_Days =
  Sum_of(Possession_Recovery_Date − First_Notice_Date for completed evictions in period)
  ÷ Count_of_completed_evictions
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| Active eviction filings | `collections_status` | `eviction_filing_active`, `first_notice_date` |
| Possession recovery | `collections_status` | `possession_recovery_date` |
| Delinquency cross-check | `delinquency_aging` | `days_outstanding > 60` for pre-filing aging companion |
| `Occupied_Units` | `rent_roll` | Count where `status = 'occupied'` |

**Review dependencies:** KR19. Do not bypass these by treating the retained code block as final.

<a id="f-e16"></a>
### F-E16 — Write-Off Rate

**Approved WRITEOFF-OPENING-R01, 16 October.** Actual write-off dollars remain the main view. Retain each covered write-off's amount, date, reason, authorization and actual accounting entry under COL-04. Show total period write-offs and, when useful and records support exact matching, the portion attributable to the same dated opening overdue-balance cohort. Keep later-charge write-offs separately visible. A provision, payment, credit correction or pending request is not an actual write-off.

```text
Optional_Opening_Cohort_Writeoff_pct =
    Supported_Writeoffs_Attributable_to_Opening_Overdue_Charges
    / Supported_Opening_Overdue_Balance * 100
```

Freeze the opening date, charge/account population and observation cutoff; match the numerator to those same opening charges. Show opening balance dollars, matched write-off dollars, total period write-off dollars, excluded/later-charge amounts and partial/missing coverage. A positive supported opening balance is required. Zero means not applicable; missing or unmatchable history means unavailable/explicitly partial, never zero. Do not use all period write-offs over an unrelated opening balance or average account percentages. Reversals/corrections retain their history and accounting classification; do not count one event twice or allow a numerator above its eligible starting charges without investigating the mismatch. Later recovery is separately shown as gross recovery, fees and net receipt, not silently subtracted from the historical write-off ratio. Keep F-E07 bad debt versus rental potential distinct.

**Example:** $50,000 opening overdue balance; $10,000 of those charges written off =20%. Another $3,000 written off from later charges makes total period write-offs $13,000, but does not change the matched-cohort rate to26%. A later $2,000 recovery is separately visible. This is an optional analytical view, not permission to approve/post a write-off, contact a resident or create another resident tracker. Source matching, actual transaction evidence and application tests remain open.


**Source:** calculation lines 1586–1600. **Findings:** KR13

**Earlier proposed expression, now adopted only at the bounded optional-cohort scope above; implementation tests remain.**

```text
Write_Offs_to_Opening_Delinquency_pct = Eligible_Write_Offs_from_Opening_Cohort / Opening_Delinquency_Balance * 100
# Reconcile cohort and time window. Keep F-E07 bad-debt/GPR as a distinct measure.
# Definition choice resolved by WRITEOFF-OPENING-R01; original source F-E16 used GPR.
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**Review dependencies:** KR13. Do not bypass these by treating the retained code block as final.

<a id="f-e17"></a>
### F-E17 — PM Management Fee Rate

**15 October technical contract under KR20.** Reconcile actual PM fees charged to the applicable executed fee agreement and amendments for the same period/property. Calculate expected fees from the actual eligible revenue basis, exclusions, rate tiers, minimums, flat charges, effective dates and supported additional fees, without assuming EGI is the contractual base. Show actual fee dollars, expected fee dollars and signed dollar difference; separate booked fees, cash payment and accrual timing. Explain the applicable agreement and unresolved inputs.

An analytical fees/EGI ratio may be shown with positive compatible EGI and labeled as such. It is not proof of contractual overbilling. Compare actual and contractual percentage rates only when their bases and included services match; percentage-point and basis-point differences must be labeled. With a flat/minimum/tiered fee, expected dollars are the primary contract check. Zero/negative bases, mixed periods and missing contract terms prevent an unqualified percentage or compliance conclusion. Do not confuse PM fees with EnVero package pricing, imputed underwriting fees or specialist/additional-service charges. Reuse existing expense investigation and PM payment controls; no new invoice-approval authority.

**Earlier source comparison retained below; current technical contract above supersedes incompatible source defaults. Implementation and actual-source tests remain open.**

**Source:** calculation lines 1601–1616. **Findings:** KR20

**Revision required — original algorithm removed from current execution guidance.**

- KR20: Preserve PM primary payment controls and practical EnVero secondary review under K210/K247. Verify scope, quantity, rate and change evidence against the actual fee contract. Track material obligations and notice events independently of the old $10,000 filter. Investigate every major category and distinguish responsibility without excluding market-driven costs.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**Review dependencies:** KR20. Do not bypass these by treating the retained code block as final.

<a id="f-c01"></a>
### F-C01 — CapEx Reserve Coverage

**Source:** calculation lines 1623–1643. **Findings:** KR18

**Historical source math — superseded by the scoped technical method below; retained for comparison, not execution.**

```text
CapEx_Reserve_Coverage = Actual_Reserve_Balance ÷ Target_Reserve_Balance
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Actual_Reserve_Balance` | `reserve_accounts` | `current_balance` |
| `Target_Reserve_Balance` | `structured_records` or `asset_benchmarks` | `reserve_requirement` |

**Review dependencies:** KR18. Do not bypass these by treating the retained code block as final.

**15 October technical reconciliation — draft method under existing CAP-01–07, CASH-04–06 and DI04-01–05 requirements; no new reserve target or client policy.**

Keep actual dated reserve balances, contractual minimums, permitted uses, commitments and expected movements distinct. Identify the property/entity/account, source date, restrictions and actual applicable target before calculating coverage. A planning target, lender minimum and forecast capital need are different denominators; label each and do not substitute one for another.

For a supported positive target on the same date and basis, coverage ratio = supported eligible reserve balance / applicable target. Show both dollars and ratio, plus any shortfall. With a zero, missing or incompatible target, show supported dollars and the limitation rather than an invented ratio. A positive ratio does not establish funds are unrestricted or distributable. Do not adopt the historical balance / annual requirement × remaining years expression or a universal1.0x target.

For forward adequacy, use F-C02's dated schedule and the existing five-year capital plan. Link outstanding commitments once to scheduled payments; do not deduct them from starting cash and again as future payments. Reconcile actual bank, ledger and lender records; pending reimbursement is not received cash. Missing restrictions or project costs remain explicit. Actual client mappings and execution tests remain SPEC-CAPITAL-INPUT-01.

<a id="f-c02"></a>
### F-C02 — Reserve Runway

**Source:** calculation lines 1644–1669. **Findings:** KR06, KR18

**Historical source math — superseded by the scoped technical method below; retained for comparison, not execution.**

```text
Avg_Monthly_CapEx = Total_CapEx_last_12_months ÷ 12
Reserve_Above_Minimum = Actual_Reserve_Balance − Minimum_Required_Reserve_Balance
Reserve_Runway_Months = Reserve_Above_Minimum ÷ Avg_Monthly_CapEx
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Actual_Reserve_Balance` | `reserve_accounts` | `current_balance` |
| `Minimum_Required_Reserve_Balance` | `structured_records` or `asset_benchmarks` | `min_reserve_balance` |
| `Total_CapEx_last_12_months` | `gl_normalized_actuals` | Sum of `account_category = 'CAPEX'` for trailing 12 months |

**Review dependencies:** KR06, KR18. Do not bypass these by treating the retained code block as final.

**15 October technical reconciliation — forward reserve funding schedule, distinct from a historical run-rate.**

Use the existing CASH/CAP/DI04 records, not another reserve register. For each dated checkpoint: projected balance = reconciled opening balance + supported receipts/contributions available by that date − scheduled eligible payments through that date. Show committed, approved-but-unreceived and uncommitted/uncertain sources separately. Carry actual account restrictions and minimums by date; one account's apparent surplus does not automatically fund another. Do not count restricted resident money as owner funding.

Forecast headroom at a checkpoint = projected eligible balance − actual applicable minimum/buffer on the same basis. A negative amount identifies a modeled funding shortfall, not permission to draw or spend. Show the first supported shortfall date, amount and feasible next action. If minimum or timing is unknown, show the supported balance and conditional scenarios without asserting adequate reserves. The plan's specific major expenditures take priority over smoothing history into an average.

An optional descriptive historical run-rate may use complete, comparable trailing12-month capital spending /12. A reserve-above-minimum / positive historical monthly-spend quotient must be labeled historical months at that rate, not a forecast of safety or a substitute for known projects. Zero spending does not prove infinite runway; partial history does not become12 months. Negative headroom is a present shortfall, not negative months of protection. Historical commitments and forecast scheduled payments must not be deducted twice. Actual source mapping, dated scenarios and revised-record tests remain open.

<a id="f-c03"></a>
### F-C03 — CapEx Burn Rate by Project

**Source:** calculation lines 1670–1692. **Findings:** KR18

**Original algorithm removed; current scoped technical method below. Source binding and execution remain open.**

- KR18: Use actual verified progress, approved schedule and separate commitments/cash; keep analytical run-rate distinct from forward cash schedule. Trace reserve availability and contract funding. Define condition rubric and project-type return methods. Apply actual accounting capitalization policy, with comparable total turn/project costs visible.

The full source algorithm and its unique requirements remain preserved at the source locator. The technical method below now supplies the scoped calculation direction; actual source binding and implementation remain open.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Actual_Spend_to_Date` | `capex_projects` | `actual_spend` |
| `Approved_Budget` | `capex_projects` | `approved_budget` |
| `Days_Elapsed` | Computed | `today − project_start_date` |
| `Total_Project_Days` | `capex_projects` | `projected_end_date − project_start_date` |

**Review dependencies:** KR18. Do not bypass these by treating the retained code block as final.

**15 October technical reconciliation — apply PRJ-03/04/06/08, not an elapsed-time completion assumption.**

At one stated cutoff, estimated total cost = paid to date + unpaid committed costs expected to be incurred + additional uncommitted forecast costs. Reconcile overlap between invoices, accruals, purchase orders, change orders and commitments. A contingency allowance is identified separately: if included in the forecast, do not add it again. Unpriced work and disputed amounts remain visible estimates or gaps. Original budget, approved changes and current forecast remain separate versions.

Remaining funding need follows unpaid forecast amounts and their dates, restrictions and actually available funding; approved funding and cash received are separate. Compare forecast total to the current approved budget in dollars, retaining the original baseline. Paid / approved budget can describe cash spend only when the denominator is positive; it does not establish physical completion. Qualified progress evidence, milestones, schedule and expected finish are separate inputs. Do not infer work earned from days elapsed or release payment from a burn-rate percentage. Actual client/project field binding and execution tests remain open.

<a id="f-c04"></a>
### F-C04 — CapEx Yield

**Source:** calculation lines 1693–1717. **Findings:** KR17, KR18

**Historical source math — superseded by the scoped technical method below; retained for comparison, not execution.**

```text
CapEx_Yield = NOI_Increase_Attributable_to_Project ÷ Total_Project_Cost × 100
NOI_Increase = Post_Completion_Stabilized_NOI − Pre_Project_Baseline_NOI
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Total_Project_Cost` | `capex_projects` | `actual_spend` (final) |
| `Baseline_NOI` | `capex_projects` | `baseline_noi` (snapshot at project start) |
| `Post_Stabilized_NOI` | `gl_normalized_actuals` | T-3M NOI at stabilization date (see above) |

**Review dependencies:** KR17, KR18. Do not bypass these by treating the retained code block as final.

**15 October technical reconciliation — distinguish observed NOI movement from supported incremental net benefit.**

Apply CINV-01–07 and the existing renovation/outcome methods. Preserve the approved investment case, total project cost, scope, timing, unit population, downtime, supported achieved/effective income, continuing expense and market context. Report observed comparable NOI change separately from the project's estimated contribution; post-project minus pre-project NOI alone does not establish attribution. Count each benefit once.

When a supported annual incremental NOI estimate and positive comparable total investment cost exist, an unlevered annual incremental NOI yield = supported annual incremental NOI / total investment cost ×100. Label forecast versus observed/supported estimate, the annual basis and what costs are included. This is not IRR, total equity return or a guaranteed value increase. Use actual periods; an annualized partial observation is a labeled scenario, not realized annual results. Financing/tax cash effects remain distinct.

A simple payback comparison, when useful, = total incremental investment cost / supported positive annual incremental net cash benefit, in years. With variable benefits use dated cash flows to identify supported cumulative recovery; a simple quotient omits time value and changing occupancy, costs and terminal value. Zero/negative benefit has no finite positive simple payback. Required safety/contract work is not rejected merely for lacking financial payback. Unknown costs, causal limitations and actual-source tests remain open.

<a id="f-c05"></a>
### F-C05 — Replacement Reserve Contribution

**Source:** calculation lines 1718–1752. **Findings:** KR05, KR18

**Retained source math — candidate specification, not validated code.**

```text
Annual_Replacement_Reserve = Total_Units × Replacement_Reserve_Rate_Per_Unit
Monthly_Replacement_Reserve = Annual_Replacement_Reserve ÷ 12
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Total_Units` | `properties` | `total_unit_count` |
| `Replacement_Reserve_Rate` | `asset_benchmarks` or `structured_records` | `replacement_reserve_per_unit` (lender-specified or operator-configured); fallback to vintage-based default from `properties.year_built` |

**Review dependencies:** KR05, KR18. Do not bypass these by treating the retained code block as final.

**16 October technical contract under CASH/DI04, KR05/KR18 and existing no-double-counting rules.** Separate the actual required deposit schedule, an owner-approved planning allowance and an accounting expense. The historical age/vintage fallback is not an approved replacement for a missing lender or owner requirement. Record the controlling instrument/version, funding year, effective dates, property/unit population, due dates, frequency, initial or catch-up deposits, escalations and supported amendments. For a genuinely flat annual per-unit requirement, annual amount = applicable units × annual per-unit amount; monthly amount = annual/12 only where that timing is actually required or explicitly selected for a labeled planning view. Use the actual schedule for lump-sum, anniversary, midyear, changing-unit or nonmonthly obligations; do not smooth away a due payment. Keep separate reserve purposes and accounts linked to one obligation record. A planning allowance does not itself establish a cash restriction, an operating expense or permission to distribute existing funds. Missing terms require a specific request; no vintage-based compliance pass.

<a id="f-c06"></a>
### F-C06 — Reserve Funding Rate

**Source:** calculation lines 1753–1780. **Findings:** KR05, KR18

**Retained source math — candidate specification, not validated code.**

```text
Required_Reserve_YTD = (Annual_Replacement_Reserve ÷ 12) × Months_Elapsed_in_Year   (per F-C05)
Actual_Reserve_Deposits_YTD = Sum_of(reserve deposits posted YTD)
Reserve_Funding_Rate = Actual_Reserve_Deposits_YTD ÷ Required_Reserve_YTD × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Annual_Replacement_Reserve` | F-C05 | Required annual reserve (lender-specified or vintage default) |
| `Actual_Reserve_Deposits_YTD` | `reserve_accounts` | Sum of deposit transactions YTD |
| `Months_Elapsed_in_Year` | computed | Calendar months elapsed in the current funding year |

**Review dependencies:** KR05, KR18. Do not bypass these by treating the retained code block as final.

**16 October technical contract under CASH/DI04 and KR05/KR18.** As of a pinned date, required funding to date is the sum of applicable contributions due under the actual effective schedule, not automatically annual amount/12 times calendar months elapsed. Actual eligible funding to date is the supported posted deposits assigned to those obligations, reconciled to the relevant account and period; distinguish in-transit or promised transfers, opening balances, interest, releases and withdrawals. An opening balance or account transfer does not automatically satisfy a new deposit obligation. Apply documented credits or eligible advance funding according to actual terms and do not count one deposit twice across reserves.

Show required dollars, eligible deposited dollars, shortfall/surplus and timing, with actual ending reserve balance separately. Where required funding is positive, funding rate = eligible deposits/required funding ×100. Zero due means no applicable funding ratio, not a fabricated100% pass; unknown schedule or unverified deposits means unknown. A100% cumulative rate does not prove timely deposits, adequate current reserve balance or permission to withdraw. Report any late/missed contractual payment separately even if subsequently caught up. The source is cash evidence and actual terms, not an expense accrual alone. No new reserve rate, automatic transfer or owner-buffer policy is introduced.

<a id="f-c07"></a>
### F-C07 — CapEx ROI by Project Type (with Control Group)

**Source:** calculation lines 1781–1799. **Findings:** KR17, KR18

**Historical source math — superseded by the scoped technical method below; retained for comparison, not execution.**

```text
Reno_Rent_Lift  = Avg_Post_Reno_Rent − Avg_Pre_Reno_Rent (renovated cohort)
Control_Rent_Lift = Avg_Rent_Change of non-renovated same-type units over the same window
Isolated_Reno_Premium = Reno_Rent_Lift − Control_Rent_Lift
CapEx_ROI_by_Type = (Isolated_Reno_Premium × 12) ÷ Per_Unit_Reno_Cost × 100
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**Review dependencies:** KR17, KR18. Do not bypass these by treating the retained code block as final.

**15 October technical reconciliation — retain a useful comparison without calling it isolated causation.**

Compare renovated units with a reasonably comparable non-renovated same-type group over the same market window when data supports it. State population, dates, lease category, rent definition, concessions, condition and selection differences. Show each group's supported rent change and the difference between those changes. Call it an observed comparison-adjusted rent difference, not an isolated renovation effect. A control group that differs materially in timing, quality or selection may be contextual evidence only. Do not manufacture a control group or require a new statistical study for routine oversight.

Full-term effective rent, asking rent, signed rent, in-place rent and actual collections are different measures. Reuse G2, trade-out and RNO methods. A monthly rent difference ×12 is a hypothetical annual gross-rent effect only under explicitly stated occupancy/collection/timing assumptions; it is not automatically incremental NOI or project ROI. Include relevant vacancy/downtime, turn/renovation cost, concessions and continuing expense once in the existing investment model. Use F-C04 for an appropriately supported net-benefit/cost comparison; no new universal return hurdle. Missing comparable data leaves a qualified comparison, not zero benefit or a proven causal result.

<a id="f-c08"></a>
### F-C08 — Property Condition Index (PCI Score)

**Approved CONDITION-DISPLAY-R01,15 October.** Primary output uses specific condition findings, urgency, estimated costs and next actions. Preserve the complete condition/equipment/capital-planning requirements and qualified evidence. Retain an overall property-condition score as an optional future enhancement; do not discard its source requirement or install an unapproved1–5/0–100 conversion or replacement-cost weighting. Future development must define scale/direction, applicability, missing/uninspected components, weights, critical-issue treatment and whether the score helps a real decision. A high average must never conceal a serious defect. Existing CON/CAP cards already provide the chosen primary view, so no duplicate card or additional inspection programme is created.


**Source:** calculation lines 1800–1815. **Findings:** KR18

**Revision required — original algorithm removed from current execution guidance.**

- KR18: Use actual verified progress, approved schedule and separate commitments/cash; keep analytical run-rate distinct from forward cash schedule. Trace reserve availability and contract funding. Define condition rubric and project-type return methods. Apply actual accounting capitalization policy, with comparable total turn/project costs visible.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**Review dependencies:** KR18. Do not bypass these by treating the retained code block as final.

<a id="f-d01"></a>
### F-D01 — DSCR

**Owner direction COVERAGE-VIEWS-R01 — 15 October.** Present two management views side by side when a loan is interest-only: **Current payment coverage — interest only** and **Fully amortizing DSCR**. For the first, show the supported income basis divided by required interest-only debt service for the matched period. If using an interest-only denominator that excludes other financing charges, label it as such; do not conflate property NOI coverage with corporate EBIT-based interest coverage. For the second, use the same supported income basis to isolate the effect of principal-and-interest payments, computed under F-D11 with disclosed balance, rate, amortization term and date. Show the payment dollars and coverage change, not just two ratios. For an amortizing loan, identify when current and amortizing views already coincide rather than imply two different tests.

Retain the actual lender covenant test and its required numerator/denominator/period separately whenever they differ. This test may use underwriting NCF, a prescribed rate or other adjustments; the management comparison must not silently replace it. The owner’s request for a fully amortizing view does not make every lender’s use of the term DSCR identical. Fannie Mae203.02 uses amortizing service even during IO for its underwritten DSCR; use applicable terms, not a universal assumption. **Approved 15 October — IO-SCENARIO-R01: Where an interest-only-through-maturity loan has no contractual amortization term, show a clearly labeled 30-year amortization scenario using supported current balance and rate, with the same supported income and period as the actual-payment comparison. A documented Asset Manager-selected alternative is allowed. Identify the term as an analytical assumption, not a contractual payment, expected refinancing term or covenant definition. If contractual amortization terms exist, use those for the contractual comparison; keep any alternative scenario separate. Missing balance, rate or income still prevents an unqualified result. Actual IO payments, lender-specific tests, contractual conversion and future rate/refinancing scenarios stay distinct.**


**Source:** calculation lines 1822–1880. **Findings:** KR05

**Original algorithm removed; current scoped technical method below. Source binding and execution remain open.**

- KR05: Separate actual reported performance, exact executed-loan covenant test, and explicitly labeled underwriting/stress scenarios. Capture contract numerator, period, debt service, debt scope, adjustments and amendments. Keep legacy defaults in the comparison record until applicable policy is approved; never infer a contractual floor or legal obligation from them.

The full source algorithm and its unique requirements remain preserved at the source locator. The technical method below now supplies the scoped calculation direction; actual source binding and implementation remain open.

**Review dependencies:** KR05. Do not bypass these by treating the retained code block as final.

**15 October technical reconciliation — actual lender definition first, applying DI02-01–05.**

Maintain distinct reported operating performance, contractual covenant test and management/underwriting scenarios. Record the executed agreement and amendments, borrower/property scope, numerator components/exclusions/adjustments, debt-service scope, accounting basis, measurement period, annualization rule, threshold, actual comparison operator and required date. Do not default to trailing12 NCF, trailing3 annualized NOI, a reserve percentage or generic agency treatment. Qualified interpretation resolves consequential ambiguity.

For a confirmed simple positive-denominator test: contractual DSCR = eligible numerator for the required period / eligible debt service for that same period. Reconcile both to source records and the applicable debt schedule, including actual interest-only/amortization changes, rate resets and any required adjustments. Keep principal, interest, fees and reserve adjustments visible rather than assuming all financing cash flows belong in the denominator. Do not average monthly ratios to manufacture a combined-period test.

Missing or nonpositive eligible debt service, unsupported numerator or incompatible periods stops this simple ratio; record the exact issue rather than zero, infinity or compliant. A known upcoming deadline remains visible even when calculation is incomplete. Calculate contractual compliance using the actual operator, not a presumed greater-than-or-equal rule. Preserve prior and revised calculations; a model result does not authorize a certification, lender contact or transaction. SPEC-COVENANT-INPUT-01 retains agreement/source binding and runtime tests.

<a id="f-d02"></a>
### F-D02 — DSCR Covenant Proximity (Dual % Cushion + $ Margin)

**Source:** calculation lines 1881–1918. **Findings:** KR05, KR06

**Original algorithm removed; current scoped technical method below. Source binding and execution remain open.**

- KR05: Separate actual reported performance, exact executed-loan covenant test, and explicitly labeled underwriting/stress scenarios. Capture contract numerator, period, debt service, debt scope, adjustments and amendments. Keep legacy defaults in the comparison record until applicable policy is approved; never infer a contractual floor or legal obligation from them.
- KR06: Use 09_threshold-register.md as the existing current threshold home at its actual scoped approval status. Store imported values only as source candidates in the review register. Reconcile periods, metric meaning, agreement scope, author and conditions before selecting a value. No newest-source-wins rule.

The full source algorithm and its unique requirements remain preserved at the source locator. The technical method below now supplies the scoped calculation direction; actual source binding and implementation remain open.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `DSCR_Covenant_Basis` | Computed by F-D01 (Version C — T-12 NCF; covenant basis per B2) | — |
| `Covenant_Floor_DSCR` | `structured_records` | document intake extracted `dscr_covenant_floor` |
| `Monthly_Debt_Service` | F-D01 Annual_Debt_Service ÷ 12 | IO branch: `(Outstanding_Loan_Balance × Annual_Interest_Rate) ÷ 12`; Amortizing: `loan_schedules.monthly_pni`. Do NOT source directly from `loan_schedules.monthly_pni` for IO loans — that field reflects amortizing P&I, not the actual IO payment. |

**Review dependencies:** KR05, KR06. Do not bypass these by treating the retained code block as final.

**15 October technical reconciliation — consistent ratio and dollar headroom, applying DI02-03.**

For F-D01's confirmed simple test with positive unchanged eligible debt service, ratio-point headroom = actual DSCR − required DSCR; dollar numerator cushion = eligible numerator − required DSCR × eligible debt service. Use the same measurement period and numerator definition throughout. Label annual dollars as annual and quarterly dollars as quarterly; do not multiply or divide by12 without the actual period convention. If the numerator is eligible NOI, call the dollar measure NOI cushion; if not, name the actual numerator.

Show actual ratio, contractual threshold, signed ratio-point headroom and signed dollar cushion. If a relative percentage is useful and the threshold is positive, label (actual DSCR − required DSCR) / required DSCR ×100 as relative headroom—not percentage points or a new alarm threshold. No basis-point shorthand is necessary. Equality is evaluated using the actual contractual comparison operator. This simple algebra does not cover every complex covenant.

Use recorded client/loan-specific warning settings at their approval scope; no generic15% alert or automatic lender conversation. Preserve management scenario risk separately from current contractual status. Unknown terms, changed debt schedule and revised source inputs trigger review/recalculation; they do not silently retain a previous pass result.

<a id="f-d03"></a>
### F-D03 — Projected 90-Day DSCR

**Source:** calculation lines 1919–1975. **Findings:** KR05, KR06, KR09

**Original algorithm removed; current scoped technical method below. Source binding and execution remain open.**

- KR05: Separate actual reported performance, exact executed-loan covenant test, and explicitly labeled underwriting/stress scenarios. Capture contract numerator, period, debt service, debt scope, adjustments and amendments. Keep legacy defaults in the comparison record until applicable policy is approved; never infer a contractual floor or legal obligation from them.
- KR06: Use 09_threshold-register.md as the existing current threshold home at its actual scoped approval status. Store imported values only as source candidates in the review register. Reconcile periods, metric meaning, agreement scope, author and conditions before selecting a value. No newest-source-wins rule.
- KR09: Separate reproducible computation from forecast uncertainty. Show known contracts plus assumptions, scenario date and completeness; separate debt/reserve schedules and avoid overlapping lease periods. Trend runway is a conditional estimate from its as-of date; equality and breach use the actual contractual comparator.

The full source algorithm and its unique requirements remain preserved at the source locator. The technical method below now supplies the scoped calculation direction; actual source binding and implementation remain open.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| Signed / in-place / NTV leases | `rent_roll`, `lease_events` | forward lease facts within the 90-day window |
| Scheduled escalations | `lease_events` / `structured_records` | contractual rent steps effective in window |
| Known expense changes | `structured_records`, `vendor_contracts`, `loan_schedules` | dated, contractual changes only (per FUP-07, F-L04) |
| `Annual_Debt_Service` | F-D01 IO-branch | IO: balance × rate; amortizing: `loan_schedules.annual_pni` |
| `DSCR_Month_N`, `DSCR_Month_N-3` | F-D01 | T-3M DSCR now and 3 months prior (companion only) |

**Review dependencies:** KR05, KR06, KR09. Do not bypass these by treating the retained code block as final.

**15 October technical reconciliation — forecast with explicit contract and scenario periods.**

Build the supported forecast on the actual dates using signed lease facts, expected renewal/leasing/collection assumptions, known operating changes, expenses and the applicable debt schedule. Label contractual facts separately from management estimates and keep missing costs visible. Loan cash service and lease/expense accrual conventions require their own period alignment; a cash forecast is not automatically covenant NOI.

For a management90-day aggregate with compatible eligible components, sum the forecast numerator across the stated window and divide by summed positive eligible debt service for that window. Show monthly detail where useful; do not average the three monthly ratios. For an upcoming contractual test, assemble the contract's actual measurement window, combining actual and forecast portions only as required and labeling the result projected—not certified current compliance. Do not replace a contractual trailing12-month test with the next90 days.

Show base and meaningful adverse cases, assumption dates, source versions and what moves the recommendation. Apply the actual interest-only expiry, rate resets, cap coverage and amortization dates. A trend extension alone does not predict a breach date or prove future cash availability. Compare later actuals with the retained forecast, revise affected results and keep the original case. No universal warning window, scenario shock or authority to contact lenders is added; actual-source and failure-case execution remain open.

<a id="f-d04"></a>
### F-D04 — Debt Yield

**Current draft method — 15 October technical gap closure.** Apply DI02-01/02 and F-D01: identify whether this is an actual contractual test or a separately labeled indicative comparison. Obtain the eligible income definition, measurement period and permitted annualization, debt scope, balance date and applicable amendments. Do not assume every agreement uses T12 NOI or only first-lien outstanding principal. For a conventional annual-income comparison with a positive, matched debt balance:

```text
Debt_Yield_Percent = Eligible_Annual_Income / Applicable_Debt_Balance * 100
```

Keep the income period and balance date visible. Use the actual contractual denominator/adjustments where different; quarterly income divided by principal is not automatically an annual debt yield. Current debt and proposed refinance debt are separate scenarios. A zero/missing debt denominator produces no ratio; negative eligible income can produce a negative yield and must not be clamped to zero. Missing or conflicting terms prevent an unqualified covenant conclusion, even if an indicative calculation can be shown. Preserve source references for every adjustment. F-D13 compares the resulting compatible test to its actual requirement; no generic lender minimum is adopted.

**Preserved earlier source comparison — not additional current instructions.** The historical candidate below remains for traceability; use the current method above where it qualifies or replaces that candidate.

**Source:** calculation lines 1976–1994. **Findings:** Shared input, period, threshold and verification rules apply.

**Retained source math — candidate specification, not validated code.**

```text
Debt_Yield = NOI_T12 ÷ Outstanding_Loan_Balance × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `NOI_T12` | Computed via F-E01 | Trailing 12-month NOI |
| `Outstanding_Loan_Balance` | `structured_records` or `loan_schedules` | `current_outstanding_balance` |

<a id="f-d05"></a>
### F-D05 — Operating cash yield on contributed equity (historical alias: Cash-on-Cash Return)

**Source:** calculation lines 1995–2018. **Findings:** KR07, KR17. **Current presentation/basis ruling:** K571.

**Approved reporting convention; detailed cash reconciliation and implementation remain to be verified.**

```text
Operating_Cash_Generated = supported operating cash for the stated year
    after the stated same-period debt-service, capital and reserve deductions
Documented_Cumulative_Owner_Contributions = supported actual owner contributions
    through the stated measurement date, without silently netting owner distributions
If both inputs are supported and Documented_Cumulative_Owner_Contributions > 0:
    Simple_Operating_Cash_Yield_Percent =
        Operating_Cash_Generated / Documented_Cumulative_Owner_Contributions * 100
Otherwise:
    yield = unavailable or not meaningful, with the reason stated
```

Use the reconciled cash/funding schedule. State the period, operating-cash basis and each deduction, checking that capital, reserve funding and reserve-funded payments are not deducted twice. The exact cash bridge and client account mappings require technical validation; NOI less debt service alone is not automatically this numerator. F-P07 is an intermediate analytical view, not a substitute for the complete reconciliation.

**Separate distribution view:** retain actual dated amounts paid to owners and identify supported refinancing proceeds and returned capital. Distinguish actual, planned and unexplained sources; do not guess a distribution's source or classify refinancing proceeds as operating profit. Cash retained for work can differ from cash distributed. Neither view authorizes payment.

**Equity basis:** obtain actual contribution records. Acquisition price plus all CapEx less an original loan is not a reliable substitute; operating-funded or debt-funded work is not automatically a new owner contribution. Show the cumulative contribution amount/date and contributions during the measured year. The simple annual ratio is not timing-adjusted; partial periods must be labeled and not silently annualized. IRR remains a separate dated-flow calculation. A yield on unrecovered equity would require a separately agreed, clearly labeled method.

| Required input | Evidence and check |
|---|---|
| Operating cash generated | Reconciled period cash schedule and supporting financial, debt, capital and reserve records; explicit deductions, no double count |
| Cumulative owner contributions | Contribution/funding records, dates, entity and tie-out; missing records remain missing |
| Actual distributions | Dated distribution records and supporting transaction/source evidence; refinancing and returned capital distinguished |
| Period and reporting scope | Stated year/end date, property/entity, actual versus scenario, and whether return reporting is included |

**Review dependencies:** KR07/KR17 and K571. Target returns, full account mapping, timing-adjusted methods, production code and operating validation remain open. Preserve this F-D05 ID and historical alias; the original shortcut remains in the immutable supplied source, not a second current calculation.

<a id="f-d06"></a>
### F-D06 — Break-Even Occupancy

**15 October draft executable-method contract.** Reuse the full dated model and solution behavior in F-S01. As a transparent simplified constant annual cash branch only, define N total units; o occupied fraction; g collected/collection-adjusted rent plus occupancy-linked ancillary income per occupied unit-month after separately reconciled concessions/credit loss; v variable operating expense per occupied unit-month; O other independent annual cash operating income; F fixed annual cash operating expense; DS annual actual debt service; Q selected net reserve funding and capital cash outflow not already counted. Then:

```text
Annual_Cash_Surplus = 12*N*o*(g-v) + O - F - DS - Q
Cash_BreakEven_Occupancy = (F+DS+Q-O) / (12*N*(g-v))
```

Require N>0 and g-v>0 for that branch. Recompute the surplus at the solution. A nonpositive required occupancy means fixed costs are already covered by other modeled income under this simplified case, not a reason to recommend an empty property. Above100% is infeasible. Changing collections, expenses, concessions, unit mix or lease-up timing requires the full model, not this shortcut. For a covenant threshold solve eligible income minus required ratio times eligible debt service =0 using the actual contract; do not add reserve/capital uses to its income definition by assumption. Preserve theoretical occupancy and feasible whole-unit/month schedule separately. No policy floor is introduced.


**Source:** calculation lines 2019–2037. **Findings:** KR08

**Current scope K627 — approved analytical purpose and explicit bases; illustrative formulas still require complete model specification and tests before use.**

Include realistic individual/combined rent, occupancy, bad-debt/collection-loss, concession and applicable interest-rate changes. Reconcile other income, costs, debt and reserve/capital cash assumptions. Avoid double deductions and distinguish fixed-rate debt from actual reset/refinance exposure. Use CARD-ASSET-SCENARIOS-001 for the workflow. K630 accepts the concise SRC-PR-10 comparison with optional deeper detail. Scenario magnitudes remain property-specific and no implemented model is established.

```text
# Illustrative fixed-cost model only, not a complete covenant or operating model:
Break_Even_Occupancy_pct = Annual_Selected_Costs / (Monthly_Rent_Per_Unit * 12 * Total_Units) * 100
# Before use, specify variable costs, concessions, credit loss, ancillary income, reserves
# and the selected debt/covenant basis. Solve the full model where these depend on occupancy.
```

**Review dependencies:** KR08. Do not bypass these by treating the retained code block as final.

<a id="f-d07"></a>
### F-D07 — Break-Even Rent

**15 October draft executable-method contract.** Reuse F-S01 and F-D06. Solve for a stated common asking/face-rent assumption only when that variable is meaningful; existing contractual rents, unit-type differences, concessions, collection rates, turnover and achievable lease timing remain explicit. Do not assume all occupied leases instantly reset. In a simplified constant annual case, define M=occupied unit-months>0, k=net rental collection factor after separately reconciled nonoverlapping concessions/credit loss (0<k<=1), a=occupancy-linked other income per occupied unit-month, v=variable cash expense per occupied unit-month; O/F/DS/Q as defined in F-D06:

```text
Cash_BreakEven_Monthly_Face_Rent = ((F+DS+Q-O)/M + v - a) / k
```

This illustration requires one applicable rent and collection factor; do not impose it on differing cohorts or count ancillary income in both a and O. Verify by substituting the result into the underlying cash model. With zero occupied unit-months or unsupported collection factors, no rent-only solution is available. A negative theoretical required rent means other modeled income covers selected costs; it is not a pricing recommendation. When rents affect occupancy, concessions or collections, solve their supported joint scenario and disclose limitations. Covenant break-even and fully amortizing comparison use their separately labeled basis, not this cash shortcut.


**Source:** calculation lines 2038–2052. **Findings:** KR08

**Current scope K627 — approved analytical purpose and explicit bases; illustrative formulas still require complete model specification and tests before use.**

Include realistic individual/combined rent, occupancy, bad-debt/collection-loss, concession and applicable interest-rate changes. Reconcile other income, costs, debt and reserve/capital cash assumptions. Avoid double deductions and distinguish fixed-rate debt from actual reset/refinance exposure. Use CARD-ASSET-SCENARIOS-001 for the workflow. K630 accepts the concise SRC-PR-10 comparison with optional deeper detail. Scenario magnitudes remain property-specific and no implemented model is established.

```text
# Match the same fully specified cost/revenue model as F-D06:
Break_Even_Monthly_Rent = Annual_Selected_Costs / (Occupied_Units * 12)
# Fixed-cost illustration only; no claim that omitted variable costs or other income are zero.
```

**Review dependencies:** KR08. Do not bypass these by treating the retained code block as final.

<a id="f-d08"></a>
### F-D08 — Expense Ceiling

**Current draft method — 15 October technical gap closure.** DI02-03 permits a simple additional-expense headroom calculation only for an applicable DSCR test in which eligible income falls dollar-for-dollar with the expense being considered, with other inputs held constant. Use one common measurement period and the actual required ratio:

```text
Additional_Eligible_Expense_Headroom = Eligible_Income - Required_DSCR * Eligible_Debt_Service
```

This is a signed dollar cushion, not an approved spending budget or permission to incur an expense. A negative result is an existing modeled shortfall; do not call it remaining capacity. Show the actual pass operator and consequences under the agreement, including whether equality satisfies the test. If the expense is excluded/adjusted, the lender uses another test, or revenue/debt service changes with the decision, use the applicable model instead of this linear illustration. Available cash, other covenants, budget approval and reserves remain separate constraints. Missing requirements or nonpositive/inapplicable debt service prevent use of this shortcut. No universal cost allowance or occupancy break-even formula is introduced.

**Preserved earlier source comparison — not additional current instructions.** The historical candidate below remains for traceability; use the current method above where it qualifies or replaces that candidate.

**Source:** calculation lines 2053–2070. **Findings:** KR05, KR08

**Revision required — original algorithm removed from current execution guidance.**

- KR05: Separate actual reported performance, exact executed-loan covenant test, and explicitly labeled underwriting/stress scenarios. Capture contract numerator, period, debt service, debt scope, adjustments and amendments. Keep legacy defaults in the comparison record until applicable policy is approved; never infer a contractual floor or legal obligation from them.
- KR08: Use a consistent period; select cash break-even or covenant break-even explicitly; account for the chosen expense/ancillary/credit-loss/reserve model. Draft occupancy math includes ×12 when rent is monthly. Stress models require period labels and debt-cap/floor mechanics. Do not call one illustrative stress case the worst possible outcome.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Review dependencies:** KR05, KR08. Do not bypass these by treating the retained code block as final.

<a id="f-d09"></a>
### F-D09 — Loan-to-Value (LTV)

**Source:** calculation lines 2071–2093. **Findings:** Shared input, period, threshold and verification rules apply.

**Retained source math — candidate specification, not validated code.**

```text
LTV = Outstanding_Loan_Balance ÷ Current_Property_Value × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Outstanding_Loan_Balance` | `structured_records` or `loan_schedules` | `current_outstanding_balance` (incl. supplemental/mezz/hard-pay-pref) |
| `Current_Property_Value` | `deal_records` | `current_valuation` (basis = `as_is_appraisal` by default — most recent as-is appraised value; operator updates quarterly or from document intake appraisal; store `appraisal_date`). Mark-to-model basis sourced via F-D14. |

**16 October technical contract under DI02-01–03 and KR05/KR21.** Show balance and value dates, sources, value basis and debt stack scope next to LTV. General property leverage and the lender's own contractual LTV are separate if their definitions differ. Sum only liabilities eligible for the named view; do not silently classify every preferred-equity balance as loan principal. Treat undrawn facilities, mezzanine debt, accrued amounts and repayment adjustments according to the stated view/agreement and show exclusions. Current valuation is not automatically the newest file or book value. A dated appraisal and an indicative modeled value remain distinct; do not install the historical quarterly update/default appraisal rule as policy. Compute debt/value ×100 only with a supported positive value. Zero/negative/missing value cannot yield a meaningful LTV; known zero eligible debt may yield zero with that scope disclosed. Preserve property-level detail before a portfolio ratio; use sum of eligible debt divided by sum of corresponding supported values for a like-basis total, not the average of property percentages. Missing properties or mixed valuation dates qualify the total.

<a id="f-d10"></a>
### F-D10 — LTV Covenant Proximity

**Source:** calculation lines 2094–2119. **Findings:** Shared input, period, threshold and verification rules apply.

**Retained source math — candidate specification, not validated code.**

```text
LTV_Headroom_Pct = LTV_Covenant_Ceiling − LTV  [positive = room before breach, negative = breach]
LTV_Dollar_Headroom = (LTV_Covenant_Ceiling ÷ 100 × Current_Property_Value) − Outstanding_Loan_Balance
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `LTV` | Computed by F-D09 | — |
| `LTV_Covenant_Ceiling` | `structured_records` | document intake extracted `ltv_covenant_ceiling` (as percentage, e.g., `75.0`) |
| `Current_Property_Value` | `deal_records` | `current_valuation` |
| `Outstanding_Loan_Balance` | `loan_schedules` | `current_outstanding_balance` |

**16 October technical contract under DI02-01–05.** For a supported simple maximum-LTV test, headroom in percentage points = ceiling percent minus LTV percent; dollar debt headroom = (ceiling percent/100 × eligible value) minus eligible debt. These are different units. Apply the actual comparator, test date, permitted valuation and debt definition from the agreement. At exact equality, do not call a breach if the covenant allows equality. Any negative cushion indicates a shortfall under that numerical test, subject to actual contract interpretation; it is not an AI declaration of default. Positive dollar headroom is neither approved additional borrowing nor a lender offer. Unsupported ceiling/value/debt prevents the result. Keep waiver/cure evidence and actual legal status separate from a calculated threshold comparison.

<a id="f-d11"></a>
### F-D11 — Fully Amortizing DSCR (IO Loans Only)

**Approved scenario boundary, 15 October.** IO-SCENARIO-R01: Where an interest-only-through-maturity loan has no contractual amortization term, show a clearly labeled 30-year amortization scenario using supported current balance and rate, with the same supported income and period as the actual-payment comparison. A documented Asset Manager-selected alternative is allowed. Identify the term as an analytical assumption, not a contractual payment, expected refinancing term or covenant definition. If contractual amortization terms exist, use those for the contractual comparison; keep any alternative scenario separate. Missing balance, rate or income still prevents an unqualified result. Actual IO payments, lender-specific tests, contractual conversion and future rate/refinancing scenarios stay distinct. For this current-balance comparison, calculate level monthly principal-and-interest payments over 360 months using the supported current annual rate divided by 12 where that rate/payment convention applies. Disclose any different convention. This is a current-rate illustration, not a forecast of the rate at IO expiry. The actual transition calculation below continues to require its actual conversion balance, dates and contractual terms. At zero rate, monthly principal payment is balance divided by the scenario months; unsupported or incompatible payment conventions require clarification.

**COVERAGE-VIEWS-R01:** This is the fully amortizing companion to F-D01’s actual-payment view, required for interest-only comparisons when the necessary terms are supported. Preserve the actual lender covenant test independently. IO-SCENARIO-R01 now authorizes the explicitly labeled 30-year analytical fallback only when the actual IO loan has no contractual amortization term; it does not authorize a universal underwriting rate or replacement of contractual terms. See F-D01 for presentation and missing-input behavior.

**Current draft method — 15 October technical gap closure.** DI02-02/04 and DI06-04 require the actual IO-end date, balance at conversion, repayment convention, applicable rate/reset schedule and contractual amortization period at conversion. Prefer the supported lender amortization schedule and reconcile it. Do not silently substitute today's balance, a new 30-year term or the remaining loan maturity for the amortization period.

For the explicitly eligible constant-rate, level monthly payment branch only, with positive principal B, n positive integer monthly payments, and r the monthly rate derived using the actual rate convention:

```text
Monthly_Payment_Outflow = B * r / (1 - (1+r)^(-n))    when r > 0
Monthly_Payment_Outflow = B / n                     when r = 0
```

Use a positive outflow for coverage; spreadsheet PMT sign conventions must not create a negative debt-service denominator. Other rate/payment structures require their applicable schedule. A hypothetical full year of this constant payment may use payment times 12, clearly labeled. The actual transition year instead sums its dated IO and amortizing payments. Reset dates, partial periods, actual payment conventions and fees included by the contractual test must be honored. Track the maturity balloon separately and include it only where the chosen contractual/cash measure requires it; no assumed refinance.

Divide the matched eligible income by the matched positive debt service using F-D01. Label NOI and NCF measures separately; neither T3 annualization nor T12 is a universal substitute for the actual test. Show the increase from IO, resulting coverage and cash effect with supported response options. Missing conversion terms remain an explicit input gap, not a fabricated payment. This defines a build contract, not an implemented amortization engine.

**Preserved earlier source comparison — not additional current instructions.** The historical candidate below remains for traceability; use the current method above where it qualifies or replaces that candidate.

**Source:** calculation lines 2120–2156. **Findings:** KR05

**Retained source math — candidate specification, not validated code.**

```text
Fully_Amortizing_Monthly_Payment = PMT(
  rate = Annual_Interest_Rate ÷ 12,
  nper = Full_Amortization_Term_Months,
  pv   = Outstanding_Loan_Balance
)
Fully_Amortizing_Annual_DS = Fully_Amortizing_Monthly_Payment × 12

DSCR_At_Full_Amortization = NOI_T3M_Annualized ÷ Fully_Amortizing_Annual_DS
NCF_DSCR_At_Full_Amortization = NCF_T12 ÷ Fully_Amortizing_Annual_DS
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Annual_Interest_Rate` | `structured_records` | `current_interest_rate` |
| `Full_Amortization_Term_Months` | `structured_records` | `amortization_term_months` (e.g., 360 for 30-year amort) |
| `Outstanding_Loan_Balance` | `loan_schedules` | `current_outstanding_balance` |
| `io_end_date` | `structured_records` | `io_end_date` |

**Review dependencies:** KR05. Do not bypass these by treating the retained code block as final.

<a id="f-d12"></a>
### F-D12 — Interest Coverage Ratio (ICR)

**Source:** calculation lines 2157–2182. **Findings:** KR05, KR06

**Retained source math — candidate specification, not validated code.**

```text
ICR = NOI_T12 ÷ Total_Interest_Expense_T12
Total_Interest_Expense_T12 = trailing-12-month interest portion of debt service
  (IO loans: full debt service; amortizing loans: interest component of P&I from loan_schedules)
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `NOI_T12` | F-E01 / F-D01 path | Trailing 12-month NOI |
| `Total_Interest_Expense_T12` | `loan_schedules` / `structured_records` | Interest component of debt service (IO: balance × rate; amortizing: scheduled interest) |

**Review dependencies:** KR05, KR06. Do not bypass these by treating the retained code block as final.

**16 October technical contract under COVERAGE-VIEWS-R01, DI02 and KR05/KR21.** Interest coverage uses eligible NOI divided by eligible interest for the same period and debt scope, with the actual historical interest reconciled to the supporting statements/schedule. Current balance × current rate is an indicative run-rate assumption, not automatically historical T12 interest; changing rates, balances, partial periods and fees can make it different. Clearly distinguish paid, accrued and contractual definitions where material. Show interest dollars, income dollars and period. Principal is excluded from ICR but included in the applicable amortizing debt-service comparison. Reuse F-D01/F-D11 for the already-approved actual-payment and fully amortizing views, including the labeled30-year analytical assumption only under IO-SCENARIO-R01. Zero/no eligible interest gives no defined ratio, with the reason shown; negative credits/refunds need reconciliation rather than a misleading negative denominator. Do not use ICR as a substitute for the lender's contractual DSCR test.

<a id="f-d13"></a>
### F-D13 — Debt Yield Covenant Proximity

**Current draft method — 15 October technical gap closure.** Use F-D04 and DI02-01/03. Separate a contractual debt-yield floor from a target supplied for indicative refinance sizing. Record which applies, its date/version, income/debt basis and pass operator; never use a refinance target to declare an existing covenant breach.

When yield and requirement are both numeric percentages (8.0 means 8 percent):

```text
Gap_Percentage_Points = Actual_Yield_Percent - Required_Yield_Percent
Gap_Basis_Points = Gap_Percentage_Points * 100
```

If both inputs are decimal fractions instead, multiply their difference by 10,000 to obtain basis points. Store/report units explicitly; 8.0 percent minus 7.5 percent is 0.5 percentage points, or 50 basis points. Where the test is the simple eligible annual income / fixed debt balance expression, signed annual income cushion is eligible annual income minus (required yield as a decimal times that same debt balance). Reconcile it to the ratio result. Different contractual denominators or adjustments require their actual formula. Missing/mismatched definitions cannot receive a pass; report estimates separately. A shortfall is not automatic default certification or authority to act.

**Preserved earlier source comparison — not additional current instructions.** The historical candidate below remains for traceability; use the current method above where it qualifies or replaces that candidate.

**Source:** calculation lines 2183–2207. **Findings:** KR05

**Retained source math — candidate specification, not validated code.**

```text
DebtYield_Covenant_Gap_bps = (Current_Debt_Yield − Required_Debt_Yield_Minimum) × 100
  [Current_Debt_Yield from F-D04 = NOI_T12 ÷ Outstanding_Loan_Balance × 100]
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Current_Debt_Yield` | F-D04 | Trailing-12 debt yield |
| `Required_Debt_Yield_Minimum` | `structured_records` (document intake) | `debt_yield_covenant_floor` or refi-target debt yield |

**Review dependencies:** KR05. Do not bypass these by treating the retained code block as final.

<a id="f-d14"></a>
### F-D14 — LTV (Current, Mark-to-Market)

**Source:** calculation lines 2208–2234. **Findings:** Shared input, period, threshold and verification rules apply.

**Retained source math — candidate specification, not validated code.**

```text
MtM_Value = NOI_T12 ÷ Mark_Cap_Rate
  [Mark_Cap_Rate from submarket_market_data.cap_rate (current) or operator-entered]
LTV_MtM = Outstanding_Loan_Balance ÷ MtM_Value × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `NOI_T12` | F-E01 / F-D01 path | Trailing-12 NOI |
| `Mark_Cap_Rate` | `submarket_market_data` or operator | `cap_rate` (current submarket) |
| `Outstanding_Loan_Balance` | `loan_schedules` / `structured_records` | `current_outstanding_balance` |

**16 October technical contract under DI06-02–04 and KR09/KR10.** Label NOI/cap-rate value an indicative income-capitalization scenario, not an appraisal or verified sale price. Use a supported annual income definition and positive cap rate expressed as a decimal (5%=0.05); show income period/adjustments, market evidence date and property comparability. Separate current T12, stabilized and prospective-income scenarios. A cap-rate label without basis/date does not validate value. Nonpositive NOI is not a meaningful positive property value under this simple model; show that limitation and seek an appropriate valuation method rather than display a negative/zero value as market evidence. Use the correspondingly scoped debt for indicative LTV. State when cash, capex, transaction costs or other value adjustments are outside this gross property-value view; reuse the existing equity/net-proceeds comparison when those are needed. No assumed appreciation or universal cap rate is introduced.

<a id="f-d15"></a>
### F-D15 — Projected NOI at Maturity

**Source:** calculation lines 2235–2262. **Findings:** KR09

**Retained source math — candidate specification, not validated code.**

```text
Projected_NOI_at_Maturity =
  NOI_T12_current × (1 + Assumed_Annual_NOI_Growth) ^ Years_to_Maturity
  ± Known_Scheduled_Changes (contracted rent steps, tax reassessment per FUP-07, expiring concessions, completed CapEx lift)
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `NOI_T12_current` | F-E01 / F-D01 path | Current trailing-12 NOI |
| `Assumed_Annual_NOI_Growth` | `deal_records` / `submarket_market_data` | Operator-entered or submarket default |
| `Years_to_Maturity` | `structured_records` | `maturity_date` − today |
| `Known_Scheduled_Changes` | `rent_roll`, `structured_records`, `capex_projects` | Contracted steps, reassessment, concession burn-off, CapEx lift |

**Review dependencies:** KR09. Do not bypass these by treating the retained code block as final.

**16 October technical contract under DI06-04 and KR09/KR21.** Define whether maturity NOI means annual run rate at maturity or the modeled trailing12 months ending then; do not mix them. Show the fixed valuation/as-of date, contractual maturity and any conditional extension separately. The historical compound-growth expression is an optional simplified scenario with explicit annual growth and elapsed-year convention, not a forecast of fact. For material scheduled changes, prefer the existing dated income/expense bridge so only their relevant annual run-rate or period amount enters the selected view. Check that growth and scheduled adjustments do not count the same rent increase, concession expiry, tax change or renovation effect twice. Expected benefits stay assumptions until supported; debt principal/interest and reserve transfers are outside NOI and belong in their own cash schedules. Missing parameters remain missing; do not insert a submarket default or treat an already-matured loan as a future growth interval. Link assumptions, sensitivities and decision deadlines to the existing refinance comparison, without launching a financing-execution service.

<a id="f-d16"></a>
### F-D16 — Operating Covenant Compliance Checklist

**Source:** calculation lines 2263–2296. **Findings:** KR05, KR19

**Retained source math — candidate specification, not validated code.**

```text
For each non-financial covenant clause:
  status = PASS | FAIL | APPROACHING_DEADLINE | INSUFFICIENT_DATA
Covenant categories evaluated:
  - Insurance minimums (coverage type + limit vs. policy on file)
  - Replacement reserve funding (vs. F-C06 Reserve Funding Rate)
  - Occupancy floor (vs. F-O01 Physical Occupancy)
  - Financial-reporting deadlines (statements/rent rolls submitted by required date)
  - Other affirmative/negative covenants extracted from the loan agreement
Checklist_Compliance_Rate = Count(PASS) ÷ Count(applicable covenants) × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| Covenant clauses | `structured_records` (document intake) | Extracted non-financial covenant terms |
| Insurance status | `structured_records` / operator | Coverage type, limits, expiry |
| Reserve funding | F-C06 | YTD funding rate |
| Occupancy | F-O01 | Current physical occupancy |
| Reporting deadlines | platform task log | Submission dates vs. required dates |

**Review dependencies:** KR05, KR19. Do not bypass these by treating the retained code block as final.

**16 October technical contract under DI01/DI02/DI09 and KR05/KR19.** Reuse the existing loan-obligation record/calendar/case rather than install a second checklist. Apply each operative clause's actual entity, scope, period, threshold, deadline and evidence. Distinguish supported satisfaction, identified mismatch, pending/not-yet-due obligation, unknown and a documented waiver/exception. Upcoming due dates do not by themselves imply present failure. For property insurance use actual lender requirements and relevant policy/endorsement evidence through DI09, not the proposed vendor-insurance schedule. Check reserve balances/deposits, occupancy and reporting receipt against each actual definition, not an unrelated generic funding/occupancy measure. An optional count summary must disclose the applicable/due/checked/unknown populations and never hide a material unmet obligation behind a high percentage. No claim of all-covenant compliance follows from a partial extracted list or AI review; formal certifications remain with authorized humans.

<a id="f-d17"></a>
### F-D17 — Yield Maintenance / Prepayment Penalty

**Source:** calculation lines 2297–2314. **Findings:** Shared input, period, threshold and verification rules apply.

**Retained source math — candidate specification, not validated code.**

```text
# Yield-maintenance loans:
YM_Penalty ≈ Sum_of_PV( (Note_Rate − Reinvestment_Rate) × Outstanding_Balance_each_period )
             over remaining term, discounted at the reinvestment (Treasury) rate
# Step-down/lockout loans: penalty = Outstanding_Balance × Step_Down_Penalty_Pct for current period
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**16 October technical contract under DI06-03/05 and KR05.** The retained approximation is historical comparison material, not an executable universal payoff formula. Extract the actual loan's method, permissible prepayment date/window, notice, lockout, minimums, balance/cash-flow schedule, discount/reinvestment-rate source and timing/day-count conventions. Yield maintenance, defeasance, step-down and other charges are distinct; a lockout is not just a step-down percentage. Where supported, calculate the exact instrument-specific estimate and independently reconcile it to a dated lender/servicer quote. Without complete terms, show a bounded documented estimate or unknown; do not substitute the approximate formula as a payable amount. Keep accrued interest, principal, transaction/legal/defeasance costs and other fees explicit, with no duplicate deductions in net proceeds. A quote's valid-through/payoff date and assumptions travel with the comparison. Actual sourcing, negotiation and closing remain separately scoped.


<a id="contractual-payoff-branches"></a>
#### F-D17 supplement — select the permitted contractual payoff branch

**Proposed method detail for substantive review.**

Before calculating a release cost, confirm that the proposed date and amount are permitted, including notice, lockout, partial-prepayment and release conditions. A calculated fee does not create a right to prepay during a lockout. When permission is unknown, keep the transaction conditional and preserve the supported cash comparison.

For a confirmed step-down branch:

```text
premium = eligible prepaid principal × applicable contractual percentage
```

Use the applicable effective-date boundary and the contract's minimum, maximum and partial-payment rules. A percentage that changes tomorrow is not today's percentage. Compare the full dated cash consequences of any permitted delay, including interest, operating cash, carry costs and transaction risks.

The following is a second, expressly stipulated branch. It is not “the” Fannie Mae yield-maintenance formula. It applies only where the actual contract defines the premium as the larger of a specified minimum `M` and the present value of specified remaining payments less eligible principal:

```text
premium = max(M, sum[C_i × D_i] − eligible principal)
```

The agreement must identify which future payments, balloon, cutoff dates and minimum enter this expression. It must also establish whether accrued interest, fees or other payments sit outside it. Where that agreement defines a constant effective annual reinvestment yield `y`:

```text
D_i = (1 + y)^(-t_i)
```

Require finite valid cash amounts and dates, the specified elapsed-year convention, and finite `y > −1`. At zero yield, every discount factor is 1; do not divide by zero in an annuity shortcut. A negative yield greater than −1 is mathematically defined but may be used only if the contractual branch permits it. Do not silently clamp it to zero. A nominal yield, periodic rate, specified Treasury yield, present-value factor or term structure requires its own stated conversion and convention. Fannie Mae's payoff job aid likewise directs the user to the actual loan documents for prepayment type, percentages, factors and yield definitions; it is not authority to replace them with this fictional branch. [Fannie Mae, Finding Prepayment Terms](https://multifamily.fanniemae.com/job-aid/payoff-calculator/finding-prepayment-terms)

For a fictional eligible principal balance of $100,000, stipulated remaining payments of $6,000 at year 1 and $106,000 at year 2, a 4% effective annual reinvestment yield and a $1,000 minimum:

```text
present value = 6,000 / 1.04 + 106,000 / 1.04^2
              = 103,772.189349112...
premium = max(1,000, 3,772.189349112...) = 3,772.189349112...
```

If $500 accrued interest and $1,000 fees are expressly outside those future payments, total payoff cash is $105,272.19. At zero yield the future-payment sum is $112,000 and the premium is $12,000. At a 6% yield the present value is exactly $100,000 and the $1,000 minimum governs. Under a different stipulated 2% step-down branch, the premium would instead be $2,000; do not add both alternative premiums.

Use a valid lender or qualified payoff-provider quote when it supplies the required result. Reconcile its principal, accrued interest, premium, fees, expiration and per-diem terms against the exact proposed date. Do not add a fee or accrued-interest item already included in the quote. If the instrument's formula is outside the supported branches, retain the quote-based comparison and identify the missing contractual calculation; do not present an approximate historical formula as the contractual result.

<a id="prepayment-documented-conventions"></a>
#### F-D17 completion — documented prepayment conventions and release amounts

**Proposed method detail for substantive review.** This extends the earlier illustrative payoff branches with identified contractual conventions. Select a branch only after matching the executed loan documents, amendments, applicable event and proposed date. A product name or a quoted amount alone is insufficient.

##### Establish the permitted route before calculating its price

The Financing owner records the note/form edition; controlling rider and amendment; principal being released; notice and revocation rules; payment and settlement dates; lockout end; yield-maintenance end; premium end; open window; partial-release conditions; and the party authorized to interpret an uncertain term. Record whether the event is voluntary repayment, sale, refinancing, casualty/condemnation, acceleration or a collateral substitution. Exceptions can differ by event. Retain the source clause beside each input.

Build a dated schedule of permitted routes. A fixed or declining premium is `eligible prepaid principal × contractual percentage`; an open/no-premium window sets the premium to zero only when its actual conditions are met. Accrued interest, fees and other obligations remain separate. For a hypothetical $5 million payment, a 3% rate costs $150,000; a documented open window costs zero premium. A payment one day before that window still uses its earlier branch. A lockout produces an unavailable voluntary route, not an executable transaction with an estimated penalty.

Fannie's [2026 declining-premium disclosure](https://capitalmarkets.fanniemae.com/media/26571/display), pp. 63–65, illustrates why the actual schedule matters: loan-year boundaries and an involuntary-payment lockout charge are distinct from permission to make a voluntary payment. Freddie's [Chapter 17](https://mf.freddiemac.com/docs/chapters/mf_guide_ch_17.pdf), §17.2(f)–(g), distinguishes loans securitized by the contractual cutoff from loans that were not; those facts can select defeasance/lockout or yield maintenance. Its usual window is not a universal three-month assumption. Obtain the actual dates and securitization evidence.

##### Annual present-value-factor yield maintenance

The [Fannie Mae 2026 fixed-rate yield-maintenance disclosure](https://capitalmarkets.fanniemae.com/media/26581/display), pp. 63–65, supports the following branch. Let `P` be prepaid principal, `c` the loan's annual interest rate, `n` the remaining contractual months and `r` the applicable annual CMT yield, expressed as decimal rates in the equations:

```text
z = n / 12
r = b + (a - b) × (z - y) / (x - y)
V = [1 - (1 + r)^(-n/12)] / r
premium = max(0.01 × P, P × (c - r) × V)
```

`a,b` are the yields at the immediately longer/shorter Treasury constant maturities `x,y`, in years. Use an exact matching maturity without interpolation. The observation is the prescribed 25th business day, and voluntary `n` starts at payment-month end. The source specifies three-place rounding and substitutes `0.00001` when the yield is zero. Do not use the certificate pass-through rate, monthly annuity factors or a semiannual conversion in this branch. The real-valued calculation requires `1+r>0`; reject an input outside that supported domain. If the controlling branch permits a negative yield, preserve it rather than invent a zero floor. At `r=-.005` with the synthetic inputs below, the mathematical result is **$2,300,830.28**; this boundary case does not establish contractual permission for a negative-rate input.

**Normalization and precision.** Keep the published percentage, interpolated percentage, normalized decimal, rounding stage and unit visible. The disclosure's three-place wording does not, by itself, prove a software convention for an ambiguous rate representation. Reconcile that convention to the controlling form and an independent source-owner/servicer example before using a non-exact interpolation in a transaction. The example below uses an exact 3.500% result, avoiding that ambiguity; it verifies the mathematics, not every possible input conversion. Missing or discontinued source data requires the contractual replacement-source decision, never an invented yield.

For a proposed example with `P=$10m`, `c=6%`, `n=42`, 3-year CMT 3.2% and 5-year CMT 4.4%, `z=3.5`, `r=3.5%`, `V=3.24110535936498` and the premium is **$810,276.34**. The $100,000 minimum is already included through the maximum; it is not an additional fee. With `r=7%`, the minimum controls. With the specified zero-yield substitute, the result is **$2,099,602.76**. These are synthetic inputs, not current market quotes.

A separate official [full-prepayment example](https://multifamily.fanniemae.com/media/38306/display), pp. 3–4, independently supports the annual-factor arithmetic: `P=6,161,329`, `c=.056`, `r=.0208`, `n=32` produces **$556,982.37**. Its older selected-security/date conventions are not permission to replace the current CMT convention. Keep full intermediate precision; its displayed factor of 2.57 is not the factor to use for recalculation.

##### Monthly reinvestment-factor yield maintenance

This is a different method, documented in Freddie's [2008 offering circular](https://mf.freddiemac.com/docs/offering_circular_for_multifamily_mortgage_participation_certificates_02222008.pdf), p. 11, and an [executed 2017 note](https://www.sec.gov/Archives/edgar/data/1595627/000089262617000136/exh1041.htm), §10(f). The latter is an identified historical form, not a statement that every current Freddie loan uses it.

For normalized monthly note rate `i`, monthly reinvestment rate `q`, and contractual month count `n`:

```text
V = [1 - (1 + q)^(-n)] / q
spread amount = P × max(i - q, 0) × V
premium = max(0.01 × P, spread amount)
```

Start from `i=c/12` and `q=Y/12` only when the form requires those conversions. Apply that form's precision at its stated stage. The 2008 reference specifies five decimal digits for the reinvestment rate. The 2017 note uses five digits for the monthly note rate but different two-digit wording for the annual yield/interpolation. Do not silently resolve that wording by rounding an annual decimal rate to two places, nor assume the two editions' precision is identical. Obtain a resolved convention for the particular form. Its month count also differs depending on payment on an installment date versus another permitted business day.

With stipulated normalized `i=.005`, `q=.003`, `P=$5m` and `n=36`, the premium is **$340,757.55**. At `q=.006`, the $50,000 minimum controls. Negative reinvestment rates are not automatically clamped to zero: at `q=-.001` the result is **$1,100,235.57** for these inputs. Require `1+q>0` for this real-valued implementation and escalate an input outside the supported domain.

For the 2017 form's zero-rate rule, compute the complete premium once with `q=+.0001` and once with `q=-.0001`, including the corresponding spread each time, then average the results. The example gives **$900,035.41**, rather than the ordinary zero-rate annuity limit of $900,000. This special rule must not be carried into the Fannie branch.

Freddie's [2018 workshop](https://mf.freddiemac.com/docs/payoff-process-pre-and-post-securitization.pdf), slide 8, is useful as a precision check, not an overriding contract: the displayed $5m, 5.34%, 2.565%, 18-month example reproduces **$203,732.99** using monthly `q=.00214` and displayed `V=17.63922`; unrounded conversion instead gives about **$203,958.32**. Preserve and resolve such a difference rather than widening a tolerance until it passes.

##### Discounted-payment make-whole or yield-maintenance branch

A separate disclosed commercial-mortgage convention values remaining scheduled principal and interest, then subtracts the prepaid balance. The [2026 SEC-filed loan annex](https://www.sec.gov/Archives/edgar/data/1013611/000153949726003019/n6218_x5-a1.htm), loan 14, The Vibe, specifies monthly discounting equivalent to a semiannually compounded Prepayment Rate, a maturity-date balloon and an off-cycle interest adjustment. Other loans in the same annex use a permitted-par date instead. This is a source-backed branch, not a universal mortgage formula; the annex does not supply every actual rate-source definition.

For a payment on a scheduled monthly date, with supported annual nominal semiannual rate `y` and attributable future payments `C_k`:

```text
q = (1 + y/2)^(1/6) - 1
PV = sum[C_k / (1 + q)^k]
premium = max(contractual minimum, PV - prepaid principal)
```

Use the actual remaining amortization and specified terminal balance/date. Apply the source's positive-part, partial-allocation and minimum rules; do not add a second principal payoff inside `C_k`. Require `1+y/2>0`. For off-cycle payments, obtain the actual fractional-period and short-term-interest rules before extending this scheduled-date method. Deduct contractual short-term interest inside the premium where required, while showing the separately payable interest once in settlement. An unbound Prepayment Rate or fractional-period rule is a named missing input/method, not a reason to substitute `y/12`.

For synthetic interest-only `P=$100,000`, monthly interest $500, 24 remaining monthly payments and a $100,000 final balloon, `y=4%` gives monthly `q=.00330589032463724`, PV **$103,902.56** and premium **$3,902.56**, above a $1,000 floor. Incorrectly using `y/12` produces $3,838.04. An actual amortizing loan requires its own payment vector; this illustration does not approve an interest-only assumption.

##### Partial releases, minimum interest and breakage

A partial payment needs both permission and the correct allocation. Do not infer permission from a formula that contains prepaid principal. Do not assume a payment reduces later installments: the contract may apply it against the final principal instead.

For a documented partial-release price combining allocated loan amount, net sale proceeds and a remaining-pool debt-yield constraint, let `L` be pre-release principal, `N` the remaining property's contract-defined annual income, and `d` the required positive debt yield. Where the contract defines debt yield as `N/(L-R)`, derive:

```text
R_DY = max(0, L - N/d)
R = max(alpha × allocated loan amount, beta × defined net sale proceeds, R_DY)
```

The [Project Echo agreement, 12 November 2025](https://www.sec.gov/Archives/edgar/data/104894/000110465925110656/tm2530977d1_ex10-1.htm), definitions and §§2.1–2.3, supplies a concrete example: alpha 110%, beta 95% subject to specified discretion, and a debt-yield threshold tied to closing and pre-release tests. These percentages and conditions belong to that agreement, not EnVero policy. Use its exact defined income, proceeds, thresholds and other release conditions. A simple debt-yield calculation cannot certify legal, tax or lender approval.

For synthetic `L=$10m`, `N=$720,000`, `d=9%`, allocated amount $2m and net proceeds $2.6m, the three amounts are $2m, $2.2m and $2.47m, so principal release payment is **$2.47m**. Remaining debt is $7.53m and debt yield approximately **9.561753%**. The apparent $130,000 surplus may be restricted, not distributable. If `N=$600,000`, the debt-yield payment becomes **$3,333,333.33**: at least **$733,333.33 additional cash** is needed before fees. Reject an impossible required payment above available principal or a nonpositive remaining denominator; route to a full-payoff or revised release analysis instead of silently capping the result.

A contractual minimum-interest top-up has another basis:

```text
top-up = max(0, contractual minimum interest - qualifying interest already credited)
```

The [2024 Silver Star junior agreement](https://www.sec.gov/Archives/edgar/data/1446687/000144668724000069/juniorloanagreement.htm), §2.7, excludes principal and the default-rate increment from qualifying paid debt service and contains event-specific exceptions. For a synthetic minimum $120,000 and qualifying paid interest $70,000, top-up is **$50,000**, even if another $20,000 principal and $5,000 default increment were paid. Unpaid current interest is not automatically a historical credit. Determine whether the controlling clause counts settlement interest before or after the minimum test; show any unresolved ordering and its dollar effect. Do not charge a minimum-interest top-up in an event expressly exempted by the contract.

Breakage is not synonymous with yield maintenance. If the clause measures actual funding loss, obtain the lender's itemized, dated computation, identify the affected funding amount, remaining period, comparison rate/price, expenses, offsets and exclusions, and reconstruct each supported component. Match the trigger and day-count convention; reject duplicated premium, interest or hedge termination charges. Project Echo §2.1 illustrates actual-loss treatment for an off-payment-date event, not a universal formula. Missing lender funding evidence remains a transaction-specific evidentiary gap. If the actual clause instead supplies an equation, the Calculation owner must implement and independently check that equation before claiming that variant supported.

##### Reconcile the settlement cash, not only the premium

For repayment, reconcile `principal + ordinary/shortfall interest + applicable premium or top-up + documented fees/breakage + separate hedge settlement - eligible credits`. Add multiple charges only where the contract actually makes them cumulative. Identify existing reserves used, retained or returned; restricted or uncertain returns cannot fund a required wire. State the cash payer, recipient, due date and quote validity for every line.

Rebuild the lender/servicer quote from the same principal cutoff, dates, rate observations, compounding, rounding and inclusions. Explain every consequential difference in dollars and obtain the responsible party's resolution. A passing internal example does not override a loan document; an unexplained quote does not replace the internal method. Keep expired, indicative and final amounts distinct. Financing owns the decision and closing handoff; Calculation owns the reusable mathematics.

<a id="f-d18"></a>
### F-D18 — Covenant Days-to-Breach (Trend Extrapolation)

**Source:** calculation lines 2315–2363. **Findings:** KR09, KR21

**Retained source math — candidate specification, not validated code.**

```text
# Trailing slope — two-endpoint, per the F-D03 slope-companion mechanics, generalized to any
# covenant metric. Window = the metric's most recent 4 distinct monthly points (minimum-history
# floor per financial monitoring Rule 13, consistent with the F-D03 companion's 4-month floor / Rule IH-03).
# Slope is expressed per calendar day (actual days between the endpoint period_end_dates), so the
# output is a whole-day count with no month-length convention.
Metric_Slope_Per_Day  = (Metric_Latest − Metric_Earliest_In_Window)
                        ÷ Calendar_Days(period_end_earliest → period_end_latest)

# Linear extrapolation of the trailing slope to the covenant threshold:
#   floor covenants  (DSCR, occupancy, debt yield, reserve minimum): breach = metric falls to the floor
#   ceiling covenants (LTV): breach = metric rises to the ceiling
Days_to_Breach        = (Metric_Latest − Covenant_Floor)   ÷ |Metric_Slope_Per_Day|   # declining toward a floor
                        (Covenant_Ceiling − Metric_Latest) ÷ Metric_Slope_Per_Day     # rising toward a ceiling
Projected_Breach_Date = As_Of_Date + Days_to_Breach        # As_Of_Date = latest period_end_date
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| Trailing metric points (≥ 4 distinct monthly entries) | `kpi_actuals` (Phase-1 operator-entered bridge; Phase-2 GL normalization replaces the input, not the function) | `metric_value`, `period_end_date` per covenant metric |
| `Covenant_Floor` / `Covenant_Ceiling` | `covenant_thresholds` | governing threshold — active loan-family instrument, latest `effective_date` (document intake-extracted) |

**Review dependencies:** KR09, KR21. Do not bypass these by treating the retained code block as final.

**16 October technical contract under DI02-04, KR09/KR21.** Treat this as optional conditional time-to-threshold analysis, not a predicted default date, obligation deadline or automatic warning policy. Use a dated like-definition/like-period series and explicit chosen window; the source's4-point floor is historical, not a newly adopted universal rule. Missing/inconsistent series, structural changes or one-time anomalies may make extrapolation unsuitable. Preserve the underlying history and why any window/exclusion was selected. The two-endpoint slope can ignore intervening behavior, so inspect all included points and disclose that limitation. With a nonzero slope moving toward a relevant threshold, compute time from the latest actual observation to equality. Use actual dates and retain precision; do not truncate to create a false exact breach day. Equality, test frequency, grace/cure and default depend on the actual agreement. If already beyond the numerical threshold, show current shortfall; if flat or improving, show no finite crossing under this linear assumption, not no future risk. Do not fabricate infinity as a practical horizon or replace the actual test calendar. The forward debt/NOI scenarios remain primary where known changes explain the risk better. No new history minimum, alert cutoff or mandatory client KPI is adopted.

<a id="f-p01"></a>
### F-P01 — Portfolio RevPAU

**Source:** calculation lines 2403–2416. **Findings:** KR02. **Dependency update:** F-R06/F-R06b correction under K295.

```text
Portfolio_Rental_Income_Per_Total_Unit = Sum_Comparable_Net_Rental_Income / Sum_Comparable_Total_Units
Portfolio_Total_Income_Per_Total_Unit = Sum_Comparable_Total_Income / Sum_Comparable_Total_Units
```

Aggregate compatible numerators and denominators; do not average property percentages or per-unit values without the correct weights. Preserve rental-only versus total-income views and each included property's population, period, accounting basis and exclusions. Missing properties must not disappear from coverage. Mixed cash/accrual inputs or incompatible inventory-period definitions require a reviewed comparison basis or a qualified/unavailable aggregate. This dependency repair does not validate every property mapping or the portfolio engine. The historical formula remains in the original at the stated locator.

<a id="f-p02"></a>
### F-P02 — MOIC (Per Asset and Portfolio)

**15 October draft method under OR12-01/02 and IX12-01.** Establish asset/entity/investor scope and as-of date, ownership class, before/after-tax basis, fee treatment and actual dated equity flows. Gross property value is not residual investor equity. Reconcile value, debt payoff, supported sale/closing costs, other assets/liabilities and the actual ownership allocation; include cash or reserves once, not both in valuation/net assets and as an assumed distribution. Preserve unsettled liabilities and valuation uncertainty. A modeled equity deficit is visible; whether an investor is responsible for it depends on actual commitments/guaranties, not this arithmetic.

For a clearly defined positive contributed-equity basis:

```text
Realized_Distribution_Multiple = Actual_Distributions_To_Date / Actual_Contributions_To_Date
Total_MOIC_AsOf = (Actual_Distributions_To_Date + Supported_Remaining_Equity_Value_AsOf) / Actual_Contributions_To_Date
```

Separate the realized component from estimated residual value. At final liquidation, use actual net proceeds/distributions and zero remaining interest only when supported. Show outstanding amounts separately. Include actual additional contributions, but do not count every CapEx dollar as a new equity contribution if funded from operations/debt. Returned capital remains a distribution; do not also reduce cumulative contributed capital and inflate this defined multiple. Loan proceeds are not investment profit; only an actual investor distribution enters the return numerator, with remaining debt reflected in equity. Internal transfers within a portfolio perimeter are eliminated so the same cash is not a contribution/distribution twice.

Aggregate compatible scopes using summed distribution/residual/contribution dollars, not average asset MOICs. Investor-class results require actual allocation/waterfall terms and fees; property-level MOIC does not establish an LP's net return. Zero or unsupported contributions yield no defined multiple. No valuation cadence, cap-rate assumption or return target is adopted. Show underlying dollar totals alongside the ratio and distinguish modeled exit MOIC from current estimated MOIC. Optional after-tax comparisons remain adviser-supported under IX01-02A/02B.

**Earlier source comparison retained below.** Use the current scoped method above; historical candidate/revision notes do not override it.

**Source:** calculation lines 2417–2437. **Findings:** KR10

**Proposed correction — review and test before use.**

```text
Modeled_Property_Value = Annual_NOI / Cap_Rate_Decimal
Residual_Equity_Value = Property_Value - Debt_Payoff - Supported_Exit_Costs + Other_Net_Assets_Liabilities
MOIC = (Equity_Distributions_to_Date + Residual_Equity_Value) / Equity_Contributions_to_Date
# Preserve valuation basis/date and avoid double-counting cash or reserves already in residual value.
# This is a corrected draft identity; actual valuation and equity allocation still require review.
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Total_Cash_Returned` | `distribution_history` | Sum of all distributions paid to equity |
| `Current_Estimated_Value` | `deal_records` + operator input | `current_valuation` (operator updates quarterly or from appraisal) |
| `Total_Equity_Invested` | `deal_records` | `equity_invested_at_acquisition` + `cumulative_additional_equity` |

**Review dependencies:** KR10. Do not bypass these by treating the retained code block as final.

<a id="f-p03"></a>
### F-P03 — IRR (Per Asset and Portfolio)

**15 October draft dated-flow method under OR12-01/02 and IX12-01.** Use the same entity/investor perimeter and gross/net/tax basis as F-P02. Record each actual contribution as an investor outflow and each actual distribution as an inflow on its supported cash date; preserve commitment/notice dates separately. Aggregate same-date flows without losing their source details. For a current estimated return, add supported remaining equity once at the as-of date, explicitly unrealized. For a forward scenario, distinguish projected flows and terminal proceeds from actual historical flows. A terminal value already included in final sale proceeds is not added again.

The dated annualized rate solves:

```text
0 = sum(CashFlow_i / (1+r)^YearFraction_i)
```

Specify and expose the year-fraction/day-count convention and timing origin in the implementation contract; it must match the comparison engine/reference used for verification. Do not silently compare monthly IRR, simple return and dated annual IRR. Supported domain is r greater than minus100% for this fractional-time expression. Require both inflows and outflows and nonzero elapsed investment time for a meaningful finite dated return. Missing cash dates/value, all one-sign flows or same-day-only flows are unavailable/undefined, not a forced zero return.

Use a documented solver and convergence/residual tolerance, checked against independent expected cash flows. A solver guess or one successful root does not establish uniqueness. Multiple sign changes can create multiple valid roots; detect/report ambiguity or inability to establish uniqueness rather than selecting the most attractive result. Nonconvergence is an explicit unavailable result. Show cash-flow totals, elapsed period, realized/unrealized basis and MOIC even when IRR is unavailable. For a compatible portfolio, combine actual external dated flows and supported residuals, then solve; never average asset IRRs. No forecast probability, performance attribution or fee entitlement follows.

**Remaining build choice:** declare the actual date convention, numerical implementation, tolerances and ambiguous-root handling in the implementation specification and verify representative cases before relying on a result. That technical choice is not an owner return-policy decision and cannot change the underlying dated flows.

<a id="model-dated-returns"></a>

#### Proposed owner-receiving supplement: a bounded dated-return method

**Proposed numerical detail for the existing calculation owner; Actual/365 fixed and the numerical tolerances remain undecided proposals.** This fills a numerical specification choice within the existing formula identity. It does not change F-D05, select an owner hurdle, replace a partnership waterfall or authorize return reporting outside the engagement.

##### Convention and supported branch

For ordinary management analysis, recommend an explicitly named **Actual/365 fixed** dated-return convention, with `year_fraction = actual calendar-day difference from origin / 365`. This is a proposal, not an accepted universal convention; use an actual contract/reporting requirement where one applies. Microsoft documents a 365-day convention for Excel XIRR, so it offers a transparent comparison reference. It does not establish loan, preference or tax conventions. [Microsoft XIRR documentation](https://support.microsoft.com/en-us/excel/functions/xirr-function).

The existing owner should accept or amend this analytic convention before a dependent output represents it as standard. Store the convention beside the result. Date-only cash inputs remain date-only; choosing dates at midnight in a different time zone must not shift the calendar date. An annual-period IRR remains a separately labelled equal-period calculation.

Validate actual dates, finite amounts and common currency/basis. Aggregate cash on the same date while retaining original event links. Remove only net-zero dates from the root calculation, not from history. Keep actual and projected flows identified, including supported residual equity exactly once. A missing contribution/date or material unresolved allocation blocks the affected return; a cash-history subtotal can still be shown. No all-positive, all-negative, all-zero or same-day-only investment return is supplied.

A useful bounded branch covers flows with **one sign change: all negative net flows occur before all positive net flows**, with at least one of each and nonzero elapsed time. This includes staged contributions followed by distributions. It has a unique root under the stated dated equation; that mathematical property does not establish that the cash history is correct.

For this branch, let y = ln(1+r), where r is the annual return and r > −1. Select τ as the year fraction of the last negative net flow. Evaluate:

`F(y) = sum(C_i × exp[y × (τ − t_i)])`

This is the original discounted equation multiplied by a positive factor, so it has the same root. Negative terms at or before τ and positive terms after τ make F strictly decreasing. As y becomes very negative, later positive flows dominate; as y becomes very positive, the negative side dominates. This supplies a bracketed-root method without trusting one favorable guess.

##### Proposed numerical procedure

At any endpoint or midpoint, handle zero explicitly. If independent unrounded arithmetic establishes an exact root, including the zero-return identity, collapse both bounds to that root and verify the independent residual; the rate-bracket width is then zero. If only a rounded or scaled floating-point evaluation reports zero, refine precision and establish a reliable sign/error bound or explicitly report numerical indeterminacy. Do not silently keep the same bounds until the iteration limit, and do not treat underflow as an exact root.

1. Start with y bounds `−ln(2)` and `ln(2)`; these are numerical starting points, not acceptable investment-return bounds. Evaluate finite signs. Expand the needed bound away from zero by doubling until a positive lower-end and negative upper-end value bracket the root. Stop after 64 expansion attempts or an unsupported numerical range, with an explicit calculation-unavailable result. Never return the last attempted guess as the answer.
2. Evaluate with scale protection: subtract the largest exponent from all exponents in that evaluation before summing. The shared positive scaling preserves sign/root and reduces overflow risk. Use sufficiently precise arithmetic and stable summation; preserve original amounts for the final independent residual check. An underflow/overflow or nonfinite result that prevents reliable sign evaluation is a numerical failure, not evidence of no economic solution.
3. Bisect the bracket; positive midpoint F moves the lower bound, negative moves the upper. Preserve the bracket invariant. Convert using `r = exp(y) − 1` with a numerically stable equivalent where available.
4. For the proposed USD/cents checking branch, require both annual-rate bracket width ≤ `1e−10` and an independently recomputed unscaled discounted cash residual no greater than `max($0.005, 1e−10 × sum(abs(C_i)))`. These are proposed numerical tolerances, not financial materiality thresholds; currency precision and supported scale must be declared. Use a maximum of 256 bisections, then report nonconvergence if both checks are not met. Do not display more meaningful precision than source inputs support.
5. Return rate, convention, cash scope, actual/projected/residual basis, convergence evidence, cash totals and compatible multiple. Retain the independently expected simple cases below and a separate comparison implementation. Agreement with XIRR alone does not validate the input history or the mathematical branch.

For any other sign pattern, do not label a single root as a unique investment return. Preserve the full series and NPV at disclosed decision-relevant discount rates, together with compatible cash totals/MOIC and the reason IRR is unavailable or ambiguous. A more general engine may report found candidate roots, but it must identify whether completeness/uniqueness has been established. Root finding from several guesses is not that proof. Do not hide a later required contribution by treating it as a fee outside the series just to enter the supported branch.

Contractual IRR waterfalls retain F-FA01 and their actual event, class, priority and future/residual conventions. [The partnership contribution's event-date fixed-hurdle method](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/2026-11-16-topic-completion/partnerships/PARTNERSHIP-CASES-AND-CALCULATIONS.md#case-4--a-restricted-event-date-irr-hurdle-can-be-solved-directly) is a different restricted calculation. Keep it rather than converting this investment-return solver into a general multi-class allocation engine.

##### Independent expected cases

| Case | Inputs and stated convention | Expected behavior |
|---|---|---|
| Ordinary dated investment | −$100,000 on 1 January 2026; +$10,000 on 1 January 2027; +$110,000 on 1 January 2028. Actual/365; intervals each 365 days. | **10%**. Independent substitution: −100,000 + 10,000/1.1 + 110,000/1.1² = 0. |
| Staged contributions | −$50,000 on 1 January 2026; −$55,000 on 1 January 2027; +$121,000 on 1 January 2028. Same convention. | **10%**. At terminal date: −50,000×1.1² − 55,000×1.1 + 121,000 = 0. |
| Exact zero and endpoint roots | −$100 then +$100 exactly 365 days later; separately −$100 then +$200 at 365 days. | **0%** and **100%**, respectively. The zero midpoint/endpoint path must finish with the independently established root rather than stall. |
| Negative return | −$100 on 1 January 2026, +$90 on 1 January 2027. | **−10%**, not zero or an unavailable loss merely because the answer is negative. |
| Same-day/no opposite sign | −$100 and +$110 on the same date; or only −$100 at one date and −$10 later. | No meaningful finite dated investment return. Report amounts and reason. |
| Multiple roots | Equal-year −$100, +$230, −$132. | **10% and 20% both solve** the equation. Outside the one-sign-change branch; no unique reported IRR. |
| Missing terminal value | Actual paid-in $100,000 and distributions $30,000; residual value unknown. | Realized cash history remains available. Do not invent zero residual or claim total as-of return. Reuse the partnership source's available DPI/unavailable RVPI/TVPI distinction. |
| Changed date/leap period | −$100 on 1 January 2028; +$110 on 1 January 2029: 366 actual days under Actual/365. | `r = 1.1^(365/366) − 1` = **9.971358593414124%**, from the closed-form two-flow equation. Do not force the period to one year and report 10%. Preserve the former result and independently test the implementation's date routine. |

The analytic choice is useful because F-P03 currently leaves date convention, numerical implementation and tolerances unresolved. The simpler alternative is a qualified existing financial engine with a documented convention and independently checked supported inputs/branches. Prefer that if it already meets the requirement; do not build a custom solver merely because this contract exists. Waiting leaves builders to choose hidden conventions. A contractual/reporting requirement, verified existing engine or reviewer finding that these limits do not fit actual use would change the recommendation. The measures owner decides the technical specification; Matthew retains consequential reporting/meaning decisions and the actual client retains investment choices.



**Earlier source comparison retained below.** Use the current scoped method above; historical candidate/revision notes do not override it.

**Source:** calculation lines 2438–2460. **Findings:** KR17

**Revision required — original algorithm removed from current execution guidance.**

- KR17: Use dated equity flows and supported residual value; preserve realized/projected and gross/net bases. Specify nonconvergence/multiple roots. Correct a ceiling to MIN where that scenario is approved. Reconcile attribution components plus residual, separate market/owner/PM drivers, and avoid causal claims without evidence.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Review dependencies:** KR17. Do not bypass these by treating the retained code block as final.

<a id="f-p04"></a>
### F-P04 — Portfolio DSCR Risk Distribution

**15 October technical contract under COVERAGE-VIEWS-R01, DI02 and PF-01–03.** Keep property rows with income numerator, period, actual debt-service dollars, amortizing comparison dollars and separately defined lender test. Group only compatible bases; do not average property DSCRs to represent portfolio coverage. For a comparable management view, aggregate coverage = sum(eligible income) / sum(positive applicable debt-service amounts). Display contributing/excluded properties and missing income/payment inputs; zero-debt properties have no individual DSCR and must not silently improve a financed-property ratio. Any broader portfolio-income view including debt-free assets is separately scoped/labeled and is not a cross-collateral covenant.

Show actual IO/payment coverage and amortizing coverage in separate columns/distributions; preserve each property's exact lender threshold and covenant period separately. A management band is not a breach determination. Use explicitly agreed nonoverlapping display bands only; the old1.25/1.35/1.50 universal labels are not installed. Until bands are chosen, sorted property results, actual covenant cushion, missing-data status and counts of confirmed breaches/unknown tests provide a usable view. Percentage counts state the full population and unknown bucket, rather than excluding unknowns to suggest health. Loan-balance/unit-weighted exposure, if shown, uses its own stated denominator and is not a count percentage. No new recurring cadence or threshold follows.

**Earlier source comparison retained below; current technical contract above supersedes incompatible source defaults. Implementation and actual-source tests remain open.**

**Source:** calculation lines 2461–2481. **Findings:** Shared input, period, threshold and verification rules apply.

**Revision required — original algorithm removed from current execution guidance.**


The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

<a id="f-p05"></a>
### F-P05 — Yield on Cost

**15 October technical comparison contract under KR05/KR17 and the approved investment-case workflow.** Yield on cost = supported annual NOI on the declared basis / positive total investment cost on the same project/property scope, times100. State whether the numerator is actual trailing, annualized selected-period, or projected stabilized NOI. Stabilized is a supported operating/model assumption, not established merely by a label. Show the NOI dollars and cost bridge; retain forecast and actual outcomes separately.

For the source acquisition-plus-improvement view, reconcile acquisition price, applicable closing costs and invested capital once; disclose financing/carrying and other included/excluded costs. Do not infer total cost from loan balance, equity or accounting depreciation. A forward stabilized-on-completion view uses expected total completion cost, including committed and remaining scope, rather than only spend to date. Show that denominator separately from historical cost. Match a project's incremental return to incremental NOI and incremental all-in project cost; do not substitute whole-property yield. Missing total basis or incomplete remaining cost prevents an unqualified result. Do not silently use T3 annualized NOI as stabilized forecast or impose the historical95% occupancy cap. A specifically approved ceiling would use MIN, not MAX. No service expansion, new underwriting assumption or guaranteed return follows.

**Earlier source comparison retained below; current technical contract above supersedes incompatible source defaults. Implementation and actual-source tests remain open.**

**Source:** calculation lines 2482–2519. **Findings:** KR05, KR17

**Revision required — original algorithm removed from current execution guidance.**

- KR05: Separate actual reported performance, exact executed-loan covenant test, and explicitly labeled underwriting/stress scenarios. Capture contract numerator, period, debt service, debt scope, adjustments and amendments. Keep legacy defaults in the comparison record until applicable policy is approved; never infer a contractual floor or legal obligation from them.
- KR17: Use dated equity flows and supported residual value; preserve realized/projected and gross/net bases. Specify nonconvergence/multiple roots. Correct a ceiling to MIN where that scenario is approved. Reconcile attribution components plus residual, separate market/owner/PM drivers, and avoid causal claims without evidence.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Acquisition_Cost` | `deal_records` | `acquisition_price` |
| `Cumulative_CapEx_Invested` | `deal_records` | `cumulative_capex_invested` (updated by F-C03) |
| `Closing_Costs_at_Acquisition` | `deal_records` | `acquisition_closing_costs` |
| `Stabilized_NOI` | `deal_records` | `stabilized_noi` (operator-designated) or computed T-3M annualized |

**Review dependencies:** KR05, KR17. Do not bypass these by treating the retained code block as final.

<a id="f-p06"></a>
### F-P06 — Implied Cap Rate

**16 October technical contract under IX02 and current F-D14.** Divide supported annual NOI by positive supported gross property value and express the result as percent. Show income period/basis and valuation date/source/basis; do not mix equity NAV with gross property value. Negative income can be displayed as a negative income-to-value result with explanation, not a normal positive market cap-rate comparable; zero/missing/nonpositive value prevents a meaningful ratio. If the value itself was computed as the same NOI divided by an assumed cap rate, this ratio merely returns the assumption and is not independent market validation. Keep appraisal, supplied price, asking price and modeled scenarios distinct. Different income/property scope or timing qualifies comparisons; no new cap-rate assumption or valuation promise follows.


**Source:** calculation lines 2520–2544. **Findings:** Shared input, period, threshold and verification rules apply.

**Retained source math — candidate specification, not validated code.**

```text
Implied_Cap_Rate = NOI_T12 ÷ Current_Property_Value × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `NOI_T12` | Computed via F-D01 path | Trailing 12-month NOI |
| `Current_Property_Value` | `deal_records` | `current_valuation` (same source as F-D09 LTV) |

<a id="f-p07"></a>
### F-P07 — Cash flow after debt service and stated reserves (historical alias: CFADS)

**16 October technical contract under K571, CASH, DI02/DI04 and F-C05/F-C06.** Use the stated NOI, eligible actual debt-service payments and applicable reserve contributions for one matched period and scope. Do not substitute current balance × current rate for historical debt service without labeling it an estimate; actual principal/interest and contractual adjustments remain explicit. Avoid subtracting reserves already deducted in the selected starting income/flow or counting the same obligation twice. Preserve statement accounting basis and reconcile cash-timing differences where presenting cash. This bridge is an analytical after-debt-and-stated-reserves flow, not the bank balance, automatically distributable funds, or complete operating cash generated if capital/other cash items are missing. Reuse F-D05 and the usable-cash bridge for their separate questions; show major deductions and unresolved source treatment. Preserve the historical alias only in provenance so it does not imply a before-debt-service metric. No new capital/distribution authority.


**Source:** calculation lines 2545–2570. **Findings:** KR07

**Proposed correction — review and test before use.**

```text
Cash_Flow_After_Debt_Service = NOI_for_Period - Debt_Service_for_Same_Period - Stated_Reserve_Contributions_for_Same_Period
# Analytical period flow, not current usable cash or permission to distribute.
# Source alias CFADS is retained in provenance; the EnVero label spells out AFTER debt service.
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `NOI` | F-E01 | Period NOI |
| `Annual_Replacement_Reserve_Contribution` | F-C05 | Reserve deduction (NOI→NCF) |
| `Annual_Debt_Service` | F-D01 IO-branch | IO: balance × rate; amortizing: `loan_schedules.annual_pni` |

**Dependency clarification — K571:** This analytical flow is not automatically F-D05 operating cash generated: agreed capital deductions and cash-basis reconciliation may still be needed. Reuse the same supported schedule and avoid double deduction.

**Review dependencies:** KR07. Do not bypass these by treating the retained code block as final.

<a id="f-p08"></a>
### F-P08 — Preferred Return Coverage

**15 October technical contract under KR07/KR12 and the existing waterfall/liquidity workflows.** Show cash flow after debt service and stated reserves, preferred return accrued for the matching period, and amounts contractually payable as separate facts. Determine preferred accrual from confirmed agreement terms: eligible dated capital, rate, day/period convention, compounding, prior unpaid balances and any participation/ordering rules. The simple capital times annual rate times months/12 example is valid only when those exact simple terms apply. Do not supply a default preferred rate, confuse capital accounts with contributed cash, or treat all accrued preference as currently due.

For positive supported current-period preferred accrual, operations coverage = matching period cash flow after debt service and stated reserves / that accrual; label it as accrual coverage. If the concern is a due payout, show the confirmed payable amount and separate payout coverage. Carry-forward unpaid preference and reserves/capital funding appear in a bridge and are not operating earnings. Zero obligation is not applicable; unknown terms are unavailable. A shortfall is a funding/decision issue, not proof of legal default without agreement review. Distribution eligibility, usable cash and actual release remain governed by cash/mandate controls; no accounting, tax or legal term is decided here.

**Earlier source comparison retained below; current technical contract above supersedes incompatible source defaults. Implementation and actual-source tests remain open.**

**Source:** calculation lines 2571–2595. **Findings:** KR07, KR12

**Revision required — original algorithm removed from current execution guidance.**

- KR07: Use the unambiguous name Cash flow after debt service and stated reserves for this measure. Match periods. Keep source alias CFADS for traceability only. Route distributions through K246–K250 usable-cash, restrictions, receipts, obligations and buffer checks; period cash flow is not bank liquidity or release approval.
- KR12: Retain the entire optional fund capability set. No default supplies a missing legal/economic term. Separate bank cash, investment balances, book/tax capital, preference memorandum and valuation. Record confirmed agreement terms, fund/property ledger mapping and qualified accounting/tax/legal review. Model examples only; no funds movement or filings.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `CFADS_for_period` | F-P07 | Distributable cash for the period |
| `LP_Equity_Basis` | `deal_records` / LP records | LP invested equity basis |
| `Preferred_Return_Rate` | `deal_records` / LPA | Contractual pref rate (e.g., 8%) |

**Review dependencies:** KR07, KR12. Do not bypass these by treating the retained code block as final.

<a id="f-p09"></a>
### F-P09 — GP/LP Distribution Coverage Ratio

**15 October technical contract under KR07/KR12 and FUND/cash controls.** Separate a proposed distribution, an authorized distribution, a contractual payment obligation and a paid amount. Forecast coverage uses reconciled available cash at the actual payment date after restrictions, due obligations, accepted buffers and other committed distributions. Start from either a dated usable-cash balance with subsequent forecast flows or a reconciled beginning balance plus period flows; never add a beginning reserve again to an ending balance that already includes it. Show operating cash generated, released eligible reserves and any capital/refinancing proceeds separately.

For a positive supported distribution amount under review, coverage = available eligible cash / that same amount. Show cash dollars, proposed/authorized/due amount, surplus/shortfall and timing. Negative available cash remains a shortfall, not zero; zero distribution gives no ratio. An investor schedule alone does not prove a current legal obligation or authorization. A period-level ratio cannot conceal an earlier payment-date cash shortage. Reconcile investor/property/entity shares under the actual agreement; no double-counting of cash transfers or repeated distributions. Unknown reserve eligibility, rights or outstanding commitments qualify the result and require the existing follow-up. This analysis does not authorize a transfer or classify EnVero as the payer.

**Earlier source comparison retained below; current technical contract above supersedes incompatible source defaults. Implementation and actual-source tests remain open.**

**Source:** calculation lines 2596–2620. **Findings:** KR07

**Revision required — original algorithm removed from current execution guidance.**

- KR07: Use the unambiguous name Cash flow after debt service and stated reserves for this measure. Match periods. Keep source alias CFADS for traceability only. Route distributions through K246–K250 usable-cash, restrictions, receipts, obligations and buffer checks; period cash flow is not bank liquidity or release approval.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `CFADS` | F-P07 | Period distributable cash |
| `Required_LP_Distribution_Payments` | `distribution_history` / LP schedule | Scheduled LP distribution for the period |
| `Beginning_Distributable_Cash_Reserve` | `deal_records` | Operator-elected distributable reserve, if any |

**Review dependencies:** KR07. Do not bypass these by treating the retained code block as final.

<a id="f-p10"></a>
### F-P10 — LP Equity Multiple Bridge / Attribution

**15 October draft reconciliation method under OR12-03/04 and IX12-02/03.** Compare the same asset/entity/investor basis at entry and current/exit, preserving approved plan changes, net distributions/contributions, actual financing and transaction costs, and supported residual value. First reconcile the change in gross property value to debt and other net assets/liabilities, then to the relevant equity allocation. Show spending and capital contributions separately; financed CapEx is not automatically a new investor contribution and CapEx dollars do not themselves establish added value.

For the simple annual NOI / cap-rate valuation model only, use this disclosed sequential decomposition (NOI change first at entry cap rate, then cap-rate movement at current NOI):

```text
Entry_Value = Entry_Annual_NOI / Entry_Cap_Rate_Decimal
Current_Value = Current_Annual_NOI / Current_Cap_Rate_Decimal
NOI_Component = (Current_Annual_NOI - Entry_Annual_NOI) / Entry_Cap_Rate_Decimal
Cap_Rate_Component = Current_Annual_NOI * (1/Current_Cap_Rate_Decimal - 1/Entry_Cap_Rate_Decimal)
Value_Change = NOI_Component + Cap_Rate_Component
```

Require positive, supported cap rates and compatible NOI. Different decomposition order assigns the interaction differently; disclose this method rather than presenting the components as uniquely causal. If appraisals/transaction values use another valuation method, reconcile that difference as a separate supported component/residual instead of forcing the cap-rate identity. Debt paydown, new borrowing, reserves/cash, fees/costs, ownership dilution and distributions must bridge once to equity. Do not allocate an unexplained residual to AM or PM performance.

Bridge supported NOI changes from nonoverlapping income/expense categories first. Distinguish market movement, owner decisions/funding, PM/AM execution, timing, accounting corrections and implementation costs. An observed improvement or modeled value increase is not causal proof or a realized gain. A rent improvement and its resulting NOI/value effect are successive views of the same change, not three additive benefits. Where contributed-equity denominators change, recompute each multiple and reconcile dollar values/flows; do not treat the ratio difference as a fixed-denominator attribution. This method does not calculate a performance fee or authorize a claim to verified savings. Keep the main owner explanation concise with evidence and optional detailed bridge.

**Earlier source comparison retained below.** Use the current scoped method above; historical candidate/revision notes do not override it.

**Source:** calculation lines 2621–2651. **Findings:** KR10, KR17

**Revision required — original algorithm removed from current execution guidance.**

- KR10: For the cap-rate model use annual NOI divided by cap rate expressed as a decimal. Reconcile gross asset value to supported residual equity value with debt, costs and other assets/liabilities. MOIC uses distributions plus residual equity over contributed equity; realized and projected components remain separate.
- KR17: Use dated equity flows and supported residual value; preserve realized/projected and gross/net bases. Specify nonconvergence/multiple roots. Correct a ceiling to MIN where that scenario is approved. Reconcile attribution components plus residual, separate market/owner/PM drivers, and avoid causal claims without evidence.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| Entry / current NOI | F-E01 path | Acquisition NOI and current NOI |
| Entry / current cap rate | `deal_records` / `submarket_market_data` | Entry cap rate, current cap-rate mark |
| `Cumulative_CapEx_Invested` | `deal_records` | Value-add CapEx |
| `Total_Equity_Invested` | `deal_records` | Equity basis (per F-P02) |

**Review dependencies:** KR10, KR17. Do not bypass these by treating the retained code block as final.

<a id="f-p11"></a>
### F-P11 — LP Cumulative Unpaid Preferred Balance

**16 October connection to existing F-FA02 / OR06.** Reuse the agreement-specific preferred-return event schedule; do not create a second accrual model. Reconcile supported opening unpaid preference plus eligible current accrual and authorized corrections minus distributions actually allocated to preference, through a pinned date for the same investor/class/entity. Show each dollar amount. Total distributions are not all preference payments. Rates, accrual base, dates, compounding, priority and entitlement come from the reviewed agreement; a formula does not supply missing terms. Preserve unpaid preference as the separate memorandum already required by F-FA02, rather than automatically adding it to book/tax capital or treating it as payable bank cash. A negative/unexplained residual needs reconciliation rather than automatic zero-clamping. This completes the summary-view connection; actual fund data and independent fixtures remain under SPEC-FUND-AGREEMENT-01.


**Source:** calculation lines 2652–2663. **Findings:** KR12

**Retained source math — candidate specification, not validated code.**

```text
Cumulative_Unpaid_Pref = Σ(Accrued_Pref_each_period) − Σ(Pref_Distributions_paid_to_date)
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**Review dependencies:** KR12. Do not bypass these by treating the retained code block as final.

<a id="f-p12"></a>
### F-P12 — Waterfall / Promote Position Tracker

**16 October connection to existing F-FA01/F-FA02/F-FA06 / OR06.** Reuse the same reviewed, versioned waterfall and event history. Show each applicable tier's actual conditions, amounts allocated and remaining supported requirement at the selected date/scenario. The historical sequence below is illustrative only; no universal return-of-capital/pref/catch-up ordering is adopted. One current tier may be insufficient across investor classes or deal-level waterfalls. For a timing-sensitive IRR hurdle, distance to the next tier depends on the assumed distribution date and cash-flow history; label the modeled date/scenario or leave a dollar distance undetermined. Do not state a fixed amount unsupported by that model. Keep actual amounts paid, proposed allocations, accrued preference and possible clawback distinct. This view neither authorizes payment nor proves legal interpretation or full-model correctness. Reuse OR06 boundary tests and the actual-agreement input gap.


**Source:** calculation lines 2664–2677. **Findings:** KR12

**Retained source math — candidate specification, not validated code.**

```text
For each waterfall tier (return-of-capital → pref → catch-up → promote splits):
  tier_status = SATISFIED | IN_PROGRESS | NOT_REACHED
Current_Tier and Distance_to_Next_Tier ($) derived from cumulative distributions vs. LPA hurdles.
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**Review dependencies:** KR12. Do not bypass these by treating the retained code block as final.

<a id="f-p13"></a>
### F-P13 — Capital Call vs. Distribution Ratio

**16 October connection to OR05 / OR13 and F-FA04.** Display capital calls issued, cash contributions actually received, unpaid/cancelled/revised calls and actual distributions as distinct dollar histories with the same entity/investor scope and date range. The legacy ratio answers calls issued versus distributions paid; it does not measure cash funded, investor return, liquidity or performance. If useful, calculate supported eligible calls issued / actual distributions paid using a positive matched denominator and label it as a multiple. If showing funded contributions / distributions instead, label it separately and use actual receipts; do not silently substitute them for calls. Keep zero distributions visible as dollars with no defined multiple, not infinity; missing history is not zero. Do not cancel calls merely because a distribution occurred, or include proposed distributions as cash paid. Actual agreement treatment and OR05 reconciliation govern revised/cancelled calls. This is a view of existing records, not a new capital-call procedure or authority.


**Source:** calculation lines 2678–2689. **Findings:** KR12

**Retained source math — candidate specification, not validated code.**

```text
Capital_Call_vs_Distribution = Cumulative_Capital_Called ÷ Cumulative_Distributions_Paid
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**Review dependencies:** KR12. Do not bypass these by treating the retained code block as final.

<a id="f-p14"></a>
### F-P14 — LP Reporting Package Completeness Rate

**16 October reporting-method clarification under OR04 / OR08.** Determine the actual applicable deliverable obligations, audience, required content and due dates from the selected engagement, reviewed agreements/side letters and owner instructions. Use that obligation set once; changes or approved waivers retain their history. Report completeness (required deliverables supplied at required scope) separately from on-time delivery (applicable due obligations supplied at required scope by their actual deadline). Keep due, not yet due, delivered late, incomplete, missing and delivery-unconfirmed items visible. Do not treat all historic or future obligations as this period's denominator, count a partial package as complete, or drop overdue items merely to improve a percentage. Show numerator/denominator counts and the actual missing/late items; no applicable obligations means not applicable, unknown obligation set prevents an unqualified100%. Reuse the existing calendar and investor-report record. The source formula below combines completeness with timeliness and must be labeled accordingly if displayed. No universal investor checklist, new due date or release authority is adopted.


**Source:** calculation lines 2690–2701. **Findings:** Shared input, period, threshold and verification rules apply.

**Retained source math — candidate specification, not validated code.**

```text
LP_Reporting_Completeness = Required_LP_Deliverables_Met_On_Time ÷ Total_Required_LP_Deliverables × 100
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

<a id="f-p15"></a>
### F-P15 — Underwriting Variance Analysis

**15 October technical comparison contract under IX12-01–04 and KR17.** Preserve the original approved investment case and compare it with actual results and separately with the latest approved forecast; do not rewrite original assumptions to erase variances. Align asset/entity/ownership, period, annualization, cost and rent bases. Show source/model versions and population changes. For dollars, show actual, comparison amount and signed difference with favorable/unfavorable meaning appropriate to that metric. A zero comparison has no percentage. For negative NOI comparisons reuse the approved explicit smaller/larger-loss presentation; do not imply a negative percentage necessarily means worse performance.

For occupancy, yields and return rates, show percentage-point changes rather than automatically dividing percentage rates by one another. Compare realized IRR only with matched dated flows and a consistent investment horizon; projected residual values remain projected, not realized. Use F-P03 for return validity and F-P10 for supported attribution, documented order/interactions and residual. Do not claim a unique causal IRR decomposition from an arithmetic bridge. Underwriting input changes, market movement, owner choices and PM/AM execution stay distinct. Reconcile material costs/fees/taxes on the selected gross/net basis. Missing original model or cash-flow history prevents only the unsupported comparison, not other supported analysis.

**Earlier source comparison retained below; current technical contract above supersedes incompatible source defaults. Implementation and actual-source tests remain open.**

**Source:** calculation lines 2702–2716. **Findings:** KR17

**Revision required — original algorithm removed from current execution guidance.**

- KR17: Use dated equity flows and supported residual value; preserve realized/projected and gross/net bases. Specify nonconvergence/multiple roots. Correct a ceiling to MIN where that scenario is approved. Reconcile attribution components plus residual, separate market/owner/PM drivers, and avoid causal claims without evidence.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**Review dependencies:** KR17. Do not bypass these by treating the retained code block as final.

<a id="f-p16"></a>
### F-P16 — Portfolio Debt Maturity Ladder

**Current draft method — 15 October technical gap closure.** DI06-01 requires one unique loan record with underlying properties/collateral, current balance/date, contractual maturity, extension options and their conditions, notice/exercise deadlines and responsible person. Group by the actual maturity date; show possible extension dates separately until exercise and conditions are verified. Preserve exact dates beside calendar-year buckets, and highlight the approved 18-month preparation window. Near-term notices may precede maturity and must remain visible.

Sum each unique loan's current outstanding balance once in the maturity bucket. Label this exposure separately from projected principal at maturity, balloon/payoff and associated costs. A loan covering multiple properties is not duplicated in portfolio totals; property allocations reconcile to the loan. Unknown maturity/balance stays in an unresolved bucket with coverage disclosed, not omitted or treated as zero. A verified extension changes the current ladder with prior versions retained.

If useful, a balance-weighted rate is sum(balance times comparable rate) / sum(eligible balances), with the basis/date and excluded or missing exposure visible. Do not present this as an effective all-in financing cost. For a combined coverage view, divide the sum of nonoverlapping compatible eligible income by the sum of corresponding positive debt service over the same period. Do not average property DSCRs or combine inconsistent lender definitions. If comparable coverage cannot be established, show loan-level ratios only. A portfolio ratio never overrides an individual loan breach. The ladder feeds readiness/cash cases; it does not activate separately scoped financing execution.

**Preserved earlier source comparison — not additional current instructions.** The historical candidate below remains for traceability; use the current method above where it qualifies or replaces that candidate.

**Source:** calculation lines 2717–2729. **Findings:** Shared input, period, threshold and verification rules apply.

**Retained source math — candidate specification, not validated code.**

```text
For each forward year bucket: Σ(Outstanding_Balance) of loans maturing in that year,
  with weighted-avg rate and weighted-avg DSCR (Version C) of the maturing cohort.
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

<a id="f-p17"></a>
### F-P17 — Portfolio Same-Store NOI Growth

**16 October portfolio connection.** Consume F-R07's identical frozen comparison-property list, source versions and compatible periods/bases on both sides. Sum those supported NOI dollars first, then apply K570. Show each property's contribution and excluded/missing scope; a valid positive portfolio baseline does not make each property's negative-baseline percentage meaningful. Do not average percentages or swap an incomplete current pool against a full prior total. Independently reconcile the pool totals to the underlying property figures; no new same-store policy or automatic acquisition/renovation exclusion is adopted.


**Source:** calculation lines 2730–2742. **Findings:** KR21. **Current presentation ruling:** K570.

**Approved reporting convention; detailed source mapping and implementation remain to be verified.**

```text
Current_Comparable_NOI = sum supported current NOI over the disclosed same comparison pool
Prior_Comparable_NOI = sum supported prior NOI over that same comparison pool
Portfolio_NOI_Dollar_Change = Current_Comparable_NOI - Prior_Comparable_NOI
If Prior_Comparable_NOI > 0 and the comparison is supported:
    Portfolio_SS_NOI_Growth_Percent = Portfolio_NOI_Dollar_Change / Prior_Comparable_NOI * 100
If supported Prior_Comparable_NOI <= 0:
    Portfolio_SS_NOI_Growth_Percent = not meaningful
If required evidence is missing or incompatible:
    affected result = unavailable; any supported subset must be labeled with its coverage
```

Show the two totals, dollar change and direction, with included/excluded properties and periods. Calculate from totals; do not average property growth percentages. Positive portfolio prior NOI can support a portfolio percentage even if one included property has negative NOI; that property's own percentage remains not meaningful under F-R07. Missing values must never silently become zero.

**Review dependencies:** KR21. K570 replaces the historical absolute-denominator expression. Cohort normalization, detailed source contracts and implementation/tests remain open; no source growth target is adopted.

<a id="f-v01"></a>
### F-V01 — Contract Renewal Proximity

**Source:** calculation lines 2747–2769. **Findings:** KR20

**Retained source math — candidate specification, not validated code.**

```text
Days_to_Expiration = Contract_End_Date − Today
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Contract_End_Date` | `structured_records` | document intake extracted `contract_expiration_date` |
| `Contract_Annual_Value` | `structured_records` | document intake extracted `annual_contract_value` |

**Review dependencies:** KR20. Do not bypass these by treating the retained code block as final.

**16 October current technical contract under SEL-02/07/08 and KR20.** Keep days until supported contract end, days until an earlier notice/option/action deadline and practical preparation lead time as separate fields in the existing obligations calendar. Calculate date differences against a pinned as-of date using the actual contract's required date/time, calendar and notice/service terms; do not equate a contract's end date with its last safe action date. A deadline today is zero days away; a negative difference is overdue, not absent. Automatic renewal, amendments, termination options, actual notice delivery and counterparty acknowledgment retain their sources. An unresolved term or missing operative amendment creates a specific question, not an assumed anniversary or grace period. Prioritize according to actual consequence and scope, without the old blanket annual-value filter. AI extracts and drafts; authorized humans decide and send notices. Existing annual review cadence and actual earlier obligations remain unchanged.

<a id="f-v02"></a>
### F-V02 — Vendor Billing Compliance Rate

**Source:** calculation lines 2770–2793. **Findings:** KR20

**Retained source math — candidate specification, not validated code.**

```text
Billing_Compliance_Rate = (Invoices_at_Contracted_Rate ÷ Total_Invoices_Received) × 100
Billing_Variance = Invoiced_Amount − Contracted_Amount_for_Scope
Billing_Variance_pct = Billing_Variance ÷ Contracted_Amount_for_Scope × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Invoiced_Amount` | `vendor_invoices` | `invoice_total` |
| `Contracted_Amount` | `vendor_contracts` + `work_order_scope` | `contracted_rate × scope_units` |
| Approved change orders | `vendor_change_orders` | `status = 'approved'` |

**Review dependencies:** KR20. Do not bypass these by treating the retained code block as final.

**16 October current technical contract under FEE-01–05, SEL-03/05 and KR20.** PM owns routine invoice/AP controls; EnVero performs the approved targeted secondary review. For each selected invoice, compute the supported amount from effective contract rates, actual eligible quantities/scope/period, approved changes, applicable taxes/fees and allocations, retaining uncertainty. Signed variance = invoiced amount minus supported contractual amount. Show dollars and a percentage only when the comparison base is supported and meaningful; zero base has no defined percentage. A negative expected amount/credit requires an explained signed comparison rather than an unexplained percentage.

Do not divide reviewed compliant invoices by all invoices received and imply universal checking. If a rate is useful, label it checked-sample billing conformity: number of distinct adequately checked invoices whose material requirements match divided by all distinct adequately checked invoices in that same stated sample. Show checked, mismatched, uncheckable and not-reviewed counts separately, including selection basis and limits. A missing contract is uncheckable, not compliant; it must remain visible even though excluded from the computable rate. If none are adequately checked, show no ratio. Record the monetary variance and material unresolved exceptions alongside any count-based rate. No newly invented rounding tolerance, mandatory whole-invoice audit or payment gate follows. Repeated exports do not create new invoices, and credit/reversal links must prevent duplicate recoveries.

<a id="f-v03"></a>
### F-V03 — PM Report Delivery Cycle Time

**Source:** calculation lines 2794–2819. **Findings:** KR06, KR20

**Retained source math — candidate specification, not validated code.**

```text
CycleTime_BizDays = business_days_between(Period_End_Date, Package_Delivery_Timestamp)
  [count business days only — exclude weekends and US federal holidays;
   measure to DELIVERY (package received), not to books-closed]
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Period_End_Date` | reporting calendar | period close date |
| `Package_Delivery_Timestamp` | `pm_reporting` | timestamp the PM package was received |
| Holiday calendar | platform config | US federal holidays for the business-day count |

**Review dependencies:** KR06, KR20. Do not bypass these by treating the retained code block as final.

**16 October current technical contract under SC03-01–05, PM-01/02 and KR06/KR20.** Retain financial reporting period end, actual packet/document receipt timestamps, completeness status and later revision receipts separately. Receipt is not interpretation, books closure or owner-report delivery. Calculate elapsed calendar time from period end to the evidenced receipt; any business-day variant needs the actual agreed calendar, timezone and endpoint/cutoff convention. The historical US-federal-holiday assumption is not a universal client requirement. If a business-day convention is unspecified, show actual dates/calendar elapsed time and keep contractual timeliness undetermined rather than inventing a pass/fail deadline.

For staggered packages, show first receipt and when the agreed required input set became complete, together with missing items and their receipt history. Do not use the earliest attachment to imply the full package arrived, nor erase useful earlier receipt by calling every file late. Compare the specific delivery obligation to its actual due date and scope; later corrections retain their own timestamps and impact. Unknown receipt time is unknown, not file-modification time. An incomplete package qualifies affected work while supported analysis continues. No new universal PM delivery SLA, per-file chase or automated external sending is introduced.

<a id="f-l01"></a>
### F-L01 — Open Regulatory Violation Count

**16 October technical contract under TC06 and KR19.** Track distinct supported obligations/violations by responsible authority, property, actual notice/reference, issue, dates and status. Multiple documents or follow-ups on one issue do not create separate violations; one notice containing distinct obligations may need linked items. Distinguish alleged/reported concern, formal notice, correction in progress and closure supported by the required evidence/authority. Age = pinned as-of date minus supported identification date; show actual cure, appeal, filing and other action deadlines separately rather than infer them from age. Unknown dates/status remain unknown. Retain reopened matters and explain any count change; a PM assertion or closed internal ticket alone does not establish regulatory closure. Use existing calendar/cases and material AM oversight, not a new routine site-audit programme. No legal grace period or permission to defer urgent conditions is created.


**Source:** calculation lines 2824–2842. **Findings:** KR19

**Retained source math — candidate specification, not validated code.**

```text
Days_Outstanding = Today − Violation_Identified_Date
```

**Review dependencies:** KR19. Do not bypass these by treating the retained code block as final.

<a id="f-l02"></a>
### F-L02 — License & Permit Expiration Proximity

**Source:** calculation lines 2843–2861. **Findings:** KR19

**Retained source math — candidate specification, not validated code.**

```text
Days_to_Expiration = License_Expiration_Date − Today
```

**Review dependencies:** KR19. Do not bypass these by treating the retained code block as final.

**16 October current technical contract under TC06-01–05 and KR19.** Use the property-specific obligation and actual supported permit/license validity and renewal/action dates, with entity/site/scope, operative version and pinned as-of date. Days to expiration is a calendar date difference; a prior application, inspection or renewal deadline is separately tracked under its actual rules. Submitted, issued, rejected, conditionally valid, expired and unknown are distinct. An application receipt is not an issued permit; do not assume a grace period or continued validity during renewal. Conflicting validity dates or uncertain applicability are referred to the responsible PM/qualified person while the possible obligation remains visible. Use the existing calendar/case and proportionate proof; no new legal deadline, blanket certification, duplicated dashboard or automatic filing.

<a id="f-l03"></a>
### F-L03 — LIHTC Compliance Rate

**16 October scoped source gate under K657 / KR19.** Retain this source metric as a possible programme-specific view, not a general compliance certificate. The two checks in the historical expression cannot establish all applicable requirements. Current treatment depends on the actual programme, governing agreements, qualified rule interpretation, required unit population and evidence/observation period. Preserve unknown/unreviewed units and obligations separately; no compliant classification from missing evidence, an averaged percentage or a satisfied pair of fields. Different or overlapping programmes, including partial-affordability MFTE, must not be collapsed into a generic LIHTC definition. The detailed work remains in SERVICE-AFFORDABLE-DETAIL, including its approved depth, AH-01–AH-14 agenda, actual obligations and return trigger. No programme is implemented, removed or universally included by this reference check. PM/administrator and qualified advisers retain actual duties; do not infer legal compliance or enrollment authority from a metric.


**Source:** calculation lines 2862–2874. **Findings:** KR19

**Retained source math — candidate specification, not validated code.**

```text
LIHTC_Compliance_Rate = Compliant_Restricted_Units ÷ Required_Restricted_Units × 100
  [unit is compliant when tenant income certification + restricted rent both within LURA limits]
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**Review dependencies:** KR19. Do not bypass these by treating the retained code block as final.

<a id="f-l04"></a>
### F-L04 — Insurance Adequacy & Renewal Calendar

**16 October technical contract under DI09, K681 and KR19.** The limit/replacement-cost screen requires compatible insured property, valuation basis, period and applicable limit (including any aggregate/shared limit or sublimit affecting the comparison). It cannot establish coverage adequacy or imply every loss is insured. Keep applicable perils, exclusions, deductibles, coinsurance/valuation conditions, business-interruption and actual lender requirements in the existing qualified review; do not invent universal limits. Track actual expiration and earlier preparation, submission, notice and binding milestones so renewal is completed months ahead where the agreed programme permits; a days-to-expiry number alone is not the work plan. Pending quote, bound cover and issued policy are distinct, with effective dates and evidence. Use the existing agreed renewal lead time and mandate; no new universal deadline or automatic binding. Vendor insurance remains SEL04 and its approved operating approach, with amounts/endorsements still open; do not satisfy a property-lender check with a vendor certificate.


**Source:** calculation lines 2875–2888. **Findings:** KR19

**Proposed correction — review and test before use.**

```text
Coverage_Limit_Screen = Relevant_Policy_Limit / Supported_Replacement_Cost_on_Comparable_Basis
Days_to_Renewal = Policy_Expiration_Date - As_Of_Date
# A passing limit screen does not establish insurance adequacy.
# Review perils, exclusions, deductibles, sublimits, conditions, lender terms and specialist advice.
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**Review dependencies:** KR19. Do not bypass these by treating the retained code block as final.

<a id="f-m01"></a>
### F-M01 — Comp Set Rent Premium / Discount

**Source:** calculation lines 2893–2914. **Findings:** Shared input, period, threshold and verification rules apply.

**Historical source math — use the scoped technical clarification below; retained for comparison, not independent execution guidance.**

```text
Comp_Premium_Discount = Asset_Avg_Effective_Asking_Rent_by_UnitType − Comp_Set_Avg_Effective_Asking_Rent_by_UnitType
Premium_Discount_pct = Comp_Premium_Discount ÷ Comp_Set_Avg_Effective_Asking_Rent_by_UnitType × 100
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Asset_Avg_Effective_Asking_Rent` | `rent_roll` | Average `asking_rent − (concession_value ÷ lease_term)` by unit type |
| `Comp_Set_Avg_Effective_Asking_Rent` | `submarket_comps` | Average asking rent for top 3 comps by unit type |

**15 October technical clarification under G1 and K393–K400/K610.**

Reuse the existing dated market brief and flexible three-to-five comp selection. Compare relevant unit types, condition, size, location, amenities, lease term, rent definition and included charges. Show material differences and source age. A rent roll is not assumed to contain asking rents; use the actual supported asking-rent source, and keep executed, in-place and collected rent views distinct. Advertised availability does not establish market occupancy.

For compatible subject and benchmark monthly rent measures, dollar difference = subject value − benchmark; relative difference = dollar difference / positive benchmark ×100. State whether the benchmark is a median or mean, the property/unit/quote weighting, eligible observations and exclusions. No default top-three selection, radius or age band is adopted. Do not allow many listings at one comp to silently give it more weight than another; property-level comparisons remain visible. If a pooled benchmark is not defensible, show the individual comps and limitations instead.

An advertised concession supports an advertised effective-rent scenario only when its actual term, eligibility and application are known. Use F-R03/M03; unknown concessions are not zero. A percentage premium alone does not establish overpricing or prescribe an automatic rent change. Discuss achieved economics, occupancy, collections, supply and PM context under G1. Actual comp field mapping, aggregation convention and representative tests remain open; this does not create a new universal client target.

<a id="f-m02"></a>
### F-M02 — Submarket Absorption Rate vs. New Supply

**Source:** calculation lines 2915–2930. **Findings:** KR14

**Proposed correction — review and test before use.**

```text
Net_Absorption = Occupied_Units_End - Occupied_Units_Start
# Reconcile changes to the covered geographic/property universe separately.
Absorption_to_Deliveries = Net_Absorption / Units_Delivered_in_Same_Period
# Do not add delivered units again to occupied-unit change.
# If deliveries are zero, retain absolute absorption; ratio is not applicable.
```

**Review dependencies:** KR14. Do not bypass these by treating the retained code block as final.

**15 October technical clarification — consistent market universe and evidence dates.**

Net absorption is the change in occupied units over the stated period in a consistently defined geographic/property universe, with additions, removals and boundary changes explicitly reconciled. Newly delivered in-scope units entering the physical inventory are distinguished from adding an already occupied existing property to the survey. Do not treat sample expansion as leasing demand or add delivered units a second time to occupied-unit change. If a source vendor reports absorption using a different documented method, preserve that definition and reconcile differences rather than relabel it silently.

Absorption-to-deliveries = supported net absorption / units actually delivered in the same covered period when deliveries are positive. It is a market indicator, not the lease-up percentage of those newly delivered units. It may be negative or exceed100%; retain that meaning. With zero deliveries, show absolute absorption and no ratio; missing delivery evidence is unknown rather than zero. Gross leases signed, move-ins, net occupancy change and building delivery are different series.

The named-project pipeline retains stage, expected units/mix, expected dates, sources and confidence; approved, under construction, delivered and occupied are distinct. Keep original and revised forecasts. Annual supply baseline, quarterly reuse and material-change/lease-up updates follow K399/G1; no new monthly study, fixed radius or8-unit trigger. Source universe and dated-field reconciliation remain to bind and test.

<a id="f-m03"></a>
### F-M03 — Competitive Concession Spread

**Source:** calculation lines 2931–2943. **Findings:** KR03

**Historical source math — use the scoped technical clarification below; retained for comparison, not independent execution guidance.**

```text
Competitive_Concession_Spread = Subject_Concession_Depth_pct − CompSet_Avg_Concession_Depth_pct
  Concession_Depth_pct = Concession_Value ÷ (Face_Rent × Lease_Term_Months) × 100
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**Review dependencies:** KR03. Do not bypass these by treating the retained code block as final.

**15 October technical clarification — concession comparison on compatible full-term schedules.**

Use supported full-term scheduled base rent before rent concessions as the denominator, and actual qualifying rent-concession value counted once as the numerator. For a constant rent/known term this reduces to concession / (monthly rent×term months); stepped rents require their actual schedule. Show dollars and lease term as well as concession-depth percentage. A reduced refundable deposit is not lost rent; non-rent incentives and waived fees remain separate values rather than being silently included as rent concessions.

Competitive spread between two compatible concession-depth percentages is expressed in percentage points, not relative percentage change. State subject and comp dates, eligibility, unit/lease populations and aggregation method. Advertised offers are not executed concessions or collected cash. Unknown conditions or already-net quoted rent require clarification to prevent double deduction. A percentage spread is context for the existing strategy discussion, not an automatic policy or approval trigger. Full-term equivalence, partial periods and source binding remain to verify.

<a id="f-m04"></a>
### F-M04 — Net-Effective Rent Comp Delta

**Source:** calculation lines 2944–2956. **Findings:** Shared input, period, threshold and verification rules apply.

**Historical source math — use the scoped technical clarification below; retained for comparison, not independent execution guidance.**

```text
NER_Comp_Delta = Subject_NER_by_UnitType − CompSet_NER_by_UnitType
NER_Comp_Delta_pct = NER_Comp_Delta ÷ CompSet_NER_by_UnitType × 100
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**15 October technical clarification — reuse F-M01 comparison and F-R03 economics.**

Use the same supported subject/comp unit-type population, date, lease-term convention and rent basis defined in F-M01. NER dollar delta = subject analytical NER − comparable benchmark NER; percentage delta uses a positive supported benchmark denominator. Use actual schedules and known rent concessions once. An advertised effective-rent scenario must be labeled as such and not presented as achieved NER.

Do not create a second independent comp-selection or concession calculation merely to populate this view. The existing market brief owns selection and dated evidence; F-R03/G2 owns the schedule calculation. Preserve comp-level values, meaningful differences, missing terms and the chosen aggregation convention. Current physical occupancy, economic occupancy and lease economics remain distinct. No universal premium target or automatic strategy change follows; actual field mapping and normal/missing/contradictory cases remain open.

<a id="f-g01"></a>
### F-G01 — Energy Use Intensity (EUI)

**16 October scoped source gate under K660 / KR15.** Use only within actual applicable PM-led energy-reporting oversight or a separately selected analytical assignment. Do not create a routine EnVero energy report from this retained formula. Identify the required measure and basis (including site versus source energy), complete measurement period, fuels/meters, covered building/area and exclusions. Convert units using the applicable verified convention, retain original consumption units/values and provenance, and reconcile duplicated or omitted meters. Energy cost dollars are not consumption. A few seasonal months multiplied by12 are not verified annual consumption; incomplete periods require the applicable supported estimation method and explicit qualification or no annual result. Supported floor area must describe the same building scope, with positive denominator. Keep raw intensity, normalized/estimated measures and programme submissions distinct. Actual requirements, definitions, qualified preparation and completion evidence come through the existing PM/case/calendar process; no filing authority, conversion factor, programme or efficiency claim is adopted here.


**Source:** calculation lines 2963–2975. **Findings:** KR15

**Retained source math — candidate specification, not validated code.**

```text
EUI = Total_Annual_Energy_Consumption_kBtu ÷ Total_Gross_Building_Area_sqft
  [convert electricity (kWh) and gas (therms) to kBtu, sum, annualize]
```

**Input availability:** supporting source-specific documents/data are required. Do not assume the historical standard package makes this metric available. See the exact input gate in the preserved entry.

**Review dependencies:** KR15. Do not bypass these by treating the retained code block as final.

<a id="f-s01"></a>
### F-S01 — Worst-Case Scenario DSCR

**15 October draft model contract under K627/K630 and CARD-ASSET-SCENARIOS-001.** Choose the question before solving: operating NOI break-even, cash break-even after debt/reserves/capital, or a specified covenant threshold. Those are different outputs. Use one dated monthly schedule across a stated horizon and a matched property/unit population. Preserve reported baseline and separate scenario assumptions. Gross face rent, vacant unit-months, concessions, credit loss and ancillary income must be nonoverlapping; do not subtract vacancy or losses from an already net source subtotal a second time. Fixed and occupancy-sensitive expenses, debt payments, required reserve funding and scheduled capital cash use their supported timing. Avoid counting a capital payment again when the selected cash starting point already deducts it. Draws/contributions are financing, not rental performance.

For each scenario, derive collected/collection-adjusted operating revenue under its explicit basis, expenses, NOI, actual debt service and selected cash uses. A cash scenario must bridge material accounting-to-cash timing differences instead of calling accrual NOI cash. Separately recalculate each actual covenant with its own eligible inputs. Use F-D01/F-D11 for current versus amortizing coverage and F-S02 for rate/reset exposure. Show individual sensitivities and selected combined scenarios, reflecting documented relationships without asserting unsupported correlations or probabilities. Stabilized and lease-up assumptions differ; scenario severities remain property-specific, not new universal thresholds.

**Solution behavior:** identify the variable being solved, fixed assumptions, feasible range and target. Recalculate the whole model while varying that input; check the resulting cash or covenant residual against a disclosed numerical tolerance appropriate to source precision. Discontinuities, multiple solutions, missing inputs or no feasible solution must be reported. Do not force an impossible occupancy into0–100%, silently extrapolate unknown rents, or treat nonpositive revenue/contribution as normal profitable capacity. Actual occupancy uses whole units/dated unit-months; a theoretical fractional threshold is labeled and a feasible whole-unit requirement checked separately. A result over100% means not achievable by occupancy alone under these assumptions. No worst-possible-outcome claim, predicted likelihood, automatic pricing change or execution authority follows.

**Concise output:** baseline, selected downside and break-even point; changed assumptions; NOI/cash, both applicable coverage views and funding gap; supported action/decision with optional detail. If a scenario changes a valuation rather than operating cash, show the cap-rate/value/refinance effect separately. Source, period, population and sensitivity limits remain accessible.

**Naming qualification:** F-S01 is a selected downside scenario, not an asserted worst case. The historical heading/ID remain for link continuity; do not repeat that label as a guaranteed extremum in client output.

**Source:** calculation lines 3278–3319. **Findings:** KR05, KR08

**Revision required — original algorithm removed from current execution guidance.**

- KR05: Separate actual reported performance, exact executed-loan covenant test, and explicitly labeled underwriting/stress scenarios. Capture contract numerator, period, debt service, debt scope, adjustments and amendments. Keep legacy defaults in the comparison record until applicable policy is approved; never infer a contractual floor or legal obligation from them.
- KR08: Use a consistent period; select cash break-even or covenant break-even explicitly; account for the chosen expense/ancillary/credit-loss/reserve model. Draft occupancy math includes ×12 when rent is monthly. Stress models require period labels and debt-cap/floor mechanics. Do not call one illustrative stress case the worst possible outcome.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Review dependencies:** KR05, KR08. Do not bypass these by treating the retained code block as final.

<a id="f-s02"></a>
### F-S02 — Rate Scenario DSCR (Floating-Rate Assets Only)

**Current draft method — 15 October technical gap closure.** DI02-04 and DI06-04 require dated baseline and property-relevant shocks, identified as changes to an index or to the all-in rate. Do not adopt the source's fixed shock list as mandatory policy. Obtain index/spread, floors, caps, reset/payment dates, balance/amortization and hedge terms/expiry. Apply the actual contract order and definitions. A cap on an index is not automatically a cap on the all-in rate; an external cap contract's proceeds, timing, limits and counterparty exposure are separate cash flows unless the relevant covenant expressly nets them.

For each actual test or clearly labeled scenario period, build the dated debt-service schedule. Use F-D11's positive-payment branch only when its constant-rate, level-payment assumptions fit. Annual IO service = balance times annual all-in rate is only a full-year constant-balance/rate illustration; actual day-count, resets, partial periods, conversion to amortization and balance changes use the applicable schedule. Fixed-rate current debt is not shocked as if floating; a future refinancing comparison is a separate scenario. Do not assume an expiring hedge or conditional extension continues.

```text
Scenario_DSCR = Matched_Eligible_Income / Scenario_Eligible_Debt_Service
```

Require a positive denominator and matching income/test period. First isolate rate changes at unchanged income; separately show any combined income/expense changes with explicit assumptions. Present changed coverage, debt-service dollars, cash/funding implications and any linked sizing effect without double counting. Missing terms produce a provisional scenario or a specific request, not an unqualified protected/pass result. Retain actual contractual results separately from estimates. No executed loan, hedge, authority or market rate is created by this specification.

<a id="model-debt-events"></a>

#### Proposed owner-receiving supplement: debt events, draw limits and funded interest

**Proposed numerical detail for the existing calculation owner; no adoption or implementation is established by placement here.** Retain F-D11's existing annuity formula and F-D17/F-S03's instrument-specific payoff ownership. This addition covers financial scheduling, not loan drafting or accounting capitalization. Its shared scheduling branches apply only when their actual instrument conditions hold; F-S02's floating-rate stress scope remains unchanged.

##### Represent the instrument before calculating

Required inputs are the actual opening principal and accrued-interest state, currency, effective document version, funded and undrawn commitment, permitted draw purposes and conditions, advance/repayment dates, rates/index/floors/reset dates, accrual basis and day count, payment dates, amortization/IO changes, maturity, fees, reserve/hedge treatment and relevant caps. An indication or proposed extension is a scenario version; it cannot replace the effective debt schedule.

Maintain separate principal, accrued unpaid interest, capitalized interest, fees, restricted cash and undrawn availability. An undrawn commitment is not a bank asset, and accrued interest is not automatically added to principal. Classify a preferred-equity instrument from its actual rights through qualified owners; its economic priority alone does not turn it into loan principal.

Split the interval at each material advance, principal payment, rate reset, payment, capitalization, conversion or maturity event. Define event ordering and endpoints from the instrument. For the supported simple daily-accrual branch, with constant interest-bearing balance B and annual decimal rate r within each segment:

`interest accrued in segment = B × r × contractual year fraction`

Sum unrounded segments, then round using the instrument's convention. Actual/360, Actual/365 and specific 30/360 conventions are different functions, not interchangeable names. Do not supply an unspecified convention. For a compound, negative-rate, payment-in-kind, unusual arrears or other unsupported branch, define its actual event algorithm and expected cases before producing a final schedule. The existing constant-rate monthly annuity is valid only within F-D11's stated conditions.

Reconcile each period:

`closing principal = opening principal + principal advances + interest/fees actually permitted to capitalize − principal repayments − principal payoff`

`closing accrued unpaid interest = opening accrued unpaid interest + current accrual + supported corrections − interest paid − interest transferred to principal`

An unexplained residual is a failed reconciliation. Current principal cash service, interest cash, fees, reserve deposits and maturity balloon feed the cash schedule separately; do not use the principal roll-forward to invent payment dates. Scheduled principal greater than the remaining balance requires the actual payoff/adjustment rule, not a negative ending loan. Determine the denominator from eligible debt service in the matched reporting or test period, not solely from the ending principal balance. If that period has no eligible debt service after payoff, report no ratio and the supported reason, distinguishing “not applicable/no debt service” from missing evidence. If the period includes service before payoff, retain it; include or exclude the payoff balloon according to the actual contractual test or disclosed analytical measure.

For a floating loan, apply the actual index observation/reset, margin and floor order. Existing F-S02 keeps external hedge receipts separate from loan coupons. Receive hedge payments from their qualified contract schedule on their own dates; do not both reduce the coupon and add the same hedge receipt. Fixed current debt stays fixed under a market-rate stress; a future takeout is a separate loan/scenario.

##### Limit a draw without inventing funds

First calculate the supported amount eligible under the actual contract: work/cost population, approved changes, retention, prior payments/draws, borrower equity contribution and documentation conditions. Retention under a construction contract and lender holdbacks need not be identical. The capital method supplies earned/eligible work; the lender terms supply what can be financed. Already-reimbursed costs cannot support another draw.

Where the contract truly imposes independent simple dollar ceilings, drawable amount is the nonnegative minimum of eligible unpaid/reimbursable funding, remaining commitment, applicable category cap and other supported available caps. A missing cap or unknown condition is unknown, not infinity or zero. Apply nonlinear borrowing-base, equity-first, advance-rate or cross-condition rules in their actual order instead of forcing them into that simple minimum. Preserve the result as calculated eligible, requested, approved or received. Only the actual or explicitly assumed receipt at its date enters the corresponding cash scenario.

A cumulative advance-limit branch, when stipulated, calculates `new permitted draw = max(0, approved cumulative financed-cost entitlement − prior advances charged to that entitlement)`, then applies remaining applicable limits. It is not `advance percentage × this month's invoice` when earlier excess, retention or equity requirements affect entitlement. Show any unfinanced cost and date; do not silently reduce the contractor's actual payment obligation to match lender availability.

##### Capitalized interest must balance with its funding

Distinguish interest paid from existing restricted cash, a new debt advance paying interest, and interest added to principal without cash moving. The last creates no operating receipt. Where a lender directly pays a contractor or interest bill, retain matched financing/use entries for sources/uses while identifying that cash never entered the operating bank account.

For a specifically supported branch in which advances occur at the beginning of a period and interest capitalizes only at its end, no within-period interest accrues on that newly capitalized amount. Calculate interest on the opening principal plus the dated base advances. Check whether it fits the remaining commitment/category limit. If it does not, show the permitted financed amount and remaining cash obligation or unresolved default treatment. Do not add debt above a cap to make the schedule balance, or assume the lender extends the cap.

If actual terms make interest on an interest-funded advance accrue within the same period, represent its actual funding date. A linear circular branch may be solved only when its meaning is supported: for `I = k × (B + D + wI)`, `I = k(B+D)/(1−kw)` requires a supported period rate k, interest-funding timing weight w, positive denominator, actual permission and adequate commitment. An arbitrary half-period weight is not a contract. Nonlinear or undefined mechanics remain a specific missing method requiring lender/accounting/counsel clarification, not an iterative spreadsheet left to converge to an unexplained number.

##### Synthetic checks

1. **Changing daily balance:** USD 1,000,000 at day 0; USD 200,000 advanced at the start of day 10; USD 100,000 principal paid at the start of day 20; period ends at day 30. Stipulate 6% simple Actual/360, start included/end excluded, and interest paid at day 30. Accrual is `1,000,000×.06×10/360 + 1,200,000×.06×10/360 + 1,100,000×.06×10/360 = $5,500`. Closing principal is **$1,100,000**. Opening balance times a whole month's rate would understate interest; closing balance times the full month happens to equal $5,500 here but is not a valid general method. Move the draw to day 15 to expose that coincidence: accrual becomes **$5,333.33**, while the closing balance remains unchanged.
2. **Interest financed at period end:** opening principal $1,000,000; $100,000 base draw at period start; stipulated simple period rate 1%; no principal repayment. Interest is **$11,000**. If permitted in full, closing principal is **$1,111,000**. No operating cash income is created. If only $105,000 total further borrowing is permitted and the base draw consumes $100,000, just **$5,000** remains for interest; **$6,000** needs another actual permitted cash source or remains unpaid under its actual treatment. The capped financed-principal result is **$1,105,000**, not $1,111,000. An unknown right to capitalize blocks the capitalized branch; it does not block calculating supported accrued interest.
3. **Ordinary versus failed draw:** a supported $80,000 project payment is due on day 5, and a $60,000 reimbursement can arrive only after verified payment. Opening accessible project cash is $30,000. Payment requires a **$50,000 bridge before day 5**, even if the later reimbursement would leave $10,000 after repayment of the bridge. A denied reimbursement increases the continuing funded need; an approved but unreceived draw does not repair the day-5 gap. This is a conditional cash illustration, not authority to borrow.
4. **Invalid/changed input:** an unknown reset index/date leaves affected floating interest conditional; fixed debt remains calculable. A supported correction to a draw date reopens interest, reserves, cash low, covenant input where relevant and takeout balance. Preserve the earlier output and changed reliance.

The analyst reconciles the result to a lender schedule/statement or independent expected case, including differences in fees and rounding. The financing owner resolves source discrepancies; qualified specialists settle interpretation. Payment, borrowing, certification and external communication retain actual authority. Recommend the event approach when changing balances, draws or resets are consequential. A supplied reconciled lender schedule is the credible simpler alternative; it can be reused if it covers the required scenario, but cannot answer a changed hypothetical merely by copying its total.

OCC's current CRE handbook discusses construction draw controls and interest reserves, including the risk that reserves conceal weak repayment capacity. This supports checking progress, remaining funds and timing; it does not determine a borrower's contractual calculation or authorize interest capitalization. Its scope is US bank supervision. [OCC CRE Lending Handbook, version 2.0](https://www.occ.gov/publications-and-resources/publications/comptrollers-handbook/files/commercial-real-estate-lending/pub-ch-commercial-real-estate.pdf).


**Preserved earlier source comparison — not additional current instructions.** The historical candidate below remains for traceability; use the current method above where it qualifies or replaces that candidate.

**Source:** calculation lines 3320–3361. **Findings:** KR05, KR08

**Retained source math — candidate specification, not validated code.**

```text
For each scenario (+50bps, +100bps, +150bps, +200bps above current rate):
  IF io_period_active = TRUE:
    Scenario_Annual_Debt_Service = Outstanding_Loan_Balance × (Current_Interest_Rate + Scenario_Increase)
    Scenario_DSCR = NOI_T12 ÷ Scenario_Annual_Debt_Service
```

```text
For each scenario (+50bps, +100bps, +150bps, +200bps above current rate):
  IF io_period_active = FALSE:
    Scenario_Monthly_Payment = PMT(
      rate   = (Current_Interest_Rate + Scenario_Increase) / 12,
      nper   = Remaining_Amortization_Months,
      pv     = Outstanding_Loan_Balance
    )
    Scenario_Annual_Debt_Service = Scenario_Monthly_Payment × 12
    Scenario_DSCR = NOI_T12 ÷ Scenario_Annual_Debt_Service
```

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Field |
|---|---|---|
| `Current_Interest_Rate` | `structured_records` | document intake extracted `current_interest_rate` |
| `Outstanding_Loan_Balance` | `structured_records` or `loan_schedules` | `current_outstanding_balance` |
| `Remaining_Amortization_Months` | `loan_schedules` | `remaining_amort_months` |
| `io_period_active` | `structured_records` | `io_period_active` (boolean) |
| `NOI_T12` | Computed via F-D01 | Trailing 12-month NOI |

**Review dependencies:** KR05, KR08. Do not bypass these by treating the retained code block as final.


<a id="hedge-cash-schedules"></a>
#### F-S02 supplement — calculate loan and hedge cash on their actual schedules

**Proposed method detail for substantive review.**

Record the loan and hedge separately: currency, payer and recipient, notional or principal schedule, covered interval, index and fixing convention, reset dates, cap strike or fixed rate, loan margin and floor, day count, interval endpoints, expiry, payment dates, premium, fees and assignment or retention conditions. An overnight compounded index, monthly average and term fixing are different inputs. Do not substitute one merely because all use the same index family name.

For the stipulated simple cap branch, with nonnegative covered notional `N`, observed or explicitly assumed contractual index `I`, strike `K` and nonnegative contractual year fraction `a`:

```text
cap receipt = N × max(I − K, 0) × a
```

Use finite valid inputs and the rate domain the contract actually permits. This is a cash-payoff formula for that specified period, not an option-pricing model. A different payoff definition, observation structure, collar or averaging rule requires its actual formula. Missing fixing evidence does not produce a zero receipt.

For a stipulated pay-fixed, receive-floating swap:

```text
floating receipt = N_float × I × a_float
fixed payment = N_fixed × F × a_fixed
net receipt = floating receipt − fixed payment
```

A negative net receipt is a payment; do not truncate it at zero. Only when notionals, intervals, day counts and settlement rights match may the expression be reduced to `N × (I − F) × a`. If the legs settle on different dates or cannot be netted, retain both gross dated cash events. A swap's notional is a calculation base, not a principal contribution or a loan reduction. [CFTC, Swaps Report Data Dictionary](https://www.cftc.gov/MarketReports/SwapsReports/DataDictionary/index.htm)

Keep due, expected, received, retained and unknown amounts distinct. Loan debt service remains due under the loan even when a separate cap receipt is expected. The cited Fannie Mae cap FAQ illustrates this distinction and payment in arrears; its 2023 edition does not establish current provider, reserve or transaction eligibility terms. [Fannie Mae, Multifamily Interest Rate Cap FAQs](https://multifamily.fanniemae.com/media/document/pdf/multifamily-interest-rate-cap-faqs)

The following fictional cases stipulate 30/360 accrual for a 30-day period; that is an input, not a default.

| Case | Independent expected calculation | Funding implication |
| --- | --- | --- |
| $1,000,000 loan, 7% index, 2% margin, no floor; $800,000 cap with a 5% strike | Loan interest = $1,000,000 × 9% / 12 = $7,500. Cap receipt = $800,000 × 2% / 12 = $1,333.333333… . Eventual net cost before premium/fees is $6,166.666667… . | The $200,000 not covered by the cap remains exposed. If loan interest is due on day 30 and the cap pays on day 35, day-30 funding need is $7,500, not $6,166.67. |
| $1,000,000 loan, 3% index, 4% index floor, 2% margin; $800,000 swap pays fixed 5% and receives the same unfloored 3% index | Loan interest = $1,000,000 × (4% + 2%) / 12 = $5,000. Swap net receipt = $800,000 × (3% − 5%) / 12 = −$1,333.333333… . Combined payment is $6,333.333333… . | The loan floor and partial hedge prevent treating the whole loan as simply fixed at the swap rate plus margin. |
| Cap index equals its strike | The stipulated payoff is zero. | This differs from an unknown index, an expired cap or an unconfirmed renewal, none of which establishes protection. |

Retain sufficient precision before the contract's cash rounding point. A premium, reserve deposit, replacement cap or termination payment is a separate dated use or receipt. Do not reduce the loan coupon for a cap and then count the same cap receipt again. A deterministic assumed rate path supplies scenario cash; it is not the market value of the hedge or the expected option value. Use a qualified current quote for replacement or termination where appropriate, and reconcile its currency, date, fees, collateral and cash timing to the model. No trade or payment authority follows from the calculation.

<a id="f-s03"></a>
### F-S03 — Defeasance / Prepayment Cost Estimate

**16 October technical contract under DI06 and F-D17.** Reuse one instrument-specific prepayment/defeasance analysis and dated source/quote record. The historical named provider/API input list is provenance, not an approved integration, provider contract or instruction to contact a service. Determine whether the loan actually permits/requires defeasance, yield maintenance, a step-down or another mechanism; these are not interchangeable. A specialist estimate requires actual instrument terms, eligible payment schedule and date, prescribed rate/security assumptions and identified fees. Generic SOFR/Treasury data alone does not establish the required security basket or payoff. Label estimate versus dated firm/servicer quote, validity and outstanding terms. Link the result once into net proceeds and alternatives to avoid double deductions. Unsupported contractual mechanics require qualified input; do not execute an invented generic formula. Actual sourcing/negotiation/closing and R112 practice development remain separately gated.


**Source:** calculation lines 3362–3380. **Findings:** Shared input, period, threshold and verification rules apply.

**Retained source math — candidate specification, not validated code.**

```text
Inputs to Chatham Service:
  - Remaining loan payment schedule (from document intake loan_schedule extraction)
  - Current SOFR/Treasury curve (from FRED API)
  - Payoff date (operator-configured)

Output from Chatham:
  - Defeasance_Cost_Estimate (dollar amount)
  - Yield_Maintenance_Cost_Estimate (if applicable)
```


<a id="defeasance-collateral-cash"></a>
#### F-S03 supplement — verify a supplied defeasance basket and its funding need

**Proposed method detail for substantive review.**

This branch checks a candidate basket supplied under the actual transaction requirements. It does not select or trade securities, optimize a basket, certify legal eligibility, or establish that defeasance is permitted.

Obtain the required obligation amounts and dates; eligible instruments; qualified candidate quantities, prices and cash-payment schedules; permitted initial cash and reinvestment assumptions; reserves, fees and remaining borrower obligations. Separate legal or lender eligibility from mathematical cash sufficiency.

For each required date:

```text
basket receipts_t = sum[quantity_j × cash paid per security_j at date t]
eligible cash after payment_t = eligible cash before receipts_t
                                + permitted receipts_t
                                − required obligation_t
                                − other permitted uses_t
```

Carry only cash the terms permit to remain available. Apply any required reserve. Cash must be sufficient on every due date, not merely in total at the end. A receipt after an obligation's due date cannot fund that obligation without a separately permitted and funded bridge. Unknown reinvestment income is not free funding.

The new funding requirement is:

```text
sum[quantity_j × all-in purchase price_j]
+ nonoverlapping transaction fees and other required initial uses
− eligible existing collateral cash
```

Initialize the later obligation-date cash ledger with only the eligible cash remaining after purchases, fees and required reserves. Existing cash used to reduce new funding cannot also remain as opening cash for later obligations. If the net initial requirement is negative, report excess existing cash subject to its actual restrictions; do not create negative borrowing or automatically distributable proceeds. Reconcile clean prices, accrued security interest and all-in purchase prices so interest is not charged twice. Keep currency and settlement dates compatible. If the loan remains outstanding and the collateral funds its continuing scheduled payments, do not also insert an ordinary principal payoff for that same branch. Separately include borrower payments and obligations outside the basket where actually required.

For a fictional permitted basket, required payments are $6,000 on date 1 and $106,000 on date 2. Two eligible zero-coupon instruments each pay $1 at the corresponding date. Their all-in prices are $0.98 and $0.94. Quantities of 6,000 and 106,000 cost $5,880 and $99,640: $105,520 in total. Add $2,000 of nonoverlapping transaction fees and subtract $5,000 of eligible existing cash. New funding is $102,520. The scheduled receipts exactly meet the two obligations.

If the first instrument instead pays one day after date 1, this basket fails the dated sufficiency check despite identical total receipts and purchase cost. A specialist must confirm actual instrument eligibility, settlement, permitted cash use and transaction requirements. Reuse a qualified basket and cost certificate when adequate, while independently reconciling its dated cash and financing interface.

<a id="defeasance-obligation-and-collateral-method"></a>
#### F-S03 completion — build the obligations and construct supported collateral

**Proposed method detail for substantive review.** Defeasance replaces specified loan collateral with qualifying financial collateral while the debt continues under its terms. A portfolio with enough aggregate cash is not necessarily timely, eligible, purchasable or legally sufficient. The method below constructs and verifies a candidate using a qualified instrument universe; specialists retain eligibility, securities execution, certification and legal determinations.

##### Reconstruct the exact debt obligations

First establish that defeasance is available on the proposed date. Obtain the controlling documents and amendments, securitization/assignment dates where relevant, required notice, lockout end, settlement rules, full or partial eligibility and the contract's required terminal payment date. Fannie's [2026 fixed-rate defeasance disclosure](https://capitalmarkets.fanniemae.com/media/26576/display), pp. 58–60, describes collateral substitution, a continuing loan and successor-borrower arrangements. Its stated terms do not establish eligibility for a different loan or borrower.

Tie the opening unpaid balance to the servicer's ledger, then rebuild each remaining required payment from the debt schedule. For an amortizing period, calculate interest under the actual rate, day count and date adjustments; principal is the scheduled payment less interest, subject to the actual contract. Update the balance, then include the required terminal balance at maturity or the other expressly specified date. For interest-only periods, retain principal until the contractual change or balloon. A future open window does not automatically move the defeasance balloon forward.

Check that opening principal equals scheduled principal reductions plus the terminal balance, after any expressly required adjustments. Reconcile accrued interest at settlement and the first collateral-funded payment so neither is omitted or funded twice. For partial defeasance, derive the allocated obligations and retained loan from the actual release provisions; do not scale the entire schedule by an arbitrary percentage. Keep unchanged debt terms separate from any approved modification.

The required ledger identifies each cash obligation, payee, currency, available-funds deadline, reserve requirement and whether same-day receipts are legally and operationally usable. A coupon received after a morning debt deadline cannot support that morning payment merely because both share a calendar date. Include applicable servicing, successor-borrower and account charges at their actual payment dates or in separately identified funding; do not hide them in an unexplained cushion.

##### Construct an exact-date portfolio from eligible candidates

The specialist or authorized source identifies eligible securities, CUSIPs, settlement availability, cash-flow dates, unit payments, purchasable lot sizes and firm or indicative all-in purchase prices. Confirm whether accrued security interest is already in the quoted price. Exclude callable, indexed or contingent receipts unless the actual terms permit them and the matching method explicitly supports their cash uncertainty.

Treasury [STRIPS guidance](https://www.treasurydirect.gov/marketable-securities/strips/) explains separately traded single-payment principal and coupon components and $100 face-value multiples. That establishes instrument mechanics, not acceptance by a particular loan. Purchases occur through financial institutions/brokers; this method neither places orders nor authorizes an account.

For an exact-date zero-coupon candidate paying `u` dollars per allowed lot by an obligation's deadline, with eligible available cash `H`, required obligation `O` and required remaining reserve `R`, select:

```text
lots = max(0, ceiling((O + R - H) / u))
purchase cost = lots × all-in price per lot
```

This is valid only for the stated candidate and where the resulting cash/reserve treatment is allowed. If surplus may carry, carry it explicitly to the next date. If it is trapped or must be paid away, do not spend it again. Do not assume reinvestment earnings. When there is no eligible timely candidate, report a construction failure and the missing date; do not buy a later security and label the gap cured.

For example, assume an interest-only $100,000 debt with $6,000 annual payments and a $100,000 principal balloon at the third annual date. Required cash is $6,000, $6,000 and $106,000. Stipulated eligible $100-face zero-coupon lots for those dates cost $98, $97 and $94. Exact-date quantities are **60, 60 and 1,060 lots**; total cost is **$111,340**. This is a constructed synthetic universe, not a market quote or a claim that these securities are available.

A first obligation of $6,050 requires 61 $100 lots when no other cash is eligible, leaving $50 after payment; 60 lots fail. A holding rule that forbids that surplus or requires a different eligible account needs a revised construction. Fractions of a prohibited lot are not a solution.

##### Compare a bounded set of coupon-bearing candidates

For a supplied finite universe, build a cash matrix `A[t,j]` of usable receipts per allowed lot of security `j` at deadline `t`. Let integer `q[j]` be the allowed lot count, bounded by actual availability. With eligible opening collateral cash `H0`, permitted cash carry and no assumed reinvestment:

```text
H[t] = H[t-1] + sum(A[t,j] × q[j]) - obligation[t] - later_account_cost[t]
H[t] >= required_reserve[t]
portfolio cost = sum(all_in_price[j] × q[j])
```

Check every deadline, not just loan-payment dates if earlier fees or settlement events exist. For each feasible candidate portfolio, calculate all-in funding and retain the cheapest only within the stated candidate universe and constraints. For a small set, enumerate the alternatives. For a large set, a qualified optimization implementation must independently reproduce cash feasibility, instrument quantities, lot constraints, availability and its claimed optimum or search bound. Solver output alone is not proof. The written method here is not a production optimizer or a global cheapest-portfolio claim.

In the three-date example, suppose one eligible coupon-bearing unit is available for $96,000 and pays $1,000, $1,000 and $101,000. Buying it plus **50 of each zero-coupon lot** exactly meets the obligations and costs **$110,450**. Enumerating zero or one such unit gives $111,340 versus $110,450, so the latter is $890 cheaper within this limited universe. If the coupon is ineligible or unavailable, use the feasible zero-coupon alternative; a cheaper ineligible portfolio is not a competing executable offer.

##### Fund and verify settlement separately from future debt payments

For eligible opening cash `C`, purchases `Q`, settlement fees `F` and required post-settlement reserve `R0`:

```text
new cash required = max(0, Q + F + R0 - C)
post-settlement eligible cash = C + new cash required - Q - F
```

Reconcile which existing cash is actually transferable and when. Where excess cash remains, track its restricted disposition rather than calling it negative borrowing or an immediate distribution. Start the future collateral ledger with the **post-settlement** cash, not the original cash again. Maintain reserves separately from spendable cash.

For the coupon portfolio above, $2,000 settlement fees and $5,000 eligible existing cash require **$107,450** new cash. The resulting opening future cash is zero, and each required payment is covered exactly. With a $500 required reserve, new cash is **$107,950** and future opening cash is $500; the reserve cannot also fund an early shortfall if it must remain intact. If the existing $5,000 is restricted elsewhere and cannot transfer, required new cash becomes **$112,450**. A first $6,000 receipt arriving one day late fails despite matching total undiscounted receipts.

The owner's net-proceeds bridge subtracts the full required collateral purchases and transaction costs, net of eligible existing cash, once. It does **not** also subtract an ordinary principal payoff on a loan that remains outstanding. If a specialist quotes only the incremental cost above a stated principal amount, reconstruct the full purchase/funding amount before comparison. Identify any genuinely separate principal payment required by the transaction rather than suppressing it by analogy.

Before settlement, the authorized parties reconcile final securities, quantities, prices, accrued amounts, account funding, certification and quote-validity deadlines. A price change reopens funding and comparison; a missed settlement date reopens permission and cash matching. Counsel/lender/specialist evidence must establish required releases, permitted successor-borrower assumption, continuing guarantees or indemnities, custody and payment instructions. Funded collateral alone does not prove that the property lien or original borrower obligation has been released. After settlement, verify custody/settlement confirmations, opening account cash, the actual release instruments and the first scheduled remittance; route any shortfall or failed release immediately through the responsible transaction owner.

<a id="f-fa01"></a>
### F-FA01 — Distribution Waterfall Execution

**15 October technical contract under KR11/KR12 and OR06-01–04.** This is an optional, specifically assigned allocation calculation, not an implemented payment engine. Bind each fund/entity, investor/class, effective agreement/amendment, dated contribution/distribution history and qualified interpretation to a version. The governing specification defines eligible cash, tier order, participant sets, capital return, preferred accrual, catch-up, hurdle method, residual splits, fees, offsets and any clawback/holdback. No generic European structure,8% preference,20% promote or silence-based default is adopted from the historical source.

For each authorized modeling event, preserve starting balances and allocate sequentially only according to the confirmed tiers, carrying unfilled amounts and stopping at the actual applicable constraints. Track each investor's capital and promote roles separately. Reconcile per-investor/per-tier allocations plus explicitly unallocated or held cash to the event amount in exact currency units. Use deterministic high-precision intermediate arithmetic and a documented residual-unit rule consistent with the agreement; a largest-remainder rule is an available retained method, not authority to override an agreement. Missing terms, contradictory histories or negative/unexplained eligible cash block issuance of a definitive allocation, while independent supported schedules remain available. Human review and transfer authority are separate; preserve old failed examples and independent expected results.

**Historical source comparison below is retained for traceability. Current contract above is a bounded technical specification, not a completed fund model or qualified agreement interpretation.**

**Source:** calculation lines 3593–3598. **Findings:** KR11, KR12

**Revision required — original algorithm removed from current execution guidance.**

- KR11: Preserve the source fixture as failed evidence. Recompute LP-only allocations against 9,500 with the residual-cent rule, and separately resolve GP co-investment rights and catch-up treatment before using any fixture as an accepted expected result.
- KR12: Retain the entire optional fund capability set. No default supplies a missing legal/economic term. Separate bank cash, investment balances, book/tax capital, preference memorandum and valuation. Record confirmed agreement terms, fund/property ledger mapping and qualified accounting/tax/legal review. Model examples only; no funds movement or filings.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Review dependencies:** KR11, KR12. Do not bypass these by treating the retained code block as final.


<a id="parallel-class-fixed-date-allocation"></a>
#### F-FA01 supplement — traverse expressly configured parallel targets at one date

**Proposed method detail for substantive review.**

Use this branch only where the agreement assigns fixed shares of one payment event to several classes until independently defined targets are met, and expressly states how shares change when a target is filled. The classes' target balances must be fixed for that event and must decrease monotonically with their own qualifying payments. It does not replace sequential contractual priorities or solve arbitrary interdependent waterfall provisions.

Identify the payment date, available authorized cash, eligible beneficiaries, actual prior cash-flow history, fixed target or hurdle convention, active allocation shares, qualifying payment types, target-completion rule, reallocation rule, later residual tier, fees, rounding and treatment of held cash. A share of zero is not the same as an ineligible beneficiary; record the actual reason.

Where the target is the already developed restricted fixed-rate event-date hurdle, value the relevant historical signed flows at the payment date using that agreed fixed rate and convention. Let `H_j` be this class's pre-event accumulated cash-flow value, with historical contributions negative and receipts positive. For this branch:

```text
remaining target B_j = max(0, −H_j − eligible payments already made at this event)
```

Use one unambiguous ledger boundary. If an earlier same-date payment is already included in `H_j`, do not subtract it again as a current-event payment. A zero balance means only that this fixed-rate target is met under the stated rule. It does not establish a unique historical IRR where the cash-flow pattern admits multiple roots.

For each active segment, let `R` be nonnegative remaining authorized cash, `q_j` the fixed nonnegative share for each eligible class and `B_j` its nonnegative remaining target. Shares used to allocate the segment must sum to 1. Require nonnegative authorized available cash R; a negative amount is a funding shortfall, not a distributable allocation. All amounts and shares must be finite and valid.

```text
cash needed to fill class j at its current share = B_j / q_j, where q_j > 0
segment cash x = min(R, smallest positive-share target boundary)
class payment_j = q_j × x
```

Reduce remaining cash and each qualifying target by the actual allocated amounts. Process simultaneously reached targets together. At a boundary, apply only the agreement's stated next shares and eligibility. Do not silently remove a class or renormalize its peers. A zero-share class with an unmet target has not been filled. It need not block other payments that the agreement permits, but it cannot be declared complete merely to release a later tier.

Before allocation, resolve any class already at zero target according to the same contractual transition rule. If that rule is missing, stop the affected traversal and hold the unallocated remainder. Zero available cash produces zero new payments and preserves unpaid targets. An unmet required target cannot be rounded into completion.

This traversal terminates after at most one permanent target-filling transition per initially unfilled class, followed by the specified later tier. That bound depends on the branch's fixed independent targets and permanent completion. If one class's payment changes another target, reopens a completed target, depends on future flows, recycles a fee or introduces a simultaneous nonlinear condition, this branch is inapplicable. Identify the actual coupled rule for separate specification or obtain a qualified administrator calculation. A repeated state or zero progress without a valid transition is a failure to resolve, not permission to invent an allocation.

Keep enough precision to test boundaries. Apply the actual currency-rounding and residual convention only at its authorized point. Largest-remainder cent allocation may be used where the agreement permits the existing supported rule; it must not pay a class beyond its target or round a still-unmet hurdle into completion. If indivisible currency leaves a fraction that cannot be allocated under the agreed rule, hold and identify it rather than entering a later tier silently.

##### Fictional two-class case and contrary checks

At a stipulated payment date one exact year after their only contributions, A contributed $100,000 and B $50,000. Their fixed event-date target rates are 10% and 8%, so their target amounts are $110,000 and $54,000. The contract allocates 60%/40% while both targets are open, then removes a filled class and allocates 100% to the other. After both are filled, remaining cash is split 80% to the two limited-partner classes in a 2:1 ratio and 20% to the general partner. No other priority, fee or previous payment applies.

At 60%/40%, A's cash boundary is $110,000 / 0.60 = $183,333.333333…; B's is $54,000 / 0.40 = $135,000. The first segment is therefore $135,000, paying A $81,000 and B $54,000. A still needs $29,000. The second segment pays A that $29,000. Both targets are met at exactly $164,000 of total event cash.

| Available event cash | A payment | B payment | General-partner payment | Unmet target or residual result |
| --- | ---: | ---: | ---: | --- |
| $0 | $0 | $0 | $0 | A remains $110,000 short; B remains $54,000 short. |
| $150,000 | $96,000 | $54,000 | $0 | A remains $14,000 short. All available cash is used. |
| $163,999.99 | $109,999.99 | $54,000 | $0 | A remains one cent short. No promote or later-tier payment is permitted. |
| $164,000 | $110,000 | $54,000 | $0 | Both targets are met exactly. No residual remains. |
| $200,000 | $129,200 | $63,600 | $7,200 | Residual after targets is $36,000: $28,800 to the limited partners ($19,200/$9,600), and $7,200 to the general partner. |

For the $200,000 case, the final one-year class returns are 29.2% for A and 27.2% for B. The 10% and 8% figures are target boundaries, not those final returns. Total payments are $200,000 exactly.

If an earlier allocation in the same payment event, under this same version, has already paid A $81,000 and B $54,000, and $65,000 remains available, the remaining targets are $29,000 and zero. The additional allocation is A $48,200, B $9,600 and general partner $7,200. The cumulative totals match the $200,000 row. This check fails if the earlier payments are deducted twice or if the completed B target is reopened.

If the agreement does not specify what happens when B fills, the supported first segment remains A $81,000/B $54,000, but the remaining $65,000 in the $200,000 example is held until the allocation rule is resolved. Do not infer the 100% reallocation used in the fully specified example.

For a simultaneous-boundary check with separately stipulated remaining targets of A $81,000 and B $54,000 at 60%/40%, $135,000 fills both simultaneously; row order must not affect the result. A class with a positive target and zero permitted allocation share stays unpaid unless a documented later transition changes that share. If that target must be met before a residual tier, residual cash remains held while the configuration is unresolved.

Independently reconstruct the target amounts, first boundary, second boundary and later split before checking a candidate implementation. Reconcile every payment to available cash and the actual cumulative event ledger. Retain F-FA06 for agreement-defined true-up and recovery; this branch does not create a clawback, change actual payment history, infer tax allocations or determine settlement rights.

<a id="f-fa01-a"></a>
### F-FA01-A — European / whole-fund cascade

**15 October whole-fund branch contract under F-FA01.** Apply confirmed whole-fund capital/return scope and cumulative history, including treatment of unrealized investments, expenses and reserves. Return of capital, preferred accrual and catch-up ordering must follow the actual agreement, not the old illustrated ordering. For a confirmed100%-to-GP catch-up targeting fraction p of eligible cumulative profit, the simplified amount max(0,(p*eligible_profit_paid-GP_promote_paid)/(1-p)) requires0<=p<1 and exactly that profit basis; co-investment profit, prior allocations and other catch-up splits require their actual defined treatment. Do not plug an unresolved split into the historical placeholder or allocate all remaining cash to one tier when a later hurdle may be reached.

Retain simple/cumulative preferred, multiple and IRR-hurdle capabilities with different required methods. IRR hurdles need the agreed dated cash-flow convention and a tested allocation solver; a registered function name is not acceptance. LP-only residual weights must total the eligible LP pool. The historical3000/2500/2500/1500 LP weights sum to9500, not9000; all-investor weights include the separate500 GP stake. Correcting that sum does not resolve GP co-investment rights or approve the entire source example. Test no cash, partial tier, boundary crossings, co-investment and repeated/revised events independently.

**Historical source comparison below is retained for traceability. Current contract above is a bounded technical specification, not a completed fund model or qualified agreement interpretation.**

**Source:** calculation lines 3599–3705. **Findings:** KR11, KR12

**Revision required — original algorithm removed from current execution guidance.**

- KR11: Preserve the source fixture as failed evidence. Recompute LP-only allocations against 9,500 with the residual-cent rule, and separately resolve GP co-investment rights and catch-up treatment before using any fixture as an accepted expected result.
- KR12: Retain the entire optional fund capability set. No default supplies a missing legal/economic term. Separate bank cash, investment balances, book/tax capital, preference memorandum and valuation. Record confirmed agreement terms, fund/property ledger mapping and qualified accounting/tax/legal review. Model examples only; no funds movement or filings.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Historical input map — field names and embedded defaults are comparison evidence, not adopted settings. Section references refer to the preserved source.**

| Input | Source | Notes |
|---|---|---|
| `D` = distributable cash this event (cents) | fund administration `distributions.distributable_cents` | basis = financial monitoring CFADS (F-P07) or manual |
| `waterfall_config[]` | fund administration `waterfall_config` (READ from document intake, confirmed) | ordered tiers; rates in bps |
| per-investor `unreturned_capital_cents` | F-FA03 capital-account ledger | contributions − return-of-capital distributions to date |
| per-investor `unpaid_pref_cents` | F-FA02 accrual + F-FA03 ledger | accrued pref − pref paid to date (= F-P11 operand) |
| per-investor `ownership_bps` | fund administration `fund_investors` | Σ = 10000 (Rule 7 invariant) |
| cumulative `gp_promote_paid_cents`, `lp_profit_paid_cents` | F-FA03 ledger | for catch-up basis |

**Review dependencies:** KR11, KR12. Do not bypass these by treating the retained code block as final.

<a id="f-fa01-b"></a>
### F-FA01-B — American / deal-by-deal cascade

**15 October deal-by-deal branch contract under F-FA01.** Preserve deal identity, dated deal-specific capital/costs/returns and the actual agreement's rules for aggregating losses, expenses, reserves, write-downs and interim distributions across deals. A deal result is not automatically the fund result. Required clawback, escrow, guarantees, tax caps and interim/final tests must be explicitly modeled and reviewed under F-FA06 when applicable; do not infer their existence or enforceability from the American label. If the confirmed structure requires a true-up that is not implemented/validated, final allocation release is blocked. Preserve both whole-fund and deal-by-deal branches, without adopting a default structure or claiming a module is already installed.

**Historical source comparison below is retained for traceability. Current contract above is a bounded technical specification, not a completed fund model or qualified agreement interpretation.**

**Source:** calculation lines 3706–3717. **Findings:** KR12

**Revision required — original algorithm removed from current execution guidance.**

- KR12: Retain the entire optional fund capability set. No default supplies a missing legal/economic term. Separate bank cash, investment balances, book/tax capital, preference memorandum and valuation. Record confirmed agreement terms, fund/property ledger mapping and qualified accounting/tax/legal review. Model examples only; no funds movement or filings.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Review dependencies:** KR12. Do not bypass these by treating the retained code block as final.

<a id="f-fa02"></a>
### F-FA02 — Preferred-Return Accrual Schedule

**15 October accrual contract under KR12 and F-P08.** Build a dated event schedule per eligible investor/contribution/class. Confirm the capital base, actual accrual-start trigger, rate changes, day-count convention, included/excluded endpoints, compounding frequency, payment/return effects and unpaid-preference treatment. Split at material funding, capital-return, rate and compounding events. For simple accrual in a segment, eligible base times confirmed rate times confirmed year fraction gives the unrounded amount; sum/round only using the approved calculation convention. Compound unpaid preference only at the actual specified events and on the actual specified base; do not add all unpaid pref to every period's base while claiming annual compounding.

Keep opening unpaid preference, current accrual, payments and authorized corrections in a reconciling memorandum, separate from book/tax capital and bank cash. Missing terms or dates block the affected result; do not assume8%, Actual/365, contribution date or zero accrual after capital return where residual preference still has defined rights. Design leap-year, mid-period funding/return, same-day ordering, reversal and compound-date cases. Preference accrued is not automatically legally payable that day. Actual signed terms and qualified interpretation remain prerequisites.

<a id="model-compound-preference"></a>

#### Proposed owner-receiving supplement: compound only on the specified event

**Proposed numerical detail for the existing calculation owner.** The current source already requires actual compounding dates/bases; the following makes a common supported branch explicit. It is proposed numerical detail, not a default preference or a general waterfall. Reuse the [existing investor allocation cases](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/2026-11-16-topic-completion/partnerships/PARTNERSHIP-CASES-AND-CALCULATIONS.md#investor-allocation-calculation-coverage-and-expected-cases) for their actual supported branches.

For an agreement expressly stipulating simple accrual between annual compounding events on unreturned contributed capital plus previously compounded unpaid preference, maintain three separate amounts: unreturned capital K, compounded unpaid preference Q and uncapitalized current preference A. Between events, accrue `A += (eligible K + eligible Q) × rate × stated year fraction`. Split at changes in capital, rates or rights. At the actual compounding event, transfer eligible A to Q and reset that transferred portion of A to zero. This is a preference memorandum transfer, not an investor contribution, bank receipt or book/tax-capital entry. Total unpaid preference is Q + A.

Apply payments/returns in the contract's exact sequence and to the specified capital/preference components. A payment cannot reduce A and Q twice. If unpaid current preference does not yet compound, leave it outside Q. If the agreement uses another base, frequency or order, this branch is inapplicable until its method is specified; do not force annual compounding onto it.

**Independent stipulated case:** K=$100,000, Q=A=0, 8% annual simple accrual between annual compounding dates, two exact one-year intervals, no fees or capital changes. After year one, $8,000 moves from A to Q. Year-two accrual is $108,000×8%=$8,640; total unpaid preference becomes **$16,640**, versus $16,000 under a separately stipulated noncompounding case. If $3,000 is actually paid immediately after the first compounding event and the contract reduces Q, Q becomes $5,000; year-two accrual is $105,000×8%=$8,400; ending unpaid preference is **$13,400**. An unexecuted payment instruction does not reduce Q under this stipulated actual-payment rule. Leap-day, different day-count, mid-period return and reversed-event cases use their actual terms and independently checked dates before implementation reliance.


<a id="preference-compounding-conventions"></a>
#### F-FA02 supplement — distinguish rate quotation, full periods and stubs

**Proposed method detail for substantive review.**

Record whether the agreement's rate is nominal annual, effective annual, simple annual or another stated quotation. Record compounding frequency, calendar, accrual basis, interval endpoints, eligibility, payment ordering, rounding and the treatment of a partial period, often called a stub. An annual label alone does not resolve these terms.

For a nominal annual rate `j` compounded `m` times per year, the full-period rate is `i = j / m`. If the eligible balance does not change and the agreement applies that rate at each full period, its factor after `n` complete periods is:

```text
full-period factor = (1 + j/m)^n
```

Require finite `j`, a positive integer `m`, a nonnegative integer `n` and a positive periodic factor `1 + j/m`. This is the supported positive-factor branch; other contractual domains need explicit treatment.

For an effective annual rate `e`, the equivalent full-period rate is:

```text
i = (1 + e)^(1/m) − 1
```

Require finite `e > −1`. Dividing an effective annual rate by `m` does not in general give its equivalent periodic rate. This mathematical conversion supplies an equivalent full-period factor; it does not establish that the agreement allows compounding at that frequency or fractional-period exponentiation.

Apply the earlier event recurrence to the actual eligible balance. Keep contributed capital `K`, capitalized unpaid preference `Q` and accrued preference not yet capitalized `A` distinct. The agreement determines which balances earn, when accrued amounts become eligible to compound, and how contributions, capital returns, preference payments and other same-date events are ordered. Split the schedule at each relevant event. Do not apply a closed-form factor across a balance change.

A stub must use the agreement's actual rule. A contract may specify simple prorating on a stated year fraction, or expressly permit a geometric factor such as `(1 + i)^f − 1` for fraction `f` of a period. Those are different rules. Neither nominal nor effective full-period conversion authorizes the geometric stub by itself. If a consequential stub rule is missing, retain the supported complete intervals and report the affected accrued balance as unresolved. Do not import the investment-return solver's proposed Actual/365 convention into a contractual preference schedule.

The following fictional full-period cases make the conventions testable. The balances are USD, no fees or other flows occur unless stated, and arithmetic retains precision until the stated cash rounding point.

| Stipulated case | Independent expected result |
| --- | --- |
| $100,000 eligible balance, 8% nominal annual rate, quarterly compounding for four complete quarters | $100,000 × 1.02^4 = $108,243.216. Accumulated preference is $8,243.216, displayed as $8,243.22. |
| The same nominal annual rate, monthly compounding for twelve complete months | $100,000 × (1 + 0.08/12)^12 = $108,299.950680751… . Accumulated preference displays as $8,299.95. |
| 8% effective annual rate, with expressly permitted equivalent monthly full-period compounding | Monthly rate = 1.08^(1/12) − 1 = 0.006434030110003… . Twelve full factors return exactly $108,000 before rounding. |
| First quarterly case, but $40,000 of capital is actually returned immediately after first-quarter capitalization | First-quarter Q = $2,000. Capital K then becomes $60,000 while Q remains $2,000. The next quarter earns 2% on $62,000: $1,240. Closing Q is $3,240 and K is $60,000. |
| Same capital-return case, with $1,000 of preference actually paid immediately after that capitalization and before the second quarter | After the payment Q is $1,000. The next quarter earns 2% on $61,000: $1,220. Closing Q is $2,220. An authorized but unexecuted payment does not reduce the actual unpaid balance. |

A separate stub comparison exposes a consequential configuration choice. On an unchanged $100,000 balance with a 2% full-quarter factor, an expressly stipulated half-quarter simple prorating rule yields $1,000. An expressly stipulated geometric half-quarter rule yields `$100,000 × (1.02^0.5 − 1)`, approximately $995.04938362. Neither result may be selected when the contract's stub rule is unknown. The example's half-quarter fraction is stipulated, not derived from a generic day count.

An independent check should successively update the balances and compare them with the closed-form result only over unchanged complete intervals. Check the event ordering and any contractual rounding at each applicable event; rounding every intermediate figure merely for display can change later compounding. Preserve corrections and the prior event record, then replay the affected interval. The computed preference ledger is not automatically a bank balance, book-capital account or tax-capital account.

The partnership owner establishes the agreement interpretation and eligible event history; the calculation owner receives the supported rule and expected cases. An adequate administrator schedule may be reused after its conventions and cash history are reconciled. A missing contractual convention remains an explicit configuration decision, not a choice made by the calculator.

**Historical source comparison below is retained for traceability. Current contract above is a bounded technical specification, not a completed fund model or qualified agreement interpretation.**

**Source:** calculation lines 3718–3756. **Findings:** KR12

**Revision required — original algorithm removed from current execution guidance.**

- KR12: Retain the entire optional fund capability set. No default supplies a missing legal/economic term. Separate bank cash, investment balances, book/tax capital, preference memorandum and valuation. Record confirmed agreement terms, fund/property ledger mapping and qualified accounting/tax/legal review. Model examples only; no funds movement or filings.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Review dependencies:** KR12. Do not bypass these by treating the retained code block as final.

<a id="f-fa03"></a>
### F-FA03 — Capital-Account Roll-Forward

**15 October ledger-boundary contract under KR12.** Retain the corrected book-capital roll-forward below and a separate preference memorandum. Keep bank cash, investment valuation, tax capital, unreturned contributed capital and unpaid preferred amounts distinct. Source contributions/distributions from actual dated evidence, and book profit/loss/adjustments from a reconciled fund-level accounting schedule with approved property-to-fund mapping. Do not substitute a property NOI subtotal for fund profit or an opening capital account for NAV. Deduct each distribution once; do not deduct preferred payments again when already included in distributions.

Every amount has its source, effective date, preparer/reviewer and correction history. Supported manual correction with evidence and approval is distinct from an unexplained override; no blanket historical ban forces known errors to remain. Preserve unique event identity, reversal/replacement history and repeat-run no-double-post checks. Reconcile investor totals with the matching entity's confirmed accounting basis and documented exceptions, not the historical preference-inflated equity identity. Cash-history-only output remains labeled as such when accounting mapping is missing. This specification does not create a native accounting ledger or assert that the fund/property accounting boundary is resolved.

**Historical source comparison below is retained for traceability. Current contract above is a bounded technical specification, not a completed fund model or qualified agreement interpretation.**

**Source:** calculation lines 3757–3811. **Findings:** KR12

**Proposed correction — review and test before use.**

```text
# Proposed separation, pending qualified accounting review:
Book_Capital_End = Book_Capital_Start + Contributions + Book_Profit_Allocated - Book_Loss_Allocated - Distributions + Signed_Adjustments
Unpaid_Pref_End = Unpaid_Pref_Start + Agreement_Defined_Pref_Accrual - Pref_Payments
# Preference memorandum is not automatically book or tax capital, cash, or NAV.
# Every distribution is deducted once in the appropriate ledger; fund/property source mapping is required.
```

**Review dependencies:** KR12. Do not bypass these by treating the retained code block as final.

<a id="f-fa04"></a>
### F-FA04 — Capital-Call Pro-Rata Allocation

**15 October allocation contract under KR11/KR12 and OR05.** Confirm the call's entity, purpose, authorized amount, due date, eligible participants, allocation basis and caps from the actual agreement/decision. Commitment share, remaining unfunded commitment, ownership share and another permitted basis are different methods; do not replace one with another because the source heading says pro-rata. Distinguish committed, called, due, received, cleared, cancelled and recallable amounts. A prior unpaid call is not unused capacity for a duplicate call.

For a confirmed pro-rata basis with nonnegative eligible weights and positive total, raw allocation_i = call amount*weight_i/sum(eligible weights). Apply the confirmed residual-unit method and individual/fund caps; if eligible capacity is insufficient, leave a visible shortfall rather than silently reallocating or overcalling. Reallocation, waiver, dilution, penalties and GP participation require actual rights and authorized decisions. Call allocations sum to the authorized amount or explicitly show an unresolved unallocated shortfall; clear receipts reconcile independently to the request and accounting. Preserve the final-call true-up where applicable. OR05/FUND owns delivery and receipt follow-through; computing an allocation does not send a notice, change ownership or count an uncleared payment as cash.

**Historical source comparison below is retained for traceability. Current contract above is a bounded technical specification, not a completed fund model or qualified agreement interpretation.**

**Source:** calculation lines 3812–3845. **Findings:** KR11, KR12

**Revision required — original algorithm removed from current execution guidance.**

- KR11: Preserve the source fixture as failed evidence. Recompute LP-only allocations against 9,500 with the residual-cent rule, and separately resolve GP co-investment rights and catch-up treatment before using any fixture as an accepted expected result.
- KR12: Retain the entire optional fund capability set. No default supplies a missing legal/economic term. Separate bank cash, investment balances, book/tax capital, preference memorandum and valuation. Record confirmed agreement terms, fund/property ledger mapping and qualified accounting/tax/legal review. Model examples only; no funds movement or filings.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Review dependencies:** KR11, KR12. Do not bypass these by treating the retained code block as final.

<a id="f-fa05"></a>
### F-FA05 — Tax Allocation (K-1 Inputs)

**15 October tax-support input contract under KR12 and OR10.** Preserve the optional capability to prepare specifically assigned, source-linked allocation inputs and adviser schedules; qualified tax/accounting advisers determine the applicable method, characterization and required book/tax treatment. Retain targeted versus pro-rata alternatives, book/tax differences, contributed/revalued-property layers, ownership changes, fees/promote and hypothetical-liquidation questions for explicit adviser interpretation. Do not adopt historical assertions of standard treatment, default targeted allocations or a preferred tax method as current advice.

Bind the adviser-confirmed specification to the agreement/version, investor/class population, period and reconciled accounting items. Compute only supported mechanical allocations using that specification; show each item total, per-investor allocation, adjustments and reconciliation. Missing fund/property mapping or unconfirmed allocation provisions blocks the affected output. Book capital and a hypothetical waterfall amount do not by themselves determine taxable income or tax capital. Preserve the historical example as unaccepted evidence, not a validated K-1 calculation. Track prepared, reviewed, final, filed and delivered separately under OR10; no tax liability estimate, filing or professional sign-off is implied.

**Historical source comparison below is retained for traceability. Current contract above is a bounded technical specification, not a completed fund model or qualified agreement interpretation.**

**Source:** calculation lines 3846–3867. **Findings:** KR12

**Revision required — original algorithm removed from current execution guidance.**

- KR12: Retain the entire optional fund capability set. No default supplies a missing legal/economic term. Separate bank cash, investment balances, book/tax capital, preference memorandum and valuation. Record confirmed agreement terms, fund/property ledger mapping and qualified accounting/tax/legal review. Model examples only; no funds movement or filings.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Review dependencies:** KR12. Do not bypass these by treating the retained code block as final.

<a id="f-fa06"></a>
### F-FA06 — Clawback (GP-Promote True-Up at Wind-Down)

**15 October true-up contract under KR12 and F-FA01.** Record whether the actual agreement requires a clawback/true-up, who owes it, beneficiaries, test dates, calculation base, cumulative cash-flow treatment, offsets, holdbacks, tax limitations, guarantees and collection rights. Do not assume20% escrow, an after-tax cap, wind-down-only testing or that a European structure makes the issue informational. Recompute entitlement using the agreement-defined hypothetical calculation and properly dated history; a lump sum of lifetime proceeds is insufficient when timing/hurdles affect entitlement.

Compare amounts actually paid with that supported entitlement and show the gross difference, applicable confirmed adjustments and resulting potential obligation. The simple max(0,paid-entitled) is valid only under the specified simple no-adjustment case. Separate modeled overpayment, confirmed amount due, available security, payment received and allocation to beneficiaries. Do not post a recovered receivable or increase LP cash/capital merely because the model identifies a claim; accounting and actual receipts govern. Test early winners/later losses, unpaid prior clawback, interim tests, caps and revised data. Legal enforceability and professional interpretation remain outside a numerical model.

**Historical source comparison below is retained for traceability. Current contract above is a bounded technical specification, not a completed fund model or qualified agreement interpretation.**

**Source:** calculation lines 3868–3897. **Findings:** KR12

**Revision required — original algorithm removed from current execution guidance.**

- KR12: Retain the entire optional fund capability set. No default supplies a missing legal/economic term. Separate bank cash, investment balances, book/tax capital, preference memorandum and valuation. Record confirmed agreement terms, fund/property ledger mapping and qualified accounting/tax/legal review. Model examples only; no funds movement or filings.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Review dependencies:** KR12. Do not bypass these by treating the retained code block as final.

<a id="f-fa07"></a>
### F-FA07 — Return Metrics (DPI, RVPI, TVPI, net/gross LP IRR & MOIC)

**15 October investor-return contract under KR10/KR12/KR17 and OR12.** Reuse F-P02/F-P03 with an explicitly matched investor/fund scope, dated funded contributions, distributions actually received, valuation date and supported residual equity allocated to that investor. For a positive compatible paid-in basis: DPI=distributions/paid-in; RVPI=residual equity/paid-in; TVPI=(distributions+residual equity)/paid-in. Reconcile TVPI=DPI+RVPI before display rounding. MOIC equals that TVPI only when cash-flow, fee, ownership and residual-value conventions match. Show the dollars behind all multiples and separate realized cash from valuation.

Book capital or unpaid preference is not a default residual valuation. Missing/stale/unreconciled valuation qualifies or blocks affected residual/total measures while a supported DPI can remain available. Zero paid-in gives no multiple, not zero return. Recalled/recycled distributions, in-kind flows, subscription facilities and gross/net bases require a documented compatible convention. IRR uses the actual dated series and supported terminal value; first cash distribution is not required if a supported residual supplies the positive terminal flow. Retain no-root/multiple-root/nonconvergence cases. Fees and carry reconcile through underlying dated dollars; IRR differences are not a simple subtraction of fee percentages. Do not claim ILPA/template compliance without choosing and testing the exact applicable reporting version. No generic platform/portal implementation is asserted.

**Historical source comparison below is retained for traceability. Current contract above is a bounded technical specification, not a completed fund model or qualified agreement interpretation.**

**Source:** calculation lines 3898–3956. **Findings:** KR10, KR12, KR17

**Revision required — original algorithm removed from current execution guidance.**

- KR10: For the cap-rate model use annual NOI divided by cap rate expressed as a decimal. Reconcile gross asset value to supported residual equity value with debt, costs and other assets/liabilities. MOIC uses distributions plus residual equity over contributed equity; realized and projected components remain separate.
- KR12: Retain the entire optional fund capability set. No default supplies a missing legal/economic term. Separate bank cash, investment balances, book/tax capital, preference memorandum and valuation. Record confirmed agreement terms, fund/property ledger mapping and qualified accounting/tax/legal review. Model examples only; no funds movement or filings.
- KR17: Use dated equity flows and supported residual value; preserve realized/projected and gross/net bases. Specify nonconvergence/multiple roots. Correct a ceiling to MIN where that scenario is approved. Reconcile attribution components plus residual, separate market/owner/PM drivers, and avoid causal claims without evidence.

The full source algorithm and its unique requirements remain preserved at the source locator. Resolve this entry and its dependencies through the existing service/card review; do not substitute an unreviewed implementation.

**Review dependencies:** KR10, KR12, KR17. Do not bypass these by treating the retained code block as final.

<a id="contents-shared-procedures-retained-for-detailed-specification"></a>
## Shared procedures retained for detailed specification

| Source section | Retained requirement and treatment |
|---|---|
| 1.1–1.5 | Reproducible calculation, provenance, quality propagation and human-readable limitations retained. Old installed database/module assertions removed. Model confidence alone is not verification. |
| FUP-01–08 | Actual / contractual / underwriting separation and useful adjustment questions retained. Universal numerical floors and market-standard claims removed from active rules; exact source proposals remain for review. |
| 1.7 | Versioned threshold lookup with scope and provenance retained as a design requirement. Actual covenant terms cannot be overridden; no learned default changes without applicable human approval. No installed settings table claimed. |
| 7 | Reuse one metric per early-warning view. Resolve inconsistent ladders and distinguish recommendations from release authority. |
| 12 | Five composites and all component weights/normalization ideas retained as provisional design evidence. Resolve KR16 before execution; do not average away critical exceptions. |
| 13 | T1/T3/T6/T12 comparisons and pattern labels retained. Annualize eligible flows only; calculate ratios from matched operands. Preserve selected-month and annualized-YTD monthly-review requirements and contractual lease terms. Define exhaustive pattern outcomes and thresholds before coding. |
| Edge-case section 14 | Missing inputs, incomplete periods, history requirements, display precision, zero denominators, IO transition and version changes retained. Exact source rules conflict in places: resolve KR21, including legitimate no-debt/N/A cases and revised evidence. |
| Versioning section 15 | Preserve prior source/input/rule versions and outputs; record reason, approval, consumers and tests for changes. Corrections may produce a separate restated series; never overwrite the original run. |
| Fund family rules F1–F7 | Deterministic cents allocation, signed entries, idempotency, provenance, confirmed structural terms and transactional reconciliation retained as proposed controls. They are not installed or proof of financial correctness. |

<a id="contents-from-a-metric-to-an-executable-workflow"></a>
## From a metric to an executable workflow

Use the existing eleven-heading card. Reference its formula ID and approved threshold ID; keep deeper executable steps in the linked procedure. Specify source reconciliation, units/periods, exclusions, missing/contradictory evidence, permitted AI work, human decisions, release limits and completion evidence. Record each run separately with finding → decision → assigned action → verification → retained learning. Test representative normal, missing-input and contradictory-source cases before building claims of reliability.

No source family was rejected simply because it is difficult or data-gated. Remaining disputes and missing algorithms are explicit work, and the full 807/280 review remains open.


**Current scoped refinement — K403–K405, 8 October:** Exact rulings (original reference outside this batch: `../_control/sr03-revenue-control-answers-2026-10-08.json`) settle the primary income-based occupancy view and distinguish pure LTL, realized gap capture and full lease economics. Definition/fixture check (original reference outside this batch: `../_control/sr03-economic-occupancy-check-2026-10-08.json`) is a bounded specification check, not an implemented engine or full-source acceptance.
