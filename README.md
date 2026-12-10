# EnVero — Monthly Review

This reading collection explains the first Monthly Review product: what it is intended to do, what the monthly report contains, how the work continues after reporting, and how it connects to the wider EnVero design.

The main reading is all on this page. Start with the overview, jump into either complete monthly method, or read the full Product Map, MVP and Build Plan. Supporting methods are linked where they are used.

**Present status:** this is a design and review collection. The two monthly Work Guides remain proposed for Matthew's substantive review and are not qualified in operation. The product plan describes intended delivery, dependencies and conditional later work; it is not a claim that the system is already running. The full product-plan text includes internal supplier and budget material.

<a id="monthly-whole-picture"></a>

## Monthly Review at a glance

The proposed system connects the records, professional methods and people needed to produce a useful monthly assessment and continue the work it identifies.

```mermaid
flowchart TD
    A["Property records<br/>and prior open work"] -->|evidence| C["Analyze and investigate"]
    B["Methods, people and intended AI<br/>Shared system support"] -->|perform and check| C
    C -->|findings and outlook| D["Asset Manager review"]
    D -->|authorized human sends| E["Ownership report"]
    E -->|decisions where required| F["Authorized follow-through"]
    D -->|work within actual authority| F
    F -->|verify and correct| G["Checked results and open duties<br/>Continue into the next period"]
```

The report is one part of a continuing responsibility. Existing records remain with their actual owners; analysis does not itself change accounting records or authorize a payment. The current release controls apply even while the wider design develops more capable AI work. Explore the [analysis method](#monthly-analysis), [results method](#monthly-results) or [shared foundation](#shared-foundation-map).

## Choose what to read

| Your question | Reading area |
|---|---|
| What is included in the first product? | [The Monthly Review MVP](#monthly-review-mvp) |
| What will the monthly report contain? | [The monthly report and the people using it](#monthly-report) |
| How does the cycle work from records to continuing action? | [The connected monthly cycle](#monthly-cycle) |
| What does the analysis actually examine? | [Monthly financial analysis and investigation — complete method](#monthly-analysis) |
| How do findings become forecasts, reports, decisions and action? | [Monthly results, outlook and follow-through — complete method](#monthly-results) |
| Where are the diagrams? | [Whole picture](#monthly-whole-picture) · [People and the report](#report-people-map) · [Analysis map](#analysis-start-with-the-connected-method) · [Results map](#results-one-connected-monthly-result) · [Shared foundation](#shared-foundation-map) |
| What is the wider product vision, build plan and conditional later work? | [Product Map, MVP and Build Plan — full reviewed text](#product-map) |
| Where are the diagrams from EnVero Vision and Proposed Implementation? | [Operating environment](#vision-operating-environment) · [Evidence through results](#vision-evidence-results) · [Whole firm](#vision-whole-firm) · [Expansion](#vision-expansion) |
| How do all the parts of EnVero connect and carry work? | [Company diagrams alongside the approved Product Map](#company-visual-route): the whole company, discovery, Company Brain, AI workforce, workspace, Studio, deployment and autonomy |
| Where are the supporting calculations and methods? | [Supporting reading](#supporting-reading) |

<a id="monthly-review-mvp"></a>

## The Monthly Review MVP

The minimum viable product is the first useful implementation of the monthly-review responsibility, supported by the shared system capabilities that responsibility needs. It starts with financial and operating records, develops supported analysis and recommendations, prepares the reviewed report, and carries unresolved work into subsequent periods.

The intended scope includes:

- **Records and evidence:** identify the property, period and permitted use; check coverage, reconcile relevant figures and show where information is missing or unreliable.
- **Whole-month analysis:** examine financial performance, revenue and leasing, collections, expenses, capital work, accounting balances, cash, debt and outlook as they apply to the property. Investigate meaningful changes and worthwhile opportunities, including favorable results and justified no action.
- **Forecasts and recommendations:** connect supported findings to the year-end outlook, dated cash needs, owner decisions and proposed actions. Keep facts, assumptions, alternatives and uncertainty visible.
- **Review and reporting:** give the Asset Manager a working view, obtain useful contributions from the relevant people, and prepare an ownership edition with supporting detail and evidence.
- **Continuing work:** retain requests, responses, responsible people, commitments, corrections and evidence of results after the report is released. A reply or report publication does not by itself close an obligation.
- **Necessary shared capabilities:** source and calculation traceability, appropriate access, review and release control, continuing work records, and correction and recovery when inputs or execution change.

The planning scopes have different purposes:

| Scope | What it is intended to establish |
|---|---|
| Two properties and two comparable months | The initial working development sample |
| All ten properties screened, with two deeper cases fixed in advance and later outcomes withheld | A broader evaluation of coverage and investigation |
| Recurring monthly work across all ten properties | The continuing operating product, including new periods, waiting work, corrections and follow-through |

Two months cannot establish every longer-period pattern. Current month versus the previous three complete months needs four months; adjacent three-month windows need six. Missing history limits the affected conclusion, while other supported analysis can continue.

The exact source mappings, roles, financial definitions, thresholds, evaluation cases, expected results and partner-report requirements still need to be connected to the build and its acceptance checks. The two complete methods below provide the detailed professional design. Their presence does not establish implementation or successful testing.

The wider Company Brain, AI workforce, Discovery, Knowledge-to-Software and Workflow Studio are explained in the [product plan](#product-map). The first release uses the capabilities needed for the monthly scope; it does not require completing the entire wider vision first. Later investment and transaction priorities retain their separate scope and qualification needs.

<a id="monthly-report"></a>

## The monthly report and the people using it

The monthly report is the reviewed explanation of performance, outlook, decisions and continuing work. Its first view should be concise, with supporting analysis and evidence available when needed. The design does not prescribe a universal page count or require the old dashboard's layout.

| Report area | What it should explain |
|---|---|
| Review basis | Property or portfolio, period, report edition, included coverage and material limits |
| Performance and explanation | What happened, why it matters, useful comparisons, supported positive results, problems and improvement opportunities |
| Outlook and cash | Expected year-end results, important assumptions, dated cash needs, applicable debt obligations and useful scenarios |
| Decisions for ownership | The choice, recommendation and reason, credible alternatives, who decides, timing and consequences of waiting |
| Work underway | Actions and commitments, responsible people, progress and results, unresolved questions and the next check |
| Supporting detail | The calculations, source records and evidence needed to inspect or challenge material conclusions |

A satisfactory month should explain the supported result and any continuing monitoring. It need not manufacture a new request or ownership decision. Missing information should qualify the affected conclusion rather than disappear behind a favorable summary.

The same underlying work supports three views:

| Reader | Purpose |
|---|---|
| Asset Manager | Inspect preliminary analysis, challenge explanations, correct EnVero's errors, manage questions and determine readiness for release |
| Property Manager, accounting and other participants | See the specific matter, evidence and requested contribution appropriate to their responsibilities and access |
| Ownership | Read the reviewed performance and outlook, opportunities, decisions and material continuing work, with permitted detail available |

The current monthly method retains Asset Manager review and an authorized human sender for the ownership edition. Accounting determines accounting treatment and makes authorized postings. The wider vision of qualified AI work does not remove these current controls.

<a id="report-people-map"></a>

### How people contribute to the report

```mermaid
flowchart TD
    A["Analysis, evidence<br/>and open questions"] --> B["Asset Manager working view"]
    B -->|focused question and permitted evidence| C["Property Manager, accounting or relevant specialist"]
    C -->|supported response or remaining gap| B
    B -->|approve the exact ownership edition| D["Authorized human sender"]
    D --> E["Ownership view"]
```

These views use the same underlying findings with different access and purposes. A partial answer leaves the affected question open; a material disagreement is assessed and explained fairly. A satisfactory month does not need a new request, and the Property Manager does not have a veto over the report. This map summarizes the [review sequence](#results-review-the-work-before-sending-it-to-ownership); the full method explains limited releases and urgent interim updates.

See the full [ownership deliverable](#results-define-the-owner-deliverable-including-a-satisfactory-month), [review sequence](#results-review-the-work-before-sending-it-to-ownership) and [report sending and follow-through](#results-send-the-monthly-report-and-follow-up-on-unfinished-work).

<a id="monthly-cycle"></a>

## The connected monthly cycle

1. **Receive and qualify the records.** Establish what the package supports, which decisions it serves and what remains open from earlier periods.
2. **Reconcile, calculate and examine performance.** Use suitable comparisons and preserve the meaning of the underlying records.
3. **Investigate and develop the result.** Test plausible explanations, identify useful opportunities and connect effects to forecasts, cash and decisions.
4. **Review and obtain focused contributions.** Correct EnVero's own errors, resolve what existing evidence can answer, and request help where another party's input matters.
5. **Prepare and release the ownership report.** Review its exact content, recipients, material limits and linked detail through the actual release authority.
6. **Continue the work.** Follow responses and commitments, verify outcomes, correct affected results and carry unresolved matters into the next period.

The two complete methods below divide this connected responsibility between **analysis and investigation** and **results, outlook and follow-through**. Their calculations, examples, exceptions, source decisions and existing diagrams are retained.


<a id="vision-evidence-results"></a>

> Visual explanation from [EnVero Vision and Proposed Implementation](https://chatgpt.com/space/page_0b5ccfd3d7c881918b56dce37b361370), 30 November 2026. This is the intended system-of-action journey. The current monthly method retains Asset Manager review and authorized human sending; the wider vision does not remove those controls.

<!-- vision-block:d43e369f-03a3-4048-8c31-62d486c3de8d:start -->
### Work from evidence through results
<!-- vision-block:d43e369f-03a3-4048-8c31-62d486c3de8d:end -->

<!-- vision-block:219a780f-1eb8-4c71-bc5c-b0ba71ef4199:start -->
Requests, schedules and meaningful changes can start or advance work. The system should maintain the next responsibility between conversations, continue permitted independent work while waiting for a missing input, and bring people the decisions or contributions that matter. This is the intended **system of action**: work progresses and its actual effects remain connected to the case.
<!-- vision-block:219a780f-1eb8-4c71-bc5c-b0ba71ef4199:end -->

<!-- vision-block:77519bf4-39de-4eb4-babb-69dc3eb5909d:start -->
The monthly-review example below illustrates that process. It is an intended journey, not a claimed customer result. Human judgment appears where the matter requires it; routine permitted work should not need a person to approve every internal step.
<!-- vision-block:77519bf4-39de-4eb4-babb-69dc3eb5909d:end -->

<!-- vision-block:090d2587-5076-49eb-ae80-6e3f92522611:start -->
```mermaid
%%{init: {"flowchart": {"wrappingWidth": 260, "nodeSpacing": 30, "rankSpacing": 36}}}%%
flowchart TB
    A["Monthly review or new evidence<br/>Expense movement needs explanation"]
    B["AI investigates<br/>Records, invoices, history and commitments"]
    C["Prepared work<br/>Supported explanation, options and uncertainties"]
    D["Human judgment where required<br/>Direction within actual authority"]
    E["Authorized action and follow through<br/>Connected systems, people and channels"]
    F["Check the result<br/>Evidence of what actually changed"]
    G["Update the Company Brain<br/>Case history, report and qualified learning"]
    A --> B --> C --> D --> E --> F
    F -->|"Established"| G
    F -->|"Unresolved or unsuccessful"| B
    G -. "New context informs continuing work" .-> B
    classDef work fill:#E9F2F5,color:#173E49,stroke:#6C929F;
    classDef human fill:#FFF5DE,color:#604C20,stroke:#B29A63;
    classDef result fill:#E7F3EA,color:#254B33,stroke:#6E967A;
    class B,C,E work;
    class D human;
    class F,G result;
```
<!-- vision-block:090d2587-5076-49eb-ae80-6e3f92522611:end -->

<!-- vision-block:282bb24b-7684-4cb2-940b-e74f46b9e951:start -->
Information can come from the firm’s existing systems, reports, documents, conversations and the people involved. EnVero would connect that evidence to the relevant professional method and the firm’s actual objectives and commitments. It would prepare work, investigate uncertainty, maintain the next action and help the responsible person carry it forward.
<!-- vision-block:282bb24b-7684-4cb2-940b-e74f46b9e951:end -->

<!-- vision-block:27b74cb3-28ee-47c9-85a4-056f8090f47e:start -->
Actions may happen in existing business systems or through employees and external participants. Everyone involved would not have to adopt EnVero’s workspace. The service would need to preserve who is responsible, what was authorized, what was sent or changed and what result was actually established.
<!-- vision-block:27b74cb3-28ee-47c9-85a4-056f8090f47e:end -->

<!-- vision-block:ebb0ae84-1bb1-4d4e-9dfa-2b2ca365b06f:start -->
An unresolved or unsuccessful result returns to investigation. An uncertain external action is reconciled before it is repeated. Completing a software task does not establish that a physical repair worked, a financial correction reached the account or a business objective was achieved.
<!-- vision-block:ebb0ae84-1bb1-4d4e-9dfa-2b2ca365b06f:end -->

<!-- vision-block:eaef61d5-3faa-418e-b355-9edaaffab5f1:start -->
If a correction is promised but has not appeared in the records, the case remains open. Partial or conflicting replies narrow what can be concluded and identify the missing evidence, while unaffected authorized work continues. Later evidence may change the conclusion or the appropriate next step. The report summarizes the current understanding; the underlying history and continuing commitments remain useful after the reporting period ends.
<!-- vision-block:eaef61d5-3faa-418e-b355-9edaaffab5f1:end -->

[Back to reading choices](#choose-what-to-read) · [Product-plan contents](#product-map)



<a id="supporting-reading"></a>

## Supporting reading

| When you need more detail | Supporting method |
|---|---|
| Establish what the monthly records can support | [Monthly package qualification](references/operating-methods/asset-management/procedures/AMG-21-01-REVIEW.md) |
| Reconcile revenue and correct financial-source problems | [Revenue reconciliation](references/operating-methods/asset-management/procedures/AMG-21-02-REVIEW.md) · [Financial correction](references/operating-methods/asset-management/procedures/AMG-21-03-REVIEW.md) |
| Investigate a meaningful issue and recover missing evidence | [Meaningful-change investigation](references/operating-methods/asset-management/procedures/GW-OP-01-APPROVED-PROCEDURE.md) · [Evidence recovery](references/operating-methods/asset-management/procedures/GW-OP-02-APPROVED-PROCEDURE.md) |
| Assess service value and verify action | [Recurring-service value](references/operating-methods/asset-management/procedures/GW-OP-03-APPROVED-PROCEDURE.md) · [Commitment follow-through](references/operating-methods/asset-management/procedures/GW-OP-04-APPROVED-PROCEDURE.md) · [Physical and financial verification](references/operating-methods/asset-management/procedures/GW-OP-05-APPROVED-PROCEDURE.md) |
| Release results and preserve unfinished duties | [Release and closure](references/operating-methods/asset-management/procedures/GW-OP-06-APPROVED-PROCEDURE.md) |
| Inspect financial definitions and measures | [Calculation specification](references/operating-methods/asset-management/measures-and-calculations/EnVero_Calculation_Spec.md) · [Performance-measure framework](references/operating-methods/asset-management/measures-and-calculations/EnVero_KPI_Framework.md) |
| Understand the shared foundation | [Complete company AI system](references/platform/architecture/envero-complete-company-ai-system.md) · [Knowledge-to-Software and build readiness](references/operating-methods/knowledge-to-software-and-studio/envero-knowledge-to-software-and-build-readiness.md) |

These are supporting sources at their recorded scope and status. Their titles or filenames do not extend an approval or establish operating readiness. Further specialist methods remain linked where they apply in the full monthly text.

## About this reading edition

This is a derived reading collection owned by Matthew. The company repository remains the editing home for its methods. The Product Map, MVP and Build Plan retains the full reviewed 10 December 2026 wording from **“EnVero — Product Map, MVP and Initial…”**. This page adds the overview and navigation; it does not change that text or the monthly methods' substantive content.

The four Mermaid diagrams from [EnVero Vision and Proposed Implementation](https://chatgpt.com/space/page_0b5ccfd3d7c881918b56dce37b361370) are included with their original titles and selected explanations, beside the relevant subjects. They explain the intended wider system. The current monthly methods and the reviewed product plan retain their own requirements and priorities; the earlier Page's assessment, cost tables and readiness counts are not imported into this reading edition.

Selected supporting methods open within this repository. Original evidence and other sources outside this selection retain their source links and may require separate access. Earlier citations remain inside the preserved source text for traceability; older adviser packages and historical comparisons are not added as separate required reading. This edition is a snapshot, with no automatic synchronization promised.

The product plan includes supplier assessments, budget assumptions and conditional later work. Access to this repository gives access to all of that content. It is prepared privately for Matthew; no reviewers are invited by creating this reading edition.

---

<a id="monthly-analysis"></a>

[Back to reading choices](#choose-what-to-read)

<!-- method:analysis:start -->
<a id="analysis-monthly-financial-analysis-and-investigation"></a>

## Monthly financial analysis and investigation

> **Source document**\
> **What it is for:** Explain how to examine a property's whole monthly performance, identify useful investigations and opportunities, and carry supported conclusions into decisions and continuing work.\
> **Status:** Proposed; expanded 1 December 2026. Awaiting Matthew's substantive review; not qualified in operation. Existing source decisions retain their exact scope.\
> **Part of:** [Asset management methods](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/asset-management/README.md), accounting integrity, financial performance and reporting; process 21.3, diagnosing financial and operating change.

<a id="analysis-amg-21-04"></a>

This Work Guide develops the existing **whole-month screening workflow, AMG-21-04**. Use it when a scheduled monthly review or materially revised package is ready for analysis. The result is a supported picture of performance and outlook, meaningful issues and owner-value opportunities, and a clear account of what should happen next—including justified monitoring or no new action.

The guide owns the analysis within the monthly professional-method and builder design. [Monthly results and follow-through](#monthly-results) assembles that analysis into the annual outlook, comparable reporting, manager accountability, owner decisions and continuing work. The written methods remain proposed for Matthew's review. Illustrative checks and a separately authorized internal historical rehearsal test the design; they do not authorize live service, external contact or financial action.

<a id="analysis-what-the-monthly-review-covers"></a>

### What the monthly review covers

The review starts by checking that the financial and operating records are suitable for the conclusions we need to reach. We then examine the twelve areas below, as they apply to the property and engagement. The purpose is to explain performance, find worthwhile improvements and establish what needs attention—not to create a task for every line item.

Across these areas, use relevant actual-versus-budget, prior-forecast, recent-period, seasonal and comparable-property comparisons. Select the performance measures that help answer the question. Keep other useful detail available without displaying every measure or calculating every possible comparison. The [package coverage](#analysis-account-for-the-whole-applicable-package) and [comparison rules](#analysis-choose-comparisons-and-measures-for-the-question) give the detailed requirements and limits.

| Investigation area | What we examine and what it should tell us |
|---|---|
| 1. [Overall financial performance](#analysis-analyze-each-meaningful-movement) | What explains income, expenses and net operating income? Which changes are recurring, temporary, missing, offsetting or unexplained? Does meeting budget conceal a problem or opportunity? |
| 2. [Residential rental revenue](#analysis-explain-rental-income-and-the-occupancy-difference) | Rent levels, vacancy, lease-start timing, unit mix, concessions, billing and income recognition. Explain why occupancy and rental earnings differ, and whether apparent rent growth is sustainable. |
| 3. [Pricing, demand and leasing execution](#analysis-understand-the-leasing-pipeline-market-position-and-execution) | Achievable rents, competing offers, inquiries, tours, applications, signings, cancellations and actual move-ins. Distinguish a pricing problem from weak demand, poor follow-up, unavailable units or delayed readiness. Identify supported opportunities to improve earnings. |
| 4. [Renewals, expirations and turnover](#analysis-connect-renewals-expirations-and-turnover-economics) | Renewal pricing and retention reasons; concentrated expirations; turn cost, duration and readiness; renewal-versus-reletting economics. Determine whether keeping a resident or pursuing replacement rent offers better supported value. |
| 5. [Other and commercial revenue](#analysis-check-ancillary-and-commercial-income-against-actual-rights) | Parking, storage, pets, utility reimbursements, telecommunications agreements, commercial rents and recoveries, rent increases and unusual lease rights. Look for incorrect billing, missed contractual changes, underused opportunities and collection problems. |
| 6. [Collections and revenue quality](#analysis-reconcile-receivables-collections-and-actual-cash) | Whether earned income becomes cash; new versus older delinquency; payment plans; returned payments; write-offs and recoveries. A shrinking receivable balance does not automatically mean successful collection. |
| 7. [Expenses and service value](#analysis-major-expense-families) | Utilities; payroll and outside labor; turns; repairs; recurring contracts; marketing; administration and subscriptions; management fees; insurance and taxes. Examine rates, quantities, timing, allocations, delivered service and practical alternatives—not merely whether invoices are correct. |
| 8. [Capital work and property condition](#analysis-expense-capital-work-and-owner-value) | Spending versus phased budgets, commitments, unpaid costs, physical progress, expected final cost, completion timing and supported benefits. Identify delayed work, funding needs and operational consequences. |
| 9. [Accounting integrity and balances](#analysis-missing-costs-and-unusual-balances) | Missing invoices, accruals, prepayments, unusual balances, coding and adjustments. Separate a source or accounting problem from an operating problem before drawing conclusions. |
| 10. [Cash, debt and dated obligations](#analysis-build-a-dated-cash-outlook-and-connect-debt-correctly) | Available versus restricted cash, upcoming payments, reserves, funding timing, contractual tests and maturities. Detect shortages that a positive monthly or annual profit could conceal. |
| 11. [Forecast, budget and investment plan](#results-produce-a-supported-year-end-forecast) | Expected year-end results, changes from earlier expectations, meaningful scenarios and recurring findings that should alter future budgets or plans. Compare with original investment expectations when that could change an ownership decision. |
| 12. [Management performance, decisions and follow-through](#results-make-supported-manager-performance-findings-and-follow-them-through) | Supported praise or criticism, fair attribution, feasible corrections, owner choices and useful requests. Identify who acts next, what would demonstrate success, and what must remain open. |

This is a reading map of the connected monthly method. The linked sections retain their calculations, exceptions, source requirements and review standing. [Monthly results and follow-through](#results-review-the-work-before-sending-it-to-ownership) explains how Asset Management reviews the work, resolves material questions with the relevant parties and prepares the ownership report.

<a id="analysis-start-with-the-connected-method"></a>

### Start with the connected method

1. Establish the engagement, decisions, period and source coverage through [qualifying the monthly package](references/operating-methods/asset-management/procedures/AMG-21-01-REVIEW.md).
2. Scan the whole applicable package and meaningful income, expense, balance and operating groups using the comparisons below.
3. Distinguish a data or measurement problem from an operating explanation, then choose the smallest useful check.
4. Develop supported conclusions and proposed actions using the [meaningful-change investigation](references/operating-methods/asset-management/procedures/GW-OP-01-APPROVED-PROCEDURE.md); use this guide's family-specific methods to make that investigation substantive.
5. Carry effects into leasing, collections, cash, capital work, forecasts and owner decisions; keep the next actor and unfinished duties identifiable.
6. Check the conclusion against source evidence, independently reconstructed calculations and plausible contrary facts. Prepare recipient information and use the [release and closure method](references/operating-methods/asset-management/procedures/GW-OP-06-APPROVED-PROCEDURE.md).

A good month can finish with no new request. A missing bill can limit one improvement claim while the rest of the review proceeds. A correct invoice can still purchase poor service. An apparent cash recovery can depend on unpaid obligations. The method must distinguish these situations rather than return the same favorable status.

<a id="analysis-reading-route"></a>

#### Reading route

- [What the monthly review covers](#analysis-what-the-monthly-review-covers)
- [Responsibility, authority and existing methods](#analysis-responsibility-authority-and-existing-methods)
- [Whole-package coverage](#analysis-account-for-the-whole-applicable-package)
- [Evidence and information relationships](#analysis-represent-the-evidence-without-changing-its-meaning)
- [Investigation and comparison method](#analysis-analyze-each-meaningful-movement)
- [Useful periods and performance measures](#analysis-choose-comparisons-and-measures-for-the-question)
- [Financial records and unusual balances](#analysis-missing-costs-and-unusual-balances)
- [Major expense families](#analysis-major-expense-families)
- [Rental income and leasing](#analysis-explain-rental-income-and-the-occupancy-difference)
- [Collections and cash](#analysis-reconcile-receivables-collections-and-actual-cash)
- [Handoffs, verification and continuation](#analysis-carry-the-conclusion-through-people-corrections-and-verification)
- [Whole-month results, forecasts and follow-through](#monthly-results)
- [Builder acceptance and remaining decisions](#analysis-builder-acceptance-cases-to-specify)
- [Sources and receiving](#analysis-source-contributions-and-receiving)

<a id="analysis-responsibility-authority-and-existing-methods"></a>

### Responsibility, authority and existing methods

The owner receives a useful explanation of performance, outlook, decisions and material unfinished work. The property manager receives focused requests with evidence and a clear required return. Accounting receives specific discrepancies and treatment questions; it determines accounting treatment and makes its authorized postings. EnVero corrects its own extraction, mapping and analytical errors rather than asking accounting to change correct books.

Under Full Asset Management, EnVero leads the delegated owner-side response. The future Select Asset Management offer retains client owner or asset-manager leadership; it is not currently available, as [Business Direction](references/company/direction/01-business-direction.md#when-select-asset-management-becomes-available) explains. Qualified artificial intelligence or a human can perform permitted analysis, judgment and verification. Current financial methods retain material asset-management review and human-controlled external sending; this proposal neither removes those controls nor imposes a permanent manual approval for every future qualified action.

A task assignment creates no posting, payment, settlement, lease-change, legal or distribution authority. Routine property-management work continues under its existing arrangements. Ordinary clarification, recalculation and correction of EnVero's own errors remain included within scope; significance alone does not create a new fee. Substantial reconstruction, serious capital oversight and separately scoped specialist or transaction assignments retain their actual boundaries.

The vertical relationship is responsibility → process → detailed work. The horizontal relationship follows an actual matter through the people and methods needed to settle it. Both use the same sources and continuing case.

| Responsibility/process | This guide's contribution | Receiving or owning method |
|---|---|---|
| Establish reliable period records, process 21.1 | Apply conclusion-specific qualification; inspect meaningful omissions, coverage and relationships. | [Monthly package qualification](references/operating-methods/asset-management/procedures/AMG-21-01-REVIEW.md) and [revenue reconciliation](references/operating-methods/asset-management/procedures/AMG-21-02-REVIEW.md). |
| Correct source/accounting errors, process 21.2 | Identify affected conclusions and route supported discrepancies. | [Financial correction](references/operating-methods/asset-management/procedures/AMG-21-03-REVIEW.md); significant evidence recovery uses [the recovery guide](references/operating-methods/asset-management/procedures/GW-OP-02-APPROVED-PROCEDURE.md). |
| Diagnose financial and operating change, process 21.3 | Whole-month scan, comparisons, causal alternatives, selected investigation and stopping. | This guide applies the [selected-issue method](references/operating-methods/asset-management/procedures/GW-OP-01-APPROVED-PROCEDURE.md) and [recurring-service value method](references/operating-methods/asset-management/procedures/GW-OP-03-APPROVED-PROCEDURE.md). |
| Comparable reporting, process 21.4 | Supply qualified contributions, recipient information, sources and continuing obligations. | [Monthly results and follow-through](#monthly-results) develops comparable reporting and owner/property-manager outputs, AMG-21-06 and AMG-21-07, at proposed written-method scope. |
| Year-end and independent assurance, process 21.5 | Provide reusable qualified evidence and explained limitations. | Qualified accounting and assurance processes retain their separate responsibility. |
| Plans and value search, processes 12.2–12.3 | Identify supported opportunities and changed assumptions while retaining original plan. | Asset-plan and forecast owner receives the basis, alternatives and proposed revision. |
| Leasing and receivables, Domains 13–14 | Explain pricing, readiness, turnover and collection effects. | Existing leasing/collections cards and actual property-manager process. |
| Utilities and ancillary income, Domain 19; commercial/shared facilities, Domain 20 | Apply correct service, rights, recovery and allocation evidence. | Utility/ancillary and commercial methods remain distinct; obligations pass to Domain 25. |
| Cash and financing, Domains 22–23 | Supply dated obligations, receipts, restrictions and qualified scenarios. | Actual cash, funding, debt and covenant methods; no inferred transaction authority. |
| Maintenance/capital and delivery quality, Domains 15–18, 36–37 | Connect physical work, service quality, financial benefit, source correction and prevention. | [Commitment follow-through](references/operating-methods/asset-management/procedures/GW-OP-04-APPROVED-PROCEDURE.md), [physical/financial verification](references/operating-methods/asset-management/procedures/GW-OP-05-APPROVED-PROCEDURE.md) and their actual source owners. |

Use the [medium-level responsibilities](references/operating-methods/asset-management/responsibility-levels/MEDIUM-LEVEL-REVIEW.md) for the complete process map and the [service-card entrance](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/asset-management/service-cards/README.md) for each commitment and authority boundary. A card may contribute to several workflows; this guide does not replace the cards wholesale.


<a id="analysis-account-for-the-whole-applicable-package"></a>

### Account for the whole applicable package

The [property-document catalogue](references/operating-methods/asset-management/service-cards/property-document-catalogue.selected.json) retains current-own-portfolio P01–P23 under K194. Future-client applicability and formats are separately set. Its catalogue is a seed with remaining source/task reconciliation, not a guarantee of complete evidence.

| Evidence group | Exact report names and catalogue identities | Analysis connection |
|---|---|---|
| 1 — Financial records | P01 Financial Statements; P03 General Ledger; P16 Accruals Schedule; P02 Variance Report | Trace statements to ledger/account mappings; accrual/reversal periods; property manager explanation versus supported cause; preserve T12/cash-flow content where inside P01. |
| 2 — Leasing and occupancy | P05 Unit Availability; P06 Unit Availability Details; P07 Projected Occupancy Report; P08 Lease Expiration Report; P09 Lease Trade-Out Report; P21 Rentable Items Directory; P04 Rent Roll with Lease Charges; P10 Renewal Workbook / Renewal Log | Join unit/lease identities and distinct as-of/event periods. Availability, executed rent, forecasts, concessions and ancillary assignments answer different questions. |
| 3 — Receivables and collections | P11 Resident Delinquency Summary; P13 Aged Receivables / AR Aging; P12 DQ Tracker / Collections Report | Reconcile balances, credits/prepayments, actual receipts and dated follow-through; movement is not automatically recovery. AR means accounts receivable. |
| 4 — Payables and bank | P14 Payable Aging / AP Aging; P15 Bank Reconciliations | Tie liabilities/cash while preserving restrictions, commitments, due dates and forecast uncertainty. Bank reconciliation alone does not establish distributable cash. AP means accounts payable. |
| 5 — Market and operating context | P17 Market Survey; P18 Marketing Update; P20 Vacancy Condition Report / VCR | Asking versus achieved offers, funnel evidence, vacancy readiness and current snapshot versus financial period. A narrative activity report is not proof of attributable leases. |
| **Existing catalogue item missing from dashboard 20** | **P19 Weekly Report** | Preserve interim operating/leasing metrics, narrative and underlying attachments with the actual reporting week. Use it to identify changed conditions and follow-through, not silently substitute it for a missing monthly variance report. |
| **Existing catalogue item missing from dashboard 20** | **P22 Insurance Recap / Allocation** | Reconcile property allocation, policy period, formula, premium invoices and issued coverage. A favourable posting is not proof of reduced annual obligation or unchanged coverage. |
| **Existing catalogue item missing from dashboard 20** | **P23 Expense Adjustments Tracker** | Connect property/account correction, amount, explanation, date and status to actual ledger/bill/cash receiving. Tracking an adjustment does not prove it posted or was recovered. |
| Required content, not necessarily additional files | X1 Trailing 12-month statement; X2 Cash flow statement | K190 requires the content for deep financial review. Reconcile with P01 rather than demand duplicate standalone documents. |

The document list is a coverage aid, not a required dashboard layout. The previous dashboard is optional reference material: retain useful definitions and source relationships, then design the simplest useful recipient view with supporting detail. Reuse versus a fresh interface remains undecided; styling comes later. Apply the methods below to each relevant report and useful worksheet; receipt is not examination. A document may serve several conclusions. Avoid demanding duplicate files when the required content is already inside another qualified report.

Provider labels in the old dashboard distinguish SFTP, Accounting and RPM. Preserve actual responsibility when confirmed for an engagement; do not turn those historical labels into universal delivery channels or assume every property manager uses the same system.

<a id="analysis-conditional-supporting-evidence-beyond-the-recurring-reports"></a>

#### Conditional supporting evidence beyond the recurring reports

Reuse the catalogue's existing DOC-G01–G18 groupings. They already cover owner mandate; loans and amendments; issued policies; leases and commercial recoveries; plans/budgets/forecasts; condition and safety; capital work; property manager arrangements; vendor agreements; utilities/ancillary rights; tax and benefits; permits/program duties; access; prior decisions/open actions; transfer balances; market evidence; investor reporting; and transaction/post-close records.

For monthly design, the most consequential supplements are:

- Approved original budget and dated forecast versions, relevant owner objectives and the prior action baseline.
- Actual loan terms, amendments, servicer/reserve statements and obligation dates for debt/cash conclusions.
- Material invoices/contracts, service schedules, maintenance/turn and project records for selected cost, value or physical-outcome questions.
- Supported receipts and commitment/payment timing for cash conclusions; separate book cash from verified availability.
- Policy/endorsement evidence, tax bills/abatement terms and actual allocation bases when those changes affect costs or obligations.
- Commercial leases, parking/storage/telecommunications and other rights where the property has those arrangements.
- Applicable affordable-housing or other programme requirements only under the actual separately agreed scope. For programme-specific rent, assistance, reserve and transition methods, see [Affordable, assisted and specialized housing methods and examples](references/operating-methods/asset-management/responsibility-levels/AFFORDABLE-HOUSING-GRANULAR-WORKFLOWS.md).

These are applicability-driven evidence relationships. They are not a demand for every source every month or a new universal document package. A missing optional source should not stop supported work; a missing decision-critical source constrains the affected conclusion.

<a id="analysis-represent-the-evidence-without-changing-its-meaning"></a>

### Represent the evidence without changing its meaning

The following are information requirements, not prescribed database tables or a requirement to create a form for every field. Reuse existing records and store a fact once when several methods depend on it.

| Information | Required distinction and useful behavior |
|---|---|
| Review scope | Property, legal entity, reporting period, accounting basis, currency, permitted decisions, engagement and included population. Preserve original budget and later amendments separately. |
| Source identity | Original document/report, version, preparer, reporting filters, covered period, as-of date and supplied schedules. File names alone are insufficient to distinguish a revised report. |
| Dates | Separate transaction/posting date, service period, lease-effective date, balance as-of date, information-received date and forecast date when they affect meaning. Do not invent a missing date. |
| Examination | Received, examined for a named purpose, awaiting examination, not applicable, unavailable and prohibited remain distinguishable. A received statement is not proof its relevant schedules were reviewed. |
| Source relationship | Preserve entity, account, resident/lease/unit, invoice, payment and transaction relationships actually supported by identifiers. Record uncertain matches; do not join records solely because amounts happen to agree. |
| Reported and analytical values | Keep original reported results alongside separately identified analytical adjustments and their support. An estimate does not change the books or become verified savings. |
| Comparison | Measure definition, period, population, denominator, budget/forecast edition, exclusions and whether the comparison is actually supported. Show population changes separately from performance. |
| Finding | Evidence examined, relevant alternatives, supported conclusion, significance, remaining uncertainty and what would reverse or qualify it. Distinguish an attention signal from an established explanation. |
| Action | Proposed or authorized action, decision maker, responsible performer, current location of the work, receiving party, required return and next checkpoint. Unknown ownership is an unresolved assignment, not a silent default to the property manager. |
| Result | Keep source correction, accounting posting, physical work, service quality, cash effect, recurring economics and owner benefit separate. A corrected report can coexist with an unfinished preventive action. |
| Information for recipients | Owner decisions and material continuing matters; focused property-manager requests; specific accounting questions; supporting detail accessible to each permitted reader. Preserve confidential resident and client information by actual access rules. |
| Continuing work | Original commitment, latest checkpoint, partial return, unresolved dependency, monitoring/reopening condition and the next actor. A successor should be able to resume without rereading the entire conversation. |

Where the required data does not exist, identify the smallest additional evidence that would change the conclusion. Avoid asking for a whole package again when a particular invoice service period or lease-effective date would resolve the issue. Conversely, a conveniently available field is not an acceptable substitute for a different required fact.

<a id="analysis-analyze-each-meaningful-movement"></a>

### Analyze each meaningful movement

Use this shared method across expense families; the [expense-family sections](#analysis-major-expense-families) explain their consequential differences.

1. **Describe the observation.** Identify the account/category, actual dollars, comparator, covered period and limitations. Separate expense, service quality, missing obligation and balance questions. Avoid “overspending” until comparable scope is established.
2. **Identify the decision the answer could change.** A forecast revision, billing correction, service investigation, funding decision, monitoring condition or supported no action determines the evidence needed. A large known timing movement may require less work than a modest recurring failure with an approaching deadline.
3. **Develop plausible explanations.** Consider rate, quantity, mix, service days, periodic billing, accrual/reversal, credits, coding, scope, deferred work, market conditions and owner choices. Use relevant explanations rather than a ritual list.
4. **Choose the smallest discriminating check.** Match invoice service dates to accruals for a missing-cost question; match repeated symptoms to repair history; compare fee basis and eligible revenue to the agreement. Reuse existing evidence before asking for more.
5. **Explain the result and its reach.** Distinguish established cause, supported arithmetic explanation and unresolved hypothesis. Show actual dollars, recurring versus timing effects, and any cash/service issue surviving the variance explanation.
6. **Route the useful response.** The asset manager recommends or acts within the mandate. Accounting determines treatment and posts authorized entries. The property manager normally manages vendors and operations; portfolio procurement support is useful where it offers a real advantage within scope. Preserve current material-financial-review and external-sending controls.
7. **Stop or continue deliberately.** Stop when evidence is sufficient for the intended use, unresolved uncertainty would not change the conclusion, and surviving duties have an owner and return condition. Otherwise identify the next check or limit the conclusion. A reply, matching subtotal or exhausted time is insufficient alone.

Available outcomes remain **supported no change**, **monitor**, **action outstanding** and **limited conclusion**. An explained contract increase can close the variance question while leaving a renewal decision open. A corrected invoice can close the accounting discrepancy while a service complaint remains unresolved.

<a id="analysis-select-attention-investigation-and-requests-separately"></a>

#### Select attention, investigation and requests separately

Review every applicable major group and meaningful underlying lines; numerical flags supplement that coverage. Reconcile periods, population, native signs and duplicate subtotals first. Preserve original budget, the forecast known before the result, relevant history and a justified stable reference as distinct comparisons. Several comparisons flagging one event do not create several investigations.

**Current ordinary monetary screen — Matthew's direction, 1 December 2026.** For a comparable line with a valid positive comparison amount, calculate the dollar change as actual minus comparison amount. Keep its sign separate from whether the change is favorable or adverse. Select numerical attention only when the absolute change is **greater than the larger of $10,000 or 10% of that comparison amount**:

> Numerical attention when |actual − comparison amount| > max($10,000, 0.10 × comparison amount).

This replaces the earlier proposed “dollars OR percentage” screen for these ordinary monthly comparisons. Equality does not trigger the existing strict-exceedance boundary. Apply the rule to actual monthly amounts, not annualized display dollars. Each budget, prior-period or other justified comparison must qualify on its own basis. Measure-specific formulas, contractual requirements, safety, collection and covenant tests retain their own definitions and operators. A qualitative concern can select attention without crossing this numerical threshold.

Missing, zero, negative or incompatible comparison bases do not receive an invented generic percentage or a clean numerical pass. Keep supported dollar movements visible and explain why this ordinary positive-base screen is unavailable. Use applicable measure-specific definitions and qualitative judgment; do not silently substitute a dollar-only fallback. F-E01's accepted negative-budget presentation does not become a universal rule for expense or prior-period comparisons.

Record each setting's engagement, comparison family, units, period, operator, source, approval standing, version and responsible owner. [Matthew's current direction](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/records/approvals/README.md#monthly-screen-maximum-20261201) selects this rule for the monthly design; it does not establish calibrated performance on an actual property. [MFR-LOCAL-016](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/asset-management/evidence/accepted-procedure-context.selected.json) still requires contextually meaningful attention and explains that even $2,000 may be negligible depending on property size and the account. A flag selects an internal check, not an external request or an adverse performance finding.

<a id="analysis-current-screening-examples-and-earlier-candidates"></a>

##### Current screening examples and earlier candidates

| Positive comparison amount | 10% of that amount | Current threshold | Numerical result |
|---|---:|---:|---|
| $50,000 | $5,000 | $10,000 | A change of exactly $10,000 does not cross; $10,001 does. |
| $100,000 | $10,000 | $10,000 | The two components are equal; a change must exceed $10,000. |
| $200,000 | $20,000 | $20,000 | A $15,000 or $20,000 change does not cross; $20,001 does. |
| $5,000 | $500 | $10,000 | An $8,000 change does not numerically cross, even though it is 160%. Context can still warrant attention. |

The rule can reduce low-dollar, high-percentage flags and high-dollar, low-percentage flags. Continue reviewing every applicable major group, recurring problems, missing costs, unsupported improvements, deadlines and other qualitative concerns. A threshold crossing may end after a simple internal explanation; a smaller issue may still require action.

Keep the screen on reported, qualified actuals distinct from a possible correction. If a supported missing-cost estimate could change the numerical result or another decision, show the reported result and the conditional range separately. An unknown missing amount is not zero, and a reported amount below the threshold is not an all-clear for incomplete cost coverage. Investigate the specific missing evidence internally first. Prepare a focused request only when the consequential distinction cannot be resolved from available records. Replace an estimate when evidence arrives and refresh only affected conclusions, forecasts and existing cases.

**Illustrative missing-cost case:** a valid $50,000 comparison gives a $10,000 threshold. Reported cost of $59,000 gives a $9,000 movement below it. A supported possible $0–$4,000 omission gives a conditional $59,000–$63,000 total and $9,000–$13,000 movement. The reported result has not crossed; unresolved cost coverage could change it. Do not book the upper estimate as actual or claim a confirmed crossing. Check service periods, adjacent postings, accruals and existing explanations first; accounting decides treatment. Missing or unsupported amounts remain unknown.

A supported range may lie wholly within, wholly beyond or across the threshold. If a signed movement range crosses zero, consider the whole range rather than only endpoint magnitudes. An uncertain comparator is a separate basis problem, not permission to use its midpoint. A named limitation is enough when a range adds no decision value; waiting for this evidence need not hold unrelated work.

The earlier candidates remain history, not competing active defaults:

| Earlier proposal | Original purpose and limit |
|---|---|
| A: 15% or $2,500, exceed either | Historical T-F02 numerical comparator. T-F02 remains **On file**, not universally approved; its original scope was month-over-month. Its automatic request action was not adopted. |
| B: 15%, with a dollar setting equal to 1% of original approved monthly budget operating income | Earlier property-scale trial proposal. The 1% was not accepted policy or accounting materiality. An unsuitable, nonpositive or missing budget made it unavailable. |

Under the earlier B proposal, budget operating income of $100,000 produced a $1,000 setting and $400,000 produced $4,000. Under the earlier percentage proposal, a $100-to-$150 line flagged at 50%; a $40,000-to-$42,000 line changed 5%. These describe those earlier proposals, not today's rule.

Historical test results retain the exact settings tested. If the current rule is evaluated, use the same qualified inputs where available and examine consequential misses, useful internal findings and recipient burden, not flag counts alone. Do not claim that an old test validates the new setting or search many values until past months look ideal. A later material change to this reviewed rule returns to Matthew with its evidence and effect.

**Existing rule scope needs explicit binding.** In the [threshold register](references/operating-methods/asset-management/service-cards/09_threshold-register.md), T-D02 remains **Ruled** for watch below 15% and alert below 8%, while F-D02 requires applicable client/loan settings and rejects a generic 15% alert or automatic lender contact. T-F09 also remains **Ruled** at its recorded historical scope, while F-E04's later clarification rejects automatic use of old category bands and requires comparable context. Preserve both statuses and qualifications. The source owner must establish applicable ruling, measure and property/loan scope before configuration; neither universal applicability nor universal rescission is established here. Ordinary supported analysis can proceed. Forward covenant headroom and year-end forecast work belong in [monthly results and follow-through](#monthly-results), using the maintained formula definitions.

<a id="analysis-prioritize-and-combine-related-issues"></a>

##### Prioritize and combine related issues

Qualitative attention applies regardless of dollars to credible safety or essential-service concerns, time-critical obligations, projected cash shortfalls, approaching covenant issues, unexplained missing recurring costs, unsupported apparent improvements, consequential source contradictions and possible misuse. A concern does not establish a breach or fault. Prioritize the earliest decision or harm date, then consequence and reversibility, supported recurring exposure and opportunity to act. Weak evidence defines the next check; it does not turn an urgent unknown into low risk.

For recurrence, identify the same issue or supported driver, rather than treating every charge in an account as one fault. A proposed rehearsal setting is a second consecutive comparable month of unexplained adverse movement against the same stable reference; recurrence after an apparent fix and related small events over their supported service interval also select attention. Two observations are a test setting, not a reason to wait on an established consequential first occurrence. Do not reset the stable reference merely to make drift disappear or count overlapping windows as independent observations.

Group signals by the underlying obligation, service, lease event or supported cause. One insurance payment may explain expense, prepaid balance and cash movement in one matter. Keep unrelated causes separate even if they share a vendor. Preserve gross effects and distinct duties before any net explanation. Reuse the existing case and deduplicate questions across financial, leasing, collections and cash work.

<a id="analysis-deepen-only-where-the-answer-could-change-useful-work"></a>

##### Deepen only where the answer could change useful work

Apply the seven-step investigation above first to available evidence. Deepen when a plausible unresolved explanation could change a forecast, correction, operating response, recovery, owner choice, obligation or supported assurance conclusion. Name the alternatives and choose the smallest discriminating check. For apparently low utility expense, a true reduction and a missing bill imply different results; invoice coverage, accruals and adjacent postings may distinguish them before any operational request.

Prepare a request only when deciding evidence is unavailable internally, the return could change the conclusion/action and the recipient owns the evidence or action. State the observation, evidence already examined, supported explanation and uncertainty, precise missing return, affected decision and timing. Do not request supplied information again. Bundle related questions without burying urgency. MFR-LOCAL-008 retains its scoped two-business-day substantive initial response for the discussed material exception after internal review; agree final investigation timing separately, and surface urgent risk sooner. Existing external-sending controls remain.

Attention selects a check; investigation evaluates explanations; a request obtains missing evidence or an owned action. An adverse performance finding requires affirmative evidence of the actual obligation, responsible party, supported failure and relevant contrary, owner and market evidence. A numerical crossing proves none of these.

Stop further analysis when evidence suffices for the intended decision, credible remaining alternatives would not change it and consequential duties remain owned. A known timing explanation can close while the unpaid bill or service obligation stays open. Monitor only with a named expected observation, current actor and dated checkpoint or event, such as the next invoice, clearing result or repair verification. Generic “watch” is insufficient. Preserve a limited conclusion when decisive evidence is unavailable. An effort limit can justify explicit deferral or scope review, never a claim that risk is resolved. Reopen on contradiction, recurrence, missed checkpoint, changed assumptions/rights or material source correction.

<a id="analysis-test-usefulness-and-burden-without-confusing-flag-counts-with-quality"></a>

##### Test usefulness and burden without confusing flag counts with quality

Evaluate the current owner-directed rule against a qualified historical edition where available, with missing coverage visible. Keep any comparison with earlier candidates explicitly labeled by the exact setting tested. Compare unique matters after deduplication, explanations resolved internally, useful investigations, justified prepared requests, repeated/unnecessary requests and review effort. Distinguish measured time from effort estimates, and EnVero's burden from work transferred to the property manager.

Review known consequential cases and evidence from both flagged and unflagged groups, including favorable changes, small/zero/negative bases, seasonal items, missing costs, repeated small events and qualitative overrides. Reviewing flags alone cannot detect misses. Evaluate missed risks by consequence as well as count. If useful, examine modest sensitivity around the current setting to expose unstable selections and significant matters just below a boundary. Sensitivity work does not change the reviewed rule.

Flag volume is not a false-positive rate. Two historical months and absent later investigation labels cannot prove which flags were false or which unflagged matters were safe. A benign result can still justify an inexpensive check. Label unresolved outcomes unresolved; missing follow-up is not evidence of safety. Select settings from supported case evidence and the usefulness/burden tradeoff, not the fewest alerts. Avoid optimizing to July/August; retain another period or contrasting known case as a check where available. A short retrospective rehearsal cannot establish seasonal validity or operational reliability. Record actual tests separately from proposed cases and unperformed work. Later authorized use should revisit missed issues and overrides through the configuration owner, without silently changing policy.

<a id="analysis-favorable-adverse-and-offsetting-signals"></a>

#### Favorable, adverse and offsetting signals

Apply the same reasoning to favorable movements. Low expense may reflect efficiency, credits, missed invoices, a vacant position, unperformed work or inappropriate classification. High expense may reflect legitimate service expansion, necessary repair, an unfavorable contract or source error.

Inspect offsets: lower payroll with increased outside labor, lower repairs with an older backlog, higher utility cost with stronger recoveries, and improved net operating income without cash support. Net movement must not conceal distinct service or collection problems. Do not count the same benefit twice or attribute market/owner effects to property manager performance.

Budget compliance does not settle the question. Repeated drift, worsening service, impending obligations or unsupported improvement can matter within budget. An alert selects attention; it is not an automatic investigation, breach, request or finding of fault. Current property-specific settings and qualitative consequences govern. Threshold rows labelled “On file” are not blanket adopted policy.

Owner objectives means the actual approved priorities and constraints: for example, preserving cash for a known maturity, improving service and retention, completing an agreed renovation, or maintaining a supported distribution objective. Identify the source and current authority; do not invent a target from a generic owner profile. An objective helps assess a result but does not override a restriction or make an unsupported forecast true.

For attribution, keep owner funding or approval delay, market effects, property-manager execution and unknown causes separate. Preserve the full observed financial effect while using supported ranges rather than invented causal splits. Correct an earlier attribution when dated owner evidence changes it; that does not automatically exonerate all unrelated manager conduct.

<a id="analysis-compare-trends-without-false-precision"></a>

### Compare trends without false precision

Each comparison needs a named question, compatible period/population and correct definition. Actuals, mechanical annualized pace, forecast and stabilized assumptions remain separate.

| Comparison | Useful question | Required treatment |
|---|---|---|
| Actual versus original budget | How did results differ from the approved plan? | Same scope/period/population; retain original budget when forecasts change. Apply the correct dollar and percentage definitions. |
| Actual versus prior forecast | What differed from the expectation in force before the result? | Retain forecast edition and knowledge date. A later forecast cannot imply the result was anticipated. |
| Equal-length adjacent periods | Has recent activity changed? | Consider seasonality, service days, billing cycles, close status and one-offs. Missing history must not silently change the comparison. |
| Same period prior year | Does a useful seasonal comparison change the explanation? | Actual compatible history and relevant weather, service, rate and population changes. One prior year is context, not proof of a normal pattern. |
| Short versus long rolling periods | Is recent pace departing from accumulated history? | Label overlap; distinguish entering month, exiting month and restated common months. Overlapping windows are not independent observations. |
| Stable reference | Is deterioration disappearing into a moving average? | Keep the supported original reference and rationale. Amend it visibly when a real structural change makes it unsuitable. |
| Comparable managed properties/market | Is cost or service unusual against a defensible reference? | Explain geography, age/condition, scale, service, scope, mixed use, period and book differences. A peer gap selects investigation; it does not establish attainable savings. |

The earlier dashboard comparison design contributes the actual/annualized separation, rolling-window methods and population controls stated here. For example, August versus the preceding three-month mean requires May–August; adjacent three-month means require March–August. May–July versus June–August overlaps and mainly reflects entering/exiting months, with restated common months separated. Thirteen months do not supply a prior-year trailing-twelve comparison. Do not manufacture monthly budgets from a year-to-date budget. Historical pilot coverage and dated-unit snapshots are not reusable population rules; the later F-E04 ruling controls those comparisons.

<a id="analysis-choose-comparisons-and-measures-for-the-question"></a>

#### Choose comparisons and measures for the question

Matthew agreed to useful multi-period comparisons and selective use of the measures library on 1 December 2026: show what helps the reader, with further detail available by selection or request. Keep required analytical coverage separate from what is displayed. The following applies that direction within the existing monthly method; it does not approve every library formula or prescribe a new dashboard.

**Put amounts on the same basis.** For recurring income, expense and net operating income, examine current-month actuals against the same month's original budget and the forecast prepared before its results. Select the preceding month or preceding three- or six-month average where qualified history helps explain recent movement; every available window need not be calculated or displayed. The preceding averages exclude the current month; label their exact dates. Add the same period last year and trailing twelve-month actuals when seasonality or a longer reference changes the explanation. Retain a relevant contrary comparison rather than choose only the most favorable window. Missing history limits that view without stopping supported current-month work.

An annualized view puts eligible flows on a common annual scale: one complete month's amount × 12; the latest three complete months' total × 4; the latest six × 2; twelve complete months' total without scaling. These latest windows include the current completed month. Show covered dates so they cannot be confused with the preceding averages. This is an optional pace comparison, not extra evidence of a trend and not a forecast. Keep reported figures beside any supported analytical adjustment; annual bills, missing accruals, unusual repairs and one-time income cannot silently become recurring assumptions. Balances, ratios, contractual tests and changing populations retain the rules below.

Compare the revised full-year forecast with the original full-year budget and prior full-year forecast under [the forecast method](#results-produce-a-supported-year-end-forecast). A short-period annualized pace beside that outlook is explanatory context, not a like-for-like forecast error. Explain the seasonal, timing, rate, volume or known future changes that account for the difference. Retain the earlier forecast for the current month's actual-versus-expectation test.

**Use the library to answer ownership questions.** The [measures library](references/operating-methods/asset-management/measures-and-calculations/EnVero_KPI_Framework.md) and [calculation specification](references/operating-methods/asset-management/measures-and-calculations/EnVero_Calculation_Spec.md) own definitions and their standing. The table selects useful applications, not a compulsory list of report tiles. Review applicable areas using available evidence; calculate a deeper diagnostic when it can change the conclusion, required action or confidence in the result. Reuse a supported calculation across views.

| Area and ownership question | Useful starting evidence and comparison | Deeper measure or connection when it helps |
|---|---|---|
| Income, expense and net operating income: what changed, and does it matter? | Monthly and year-to-date actuals, original budget, prior forecast and meaningful line-item drivers; recent averages and seasonal history as above. | Same-property growth, expense ratio and supported rate/quantity changes. Preserve offsetting line items, adverse and favorable causes, and an unexplained residual; a satisfactory total is not the whole result. |
| Recurring costs: are we paying more for the same useful service? | Comparable categories, invoices, service periods, current rates and delivered work; annual expense per unit under the accepted population rule. | Matched consumption, staffing/outside-labor substitution, work-order backlog, vendor terms and suitable portfolio peers. Flat owner utility cost can hide higher resident burden; lower repair cost can hide deferred work. |
| Leasing and revenue quality: will current activity support future earnings? | Physical/economic occupancy, signed rent changes, concessions, renewals and vacant-unit readiness, on their distinct dates and cohorts. | Achievable market rent, lease-expiration concentration, forward availability, lead-to-lease conversion, marketing cost per lease and completed-turn cost/duration. Separate a signed lease from commencement, earned income and cash receipt. |
| Collections and other income: is earned income becoming cash? | Same-cohort rent collection, aged balances, actual receipts and payment-plan follow-through; supported charges and rights for ancillary/commercial income. | Cure, write-off/recovery and legal-case timing; parking, storage, utility recovery and other rights that may be unbilled or underused. A smaller receivable or a large fee is not automatically improved recurring revenue. |
| Liquidity and debt: can the property meet its obligations in time? | Accessible funds, dated receipts/payments, payables, reserves, forward cash needs and each applicable contractual test. | Covenant cushion, reserve runway, required-deposit timeliness and meaningful refinancing/maturity scenarios. Match actual eligible deposits to their contractual due dates under F-C05/F-C06; an adequate ending balance or eventual full funding does not prove timely compliance. A twelve-month income pace cannot replace the agreement's test. |
| Capital work and condition: are cost, progress and benefit on course? | Approved scope, phased spending plan, committed/invoiced/paid costs, verified progress and expected final cost under [capital work](#analysis-expense-capital-work-and-owner-value). | Reserve access, schedule effects, deferred maintenance and supported project benefit after completion. Annualizing irregular project spending is not a project forecast or proof of savings. |
| Outlook and owner value: should the plan change? | Expected year-end result, changes from the prior forecast, owner objectives, important cash/debt effects and existing action results. | Meaningful alternative scenarios, durable budget changes and worthwhile revenue/service/cost opportunities. When recurring performance challenges the investment thesis, compare the actual/latest outlook with the original approved investment case on compatible bases under F-P15. Do not require monthly valuation/return recalculation; missing original underwriting limits that comparison only. |
| Portfolio, obligations and continuing work: what might totals or quiet metrics conceal? | Each property's exceptions, compatible combined contributions, prior unresolved duties and deadlines in the existing obligation records. | Repeated small losses across months/properties; expiring tax benefits; insurance/lease/vendor terms; loan and lender-reporting dates; permits, violations, notices and applicable program duties. Receive threatened/overdue obligations and source/payment-control exceptions from their owners. Do not repeat every specialist review or assume a quiet financial line means its obligations are satisfied. |

For a selected measure, preserve its formula identity and standing, source edition, period/population, comparison basis and useful next decision with the existing analysis. Distinguish a supported result from an unavailable input, an unresolved method, an inapplicable measure and an optional view that has not been calculated. No hidden or uncalculated measure receives an all-clear. Event-driven acquisition, disposition, fund and other specialist measures stay in their owning workflows unless a current monthly decision needs their contribution; this does not broaden the engagement.

Before release, check the table's applicable questions against the existing package and open matters. Look for missing insight as well as numerical exceptions: an unsupported improvement, a worsening trend absorbed by a rolling average, several small recurring losses, an offsetting revenue/expense change, delayed capital work, an approaching obligation or a useful opportunity without an actor. Use the existing case and gap record, not a separate checklist submission or one new case per measure. The [recipient-view rules](#results-show-useful-findings-first-and-keep-detail-available) determine what appears first.

**Illustrative comparison, not property evidence:** current-month repairs are $18,000; the preceding three complete months total $36,000. The monthly comparison is $18,000 against $12,000, a $6,000 increase. Its ordinary monetary screen does not cross the $10,000 minimum. The current-month annualized pace is $216,000; the preceding-three-month pace is $144,000. That $72,000 annualized difference is neither an actual monthly loss nor a forecast and must not trigger the monthly dollar screen. A latest-three-month view including the current month needs its own three source months. A recurring leak or service failure can still warrant investigation on its evidence below the monetary screen.

<a id="analysis-calculation-applications-the-builder-must-preserve"></a>

#### Calculation applications the builder must preserve

The [calculation specification](references/operating-methods/asset-management/measures-and-calculations/EnVero_Calculation_Spec.md) owns these expressions and qualifications. This section explains their application. The specification is a working draft containing both scoped owner rulings and proposed technical contracts. A formula identifier or its use here does not make every input convention accepted. Preserve the entry's exact standing, version and unresolved conditions in the builder handoff; separately identify the accepted business definition, proposed calculation detail and property-specific configuration. No draft technical contract becomes an operating default merely because its arithmetic reconciles.

- **Net operating income against budget — F-E01:** retain reported/recomputed figures, supported adjustments and original budget. Positive-budget percentage uses the budget base. Accepted negative-budget presentation uses absolute budgeted loss and explains improvement/deterioration; zero budget has no percentage. That does not change F-R07's nonpositive-prior rule.
- **Signed driver bridge — F-E01:** sum nonoverlapping income changes less expense changes. Retain basis/classification adjustments and unexplained residuals. Do not add a subtotal and its children or add a detailed decomposition on top of its line contribution.
- **Optional rate/quantity detail — F-E01:** only for a supported rate-times-quantity component: rate effect = (r1 − r0) × q0; quantity effect = r0 × (q1 − q0); combined effect = (r1 − r0) × (q1 − q0). These sum to r1q1 − r0q0. For an expense measured as positive cost, reverse each contribution's sign for its net operating income effect. Reconcile native debit/credit signs and signed adjustments first; normalize once, and do not reverse a contribution that is already expressed as its signed income effect. Separate mix, scope and statement residuals. Arithmetic does not establish who caused the result.
- **Expense ratio — F-E02:** matched operating expense divided by matched operating income, under the stated reserve convention. Reserve transfers are not automatically expense. Nonpositive/missing income prevents the usual ratio. Portfolio ratios use compatible sums, not an unweighted mean of percentages.
- **Controllability — F-E03:** retained candidate expressions do not place whole categories outside management influence. External utility rates can coexist with avoidable consumption. The denominator convention retains draft qualifications. Show dollars and supported causes rather than inventing a categorical default.
- **Annualized flows:** eligible full-period flow × 12 / complete covered months, once. A missing month is not zero. A supported complete year-to-date total can support its own pace without supplying missing monthly detail. Partial/stub periods need a separate accepted method. Timing and one-offs remain present; annualization does not establish recurring cost or a forecast.
- **Balances and ratios:** dated cash, debt principal, receivables, deposits and balance-sheet amounts are not annualized. Recompute ratios from compatible operands. Changing display cannot change an actual-period-dollar alert or substitute short-window net operating income into a debt test.
- **Same-store growth — F-R07:** freeze the disclosed comparison pool; show acquisitions, exits, unavailable evidence and major scope changes. With nonpositive prior net operating income, the percentage is not meaningful under K570. Show dollars and improvement/deterioration; do not import the negative-budget rule.

<a id="analysis-annual-cost-per-unit"></a>

#### Annual cost per unit

F-E04 and **EPU-BASELINE-FINAL-R01, 16 October** require original population versus actual new full-unit population, with corresponding expenses. Current actual final count applies going forward. For constant supported population and complete months, annualized expense per unit = expense / units × 12 / months. Retain actual monthly/year-to-date dollars and meaningful underlying categories.

Do not divide historical partial-population expenses by the final population to imply efficiency. Inseparable mixed ramp-up year-to-date expense supports actual totals while limiting before/final comparison. Optional ramp-up detail can show additions and corresponding costs. A blended/time-weighted denominator is not the approved primary substitute. Vacancy does not remove units from inventory; planned units are not actual inventory.

For pooled comparisons, sum expenses for comparable categories and a common period, apply the common annualization, then divide by summed corresponding eligible units. Exclude an unsupported property's numerator and denominator together. Keep supported whole-property dollars when mixed-use allocation prevents residential cost-per-unit analysis. Sortable arithmetic does not justify ranking unlike properties.

Apply that coverage check by family: missing utility expense excludes that property's utility amount and matching units from the supported utility comparison, without erasing its adequately supported repairs. Show changed coverage between periods; summing family ratios with different populations does not create a valid total-expense ratio. Unknown cost remains unknown, not zero.

<a id="analysis-missing-costs-and-unusual-balances"></a>

### Missing costs and unusual balances

<a id="analysis-recurring-costs-accruals-and-prepayments"></a>

#### Recurring costs, accruals and prepayments

Start from expected service and existing evidence. Recurring contracts, billing cycles, prior postings, completed work and open payables may reveal missing current cost coverage. This does not require a separate schedule for every account.

For a consequential omission, search the service period and relevant adjacent postings for the invoice/vendor, alternate account, accrual, reversal, credit or payable. Distinguish missing expense, other-period timing, already-recorded cost, import error and unperformed work. Do not assume a universal one-month lag. Request the narrow missing evidence after inspecting what is available.

A supportable analytical estimate needs its basis, amount/range, coverage and sensitivity beside the reported figure. It remains separate from the ledger and accounting recommendation. Qualify a favorable claim if the missing amount could reverse it. If reliable estimation is impossible, keep an unknown; do not insert zero.

For prepaid/accrual movements, connect opening balance, supported additions, releases/reversals, settlements and closing balance. Identify service periods and potential duplicate costs in other accounts. A reversal without an invoice may be correct, premature or offset elsewhere; sign alone does not decide. Accounting owns treatment. Pending corrections remain connected to historical explanations, forecasts, obligations and prior recipients.

<a id="analysis-balance-sheet-and-below-operating-income-differences"></a>

#### Balance-sheet and below-operating-income differences

Use targeted checks when movement, age, sign, lack of support or intended use makes them consequential. The distinction between period earnings, dated balances and cash flows is supported by the [SEC's financial-statement guide](https://www.sec.gov/investor/pubs/begfinstmtguide.htm). Actual accounting treatment remains with qualified owners and applicable records.

| Balance/movement | Discriminating work | Receiving responsibility |
|---|---|---|
| Receivables, credits and allowances | Preserve gross owed amounts/credits before supported netting; reconcile charges, receipts/applications, reversals and write-offs to the subledger. | Collections methods receive the supported population; lower net balance alone cannot prove better collection. |
| Payables and accruals | Identify counterparty, service period, dispute, settlement and actual due information; test duplicate/credit relationships and existing accruals. | Accounting confirms treatment; cash planning receives one dated obligation with uncertainty, not duplicate deductions. Aging is not a due date. |
| Prepaid taxes, insurance or contracts | Reconcile covered term, paid amount, additions, expense recognition, refunds and remaining balance. | Lower postings support a forecast reduction only when the underlying obligation supports it. |
| Deposits and restricted balances | Identify what is held, for whom, applicable restriction and reconciliation to support. | Cash methods receive amount/restriction; account labels do not establish legal availability. |
| Related-party due to/from | Match entity, counterparty, purpose, date and corresponding records; distinguish timing, accounting mismatch and actual funding. | Authorized accounting/funding owner resolves it; no inferred netting or transfer authority. |
| Clearing, suspense and old amounts | Trace origin, expected clearing event, subsequent movement and owner; check if recurring new entries obscure an older unresolved item. | Obtain support/correction. Zero net change does not mean the balance is resolved. |
| Fixed assets, construction in progress and depreciation | Tie additions/disposals/reclassifications to project/asset records and policy; distinguish gross cost, accumulated depreciation and noncash charges. | Accounting owns treatment; capital owner verifies physical status. A dollar cutoff alone does not determine capitalization. |
| Debt, financing costs, equity and distributions | Tie gross movements and dates to actual statements and authorized transactions. | Cash/financing methods distinguish principal, interest and other changes. Debt-balance reduction alone does not prove principal paid; a distribution entry does not prove cash delivery. |

Preserve unsupported opening balances and use the existing evidence-recovery method. Do not manufacture a clean bridge. Reconstruction beyond ordinary clarification may require a scope decision; materiality alone does not automatically include or exclude it.

<a id="analysis-connect-each-family-to-the-monthly-result"></a>

### Connect each family to the monthly result

This practical guide to depth and stopping receives the earlier November proposals. Use it with the detailed methods below and [Monthly results and follow-through](#monthly-results). It is not a requirement to open a separate case for every row.

| Area | Deepen when | Sufficient stopping or limited outcome | What reaches the whole-month result |
|---|---|---|---|
| Overall income, expense and net operating income | A signed driver bridge has an unexplained consequential residual, incompatible population or offset hiding deterioration. | Compatible nonoverlapping components explain the result; retain any residual and its consequence. | Monthly/year-to-date position, major drivers and the degree of support for the outlook. |
| Residential rent, occupancy and concessions | Commencement differs from plan, vacancy or concessions are duplicated, occupied stock improves without supported earnings, or pricing evidence conflicts. | Dated lease events and rental bridge explain the effect sufficiently. Signing and month-end occupancy do not prove earned or collected income. | Earning-period assumptions, realistic leasing outlook and specific execution issues, if supported. |
| Renewals and turns | Supported market gap, expiration exposure, poor readiness, repeated work or incomplete matched costs could change the choice. | Existing common-horizon model and comparable evidence support the interpretation; cost gaps remain assigned. | Renewal/turn cost, capacity and downtime assumptions. Their starting directions are now agreed; remaining detailed conventions and actual evidence retain their own review needs. |
| Collections | Write-offs conceal new exposure, payment promises fund a necessary obligation, repeated lateness worsens or balances use incompatible cutoffs. | Matched movements and actual collection handling support the explanation; unpaid accounts continue in the existing collection process. | Expected receipt timing, supported loss assumptions and cash sensitivity; no promise labeled cash. |
| Commercial and ancillary income | Actual rights, occupied inventory, effective dates, billings or recoveries fail to reconcile. | Relevant executed terms and schedules explain the difference, or a precise rights/coverage limitation is retained. | Supported future earning changes and actual notice, billing or collection duties. |
| Utilities and reimbursement | Unexplained usage, incomplete billing cycles, uncertain recovery lag or weakening collections survive a flat net cost. | Rate, consumption, service days and matched recovery explain the concern; no consequential operational issue remains. | Continuing cost and recovery assumptions, unmatched newest interval and any useful operational follow-up. |
| Payroll and outside labor | Lower payroll coincides with outsourcing, backlog, overtime or unfilled required service. | Comparable compensation periods, staffing/service coverage and related costs explain the result. | Full relevant labor outlook and service-capacity limits; no automatic efficiency finding. |
| Contracts, fees and administration | Incorrect base/allocation, overlapping charges, poor service or a decision deadline matters despite correct billing. | Permitted charge and appropriate delivered service are sufficiently supported; reuse stable verified terms. | Ongoing obligation, renewal/change opportunity and any correction. Billing resolution need not close service concerns. |
| Repairs, maintenance and supplies | Repeated symptoms, deferred necessary work, unsupported stock purchases or meaningful quality concerns arise. | Existing work descriptions and proportionate evidence establish separate reasonable jobs or adequate resolution. | Required remaining work, cost exposure and service outcome. Avoid reconstructing routine jobs or every minor supply. |
| Marketing, mini-models and resident activities | Spend, inventory, offer, timing or outcomes are mismatched; a material incentive's cost remains unknown. | Purpose, proportionate cost and relevant evidence support the choice. Qualitative benefits can suffice without invented financial causation. | Supported incentive/marketing assumptions and qualified benefits. Rentable staged units remain rentable. |
| Insurance and taxes | Low expense conflicts with policy/bill obligations, coverage changes, renewal terms or payment requirements. | Obligation, accounting period and payment/reserve relationship are sufficiently supported. | Real future cost and cash changes; no savings or distributability inferred from low postings. |
| Balances, cash and debt | Unexplained balances, inaccessible funds, omitted commitments, uncertain receipts or changing tests affect the decision. | Defined supported balance and dated obligations answer the particular use; unavailable terms qualify dependent conclusions. | Interim low points, year-end cash, covenant outlook, maturity/funding decisions and limitations. |
| Capital work | Cost, commitment, payment and physical completion disagree; a required phase or approval threatens operations or funding. | Correct financial position and qualified physical status are separately established; surviving work remains with its owner. | Expected cost to complete, dated funding, downtime and benefit assumptions without duplicate payments. |
| Plan, budget and continuing cases | Persistent drift, repeated misses, changed objectives, overdue actions or unreceived corrections affect the property. | A supported forecast/decision and accountable continuation exist, including justified no change. | Year-end result, next-budget changes, decisions and all material open/monitored work. |

A normal service explanation can end in the review itself. Use an existing case when the matter needs a continuing decision, action, cross-person handoff or material unresolved outcome. Do not create a case for every metric. Urgent risks use their actual response route before the next monthly review; routine independent work continues while one conclusion is limited. This preserves MFR-LOCAL-033's balance of full relevant coverage and proportionate burden.

<a id="analysis-major-expense-families"></a>

### Major expense families

These deepen G01 and G05–G12, without creating new cards. G02–G04 income work connects through the signed performance bridge and companion leasing/collections methods. Shared investigation/stopping rules apply throughout.

<a id="analysis-utilities-and-reimbursement--g01"></a>

#### Utilities and reimbursement — G01

Compare actual service intervals, meter/account scope, consumption, units, rate components, service days, estimated readings, credits and relevant occupancy/weather changes. Higher cost may reflect price, consumption, a longer interval, catch-up reading or added service. Match explanations to bills before asserting a leak, poor management or a saving. Weather is context unless a supported method establishes normalization.

Invoice and consumption comparisons distinguish rate from quantity. Investigate repeated estimates or unexplained use through the operating owner and relevant work/inspection evidence. Do not assume utility cost varies directly with occupied units or that a simple average rate reproduces fixed charges and tiers.

F-R09 requires expense and recovery income for the same underlying service months/categories, reconciled to posting dates. Six complete matched months are preferred; shorter supported coverage can be useful. Preserve the newest unmatched gap. Statement recovery, resident billing and collected cash remain separate. T-R19's current owner floor/goal applies with its matching qualification and grants no billing authority.

A flat net owner cost does not eliminate waste or collection concerns. An authorized improvement compares realistic first-year and steady-state effects, installation/setup, administration, permitted recovery, collections and ongoing cost. Do not count the same dollars twice. A resolved timing question can close while the service or collection obligation remains open.

MFR-LOCAL-017 preserves meaningful resident-cost consequences as well as waste, service and collection concerns: flat owner net utility cost does not dispose of them. Use existing property-level evidence and targeted checks where the consequence matters, without routinely reconstructing every resident charge. Explained rates, normal use and dependable recovery with no meaningful consequence can finish with monitoring and no new case.

<a id="analysis-payroll-and-outsourced-labor--g05"></a>

#### Payroll and outsourced labor — G05

Match pay/service periods, wages, overtime, benefits, bonuses, taxes and temporary labor. Review aggregate staffing/service arrangements; personal payroll detail is used only when necessary and permitted. Three-payroll months, vacant roles and delayed bonuses can change expense without changing efficiency.

Compare related outside labor so savings do not merely move accounts. Identify actual hours/service coverage, rates, shared assignments and documented allocation. Apply rate/quantity detail only to genuinely compatible components; benefits and other charges remain separate.

Connect cost to backlog, readiness, overtime, resident response and vendor use. The next check for lower staffing expense is covered service and operating consequences, not a default headcount reduction. Unsupported allocation goes to its source owner. Asset-management analysis does not alter employment/payroll authority.

<a id="analysis-turns-and-make-ready--g06"></a>

#### Turns and make-ready — G06

The monthly result must connect turn count and cost so the owner can understand cost per turn, as MFR-LOCAL-025 requires. Preserve recorded accounting charges and the agreed matched completed-turn starting view. Identify actual events, routine make-ready, damage, elective renovation, work in progress, vendor/material costs and credibly allocated internal labor. Current postings may belong to earlier turns; current completions may lack final invoices. Unknown cost is not zero. No completions means no completed-turn ratio.

Separate cost, duration and leasing readiness. Higher cost can reflect different scope/condition; cheap work with rework or delayed readiness may be worse value. Discriminate using identified work, invoices and outcomes, rather than dividing total expense by a vacancy snapshot.

F-E06 now records the agreed completed-turn starting approach, with coverage visible alongside recorded accounting charges. Its remaining detailed grouping and cost conventions retain their qualifications; the historical formula is preserved as history, not a competing current starting view. Missing matching evidence creates a focused work item and a qualified result; it does not make the requested insight optional. The property manager or accounting contact returns the consequential missing cost/event mapping; the analyst updates the conclusion and affected retention economics. The move-out turnover measure remains separate. Retention-versus-reletting decisions require broader common-period economics.

<a id="analysis-recurring-contracts--g07"></a>

#### Recurring contracts — G07

Compare executed scope, service period, rates, frequency, automatic increases and approved changes with actual invoices and service. Identify minimums, extras, pass-throughs and allocations before alleging overbilling. A quarterly invoice is not a new monthly recurring increase or a prior-month saving.

Then assess value: missed service, poor outcomes, excessive frequency, mismatched scope or better procurement. Comparable options include transition costs and actual notice/termination conditions. The property manager normally negotiates and manages vendors; EnVero supports useful portfolio opportunities within its mandate. Correct billing can close while poor service or renewal remains open.

Receive the vendor owner's due annual active-vendor reviews, quarterly reviews of selected critical/problem vendors and relevant incident or pre-renewal updates. Reuse that history; do not rate every vendor anew each month or apply vendor ratings to managers. Preserve explicit nonratings when evidence is insufficient. Vendor coverage requirements and property/lender insurance requirements are distinct; an undefined vendor-insurance standard cannot support a compliance pass. Recheck a meaningful recurring charge correction on the next relevant bill, extending only when uncertainty warrants it; a one-off correction does not create indefinite audits.

<a id="analysis-repairs-and-maintenance--g08"></a>

#### Repairs and maintenance — G08

Connect material cost or repeated symptoms to the system/location, work description, dates, repair history, warranty and evidence of resolution. Distinguish different jobs sharing an account from repeated attempts to fix one problem. Large invoices are not automatically inefficient; repeated small ones can hide an unresolved cause.

Determine what failed, what work changed it, what confirms resolution and whether a supported alternative is better. Route an actual repair-versus-replace or technical diagnosis with failure history and constraints to the existing capital/specialist method. Expense totals alone do not justify replacement.

Check whether low spending reflects deferred work, unavailable labor or missing invoices. Safety/service/obligation concerns use their proper route even at small dollar amounts. Physical repair, invoice correction, warranty recovery and realized savings need distinct evidence; a closed work-order label proves none automatically.

A serious finding uses the existing serious-finding response and qualified acceptance route. If the property manager says a correction is complete but required reinspection failed, retain both pieces of evidence and keep acceptance open. If the urgent handoff is not acknowledged, use the property's actual emergency/management backup route and record the current actor and missing acknowledgment; do not wait for the monthly report or invent a response timer or stop/restart authority. Conversely, suitable property-manager confirmation or ordinary completion evidence can suffice for a routine repair where no contrary evidence or qualified-acceptance requirement exists. The monthly review does not send every ordinary repair to a specialist.

Where a material equipment weakness warrants the existing light maintenance check, establish who responds, the expected repair or replacement lead time and any needed practical temporary arrangement. Preserve unsupported readiness and the next evidence point. The property manager and qualified providers own technical planning. This does not activate the held broad backup-inventory, capacity-modelling or drill programme.

For material stock purchases, compare the purchase with supported future need, existing usable stock, custody/storage and later use. Purchasing stock can change cash and ledger cost timing without proving immediate service consumption. Do not impose routine item-by-item reconstruction; deepen only where cost, waste, recurrence or the decision warrants it.

<a id="analysis-marketing-and-resident-activity--g09"></a>

#### Marketing and resident activity — G09

Connect spending to campaign/service period, ready/available inventory, funnel and actual application/lease/move-in timing. This month's spend divided by unrelated move-ins can mislead. Verify cohort/attribution before applying maintained formulas.

Distinguish weak marketing from unavailable inventory, poor follow-up, terms or market changes. Examine the actual conversion step and missing evidence. Resident activity may have qualitative service/retention value without defensible cash return. Do not attribute all leases to a campaign or fabricate return. Forecast changes need supported reasoning.

<a id="analysis-administration-subscriptions-and-shared-costs--g10"></a>

#### Administration, subscriptions and shared costs — G10

For meaningful/repeated charges, compare intended service, applicable licenses/locations, period, agreement, allocation, renewal and use. Distinguish duplicate subscriptions/overlapping fees from legitimate different functions. Credits/reversals can lower current expense while leaving the commitment unchanged.

Cancellation recommendations consider actual users, dependencies, notice conditions and continuity. Shared corporate costs are not inherently improper; reconcile the documented allocation to the engagement. Keep private owner information out of property manager requests where unnecessary.

<a id="analysis-management-and-recurring-fees--g11"></a>

#### Management and recurring fees — G11

F-E17 computes expected dollars from the actual agreement: eligible revenue, exclusions, tiers, minimum/flat charges, effective dates and supported extras. Compare expected versus charged dollars for the same period. Accrued, invoiced and paid are separate. Fees/effective-gross-income is analytical, not proof that the agreement uses that base.

Test whether the apparent discrepancy comes from contractual base, minimum, included services, amendment, adjustment or error. Missing agreement limits compliance conclusions; it does not establish an unreasonable rate. Corrections follow existing payment/accounting controls. Renegotiation or future agreement improvement is a separate authorized decision.

<a id="analysis-insurance-and-property-taxes--g12"></a>

#### Insurance and property taxes — G12

Under F-E12, separate annual policy cost, recognized expense, financed installments and cash paid. Identify coverage period, covered assets, endorsements, allocation, taxes/fees, financing interest and refunds. Qualified comparison considers limits, deductibles, exclusions and retained risk. Lower premium alone is not better protection; an annual premium paid in one month is not recurring monthly cost.

For tax, link assessment/notice, tax period, recognized expense, payment, escrow and supported exemption/abatement. Distinguish changed obligation, estimate, appeal, refund and timing. An appeal is not realized savings. Expiring abatements can change future obligations despite flat current expense. Tax/legal specialists determine treatment, rights and deadlines; monthly review routes the consequence through the existing obligation calendar.

For the underlying method and connected checks, see [Property-tax methods and checking examples](references/operating-methods/asset-management/procedures/property-tax-methods-and-checking-examples.md).

A lower recurring posting supports no automatic forecast reduction. First establish changed obligation versus incomplete accounting. Keep original budget, forecast and accounting adjustment separate.

<a id="analysis-expense-capital-work-and-owner-value"></a>

### Expense, capital work and owner value

When cost may belong to capital work, identify work, actual accounting policy, approved scope and project. Accounting decides classification; historical dollar cutoffs do not become universal policy. Retain reported expense and proposed treatment until the owning record changes. Recoding can raise operating income without changing cash spent or creating value.

Keep approved budget/changes, committed cost, invoiced amount, payments, remaining commitments, supported expected cost to complete and physical completion distinguishable. Cost-to-complete assumptions must state whether outstanding commitments/invoices are already included to prevent duplication. Unapproved changes remain exposure, not silently approved budget.

Compare current and cumulative spending with the approved phased plan for the same dates, then explain the work completed and expected final cost. Reconcile cost incurred to payments and outstanding obligations; a deposit does not prove work completion and a late invoice does not make completed work free. Expected final cost combines incurred cost and the supported remaining cost once, identifying how unpaid invoices and commitments are treated. Compare that total with both the original and current approved project budgets, separating approved changes from unresolved change exposure. Compare the forecast completion date and resulting downtime, income and funding effects with the plan. Lower cash spending with delayed work is not an unqualified saving.

Use monthly or rolling spending history for recurring replacements only where project class, work volume and population are comparable. For irregular projects, cumulative cost, physical progress, expected cost to finish and timing are the useful primary comparisons. Receive consequential differences between the expected project benefit and supported later results under the owning capital methods, including F-C03/F-C04/F-C07. A claimed return needs supported incremental benefit, investment and timing; monthly oversight can flag the need without inventing attribution. Required safety or compliance work need not demonstrate financial payback.

Monthly review receives the consequential expense, downtime, cash, reserve-access and asset-plan effects. It does not assume leadership of substantial capital oversight requiring additional scope/fee. Route the specific discrepancy/decision to the capital owner.

Value develops through distinct stages. A proposed vendor change is an opportunity; signed lower pricing is a commitment; verified service and later comparable expense can support an observed effect. Net benefit also considers transition costs, service consequences and alternative causes. Billing correction, cash recovery and recurring savings differ. Do not capitalize a one-time correction as recurring operating income or infer market-value gain.

<a id="analysis-explain-rental-income-and-the-occupancy-difference"></a>

### Explain rental income and the occupancy difference

The question is why the property earned its reported rental income, whether that performance is sustainable, and which part of the result merits action. Start from the statement's residential rental bridge under F-R06: market potential, signed gain/loss to lease, and each applicable rental adjustment exactly once. Preserve the reporting basis and reconcile to the actual rental subtotal. Keep commercial and ancillary contribution separate before combining property totals.

Do not multiply full potential by occupancy and then subtract the statement's vacancy line. Do not deduct concessions already included in a net rent source or subtract receivables from a result that already recognizes the applicable credit-loss adjustment. An unexplained residual stays visible; it is not a balancing entry.

Use the dated unit/lease records to investigate meaningful drivers:

- **Timing:** Did actual commencement or vacancy occur earlier or later than the budget assumed? Match the earning period and applicable rent schedule, not merely the month-end unit status.
- **Rate and mix:** Did the same units earn different rents, or did the occupied mix shift toward higher/lower-rent units? Prefer matched unit/type evidence; a higher average can reflect mix rather than stronger pricing.
- **Concessions:** Were actual contractual credits posted in the intended periods, and does the comparison use face rent or full-term average net-effective rent? The latter is an analytical allocation under F-R03, not the credit calendar under F-R04.
- **Billing or recognition:** Do charges follow effective terms, and do reported income differences have a supported accounting explanation? Route posting questions to accounting and billing setup to the property manager without dictating unsupported treatment.
- **Collection loss:** Does the relevant statement adjustment reflect supported treatment? Unpaid charges and received cash remain separate under the collection method below.

Compare physical occupancy under F-O01 with primary statement-income economic occupancy under F-O02. The first is a dated unit count; the second is a period rental-income ratio. Show any difference in percentage points with its date, period and population. Explain the supported components; do not attribute the entire difference to concessions, collection failure or management performance. Different unit values, month-end versus period exposure and classification differences may remain unquantified.

A supported review may conclude that higher month-end occupancy has not yet produced a full month of earnings. That is different from concluding that rent growth is weak or a manager failed. To distinguish them, inspect actual commencement, time earning rent, effective terms and the prior forecast. Keep expected next-period income conditional on those facts and assumptions; future signed income is not current income or verified cash.

Stop when the bridge reconciles, material movements have evidence sufficient for the intended decision, and remaining uncertainty would not change the stated conclusion. Otherwise state the limited conclusion and request the smallest missing schedule, lease change or accounting return. The next actor receives the affected component and period, the source already held, the precise unresolved relationship and the decision it prevents. A corrected income source reopens affected occupancy, trend, forecast and released explanations; it does not rewrite the original budget.

**Builder acceptance:** source subtotals and constituent lines cannot both enter the bridge; a partial residential population cannot silently use a whole-property denominator; a missing component cannot produce a clean pass; and a change to the source edition must identify dependent results. The displayed physical/economic comparison must retain both definitions even when one is unavailable.

<a id="analysis-understand-the-leasing-pipeline-market-position-and-execution"></a>

### Understand the leasing pipeline, market position and execution

The useful question is whether future income is constrained by available units, demand, the offer, operational execution or incomplete evidence. A weak ratio alone cannot distinguish those causes.

Reconcile the current distinct-unit inventory into actual occupancy, current vacancy, readiness, notices, signed future leases and unresolved status. Treat readiness and future leasing as dimensions that may overlap, not disjoint groups to sum. For a target-date occupancy forecast, reconstruct each unit's expected state from supported dated events. Adding all signed move-ins to occupied units can count an outgoing/incoming pair twice. A forecast exceeding the supported unit inventory, negative vacancy or conflicting simultaneous occupancy requires reconciliation before an unqualified projection.

Keep three views distinct: period activity, a dated signed pipeline and outcomes for a linked cohort. A cohort is the same defined group followed over time. Signings this month divided by this month's inquiries is not a conversion rate unless the records actually link those events. Preserve pending, cancelled, withdrawn, no-show and unknown outcomes. Compare sufficiently observed groups at comparable ages; recent inquiries have not had the same chance to sign as older ones. Where the existing reports lack stable links, provide stage activity and the limitation, not an invented conversion rate.

| Observed pattern | Explanations worth distinguishing | Next useful check and possible response |
|---|---|---|
| Fewer inquiries | Seasonal demand, reduced exposure, tracking changes, less available inventory, or an uncompetitive offer | Compare the same availability/type and supported seasonal period; confirm active listings and advertised complete costs. Correct a demonstrated listing failure before making a pricing claim. |
| Inquiries but few completed tours | Slow or missed follow-up, availability mismatch, scheduling friction, prospect choice or incomplete events | Examine relevant actual contact/tour events and available units. Use the existing property-manager process; a shop check remains conditional under its owning method. |
| Tours but few applications/signings | Condition, price/concession, unsuitable available units, application friction or immature cohorts | Compare observed feedback with actual unit availability and comparable offers. Preserve unknown reasons and separate pending decisions from failures. |
| Many signings but weak occupancy or cash | Future start dates, cancellations, delivery delays, credits or collection problems | Trace signed lease → readiness → actual move-in → charges → receipts. Route the actual constraint and update only the supported forecast components. |
| High occupancy with little rent growth | Intentional retention, restricted terms, soft demand, mix, delayed effective dates or missed supported opportunity | Examine achievable matched rents and full lease economics. High occupancy alone does not establish underpricing. |

Market comparisons need dated evidence, unit type/size, condition, amenities, location, availability, term, required charges and concessions. Distinguish quoted, manager-reported, executed and collected amounts. A competitive asking price is not achieved rent. Use available permitted public or internal evidence; this design creates no new competitor-contact duty. Do not invent numerical adjustments to make dissimilar properties look comparable. Retain wider contextual comparisons as context with their limits.

Use F-R01 to show the matched current base-rent gap in dollars, gross below-market opportunity and above-market exposure separately. An annualized current gap is not collectible upside. Use actual trade-out cohorts under F-R02/F-R02b/F-R02c for signed pricing outcomes, preserving actual signing month separately from commencement and earning dates. Compute aggregate changes from matched dollars rather than averaging percentages. Keep previous final base rent versus new starting base rent separate from actual-term net-effective comparisons; missing prior concession data may limit one while leaving the other usable.

Marketing analysis reuses the same prospect/event set. Match campaign/service-period cost to supported first, assisted, multiple or unknown attribution. Cost per signed lease and cost per actual move-in answer different questions. Keep later cancellations, concessions and supported payment outcomes visible at comparable ages. An association between a channel and arrears does not establish cause or support demographic inference. Before changing spend, separate tracking, readiness, offer and follow-up problems from channel performance.

Where enhanced or staged rental units are offered as “mini-models,” preserve Matthew's clarification that these units remain rentable. Verify the actual inventory and offer; do not infer that the separately reported formal model has the same classification. Establish the included items or features, whether the resident receives them or they remain reusable staging, their supported costs and where those costs or incentives were already recorded. Include related concessions once. Seek actual item and moving costs where possible; missing amounts remain unknown and limit any claim to the complete economic concession. Review supported leasing results proportionately: a vacant unit alone does not establish an ineffective offer, and staging alone does not establish a verified benefit. The [original monthly requirements](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/asset-management/evidence/accepted-procedure-context.selected.json), MFR-LOCAL-019–021, retain this exact scope and Matthew's uncertainty about transfer of the contents.

The recommended response identifies the supported constraint, a permitted action and what evidence would show whether it worked. The property manager executes normal campaigns and conforming strategy; reserved strategy/spend decisions follow actual delegation. Verify the changed listing, operational step or approved offer before measuring later results. Retain original targets, counterevidence and an observation point grounded in the actual leasing lag. Do not wait for an arbitrary sample count when an independently established operational failure can already be corrected; do not claim a durable improvement from a tiny newly observed cohort.

<a id="analysis-connect-renewals-expirations-and-turnover-economics"></a>

### Connect renewals, expirations and turnover economics

Begin with the original scheduled-expiration cohort and a pinned observation date. Follow signed fixed-term renewals, confirmed same-unit extensions/continuations, departures, internal transfers, nonoffers and unresolved outcomes under F-O07. Do not improve the rate by dropping unresolved cases or divide unrelated signing-month renewals by current-month expirations. Same-unit retention, property-level retention, offer acceptance and rent trade-out remain different measures.

Use the existing expiration rule under F-O05: distinct current fixed-term residential expirations in a rolling 45-calendar-day window divided by total residential units; above 15% is flagged and exactly 15% remains within the numeric limit when coverage is complete. A window includes its first date through 44 days later. Keep the next 12 months of planning, unknown/conflicting dates, month-to-month exposure and actual unit-count changes visible. Do not substitute active leases as denominator or turn expiration into certain departure.

Compare plausible turn demand with actual readiness and leasing capacity, season, delivery phases and known milestones. An expiration concentration may be manageable with signed retention and available capacity; it may be more serious with confirmed departures and delayed work. Mitigation is a prospective choice under actual rights: supported term choices, retention offers, preparation or additional capacity. Do not alter contractual dates to improve the graph. Compare practical cost and effect before recommending intervention.

For renewal versus reletting, reuse CALC-LEASE-CHOICE-001 v0.3 rather than calculating a second answer in the monthly review. The existing ordinary comparison uses the same next 12 months from the decision/effective comparison date; add a labelled longer/full-term view when term, hold or renovation differences could reverse the choice. Use supported rent, actual term schedules, concessions, realistic downtime, attributable turn/leasing/service costs and relevant carrying costs. Vacancy reduces the earning interval or is an explicit lost-rent bridge once, never both. Fixed costs that continue under both choices are not savings. Do not invent rent beyond the supported term.

Show what leasing delay, achieved rent or cost difference would change the recommendation. [D-REN-05 and D-REN-06](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/original-answers/pre-launch.json) already establish turn cost, vacancy loss, concessions, slow-market conditions and known-resident payment reliability as relevant to renewal economics. Use supported move-in-cohort delinquency evidence where it could change the choice; observed payment behavior is not a demographic proxy. A below-market renewal may outperform an optimistic replacement scenario; strong achievable rent, reliable demand and low turnover cost can support firmer pricing.

**The agreed MFR-LOCAL-037 judgment is narrower:** when a recurring below-achievable-market pattern warrants attention. Recommend flagging a consequential or recurring gap that lacks supported retention economics, whose actual outcomes undermine prior assumptions, or for which a credible attainable alternative could change the decision. Review the relevant cohort and common assumptions; individually plausible choices can accumulate a missed opportunity. Matthew agreed this qualitative pattern recommendation at the scope recorded in the [current review decisions](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/2026-11-16-topic-completion/README.md#first-review-eight-monthly-decisions). It sets no discount or numerical trigger.

This agreed pattern check does not itself authorize a strategy change. Broader intervention requires a supported material disadvantage, repeated unsupported departures from the agreed strategy, failed follow-through, or a feasible improvement. The gross market-rent gap alone is insufficient. Where supported retention economics remain sound, record the explanation and continue proportionate monitoring. Individually plausible decisions can accumulate into meaningful opportunity cost, but their sum is not proof that a feasible better alternative existed.

**FIN-041: agreed reason-and-response direction.** Diagnose the reason before proposing an incentive. Use four practical response paths: price or affordability; service or condition; timing or lease terms; and a move the resident intends regardless. Mixed or unknown reasons remain explicitly uncertain rather than forcing a classification. This is a proposed decision aid, not a mandatory questionnaire.

| Supported reason | Useful response and what would change it |
|---|---|
| Price or affordability | Compare a credible competing offer and feasible incentive using the shared economics. A continuing inability to afford the tenancy may make a one-time concession ineffective; deepen only when that distinction matters. |
| Service or condition | Establish the issue and credible remedy, then whether it could influence renewal. Correcting a service failure and obtaining a signed renewal are separate outcomes. |
| Timing or lease terms | Compare an authorized adjustment with its cost, expiration concentration and readiness implications. A better fit for one resident may worsen the property's turnover exposure. |
| A move intended regardless | Verify enough to avoid a mistaken assumption. If feasible terms will not change the move, focus on notice, access, readiness and reletting. New evidence of willingness to stay reopens the comparison. |

Use existing feedback first. For uncertainty, ask only the smallest question that could change the recommendation, or leave the ranking qualified. The PM's asset-specific plan identifies the affected units/cohort, supported concern, response and credible alternative, cost and expected effect, actual authority, responsible person and next check. A discount does not prove service improvement; a signed offer does not prove collection. Offers remain within the actual strategy and authority. The decision queue retains the proposal and alternatives, not an AI-authored answer attributed to Matthew.

For turns, preserve possession, work start, ready, marketing, signing, commencement and actual move-in separately. Work and marketing can overlap; their durations cannot be added as separate vacancy losses. Distinguish completed vacancy duration, open vacancy age and make-ready work duration. F-O09 requires actual matched episodes and a declared day convention; planned dates do not prove completion. Keep long open vacancies visible even when completed-turn averages improve.

Use F-O08's monthly and year-to-date actual move-out counts and reporting-month total residential-unit denominator. Do not silently substitute average inventory or annualize the year-to-date rate. For the separate **F-E06 turn-cost definition**, use the agreed matched completed routine-turn starting view beside recorded accounting charges. Show known attributable cost, incomplete/late invoices, labor coverage and unfinished work. Separate routine work, major damage and elective renovation. A zero completed-turn count yields no cost-per-completed-turn ratio; it does not prove zero spending. The starting approach is settled; remaining detailed conventions stay with the calculation owner and Matthew where a further consequential decision is needed.

Where a delay needs action, establish whether readiness, access, owner decisions, contractor performance, leasing conditions or another documented factor caused it. The property manager leads normal turns; substantial project leadership and extra-fee scope retain their existing boundaries. Earlier readiness alone is not verified rent saved. Verify physical readiness, actual occupancy, expense recognition and received cash separately, using a defensible counterfactual before claiming benefit.

<a id="analysis-check-ancillary-and-commercial-income-against-actual-rights"></a>

### Check ancillary and commercial income against actual rights

Use the actual contract/inventory-to-billing chain for parking, storage, pet, utility recovery, telecommunications/marketing arrangements and other applicable streams. Start with physical capacity and rights, then available/eligible inventory, assigned items or enrolled accounts, effective charges, billed income and received cash. Each denominator answers a different question. A list of parking spaces may not cover storage or other rentable items; zero listed market rent is not proof that an item is free.

For a meaningful gap, first test a missing assignment, deliberate discount, lease inclusion, prohibited charge, concession, date change, posting error or collection delay. An apparently unbilled space might be included in a residential or commercial lease. Do not describe every unused item as immediately monetizable revenue. Compare supported incremental income with installation, operating, administration, collection and occupancy effects before claiming net value. Do not count utility reimbursement twice in an ancillary total and a separate benefit claim.

Utility recovery follows F-R09 and its actual threshold-register standing. Match reimbursement and expense to the same supported service interval and cost scope, rather than merely the same number of statement months. Preserve posting-to-service-period reconciliation and the latest unmatched period. Statement reimbursement income is not verified receipts; a recovery percentage does not establish authority to charge residents or full recoverability of costs. A ratio above 100% is not silently capped; inspect timing, credits, fees and mappings.

For commercial leases, compare the current abstract and executed changes with commencement/possession evidence, base rent steps, free rent, extension/termination options, recoveries and required notices. Include material nonstandard rights such as reserved/shared parking, storage, signage, access, exclusivity, hours, service obligations, expense caps, exclusions and negotiated side arrangements when actually applicable. This is coverage of the rights that can change income or obligations, not a universal statement that every lease contains them.

A recovery line requires the relevant cost pool, allocation basis, exclusions, limits, billing/reconciliation period and supporting expense data. A percentage-rent provision, if present, needs its actual sales definition, reported sales, breakpoint, period and verification requirements; base rent alone cannot establish the amount. Qualified interpretation must settle ambiguous or consequential rights before a proposed billing adjustment. The monthly work may compare an existing qualified schedule and identify changed terms; it need not reread unchanged full leases every month.

Route dated obligations—including commercial rent increases, options and lease end, and telecommunications/marketing agreement changes—to the existing obligation-calendar owner. The return must identify the exact term/source, responsible party, required action/date and confirmation or unresolved question. Calendar entry alone does not mean the underlying action occurred. An income opportunity, a verified right, a permitted offer, an executed agreement, a posted charge and received cash remain separate states.

At setup or a material change, the agreement owner captures consequential nonstandard clauses as well as familiar fields; monthly work reuses that qualified record. Carry provider-specific charge expiry/payoff terms, actual bill access and required reporting/receipt into the same calendar or case. Do not reread every lease or start a new rebate search every month. A conditional rebate award is not received cash, and benefit expiry does not prove every related restriction ends.

For complete-document coverage, unresolved attachments and the effects of changed clauses on access, security or confirmations, follow [Commercial lease application and verification](references/operating-methods/asset-management/procedures/commercial-lease-application-and-verification.md) and the existing correction-to-dependent-work handoff.

<a id="analysis-termination-fees-and-recovery-of-previously-unpaid-amounts"></a>

#### Termination fees and recovery of previously unpaid amounts

Keep reported termination fees and bad-debt recoveries visible, while treating them as uncertain inputs to future income. Inspect relevant history, known circumstances and collection evidence to support a qualified expectation. Do not extrapolate a spike into dependable recurring income or automatically forecast zero merely because the source is irregular. Separate recognized recovery, actual cash and any accounting reversal; the same amount cannot appear twice in the income or collection explanation.

For a material, repeated, unexplained termination-fee pattern, or one capable of changing an action, use available departure, vacancy, turn, incentive and reletting evidence to assess the supported net economics. Deepen only where that evidence could change the conclusion; do not reconstruct every departure. A fee is not by itself a net benefit, proof of receipt, evidence that a departure was preventable or grounds to blame the property manager. Preserve limitations and carry a consequential timing or collection effect into the forecast. These distinctions apply [the original monthly requirements](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/asset-management/evidence/accepted-procedure-context.selected.json), MFR-LOCAL-011 and MFR-LOCAL-022, without introducing a numerical trigger.

<a id="analysis-reconcile-receivables-collections-and-actual-cash"></a>

### Reconcile receivables, collections and actual cash

Retain AMG-21-02 as the owning six-step method. Monthly interpretation should show five distinct amounts where supported: recognized income, billed charges, cash received, cash applied to the selected charges, and remaining receivables. Equal figures are possible; their equality must be established, not assumed.

Build the opening-to-closing balance movement from dated source transactions: opening receivables plus eligible charges and debit adjustments, less applied payments, credits, authorized write-offs and other supported reductions. Preserve original signs and apply normalization once. An unexplained residual remains a question. A balanced bridge does not establish correct charges, legal collectibility or bank receipt.

Partition current charge-cohort exposure from older balances, and keep positive debts separate from credits/prepayments. Trace receipts through their charge applications and settlement/reversal evidence at the intended cutoff. A net receivables decline may reflect a write-off rather than recovery. Current-period receipts can include old debt; applying an old prepayment is not current-period cash. Promised or approved assistance is not received funding. One returned installment is one unpaid installment, not two misses caused by recording its attempt and return separately.

For F-E10, collection of an eligible rent-charge cohort uses supported rent receipts applied to those same eligible rent charges through a stated cutoff divided by those eligible rent charges. Keep the cash-received-during-month timing ratio separately labelled if useful. Zero eligible charges produces no percentage. For delinquency and aging, retain account status, original due dates, charge types and the report's bucket definitions; cumulative buckets cannot be added as if mutually exclusive. F-E08's stock-to-monthly-rent exposure ratio is not the percentage of residents failing to pay.

Compare equivalent points in the collection cycle. An early-month report and a later-month report cannot establish improved collection performance by simple subtraction. Examine new unpaid charges, older catch-up, repeat lateness, credits, returns and changes in the covered population. Compare recent-move-in groups at comparable observation ages when the actual evidence warrants that concern. Verify charges and posting before attributing the pattern to screening or resident behavior. One corporate payer across several units can create concentration despite a high occupied-unit count; retain that supported relationship without assuming each lease is independently collectible.

The next action follows the actual cause:

- A supported billing discrepancy goes to the property manager/accounting with the effective terms and affected charges.
- Unapplied or returned money needs the actual payment/application/clearing evidence before a conclusion about nonpayment or available cash.
- A real unpaid balance uses the existing property-manager collection case and confirmed property process; do not open a parallel monthly collection tracker.
- A proposed payment plan, settlement, write-off, court action or credit reporting follows its existing authority and qualified requirements. This design does not choose those actions automatically from an aging threshold.

For a missed scheduled payment under an agreed plan, [FIN-012](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/original-answers/financial-leasing.json) requires the PM to check postings and contact the resident **the next business day after the miss**, establish why it occurred and when payment can be made, and document follow-up. Do not wait for the monthly review or restart the clock when late information reveals an earlier miss. If receipt is uncertain, prioritize reconciliation without asserting confirmed resident nonpayment. Use the applicable business calendar and permitted contact route. If first contact fails, try another permitted method and record the attempt. Continued nonresponse or an unrealistic plan reaches AM with the balance, missed payments, attempts and recommendation. Preserve two-miss awareness and the separate current-rent-shortfall alert; neither requires waiting through urgent risk.

The selected card's failed-debit exception applies only to a **confirmed PM entry error**, with **correct bank details supplied** and **sufficient funds on the due date**. Exclude that event from the resident missed-payment count and retain the PM correction; the amount is unpaid until receipt is established. An unverified condition proves neither the exception nor resident fault.

Cash already received but posted incorrectly is a separate proposed application of COL-02 reconciliation, not an express exemption from that failed-debit card. Match transaction identity, date, resident/charge allocation, amount and clearing status. Use authorized accounting correction, retain the trail and avoid a duplicate demand for the same verified payment. Preserve genuine remaining debt and any unresolved timing question.

The existing settlement and delegation answers, FIN-018–021, inform the applications below. Do not reask settled principles or let stale card wording override the captured decision. [Monthly results and follow-through](#monthly-results) carries the different, scoped **two-business-day initial PM response** for a material financial-shortfall request; it is not a universal final-resolution deadline.

For reduced settlements, compare realistically recoverable amounts after costs and delay, with actual authority and legal/accounting treatment. An accepted offer is not received cash. Confirm documented terms, actual clearance, correct ledger treatment and surviving obligations before resolution. FIN-020 directs pulling back independent payment-plan approval when the PM keeps approving unrealistic plans, misses follow-ups or fails to bring exceptions forward; require EnVero preapproval until consistent handling is demonstrated, implemented through the actual delegation owner. FIN-021 supplies the accepted check: use existing records for a small sample of recent plans, including missed payments; verify next-business-day contact, documented subsequent attempts, promised-date follow-up and prompt escalation against actual payments and current-rent status. Restore authority only after consistent handling across several cases, not after a fixed time. Distinguish resident inability to pay from a manager's failure to act; successful collection alone proves neither good process nor restored authority. Reuse the existing review without a new report or invented numerical sample.

Close the analytical question when the movement and supported current action are clear enough for the intended use. Unpaid accounts, missing confirmation, promised receipts and future checks stay open under their actual owners. A later return, allocation correction or revised charge reopens affected balances, collection rates and cash forecasts; accounting determines historical versus later-period treatment. A closed monthly review never closes the underlying debt merely by implication.

<a id="analysis-establish-bank-payable-and-reserve-meaning-before-forecasting-liquidity"></a>

### Establish bank, payable and reserve meaning before forecasting liquidity

Start from a dated bank-to-book reconciliation with actual entity/account ownership. Check the consequential reconciling items, clearing evidence and restrictions needed for the decision. A matched total alone is insufficient when the date is wrong or material items remain unexplained. Distinguish genuine clearing timing from an unsupported balance; do not prescribe an accounting entry from a sign alone. The monthly scope is not a full bank audit.

Separate operating cash, deposits/reserves, counterparty-held amounts and uncertain access. Account labels are clues, not proof of ownership, restriction or availability. Use the applicable agreement or competent confirmation for release conditions and the right to use funds. A reserve reimbursement requested or approved remains different from cash actually received. Resident-owned or restricted funds cannot be counted as owner liquidity by simply netting a liability.

For payables and commitments, connect invoice/contract identity, service period, due date, authorized payment status and unpaid balance. Reconcile duplicate representations across the ledger, payable schedule, capital commitment and cash model. Identify overdue, disputed, missing-document, not-yet-due and paid-but-not-cleared items separately. Consider supported interruption, penalty, discount or timing consequences without assuming an aging bucket supplies those terms. Necessary work and incurred obligations may be missing from a cash-basis statement.

The cash card retains a provisional 30-day near-term payable horizon, including relevant overdue obligations and documented exceptions, a separately established property buffer, a normal rolling 90-day outlook, and material later obligations. These are different uses; an unset buffer prevents an unqualified adequacy/distributability conclusion but does not prevent showing a supported balance or impending obligation.

**Proposed builder clarification:** label three amounts separately to prevent deducting obligations twice:

1. **Restriction-adjusted opening cash:** verified accessible cash at the opening date after the applicable restrictions, before future payments are deducted.
2. **Near-term residual:** the same starting basis less the defined near-term obligations and applicable buffer, with each deduction shown. This is a decision view, not another bank balance.
3. **Dated forecast balances:** the opening cash plus expected eligible receipts minus scheduled cash outflows once at their supported dates. Show the buffer as a comparison requirement; do not silently subtract it from every future balance.

If an existing source calls an already-net residual “usable cash,” reconcile it back to the forecast's opening basis before deducting scheduled payments. Do not simply copy the label. A paid item already reflected in opening cash is not a future payment. A restricted reserve contribution and a payment from that reserve require movement between correctly defined cash pools; they cannot both be treated as unrestricted spending without reconciliation.

**Small hypothetical checking case:** bank cash is $100, restricted cash is $20, a future payable is $30 and the applicable buffer is $10; assume no other movements. Restriction-adjusted opening cash is $80. After the payable, forecast cash is $50; the separate near-term residual after the payable and buffer is $40. Starting the forecast at $40 and subtracting the payable again would produce the wrong $10. The buffer remains a requirement to compare with cash, not a second payment. These stipulated amounts clarify the method only; they establish no property buffer or distribution permission.

For material counterparty-held funds, retain owner, amount, custody, restriction, release prerequisite, request/approval status and actual receipt. Match both sides of an authorized intercompany transfer and their records; common ownership is not permission to transfer. Preserve the existing cash-protection objective and its separate evidence requirements, including uncovered/unverified amounts and access constraints. No bank arrangement or insurance coverage is qualified by this design.

<a id="analysis-build-a-dated-cash-outlook-and-connect-debt-correctly"></a>

### Build a dated cash outlook and connect debt correctly

The question is when this entity can meet its obligations and which assumptions could change that answer. Start with the reconciled opening basis above. Use a dated schedule of supported receipts and payments, each tied to its originating charge, invoice, commitment, debt item, funding decision or other obligation. Record whether amount/date is contractual, actual, estimated, disputed or unknown. Avoid a single monthly net number where the order of material events changes the conclusion.

The same known obligation appears once in the forecast even if recorded in several sources. Converting an expense accrual to a cash payment is not an additional expense; replacing an estimate with the actual invoice replaces its forecast amount rather than adding another payment. A payment already completed belongs in actual opening/movement evidence, not a second future outflow.

When material near-term cash stress is identified, the asset manager records its start and uses a weekly cash view while it persists, with earlier updates for material changes, under CASH-07's existing scope. Record the evidence and next review point for returning to the normal rhythm. This does not create a blanket daily chase or authority to move money.

Calculate supported balances at material event dates and month-end through the normal 90-day horizon. Where dates are only ranges, identify a supported adverse ordering or conditional range; do not invent exact days. Show the lowest supported balance and its date within the covered schedule, plus material uncovered timing. A sparse subset of events cannot prove the overall low point. Compare the actual property buffer and restrictions, not a new universal reserve percentage.

Connect expected collections to their actual eligible charge population and known timing, while retaining uncertainty. Under MFR-LOCAL-034, use available relevant historical payment timing for specific late payers when it could change expected receipts; verify what the PM actually holds before requesting missing support. AI prepares the high-level outlook, delay effects and response options for AM judgment. History informs an estimate but does not guarantee payment; examine individual cases only when consequential, without resident-wide reconstruction. A promise, uncommitted funding, pending insurance payment or hoped-for reserve release is not opening cash. Test a material delayed receipt or cost/timing change when it could affect the decision; choose a supported variation rather than arbitrary stress percentages. If a shortfall occurs before a receipt, a positive month-end balance does not resolve it.

Assess the causes of pressure: operating earnings, collections, recurring expenses, debt changes, capital work, distributions, transfers and timing. Stable cash supported by overdue obligations or deferred necessary work is not established recovery. Distinguish a safe agreed rescheduling with adequate future funding from simply leaving a bill unpaid. Retain major obligations beyond 90 days and their earliest funding decision, including known capital work, maturity and rate-cap replacement. A distribution now can create later funding need even when the next month looks comfortable.

Debt requires two connected but distinct calculations:

- **Cash requirements:** actual required payments and dates, interest-only/amortization conversion, rate resets, fees, escrows, reserve funding and maturity obligations where applicable. Obtain the relevant schedule and amendments; do not infer principal payment from a balance-sheet movement alone.
- **Performance and contractual tests:** F-D01/F-D03 and related owning definitions. Reconcile actual lender numerator, denominator, period, scope, adjustments, comparison operator and test date separately from management coverage and scenarios. A contractual trailing-period test is not replaced by a next-90-day projection or short-period annualization. Aggregate eligible amounts before dividing; do not average monthly ratios.

For an interest-only loan, retain the accepted management comparison of current payment coverage and fully amortizing coverage, with payment dollars and assumptions. For the source's adopted interest-only-through-maturity scope, absent contractual amortization permits a clearly labelled 30-year analytical scenario or documented asset-manager alternative; it does not invent a contractual payment or refinancing term, or establish that default for other loan structures. Missing rate, balance or income prevents the dependent result. Contract-specific ambiguity goes to the qualified agreement owner with the precise clause, proposed interpretation, affected calculation and required return. A calculated result does not authorize certification or lender contact.

Known refinance or sale questions may warrant a handoff of current valuation, loan, prepayment/defeasance and net-proceeds inputs to their existing methods. Retain the separate execution fee/scope and specialist determinations. The monthly cash design does not become refinance execution, tax calculation or a complete lender underwriting model.

When a material backup-financing fee or funding decision could affect the cash outlook, receive the [financing comparison](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/2026-11-16-topic-completion/financing/FINANCING-COMPLETION-DRAFT.md#12-prepare-maturity-negotiate-recovery-and-protect-an-orderly-exit) through the existing case. It identifies the loan, current terms and review date, next commitment, avoidable versus unavoidable cost, earliest decision date and dependencies, conditional receipts and required contribution. Include each affected cash movement once, retaining the old debt obligation until effective relief or repayment is evidenced. Return the low point, applicable buffer gap, source limitations and date-sensitive funding need to the financing owner. Update before the next monthly report when waiting could lose a useful option; use the existing weekly cash monitoring during material near-term stress, without a second forecast or routine daily chase.

Receive actual maturity preparation and material-change updates from the debt owner, including the source card's 18-month preparation horizon and quarterly indicative refresh at their recorded scope. Compressed onboarding must disclose lost preparation time. The historical threshold register's separate on-file nine-month alert is not a new monthly operating default. [Monthly results and follow-through](#monthly-results) owns the monthly assembly of year-end outlook and forward contractual headroom. Approved funding/distribution follow-through routes to AMG-22-07; AMG-22-06 owns cash-account and power accuracy.

The forecast-to-actual review preserves the forecast edition available at the prior decision, then matches realized receipts/payments by identity and period. Separate amount error, timing shift, omitted obligation, changed condition and decision taken later. A receipt delayed into another month may change the low point without changing the eventual total. Use the explanation to improve the relevant assumption/source process; do not quietly replace the old forecast or declare all differences forecasting failures.

<a id="analysis-carry-the-conclusion-through-people-corrections-and-verification"></a>

### Carry the conclusion through people, corrections and verification

Analysis completion, source correction, authorized action, cleared payment, physical service and financial benefit require different evidence. Keep the existing case identity when the issue spans months or domains. The record must state who is currently doing the work, who remains accountable, what is awaited, the original commitment, the next checkpoint and what evidence would change the conclusion. Unknown assignment is a gap to resolve, not an implicit assignment to the property manager.

| Handoff | What must travel | Usable return or continuation |
|---|---|---|
| Leasing → financial review | Effective terms/events, relevant unit cohort, timing, concession basis and supported forecast changes | Reconciled charges/income and the exact remaining timing or definition limit |
| Financial review → property manager/accounting | Identified discrepancy, evidence already held, affected amount/period and requested distinction | Source-supported explanation/correction; partial returns satisfy only their supported portion |
| Collections → cash | Expected receipt timing, underlying charge/application, probability not invented, and uncertain/returned amounts | Updated dated forecast; only actual evidence changes a promise into received cash |
| Capital/debt → cash | Commitment/payment identity, required dates, restrictions, reserve source and dependencies | One reconciled cash movement per obligation; unpaid or unreleased items retain their state |
| Analysis → authorized decision | Recommendation, alternatives, supported consequences, reversal conditions and reserved authority | Actual decision with scope/conditions; no action inferred from silence |
| Authorized funding → completion | Amount/entity/recipient/purpose/timing and approval conditions | Dated payment and receipt/accounting match; reconcile uncertain effects before retrying |
| Correction → all dependent work | Original/revised source, changed meaning, affected calculations, decisions and recipients | Recalculation and receiving evidence; unfinished prevention remains separately owned |

The property manager handles routine operations, billing and collection contact; accounting controls its treatment and postings; authorized payers execute movements; the asset-management lead carries included interpretation and follow-through. Human or qualified artificial-intelligence work follows actual competence and delegation. Existing financial material review and human-controlled external sending remain in force. No new request, payment, posting, offer, legal step or system integration is executed by this design.

The shared map is a proposed reading aid. It shows why the same lease or receipt fact must remain connected across methods. A supported report can be released while authorized work is scheduled or unfinished; the report retains the responsible person, next checkpoint and result still to verify. Release does not mark that work complete.

```mermaid
flowchart TD
    A["Qualify the period, sources and continuing work"] --> B["Screen financial and operating changes"]
    B --> C["Use existing evidence; compare causes and choose the next useful check"]
    C --> D{"Enough evidence for this conclusion?"}
    D -->|No| E{"Can available records or internal reconciliation resolve it?"}
    E -->|Yes| C
    E -->|No| F["Limit the affected conclusion; prepare the smallest useful request"]
    F --> G["Authorized recipient; evidence, current actor and return date"]
    F -->|Supported limited release; request only if useful| P
    G -->|Partial, delayed or returned evidence| C
    D -->|Yes| H["Supported conclusion, alternatives and recommended next step"]
    H --> I["Year-end forecast and asset-plan effects where relevant"]
    H --> J["Dated cash and debt tests where relevant"]
    H --> K["Owner summary and focused participant actions"]
    I --> K
    J --> K
    K --> L{"New action or decision needed?"}
    L -->|No| M["Supported no change or monitoring; retain continuing duties"]
    L -->|Yes| N{"Required authority established?"}
    N -->|No| Q["Present reserved decision; retain waiting actor and checkpoint"]
    N -->|Yes| R["Responsible party acts within actual authority"]
    N -->|Yes, but authorized work is scheduled or unfinished| W["Keep current actor, next checkpoint and result still to verify"]
    W --> P
    R --> O["Verify the specific result; correct or continue when incomplete"]
    Q --> P
    M --> P["Release supported scope and preserve next actors and open matters"]
    O --> P
    P -->|Revised evidence, failure or next month| A
```


<a id="analysis-builder-acceptance-cases-to-specify"></a>

### Builder acceptance cases to specify

These are expected behaviors for later implementation tests. No application or operating workflow was executed here. Source-backed arithmetic/reconstruction and actual rights provide the checking references; another model agreeing is not sufficient.

| Case | Required behavior and checking reference |
|---|---|
| Only one component of the numerical threshold is exceeded | The current maximum rule requires the absolute movement to exceed the larger of $10,000 or 10% of a valid positive comparison amount. Exceeding only the smaller component does not numerically select attention. A qualitative override can still apply; no automatic manager request follows. |
| Reported movement is below the screen, but a supported missing cost could change it | At a valid $50,000 base, reported $59,000 cost gives a $9,000 movement; a possible supported $0–$4,000 omission gives a conditional $9,000–$13,000 range against H = $10,000. Keep reported and conditional results separate; no confirmed crossing or all-clear. Check available evidence first, then obtain only a consequential missing return and update affected conclusions. |
| Movement equals a screening boundary | Equality alone does not cross the current strict-exceedance screen. Apply a specific contractual or owner-selected rule's actual operator separately; display rounding cannot decide the boundary. |
| Base, comparator or setting is zero, negative, missing or incompatible | Preserve supported dollars and explicit unavailable branch; do not divide by zero, invent a generic percentage or issue a clean pass. Apply scoped F-E01/F-R07/F-E03 conventions separately and retain qualitative attention. |
| One obligation appears in several reports and comparisons | Link signals and effects to one existing matter; prepare one coherent request where needed. Keep unrelated causes and surviving duties distinct, and do not duplicate forecast amounts. |
| Few historical flags and no recorded later investigation | Report screening volume and unknown outcomes; do not call them false positives or safe misses. Inspect known consequential and unflagged cases, qualitative overrides and sensitivity before recommending settings. |
| Income bridge starts from an already-net subtotal | Do not apply vacancy/concessions a second time. Compare component identities and statement reconciliation. |
| One occupied unit has a signed replacement lease | Count one current occupied unit; use dated departure/start events for the forecast. Check the distinct-unit event history. |
| Physical occupancy rises but income lags | Preserve snapshot-versus-period meaning; inspect commencement, unit mix and concessions before naming a cause. No automatic management-failure label. |
| Missing prior concession schedule | Face-rent trade-out may remain supported; net-effective comparison remains unavailable at that scope, not zero concessions. |
| A rentable staged unit includes an incentive with unknown item costs | Preserve its supported rentable status and the separate formal-model classification; distinguish transferred from reusable contents, count recorded concessions once and qualify incomplete total cost. |
| Termination fees or bad-debt recoveries spike | Retain reported results, inspect relevant history and support a qualified expectation. Do not infer dependable recurrence, automatic zero future income, net benefit or manager fault. |
| Expiration is exactly at the numerical limit or window edge | Apply current F-O05 operator, denominator and 45-day inclusion rule; retain unknown dates as incomplete coverage. |
| A turn is physically complete but invoices are missing | Show the completion and incomplete cost coverage separately; a provisional ratio cannot become final full cost. |
| Current cash receipts include old debt | Reconcile receipt applications; current-charge collection excludes old-charge recovery from that numerator. |
| A receipt is returned after the historical cutoff | Preserve the historical edition and later event; accounting's treatment determines which period changes. Reopen current exposure and affected forecast. |
| Net receivables fall because of a write-off | Separate cash recovery and authorized noncash reduction. No recovered-cash or collection-success claim from the net decline. |
| A commercial parking right includes spaces without separate billing | Check the actual qualified terms before calling it leakage or recommending charges. |
| A forecast begins with cash already reduced for near-term payables | Reconcile opening basis; deduct each future payment only once. Check obligation identity and cash-pool movements. |
| A receipt follows a required payment | Surface the intervening shortfall even when month-end is positive; disclose uncertain dates and incomplete event coverage. |
| Restricted reserve release is approved but not received | Keep it outside current accessible cash; show conditional timing and actual release conditions. |
| Management coverage passes while the contractual test differs | Show two labelled definitions and their inputs; no inferred contractual pass, certification or lender notification. |
| A funding instruction's external effect is unknown | Preserve status and investigate actual execution/receipt before retrying; no automatic duplicate payment or message. |
| Revised source changes one part of a released conclusion | Identify dependent calculations, forecast and recipients; carry correction through the existing release route and retain unrelated supported work. |
| Recovered utility cost leaves owner net cost flat but materially raises resident burden | Retain the supported resident-cost concern and proportionate property-level investigation under MFR-LOCAL-017; neither automatic dismissal nor routine resident-charge reconstruction. |
| Cash depends on late receipts with relevant payer history available | Use that supported history and current arrangements to qualify timing, test meaningful delay and prepare the AM response; a past pattern is not a guarantee or a new collection authority. |
| Current evidence supports no new intervention | Close the analytical question without inventing a task; retain any genuinely continuing balance, duty or monitoring condition. |

<a id="analysis-information-to-deliver-and-the-conditions-for-finishing"></a>

### Information to deliver and the conditions for finishing

Prepare the supported property assessment, major financial drivers, trend/outlook interpretation, leasing/earning implications, expense/service-value findings, dated cash concerns and material open matters. Portfolio contribution is useful where the population, accounting basis and permitted sharing are comparable; a healthy aggregate must not conceal an exposed property. These are information needs, not seven compulsory screens or seven separate reports.

For each consequential conclusion, show the question, source edition, period/population, calculation or professional method, plausible alternatives examined, supported answer, relevant limit, what could change it, recommendation and actual decision authority. The property manager/accounting request adds evidence already held, the exact needed return, current performer, accountable owner and agreed checkpoint. Do not ask them to reconstruct information already supplied.

Retain all material continuing matters; place changed, overdue and decision-needed items first. Unchanged duties remain visible. Use the existing shared case rather than a new case for every metric or a new copy each month. A short question resolved from available evidence can stay in the review. A source received but not examined cannot support a completed review status.

When further evidence cannot change the supported decision, stop extra investigation and explain why. Where a plausible alternative could change it, obtain the decisive evidence or make the recommendation conditional. An imminent obligation, ongoing loss or consequential decision may need an authorized interim notice before the whole review is complete. State what is supported, what is uncertain and who acts; the notice is not a completed diagnosis.

A human or qualified artificial-intelligence verifier checks against a defensible reference—source records, independently reconstructed arithmetic, an explicit contrary case, applicable agreement or competent specialist judgment. Another model repeating the same assumptions is not an independent check. A numerical confidence score must not override missing evidence or authority.

Use [financial correction](references/operating-methods/asset-management/procedures/AMG-21-03-REVIEW.md) when changed evidence affects the source or an earlier conclusion. Verify the revised entry, affected calculations, forecasts and recipient information; a new filename alone is insufficient. Preserve what was known earlier. Do not refresh unrelated work merely because one source changed. If an external action's result is uncertain, establish its actual outcome before retrying.

Confirmed failure also needs proportionate prevention through its owner: correct the method, mapping, configuration, instruction or control; check the original failure and similar uses; record receiving and later recurrence evidence. Distinguish an error from changed requirements, preferences or unresolved facts. Corrected current results can close while unfinished prevention stays owned. Do not claim permanent nonrecurrence.

Use the receiving method owner's approved scope for wider reuse. Client-to-client learning, public examples and model training require the applicable sharing rights; a private folder label does not establish effective access. Keep resident, bank, personnel and private owner detail in the permitted record and include it in a recipient view only when needed and authorized.

The review finishes at the named analytical/release scope when its applicable sources and conclusions are accounted for, meaningful contradictions are resolved or limited, and every surviving duty has an actual actor or explicitly unresolved assignment and return condition. Final accounting correction, physical completion, cash receipt and benefit observation may remain open. Completion of this guide's design does not qualify operation or complete the rest of the granular library.

<a id="analysis-additional-financial-and-continuity-cases"></a>

#### Additional financial and continuity cases

| Situation | Expected behavior and check |
|---|---|
| A statement contains both subtotal and component rows | Reproduce the total once from disjoint rows; retain reported/recomputed difference rather than a balancing plug. |
| Expense source signs differ or a credit reduces cost | Reconcile native signs to the declared calculation basis once. A positive-cost increase reduces operating income; a supported cost-reducing credit increases it. An already signed income contribution is not reversed again. Reconstruct the statement bridge independently. |
| Favorable expense with a possibly absent recurring cost | Retain actuals and the supported estimate or unknown; no unqualified savings claim or invented liability. |
| Payroll declines while outside labor and backlog rise | Show supported offsets and investigate service consequences; no automatic efficiency attribution. |
| Annual premium appears in one month | Preserve coverage, actual expense and payment distinctions; do not present twelve times payment as recurring policy cost. |
| Current month is compared with preceding and latest rolling windows | Pin each window's dates and inclusion rule. Verify the monthly average and annualized arithmetic separately; unavailable history stays unavailable, and overlapping views do not multiply the evidence or cases. |
| A short-period pace differs from the full-year forecast | Preserve actuals plus forecast remaining months; explain seasonality and known changes. Do not overwrite the prior forecast or treat annualized display dollars as actual monthly alert dollars. |
| A reader hides a measure that supports a material risk or decision | Keep its consequential finding and material evidence limit visible in the first view; hide only routine supporting detail. A view preference cannot disable required review, an obligation or a release qualification. |
| A measure is absent, unsupported or outside scope | Distinguish not calculated, missing input, unresolved method and not applicable. Retain the useful supported work and precise existing-owner dependency; no zero fill, invented formula or implied clean pass. |
| Capital payments are below plan while physical work is late | Reconcile incurred/paid/committed costs and remaining work without duplication; surface timing, funding and expected-final-cost effects rather than claim savings. |
| Reserves eventually reach their required balance after a missed deposit date | Preserve the missed date and actual schedule; distinguish adequate ending funds, timely contribution and permitted availability. Do not erase the obligation exception with a cumulative percentage. |
| Recurring performance challenges the investment case | Receive a compatible actual/latest-outlook comparison to the original approved assumptions when available; route the strategic decision without forcing a monthly valuation or rewriting the original case. |
| A rolling window changes because an unusual month leaves | Explain entering, exiting and restated months; do not call overlapping observations independent trend evidence. |
| Original/final unit populations differ | Match expense to each population under the maintained expense-per-unit ruling; do not spread historical cost over new units. |
| Actual/annualized presentation changes | Preserve actual-dollar alert basis and contractual debt definitions. Dated stock balances stay unscaled. |
| Expenses are reclassified to capital | Accounting treatment, cash spent and physical work remain distinct; recoding is not a recurring saving. |
| A partial response arrives or the assignee leaves | Receive the supported part; preserve missing return, current actor, original commitment and next checkpoint. |
| A new situation falls outside existing examples | Continue supported work; develop the precise new method or specialist question, authority and deciding evidence. Do not force the nearest template or invent a default. |

<a id="analysis-remaining-substantive-decisions-and-configuration"></a>

#### Remaining substantive decisions and configuration

- **Renewal-pattern judgment and retention reasons:** Matthew agreed the narrowed MFR-LOCAL-037 pattern recommendation and FIN-041 reason-and-response direction. Preserve D-REN-05/06, actual evidence and offer authority. This settles the presented method choices, not property facts or a numerical renewal trigger. See the [current review decisions](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/2026-11-16-topic-completion/README.md#first-review-eight-monthly-decisions).
- **Turn-cost definition, F-E06:** Matthew agreed the standard starting view: costs matched to the same completed routine turns, alongside recorded accounting charges, with missing staff costs, late bills, unfinished work and upgrades visible. The calculation owner receives that definition and identifies remaining detailed conventions; the separate accepted move-out measure is unchanged.
- **Controllable-expense variance, F-E03:** preserve its draft qualifications rather than silently configuring a universal grouping or denominator.
- **Payment-plan counting and uncommon returns:** exact task/occurrence/window/reset handling and certain ambiguous return/simultaneous-obligation cases remain with the existing source questions. Do not count reminders as separate failures or turn two missed catch-up installments into compulsory takeover. Current-rent shortfall retains its distinct alert.
- **Measures-library gaps relevant to monthly conclusions:** capital expenditure per unit (GAP-CAPEX-PU), deferred-maintenance backlog (GAP-BACKLOG) and work-order cost (GAP-WO-COST) retain their specification gaps. Use supported dollars, work records, quantities and urgency where adequate; do not imply a standardized measure exists. The calculation owner resolves the precise class/population, cost/completeness, period and aggregation convention needed by the affected decision, with the monthly lead retaining the dependency in its existing case. A missing optional index does not block a supported monthly result; a missing decision-critical method limits that conclusion. This pass does not qualify the whole library.
- **Client inputs:** bind actual mandate, people, access, account/lease mappings, source scope, business-day calendar, reporting rhythm, buffer and applicable thresholds before operation. Missing configuration does not erase the reusable method or authorize guessed settings.
- **Written review and later qualification:** Matthew's substantive review, receiving into affected cards, specialist validation where necessary, implementation checks and operating proof remain separate. [Knowledge-to-Software and Build Readiness](references/operating-methods/knowledge-to-software-and-studio/envero-knowledge-to-software-and-build-readiness.md) carries those later stages.

<a id="analysis-check-the-current-monetary-screen"></a>

#### Check the current monetary screen

For a valid positive comparison base, check the current rule independently of the historical candidates. At a $100,000 base, changes of +$10,000 and −$10,000 do not cross; +$10,001 and −$10,001 do. At a $200,000 base, $15,000 and $20,000 changes do not cross, while $20,001 does. A $5,000 base with an $8,000 change does not cross numerically. Also check a smaller missing recurring bill or urgent obligation that merits qualitative attention, and an unavailable comparison that must not receive a clean pass. A crossing selects internal attention only; it must not automatically send a request.

<a id="analysis-source-contributions-and-receiving"></a>

### Source contributions and receiving

The initial written guide used company sources at commit **de3ba1838af7f4e97714c7045170966446a4ea85**. The 1 December completion pass reconciles that work and the 30 November additions against PR 140 baseline **9733dfb9e8fc1cea71a849dd7e72dc43a8594b05**, adding proposed screening and complete-month methods while preserving source decisions. The table explains substantive receiving; it is not another programme tracker. Original answers, selected evidence and older illustrative cases remain unchanged.

| Source | Received here | What remains separate or open |
|---|---|---|
| [Monthly package qualification](references/operating-methods/asset-management/procedures/AMG-21-01-REVIEW.md), [revenue reconciliation](references/operating-methods/asset-management/procedures/AMG-21-02-REVIEW.md), [financial correction](references/operating-methods/asset-management/procedures/AMG-21-03-REVIEW.md) | Applied to specific inputs, interpretations and correction/reopening duties; full procedures and examples linked rather than replaced. | Package qualification and revenue reconciliation have scoped earlier walkthrough agreements and remain proposed written pages. Financial correction remains proposed awaiting Matthew's review; no walkthrough agreement is claimed for it. None is qualified in operation. |
| [16 November monthly method](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/2026-11-16-topic-completion/monthly-financial-review/Monthly-Review-Completion-2026-11-16.md), sections 1–8 | Whole property picture; existing account groups; expense/service-value differences; stable reference, complete intervals, cash causes, proportional follow-through and recipient information. | Original evidence and useful illustrative cases remain at their source. The separate authorized historical rehearsal is internal design evidence, not live service. |
| [17 November whole-month proposal](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/acquisitions-am-and-workspace/subjects/12-monthly-financial/PROPOSAL.md), sections 3, 6–8 | Whole-month scan, discriminating investigation, unusual balances, stopping, multi-period continuation and receiving interfaces. | Reporting and forward-view receiving are now developed in [Monthly results and follow-through](#monthly-results), still proposed for review; the predecessor is not blanket approved. |
| [Calculation specification](references/operating-methods/asset-management/measures-and-calculations/EnVero_Calculation_Spec.md), [performance-indicator library](references/operating-methods/asset-management/measures-and-calculations/EnVero_KPI_Framework.md), [threshold register](references/operating-methods/asset-management/service-cards/09_threshold-register.md) | Exact applicable definitions, later unit-population ruling, signed changes, compatible ratios and threshold qualifications. | No formula owner replaced; candidate entries, client configurations and operating checks retain their standing. |
| [Property-document catalogue](references/operating-methods/asset-management/service-cards/property-document-catalogue.selected.json) | All 23 current-own-portfolio document identities, trailing-period/cash-flow content and applicable supplemental groups. | Future-client document selection is still tailored; an expected document is not proof of received or examined evidence. |
| [Leasing and collection selections](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/asset-management/service-cards/sr03-leasing-specifications-2026-10-08.selected.json) and [original financial/leasing answers](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/original-answers/financial-leasing.json) | Retain charge/collection distinctions, matched trade-out/renewal cohorts, common-horizon choice, delegation and actual-receipt requirements. Original FIN-018–021 and FIN-033–034 inform the applications; stale “unanswered” wording is not treated as a new interview need. | Clause-level card receiving still requires its owner. FIN-041's reason-and-response method was agreed at its presented scope; no settlement, payment or lease authority is created. |
| Financial-dashboard comparison design and 30 November source/method development | Actual-versus-pace separation, covered-window checks, entering/exiting/restated months, source/display consistency and explicit analysis plans. All rules needed here are stated or linked to current repository definitions. | Historical pilot property counts, dated denominators, incomplete dashboard mapping and old commands are not generalized or activated. No local-only file is required to use this guide. |
| Existing financial investigation, cash, portfolio, utility and covenant methods | Preserve supported cause before attribution, false-recovery tests, coherent portfolio contributions, matched utility service intervals, actual debt definitions and proportional follow-through. | This is application and proposed deeper receiving, not a fresh certification of every service card or all 586 previously mapped operating rows. |

<a id="analysis-original-monthly-knowledge-and-receiving-scope"></a>

#### Original monthly knowledge and receiving scope

The [full 36-answer continuation](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/2026-11-16-topic-completion/monthly-financial-review/INTERVIEW-CONTINUATION.json) is the direct source. The [monthly interpretation](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/2026-11-16-topic-completion/monthly-financial-review/Monthly-Review-Completion-2026-11-16.md) and [selected procedure context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/asset-management/evidence/accepted-procedure-context.selected.json) retain interpretations and selected evidence. The grouping below explains receiving across this guide and the linked complete-month method; it is not certification that every card or implementation has received every answer. Original qualifications remain controlling:

| Original answer group | Receiving meaning |
|---|---|
| Monthly answers 001–005 | Case priority depends on consequences; actual billing intervals; estimates distinct from books; no fixed recovery lag; repeated symptoms checked before alleging recurring failure. |
| Monthly answers 006–010 | Old debt, new deterioration and write-offs distinct; comparable collection-cycle dates; material-exception response scope; investigation/action/monitoring separate; all material open matters retained. |
| Monthly answers 011–017 | Departure economics and knowledge-at-budget-date; aggregate utility rate/usage/day analysis; drift before budget breach; meaningful dollar or percentage attention; no routine resident-charge reconstruction. |
| Monthly answers 018–023 | Readiness/concession interactions; staged units not automatically offline; transferred/reusable contents and supported cost; applicable documents and sheets reviewed; fragile one-off income; generalized future-client mapping remains separate. |
| Monthly answers 024–030 | Payroll plus outsourced labor/service; required turn counts/costs; billing versus service value; major stock purchase/use; qualitative resident benefits; shared fees; actual insurance/tax obligations. |
| Monthly answers 031–036 | Interim cash lows and month-end; proportionate payables oversight; realistic receipts; major causes rather than fixation on ordinary repair timing; overdue obligations/deferred work cannot prove recovery. |
<!-- method:analysis:end -->

---

<a id="monthly-results"></a>

[Back to reading choices](#choose-what-to-read)

<!-- method:results:start -->
<a id="results-monthly-results-outlook-and-follow-through"></a>

## Monthly results, outlook and follow-through

> **Source document**\
> **What it is for:** Turn qualified monthly analysis into comparable results, a supported outlook, useful owner and manager information, and accountable follow-through.\
> **Status:** Proposed; 1 December 2026. Awaiting Matthew's substantive review; not qualified in operation. Existing decisions retain their exact scope.\
> **Part of:** [Asset management methods](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/asset-management/README.md), process 21.4, comparable performance and owner reporting; develops the existing workflow identities AMG-21-06 and AMG-21-07.

Use this Work Guide when a monthly review or material update must become a result that someone can understand, decide from and carry forward. Begin with qualified property analysis, the existing open matters and the actual reporting mandate. The useful result is a supported assessment for each property, a compatible portfolio view, a year-end outlook, dated cash and debt implications, precise decisions or requests, and a clear continuation for every material unfinished duty. A satisfactory month may need no new request.

The [monthly analysis and investigation guide](#monthly-analysis) owns whole-package screening, investigation selection, family-specific analysis, calculations and dated cash construction. Use those methods here; do not repeat the scan or create a case for every metric. This guide owns assembling their contributions into the monthly result and receiving the necessary changes into the forecast, next budget, reports and continuing cases. The [monthly package guide](references/operating-methods/asset-management/procedures/AMG-21-01-REVIEW.md) owns source qualification; [revenue reconciliation](references/operating-methods/asset-management/procedures/AMG-21-02-REVIEW.md) owns the income, charge, receivable and cash relationship.

<a id="results-start-with-useful-information-for-each-recipient"></a>

### Start with useful information for each recipient

The first view should answer: what should I understand or decide now; what changed and why; where is the year likely to finish; what affects cash, obligations or the plan; and who acts next. Lead with an urgent decision or dated risk when needed. Allow the reader to reach the driver, comparison, source and existing case without losing the property, period or edition.

Keep one checked fact and calculation basis underneath the owner assessment, portfolio contribution, manager request and accounting explanation. A simpler first view does not remove professional coverage, evidence, exceptions or continuing obligations. The old financial dashboard is an optional reference, not a required layout, feature list or product. The view sketch below explains the information people need; it does not choose a product, screen layout or styling.

| Need | Read here |
|---|---|
| Understand the twelve investigation areas | [What the monthly review covers](#analysis-what-the-monthly-review-covers) |
| Understand who sees what, and when | [Review before sending to ownership](#results-review-the-work-before-sending-it-to-ownership) and [three connected views](#results-three-connected-views-of-the-same-work) |
| See the concise result, supporting comparisons or evidence | [Useful findings and optional detail](#results-show-useful-findings-first-and-keep-detail-available) |
| Put property results together without concealing differences | [Comparable property and portfolio performance](#results-amg-21-06) |
| Establish the annual landing and changes in expectations | [Supported year-end forecast](#results-produce-a-supported-year-end-forecast) |
| Explain the next actual lender test and decision lead time | [Forward contractual headroom](#results-show-forward-covenant-headroom-under-the-actual-agreement) |
| Make recurring findings improve planning | [Budget and plan feedback](#results-turn-recurring-findings-into-better-budgets-and-plans) |
| Assess management fairly and obtain a useful response | [Manager performance](#results-make-supported-manager-performance-findings-and-follow-them-through) |
| Prepare a satisfactory or limited monthly result and focused requests | [Owner and manager outputs](#results-amg-21-07) |
| Send the checked report and keep unfinished work moving | [Sending and follow-up](#results-send-the-monthly-report-and-follow-up-on-unfinished-work) |

<a id="results-show-useful-findings-first-and-keep-detail-available"></a>

#### Show useful findings first and keep detail available

Matthew's agreed direction is usefulness, owner value, quality and insight without distracting measurement clutter. Use the same checked analysis at three reading depths:

- **First view:** the supported property assessment, consequential changes, outlook, decisions and material continuing matters described below. Select the few numbers and comparisons that explain those conclusions; no fixed count or all-measures scorecard is required. A satisfactory month can be short.
- **Supporting view:** the reader selects or asks for a financial area, trend, measure, project or case. Show the relevant monthly/history/forecast comparison, explanation, alternatives and next action without repeating unrelated measures. Additional useful measures remain discoverable by their ordinary names.
- **Evidence view:** show permitted sources, dates, calculation definitions and standing, assumptions, reconciliations and unfinished evidence. Preserve the property, period and version across the three depths. An uncalculated or unsupported view is identified accurately; it is not displayed as zero or satisfactory.

Presentation choices do not turn analytical coverage off. A material risk, required obligation, consequential missing evidence, changed recommendation or time-sensitive opportunity must surface in the first view even if its underlying measure is normally hidden. Retain all material continuing matters in the compact open-work view, with urgent changes brought forward. Hiding a table is not permission to hide an overdue action or an adverse property inside a healthy portfolio.

Use [the analysis guide's comparison and measure selection](#analysis-choose-comparisons-and-measures-for-the-question). Several measures explaining one cause belong in one finding, with the supporting indicators underneath. Prefer the comparison that best explains the decision; offer other valid views without treating every possible chart as new work. Keep a measure in the routine view when it helps an owner understand performance, control risk, act or verify a result. Move redundant or persistently unhelpful display to optional detail, preserving required review and obligations. This specifies information behavior for the builder, not styling, an implemented interface or acceptance of the final package.

<a id="results-responsibility-and-authority"></a>

#### Responsibility and authority

The Asset Manager leads included owner-side interpretation and follow-through under the actual mandate. The Property Manager supplies relevant operating assumptions and performs routine property operations; accounting determines accounting treatment and controls its postings. Forecast, budget, debt and specialist owners receive changes within their own responsibilities. People or appropriately qualified artificial intelligence can perform authorized analysis and checking. Current financial procedures retain material Asset Manager review and human-controlled external sending. Preparing a recommendation or assigning a task grants no payment, posting, legal, contractual, distribution or lender-contact authority.

Here, **ownership** means the principal, sponsor or authorized ownership representative whose decisions sit above the Asset Manager's delegated authority. It does not mean that every investor receives the report or can direct the work. One person may fill both roles; the engagement still determines which decisions that person makes as Asset Manager and which require ownership authority. A person responsible for a forecast, release or continuing case is a work assignee, not necessarily a property owner.

This proposed guide develops comparable reporting and the agreed owner/manager output. It does not absorb full fund/entity or investor administration, independent assurance, year-end accounting, refinance execution or substantial capital leadership. A specialist handoff identifies the precise question, supporting inputs, competence needed and useful return; it is not an unexplained instruction to “consult a specialist.”

<a id="results-review-the-work-before-sending-it-to-ownership"></a>

#### Review the work before sending it to ownership

The normal sequence is:

1. **Prepare the analysis.** Bring together the qualified records, supported findings, plausible explanations and outstanding questions. Keep preliminary conclusions in the Asset Manager's working view.
2. **Have the Asset Manager review it.** Challenge the explanation, correct errors in EnVero's analysis and decide which questions or actions need another party's help. Resolve what the available records can answer before making a request.
3. **Work with the relevant people.** Send a focused request to the Property Manager, accounting or another responsible party when their input could materially change the conclusion or response. Show the work already done and what remains uncertain. Accounting determines accounting treatment and makes any authorized posting; EnVero corrects its own extraction or mapping.
4. **Assess the response and update the result.** Check new facts and explanations against the evidence, revise affected calculations and recommendations, and retain any material disagreement with its support and consequences. A reply alone does not prove the matter is resolved.
5. **Approve the ownership edition and send it.** The responsible Asset Manager checks the exact report, its limits, recipients and linked detail before approving release. The authorized human sender sends that edition. A material change before sending returns the affected claims and release decision for review; unchanged work need not be repeated.

The Property Manager does not have a veto over the report, and a satisfactory month does not need a new request or routine sign-off from every participant. Do not wait indefinitely for agreement: state a material unresolved difference fairly, limit the affected conclusion and identify the next action. An urgent known risk or required notice may need a qualified interim update before the complete review is finished. Supported independent conclusions may use a limited release when permitted; a nonessential missing item does not hold the whole report. The [sending and follow-up checks](#results-send-the-monthly-report-and-follow-up-on-unfinished-work) govern these choices.

<a id="results-three-connected-views-of-the-same-work"></a>

#### Three connected views of the same work

Use the same findings, calculations and continuing cases for all three audiences. Audience determines access and what someone needs to do; the [three reading depths](#results-show-useful-findings-first-and-keep-detail-available) determine how much explanation they choose to open. These are separate questions.

| Audience | What they need to see and do |
|---|---|
| Asset Manager working view | Preliminary findings, coverage and source limits, comparisons, evidence, contrary facts, unresolved questions, requests and replies. Review and correct the work; identify decisions and whether the report is ready to send. |
| Collaboration view | Give the Property Manager, accounting and other participants separate access appropriate to their roles. Show the issue, the work already done, the smallest useful question or action, supporting records, timing and response. Do not expose private ownership deliberation or unrelated confidential detail. |
| Ownership view | The reviewed performance and outlook, cash and obligations, supported opportunities, decisions reserved for ownership, and material work still underway. Allow permitted supporting detail and evidence without distributing unfinished internal hypotheses as conclusions. |

**Simple view sketch for the ownership report:**

| First view | Open for more detail |
|---|---|
| Property or portfolio, period, report edition and material limits | Included properties, financial cutoff, source coverage and review basis |
| What happened and why | The few useful measures, drivers, comparisons and supporting evidence |
| Where the year and cash are heading | Forecast assumptions, dated cash needs, debt tests and useful scenarios |
| Decisions needed from ownership | Recommendation and reason, credible alternative, consequence of waiting, who decides, decision date and what would change the recommendation |
| For your information and work underway | Supported progress and opportunities, actions within delegated authority, all material continuing matters, who acts next and the next check |

Lead with an urgent decision when necessary. A month without a new ownership decision can say so plainly; do not invent a decision card to fill a space. Keep preliminary working material separate from the released edition. Links opened from a released report must preserve that edition and the recipient's permissions; identify later corrections rather than silently replacing the evidence behind an earlier conclusion. These are information requirements for a possible interface, not a separate reporting workload or an implemented application.

<a id="results-one-connected-monthly-result"></a>

#### One connected monthly result

The proposed map shows this guide's handoffs, not a new software architecture. Detailed analysis remains in its owning guide. A wait limits the dependent conclusion while useful independent work continues.

```mermaid
flowchart TD
    A["Receive qualified analysis and prior open work"] --> B["Assemble compatible property results and portfolio contributions"]
    B --> C["Join actuals and remaining-year forecast assumptions"]
    C --> D["Confirm dated cash needs and actual future debt-test windows"]
    D --> E["Asset Manager reviews findings, evidence and proposed response"]
    E --> Q{"Enough support for the intended decision or release?"}
    Q -->|No| R{"Can available records or internal reconciliation resolve it?"}
    R -->|Yes| B
    R -->|No| F["Limit affected claim; prepare smallest useful request"]
    F --> G["Relevant Property Manager, accounting or specialist supplies facts or proposed action"]
    G --> V["Assess reply; update and recheck affected conclusions"]
    V -->|Useful new evidence| B
    V -->|Partial, disputed or late return| F
    F -->|Permitted supported limited release| H
    Q -->|Yes| H["Prepare ownership result, supported manager assessment and decisions"]
    C --> I["Person responsible for budget receives durable changes at next actual milestone"]
    I -->|Incorporated or rejected with reason| H
    H --> J{"New action or reserved decision needed?"}
    J -->|Yes| K["Record decision or waiting state, responsible person and evidence due"]
    J -->|No| L["Supported no change or monitoring; keep continuing duties"]
    K --> M["Asset Manager approves exact edition, permitted audience and linked detail"]
    L --> M
    M --> S["Authorized human sends the approved edition"]
    M -->|Material change before sending| E
    S --> N["Record delivery; assigned person continues unfinished actions and outcome checks"]
    N -->|Changed source, failed action or next review| A
```

A decision that must occur before the complete report uses an appropriately qualified interim update. Required notices follow their actual terms. Material disagreement or a late reply does not create a Property Manager veto: the Asset Manager can choose a permitted limited release with the uncertainty and continuing action stated. The map does not require the next budget to be finished before this month's report: its future receiving duty remains with the person responsible for the budget and the actual milestone. These are roles; one person may perform several of them.

<a id="results-amg-21-06"></a>
<a id="results-assemble-comparable-property-and-portfolio-performance"></a>

### Assemble comparable property and portfolio performance

This develops the existing comparable-performance workflow, AMG-21-06, under process 21.4. Start when a monthly or owner decision needs comparison across properties, entities or periods. A useful portfolio result explains both the combined movement and each property's contribution, with eligible population, basis and limitations visible.

1. **Define the question and permitted population.** Name the property/entity set, reporting and comparison periods, currency, accounting basis, ownership perspective and permitted audience. Distinguish property operating totals from an ownership-interest view. An investor or entity consolidation uses accounting's qualified treatment and actual scope; do not infer eliminations or multiply every cash payment by an ownership percentage.
2. **Build from the qualified property contributions.** Receive actuals, original budget and effective amendments, prior/current forecast editions, supported drivers, important limits and continuing duties from each property's analysis. Confirm measure/account mapping, signs, population and period. Similar labels do not prove comparable definitions.
3. **Separate reported totals from like-for-like comparisons.** A useful reported portfolio total may combine different books or asset stages when that qualification is explicit. A claim about comparable operating performance needs a defensible common basis or eligible subgroup. Keep property totals visible when a comparison is ineligible. Do not normalize cash and accrual records by an unsupported adjustment.
4. **Calculate from compatible underlying amounts.** Sum disjoint dollar contributions; recalculate ratios from their compatible summed operands. Do not average property percentages or monthly ratios to create a portfolio result. Apply maintained unit, cost, growth and denominator rules from the [calculation specification](references/operating-methods/asset-management/measures-and-calculations/EnVero_Calculation_Spec.md). Zero, absent, incompatible, prohibited and not applicable remain distinct.
5. **Explain population changes separately from performance.** Keep acquisitions, exits, partial periods, unavailable sources and material scope changes explicit. For a same-property comparison, freeze the eligible set across both periods and exclude an ineligible property's numerator and denominator together. A larger portfolio is not automatically better same-property performance. Separate entering/exiting properties or periods and restated common observations in the bridge.
6. **Retain offsets, local accountability and risk.** Show major expense totals and useful underlying line-item movements with their contributing properties, available budget/prior comparisons and supported explanations. Retain material favorable and adverse contributors and the relevant property causes or hypotheses. A combined gain does not resolve another property's repeated shortfall, liquidity problem or missed duty. A supported combined recurring-cost issue can warrant attention below each property's alert. Inspect available contracts, invoices and prior bills before a focused request. Actual cost, conditional annual exposure, proved overcharge, received refund and savings remain different. Do not merge unrelated cases or share another client's information merely to enlarge a sample.
7. **Check and receive the result.** Reconcile property contributions to the stated total and explain any residual. A reviewer independently reconstructs consequential calculations and checks excluded populations. The monthly lead receives a supported common view, property-specific decisions and limitations. If accounting treatment or one property's support is unresolved, release only the named supported view and assign the dependent return.

Peer comparison also needs relevant asset condition, scale, service, geography, mixed use, period and book. Show nominated members and exclusions; the subject is excluded from its peer mean. A peer gap directs investigation, not a finding of achievable savings. A qualified whole-property-cost-per-residential-unit indicator is not clean residential efficiency where commercial allocation is unsupported. Use the analysis guide's current population and annualization rules rather than revive historical dashboard denominators.

**Wholly hypothetical arithmetic check:** On the same supported period and book, property A has income 120 and expense 80; property B has income 60 and expense 70. Combined income is 180, expense 150 and net operating income 30. Combined expense/income is 150 ÷ 180 = 83.33%, not the 91.67% average of the two property ratios. B's loss of 10 remains visible beside A's positive 40. This does not prove B's cause or that A's cash may fund B.

A missing property's figures produce a supported subtotal with selected/included counts and the exact limitation; they cannot become a zero-filled whole-portfolio result. F-R07's nonpositive-prior rule and each metric's actual conventions still apply. Reported totals, comparison eligibility and real funding authority are three separate questions.

The result is ready for its stated use when the population and basis are explicit, material contributions reconcile, important differences are explained or limited, and decisions and unfinished evidence duties reach their actual owners. FIN-039 preserves every asset's own accountability; it does not require equal effort or intervention for a supported temporary shortfall consistent with an agreed plan.


<a id="results-produce-a-supported-year-end-forecast"></a>

### Produce a supported year-end forecast

Present the expected full-year operating result and its change from the prior forecast, alongside monthly and year-to-date actuals and the original budget. Forecast through the property's actual fiscal year-end; extend the cash/debt view beyond that date where obligations require it. Calendar year-end is not a silent universal assumption.

<a id="results-assemble-the-forecast-from-existing-analysis"></a>

#### Assemble the forecast from existing analysis

1. **Pin the basis.** Identify property/entity, population, fiscal year, actual cutoff, evidence date, accounting basis, account mapping and forecast edition. Retain original budget, effective approved amendments and the forecast available before this month's actual result. A report received later is later evidence.
2. **Establish actuals through the cutoff.** Use the qualified financial records. Reproduce the relevant year-to-date totals and disclose unresolved accounting or source effects. Reported and separate analytical estimates remain distinct. Do not call an estimated missing cost booked actual.
3. **Forecast the remaining months.** Use the analysis families' supported drivers. Retain signed lease commencement and concession dates, realistic unsigned leasing/renewal assumptions, expected collection/loss treatment, known contracts and staffing, seasonal/service-day utility needs, recovery timing, tax/insurance obligations and necessary work. Distinguish earned income from receipt timing. Uncertain termination fees and bad-debt recoveries stay qualified; neither a spike extrapolated unchanged nor automatic zero is the default.
4. **Join the periods once.** For an additive flow on a compatible basis: expected full-year result = actuals through cutoff + forecast remaining-period result. Compute income and expense components, then net operating income. Do not annualize year-to-date actuals and add remaining months; do not average monthly ratios. A full-year ratio is recalculated from its compatible full-year components.
5. **Explain the changes.** Bridge the prior full-year expectation to the current one through newly realized actual-versus-prior-forecast differences, restated earlier periods, changes to remaining assumptions, population/basis changes and an explicit residual. Separately compare the full-year forecast to original budget and approved amendments. A timing shift within the year may net to zero annually while still changing cash risk; a shift across year-end does not.
6. **Challenge decisive uncertainty.** Show a supportable base case and a meaningful adverse or alternative case where it changes a decision. Use coherent related assumptions and relevant history, not arbitrary percentage shocks or invented probability weights. Identify the assumption whose verification or change would reverse the recommendation.
7. **Receive and check.** Artificial intelligence prepares the schedule, changes and focused gaps. The Property Manager supplies material operating assumptions; accounting confirms treatment; the Asset Manager reviews the consequential judgment. The forecast owner updates one maintained edition and verifies that the owner explanation, cash outlook and relevant debt/plan uses received the change.

Each material changed assumption needs its previous value, new value/range, effective period, source and reason, current actor, verification point and consequence. This information can stay in the existing forecast/case; it does not require another monthly report or new assumption register.

Forecast missing components explicitly. Supported partial figures can be released with their coverage, but an unquantified material missing line prevents an unqualified annual total. Do not sum a partial set and call it the whole year. When a supported estimate is used, identify how sensitive the recommendation is to it.

<a id="results-a-small-calculation-that-exposes-the-method"></a>

#### A small calculation that exposes the method

Entirely invented example, amounts in thousands:

| View | Actual through September | October | November–December | Full year |
|---|---:|---:|---:|---:|
| Prior forecast available before October closed | 900 | 100 forecast | 200 forecast | 1,200 |
| Current forecast after October closed | 900 | 80 actual | 190 forecast | 1,170 |
| Supported adverse remaining-period illustration | 900 | 80 actual | 170 forecast | 1,150 |

The current forecast is 30 below the prior forecast: 20 from October's actual shortfall and 10 from changed remaining assumptions. If original budget was 1,240, composed of 1,040 through October and 200 afterward, current year-to-date actuals of 980 are 60 below budget, and remaining expectations are 10 below budget: a full-year forecast shortfall of 70. These are different comparisons.

Explain the reasons for the 20 and 10 using actual evidence in practice; arithmetic alone cannot identify market conditions, manager execution or planning error. A current forecast of 1,170 does not approve spending or erase the 1,240 original target. The adverse illustration is an alternative expectation, not a second loss to subtract from the base.

<a id="results-connect-earnings-to-dated-cash"></a>

#### Connect earnings to dated cash

Use the [analysis guide's dated cash method](#analysis-build-a-dated-cash-outlook-and-connect-debt-correctly) alongside the annual earnings forecast. Reconcile restricted and accessible opening funds, expected receipts, required payments, commitments and transfers. Include each obligation once. An unpaid cost can already be in earnings while its payment remains ahead; a capital payment may affect cash without being an operating expense.

Show month-end cash and material interim lows, their dates, the actual applicable buffer and the assumptions that could change adequacy. Beyond the normal near-term view, carry material later obligations, fiscal year-end funding needs, maturities and earliest decision dates. Do not infer that a full-year operating surplus funds a payment due before receipts or that another property's surplus is available.

MFR-LOCAL-031 requires coordination with the Property Manager's outlook and an explanation of causes. MFR-LOCAL-035 directs attention to the larger operating/cash problem rather than ordinary repair invoice timing. MFR-LOCAL-036 requires checking overdue obligations and deferred necessary work before describing stable bank cash as recovery. A safe agreed rescheduling can support monitoring if later funding and service consequences are adequately addressed.

Period earnings and cash flows are related but different; this limited distinction is supported by the [Securities and Exchange Commission's financial-statement guide](https://www.sec.gov/about/reports-publications/beginners-guide-financial-statements). That educational source does not determine a property's accounting treatment or turn this monthly method into an audit.

<a id="results-show-forward-covenant-headroom-under-the-actual-agreement"></a>

### Show forward covenant headroom under the actual agreement

Use [F-D01](references/operating-methods/asset-management/measures-and-calculations/EnVero_Calculation_Spec.md#f-d01), [F-D02](references/operating-methods/asset-management/measures-and-calculations/EnVero_Calculation_Spec.md#f-d02) and [F-D03](references/operating-methods/asset-management/measures-and-calculations/EnVero_Calculation_Spec.md#f-d03) at their exact standing. Their technical contracts remain draft specifications where so labeled; accepted owner coverage-view rulings do not approve every technical convention. **Headroom means the distance between a calculated measure and its applicable requirement.** It is not itself a new warning threshold.

For each applicable material test, the monthly view must identify:

- Executed agreement, amendments, actual borrower/property/debt scope and the precise clause.
- Whether it is an ongoing performance covenant, reporting duty, distribution/cash-management trigger, reserve-release condition, extension requirement or another event-specific test.
- Its numerator and denominator, exclusions/adjustments, measurement period, permitted annualization, comparison operator and test/notice dates.
- Current supported actual result and source cutoff; separately, the projected result at the next relevant test date and further tests whose risk needs earlier action.
- Remaining actual versus forecast inputs, applicable debt schedule, rate/cap/amortization changes and support for each scenario.
- Consequence of approaching or crossing the requirement, actual notice/cure/waiver conditions and the decision lead time, as established by the qualified agreement owner.

For a future trailing-period test, build the exact required window using actuals already known and forecast periods not yet realized. Do not substitute the next 90 days or the fiscal-year forecast because it is convenient. Reconcile eligible components to the accounting/forecast and debt records; aggregate eligible dollars before division. Cash-payment sufficiency, management coverage and contractual compliance remain separately labeled.

For F-D02's confirmed simple ratio with positive eligible debt service:
- Ratio-point headroom = eligible numerator ÷ eligible debt service − required ratio.
- Dollar numerator cushion = eligible numerator − required ratio × eligible debt service.

Use the required period and name the actual numerator; do not label it net operating income if the agreement defines a different cash-flow measure. The dollar cushion describes numerator room at the stated denominator. A changed debt schedule requires recalculation; it is not a guaranteed permissible decline. Debt-yield, loan-to-value, liquidity and other conditions use their own actual definitions, not this algebra by analogy.

**Invented boundary check:** A stipulated test requires a ratio of at least 1.20. Eligible numerator 126 and debt service 100 give 1.26, 0.06 ratio-point headroom and 6 of numerator cushion. At a later test, projected numerator 119.5 and debt service 100 give 1.195 and −0.5 cushion. Compare at the supported precision: rounding 1.195 to 1.20 must not create a pass. This is projected risk at the later test, not evidence of a present breach. If the actual clause uses a strict comparison, equality receives that treatment.

The useful conclusion is: what is supported now, when the projected constraint could bind, which assumptions move it, and when a feasible response must start. No universal 15% warning, automatic lender call, assumed cure right, guaranteed waiver or generic covenant formula is introduced.

The Asset Manager prepares options within its mandate: operating correction, feasible timing/funding, appropriately scoped debt advice or a reserved decision. The debt/agreement owner confirms interpretation and consequences. A request for relief is not relief granted; a waiver must be current, effective and applicable to the exact test. Actual certificates, notices and lender communications follow their separate authority. Missing consequential terms mean “contractual result not established,” with a named interpretation request; supported management scenarios can still be useful.

For a material financing choice, state what must be decided, by when, the recommended action, potentially unused preparation cost, remaining funding or exposure, what would change the advice and who acts next. Link to the [financing method and comparison](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/2026-11-16-topic-completion/financing/FINANCING-COMPLETION-DRAFT.md#12-prepare-maturity-negotiate-recovery-and-protect-an-orderly-exit). A supported decision to avoid new spending is useful when the current route is dependable and waiting preserves options. If terms, cash or timing invalidate the backup, revise the advice and identify recipients relying on the prior edition. Preserve the old reasoning and surviving obligations. Issuing the monthly report does not close an unfunded maturity or an unanswered spending decision.

The [Office of the Comptroller of the Currency's refinance-risk guidance](https://occ.treas.gov/news-issuances/bulletins/2024/bulletin-2024-29.html) supports evaluating debt timing, changing conditions and future repayment/refinancing capacity. It is bank-supervision guidance, not this borrower's covenant, a required EnVero threshold or proof that refinancing is available. Current agreement-specific data remains indispensable.

<a id="results-turn-recurring-findings-into-better-budgets-and-plans"></a>

### Turn recurring findings into better budgets and plans

A realistic forecast and accountability for the original plan must coexist. FIN-032 expressly supports both; MFR-LOCAL-012/013/030 direct proportionate investigation and supported forward-budget adjustment.

For a recurring miss or durable favorable change, establish the underlying driver before proposing a new budget assumption:

| Cause supported by evidence | Proper receiving |
|---|---|
| A known executed term was omitted when the budget was prepared | Correct the forecast and proposed next-budget input; have the responsible preparer address the specific planning error. Expand process review only for recurrence or material decision consequences. |
| A lease starts later, a rate changes or another fact changes after approval | Update the expected earning/cost dates and explain the changed assumption. Do not retrospectively call the original budget defective without evidence. |
| Market or structural conditions persistently differ | Prepare a supported future assumption/range, source date and sensitivity. Retain the original target and explain why it is no longer the best estimate. |
| Manager execution remains deficient | Forecast realistically, but keep the corrective action and accountability open. Lowering a forecast does not excuse missed controllable duties. |
| Postings are repeatedly low but obligations have not fallen | Resolve service-period/accounting support. Do not lower the next budget merely to fit incomplete expense recognition. |
| Temporary timing or an unusual recovery explains the difference | Preserve its actual benefit/cost and appropriate future timing. Do not turn it into a recurring annual assumption without support. |
| Correctly purchased service has changed in scope, value or required frequency | Carry the actual service decision and its effective cost into the forecast and next budget, subject to authority and contract terms. |

Use the existing plan/forecast record for the proposed receiving item: affected account/driver, evidence and comparison, durable versus temporary cause, proposed amount/range and effective period, necessary operating decision, responsible budget preparer, and the next actual budget milestone. At that milestone, verify the changed assumption is present in the identified budget version or record why it was rejected. A sent suggestion is not incorporation.

Do not impose a fixed number of misses or reset the baseline automatically. A single confirmed structural change can justify a revision; repeated misses alone do not prove the budget was wrong. Preserve the old baseline, reason for change and current approved amendment separately. Forecast revision grants no spending, distribution or strategy authority.

**OWN-050, scoped answer:** On 1 December 2026 Matthew agreed with the presented approach: revise forecasts when credible evidence changes expectations, and recommend a plan change when evidence calls for a different strategy, capital commitment or hold period. Temporary setbacks may support revised timing and correction while retaining strategy. Preserve the original plan and history without hiding misses. EnVero recommends; ownership decides reserved changes. No fixed month count or actual spending or funding authority follows. [Decision and scope](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/2026-11-16-topic-completion/owner-investment/COMPLETION-REVIEW-2026-11-16.md#group-1--resetting-expectations-and-the-investment-plan).

Explain what the changed outlook means for the owner's recorded distribution, capital, timing and holding objectives. Give the proposed decision, reason, feasible alternative, consequence of waiting and evidence that would change the advice. Keep an unknown owner tolerance unknown. A supported forecast can be reported while the reserved strategy decision remains pending; proposed strategy and conditional funding must remain clearly labeled.

The [owner investment guide](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/2026-11-16-topic-completion/owner-investment/OWNER-INVESTMENT-WORK-GUIDE.md) develops plan changes, late contributions and competing commitments. Matthew agreed with the three presented approaches; detailed extensions remain proposed. For a late contribution when reduced distributions are declined, show the amount, date and obligations; present feasible options, a preferred response and consequence of waiting; return before options expire and continue authorized protection. Do not assume refinance, sale or contribution; wait only if obligations are covered. Owner acknowledgment is not money. Assess combined timing and realistic downside with available information. Recommend feasible staggering or reduced optional commitments when that protects funding without materially sacrificing value, and show the costs and tradeoffs. Two plans cannot both rely on the same unallocated funding. The implications depend on whether properties have the same ownership, separate ownership or are part of the same fund; shared owners or fund membership alone do not establish unrestricted cash or cross-funding authority. Proceed when combined needs are funded and fit ownership; otherwise present feasible owner alternatives. No actual funding or spending authority, universal reserve or automatic strong-asset sale follows. Carry the case and surviving duties through the existing method.

<a id="results-make-supported-manager-performance-findings-and-follow-them-through"></a>

### Make supported manager-performance findings and follow them through

The monthly review must be willing to identify demonstrated execution failures, useful good performance and credible improvement opportunities. Fairness is an evidence standard, not a reason to leave all accountability unresolved.

<a id="results-affirmative-evidence-standard"></a>

#### Affirmative evidence standard

A supported material finding states the following, at a depth proportionate to the issue:

1. **The duty and expected result.** Identify the actual agreement, accepted operating plan, specific commitment or clearly established responsibility, its period and any prerequisite. Distinguish contractual obligations, agreed targets and a proposed professional expectation. Do not judge past work against a newly invented target.
2. **What happened.** Use dated source records and relevant outcomes: request and approval chronology, work/readiness records, actual prospect follow-up, payment applications, service evidence or agreed updates. Separate reported completion from the result actually established. Deduplicate repeated records before counting failures.
3. **What the manager could influence.** Assess authority, access, funding, staffing/support, owner decisions, contractor dependencies, market conditions and reasonable actions available at the time. External conditions may explain an outcome while a missed warning or follow-up remains within management responsibility.
4. **The explanation and contrary evidence.** Consider the Property Manager's account and existing evidence before concluding cause. A credible supported explanation can reverse a criticism. An unanswered request does not prove the suspected operating failure, though a separately established failure to respond may itself warrant attention.
5. **The consequence and reach of the conclusion.** Identify service, resident, financial, timing or control consequences. Quantify avoidable loss only where support exists; use a range or leave the amount unquantified. A demonstrated execution problem can need correction before its exact dollar effect is known. One event does not automatically prove a company-wide pattern.
6. **The feasible corrective response and check.** Name who can change the cause, what support/decision they require, the expected result, a justified checkpoint and evidence of improvement. Keep the operating duty with the proper party.

This is proposed synthesis of MFR-LOCAL-004/005/006/018/025/026/033, FIN-032–034, OPS-011–016/039/040 and the existing performance-improvement form. It adds no new score, sanction, cure period, staffing ratio or authority.

For a favorable manager finding, check that the result is not sustained by a materially missing bill, deferred necessary work, unresolved service failure or unperformed prior commitment. Use existing financial and operating evidence proportionately; ordinary satisfactory work does not require a new inspection or cost study merely to support praise. State the actual contribution and tested scope, with confirmation accurately labeled. A favorable property result alone does not establish strong management across all duties. Manager composite scores and numerical cure triggers remain deferred; vendor ratings are separate.

Use precise conclusions. “Readiness missed its agreed date because a supported scheduling step was not completed” is narrower and more useful than “the manager caused the income shortfall.” “The cause remains disputed; the readiness plan needs correction now” is possible where action is clear but loss attribution is not. Equally, a supported prompt response, appropriate escalation, sensible service choice or consistent follow-through can merit positive acknowledgment without claiming all financial improvement was caused by the manager.

<a id="results-from-finding-to-improvement"></a>

#### From finding to improvement

Use the [existing performance-improvement form](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/asset-management/service-cards/case-and-change.selected.json), at `/supporting_template/exact_markdown`, within the existing case. The form is a prepared starting template under RANK-MGMT-R01, not an approved plan for a property. Fill only relevant fields; do not add a duplicate monthly performance register.

A usable plan identifies the specific gap, source expectation, baseline, evidence and alternatives; the proposed remedy and responsible person; necessary owner/company support; realistic dates and their basis; expected result and verification; agreed checkpoints; actual decision maker; and disagreement or missing acceptance. A promise to “do better” is insufficient. Nor should a manager promise a completion date they cannot support when the useful next commitment is obtaining a part, approval or qualified diagnosis.

Apply the accepted contact and escalation direction:

- **OPS-011/012:** routine cases go to the on-site Property Manager. Repeated missed dates after discussion, missing communication or risk to residents/property can justify regional involvement. Preserve the original commitment and EnVero's follow-through.
- **OPS-013:** one repaired item is not proof that recurring follow-through improved. Look for consistent delivery, proactive communication and proper closure over relevant later opportunities. No fixed case count or observation period was adopted.
- **OPS-014/015:** if a regional plan fails, establish why and involve appropriate company leadership. Consider support where a capable, communicating manager lacks staffing or training; consider a change when needed support exists but follow-through/accountability remain deficient. Employment decisions remain with the actual employer and mandate.
- **OPS-016:** comparable repeated problems across properties or after manager changes, together with leadership support/follow-through failure, can support a company-level concern. Similar outcomes alone are not the whole test. A replacement evaluation requires a credible better alternative, costs, continuity and actual contract rights.
- **OPS-039/040:** routine credible staffing assurance with satisfactory service can warrant light-touch confirmation and monitoring. Do not automatically demand detailed staffing records or extra inspections. For a meaningful service problem, assess actual quality against what was agreed, using the Property Manager for normal vendor handling.

Escalation is proportionate to consequence and authority. It need not wait for repeated harm when an urgent known risk exists. It does not automatically terminate a contract, transfer operational responsibility to EnVero, expand fees or prove the remedy worked.

<a id="results-preserve-the-exact-response-expectation"></a>

#### Preserve the exact response expectation

**MFR-LOCAL-008 and the threshold register's scoped later direction are controlling evidence for this application:**

After EnVero reviews the available documents and sends focused questions for a **material financial shortfall like the discussed case**, seek a **substantive initial response within two business days**. The response should give supported explanations already available, proposed action on known issues, and who will supply missing evidence by when. Agree realistic timing for the remaining investigation separately. Urgent risks surface sooner.

This is not a universal two-day resolution commitment, a requirement for every supporting document within that window, an adopted numeric variance threshold, or an amendment to every engagement. The older T-F02 15%/$2,500 and 48-hour wording remains historical “On file” material, not a permission to replace the later scoped ruling. FI-05 is the recorded receiving procedure; the parent/card owner should check its current body rather than infer it from the register.

For actual use, establish the applicable business-day calendar, request/sending evidence and any engagement-specific timing rule. The source does not settle every cutoff/time-zone convention; do not guess one and call it accepted. Retain the requested due date and its basis. Do not restart the clock after a cosmetic reminder or confuse a draft with a sent request. A delivery failure requires communication repair, not an automatic finding that the Property Manager ignored the request.

If the response is partial, receive what is supported, identify the consequential missing return, preserve its actor and realistic checkpoint, and continue independent work. If overdue, first establish delivery, applicability, existing updates and the consequence of waiting. Escalate through the accepted contact route where handling or risk warrants it. Avoid automatic daily chasing or copying every routine question to regional leadership.

<a id="results-amg-21-07"></a>
<a id="results-define-the-owner-deliverable-including-a-satisfactory-month"></a>

### Define the owner deliverable, including a satisfactory month

**Proposed useful default:** one concise property-level monthly assessment with linked detail and a compact list of all material open or monitored matters. Define the owner, Asset Manager and Property Manager information needs independently of any interface. Matthew's 1 December clarification makes the old dashboard optional reference: preserve useful source relationships and professional requirements, without inheriting its screens, chart counts or layout. A fresh, simpler presentation is an available choice. No fixed page count, new portal, compulsory meeting or separate seven-report bundle is required, and no interface is prescribed here.

The first view should answer five questions: What happened? Why? Where is the year likely to finish? What could affect cash, obligations or the plan? Who needs to do what next? Lead with decisions when urgency warrants it.

| Component | Required useful content |
|---|---|
| Basis and conclusion | Property/entity, month and fiscal year, financial cutoff, evidence/as-of date, scope, source edition and review status. State the supported assessment and material limits together. |
| Performance | Monthly and year-to-date actuals against original budget; relevant prior forecast/history; nonoverlapping major drivers and residuals. Retain favorable, adverse and offsetting effects and supported service value. |
| Outlook | Full-year forecast against original budget and the prior forecast; principal changed assumptions, uncertainty and meaningful scenarios. Separate achieved results from expectations. |
| Cash and obligations | Accessible starting funds, expected material receipts/payments, month-end and interim low points, restrictions and actual buffer. Show material later funding/maturity needs, current versus projected covenant results and unresolved agreement inputs. |
| Decisions, objectives and opportunities | Supported progress against the property's agreed owner objectives; exact choice, recommendation/reason, credible alternative, consequence of waiting, decision owner and date/condition. Show an opportunity as proposed until its action and benefit are evidenced. |
| Reviewed work and results | A concise monthly view from existing shared cases: finding → recommendation → authorized action by the assigned actor → checked result, with improvement underway, next action and any later durability check. Distinguish recommendation, implementation, reported completion and verified result; retain one-off versus recurring effects and uncertainty. No duplicate accomplishments register or assumption that EnVero performs every action. |
| Continuing work | All material open/monitored matters, including unchanged ones; changed, overdue and decision-needed items first. Each gives current stage, performer, accountable person, next action/checkpoint, expected evidence and remaining uncertainty. |
| Supporting detail | Source-linked financial/operating comparisons, reasoning, calculation definitions and evidence accessible at the recipient's permission. Keep raw resident detail, private owner deliberation and internal quality-control clutter out of routine requests. |

A portfolio view is an additional comparable contribution view, not a replacement for each asset's assessment. FIN-039 preserves individual asset accountability. State included/excluded permitted populations and aggregate compatible dollars; another property's profits do not establish available funding.

The Asset Manager's working detail also needs source coverage, reconciliations, assumptions, contrary evidence, unresolved questions and release state. The Property Manager's view needs its focused requests, material operating context, assigned actions and required returns; it does not need private owner deliberation. Drilldown should move from a conclusion to its driver, comparison, source and existing case while preserving the selected property, period and version. These are information and navigation requirements, not mandatory screens. Show unavailable or inapplicable items accurately. An unknown covenant does not prevent a supported rent explanation; it prevents an unqualified covenant conclusion. A required report with unresolved mandatory content must use its actual qualification/release route, not silently omit that content.

At release, verify the actual recipient, purpose, role permission and effective access to linked detail and attachments. Raw resident evidence, bank identifiers, private owner deliberation and sensitive staffing detail stay restricted unless needed and permitted. A private-folder label is not an access test. Wider case reuse, public examples and model training require their own authority; a portfolio pattern does not expand disclosure rights.

<a id="results-what-a-satisfactory-month-should-say"></a>

#### What a satisfactory month should say

The following is a wholly hypothetical wording pattern, not a property conclusion:

> **The reviewed evidence supports continuing the current plan.** The month's and year-to-date income and expense movements are explained on the stated basis, and the supported remaining-year assumptions do not change the current annual outlook materially. The dated cash schedule covers the identified obligations under the confirmed restrictions and property buffer. Applicable current and projected debt tests are shown separately; no new intervention is indicated within the supported scope. The listed existing monitoring continues. No new owner decision or Property Manager request is needed from this review. The next normal review and the stated changed-condition triggers remain in effect.

Use each sentence only when its work actually supports it. If debt inputs are unavailable, replace that sentence with the exact limitation and actor; do not leave a generalized all-clear. If useful annual or cash work is still awaiting material evidence, identify the supported portion and what remains pending. “No alerts” alone cannot establish a satisfactory review.

The owner should also understand good management or deliberate spending: what was done well, the evidence and the limit on attribution. Do not invent savings, renewal causation or a new action simply to make the month seem productive.

<a id="results-a-limited-month-with-the-same-headline-numbers"></a>

#### A limited month with the same headline numbers

If reported results meet budget but a consequential recurring bill may be absent, say so beside the result. Preserve the reported figure and a separately supported estimate or unknown. Identify whether the Property Manager is obtaining the invoice, accounting is determining treatment, or EnVero is correcting its own extraction. Explain which annual, cash or owner decision depends on the answer.

Supported independent analysis can be released with that limit. The annual performance conclusion is not complete merely because reported arithmetic matches. The [November 17 monthly proposal](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/acquisitions-am-and-workspace/subjects/12-monthly-financial/PROPOSAL.md) retains the earlier missing-bill and satisfactory-month examples. Their whole-month forecast and reporting use here preserves their proposed standing.

<a id="results-follow-a-missing-invoice-through-the-monthly-result"></a>

#### Follow a missing invoice through the monthly result

This extends the [existing missing-utility-invoice example](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/acquisitions-am-and-workspace/subjects/12-monthly-financial/PROPOSAL.md#accepted-missing-invoice-case-with-a-proposed-cross-period-handoff). It is a hypothetical teaching case, not a property finding or a new reporting requirement. The original case owns the invoice and correction facts; the annual and dated-cash assumptions below are additional illustrative facts.

The case starts with October reported net operating income of $72,000. Allowing separately for an estimated missing $6,000 bill gives $66,000, matching October's budget. A later $6,400 invoice and verified October accounting correction establish $65,600. The $6,000 estimate is replaced, not added again.

**Additional assumptions for this continuation:** qualified January–September net operating income is $600,000; the unchanged November–December forecast is $134,000. The previous $800,000 full-year forecast already included October's $66,000 analytical estimate. In a complete dated cash schedule, accessible funds immediately before the invoice's illustrative 20 November payment are $25,000. The prior schedule already included its $6,000 estimated payment on that date. All other dated flows are unchanged, and this payment produces the schedule's lowest balance before the next supported receipt. The case's stipulated cash buffer is $18,000; it is not an EnVero standard.

The illustrative dated records also show that the supplier first sent the invoice on 4 November and the Property Manager forwarded it to accounting that day. The review has not yet established who was responsible for the absent October accrual or why it was missed. That distinction changes the management conclusion below.

| Part of the review | Supported result and useful judgment |
|---|---|
| October performance | Corrected net operating income is $65,600, or $400 below the unchanged $66,000 budget. The earlier reported $6,000 upside was an absent cost, not proved operating savings. |
| Year-end forecast | $600,000 + $65,600 + $134,000 = $799,600. The forecast falls $400 from its previous $800,000 because that edition already allowed for $6,000. Do not subtract the full invoice again or multiply this correction by twelve. A changed assumption for later bills would need separate evidence. |
| Dated cash | The expected low changes from $25,000 − $6,000 = $19,000 to $25,000 − $6,400 = $18,600 on 20 November. That is $600 above the case's buffer. Replace the payment once; recognition in October is not another November cash outflow. Actual bank cash changes only when payment occurs. |
| Management judgment | The records support prompt forwarding by the Property Manager; they do not support blaming the manager for the missing October cost. Accounting checks the applicable close duty and cause of the absent accrual. A dated record showing an earlier missed responsibility could change that conclusion. Correct any EnVero extraction error internally; accounting owns treatment and posting. |
| Recommendation and continuing work | On these assumptions, retain the operating plan and continue the existing payment and next-close checks. No additional funding is indicated by this schedule. An earlier due date, delayed receipt, new obligation or different required buffer could reverse that advice; revise the dated schedule before relying on it. The payment and any prevention action remain open after report release. |

**Illustrative ownership explanation, after Asset Manager review:**

> October's corrected net operating income is $65,600, $400 below budget. The apparent upside came from a missing utility bill. Our previous forecast already allowed for most of that cost, so the full-year outlook falls $400 to $799,600. The updated cash schedule reaches $18,600 on 20 November, $600 above the buffer used in this example. We recommend continuing the plan on the stated timing assumptions; this review identifies no new funding decision. The Property Manager forwarded the bill promptly. Accounting is checking the missing accrual and will check the recurring bill at the next close; the authorized payer still needs to make the payment. Asset Management will follow these items. We have not established a management failure or operating savings.

In this example, the authorized payer supplies payment evidence and accounting verifies the cash/book match after 20 November. Accounting supplies the next close's bill or accrual support; Asset Management checks that the correction reached the report and forecast and follows any unresolved prevention task. These are assigned example roles, not authority to pay or a universal allocation of duties. If the earlier report reached ownership, use the existing correction route and identify its changed conclusion; do not silently replace it. No covenant conclusion follows without its actual terms and test.

**Checking the connection:** independently reconstruct the $400 earnings change and $400 payment change from the same invoice identity. Confirm that earlier forecast editions included the estimate before using those differences. A forecast that omitted the payment entirely needs the whole $6,400 once; one already carrying $6,400 needs no new amount. Check the cash low across the complete dated schedule, not just its closing balance. A corrected source and forecast do not prove that the bill was paid, a manager failed or the next close improved.

<a id="results-prepare-useful-requests-from-the-work-already-done"></a>

### Prepare useful requests from the work already done

Prepare requests only after searching available evidence and resolving the parts EnVero can answer. Combine related questions about the same matter; do not ask every department for the whole packet again. Request the smallest adequate existing schedule, explanation or outcome evidence, not a custom report by default.

A prepared request needs the affected property/period and existing case, the supported observation, relevant linked evidence, exact unresolved distinction, intended decision/consequence, actual receiving role, requested return and justified timing. It must allow the recipient to correct the premise. A request for accounting support is not an instruction to post a particular entry.

**Illustrative material-shortfall request — draft only:**

> For [property and month], the attached comparison shows how much of the income shortfall is explained by lease-start dates and concessions. We've also shown the remaining difference, our current explanation and the records we checked.
>
> Does that explanation match what you're seeing? Please correct anything we've missed and tell us whether the remaining-year forecast needs to change. If an operating problem needs attention, please recommend the action and who will handle it.
>
> Please give us an initial response within two business days. If some information is still missing, let us know who will obtain it and when. We'll agree on timing for the remaining supporting information separately.

Use this example for the scoped material-shortfall situation covered by the existing two-business-day initial substantive response rule, using the applicable calendar. The immediate decision is whether the forecast or near-term plan needs changing. Insert actual findings, checked records and dates before a real release; do not send placeholders, claim checks that were not done or give a falsely precise loss. The first response needs a supported explanation, proposed action on known issues and people and timing for missing evidence; it need not contain all final supporting documents.

**Illustrative accounting request — draft only:**

> We couldn't find [expense] for [service period] in the accounts we reviewed. We checked [the relevant entries, accruals and prepaid schedules].
>
> Is it recorded elsewhere, or has it not been recorded yet? Please confirm the correct period and accounting treatment, and point us to the supporting record. If a correction is needed, please send the updated record when it is available.
>
> We'll update our analysis and forecast. Any estimate we've used is separate from the books.

If EnVero's mapping is wrong, correct it internally and refresh affected outputs; do not ask accounting to change correct records. This accounting example does not inherit the Property Manager's two-business-day rule automatically.

For a material cash/covenant gap, the request goes to the party who actually knows it: operating timing to the Property Manager, cash/payment facts to accounting or treasury, and clause/waiver interpretation to the qualified debt/agreement owner. State the funding/test decision date and the smallest missing fact. Keep prospective funding, release approval and money received distinct.

External sending follows the source procedures' human release rule and material Asset Manager review. Silence, receipt of a draft or another agent's agreement is not an owner decision.

<a id="results-release-the-month-and-continue-the-surviving-work"></a>
<a id="results-send-the-monthly-report-and-follow-up-on-unfinished-work"></a>

### Send the monthly report and follow up on unfinished work

Use the [release and closure method](references/operating-methods/asset-management/procedures/GW-OP-06-APPROVED-PROCEDURE.md) for analytical release and the [financial correction method](references/operating-methods/asset-management/procedures/AMG-21-03-REVIEW.md) for source changes. Their written pages retain their proposed standing; only the former has the earlier scoped walkthrough agreement.

Before the monthly result is released, the responsible Asset Manager establishes:

1. Applicable sources and major analysis areas have real dispositions. Important supplied detail has not been silently skipped. An unavailable source has a precise affected-use limitation.
2. Headline figures reconcile to the supporting period/population and disjoint drivers; consequential findings survive appropriate source, arithmetic and contrary-evidence checks.
3. The annual forecast, dated cash and applicable forward debt assessment are prepared or precisely qualified. Their important changes reach the owner explanation and affected plan/case.
4. Each material criticism, praise, opportunity or no-change conclusion has support proportional to its claim. No forecast adjustment silently removes accountability.
5. Owner decisions are actionable and within actual authority. Reserved decisions, mandatory notice duties and significant uncertainty are not hidden by a release label.
6. All material open/monitored matters have a current actor and useful return condition, or an explicit unresolved assignment with someone responsible for arranging it.
7. The correct version, permitted recipients, attachments and actual release/sending authority are established.

Bind the actual close and reporting dates, trigger, calendar and contractual status. Retained source history includes K34's close target of ten business days, twelve at most; preserve its recorded applicability rather than discard it or turn it into a universal report-release deadline. The scoped two-day initial-response rule does not settle that close timetable. No automatic “late close means poor management” conclusion follows. A missing nonessential item need not delay a useful result; material uncertainty may require a limited release, qualified interim update or holding the affected claim. Actual required reporting/notice terms still govern.

Distinguish **analysis prepared**, **review checked**, **approved for release**, **sent**, and **delivery known or uncertain**. A draft is not a released report. A required acknowledgment or decision remains separately open. These can be states in existing work, not a new approval system.

At release, specify exactly what has finished. An investigation can close while a corrective action, collection, posting, physical repair, warranty check or prevention task remains open. Keep the same continuing case across months, linked to each affected review. Preserve original commitments when a person changes. Escalation or a disappearing alert does not discharge EnVero's included follow-through.

The next review begins by receiving changed evidence and the prior open/monitored matters. Check the stated event or date rather than restarting every investigation or ignoring unchanged items. Reopen the affected conclusion when a material receipt fails, a source changes, a symptom recurs, a condition/assumption is disproved or an earlier decision relied on a wrong result.

Where an environmental, energy, sustainability or disclosure reporting duty actually applies, receive its current source/edition, period and population, actual deadline, submission and required-acceptance evidence, unresolved deficiency and separate performance result from the existing obligation case. Show changed, overdue, threatened or materially open matters with the current actor and next check. Carry supported costs, commitments, receipts and changed assumptions once into the relevant forecast, dated cash or plan; qualify only the figures and conclusions affected by missing or conflicting evidence. A filing receipt is not performance compliance or realized savings. If the event is adequately fulfilled and no contrary signal exists, retain the next actual trigger without requesting a duplicate reporting package. Unrelated reporting-method development does not hold the standard monthly result; an actual urgent duty or consequential uncertainty receives the existing interim-alert or limited-release treatment. The [environmental reporting method](references/operating-methods/asset-management/procedures/environmental-reporting-and-follow-through.md) owns the detailed cycle and examples.

Flag a potentially wrong released conclusion internally promptly. Under the shared release method's FI-07 application, complete the supporting investigation promptly before an ordinary owner correction by default, so the owner receives the supported picture. Send a qualified interim alert only where the item's significance justifies notice before completion; state known facts, uncertainty and the next return. The Asset Manager selects the actual timing and authorized sender. A correction identifies the prior released edition, exact changed fact, affected calculations/forecast/decisions and recipients. Repair and recheck those dependents; do not rewrite unrelated work. A confirmed error prompts proportionate prevention through the existing source/method owner. Verify the receiving change and relevant later evidence before claiming prevention. Preserve an uncertain external effect and establish what occurred before retrying any consequential action.

<a id="results-handoffs-that-finish-the-connection"></a>

#### Handoffs that finish the connection

These are responsibilities, not a requirement for a different employee or a separate email at every step. Identify the responsible roles and actual assignees under the engagement. Use the existing record when one person fills both roles; request a handoff or acknowledgment only when another person needs to act, decide or take responsibility.

| Sender → receiver | What is supplied and any response needed | What stays open if it is incomplete |
|---|---|---|
| Analyst for the financial area → Asset Manager coordinating the monthly review | The finding, amount and period, evidence, established cause versus hypothesis, forecast or cash effect, and what would change the conclusion. | Specific missing evidence and who will obtain it; a financial area cannot become an unexplained summary label. |
| Asset Manager coordinating the review → person maintaining the forecast or budget | Supported proposed change, affected periods and assumptions. Receive the updated version or a reason for leaving it unchanged. | The change and dependent outlook until incorporated or rejected with a supported reason; sending a link or email is not incorporation. |
| Person preparing cash or forecast analysis → debt or agreement reviewer | Relevant projections, clauses and questions. Receive the applicable test definition, projected test window, consequence and next decision date. | Agreement uncertainty and the affected compliance claim; management scenarios can remain useful separately. |
| Asset Manager coordinating the review → Property Manager or regional management | The observation, synthesis, evidence and specific question or action. Receive a supported explanation or feasible corrective plan with the responsible person, dates and expected evidence. | Missing response, unaccepted plan or failed action; EnVero retains included oversight. |
| Asset Manager coordinating the review → accounting | The apparent accounting gap and records checked. Receive the correct period and treatment, supporting reference and corrected source if needed. | Unresolved accounting treatment, missing source or pending posting; EnVero's analytical estimate does not change the books. |
| Asset Manager, through the authorized sender → authorized ownership recipient | The reviewed report and any decision reserved for ownership, with recommendation, alternatives and consequences. A decision response is needed when a choice is reserved; a routine informational report does not create an extra approval task. | Any actual decision or required acknowledgment remains open; silence is not approval. |
| Authorized sender → person continuing the matter | Exact released edition, current duty and next checkpoint. Establish acknowledgment where needed for a material transfer of responsibility. | Failed or unconfirmed handoff and any interim protection; an unresolved assignment cannot appear as a completed transfer. |
| Person coordinating reporting obligations → Asset Manager coordinating the review | Applicable duty and source edition, period and population, actual deadline, filing and required-acceptance evidence, separate performance result, supported financial effect, responsible person and next check. | Missing or deficient response, unresolved applicability, affected claim and correction route. Preserve accepted portions; silence or filing acceptance cannot close an unsupported performance conclusion. |





If figures affected by a monthly correction were used in a separately authorized valuation or acquisition-underwriting assignment, send the permitted historical bridge and source limitations to that model's owner. Verify whether the model used the erroneous figure or already allowed for the cost; correct the affected input once. The receiver separately evaluates the forward assumption rather than mechanically annualizing the corrected month. Retain the affected model and decision versions and obtain an updated result or a justified unchanged conclusion. The [historical-to-underwriting method and example](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/acquisitions-am-and-workspace/subjects/12-monthly-financial/PROPOSAL.md#6-connect-historical-evidence-to-acquisition-underwriting) owns the detail. Shared property identity grants neither source-use permission nor a new acquisition assignment.

<a id="results-information-and-acceptance-requirements"></a>

### Information and acceptance requirements

These are requirements for the monthly work and later builder handoff, not prescribed database tables or additional forms. Reuse existing source, forecast, report and case records. Store the fact once and retain the relationships needed to reproduce a result or continue work.

| Information | Required meaning and behavior |
|---|---|
| Review and contribution identity | Property, legal entity, permitted reporting population, fiscal year, financial cutoff, evidence/as-of date, accounting basis, currency and review edition; each property contribution remains identifiable within a portfolio view. |
| Comparison basis | Measure/formula version and standing, account mapping, actual periods, eligible/ineligible members and reasons, unit/population basis, original budget/amendment/forecast editions and restatements. An unavailable member is not zero. |
| Forecast and debt basis | Known actuals versus future assumptions, original/prior/current editions, source date, amount/timing changes, scenario dependencies, exact covenant definition/window/operator and the next decision date. A current result and future projection cannot share a misleading compliance label. |
| Manager finding and response | Duty/commitment, evidence and relevant chronology, controllable versus external conditions, explanation/contrary facts, supported conclusion, consequence, remedy/support and verification. Preserve draft, sent, delivery failed/uncertain, partial response and overdue as distinct states. |
| Decision and authority | Actual choice, recommendation/options, who can decide, what approval or support is needed and what follows if it waits. A proposed choice is not authorization, and an unknown assignment is not silently the Property Manager's job. |
| Continuing work | Existing case identity, original commitment, accountable owner/current performer, required return, date and basis, partial completion, outstanding uncertainty and reopening condition. Report release cannot discharge the surviving duty. |
| Release and correction | Exact output and permitted audience, material review/release/sending authority, actual delivery state, source/method editions, affected earlier outputs and correction history. Establish an uncertain external effect before retrying. |

The reviewer or implementation evaluator should use source records, independently reconstructed arithmetic, qualified agreement interpretation and explicit counterexamples. A second model agreeing with the same assumptions is not an independent checking reference. The following expected behaviors make consequential rules testable; they do not assert that software or operating tests have run.

| Case | Required result and checking reference |
|---|---|
| Compatible property ratio aggregation | For the hypothetical income/expense example, use 150/180 = 83.33%; retain B's loss and both contributions. Reject the unweighted average and unsupported funding inference. |
| Missing property or changed portfolio | Show the supported subtotal, selected/included population and exact gap. A same-property measure uses the frozen matched pool; scope changes and restatements are separately explained, not labeled operating growth. |
| Incompatible books or ownership perspectives | Retain supported property amounts and qualified reported totals; restrict like-for-like ranking or use a compatible subgroup. Accounting supplies required eliminations; no silent ownership weighting or fabricated normalization. |
| Year-end actual-plus-remaining forecast | The invented example yields 1,170, a −30 change from prior forecast and −70 from original budget. Reject annualized actuals plus remaining months, a second subtraction of the adverse scenario or a retrospectively replaced prior forecast. |
| Receipt moves after payment but stays within the year | Annual economics may be unchanged while the cash low/action date changes. Use dated obligations and the actual buffer; a positive year-end total does not resolve the earlier shortage. |
| Missing material future component | Release only the explicitly supported forecast portion or supported estimate/range and its sensitivity. A partial sum cannot appear as an unqualified full-year total; unrelated analysis continues. |
| Future ratio rounds to its requirement | With the stipulated simple test, 1.195 is below a minimum of 1.20 before display rounding; dollar cushion is −0.5 at service 100. It is projected risk, not a present breach, notice or assumed waiver. |
| Event-dependent loan clause | Confirm actual event, period and clause applicability before computing its result. A reserve-release or extension condition does not become a universal monthly covenant. Missing definitions qualify that claim. |
| Lower expense but unchanged obligation | No automatic forecast/next-budget saving. Inspect actual policy, bill, contract or service-period evidence and preserve reported results. A supported structural change can justify an assumption revision without an invented required number of misses. |
| Forecast revision after missed execution | Keep a realistic outlook and original budget while retaining supported corrective action. Changed expectations cannot erase the demonstrated duty or manufacture a manager-failure amount. |
| Owner delay reverses manager criticism | Revise attribution and dependent prior statements using the dated approval evidence; retain separate supported manager failures and actual financial effect. Market conditions may explain the outcome while missed warning/follow-up remains a distinct duty. |
| Two-day initial response has outstanding exhibits | Assess supported explanations, proposed actions and identified people/timing for missing evidence. Do not mark final resolution or automatic noncompliance merely because all documents are not yet supplied. Delivery failure and an uncertain calendar require resolution, not a false ignored-request finding. |
| Repeated failures followed by one completed repair | Verify that repair at its supported scope. Persistent handling improvement needs relevant later evidence of delivery, communication and closure; no fixed case count or automatic replacement rule. |
| Supported satisfactory month | Give the evidenced no-change assessment, progress against actual owner objectives, reviewed work/results and existing material monitoring. Praise checks missing bills, deferred work and unperformed commitments. Request no artificial task; “no alerts” alone does not pass. |
| Report released with a surviving case | Preserve source-correction, action, payment, physical result, benefit and prevention states separately. A qualified successor can identify the current actor, required evidence and checkpoint without reconstructing a chat. |
| Sent budget suggestion not received | Keep receiving open until the identified next-budget version includes the change or a supported rejection/unchanged disposition is recorded. Sending a link or message does not complete incorporation. |
| Revised source after release | Flag internally; complete ordinary owner-correction investigation promptly before notification by default, or justify an interim qualified alert. Identify changed fact and affected figures, forecast, comparisons, decisions and recipients; preserve earlier edition and prevent duplicate effects. |

Readiness for this guide's stated monthly scope requires the comparable result, supported outlook, role-appropriate outputs and continuing duties to meet these checks or carry precise limitations. Content acceptance, actual source/authority bindings, specialist determinations, implementation qualification and demonstrated operating results remain separate. Do not mark the whole monthly package complete because its documents build or every source has a catalogue row.

<a id="results-sources-standing-and-remaining-dependencies"></a>

### Sources, standing and remaining dependencies

This guide develops existing workflow identities rather than creating another reporting framework. Its source baseline is company commit `9733dfb9e8fc1cea71a849dd7e72dc43a8594b05`. The 1 December synthesis adds proposed whole-month assembly; original answers remain unchanged in their owning sources. Current owner decisions govern at their exact scope if the source collection changes.

| Source | Contribution and standing |
|---|---|
| [Existing granular inventory](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/asset-management/evidence/granular-inventory.selected.json), workflow records `/inventory/workflows/141` and `/142`; [current responsibility process](references/operating-methods/asset-management/responsibility-levels/MEDIUM-LEVEL-REVIEW.md) | Comparable property/portfolio performance and agreed owner/manager output are existing proposed workflow identities under process 21.4. This guide develops their known boundaries and branches; it does not complete separate year-end/assurance workflow AMG-21-08. |
| [Monthly original continuation](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/2026-11-16-topic-completion/monthly-financial-review/INTERVIEW-CONTINUATION.json) | Preserves 36 answer records and pending MFR-LOCAL-037. Particularly relevant: 008 initial response; 009 investigation/action/monitoring distinction; 010 material open matters; 012/013/030 planning assumptions; 022 evidence and fragile income; 031–036 cash causes and proportionate follow-through. Source preservation, written receiving and actual operation are distinct. |
| [Monthly method proposal of 16 November](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/2026-11-16-topic-completion/monthly-financial-review/Monthly-Review-Completion-2026-11-16.md), [17 November monthly proposal](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/acquisitions-am-and-workspace/subjects/12-monthly-financial/PROPOSAL.md) and [its recipient views](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/acquisitions-am-and-workspace/subjects/12-monthly-financial/VIEWS.md) | Proposed whole-property interpretation, outlook, satisfactory/limited month, audience differences and continuing work. Useful substance is received here while screening/family methods remain in the analysis guide. Presence in the repository does not adopt every predecessor proposal. |
| [Financial and Leasing original answers](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/original-answers/financial-leasing.json), FIN-032–034 and FIN-039 | Source-approved forecast accountability, supported judgment and individual property accountability, preserving stated qualifications. FIN-032 requires realistic changed assumptions and the original budget without excusing execution problems. FIN-039 preserves each asset while allowing a supported temporary shortfall under its plan. No case-specific failure or financial benefit is established by these answers. |
| [Property Operations original answers](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/original-answers/operations-pm.json), OPS-011–016 and OPS-039/040; [manager/vendor proposal](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/acquisitions-am-and-workspace/subjects/13-pm-vendor/PROPOSAL.md) | Original scoped contact, support, escalation and proportionate service-quality direction; later detailed applications remain proposed. The affirmative finding standard here is proposed synthesis, not a new sanction, universal score or employer authority. |
| [Performance-improvement starting form](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/asset-management/service-cards/case-and-change.selected.json), `/supporting_template/exact_markdown` | Prepared under RANK-MGMT-R01; permission to prepare the reusable template is not approval of a property plan, contract amendment or universal cure period. Reuse inside the existing case. |
| [Plans and budgets proposal](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/acquisitions-am-and-workspace/subjects/15-plans-budgets/PROPOSAL.md); [Owner and Investment originals](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/original-answers/owner-investment.json) | Distinguish original plan, realistic forecast and strategic reset. OWN-050 retains its source identity; the later presented approach was agreed at its recorded scope, while actual plan authority and detailed extensions remain separate. |
| [Calculation specification](references/operating-methods/asset-management/measures-and-calculations/EnVero_Calculation_Spec.md), F-D01–03 and relevant comparison methods; [threshold register](references/operating-methods/asset-management/service-cards/09_threshold-register.md) | Exact formula and threshold homes. Preserve accepted coverage-view rulings separately from draft technical contracts, source bindings and implementation. The simple headroom algebra does not generalize to every covenant. MFR-LOCAL-008's exact response scope does not adopt older On-file numerical settings. |
| [Analysis guide](#monthly-analysis), [release/closure](references/operating-methods/asset-management/procedures/GW-OP-06-APPROVED-PROCEDURE.md), [commitment follow-through](references/operating-methods/asset-management/procedures/GW-OP-04-APPROVED-PROCEDURE.md), [physical/financial verification](references/operating-methods/asset-management/procedures/GW-OP-05-APPROVED-PROCEDURE.md) and [financial correction](references/operating-methods/asset-management/procedures/AMG-21-03-REVIEW.md) | Keep one owner for family methods, release, commitments, evidence of results and correction. Written pages remain proposed. Earlier scoped walkthrough agreements apply where recorded; financial correction has no such agreement inferred here. |

Actual fiscal year, book/measure mappings, property/entity population, recipients, close/report calendar, people and backup, business-day convention, mandate, cash buffer, complete debt documents and supported forward assumptions must be bound before the dependent operating use. Missing binding limits that use; it is not a reason to leave the reusable professional method undefined.

FIN-041's proportionate method, the narrowed MFR-LOCAL-037 pattern judgment and the F-E06 starting approach were agreed on 1 December 2026 at their separate recorded scopes. The [current monthly decision record](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-capture/proposals-awaiting-review/2026-11-16-topic-completion/monthly-financial-review/Monthly-Review-Completion-2026-11-16.md#d-current-owner-review--1-december-2026) preserves the later monthly direction. Remaining detailed conventions and the scoped OWN-050 decision retain their existing owners; case-specific application follows actual authority. An unresolved lease-choice input or incentive judgment qualifies the relevant forecast assumption, rather than silently becoming an artificial-intelligence answer. Consequential accounting treatment and ambiguous agreement rights go to the competent owner with the exact question, proposed interpretation, affected result and required return.

Owner-report conditions OR02-04/05 require the objective-progress and reviewed-work/results view above, drawn from existing cases, with detailed service analysis still reachable. The source retains alternatives for presentation; the old report or engine is not an operating dependency. K34's recorded close target is an applicability binding, not a newly adopted universal deadline. The manager/portfolio/privacy conditions above preserve the card contribution's source meaning without importing its outside source containers.

The next substantive step is Matthew's review of the proposed connected method and the integration lead's receipt through the existing owners, followed by the separately authorized bounded rehearsal and appropriate qualification. No live service, external sending, accounting posting, financial action or software implementation follows from saving this guide.
<!-- method:results:end -->

---

<a id="product-map"></a>

## Product Map, MVP and Build Plan — full reviewed text

[Back to reading choices](#choose-what-to-read)

The opening and ten sections below preserve the full reviewed 10 December 2026 text, including its source links, figures, priorities, qualifications and deferrals. The section links and headings outside the preserved text are navigation additions. This wider plan includes internal supplier and budget material.

| Section | Read it here |
|---|---|
| 1 | [1. What EnVero does and how the parts connect](#product-section-1) |
| 2 | [2. The Company Brain: what it provides](#product-section-2) |
| 3 | [3. The AI workforce and shared platform](#product-section-3) |
| 4 | [4. What users experience](#product-section-4) |
| 5 | [5. Monthly Review first: the repository’s minimum viable product](#product-section-5) |
| 6 | [6. What Brad proposes—and what his assessment establishes](#product-section-6) |
| 7 | [7. Implementation, proof and the work ahead](#product-section-7) |
| 8 | [8. Supported cost and timing](#product-section-8) |
| 9 | [9. The complete professional scope retained beyond the first release](#product-section-9) |
| 10 | [10. What remains uncertain—and the decisions that matter](#product-section-10) |

<a id="shared-foundation-map"></a>

### How Monthly Review fits the wider design

The full product plan describes a reusable foundation and a first concrete responsibility. Later work can reuse and extend that foundation, but still needs its own selected scope, professional methods and proof.

```mermaid
flowchart TD
    A["Discovery<br/>Knowledge-to-Software<br/>Workflow Studio"] -->|knowledge and build requirements| B["Shared foundation<br/>Company Brain, AI coordination,<br/>workspace and controls"]
    C["Professional responsibilities<br/>and methods"] -->|requirements for selected work| B
    B -->|first-release capabilities| D["Monthly Review first"]
    D -->|operating evidence and lessons| B
    B -.->|conditional reuse and extension| E["Later selected responsibilities"]
```

This is a relationship map, not a build schedule: Monthly Review does not wait for every Discovery, Knowledge-to-Software, Studio or platform capability to be completed. Later work depends on its actual scope, readiness and authority. The diagram explains the [parts and connections](#product-section-1), [shared platform](#product-section-3), [Monthly Review scope](#product-section-5), [implementation and proof](#product-section-7) and [conditional wider responsibilities](#product-section-9) in the unchanged text below.

[Back to the monthly picture](#monthly-whole-picture) · [Product-plan contents](#product-map)


<a id="company-visual-route"></a>

### Explore the whole company through its diagrams

These company-repository diagrams sit beside the relevant sections of the full reviewed Product Map below. Read the [whole-company map](#company-whole-company) first, then follow the questions that matter to you. The original titles are retained, and the added explanations are separate from the approved text.

Together, the maps explain the intended flow: understand the responsibility, capture the knowledge, prepare supported methods and capabilities, connect them to a firm, carry the work through to results, and use reviewed lessons to improve. Existing qualified work can continue without repeating every development stage. These are design explanations; they do not add scope to the first release or establish demonstrated operation.

| Your question | Diagram and explanation | Product Map section |
|---|---|---|
| How does the whole company fit together? | [How the whole company fits together](#company-whole-company) | 1 |
| How can discovery find where a firm should start? | [From industry or firm discovery to useful continuing work](#company-discovery) | 1 |
| What does the Company Brain connect? | [Principal relationships in the Company Brain](#company-company-brain) | 2 |
| How can experience improve later recommendations? | [Decisions and results produce candidates for learning](#company-learning) | 2 |
| How does the managed AI workforce provide continuing service? | [Continuing service through a managed AI workforce](#company-ai-workforce) | 3 |
| How do AI, tools and people work on the same responsibility? | [How one case coordinates many kinds of work](#company-coordinated-work) | 3 |
| What happens when someone brings work into the workspace? | [The workspace from request to follow through](#company-workspace) | 4 |
| How can the firm adapt a method through Studio? | [Adapting a method through the workspace](#company-studio) | 4 |
| How does captured expertise become dependable work? | [From professional knowledge to verified results](#company-knowledge-to-results) | 7 |
| How does the design become useful work in an actual firm? | [Self Implementing Deployment the complete journey](#company-deployment) | 7 |
| How does the longer-term vision move toward autonomy? | [Capability grows through separate, reviewable transitions](#company-autonomy) | 9 |


### Opening

<!-- approved-opening:start -->
EnVero is an asset-management firm developing a service business around its own AI workforce. Clients hire it to carry named responsibilities, make well-supported recommendations, coordinate the necessary work and follow matters through to a checked result. EnVero’s people and intended AI workforce deliver the service; clients receive the benefit of the supporting software as part of it.

The first software delivery is **Monthly Review, supported by the parts of the operating system needed to make that work useful and dependable**. Brad’s proposal follows that direction: establish a working two-property sample, then extend it into recurring monthly work across the ten-property portfolio. It does not price the complete EnVero vision.

<!-- approved-opening:end -->

<a id="product-section-1"></a>

### 1. What EnVero does and how the parts connect

[Product-plan contents](#product-map) · [Main reading choices](#choose-what-to-read)

<!-- approved-section-1:start -->
**1. What EnVero does and how the parts connect**

EnVero helps owners make informed investment decisions, improve property performance and get more value from their investments. Its work spans the ownership lifecycle—from evaluating opportunities and improving assets to refinancing, selling and handling the obligations that remain afterward.

EnVero takes responsibility for the agreed work: bringing the relevant information together, investigating issues and opportunities, preparing recommendations, coordinating action and checking the result. Its people and intended AI workforce handle the research, analysis and follow-through, giving owners and their teams more time to focus on judgment, decisions and relationships.

An owner should be able to see how the investment is performing, which decisions need attention, what EnVero is handling and whether agreed actions produced the expected result. The engagement defines which responsibilities EnVero carries, which decisions the owner retains and where property managers or other specialists participate. For EnVero, the intended benefit is the ability to deliver more useful work with consistent quality and less repeated effort.

**Client responsibility → professional method → evidence and analysis → decision and authority → action → checked result and continuing duties.**

The company has eight connected subject areas:

| Area | Purpose |
|---|---|
| **Business and Service Model** | Defines purchased responsibilities, intended results, commitments, boundaries and accountability. |
| **Asset Management and Commercial Real Estate** | Supplies investment and property responsibilities, professional methods and subject knowledge. |
| **General Firm Operations** | Covers running a firm: strategy, customers, delivery, people, finance, resources, information and continuity. |
| **Firm Enablement** | Learns a firm’s work, establishes useful capabilities and carries the continuing service. |
| **Discovery, Knowledge-to-Software and Workflow Studio** | Finds needs, captures expertise, develops methods and prepares usable implementation requirements. |
| **Capability Build and Qualification** | Reuses, configures or builds capabilities and establishes whether they work adequately for their intended purpose. |
| **Deployment and Managed Operations** | Establishes connections, configuration and authority, then supports activation, recovery, change and exit. |
| **Human–AI Operating Platform and Workspace** | Connects people, AI, information, decisions, communications, actions and ongoing work. |

These are responsibility and reading groupings, not eight compulsory software modules. [Whole-company map](https://github.com/EnVeroAI/envero-company/blob/ff2ebe831df0a6c2fdbdde3b9c263e1da35d702a/handbook/HANDBOOK-MAP.md).

The service relationships also remain distinct:

| Service | Responsibility | Current position |
|---|---|---|
| **Full Asset Management** | EnVero leads the asset-management responsibilities delegated to it. | Offered now. |
| **Select Asset Management** | EnVero carries a defined body of work while the client retains asset-management leadership. | Not currently available; package details remain unsettled. |
| **Firm Enablement** | EnVero brings continuing capability into a firm’s core work, allowing authorized employees to delegate across agreed functions. | Being developed; requires its own launch decision. |
| **Client bookkeeping and ownership accounting** | Separately agreed accounting work delivered by EnVero’s people. | Available today as a separate assignment. |

Commercial rollout follows Full Asset Management, Select Asset Management and then Firm Enablement; authorized development can overlap. General firm operations are a later client-service stage, developed and proved internally first.

General Firm Operations supplies methods for running EnVero itself and, later, supporting applicable client work through Firm Enablement or another agreed service. It is a body of professional methods, rather than an additional offer merely because it has its own place in the company map.

EnVero’s first proving ground is its own asset-management work: ten properties, 2,025 units and commercial space. Multifamily remains the main focus. Property managers retain their contracted daily operations; EnVero carries the owner’s asset-management responsibilities within the mandate. [Business Direction](https://github.com/EnVeroAI/envero-company/blob/ff2ebe831df0a6c2fdbdde3b9c263e1da35d702a/company/direction/01-business-direction.md), [Service Model and Offerings](https://github.com/EnVeroAI/envero-company/blob/ff2ebe831df0a6c2fdbdde3b9c263e1da35d702a/company/services/envero-service-model-and-offerings.md).

<!-- approved-section-1:end -->

<!-- company-figure:8:start -->
<a id="company-whole-company"></a>

### How the whole company fits together

Start with the responsibility a client asks EnVero to carry. The service relationship selects the professional work; the method libraries explain it; Studio adapts it; build and qualification establish what can be used; deployment connects it to an actual firm. Continuing delivery then produces results, remaining duties and reasons to improve. In this diagram, AM means Asset Management and CRE means Commercial Real Estate.

```mermaid
flowchart TB
    P["Purpose, policy and professional definitions"]
    R["Three service relationships<br/>Agreed responsibility and boundaries"]
    A["AM and CRE methods"]
    B["General firm operations methods"]
    S["Studio and Knowledge-to-Software<br/>Explain, reuse, adapt or develop"]
    Q["Build and qualification<br/>Prove the selected arrangement"]
    D["Firm deployment<br/>Bind people, sources, rights and coverage"]
    W["Continuing delivery<br/>Perform, verify and follow through"]
    V["Supported results and unresolved duties"]
    X["Shared operating workspace<br/>Cases, communications, decisions and evidence"]
    P -->|"governs scope and meaning"| R
    R -->|"selects purchased professional work"| A
    R -->|"selects purchased business work (later stage)"| B
    A -->|"method and actual variation"| S
    B -->|"method and actual variation"| S
    S -->|"new or changed capability needing qualification"| Q
    S -->|"qualified existing method and supported settings"| D
    Q -->|"exact qualified release and limits"| D
    D -->|"actual activated service and accountable owners"| W
    W -->|"action, reporting and outcome evidence"| V
    V -->|"next authorized scheduled, event or requested work"| W
    V -->|"material gap or improvement"| S
    X ---|"one permissioned work history across stages"| W
    P ---|"controls every stage"| X
```

Monthly Review is one responsibility moving through this wider arrangement. The three service relationships and later general firm operations do not make every method part of every engagement. The map describes the intended business design, not a list of capabilities already operating.

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/1-business-and-service-model/01-company-purpose-and-connected-picture.md#whole-business) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/08-how-the-whole-company-fits-together.mmd) · [Visual reading route](#company-visual-route) · [Approved section 1](#product-section-1)
<!-- company-figure:8:end -->

<!-- company-figure:13:start -->
<a id="company-discovery"></a>

### From industry or firm discovery to useful continuing work

A firm can begin with a broad concern, an industry or a role rather than a finished specification. AI develops and challenges an initial picture, works from high-level responsibilities through connected processes to detailed methods, and uses focused human input to fill the gaps. The result may be a useful answer, clearer ownership, training, an existing tool, a supported setting or justified new capability.

```mermaid
flowchart TD
  P[Industry interest or partly known prospect] --> R[AI constructs and challenges provisional landscape]
  R --> V[Consider value from this firm's perspective and test alternatives]
  V --> N{What useful next step is supported?}
  N -->|Targeted research or correction| R
  N -->|Conclude, reject or park assessment| S[Retain findings, limits and return condition]
  N -->|Further work within actual authority| F
  A[New firm, existing client or internal need] --> B[Reuse permitted sources and current scope]
  B --> C{Work already understood and qualified?}
  C -->|Yes| D[Carry ordinary authorized work]
  C -->|Supported variation| E[Explain and qualify firm configuration]
  C -->|Unclear need or method gap| F[AI-led discovery with targeted human context]
  F --> G[High responsibility, connected process, detailed method]
  G --> H[Compare useful solution and performer choices]
  H --> I{Selected result}
  I -->|Preliminary assessment complete| S
  I -->|Answer, ownership, training or no change| J[Deliver and verify useful result]
  I -->|Existing capability or configuration| E
  I -->|Actual capability gap| K[Knowledge-to-Software and Build qualification]
  K --> L[Firm deployment and useful activation]
  E --> L
  D --> M[Continuing scheduled, event and requested work]
  J --> O{Continuing responsibility in actual scope?}
  O -->|Yes| M
  O -->|No| S
  L --> M
  M -->|New evidence or changed need| F
```

This route supports choosing where Monthly Review or another responsibility can help. It does not require every ordinary request to restart discovery. Preliminary research does not authorize outreach, create a client obligation or establish operating qualification.

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/5-discovery-and-workflow-studio/01-begin-with-the-firm-and-its-actual-needs.md#one-continuous-journey-from-an-unclear-need-to-useful-work) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/13-from-a-client-need-to-continuing-work.mmd) · [Visual reading route](#company-visual-route) · [Approved section 1](#product-section-1)
<!-- company-figure:13:end -->

<a id="vision-whole-firm"></a>

> Visual explanation from [EnVero Vision and Proposed Implementation](https://chatgpt.com/space/page_0b5ccfd3d7c881918b56dce37b361370), 30 November 2026. This shows the intended breadth of Firm Enablement, not the purchased or implemented scope of the first Monthly Review release.

<!-- vision-block:01809d46-d035-46b4-a218-8940134d075d:start -->
### Support for the whole firm
<!-- vision-block:01809d46-d035-46b4-a218-8940134d075d:end -->

<!-- vision-block:dabba9f3-9fa3-483e-baac-48516aed4bca:start -->
```mermaid
flowchart TB
    P["Firm Enablement"]
    P --> A["Professional<br/>work"]
    P --> B["Firm<br/>operations"]
    P --> C["Employees'<br/>everyday work"]
    A --> W["Useful work and<br/>checked results"]
    B --> W
    C --> W
    K["Firm knowledge<br/>and Studio"] -->|"Context and methods"| W
    F["Reusable operating<br/>foundation"] -->|"Reliable execution"| W
    W -. "Learning" .-> K
    classDef main fill:#164E47,color:#fff,stroke:#164E47;
    classDef work fill:#E9F2F5,color:#173E49,stroke:#6C929F;
    classDef result fill:#E7F3EA,color:#254B33,stroke:#6E967A;
    class P main;
    class A,B,C,F work;
    class W result;
```
<!-- vision-block:dabba9f3-9fa3-483e-baac-48516aed4bca:end -->

<!-- vision-block:8d10663f-7bd9-4a42-9e38-998aeb1e8c10:start -->
| Part of the firm | Intended scope |
|---|---|
| Core professional work | The analysis, investigation, planning, advice, decisions and delivery that clients or owners depend on. In AM, this includes stewardship of investment and property performance. |
| Connected firm operations | How the firm develops business, accepts engagements, organizes people, manages capacity and cash, coordinates partners and maintains service quality. |
| Employees’ everyday work | Asking questions, preparing for meetings, delegating tasks, creating useful documents, communicating, learning and carrying commitments through to completion. |
<!-- vision-block:8d10663f-7bd9-4a42-9e38-998aeb1e8c10:end -->

<!-- vision-block:af0916af-3208-49b4-ac43-ee7eeb573376:start -->
These parts share context. A client commitment affects staffing; staffing affects delivery; delivery affects client trust and the firm’s economics. The intended system should preserve those connections while respecting different roles, entities and responsibilities.
<!-- vision-block:af0916af-3208-49b4-ac43-ee7eeb573376:end -->

<!-- vision-block:d4d42562-9d47-4b80-b1bc-84ca42974ab6:start -->
People should be able to ask questions, delegate work and use capabilities directly. Authorized scheduled or event-triggered work should also continue between conversations. Professional judgment and consequential decisions remain within the agreed human authority.
<!-- vision-block:d4d42562-9d47-4b80-b1bc-84ca42974ab6:end -->

[Back to reading choices](#choose-what-to-read) · [Product-plan contents](#product-map)


<a id="product-section-2"></a>

### 2. The Company Brain: what it provides

[Product-plan contents](#product-map) · [Main reading choices](#choose-what-to-read)

<!-- approved-section-2:start -->
**2. The Company Brain: what it provides**

The **Company Brain is the connected understanding of the firm and its work** that the assistant, specialists and other software should be able to use. It connects what the firm is trying to achieve, what is known, what remains uncertain, what was decided, who owes the next step and what actually happened.

Its intended coverage includes the relevant detailed property, partnership, ownership, financial and operating information, not simply a list of subjects and documents. A property, its borrowing entity, its ownership partnership and an individual investor remain distinct subjects, connected through their actual relationships.

Its practical value is continuity. People should not have to explain the same property, agreement or unresolved issue every time they open a conversation, change tools or hand work to a colleague.

The Company Brain develops through initial setup and continuing work. Information comes from existing systems, documents, conversations and completed activities. Some can be extracted automatically; other information requires reconciliation or professional interpretation. Important records need an identifiable source, applicable date, review status and a responsible person or process for keeping them current.

The information needed for an assignment can be established progressively. A useful monthly review does not require every historical property and partnership record to be collected first. Its conclusions must reflect the information actually available.

| What the Company Brain holds or connects | What that provides |
|---|---|
| **Objectives, priorities and constraints** | Recommendations can be judged against what the owner or firm is actually trying to achieve. |
| **People, firms, properties, entities and engagements** | Records can be matched to the correct subject and related to one another. |
| **Detailed property and operating information** | Connect units and commercial space, leases, occupancy, condition, building systems, maintenance, capital work, inspections, contracts and relevant operating history. |
| **Property financial records, plans and forecasts** | Understand financial statements, ledgers, budgets, cash, reserves and performance using their applicable definitions and periods. |
| **Partnership and ownership detail** | Connect ownership entities and interests, governing agreements, contributions, capital accounts, fees, distributions, restrictions and continuing obligations. |
| **Debt and other material commitments** | Relate loan terms, maturities, lender requirements and other commitments to the decisions and work they affect. |
| **Roles, responsibilities and actual authority** | The system can identify who performs, checks, decides and follows through. |
| **Original evidence, supported facts, hypotheses and conflicting accounts** | An answer can explain its basis, uncertainty and unresolved disagreements. |
| **Professional methods, calculations and applicable versions** | Work can use the right method and explain why it applies. |
| **Cases, commitments, deadlines and dependencies** | Obligations remain visible through waiting, absence and interrupted work. |
| **Recommendations, alternatives, decisions and reasons** | A later reviewer can understand what was known and why a choice was made. |
| **Actions, outcomes, corrections and qualified lessons** | EnVero can establish what changed and improve subsequent work. |

For example, when repairs expense rises, the Company Brain should connect the monthly figures to the invoices, service dates, contract, earlier maintenance work, property manager’s explanation and owner’s priorities. It should distinguish a supported explanation from an untested hypothesis. If someone promises a credit, the commitment remains connected to the case until the relevant accounting or cash evidence appears.

A refinancing or sale question would draw on the same connected record: current performance, capital needs, debt terms, owner objectives, partnership rights and earlier decisions. The Brain supplies the relevant context; qualified financial tools and professional methods supply the analysis. Missing records, disputed interpretations and unqualified calculations remain visible.

That supports questions such as:

- Why did this change, and what evidence supports the explanation?
- What changed after the recommendation was approved?
- Who owes the next step, and what are they waiting for?
- Which important information is missing?
- Have we encountered a comparable problem?
- What would change the recommendation?
- Did the action produce the intended result?

The same foundation preserves institutional knowledge. A successor should be able to understand and continue permitted work without reconstructing everything through Matthew.

Several different capabilities contribute:

- **Retrieval** finds relevant information that the person and task may use.
- **Reasoning** compares evidence, examines explanations and assesses choices.
- **Memory** retains useful context beyond one conversation.
- **Learning** turns experience into a proposed improvement, checks where it applies and qualifies its reuse.
- **Model training** changes a model itself; it is a separate activity, not the default memory mechanism.
- **Action** changes something in the business or an outside system and requires its own authority.

Memory also has boundaries. Current-case context, property history, company methods, institutional lessons and personal preferences are different kinds of information. A private exploration must not become a shared fact. One employee’s preference must not silently become company policy. Client information cannot be pooled merely because a general lesson might be useful.

The information must remain dependable as circumstances change. A corrected invoice may require recalculating a result and reconsidering an approval. Earlier versions and actions still matter. Contradictory accounts remain visible until resolved, and permissions must be checked when work resumes or information is shared.

The same principle applies to broader changes. A revised loan agreement may affect cash planning, lender reporting, refinancing analysis and owner decisions. The Brain should connect the change to those responsibilities, identify affected work and distinguish an updated source from interpretations that still need review.

These are logical relationships, not a requirement to buy a graph database. Accounting and property-management systems can retain authority over their transactions while the Company Brain connects permitted evidence to EnVero’s work.

For Monthly Review, the useful beginning is a connected record of properties, periods, evidence, calculation versions, cases, responsibilities, decisions, actions and outcomes. The intended breadth does not establish that all property and partnership records have already been collected, reconciled or implemented. Richer cross-case learning, simulations and more sophisticated institutional reasoning remain later development. Brad’s first release does not establish the entire Company Brain described here. [Company Brain and firm world model](https://github.com/EnVeroAI/envero-company/blob/ff2ebe831df0a6c2fdbdde3b9c263e1da35d702a/platform/architecture/envero-complete-company-ai-system/04-orchestration-data-and-the-company-brain.md#11-the-company-brain-and-firm-world-model), [decisions, results and learning](https://github.com/EnVeroAI/envero-company/blob/ff2ebe831df0a6c2fdbdde3b9c263e1da35d702a/platform/architecture/envero-complete-company-ai-system/05-decisions-results-and-learning.md).

<!-- approved-section-2:end -->

<!-- company-figure:83:start -->
<a id="company-company-brain"></a>

### Principal relationships in the Company Brain

The Company Brain connects what the firm is trying to achieve with the people responsible, the evidence available, the methods used, and the decisions and results that follow. A case is a continuing item of work with its own obligations and history. These relationships let a later review recover the reasons and context behind earlier work, rather than start again from a pile of documents.

```mermaid
flowchart TD
  goals["Objectives<br/>and constraints"]
  entities["Clients, entities<br/>and properties"]
  people["People, roles<br/>and mandates"]
  evidence["Evidence and facts<br/>versions and uncertainty"]
  methods["Approved methods<br/>and definitions"]
  cases["Cases<br/>and obligations"]
  decisions["Decisions<br/>and stated rationale"]
  actions["Actual actions<br/>and observed results"]
  lessons["Qualified lessons<br/>with permitted scope"]
  entities -->|"have"| goals
  entities -->|"scope"| cases
  people -->|"own or contribute"| cases
  people -->|"decide within mandate"| decisions
  goals -->|"define success"| decisions
  evidence -->|"supports or contradicts"| cases
  methods -->|"guide work"| cases
  cases -->|"prepare options"| decisions
  decisions -->|"authorize within scope"| actions
  actions -->|"evidence for review"| lessons
  lessons -->|"approved applicable change"| methods
```

The boxes represent related kinds of records, not universal access to every record. The property references illustrate asset management; other responsibilities use their own subjects. For Monthly Review, prior findings, commitments, decisions and source versions remain connected to the next period.

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/platform/architecture/envero-complete-company-ai-system/04-orchestration-data-and-the-company-brain.md#illustration--principal-relationships-in-the-company-brain) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/83-principal-relationships-in-the-company-brain.mmd) · [Visual reading route](#company-visual-route) · [Approved section 2](#product-section-2)
<!-- company-figure:83:end -->

<!-- company-figure:85:start -->
<a id="company-learning"></a>

### Decisions and results produce candidates for learning

Keep the recommendation, the actual choice, what was done and what happened afterward separate and connected. Comparing the outcome with the starting position helps identify a possible lesson, including contrary evidence and uncertainty. That lesson can inform a proposed change to a reusable method.

```mermaid
flowchart TD
  context["Objective and evidence<br/>as known then"]
  recommendation["Options and AI<br/>recommendation"]
  decision["Actual human or client choice<br/>reason and mandate"]
  action["Actual action<br/>and deviations"]
  result["Observed outcome<br/>costs and uncertainty"]
  compare["Baseline or comparison<br/>contribution limits"]
  candidate["Lesson candidate<br/>applicability and contrary cases"]
  method["Approved qualified<br/>method change"]
  context --> recommendation
  recommendation --> decision
  decision --> action
  action --> result
  result --> compare
  compare --> candidate
  candidate -->|"permission and review"| method
```

A favorable result does not automatically prove that EnVero caused it. Wider reuse initially requires Matthew’s approval and the underlying permissions; private client information remains protected. This is the intended learning path for monthly findings and other work, not automatic learning from every outcome.

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/platform/architecture/envero-complete-company-ai-system/05-decisions-results-and-learning.md#illustration--decisions-and-results-produce-candidates-for-learning) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/85-decisions-and-results-produce-candidates-for-learning.mmd) · [Visual reading route](#company-visual-route) · [Approved section 2](#product-section-2)
<!-- company-figure:85:end -->

<a id="product-section-3"></a>

### 3. The AI workforce and shared platform

[Product-plan contents](#product-map) · [Main reading choices](#choose-what-to-read)

<!-- approved-section-3:start -->
**3. The AI workforce and shared platform**

An assignment may begin with a request, a scheduled review or a change that requires attention. The system identifies the relevant responsibility, assembles permitted information and assigns work to suitable AI capabilities, software tools or people. The assignment retains a clear owner as contributions are combined. If a necessary input, capability or decision is missing, the work remains visibly pending and follows the appropriate escalation or handover.

The intended AI workforce does substantive work across thirteen connected capabilities:

| Capability | Contribution |
|---|---|
| Information intake and work recognition | Interpret documents, spreadsheets, scans, messages and observations; recognize missing inputs and expected work that never started. |
| Company Brain | Connect evidence, knowledge, responsibilities, decisions and outcomes. |
| Investigation and professional reasoning | Examine explanations, counterarguments, uncertainty and focused specialist questions. |
| Financial and operational analysis | Perform checked calculations, comparisons, forecasts, sensitivities and scenarios. |
| Delegation and coordination | Assign suitable work to AI, software or people while retaining ownership and dependencies. |
| Authorized action | Use qualified tools and interfaces and retain evidence of their actual effects. |
| Anticipation and follow-through | Track deadlines, prerequisites, absent responses, emerging problems and continuing duties. |
| Personal assistance and communication | Protect attention, prepare meetings and maintain context across channels. |
| Useful outputs and tools | Produce reports, spreadsheets, explanations, comparisons and practical working tools. |
| Discovery and method development | Capture expertise, identify neglected work and prepare usable methods and implementation requirements. |
| Expertise and learning support | Find suitable specialists and help people learn through actual work. |
| Improvement and earned autonomy | Qualify lessons, improvements and wider task-specific authority. |
| Development of the AI workforce | Evaluate models, assist engineering, qualify releases, diagnose faults and maintain capabilities. |

AI may analyze, judge, execute and verify where qualified and authorized. An already permitted step does not require another approval simply because AI performs it. At present, agents propose system changes and Matthew—or the client firm’s designated approver—approves them. Wider reuse of a lesson requires the relevant rights and approval. An agent does not grade its own qualification test or widen its own authority.

Authority can expand for a particular task when its performance has been demonstrated; that does not automatically expand authority for unrelated work. Models and tools may change over time while the professional responsibility, expected output and acceptance standard remain recognizable.

The platform supporting that workforce has nine responsibilities: interaction; identity and authority; continuing coordination; evidence and methods; execution; connections and action interfaces; cooperation with existing systems and outside participants; assurance and recovery; and controlled engineering and technical handover.

Its reusable design separates five layers:

**Shared technical mechanisms → reusable operating patterns → professional methods → firm configuration → confidential case facts and actual work.**

This allows reuse without imposing one universal professional method or mixing confidential client information. The 54-family capability catalogue checks coverage across these layers; it is not an immediate build list or a count of separate applications. [AI Direction](https://github.com/EnVeroAI/envero-company/blob/ff2ebe831df0a6c2fdbdde3b9c263e1da35d702a/company/direction/05-ai-direction.md), [platform capability catalogue](https://github.com/EnVeroAI/envero-company/blob/ff2ebe831df0a6c2fdbdde3b9c263e1da35d702a/platform/architecture/envero-platform-capabilities.md).

Later scope remains visible: workable arrangements among several parties; sustained visual assistance; demonstration teaching; counterpart assistants; selected offline support; richer cross-case learning; capability-upgrade evaluation; capacity simulation; and useful equipment information. Their standing ranges from medium-term direction to exploratory or future work. None should be presented as automatically included in the first release.

<!-- approved-section-3:end -->

<!-- company-figure:12:start -->
<a id="company-ai-workforce"></a>

### Continuing service through a managed AI workforce

The workforce is intended to carry scheduled work, respond to events and requests, act within its authority, and check what the recipient actually received. Support and improvement continue after setup. A material change returns to method development; an ordinary next task uses the established arrangement.

```mermaid
flowchart TB
  A[Understand firm and agreed responsibility] --> B[Discover and explain the effective method]
  B --> C[Reuse, configure or qualify capability]
  C --> D[Deploy the actual firm arrangement]
  D --> E[Scheduled, event-driven and requested work]
  E --> F[Analyze, decide within authority and act]
  F --> G[Verify recipient result and remaining duties]
  G --> E
  G --> H[Support, learning and proportionate improvement]
  H -->|Supported correction| E
  H -->|Material need or capability change| B
  E --> I[Managed transition or exit when appropriate]
  I --> J[Usable handback and surviving obligations]
```

For Monthly Review, this explains why the product includes follow-through and later periods as well as producing a report. The wider service remains a design; actual purchased scope, capability qualification and firm authorization determine what may run.

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/4-firm-enablement/01-continuing-service-through-a-managed-ai-workforce.md#fe-complete-service) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/12-continuing-service-through-a-managed-ai-workforce.mmd) · [Visual reading route](#company-visual-route) · [Approved section 3](#product-section-3)
<!-- company-figure:12:end -->

<!-- company-figure:81:start -->
<a id="company-coordinated-work"></a>

### How one case coordinates many kinds of work

The continuing case coordinates evidence, calculations, focused specialists and people. Its saved history carries the work across individual AI calls, human handoffs and external waits. Results return to that history so the next step can use what actually happened.

```mermaid
flowchart TD
  intake["Permitted intake<br/>and events"]
  casework["Case coordination<br/>objective and next step"]
  state["Durable case<br/>and obligation history"]
  evidence["Scoped evidence<br/>and approved methods"]
  tools["Qualified tools<br/>and calculations"]
  experts["Focused specialists<br/>when useful"]
  humans["Authorized people<br/>decisions and expertise"]
  actions["Execution boundary<br/>current authority checks"]
  results["Actual effects<br/>and outcome evidence"]
  intake -->|"create or match"| casework
  casework -->|"save progress"| state
  state -->|"resume"| casework
  evidence -->|"permitted context"| casework
  casework -->|"request checked work"| tools
  tools -->|"results and limits"| casework
  casework -->|"bounded assignment"| experts
  experts -->|"findings and dissent"| casework
  casework -->|"decision needed"| humans
  humans -->|"actual scoped authority"| actions
  casework -->|"proposed action"| actions
  actions -->|"authorized attempt"| results
  results -->|"record and follow through"| state
```

The execution boundary checks current authority before an action. An AI recommendation is not itself permission. This map explains coordination, while the current Monthly Review method still requires Asset Manager review and authorized human sending.

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/platform/architecture/envero-complete-company-ai-system/04-orchestration-data-and-the-company-brain.md#illustration--how-one-case-coordinates-many-kinds-of-work) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/81-how-one-case-coordinates-many-kinds-of-work.mmd) · [Visual reading route](#company-visual-route) · [Approved section 3](#product-section-3)
<!-- company-figure:81:end -->

<a id="vision-operating-environment"></a>

> Visual explanation from [EnVero Vision and Proposed Implementation](https://chatgpt.com/space/page_0b5ccfd3d7c881918b56dce37b361370), 30 November 2026. This explains the wider operating environment and living context. It does not establish that every connection exists or is included in the first release.

<!-- vision-block:5a4333a9-01ed-4fdd-b79d-20dd87cb7554:start -->
### How the operating environment fits together
<!-- vision-block:5a4333a9-01ed-4fdd-b79d-20dd87cb7554:end -->

<!-- vision-block:a15b7831-810c-4b94-b784-ee99ee9a3a6b:start -->
| Part | Its role in the service |
|---|---|
| Shared workspace | The place to see responsibilities, communicate, inspect evidence, ask questions, direct work and make decisions. People receive appropriate views of the same underlying work. |
| Company Brain | Living context connecting the firm’s objectives, people, properties, agreements, professional knowledge, decisions, commitments and operating history. |
| AI workforce and workflows | The execution capability that uses this context to perform work and maintain progress, including matters lasting days or months and crossing organizational boundaries. |
| Connected business systems | The channels through which evidence and authorized actions move between EnVero and accounting, property-management, communications and document systems. Results return to the same working history. |
| Studio and continuing improvement | How EnVero captures expertise, develops methods, creates supporting tools, tests changes and improves the service over time. |
<!-- vision-block:a15b7831-810c-4b94-b784-ee99ee9a3a6b:end -->

<!-- vision-block:756e0de6-d063-48c7-b6e8-5693bc1c9ad9:start -->
```mermaid
%%{init: {"flowchart": {"wrappingWidth": 210, "nodeSpacing": 30, "rankSpacing": 42}}}%%
flowchart TB
    P["People<br/>Judgment, direction and relationships"]
    W["Shared EnVero workspace<br/>Communications, work and decisions"]
    A["AI workforce and workflows<br/>Investigate, prepare, act and follow through"]
    B["Living Company Brain<br/>Knowledge, context and history"]
    S["Connected systems and channels<br/>Email, calls, documents, accounting and PM"]
    R["Observed results<br/>What happened and what remains open"]
    T["Studio<br/>Capture expertise, test and improve methods"]
    P <-->|"Direct work and inspect progress"| W
    W <-->|"Requests, prepared work and updates"| A
    B <-->|"Relevant context and work history"| A
    A <-->|"Evidence, authorized actions and returns"| S
    S -->|"New and changed information"| B
    A -->|"Check actual effects"| R
    R -->|"Update understanding"| B
    B -->|"Lessons and method needs"| T
    T -->|"Qualified improvements"| A
    classDef work fill:#E9F2F5,color:#173E49,stroke:#6C929F;
    classDef human fill:#FFF5DE,color:#604C20,stroke:#B29A63;
    classDef context fill:#E7F3EA,color:#254B33,stroke:#6E967A;
    class P human;
    class W,A,S work;
    class B,R,T context;
```
<!-- vision-block:756e0de6-d063-48c7-b6e8-5693bc1c9ad9:end -->

<!-- vision-block:0a43378a-a244-4470-8a30-23057844ed38:start -->
The workspace is the intended human entry point; AI uses context and methods to carry work forward. New information and observed results update the Company Brain, while Studio turns useful lessons into tested improvements. These are intended capabilities and relationships, not a claim that every connection or workflow already operates.
<!-- vision-block:0a43378a-a244-4470-8a30-23057844ed38:end -->

<!-- vision-block:5e4643c3-4591-4267-b58c-0a50e762c8ef:start -->
### Living context that changes the work
<!-- vision-block:5e4643c3-4591-4267-b58c-0a50e762c8ef:end -->

<!-- vision-block:102c680c-46bf-48c2-a534-4eaaec3e80fd:start -->
A revised report, new agreement, meeting decision or completed action should update the relevant understanding and trigger reconsideration of affected work. That can mean revisiting a calculation, changing the next step, correcting a report or reopening a conclusion. Freshness, source dates and unresolved conflicts matter; receiving a newer file does not automatically make every claim in it correct.
<!-- vision-block:102c680c-46bf-48c2-a534-4eaaec3e80fd:end -->

<!-- vision-block:e648bccb-45ce-4ed8-84dc-e874c1d9a116:start -->
The Company Brain should preserve why a decision was made and what was known at the time. Confirmed facts, reported claims, assumptions, proposals and decisions remain distinguishable. Learning from a result can improve a method after appropriate checks; it should not silently turn one case’s observation into a rule for every firm. [Company Brain design](https://github.com/EnVeroAI/envero-company/blob/main/platform/architecture/envero-complete-company-ai-system/04-orchestration-data-and-the-company-brain.md#11-the-company-brain-and-firm-world-model)
<!-- vision-block:e648bccb-45ce-4ed8-84dc-e874c1d9a116:end -->

[Back to reading choices](#choose-what-to-read) · [Product-plan contents](#product-map)


<a id="product-section-4"></a>

### 4. What users experience

[Product-plan contents](#product-map) · [Main reading choices](#choose-what-to-read)

<!-- approved-section-4:start -->
**4. What users experience**

The **Super Assistant**, **My Work** and **team or portfolio views** are different ways into the same authoritative work.

The assistant helps someone ask questions, investigate, delegate, explore and resume. My Work shows responsibilities, decisions, commitments and next actions. Shared views show permitted coverage, progress, risks and results. Case workspaces connect the relevant evidence, calculations, discussion, decisions and unfinished duties.

The intended experience includes:

1. Finding work EnVero could take off someone’s plate.
2. Protecting attention while independent work continues.
3. Resuming the same work across channels.
4. Making small outside contributions easy.
5. Explaining differing definitions and meanings.
6. Exploring alternatives without changing the accepted plan.
7. Producing a useful small working tool.
8. Creating consistent deliverables.
9. Finding appropriate expertise.
10. Learning through actual work.
11. **Seeing what needs attention:** what changed, what is late or blocked, who acts next and what EnVero is handling.
12. **Making informed decisions:** receiving a clear recommendation, alternatives, supporting evidence and the consequences of waiting.
13. **Setting up recurring work:** arranging supported reviews, reminders and follow-ups without repeating the same request.
14. **Directing and correcting the work:** clarifying an instruction, correcting information, changing priorities or pausing work within the person’s authority.
15. **Checking the result:** seeing what was completed, what was verified and what remains unresolved.

People should be able to see which capabilities are available for their assignment, what information is missing and when a person’s judgment or approval is needed. Each view should respect their access, and private exploration should remain separate from shared decisions and records.

Search, evidence inspection, scenarios, capability readiness and contextual feedback support those experiences. They do not require separate screens for every experience. A direct answer, an adequate existing record or a justified no-change conclusion may be sufficient.

The same work should be useful from each participant’s perspective:

| Participant | Example experience |
|---|---|
| Owner or partner | Receives a recommendation, understands the alternatives and consequences, makes the reserved decision and sees what happens afterward. |
| EnVero staff member | Sees active responsibilities, reviews completed analysis, handles exceptions and resumes unfinished work without reconstructing the history. |
| Property manager | Receives a specific request with enough context, supplies an answer or document through a supported channel and can see what remains outstanding. |

People should be able to distinguish urgent decisions, routine updates and work EnVero is handling independently. Routine progress should not demand repeated intervention. The experience should show when information is outdated, an answer is provisional, work is waiting on someone or an attempted action has an uncertain result.

Outside participants need not adopt the whole platform. A property manager can provide evidence through an appropriate existing channel, while the underlying obligation remains tracked. [Workspace and human–AI operations](https://github.com/EnVeroAI/envero-company/blob/ff2ebe831df0a6c2fdbdde3b9c263e1da35d702a/platform/workspace-and-assistant/envero-staff-workspace-and-human-ai-operations.md).

<!-- approved-section-4:end -->

<!-- company-figure:26:start -->
<a id="company-workspace"></a>

### The workspace from request to follow through

A request, event or expected responsibility is matched to the relevant work and evidence. The system can provide a supported direct answer, carry covered work, develop an uncovered portion or use Studio when a reusable method needs attention. It checks the result and keeps unresolved duties visible.

```mermaid
flowchart TB
    I["Request, event or expected responsibility"]
    M["Establish scope and known record requirements<br/>Match permitted existing work"]
    C["Required or useful record handling<br/>Reuse; create within authority;<br/>or prepare the actual required decision"]
    E["Understand evidence and intended result<br/>Assess relevant method coverage"]
    D["Give a supported direct answer<br/>Within current rights and required checks"]
    P["Develop the uncovered portion<br/>Use qualified operations and competent judgment"]
    A["Perform supported work<br/>With current authority and required checks"]
    V["Verify execution and the underlying result"]
    R["Report supported outcome<br/>Preserve required evidence and unresolved duties"]
    N["Next authorized work"]
    S["Studio when useful<br/>Clarify, adapt or develop a reusable method"]
    H["Owned restricted intake or affected-step wait"]

    I --> M
    M -->|"Existing recording is adequate"| E
    M -->|"Record handling is required or useful"| C
    C -->|"Required recording or decision resolved"| E
    M -->|"Unresolved identity or rights"| H
    E -->|"New requirements change the record needed"| M
    E -->|"Direct answer is adequately supported"| D
    E -->|"Covered work"| A
    E -->|"Relevant portion remains uncovered"| P
    E -->|"Affected step lacks a prerequisite"| H
    P -->|"Suitable established handling found"| E
    P -->|"Required scoped decisions and checks satisfied"| A
    E -->|"Actual reusable-method need"| S
    P -->|"Useful amendment or capability development"| S
    S -->|"Qualified method and current authority"| A
    D --> V
    A -->|"Actual effects; uncertain effects reconciled"| V
    V --> R
    V -->|"Material shared defect or useful improvement"| S
    R -->|"Continuing responsibility"| N
    N -->|"Actual return trigger"| M
    H -->|"Dependency resolved; current basis rechecked"| M
```

The route is flexible: a simple supported answer need not become a design project. Missing identity, rights or prerequisites stop the affected step until resolved. This is the intended working experience around Monthly Review and other responsibilities, not evidence of an implemented interface.

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/8-operating-platform-and-workspace/05-qualification-connected-journeys-and-detailed-sources-frame.md#workspace-journey-checks) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/26-the-workspace-from-request-to-follow-through.mmd) · [Visual reading route](#company-visual-route) · [Approved section 4](#product-section-4)
<!-- company-figure:26:end -->

<!-- company-figure:27:start -->
<a id="company-studio"></a>

### Adapting a method through the workspace

Studio helps identify what actually needs to change. A supported setting, a professional rule, a missing capability, a missing permission and a change to purchased responsibility need different treatment. Once the exact change is qualified and authorized, the firm can use it and check its results.

```mermaid
flowchart TB
    N["Known method or unclear need"]
    U["Understand responsibility and explain current/proposed work"]
    C{"What actually differs?"}
    P["Supported parameter or routine request"]
    M["Professional method variation"]
    B["New capability or interface"]
    G["Missing evidence, access or authority"]
    X["Commercial expansion"]
    Q["Exact qualified and authorized scope"]
    O["Operate, verify, follow through"]
    N -->|"existing sources plus focused guidance"| U
    U -->|"effective method and consequences"| C
    C -->|"within qualified bounds"| P
    C -->|"meaning or professional rule changes"| M
    C -->|"required behavior unsupported"| B
    C -->|"dependency unresolved"| G
    C -->|"purchased responsibility changes"| X
    P -->|"actual setting/action permission"| Q
    M -->|"method owner and applicable qualification"| Q
    B -->|"build owner and independent expected behavior"| Q
    G -->|"owner resolves; independent work continues"| U
    X -->|"authorized sponsor decision"| U
    Q -->|"activate exact version; diagram edit alone cannot"| O
    O -->|"material correction or useful improvement"| U
    O -->|"next ordinary work uses existing method"| O
```

This is how a reusable foundation can fit a firm’s needs without treating every preference as new software. Editing a diagram alone does not activate a changed method or grant permission to use it.

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/8-operating-platform-and-workspace/05-qualification-connected-journeys-and-detailed-sources-frame.md#workspace-journey-checks) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/27-adapting-a-method-through-the-workspace.mmd) · [Visual reading route](#company-visual-route) · [Approved section 4](#product-section-4)
<!-- company-figure:27:end -->

<a id="product-section-5"></a>

### 5. Monthly Review first: the repository’s minimum viable product

[Product-plan contents](#product-map) · [Main reading choices](#choose-what-to-read)

<!-- approved-section-5:start -->
**5. Monthly Review first: the repository’s minimum viable product**

Your direction is **Monthly Review first**, using the minimum viable product described in the repository and reconciling it with Brad’s proposal.

The intended monthly product carries a complete responsibility:

**Receive records → establish what they support → reconcile and calculate → screen performance → investigate → prepare decisions and requests → carry authorized follow-through → verify outcomes → report and continue open work.**

That is more substantial than uploading statements and generating variance commentary.

The intended monthly deliverable brings together:

- A concise view of property and portfolio performance.
- Material findings, supported explanations and unresolved questions.
- Recommendations and decisions needed.
- Actions, responsible people and outstanding commitments.
- Results from earlier actions and matters continuing into the next period.
- Access to the relevant supporting evidence.

These contents should be reconciled with Matthew’s partner-report template. Each monthly cycle begins with the new records and unresolved work carried forward. A pending correction, promised response or approved action continues beyond publication of the report.

The repository preserves:

- Financial meaning: earned income, charges, receipts, applied payments and receivables are distinct.
- Comparable periods, account mappings, calculation definitions and source versions.
- Month-over-month and budget comparisons, supported longer-period trends and relevant denominators.
- Slow deterioration, misleading apparent improvements, offsetting movements and revenue quality.
- Competing explanations, missing evidence, supported positive performance and justified no action.
- Per-property diagnosis and qualified portfolio patterns.
- Connections to cash, debt, reserves, capital work, contracts and other obligations when relevant.
- Continuing cases, actual authority, evidence of action and verified results.
- A concise partner report drawn from the work, without closing unfinished responsibilities merely because the report was released.

The development and acceptance scopes differ:

| Scope | Purpose |
|---|---|
| **Two properties and two comparable months** | Develop the initial working product using known, usable source packages. |
| **All ten properties screened, with two cases fixed in advance for deeper diagnosis** | Evaluate coverage and investigation using cases whose later outcomes are withheld. |
| **Recurring monthly work across all ten properties** | Establish the continuing service, including subsequent periods, waiting work, corrections and follow-through. |

Two months cannot establish every longer-period behavior. Comparing the current month with the previous three complete months requires four months; comparing adjacent three-month windows requires six. Missing history limits those particular conclusions rather than preventing all useful analysis.

Late or incomplete records should have an explicit treatment: identify what is missing, continue the analysis those records do support, show which conclusions must wait and retain responsibility for obtaining the outstanding information.

The package still identifies important dependencies: the detailed whole-month screening method, actual source and account mappings, roles and permissions, selected financial definitions and thresholds, independent expected results, the frozen evaluation cases and Matthew’s partner-report template. These need to be connected to the build specification; they are not reasons to restart settled interviews. [First-build guide](https://github.com/EnVeroAI/technical-advisor-package/blob/9f8afaf578174ca0ec5c61bc26b3f0c283195bf2/4-what-to-build-first/README.md), [Monthly Review package](https://github.com/EnVeroAI/technical-advisor-package/tree/9f8afaf578174ca0ec5c61bc26b3f0c283195bf2/4-what-to-build-first/2-first-journey-monthly-review).

*An illustrative operating journey*

A monthly review identifies rising service expense. AI checks the period, ledger, invoices and contract, considering timing, duplication, changed service and legitimate price changes. Missing evidence remains visible.

If a correction is warranted, the authorized person releases a precise request. The property manager or accountant performs the correction. A reply saying “resolved” does not close the case if the credit has not appeared.

A later corrected invoice may change the amount or explanation. The system recalculates affected results, identifies dependent recommendations or approvals and preserves the earlier history. Completion requires the appropriate invoice, ledger and cash evidence.

The owner receives the supported result and remaining duties. An accounting correction, cash recovery and recurring operating improvement remain different outcomes. This is a conceptual journey drawn from the design, not a workflow executed during this assignment.

A review can also identify a favorable result or opportunity. For example, a property may show lower utility expense after an improvement. The analysis should check comparable occupancy, weather where relevant, tariffs and service periods before attributing the change to the work. If the improvement appears persistent and service quality is maintained, EnVero can assess whether the approach merits further use. A sound conclusion may also be to continue the current approach without another intervention.

*Connection to the next investment priorities*

Monthly Review supplies part of the evidence for area 29—continuing valuation and hold/reinvest/refinance/sell choices—and area 31—disposition, settlement and post-exit obligations. A useful path is:

**Reliable monthly performance and open obligations → updated business plan and investment assumptions → investment-choice analysis → authorized transaction → settlement and surviving duties.**

Areas 29 and 31 are early priorities for internal and outside use. They need selected supporting methods from underwriting, ownership, operations, cash, debt and other relevant areas. Monthly Review alone does not establish a qualified valuation or complete transaction service, and those priorities do not require completing every other area before useful work begins.

<!-- approved-section-5:end -->

<a id="product-section-6"></a>

### 6. What Brad proposes—and what his assessment establishes

[Product-plan contents](#product-map) · [Main reading choices](#choose-what-to-read)

<!-- approved-section-6:start -->
**6. What Brad proposes—and what his assessment establishes**

Brad’s actual proposal is the **technical assessment dated 29 November 2026, Revision 1.0**, followed by the supplied November 30 walkthrough. It is separate from the older anonymized proposals in the adviser repository.

Brad proposes a focused custom platform:

| Proposed element | What it contributes |
|---|---|
| File intake and comparable records | Connect property-manager exports to the correct property, period and accounts. |
| Versioned calculations | Produce reproducible financial results using ordinary deterministic code. |
| Attention signals | Identify work requiring investigation without treating every signal as a proven problem. |
| Persistent cases | Retain ownership, evidence, decisions, waiting states and follow-through. |
| Versioned YAML or JSON workflows | Describe steps and dependencies in reviewable files rather than starting with a visual workflow editor. |
| Permissioned AI investigation | Let AI use an explicit set of permitted tools to investigate and prepare useful findings. |
| My Work | Show decisions, drafts, waiting matters and next actions in a simple internal workspace. |
| Initial communication controls | Prepare external communications for human approval and initially human sending, retaining what actually happened. |
| Basic firm/client separation | Establish necessary isolation without claiming the complete later Firm Enablement product. |
| Engineering checks | Include automated build/deployment, calculation tests, inference and workflow evaluations, static analysis and dependency/security scanning. |

His written architecture uses PostgreSQL “or equivalent.” AWS is his stated preference in the meeting, not a verified final cloud-provider selection. He favors a relatively light implementation for the first journey; a particular durable-workflow product has not been established as selected.

Phase 2 expands the same product to the remaining properties, establishes the monthly rhythm, improves portfolio attention and reporting, hardens mappings and formulas, and completes the portfolio evaluation. That evaluation sits inside Phase 2; charging another identical pilot on top would double-count it.

Outside Phase 1 are live Yardi integration, the complete 38-area landscape, Workflow Studio and deeper adaptive discovery, broad Firm Enablement, autonomous sending, cross-industry expansion, a development-harness rewrite and full security certification.

The relationship to the intended Monthly Review product can be summarized as follows:

| Treatment | Relationship to the intended product |
|---|---|
| Included in the proposed initial work | File intake, comparable records, versioned calculations, attention signals, persistent cases, permissioned investigation, My Work and initial communication controls. Phase 2 extends the product into recurring ten-property work and portfolio evaluation. |
| Needs specification or reconciliation | Current monthly methods, whole-month screening, actual mappings and financial definitions, supported comparison periods, the partner-report template and independently established evaluation results. Correction, recovery and continuing follow-through need concrete behavior and acceptance examples. |
| Beyond the initial release | Live Yardi integration and the broader professional, Studio, assistant and Firm Enablement capabilities described elsewhere in this draft. Their inclusion belongs to their applicable later scope. |

The operating handover should identify who runs the product, handles defects and failed runs, maintains updates and controls the repository, hosting accounts, credentials and deployment process. Documentation and access should allow another qualified person to maintain it. Brad’s leadership arrangement should identify the technical direction, review and coordination he will provide so its level can change with the work actually needed.

Brad’s assessment is useful but bounded. He reviewed the November 22 adviser package. He did not assess live application code, the complete medium and granular asset-management inventories, live Yardi access, a full security audit or a detailed operating-cost model. His readiness conclusion applies to that assessed edition; it does not erase later scoped company-method decisions.

**Brad’s proposed approach and budget remain under consideration. Matthew needs to confirm them with his colleagues before proceeding.** The November 30 automated summary’s approval wording should not be treated as build authorization. The underlying transcript leaves the final decision, written authorization and retainer selection with Matthew and envisages the builder contracting directly with him. No later build go-ahead was established in the records reviewed.

Sources: [Brad’s November 29 assessment and attachment](https://outlook.office365.com/owa/?ItemID=AAMkADEwMTg1YjgxLTYzZTYtNGE3Ny1iMjk4LTM4MDZiZjc0YzQ1YQBGAAAAAAD%2BQKkNSKv1SqFmEIoQMmlUBwCEgnAghq%2FxT73bROys0WfjAAAAAAFSAACEgnAghq%2FxT73bROys0WfjAA25JDyBAAA%3D&exvsurl=1&viewmodel=ReadMessageItem), [November 30 notes and transcript](https://outlook.office365.com/owa/?ItemID=AAMkADEwMTg1YjgxLTYzZTYtNGE3Ny1iMjk4LTM4MDZiZjc0YzQ1YQBGAAAAAAD%2BQKkNSKv1SqFmEIoQMmlUBwCEgnAghq%2FxT73bROys0WfjAAAAAAFSAACEgnAghq%2FxT73bROys0WfjAA25JDx7AAA%3D&exvsurl=1&viewmodel=ReadMessageItem).

The earlier November 9–10 AI assessments reached a compatible broad conclusion: the concept is technically credible, but the immediate need is a bounded, independently checkable source-to-outcome product. Their architecture suggestions and cost scenarios are dated research, not supplier commitments or adopted technology choices. The coding addendum specifically warns that its estimated productivity was not measured on an EnVero build. [Earlier assessment and research](https://github.com/EnVeroAI/envero-confidential/tree/07ffecfc20c0959a9e40dca08a59e80802d77d67/Employee%20and%20Contractor/Research/Technical%20Assessment).

<!-- approved-section-6:end -->

<a id="product-section-7"></a>

### 7. Implementation, proof and the work ahead

[Product-plan contents](#product-map) · [Main reading choices](#choose-what-to-read)

<!-- approved-section-7:start -->
**7. Implementation, proof and the work ahead**

Much of EnVero’s design and vision has been completed. The next phase is implementation and proof: putting selected capabilities into service and demonstrating that they deliver useful, dependable results.

The work ahead, beginning with the initial product and extending as needed, includes:

| Work | Why it matters |
|---|---|
| Complete and bind the selected monthly methods | Convert accepted professional meaning into executable behavior, actual inputs and independently checkable results. |
| Extend shared foundations | Support more responsibilities, source corrections, longer waits, access changes and reliable recovery. |
| Develop the Company Brain | Expand useful relationships, permitted retrieval, method history and outcome learning. |
| Add professional capabilities | Implement and qualify further asset-management methods without assuming each inventory entry is a separate application. |
| Extend user experiences | Add fuller employee, property-manager, owner and client interaction on the same work records. |
| Develop Discovery, Knowledge-to-Software and Studio — deferred | Make learning, adapting, reviewing and releasing methods repeatable. |
| Establish integrations and migration | Obtain actual access, reconcile source meanings and transfer existing records and open obligations. |
| Establish continuing operations | Provide monitoring, support, maintenance, backups, recovery, cost control and successor handover. |
| Qualify repeatable deployment — deferred | Show that another firm can use the platform through supported configuration and professional adaptation. |
| Develop later capabilities | Address visual assistance, counterpart agents, richer learning and other retained ambitions at their appropriate scope. |

These workstreams depend on one another. Monthly Review needs its selected methods, usable data and shared foundations. Further investment responsibilities can reuse and extend that foundation. Discovery, Knowledge-to-Software, Studio and external deployment are deferred. If later selected, the first three can develop from repeated implementation experience, while external deployment draws on demonstrated operation, supported configuration and dependable service delivery. Useful work can begin without building every workstream to its full intended breadth.

This lifecycle describes how EnVero puts its capabilities into service and maintains them. It applies to Firm Enablement and, at the relevant scale, to deploying capabilities for asset-management delivery:

**Mandate → discover the firm → understand sources → validate the operating picture → plan implementation → connect → configure → qualify → activate → maintain and adapt.**

The depth depends on the assignment. Useful work can begin before discovery or implementation across the whole firm is complete.

Transfer of open duties, permissions, support, recovery and a usable exit are part of the service. Restoring a connection is not sufficient if its failure caused a missed report or abandoned obligation. [Deployment design](https://github.com/EnVeroAI/envero-company/blob/ff2ebe831df0a6c2fdbdde3b9c263e1da35d702a/platform/deployment/envero-self-implementing-deployment-vision.md).

<!-- approved-section-7:end -->

<!-- company-figure:19:start -->
<a id="company-knowledge-to-results"></a>

### From professional knowledge to verified results

The upper part turns existing methods, evidence and expert judgment into a specification and supported capability. The delivery part uses that capability to investigate, perform work, follow up and verify results. People contribute knowledge, clarification and decisions where needed; experience can lead either to an operational correction or a proposed method change.

```mermaid
flowchart TB

    PURPOSE["Client objectives, service commitments<br/>and retained human authority"]

    subgraph DEVELOPMENT["Turn knowledge into dependable capability"]

        KNOWLEDGE["Existing methods, source evidence<br/>and captured expert judgment"]

        SPEC["Reuse what is sound<br/>Resolve gaps and specify the work"]

        QUALIFY["Configure or build what is needed<br/>Review, test and qualify"]

        CAPABILITY["Deploy supported capabilities<br/>with permissions and operating support"]

        KNOWLEDGE --> SPEC

        SPEC --> QUALIFY

        QUALIFY --> CAPABILITY

    end

    subgraph DELIVERY["Carry ongoing responsibilities through to results"]

        INTAKE["Scheduled responsibilities, requests<br/>new information and changing conditions"]

        UNDERSTAND["Understand the situation<br/>Check evidence, scope and authority"]

        WORK["Investigate and perform permitted work<br/>AI reasoning + checked calculations + workflows"]

        FOLLOW["Track commitments and dependencies<br/>Follow up, recover and continue"]

        VERIFY["Verify actions and assess outcomes<br/>Report evidence, limits and remaining work"]

        INTAKE --> UNDERSTAND

        UNDERSTAND --> WORK

        WORK --> FOLLOW

        FOLLOW --> VERIFY

        VERIFY -->|"Unresolved responsibility or next obligation"| FOLLOW

    end

    PEOPLE["People<br/>Expertise, judgment, decisions and relationships"]

    IMPROVE["Identify improvements from experience<br/>Distinguish missing evidence, authority,<br/>method or capability"]

    PURPOSE --> SPEC

    PURPOSE --> UNDERSTAND

    CAPABILITY --> WORK

    PEOPLE --> KNOWLEDGE

    UNDERSTAND <-->|"Clarification when needed"| PEOPLE

    WORK <-->|"Decisions and collaboration when required"| PEOPLE

    VERIFY --> IMPROVE

    IMPROVE -->|"Operational correction within existing authority"| UNDERSTAND

    IMPROVE -->|"Proposed method or capability change"| SPEC
```

This connects knowledge capture and Knowledge-to-Software to the Monthly Review build. Qualification means checking the selected capability for its actual use; a written method or persuasive demonstration alone does not establish that it works in operation.

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/operating-methods/knowledge-to-software-and-studio/envero-knowledge-to-software-and-build-readiness.md#from-professional-knowledge-to-verified-results) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/19-from-professional-knowledge-to-verified-results.mmd) · [Visual reading route](#company-visual-route) · [Approved section 7](#product-section-7)
<!-- company-figure:19:end -->

<!-- company-figure:22:start -->
<a id="company-deployment"></a>

### Self Implementing Deployment the complete journey

Self-Implementing Deployment describes the intended journey from an agreed mandate through understanding the firm, planning useful increments, connecting sources, configuring the arrangement and qualifying complete work. Activation is followed by ongoing operation, adaptation and, where needed, a usable handback.

```mermaid
flowchart TD
    MANDATE["1 Mandate, actual commitment<br/>and permitted scope"]
    DISCOVERY["2–4 Discover sources, understand meaning<br/>and validate the operating picture"]
    PLAN["5 Plan useful increments<br/>with dependencies and honest gaps"]
    CONNECT["6–7 Establish qualified connections<br/>and configure the actual firm"]
    QUALIFY["8 Qualify complete work<br/>including recovery and handover"]
    LIVE["9 Activate the eligible scope<br/>and verify first useful delivery"]
    OPERATE["10 Operate, maintain and adapt<br/>with continuing accountability"]
    EXIT["Usable handback, access change<br/>and surviving obligations"]
    MANDATE --> DISCOVERY --> PLAN --> CONNECT --> QUALIFY --> LIVE --> OPERATE
    OPERATE -->|"Material firm or method change"| DISCOVERY
    OPERATE -->|"End or transfer agreed scope"| EXIT
    PLAN -->|"Supported work can proceed independently"| LIVE
    QUALIFY -->|"Affected defect or unsupported branch"| PLAN
```

For Monthly Review, a connection or configured screen is only part of delivery. The selected scope must produce useful checked work, with recovery and continuing responsibility. The diagram allows genuinely independent supported work to proceed while other portions wait; it does not waive their prerequisites.

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/7-deployment-and-managed-operations/02-self-implementing-deployment--complete-journey.md#deploy-do-01) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/22-self-implementing-deployment-the-complete-journey.mmd) · [Visual reading route](#company-visual-route) · [Approved section 7](#product-section-7)
<!-- company-figure:22:end -->

<a id="product-section-8"></a>

### 8. Supported cost and timing

[Product-plan contents](#product-map) · [Main reading choices](#choose-what-to-read)

<!-- approved-section-8:start -->
**8. Supported cost and timing**

All figures below are **US dollars**. They distinguish Brad’s estimates from the later internal planning models.

The figures support different decisions and should be read separately:

| Cost view | What it describes |
|---|---|
| Initial two-property sample | Brad’s $50,000–$55,000 estimate for developing the first working product. |
| Recurring ten-property delivery | Brad’s $70,000–$90,000 total, including the sample and Phase 2. |
| Broader development | The approximately $951,000 planning baseline for a much wider possible build-out, including reserve. |
| Continuing operation | The separate cost of running, maintaining and professionally delivering the service. |
| Later reuse and expansion | Conditional estimates that depend on a working, qualified foundation and a defined new assignment. |

The sample is included in the ten-property total; the broader baseline includes an $80,000 allowance for that first product.

*Brad’s first-product estimates*

| Delivery | Estimate | Timing and assumptions |
|---|---:|---|
| Faster two-property sample | **$50,000** | About **8–9 weeks**; approximately 222 builder hours at $180/hour, plus two leadership months. |
| Steadier two-property sample | **$55,000** | About **12–13 weeks**; the same builder effort, plus three leadership months. |
| Phase 2: expand into recurring ten-property work | **$20,000–$35,000 additional** | **2–3 additional months**, with roughly 5–10 builder hours per week and continued leadership. |
| Sample plus recurring ten-property delivery | **$70,000–$90,000 total** | Approximately **4–6 months from kickoff**. |
| Later well-defined workflow using existing tools | Typically up to **$3,600 builder time** | Up to about 20 hours in Brad’s typical case; new tools or complexity can exceed it. |
| Thin Yardi connector | Approximately **$7,000–$15,000 builder time** | About 40–80 hours, excluding provider fees, eligibility and credential delays. |

Brad’s proposal includes a leadership allowance of **$5,000 per month for approximately 12 hours**, counted once per engaged month. The sample and Phase 2 figures already include it. We expect the need for this support will likely taper as the team and system become established. The level can be reviewed and increased or decreased as needed, with the fee reflecting the arrangement agreed with Brad.

He assumes **4–8 hours per week of Matthew/Sean participation in Phase 1 and 6–12 hours in Phase 2**, plus relevant property-manager assistance. The figures are development estimates under a time-and-materials approach, not fixed-price bids. Cloud, model usage, continuing maintenance and ordinary asset-management delivery labor need separate treatment. [Assessment, Appendix B](https://outlook.office365.com/owa/?ItemID=AAMkADEwMTg1YjgxLTYzZTYtNGE3Ny1iMjk4LTM4MDZiZjc0YzQ1YQBGAAAAAAD%2BQKkNSKv1SqFmEIoQMmlUBwCEgnAghq%2FxT73bROys0WfjAAAAAAFSAACEgnAghq%2FxT73bROys0WfjAA25JDyBAAA%3D&exvsurl=1&viewmodel=ReadMessageItem).

*The broader studio planning baseline*

The December 3 confidential planning record preserves Matthew’s selected original studio baseline. Selecting that planning model does not authorize spending; the proposed build and budget remain subject to confirmation with his colleagues:

| Component | Approximate allocation | Scope described in the planning model |
|---|---:|---|
| Financial minimum viable product and ten-property rollout | $80,000 | Working cases, file intake, calculations, My Work, human approvals and recurring monthly review; midpoint of Brad’s $70,000–$90,000 estimate. |
| Further asset-management methods across the 38 areas<br>**PARTLY DEFERRED**<br>**A LARGE PART OF THIS SCOPE DOES NOT NEED TO BE BUILT TO DELIVER USEFUL RESULTS AND PROVE THE INITIAL PRODUCT’S VALUE.** | $262,000 | Configure and test the modeled 269 incremental entries using shared patterns, with allowances for distinct paths and specialist tools. Section 9 breaks this down. |
| Shared platform, evidence, retrieval, integrations and calculators | $92,000 | Extend the MVP’s case model, permissions, corrections and recovery; add permission-aware retrieval, reusable financial tools, Yardi and two other bounded integration families. |
| Staff, property-manager and client workspaces plus Super Assistant | $55,000 | Role-specific views, delegation, tool access, approvals and follow-through on the same case records. |
| Discovery<br>**Deferred** | $24,000 | Guided intake, evidence collection, gap review and sign-off using the existing discovery process. |
| Knowledge-to-Software<br>**Deferred** | $37,000 | Turn an approved method into a versioned workflow with examples, tests, review, release and traceable changes. |
| Workflow Studio<br>**Deferred** | $53,000 | A focused editor using existing components, with branching, version comparison, simulation, approval and publication. |
| Selected field, voice, browser and desktop assistance<br>**Deferred** | $34,000 | Integrate existing services for selected supported tasks, including consent, evidence capture and recovery. |
| Firm Enablement, general firm operations and two external pilots<br>**Deferred** | $119,000 | Map the 147 existing guides into the system, configure two firms, verify isolation, train users and hand over operations. |
| Evaluation, release and production readiness | $47,000 | Cross-workflow tests, experience checks, monitoring, cost controls, restore exercises and release procedures. |
| Development tools, model usage and continuous integration | $25,000 | Build and test usage across the programme. |

The five allowances marked deferred are retained as later possibilities. The $262,000 asset-management allowance also includes the deferred areas identified in Section 9. The broader baseline and its timetable remain references for the full modeled scope; they are not the budget or timetable for the next selected work. An updated budget and schedule for the selected work have not been estimated; they cannot be derived simply by subtracting the deferred rows.

The category figures are independently rounded. The underlying model totals **$827,268.75 before reserve** and **$951,359.06 including a 15% reserve**.

Its base assumptions are:

- 5,503 post-minimum-viable-product delivery hours.
- A blended rate of $131.25/hour: 35% senior engineering at $180 and 65% implementation/testing at an assumed $105.
- 320 team hours per month, a 15% sequencing allowance and a five-month first-release midpoint.
- Approximately **25 months from kickoff**.
- Another 800 owner/specialist hours valued separately; at $150/hour, total economic cost becomes approximately **$1.07 million**.

The approximately 25-month model describes the broader planning scenario. Useful results and proof should arrive through earlier selected releases. **Not everything in the wider landscape is necessary for initial usefulness or proof, and the model is not a commitment to build every capability or spend the entire allowance.** Further capabilities will be incorporated as they prove appropriate, supported by demonstrated value, practical need and growth. The wider landscape remains available to guide those choices.

The recorded scenarios range from approximately **$483,000 and 15 months** with high reuse to **$2.17 million and 49 months** with more custom work. They are planning sensitivities, not confidence bounds or delivery promises.

The central uncertainty is how much professional work becomes straightforward configuration. The model assumes eight workflow-equivalents in the first product, then classifies 269 remaining entries into 177 simple variations, 72 distinct paths and 20 specialist implementations. Those classifications are unvalidated modeling assumptions. The 277 granular identities and 147 broader firm/enablement guides are not separately scoped, ready-to-build applications.

The three-hour, twelve-hour and thirty-hour assumptions should be calibrated against representative implementations, using actual delivery effort and practitioner participation. That evidence can refine the estimates for later selected releases; dividing the total budget or timetable evenly would not establish their cost or duration.

Consequently, **approximately $951,000 is the selected broader planning baseline, not a supplier quote proving that every requirement in the complete vision is covered**. Actual scope, effort and overlap still require reconciliation. The two external pilots are already included. [Studio build and replication planning record](https://github.com/EnVeroAI/envero-confidential/blob/07ffecfc20c0959a9e40dca08a59e80802d77d67/Employee%20and%20Contractor/Research/Technical%20Assessment/STUDIO-BUILD-AND-REPLICATION.md).

*Scope to establish within the broader allowances*

The purposes above come from the December 3 planning record. The work breakdowns below are **proposed scope clarifications for estimating and delivery**, not additional approved requirements or supplier commitments. The existing amounts remain unchanged. Their adequacy must be checked against the resulting work packages; a broad label does not prove that the entire capability is funded.

For the **$92,000 shared-platform allowance**, the most useful breakdown is:

| Work package | Scope to specify | Evidence of useful completion |
|---|---|---|
| **Shared cases and identities** | Extend the MVP to the selected next responsibilities, with consistent property, entity, partnership, engagement, owner, dependency and waiting-state records. | Different workflows use the correct subjects and continue through reassignment or interruption without conflicting records or lost obligations. |
| **Evidence and Company Brain foundations** | Specify the record types, source versions, relationships and update rules required for those responsibilities. Identify which historical data must actually be prepared or migrated. | Findings can be traced to their evidence and applicable versions; missing, conflicting and outdated information remains visible. |
| **Permissions and retrieval** | Define permitted sources, user and firm boundaries, search and retrieval behavior, and what changes when rights change. | Authorized people receive attributable evidence; restricted information is withheld, including in resumed work and derived outputs. |
| **Reusable financial tools** | Name the calculations, inputs, definitions, supported variants and exception handling to be delivered. | Calculations match independently established examples and handle missing, invalid or incomparable inputs appropriately. |
| **Integrations** | Specify the exact Yardi access and operations, and name the two other integration families. Establish mappings, read/write scope, access conditions, freshness and failure ownership. | Supported data or actions reconcile to their source; partial returns, failures and uncertain action effects have a workable recovery route. |
| **Corrections and recovery** | Establish how source corrections affect calculations, recommendations and reports, and how interrupted work resumes. | A changed source identifies affected work; recovery avoids duplicate consequential actions and preserves unfinished duties. |

The two other integration families are not named in the planning row. They should not be assumed to mean particular applications. Yardi access, eligible interfaces, commercial terms and supported operations also need confirmation.

The shared calculator library needs its own inventory. “Reusable financial tools” could otherwise expand silently from monthly comparisons into underwriting, financing, partnership economics and investment-choice models. The selected tools and variants must be named, with the wider retained scope accounted for separately.

This allowance extends the **$80,000 MVP foundation**. Shared connector and calculator mechanisms belong here; applying them through professional methods belongs in the AM or broader firm-method work. The division must be explicit so neither work nor cost falls between categories.

For the **$55,000 workspace and Super Assistant allowance**, the most useful breakdown is:

| Work package | Scope to specify | Evidence of useful completion |
|---|---|---|
| **Staff workspace and My Work** | Define staff roles, case views, search, assignments, waiting matters, review and decision queues. | Staff can find, continue and hand over the selected work with clear ownership and next actions. |
| **Property-manager participation** | Identify the requests, evidence contributions, explanations and commitments the PM must handle, using suitable existing channels or views. | The PM can make the required contribution, including a partial response, and EnVero retains the resulting follow-through. |
| **Owner and client views** | Define permitted portfolio information, reports, evidence access and retained decisions for each role. | Owners and clients see the appropriate information and can make their decisions without exposure to unrelated or restricted work. |
| **Super Assistant** | Name the supported questions, investigations, delegation, tool use, private exploration and return-to-work experiences for each phase. | The assistant uses permitted context, represents its available capabilities accurately and carries authorized work into the same continuing records. |
| **Shared continuity and outputs** | Specify how views, notifications, reports and assistant conversations reflect the same case state. Identify additional templates beyond the MVP report. | Decisions, corrections, waiting states and results remain consistent across the selected experiences and after interruption. |

These are different ways into shared work. They do not require a separate application for every participant, and an ordinary question need not become a formal case unless continuing work warrants one.

The $55,000 row covers the user experience and assistant coordination around available methods and tools. It should not independently rebuild the platform’s permissions, connectors or execution mechanisms, Studio’s editor, or the separately budgeted field and channel capabilities. The complete assistant vision remains accounted for across phases; this row alone does not establish that all thirteen AI capability groups are fully priced.

Several other rows also need concrete scope when selected for delivery. The deferred rows below are retained for later consideration:

| Allowance | What needs definition before relying on the estimate |
|---|---|
| **Discovery — $24,000 — deferred** | The initial firm types and discovery journeys, supported source material, interview and evidence outputs, gap handling, practitioner contribution and completion criteria. Reuse existing answers rather than requiring people to reconstruct settled information. |
| **Knowledge-to-Software — $37,000 — deferred** | Accepted method inputs; generated workflow, examples and test artifacts; human judgment; failed-conversion handling; review, release and change history. Distinguish building this capability from converting each individual AM or firm method. |
| **Workflow Studio — $53,000 — deferred** | Supported workflow forms, editing and comparison, simulation behavior, author/reviewer/releaser roles and how an approved version reaches operation. Assign shared versioning and release work once across Studio, Knowledge-to-Software and the platform. |
| **Field, voice, browser and desktop assistance — $34,000 — deferred** | Named tasks, channels, applications or devices, permitted actions and supported environments. Establish evidence capture, interruption handling and reconciliation of uncertain action effects for those tasks. |
| **Firm Enablement, general firm operations and two pilots — $119,000 — deferred** | Separate reusable method work from each pilot’s configuration. Identify the two firm/practice scopes, workflows, sources, training, success measures, support and handover. Explain how all 147 guides are accounted for and which capabilities are qualified in each phase. |
| **Evaluation, release and production readiness — $47,000** | Identify cross-workflow and release checks, monitoring, cost controls, restoration and handover. Distinguish these shared checks from component and professional-method checks already included elsewhere. |
| **Development tools, model usage and continuous integration — $25,000** | Establish the build/test workload and usage assumptions, including how unusually expensive evaluation or rework is handled. Continuing production operation requires a separate forecast. |

The two pilot launches are already inside the baseline. Two bounded pilots would not establish full operational qualification of every guide or the complete platform.

The full intended scope remains in the company design. A requirement that does not fit a priced release must retain an explicit disposition and dependency; the allowance should not silently become a scope ceiling. Conversely, a broad vision should not be treated as included in a supplier price without a defined deliverable.

*Continuing operation and later reuse*

The older November 9 model allowed roughly **$800–$2,900 per month for software and services**, or **$3,900–$12,300 including assumed technical maintenance and oversight**, for a ten-property/five-user scenario. Asset-management delivery labor was additional. These are dated workload allowances, not current invoices or a fresh operating quote.

A current operating forecast should separately identify infrastructure and model usage, connector charges, maintenance, incident support, professional review, data preparation, exceptions, security and recovery. The development-tools allowance is not a permanent operating budget.

*How to assess the value*

Value should be judged by what improves for the investment, the operation and the client. EnVero’s existing value-creation framework covers financial results, lasting operating improvements, better capital and financing decisions, reduced exposure, dependable follow-through, clearer decisions, continuity and less owner burden. A useful result may also be a sound decision to wait, decline a transaction or continue the current approach.

| Value to assess | Relevant evidence and measures |
|---|---|
| Financial and investment improvement | Actual income, collections, expenses and owner cash flow; money recovered; persistent net operating improvements; capital performance against the business case; financing and transaction terms, costs, flexibility and timing; and supported estimates of property-value contribution. |
| Operating performance and accountability | Fulfilled property-manager and vendor commitments, overdue matters, repeat failures, rework, durable corrections and service quality. |
| Judgment, risk and informed control | Clear alternatives and decision readiness; time to a reliable explanation; warning lead time, completed risk treatment and remaining exposure; and useful specialist input. |
| Owner burden and continuity | Net owner effort after added review and meetings; fewer repeated information requests; usable handovers; retained obligations; and clearer understanding supported by specific examples. |
| Overall delivery value | Full delivery cost, quality, coverage and outcomes compared with a realistic alternative, including remaining human work, exceptions, corrections and support. |

Choose measures that fit the owner’s objectives and the agreed responsibility. Establish the starting position where practicable, preserve the original investment assumptions and later revisions, and show what changed, the supporting evidence, relevant costs, EnVero’s contribution and what remains uncertain. Compare equivalent periods and scope. Actual change and defensible market-relative comparisons should remain separate; an unexplained difference is not automatically EnVero’s contribution.

Count each economic benefit once. A lasting improvement in sustainable net operating income may support an estimated increase in property value, but the same income and its capitalized value should not be added as independent gains. Keep realized results, annualized estimates, liquidity effects and estimated property value distinct. Qualitative benefits can be supported by concrete examples without assigning invented dollar amounts. Required work may remain necessary even without a positive financial return.

Measure the net human effort remaining across EnVero, the owner and other contributors, including setup, review, coordination and exceptions. Released time may increase capacity or reduce burden; it becomes a cash saving or additional revenue only when the corresponding change actually occurs. For an outside offering, internal usefulness also needs to be considered alongside the value clients recognize and are willing to pay for.

Use ordinary review and case records wherever possible. Retain adverse, incomplete and inconclusive results as well as successful ones. The linked playbook provides proposed measurement specifications and examples to tailor to the assignment; it does not establish achieved results or require a universal scorecard. [Value creation and evidence](https://github.com/EnVeroAI/envero-company/blob/ff2ebe831df0a6c2fdbdde3b9c263e1da35d702a/company/direction/02-value-creation.md), [Client Value Measurement Playbook](https://github.com/EnVeroAI/envero-company/blob/ff2ebe831df0a6c2fdbdde3b9c263e1da35d702a/operating-methods/asset-management/client-value/am-value-playbook/EnVero-Client-Value-Measurement-Playbook.md).

The later reuse models answer a different question:

| Conditional situation | Recorded planning estimate | Necessary starting condition |
|---|---:|---|
| Finish operating content after the platform already works | **$115,125** | The backbone, harness, Discovery, Knowledge-to-Software, Studio, connectors and ten-property product already operate; zero new core engineering is assumed. |
| Launch another similar asset-management firm | **$11,500** | A qualified reusable package, supported sources and three to five workflows; approximately 80 deployment-engineer hours. |
| Support that similar firm | **$1,400/month** | Eight support hours at $125 plus $400 usage; excludes professional delivery and shared fixed overhead. |

The $115,125 is **not today’s verified remaining bill** and is not an amount to add to the complete studio baseline. Similarly, 80 hours at 15 hours per week means about 5.3 weeks of available engineering capacity, not guaranteed elapsed deployment time.

The later model also gives conditional first-firm costs of $40,800 for an adjacent commercial-real-estate practice and $77,000 for a substantially different practice, including initial reusable-method preparation. Those cover a bounded three-to-five-workflow offering, not a complete profession or authorization to launch one. New core capabilities, integrations and professional requirements need their own scope.

<!-- approved-section-8:end -->

<a id="product-section-9"></a>

### 9. The complete professional scope retained beyond the first release

[Product-plan contents](#product-map) · [Main reading choices](#choose-what-to-read)

<!-- approved-section-9:start -->
**9. The complete professional scope retained beyond the first release**

Monthly Review is the first implementation journey. The following remains the full asset-management landscape.

The **stated use or timing** column records your internal/external/both priorities and explicit deferrals. Deferred areas remain in the wider landscape but are outside the current focus unless later selected. Areas 29 and 31 are early priorities for both internal and outside use. The wider next-focus selection remains for the team.

The following is an **illustrative allocation of the existing post-MVP AM allowance**, not six supplier estimates. It keeps the original total and assumptions; it does not establish that the allowance is sufficient.

These figures cover each section’s modeled remaining scope, including the areas now marked deferred. They are not estimates for the first useful release within that section.

| Section | Approximate allocation |
|---|---:|
| Owner direction, investment strategy and ownership | $44,500 |
| Finding, buying and developing investments | $37,800 |
| Running and improving assets | $50,000 |
| Financial integrity, obligations and protection | $83,900 |
| Continuing investment choices and transitions | $20,900 |
| Connections to the wider firm — deferred | $24,800 |
| **Total, rounded** | **$262,000** |

*Owner direction, investment strategy and ownership*

| # | Area | Useful purpose | Stated use or timing |
|---|---|---|---|
| 1 | Owner purpose, mandate and meaningful control | Establish objectives, delegated authority, reserved decisions and useful owner visibility. | Internal |
| 2 | Market intelligence, investment strategy and portfolio construction | Guide choices and concentration using market evidence and portfolio constraints. | Internal |
| 3 | Underwriting, investment valuation and decision quality | Examine assumptions, economics, uncertainty and downside before investment decisions. | Internal |
| 4 | Client sponsorship, vehicle structure and ownership architecture | Connect investments to their ownership structure, participants and governing obligations. | Internal |
| 5 | Capital formation, investor communication and admission | Support informed participation, appropriate commitments and completed investor admission. | Internal |
| 6 | Investor/joint-venture governance, relationships, conflicts and decision rights | Maintain clear authority and workable relationships when interests or decisions differ. | Internal |
| 7 | Investor economics, capital accounts, calls, fees and distributions | Establish what each party contributes, owes or receives under the agreements. | Internal |

*Finding, buying and developing investments*

| # | Area | Useful purpose | Stated use or timing |
|---|---|---|---|
| 8 | Opportunity sourcing, relationships and transaction origination | Find and screen opportunities fitting the investment objectives. | External |
| 9 | Diligence, property rights and findings resolution | Investigate consequential findings and carry their resolution into decisions and subsequent work. | External |
| 10 | Transaction closing, onboarding and ownership transition | Coordinate funds, documents, records and responsibility into a usable ownership handover. | External |
| 11 | Development, redevelopment, entitlement and stabilization | Carry separately assigned development responsibilities through delivery and stable operation. | External |

*Running and improving assets*

| # | Area | Useful purpose | Stated use or timing |
|---|---|---|---|
| 12 | Asset business plans, budgets and continuing stewardship | Turn objectives into funded plans, forecasts, actions and continuing review. | Internal |
| 13 | Revenue, positioning, leasing and occupancy | Improve sustainable revenue through positioning, leasing and occupancy decisions. | Internal |
| 14 | Resident lifecycle, service, receivables and housing experience | Oversee resident outcomes and balances from the owner’s perspective while preserving property-management responsibilities. | Internal |
| 15 | Physical condition, maintenance, building systems and safety | Understand condition and risk and check whether necessary action addressed the problem. | Internal |
| 16 | Capital planning, improvement delivery and aftercare | Select improvements, oversee delivery, verify acceptance and follow defects, warranties and results. | Internal |
| 17 | Property-management leadership, performance and continuity | Establish expectations and maintain effective management through absence, failure or replacement. | Internal |
| 18 | Expenses, vendors, procurement and contract value | Assess whether spending buys appropriate service and suppliers fulfill their commitments. | Internal |
| 19 | Utilities, recoveries, amenities and ancillary economics | Connect usage, charges and additional services to cost, income and resident value. | Internal |
| 20 | Mixed-use leases, shared facilities and property interfaces | Carry the actual rights and duties arising from leases and shared arrangements. | Internal |

*Financial integrity, obligations and protection*

| # | Area | Useful purpose | Stated use or timing |
|---|---|---|---|
| 21 | Accounting integrity, financial performance and reporting | Establish reliable records, investigate performance and carry corrections into reporting. | Internal |
| 22 | Cash, reserves, treasury, payment controls and financial resilience | Understand usable liquidity, obligations, funding needs and payment authority. | Internal |
| 23 | Debt, financing, lender relationships and capital structure | Manage financing choices, agreement duties, relationships and maturities. | Internal |
| 24 | Property, entity and investor tax stewardship | Coordinate timely information, obligations and qualified professional support. | Internal |
| 25 | Legal rights, regulatory duties, contracts and disputes | Identify applicable rights and duties and obtain appropriate action or advice. | Deferred |
| 26 | Affordable, assisted and specialized housing responsibilities | Preserve programme-specific eligibility, operating and continuing obligations. | External |
| 27 | Environmental, Sustainability, and Long-Term Resilience | Address environmental conditions, remediation, resource use and longer-term exposure. | Deferred |
| 28 | Insurance, incidents, claims and business interruption | Prepare for incidents and follow coverage, claims, restoration and financial recovery. | Internal |

*Continuing investment choices and transitions*

| # | Area | Useful purpose | Stated use or timing |
|---|---|---|---|
| 29 | Continuing valuation, hold/reinvest/refinance/sell choices | Reassess alternatives as the investment, market and owner’s circumstances change. | Both |
| 30 | Distress, workouts, rescue and changes of control | Stabilize difficult situations and preserve responsibilities through intervention. | Deferred |
| 31 | Disposition, settlement and continuing post-exit obligations | Carry authorized sales through settlement and retain surviving rights and duties. | Both |
| 32 | Investor liquidity, ownership changes, succession and wind-down | Manage ownership transitions without abandoning remaining obligations. | Deferred |

*Connections to the wider firm*

| # | Area | Useful purpose | Stated use or timing |
|---|---|---|---|
| 33 | Client-firm purpose, governance, enterprise strategy and risk | Connect investment work to the firm’s wider direction and governance. | Deferred |
| 34 | People, organization, capacity, knowledge and succession | Maintain capable people, sufficient capacity and institutional continuity. | Deferred |
| 35 | Relationships, business development, communications and reputation | Connect asset-management work to important relationships and commitments. | Deferred |
| 36 | Data, documents, systems, security and responsible AI use | Maintain usable information, appropriate access and dependable systems. | Deferred |
| 37 | Deployment, service delivery, quality, coordination and improvement | Establish effective delivery, handoffs, corrections and improvement. | Deferred |
| 38 | Client-firm finance, administration, resources and professional support | Connect investment work to administrative resources and professional support. | Deferred |

These areas contain **171 accepted medium-level processes** and **277 granular workflow identities with differing review states**. They do not establish universal engagement entitlement or operating readiness. Areas 33–36 and 38 connect to General Firm Operations; area 37 connects to Firm Enablement. [Responsibility and process inventories](https://github.com/EnVeroAI/envero-company/tree/ff2ebe831df0a6c2fdbdde3b9c263e1da35d702a/operating-methods/asset-management/responsibility-levels).

Representative connected processes include investment selection through closing and ongoing ownership; condition findings through funded capital work and aftercare; incidents through restoration and financial recovery; and disposition through post-sale obligations. Their common methods preserve evidence, calculation meaning, agreement duties, authority, handoffs, failure handling and verification.

*Next potential focuses*

Refinancing and sale analysis and decisions are important potential next focuses, consistent with the earlier emphasis on areas 29 and 31 for both internal and outside use. The following examples connect those priorities and the previously identified operating and financial priorities into useful work. They do not establish a fixed release sequence or require every supporting area to be completed first.

| Potential focus | Connected work and useful result |
|---|---|
| Refinancing and continuing investment decisions | Combine monthly performance, forecasts, capital needs, debt terms, ownership objectives and partnership constraints to assess hold, reinvest, refinance and sell alternatives. Show the assumptions, available evidence and uncertainties that could change the recommendation. |
| Sale analysis, disposition and post-exit work | Compare sale with continued ownership or improvement; assess expected proceeds, costs, timing and ownership consequences using qualified inputs and specialist contributions where needed. If a sale is authorized, carry the selected responsibilities through preparation, execution, settlement, distributions and surviving obligations. |
| Asset improvement | Connect business planning, revenue and expense opportunities, capital selection and delivery to a supported recommendation and verification of the resulting performance. |
| Financial stewardship | Connect accounting integrity, cash and reserves, debt obligations and coordinated tax work to reliable reporting, funding decisions and continuing financial responsibilities. |

For area 29, the initial scope should name the investment decision it supports, alternatives to compare and required evidence. For area 31, it should identify the first useful responsibilities within sale analysis, execution and post-exit work. The team can select the appropriate depth without treating the entire area as one indivisible build.

Area 26 remains important for an external design-partner discussion. The applicable programmes, practitioner role, intended users and initial scope still need definition.

A suitable design partner could contribute programme knowledge, representative records, difficult cases and review of expected results. That contribution would help establish which methods are useful and how to qualify them; it does not imply that a partner is already secured. The earlier reference to “finance and managers” has not been converted into a particular staffing or partner commitment.

*How the section allocations were calculated*

The source model assumes eight MVP procedure-equivalents and 269 remaining entries. It assigns 177 entries three hours each, 72 entries twelve hours each and 20 specialist entries thirty hours each, producing **1,995 hours at $131.25/hour = $261,843.75 before reserve**.

For this section breakdown, the inventory’s remaining-entry counts are combined with the following hypothetical allocation of those three classes:

| Section | Entries | Assumed 3h / 12h / 30h mix | Hours |
|---|---:|---:|---:|
| Owner direction, investment strategy and ownership | 41 | 25 / 12 / 4 | 339 |
| Finding, buying and developing investments | 30 | 16 / 10 / 4 | 288 |
| Running and improving assets | 64 | 47 / 15 / 2 | 381 |
| Financial integrity, obligations and protection | 81 | 53 / 20 / 8 | 639 |
| Continuing investment choices and transitions | 20 | 13 / 5 / 2 | 159 |
| Connections to the wider firm | 33 | 23 / 10 / 0 | 189 |
| **Total** | **269** | **177 / 72 / 20** | **1,995** |

This allocation gives transaction and financial work more complex paths, assumes substantial reuse in recurring operations and relies on separate shared-platform and firm-method budgets for common capabilities. These are planning assumptions introduced for the breakdown; individual methods have not been classified or estimated this way. Displayed dollar amounts are independently rounded.

The principal limitations are:

- The eight-entry MVP credit is provisional. The inventory’s eight written procedures do not establish that the MVP completes those exact procedures, and the credit must not be deducted again.
- Area 26 contains 27 unreviewed housing entries, while the whole model assumes only 20 specialist implementations. That does not prove every housing entry needs a new specialist tool, but the reuse assumption requires scrutiny.
- Area 29 has only two remaining inventory identities. Its small count does not establish that investment valuation and decision support are easy or independently funded by this allocation.
- Areas 33–38 cover AM-specific connections to broader firm work. Shared capabilities and the broader collections must not be charged again here.
- These amounts concern the modeled remaining scope of each section, not the price of a first selected next-focus journey. Such a release needs defined outputs, dependencies and acceptance evidence.

Moving 30 entries from the three-hour class to the thirty-hour class would add approximately **$122,000 including the model’s 15% reserve**. The existing full-system reserve should not be applied twice.

**General Firm Operations** retains 12 responsibilities and 72 processes:

| Responsibility | Purpose |
|---|---|
| Purpose, strategy and governance | Establish direction and decision rights. |
| Market and customer understanding | Understand whom the firm serves and what they need. |
| Offers and the product/service portfolio | Maintain worthwhile, deliverable offers. |
| Relationships, commercial commitments and reputation | Build relationships and carry commercial promises. |
| Delivery of the firm’s own work | Turn commitments into accepted results. |
| People, organization and capacity | Maintain competence, roles and available capacity. |
| Company finance and administration | Maintain financial control and dependable administration. |
| Suppliers, partners and physical resources | Obtain and maintain necessary resources and outside support. |
| Legal duties, risk and professional support | Identify obligations, exposure and specialist needs. |
| Information, knowledge, technology and AI | Maintain trustworthy information and useful capabilities. |
| Quality, performance and improvement | Establish what works and correct deficiencies. |
| Continuity, growth, transition and exit | Preserve responsibilities through disruption and change. |

**Firm Enablement** retains 21 responsibilities and 75 processes, covering:

| Connected work | Responsibilities |
|---|---|
| Establish the engagement | Fit and promise; agreement-to-delivery handover; understanding the firm. |
| Establish the foundation | Access and knowledge rights; trustworthy evidence and calculations; expertise capture. |
| Develop useful methods | Method improvement; Studio requests; build choices. |
| Put capabilities into service | Qualification; deployment; continuing execution. |
| Sustain delivery | Capacity; recovery; support and retirement. |
| Preserve value and control | Value and charges; permitted reuse; usable exit. |
| Develop the service | Opportunity selection; adoption; investment in capabilities. |

These collections supply professional methods and continuing-service responsibilities. Their counts overlap with the platform and capability maps and must not be added together as a software feature count. Original service cards remain optional reference material rather than the governing structure.

<!-- approved-section-9:end -->

<!-- company-figure:87:start -->
<a id="company-autonomy"></a>

### Capability grows through separate, reviewable transitions

The intended progression runs from assisted production to qualified internal work, bounded delegated actions, autonomous service segments and connected work across company functions. Different responsibilities can reach different stages at different times.

```mermaid
flowchart TD
  assist["Assisted<br/>production"]
  internal["Qualified internal<br/>operation"]
  delegated["Bounded delegated<br/>execution"]
  segment["Autonomous<br/>service segments"]
  company["Cross-functional operation<br/>and selected judgment"]
  gate["Per-scope evidence and authority<br/>monitoring, revocation, recovery"]
  assist -->|"qualify scope"| internal
  internal -->|"grant bounded authority"| delegated
  delegated -->|"prove complete workflow"| segment
  segment -->|"qualify interactions"| company
  gate -.->|"applies"| internal
  gate -.->|"applies"| delegated
  gate -.->|"applies"| segment
  gate -.->|"applies"| company
  delegated -->|"revoke affected powers"| internal
```

Each transition needs evidence and actual authority, with monitoring, recovery and a way to withdraw affected permissions. This preserves the wider ambition without making later autonomy part of the first Monthly Review release or changing its current human release controls.

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/platform/architecture/envero-complete-company-ai-system/07-autonomy-future-capabilities-and-horizons.md#illustration--capability-grows-through-separate-reviewable-transitions) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/87-capability-grows-through-separate-reviewable-transitions.mmd) · [Visual reading route](#company-visual-route) · [Approved section 9](#product-section-9)
<!-- company-figure:87:end -->

<a id="vision-expansion"></a>

> Visual explanation from [EnVero Vision and Proposed Implementation](https://chatgpt.com/space/page_0b5ccfd3d7c881918b56dce37b361370), 30 November 2026. The expansion stages illustrate business relationships, not a mandatory build sequence or a committed calendar. The reviewed plan above retains the current priorities, including areas 29 and 31 and their stated scope.

<!-- vision-block:c517d596-1f8d-4f8b-89f5-581ead03bb8e:start -->
### Chapter 4 Expansion across responsibilities, firms and industries
<!-- vision-block:c517d596-1f8d-4f8b-89f5-581ead03bb8e:end -->

<!-- vision-block:7cf8664c-ae04-47ee-854e-5c5b75109d04:start -->
The main near-term business is asset management and CRE ownership. Wider practice expansion would build on that ownership service and its reusable foundation. These are business expansion stages, not Brad’s delivery phases or a committed calendar.
<!-- vision-block:7cf8664c-ae04-47ee-854e-5c5b75109d04:end -->

<!-- vision-block:4c76d16e-455f-44ff-a8db-6040e642d231:start -->
```mermaid
%%{init: {"flowchart": {"wrappingWidth": 260, "nodeSpacing": 30, "rankSpacing": 38}}}%%
flowchart TB
    subgraph core["Main focus  Asset management and CRE ownership"]
      A["Monthly review and report<br/>in Matthew's firm"]
      B["Deeper asset management<br/>and reliable follow through"]
      C["The AM service<br/>in other firms"]
      D["Broader multifamily<br/>owner responsibilities"]
      E["Adjacent CRE<br/>assets and ownership"]
      A -->|"Prove the first journey"| B
      B -->|"Adapt and prove reuse"| C
      C -->|"Add qualified responsibilities"| D
      D -->|"Adapt to asset differences"| E
    end
    subgraph later["Later expansion from the same foundation"]
      F["Related professional firms<br/>PM, construction and development"]
      G["Other professional practices<br/>and industries"]
      F -->|"Demonstrate transfer"| G
    end
    E -. "Extend when justified" .-> F
    classDef start fill:#164E47,color:#fff,stroke:#164E47;
    classDef ownership fill:#E7F3EA,color:#254B33,stroke:#6E967A;
    classDef future fill:#E9F2F5,color:#173E49,stroke:#6C929F;
    class A start;
    class B,C,D,E ownership;
    class F,G future;
```
<!-- vision-block:4c76d16e-455f-44ff-a8db-6040e642d231:end -->

<!-- vision-block:80f9bc8c-59f9-45b7-aca5-1971d101fc71:start -->
| Stage | Meaning of the expansion |
|---|---|
| Prove the first AM journey | Start with monthly financial review and a useful partner report in Matthew’s firm. |
| Deepen AM in the first firm | Establish reliable work, follow-through and an operating rhythm while extending useful ownership support. |
| Adapt to other AM firms | Introduce real differences in people, mandates, data, systems and expectations. Establish how much delivery is genuinely reusable. |
| Broaden multifamily ownership | Connect AM with investment strategy, acquisitions, capital planning, financing, investor and joint-venture responsibilities, risk and the wider ownership lifecycle. |
| Extend across adjacent CRE ownership | Adapt to different property and agreement types and their owner responsibilities. |
| Extend to related professional firms | Adapt the qualified foundation to property managers, contractors, construction advisers and developers, preserving their different roles and business models. |
| Enter broader practices and industries | Apply the proven common foundation where customer needs, professional methods and delivery economics support it. |
<!-- vision-block:80f9bc8c-59f9-45b7-aca5-1971d101fc71:end -->

<!-- vision-block:9792d214-3bea-4da6-bf21-05f66450ac5d:start -->
Expansion can happen along several dimensions within these stages. The service can deepen an existing responsibility, add another responsibility, cover more of an asset’s lifecycle, support another firm function or adapt to a different business model. Greater autonomy is a separate progression that depends on demonstrated competence and permission.
<!-- vision-block:9792d214-3bea-4da6-bf21-05f66450ac5d:end -->

<!-- vision-block:4492476e-f1a8-4932-ba13-9cee82205b48:start -->
A property’s history should remain useful through acquisition, operation, capital work, redevelopment, financing and sale. People and providers may change while obligations continue. This continuity is part of the long-term foundation.
<!-- vision-block:4492476e-f1a8-4932-ba13-9cee82205b48:end -->

<!-- vision-block:2e512a69-7c54-4595-8300-d6fa38480e9a:start -->
A second firm could serve as a design partner by exposing differences that Matthew’s own firm cannot reveal. That would help test transferability and onboarding effort. It would not by itself validate the whole market or every future industry.
<!-- vision-block:2e512a69-7c54-4595-8300-d6fa38480e9a:end -->

<!-- vision-block:12028e0c-3d3f-458f-99ac-13a8db6673fe:start -->
### The reusable foundation
<!-- vision-block:12028e0c-3d3f-458f-99ac-13a8db6673fe:end -->

<!-- vision-block:ad2e3896-04b9-4ab0-b060-c48174ed5ff7:start -->
| Layer | What could be reused | What remains specific |
|---|---|---|
| Common operating capabilities | Evidence handling, cases, tasks, approvals, permissions, calculations, history, monitoring and recovery | Deployment settings, access rights and actual records |
| Common work patterns | Investigation, review, decision, coordination, correction and verification | The purpose and requirements of the particular responsibility |
| Professional methods | Qualified AM, PM, construction, development or other practice methods where applicable | Different standards, agreements, jurisdictions and specialist judgments |
| Firm configuration | The structure for setting roles, thresholds, communication preferences and operating rules | Each firm’s actual choices and approved variations |
| Private operating context | The means of storing and retrieving relevant facts safely | Client data, agreements, decisions and confidential history |
<!-- vision-block:ad2e3896-04b9-4ab0-b060-c48174ed5ff7:end -->

<!-- vision-block:a261918c-6a72-422b-9d2a-461bb8c88bdd:start -->
Institutional quality means dependable calculations, traceable conclusions, controlled access, clear human authority, meaningful testing, recoverable failures and a system another qualified team can maintain. Those qualities belong in the foundation even when the first application is small.
<!-- vision-block:a261918c-6a72-422b-9d2a-461bb8c88bdd:end -->

<!-- vision-block:424f1e63-3cb5-4a4a-a9c3-096218f41aae:start -->
Reuse is an operating result to demonstrate. A second firm should show which parts transfer, which need configuration, which require a different professional method and which need new engineering. Shared improvements should be maintainable across deployments without overwriting legitimate local differences.
<!-- vision-block:424f1e63-3cb5-4a4a-a9c3-096218f41aae:end -->

[Back to reading choices](#choose-what-to-read) · [Product-plan contents](#product-map)


<a id="product-section-10"></a>

### 10. What remains uncertain—and the decisions that matter

[Product-plan contents](#product-map) · [Main reading choices](#choose-what-to-read)

<!-- approved-section-10:start -->
**10. What remains uncertain—and the decisions that matter**

The remaining work can be organized around dependable recurring operation and selective expansion.

*Before relying on recurring operation*

The aim is to demonstrate recurring performance, correction and recovery, clear operating ownership, adequate support and a workable delivery burden.

1. **Bind the first delivery to the current monthly methods.** Reconcile Brad’s assessed edition with later scoped company decisions, including whole-month screening, longer-period analysis, actual inputs and the partner-report template.
2. **Make acceptance reviewable.** Identify development records, freeze the independent evaluation cases and establish expected results without using already-studied examples as blind tests.
3. **Price continuing operation separately.** Establish actual cloud/model usage, technical support, professional review and service commitments before treating historical allowances as a dependable operating budget.
4. **Establish human capacity and practical value.** Identify professional reviewers, contributor availability, backup coverage and the full participation burden. Measure review, coordination, correction and support effort alongside the quality of the results.

*Before committing to broader expansion*

Use the results of earlier delivery to select additional responsibilities, revise cost assumptions and determine the relevant integrations, external offering and design-partner scope. Expansion should follow useful proof and practical need.

1. **Define the broader budget packages.** Name the integrations, calculators, shared records, supported user journeys and completion evidence within the platform and workspace allowances. Apply the same discipline to Discovery, Knowledge-to-Software, Studio, selected channels and the two pilots, with shared work counted once.
2. **Select the next connected responsibilities with the team.** Keep areas 29 and 31 early for internal and external use; identify the necessary supporting methods and the first useful outputs. Clarify the specialized-housing design-partner role and the initial external investment offering.

The team can prepare mappings, examples, estimates and operating evidence. Choices about which responsibilities to offer, how far to expand and which investment to make remain with Matthew and the relevant colleagues or client decision-makers.

Proof covers **professional quality, operating reliability, practical usefulness, economic usefulness and repeatability**. Findings must be sound, work must continue through real interruptions, people must be able to use the results, and the delivery effort must be reasonable for the value provided. Repeatability begins with another authorized person being able to continue the supported work; expansion to another firm requires evidence appropriate to that firm and assignment.

First-release acceptance should demonstrate:

| What needs proof | Relevant evidence |
|---|---|
| Financial meaning and coverage | Correct sources, periods, entities and definitions; important findings detected and missing evidence exposed. |
| Sound investigation | Checked calculations, competing explanations and supported conclusions, including justified no action. |
| Continuing responsibility | Ownership, waiting states, partial responses and unfinished duties retained through handoffs. |
| Authorized action and verified result | Actual authority observed; the effect established before retrying or closing the matter. |
| Correction and recovery | Changed evidence affects the right outputs; interrupted work resumes without duplication or abandoned obligations. |
| Practical usability and burden | Another authorized person can continue the work, with measured review, rework and support requirements. |
| Economic usefulness | Measured delivery cost and remaining human effort considered alongside supported financial, operating and client benefits, using the value framework in Section 8. |

The evidence should inform whether to continue the supported work, correct weaknesses, focus a particular release more narrowly or expand it. A promising demonstration alone does not establish all five forms of proof. Deferred capabilities remain visible with the reason for deferral and the condition for reconsidering them.

Time released is not automatically cash saved. An accounting correction is not necessarily cash recovered. The record should distinguish the outcome, its baseline and EnVero’s contribution, including contributions from other people and market conditions, without counting the same benefit twice.

An external design partner would contribute relevant records, practitioner knowledge and feedback on useful work. Their access, participation, support, acceptance and commercial arrangements remain to be agreed. Internal success would not alone establish external willingness to pay, and two pilots would not qualify the complete platform.

There is also a source-status inconsistency worth preserving: an older adviser-package table calls eight procedures accepted, while its later reading instructions identify them as proposed. Current company approvals govern at their exact scope; filenames and copied-package labels do not settle acceptance.

No further decision about **Monthly Review first** or the approved whole-company outline is needed to resolve those implementation details.

*Review basis:* This draft uses the verified company edition, adviser package, Brad’s original assessment and supplied meeting transcript, the historical technical-assessment chat and the December 3 planning record. The section allocation was checked against the original cost model; it remains hypothetical. Workbook formulas and software operation were not retested. No sources were changed, documents published, workflows executed or paused programme work resumed.<!-- approved-section-10:end -->
