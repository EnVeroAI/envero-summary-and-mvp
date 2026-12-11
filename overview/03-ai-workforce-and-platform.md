# 3. The AI workforce and shared platform

**Chapter 3 of 10 · The company and first application**

**[Continue → 4. What users experience](04-working-experience.md)**

[← Previous: 2. The Company Brain: what it provides](02-company-brain.md) · [Reading home](../README.md)
<a id="product-section-3"></a>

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

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/4-firm-enablement/01-continuing-service-through-a-managed-ai-workforce.md#fe-complete-service) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/12-continuing-service-through-a-managed-ai-workforce.mmd) · [Visual reading route](../visual-guide/README.md#company-visual-route) · [Approved section 3](#product-section-3)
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

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/platform/architecture/envero-complete-company-ai-system/04-orchestration-data-and-the-company-brain.md#illustration--how-one-case-coordinates-many-kinds-of-work) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/81-how-one-case-coordinates-many-kinds-of-work.mmd) · [Visual reading route](../visual-guide/README.md#company-visual-route) · [Approved section 3](#product-section-3)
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

---

**Chapter 3 of 10 · The company and first application**

**[Continue → 4. What users experience](04-working-experience.md)**

[← Previous: 2. The Company Brain: what it provides](02-company-brain.md) · [Reading home](../README.md)
