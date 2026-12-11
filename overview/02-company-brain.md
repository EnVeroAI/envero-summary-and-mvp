# 2. The Company Brain: what it provides

**Chapter 2 of 10 · The company and first application**

**[Continue → 3. The AI workforce and shared platform](03-ai-workforce-and-platform.md)**

[← Previous: 1. What EnVero does and how the parts connect](01-company-and-services.md) · [Reading home](../README.md)
<a id="product-section-2"></a>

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

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/platform/architecture/envero-complete-company-ai-system/04-orchestration-data-and-the-company-brain.md#illustration--principal-relationships-in-the-company-brain) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/83-principal-relationships-in-the-company-brain.mmd) · [Visual reading route](../visual-guide/README.md#company-visual-route) · [Approved section 2](#product-section-2)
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

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/platform/architecture/envero-complete-company-ai-system/05-decisions-results-and-learning.md#illustration--decisions-and-results-produce-candidates-for-learning) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/85-decisions-and-results-produce-candidates-for-learning.mmd) · [Visual reading route](../visual-guide/README.md#company-visual-route) · [Approved section 2](#product-section-2)
<!-- company-figure:85:end -->

---

**Chapter 2 of 10 · The company and first application**

**[Continue → 3. The AI workforce and shared platform](03-ai-workforce-and-platform.md)**

[← Previous: 1. What EnVero does and how the parts connect](01-company-and-services.md) · [Reading home](../README.md)
