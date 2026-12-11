# 1. What EnVero does and how the parts connect

**Chapter 1 of 10 · The company and first application**

**[Continue → 2. The Company Brain: what it provides](02-company-brain.md)**

[← Previous: Opening](README.md) · [Reading home](../README.md)
<a id="product-section-1"></a>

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

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/1-business-and-service-model/01-company-purpose-and-connected-picture.md#whole-business) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/08-how-the-whole-company-fits-together.mmd) · [Visual reading route](../visual-guide/README.md#company-visual-route) · [Approved section 1](#product-section-1)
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

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/5-discovery-and-workflow-studio/01-begin-with-the-firm-and-its-actual-needs.md#one-continuous-journey-from-an-unclear-need-to-useful-work) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/13-from-a-client-need-to-continuing-work.mmd) · [Visual reading route](../visual-guide/README.md#company-visual-route) · [Approved section 1](#product-section-1)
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

---

**Chapter 1 of 10 · The company and first application**

**[Continue → 2. The Company Brain: what it provides](02-company-brain.md)**

[← Previous: Opening](README.md) · [Reading home](../README.md)
