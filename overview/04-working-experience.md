# 4. What users experience

**Chapter 4 of 10 · The company and first application**

**[Continue → 5. Monthly Review first: the repository’s minimum viable product](05-monthly-review-first.md)**

[← Previous: 3. The AI workforce and shared platform](03-ai-workforce-and-platform.md) · [Reading home](../README.md)
<a id="product-section-4"></a>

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

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/8-operating-platform-and-workspace/05-qualification-connected-journeys-and-detailed-sources-frame.md#workspace-journey-checks) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/26-the-workspace-from-request-to-follow-through.mmd) · [Visual reading route](../visual-guide/README.md#company-visual-route) · [Approved section 4](#product-section-4)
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

[Company source and context](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/8-operating-platform-and-workspace/05-qualification-connected-journeys-and-detailed-sources-frame.md#workspace-journey-checks) · [Original Mermaid](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/handbook/diagrams/27-adapting-a-method-through-the-workspace.mmd) · [Visual reading route](../visual-guide/README.md#company-visual-route) · [Approved section 4](#product-section-4)
<!-- company-figure:27:end -->

---

**Chapter 4 of 10 · The company and first application**

**[Continue → 5. Monthly Review first: the repository’s minimum viable product](05-monthly-review-first.md)**

[← Previous: 3. The AI workforce and shared platform](03-ai-workforce-and-platform.md) · [Reading home](../README.md)
