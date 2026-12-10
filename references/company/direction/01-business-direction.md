[Return to Monthly Review](../../../README.md)

> Reading copy of the company source. Its scope and status remain unchanged.

# EnVero — business direction

> **Source document**\
> **What it is for:** Set out and own EnVero's business direction: what the company is, its offers, clients, commercial direction, people, priorities and future opportunities.\
> **Status:** Reference; updated 21 November 2026. It records direction, not implementation; open design choices remain open.\
> **Part of:** [Company](https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/README.md)

This document sets out, and owns, EnVero's business direction: what the company is, the stages of the business, the offer names and the order the offers reach the market, who the clients are, the commercial direction, the people and delegations inside EnVero, development priorities and future opportunities. It is written for anyone who needs the company's current direction: a newcomer, a consultant, an expert checking a rule, or an AI agent starting a task. Detailed services and their execution belong to the service workstream. It records direction: it is not evidence that anything has been implemented. Open design choices in this document remain open.

**The main points**

- The problem EnVero answers, and EnVero's answer to it, as Matthew approved on 20 November 2026: see [the problem EnVero answers](01-business-direction.md#the-problem-envero-answers).
- EnVero is an asset management firm, and it is becoming a service firm built around its own AI workforce. The system is designed and not yet built.
- EnVero is its own first client. It builds the system first on its own asset-management work, so that it is tested there before other clients rely on it. Clients do not need to wait for that: Full Asset Management is offered now.
- The first build is the operating system, with the focus on asset management, and it goes along with the monthly minimum viable product: see [the first build](01-business-direction.md#first-build).
- EnVero sells a service. The benefit of its software is included in the service and never sold separately.
- The service develops in three stages: asset management services now, Firm Enablement for a firm's core work next, general firm operations later. The three offers are Full Asset Management, Select Asset Management and Firm Enablement, brought to market in that order. How a prospect may start is undecided; Full Asset Management is still what EnVero pursues first.
- Pricing is undecided. Onboarding terms and the exceptions to monthly cancellation are still to be decided.

**What this document does not cover, and where to find it**

- What each offer includes, how client staff and property managers take part, and what needs a new scope: [Service Model and Offerings](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/services/envero-service-model-and-offerings.md>).
- How value is shown and what counts as evidence: [Value Creation](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/direction/02-value-creation.md>).
- How AI does the work: [AI Direction](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/direction/05-ai-direction.md>). Authority between people and AI, and how AI's authority widens: [Company Operating Principles](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/how-the-company-runs/03-company-operating-principles.md>).
- Reusable role definitions: [Organization & Responsibilities](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/how-the-company-runs/organization-and-responsibilities.md>).
- How to talk to clients: the [client messaging direction](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/services/04-client-messaging.md>).
- What is built today: the "Where things stand today" table in [Explaining EnVero](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/client-materials/explaining-envero.md>).
- Why EnVero exists: the [complete first-principles discussion](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/direction/envero-first-principles-and-service-purpose.md>).

## Contents

1. [Identity and purpose](01-business-direction.md#identity-and-purpose)
   - [The problem EnVero answers](01-business-direction.md#the-problem-envero-answers)
   - [The first build](01-business-direction.md#first-build)
2. [The order offers reach the market](01-business-direction.md#the-order-offers-reach-the-market)
3. [Offer architecture](01-business-direction.md#offer-architecture)
4. [Customers and geographic sequence](01-business-direction.md#customers-and-geographic-sequence)
5. [Acquiring clients](01-business-direction.md#acquiring-clients)
6. [Simple assistance alongside existing property systems](01-business-direction.md#simple-assistance-alongside-existing-property-systems)
7. [Commercial direction and economics](01-business-direction.md#commercial-direction-and-economics)
8. [Strategic advantage we intend to earn](01-business-direction.md#strategic-advantage-we-intend-to-earn)
9. [Current owner-value priorities](01-business-direction.md#current-owner-value-priorities)
10. [Company organization](01-business-direction.md#company-organization)
11. [Evidence for growing or revising the business](01-business-direction.md#evidence-for-growing-or-revising-the-business)
12. [Development priorities](01-business-direction.md#development-priorities)
13. [Focus and future opportunities](01-business-direction.md#focus-and-future-opportunities)
14. [First principles and service purpose](01-business-direction.md#first-principles-and-service-purpose)
15. [Decisions behind this document](01-business-direction.md#decisions-behind-this-document)

## Identity and purpose

### The problem EnVero answers

On 20 November 2026 Matthew was shown the statement below, under the title "The problem EnVero answers, as I would put it to an investor", and approved it: "This is all spot on. This needs to be an important piece of our messaging and in our company documents. And I want this in our opening README. And I also want it placed in our appropriate documents throughout the repository, in the company repository." Later that day he said how it is to be shown: "I want this displayed exactly how it was presented originally." and "I like the pitch wording for this. Let's stick with the pitch wording." It is therefore kept word for word, from the one-sentence problem through the four reasons. It was drafted for him, as his argument, from this repository and what he had said, and it is addressed to him: "your direction" in the third reason is Matthew's direction. This document owns the statement. Other documents quote it or link here.

> **The problem, in one sentence:**
>
> > Firms that run on professional judgment, starting with real estate, lose most of their value in the work around the judgment, and adding AI tools does not fix that.
>
> **The longer version:**
>
> - **A small number of experienced people carry too much.** They are supposed to decide. They spend most of their time reading, checking, chasing and reconstructing what happened.
> - **The firm's know-how lives in their heads.** It leaves when they do, and it cannot be applied to every property every month.
> - **Work falls between parties.** An owner, a property manager, a lender and a vendor each have their own system. Nobody owns the matter from first sign to checked result. "We asked" gets counted as "it was done".
> - **AI tools have not changed this.** They make one person faster at one task. Someone still has to check the answer, connect it to everything else and follow it through. Firms end up with more drafts and the same amount of chasing.
> - **Software alone has not either.** Systems of record store what happened. They do not act on it.
>
> **What EnVero is, against that problem:**
>
> > A service firm built on its own AI operating system. It takes responsibility for the work, carries each matter to a checked result, and applies the firm's own tested methods. Its AI earns wider authority as it proves itself, on EnVero's own portfolio first.
>
> **Why this is a strong answer to the problem:**
>
> 1. **It sells an outcome.** The client hires a service and gets the benefit of the system, with nothing to run.
> 2. **It is proven on EnVero's own properties first.** That means a real operator with real data, not a product looking for a use.
> 3. **It compounds.** Every decision and outcome improves the methods, and your direction is for agents to carry that improvement themselves.
> 4. **It extends beyond real estate.** The same route from expertise to tested capability applies to any firm that runs on judgment. That is Firm Enablement.

#### Where this stands today

The statement above is kept exactly as approved, in the wording of a pitch. Read it with these facts beside it. They change none of its words.

- **"Built on its own AI operating system" and "is proven".** The system is designed and not yet built. It will be built and proven on EnVero's own portfolio first, as [EnVero is its own first client](01-business-direction.md#envero-is-its-own-first-client) says, and there are no results to show yet. Status is kept current in the "Where things stand today" table in [Explaining EnVero](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/client-materials/explaining-envero.md#where-things-stand-today-keep-this-current>).
- **"The firm's own tested methods".** The methods are EnVero's own, written for asset management. They are written and not yet tested in operation.
- **"Lose most of their value".** No measurement stands behind "most". It is the wording Matthew approved, not a measured figure. [Value Creation](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/direction/02-value-creation.md#how-to-demonstrate-the-improvement>) sets the evidence needed before any figure is claimed.
- **"It sells an outcome".** The client hires a service and a result, not software. This is not a guarantee of any outcome: [Client Messaging](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/services/04-client-messaging.md#what-we-do-not-claim>) bars implying guaranteed outcomes.
- **"Agents to carry that improvement themselves".** This is a direction. At present agents suggest changes and a person approves them. Matthew said on 20 November 2026: "They should make suggestions and I would approve. And then for other firms for firm enablement, they would have somebody who approves." The [two safeguards on the system changing itself](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/direction/05-ai-direction.md#two-safeguards-on-the-system-changing-itself>) still apply.
- **"Operating system" with clients.** The words may be used with clients, and EnVero still leads with the service. On 21 November 2026 Matthew was asked: "May "operating system" be used with ordinary clients, or only internally and with technical readers?" He answered: "Operating system's fine." On 20 November 2026 he had said: "It's a combination. We are service first, but also when you use us, you get or can get the advantage of using our operating system if you choose that route." [Client Messaging](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/services/04-client-messaging.md#what-to-lead-with>) sets how the problem is put to clients.
- **"Any firm that runs on judgment".** Carrying the approach beyond real estate is future direction, under the conditions in [Focus and future opportunities](01-business-direction.md#focus-and-future-opportunities). Firm Enablement is not offered yet.

### What EnVero is

The approved statement of what EnVero is (owner direction, 19 November 2026; portfolio figure updated with his approval on 20 November 2026):

> EnVero is an asset management firm, and it is becoming a service firm built around its own AI workforce. We have designed that workforce and will run it first on our own asset-management work, ten properties and 2,025 units, and then for other firms. Clients tell us what they want done. We do the work, follow it through and show the result. We carry the day-to-day responsibilities so the client's people can work at the edge of their business: the decisions, the judgment and the relationships that create value. We will operate, maintain and repair the system underneath, so the client never has to manage the automation.

The company description from Matthew's review of 21 October 2026 describes the asset-management business this workforce serves first. It is quoted as approved; Matthew added on 20 November 2026 that standalone commercial buildings could be covered as well, as the next paragraph says:

> EnVero provides owner-side asset management for multifamily properties and portfolios, including mixed-use properties and commercial space tied to multifamily. We combine institutional knowledge, experienced judgment, analysis, oversight and coordinated execution to improve investment stewardship and owner outcomes within the agreed mandate.

**Current operating focus.** The current operating focus is the one in that description. Matthew said on 20 November 2026: "sure, we could cover standalone commercial buildings as well". Multifamily remains the main focus. The work connects an owner's investment objectives to property and portfolio performance through analysis, judgment, oversight, decisions and follow-through. Full asset management is the lead positioning. The Service Lead reconciles how this property focus affects service area SV-16 (commercial and mixed-use lease oversight), without inferring new task or cadence decisions.

**Applying the best available intelligence.** EnVero takes responsibility for applying the best available intelligence to the client's actual circumstances within its agreed mandate. That includes relevant evidence, institutional knowledge, experienced judgment, suitable technology and appropriate professional expertise. This is an operating standard, not a mandatory headline or a claim of proven superiority.

<a id="property-managers-and-envero"></a>

**Property managers and EnVero.** EnVero does no property-management work. In Matthew's words: "we do not do property managed work. That is not part of our picture." EnVero sets out what the owner needs from the property manager and follows it through. Property managers continue their contracted daily operations. EnVero supplies the owner's asset-management perspective and accountability within each agreed mandate. [Value Creation](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/direction/02-value-creation.md>) explains how the work is intended to benefit the client.

**Purpose.** EnVero helps property owners achieve their investment objectives through dependable stewardship, informed decisions and accountable execution, with less avoidable burden on the owner. See [First principles and service purpose](01-business-direction.md#first-principles-and-service-purpose).

### EnVero is its own first client

The units EnVero manages are Matthew's own portfolio: ten properties with 2,025 units, plus commercial space. EnVero is its own first client: the system is built and proven there first, so that it is tested on EnVero's own properties before other clients rely on it. Clients do not need to wait for that. Approved client wording of 20 November 2026: "You don't need to wait for that to work with us: Full Asset Management is offered now."

**Current order of effort.** Build the system first, on EnVero's own asset-management work, before other clients rely on it. This does not hold back Full Asset Management, which is offered to clients now. Client explanations continue to lead with the work the client receives. The system is designed and not yet built. This order of effort does not claim an operating product, change any service scope, or change the commercial sequence that applies when additional work is taken on.

<a id="first-build"></a>

### The first build

The first build is the operating system, with the focus on asset management, and it goes along with the monthly minimum viable product. The current order of effort above already says that the system is built first on EnVero's own asset-management work. This statement rests on what Matthew said on 20 and 21 November 2026, and it says no more than his words do. Where a message falls near midnight, the date given here is the date by the UTC clock (Coordinated Universal Time): the words quoted in the second point below were sent at 04:41 and 04:43 UTC on 21 November 2026, and those in the third point at 13:28 UTC that day.

- On 20 November 2026 he was asked: "Is "the first build is the general operating system" your current direction?" He answered: "yes, I would think so. To go along with the monthly MVP, yes." (MVP stands for minimum viable product.) The sentence he was asked about was first written on 19 November 2026, in a draft of this document that was not merged; this statement rests on his answer, not on that draft.
- On 21 November 2026, speaking about the technical adviser's work, he said: "the goal is to come up with our MVP, the operating system, really focus and hone in on asset management". In the same sentence he went on to name later priorities. He was then asked whether that order was "the build order for the first build only, with the business stages in Business Direction unchanged" or "a change to the business order itself, so Business Direction should be updated to match". He answered that "the last bit of that prompt" was "just for the advisor's information on later priorities, so he knows that the asset management and the operating system is what's important. And don't worry about the business direction." The later priorities are therefore not recorded in this document, and no order in it changes.
- Later on 21 November 2026, without being asked, he wrote about "the what to build first": "We've kind of updated what I'm wanting for the MVP potentially, kind of more of a operating system, the monthly reports that I've kind of ran on my own previously. Things, things of that nature that we've changed and been updating in the yeah, in the company repo, things like that, and kind of the problem that we're solving, I guess, was really what I was talking about."

On what the monthly part covers, Matthew's words are those of 21 November 2026 quoted above: "the monthly reports that I've kind of ran on my own previously", with "potentially" before them and "Things, things of that nature" after them. He did not use the words "the monthly MVP" in that message. Earlier the same day, straight after saying "This is for the cost that the technical advisor thinks it is going to be.", he said: "Also to include a monthly report and the MVP." He has not said which reports these are, what they contain, or what else belongs with them. The nearest thing these documents already record is the monthly financial review described under [The first usable asset-management release](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/direction/05-ai-direction.md#the-first-usable-asset-management-release>) in AI Direction; treating his monthly reports and that review as the same is a reading, not his words. He has also not said which parts make up the operating system, in what order the operating system and the monthly reports are built, or how either is to be scoped or estimated. This statement selects no supplier, architecture or runtime, approves no spending or build go-ahead, and changes no service scope. The bounded build proposal, accountable people and spending envelope remain the open decision recorded in [Knowledge-to-Software](<../../operating-methods/knowledge-to-software-and-studio/envero-knowledge-to-software-and-build-readiness.md#transferred-open-work>) (D03).

### Service first, with AI at the core

EnVero sells a service and intends to be bought from a client's service budget, not its software budget. Explain the company in three layers, in this order:

1. **What the client buys: a service.** EnVero takes on named responsibilities and carries them to a result.
2. **How EnVero delivers it: an AI workforce** that EnVero runs, with its people.
3. **What comes with it: the benefit of EnVero's software**, included in the service and never sold separately. The client's employees can use it in their own work. It is designed to raise the output, quality and value of each employee, so that the firm's output and value can grow well beyond what its headcount would otherwise allow.

In practice:

- Lead with the responsibility and the result. AI comes next, as how EnVero delivers and why the work can go that deep.
- Scope and price the engagement as a service: responsibilities and a recurring fee. The pricing basis is undecided for the time being.
- Use service words in client material: service, engagement, responsibilities, our team. Avoid platform, product, subscription and tool there.
- Say the software is included. Do not present it as something the client buys or runs.
- Meet service expectations: a named accountable person and clear responsibility for the work.

**How to explain EnVero to a client.** Lead with the responsibility EnVero takes on and the result. Then explain it through the quality, depth, analysis, insight, supervision and owner control EnVero aims to provide, and substantiate its value through quantitative and qualitative owner improvements. AI follows, as how EnVero delivers: it remains central to delivery, but it is not the lead customer benefit. The [client messaging direction](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/services/04-client-messaging.md>) owns this emphasis and the explanation of EnVero's role drawn from the central reference on positioning in the AI era.

**Internal focus.** Internally we are clear about what this is: an AI workforce. We focus it first on asset management and commercial real estate services. For each firm we serve after that, we learn its needs, its workflows and its expertise, build a workforce around them, and make that firm as strong and as AI native as it can be.

**Software is part of how EnVero delivers, not a current separate business.** AI and software sit at the center of how EnVero delivers its services. Software and related capabilities are developed and evaluated as parts of EnVero. The broader direction does not establish a current software-subscription business or a qualified offer in every industry.

### How to describe what exists today

- Use the present tense for the service and the firm.
- Describe the system as designed and not yet built, never as operating or being built.
- A first increment of a financial dashboard exists, as the [Complete Company AI System](<../../platform/architecture/envero-complete-company-ai-system.md>) records, and is not in use.
- Status is kept current in one place, the "Where things stand today" table in [Explaining EnVero](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/client-materials/explaining-envero.md>), and anyone who asks what is built gets that answer.
- EnVero sells services; a benefit of the service is that the client's employees can use EnVero's software. Earlier recorded possibilities such as standalone software or licensing remain recorded as possibilities and are not current offers.
- Where pricing candidates mention volume, adoption or usage, describe it as delivered work or covered scope, not software use.

### The three stages of the business

Two terms are used consistently:

- **Core work** is the specialty service a firm provides to its own clients. For EnVero that is asset management.
- **General firm operations** are the standard departments most businesses share, such as finance, staffing, sales and administration.

EnVero's service develops in three stages:

1. **Asset management services.** Full Asset Management is offered now. Select Asset Management is not currently available (see [when Select Asset Management becomes available](01-business-direction.md#when-select-asset-management-becomes-available)). This is the current business.
2. **Firm Enablement for a firm's core work.** Firm Enablement first serves a firm's core professional work: the specialty service that firm provides to its own clients, as asset management is for EnVero. EnVero learns the firm's needs, workflows and domain expertise and builds and runs the workforce around them, in real estate first. This sets the first focus; it does not withdraw the recorded longer-term scope of Firm Enablement.
3. **General firm operations.** A later step, proven on EnVero itself before it is offered to a client. EnVero uses its firm-operations methods to run itself and develops that capability over time. It is not a current client offer, and client material does not present it as one. EnVero's own internal operations are where general firm operations are developed and proven.

**Working rule** (confirmed by Matthew): support that is part of delivering the core work, such as billing for that work or reporting on it, belongs with the core work; a standalone department belongs to stage 3. Client bookkeeping and ownership accounting are a separate assignment: EnVero can provide them today through its people, and they are not yet delivered through the AI workforce. Documents that list firm functions should show where each sits in the three groups below.

**How the service is organised.** Three groups answer three different questions. Stages apply only to the first.

A. What a client can hire EnVero for:

| Stage | The service | Example |
|---|---|---|
| 1, now | Asset management: Full Asset Management now, Select Asset Management once EnVero has a working AI platform and insight into its real capabilities | Service delivery and asset-management leadership, including portfolio analysis and reporting, property-manager follow-up and owner reporting |
| 2, next | A firm's core work, in real estate first | The specialty that firm provides to its own clients |
| 3, later | General firm operations | Finance and administration, people and staffing, growth and sales, leadership support |

B. How EnVero does it for every client, at every stage and never sold separately:

| Step | What it is |
|---|---|
| Discovery | EnVero learns the firm: its responsibilities, people, systems and how the work really gets done |
| Knowledge capture | EnVero records how the firm's experts make their judgment calls |
| Workflow Studio | EnVero writes the method down, shows it back, and the firm corrects it |
| Knowledge-to-Software | EnVero turns an accepted method into a tested capability |
| Deployment | EnVero connects to the firm's information and sets the service up |
| Running and improving | EnVero does the work, checks quality and keeps the firm's knowledge current |

C. What EnVero runs behind the service, which a client never buys: product and platform, AI and software engineering, and security and access.

### Offer names

The three offers are **Full Asset Management**, **Select Asset Management** and **Firm Enablement**.

- **Select Asset Management** is the client-facing name for the defined-work offer. Count it as one offer: earlier names for the same relationship are not separate offers.
- **Firm Enablement** keeps its name. It is described as an ongoing service delivered by an AI workforce that EnVero runs. An offer name should name the service. The lower-case word "integrated" may still describe the service. The description "a managed AI workforce" stays, as does the 13 November chapter title that uses it.
- **Workflow Studio**, **Super Assistant** and **Self-Implementing Deployment** keep their names.
- **Company Brain** is the single name for that capability, with Firm World Model kept as a technical description.
- **General Firm Operations** is the name of the subject.

Dated records, retained evidence, interview answers and the service cards keep the wording they were written in. The [term list](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/records/reviews/repository/wording-and-names-2026-11-19/TERM-LIST.md>) is the single working record for the rename, and maps the earlier names to the current ones.

**Applying the 19 November direction to documents.** Keep the recorded meaning. A passage may gain the new direction beside it, or be rewritten where that reads better, provided the original message remains. Only superseded wording is replaced.

<a id="full-am-and-agentic-delivery-sequence"></a>

## The order offers reach the market

The [three stages](01-business-direction.md#the-three-stages-of-the-business) give the order of the business: asset management services now, Firm Enablement for a firm's core work next, and general firm operations later. The commercial rollout sits inside them: Full Asset Management, then Select Asset Management, then Firm Enablement. Full Asset Management and Select Asset Management are stage 1, and Firm Enablement begins at stage 2. The 19 November 2026 direction does not change this rollout order.

EnVero leads commercially with asset-management work and responsibility; Full Asset Management and Select Asset Management serve that purpose within their respective mandates. Alongside this foundation, EnVero develops Firm Enablement as a continuing service that first serves a firm's core professional work, helping firms carry agreed responsibilities through a qualified human–AI workforce: an AI workforce that EnVero runs, with its people.

**How a prospect may start.** These are three buying relationships, not a mandatory progression for each customer. How a prospect may start is undecided. Full Asset Management is still what EnVero pursues first.

<a id="when-select-asset-management-becomes-available"></a>

**When Select Asset Management becomes available.** Select Asset Management is not currently available. Matthew said on 20 November 2026: "Select asset management will become available once we have more of a working AI platform and have insight to what our real capabilities are." Matthew has also stated a leaning, which is not a settled rule: Select Asset Management would be a specific body of work that EnVero defines ahead of time, with little or no client choice, and its contents would be known after the AI programme has run for some time.

**Developed in parallel.** The intended Select Asset Management and Firm Enablement capabilities are both developed in parallel with the earlier business (see [Focus and future opportunities](01-business-direction.md#focus-and-future-opportunities)). For Firm Enablement: actively develop, implement, test and refine Firm Enablement in parallel with establishing and gaining the earlier business, using EnVero's own delivery for useful testing and reuse. Its complete product is not a prerequisite for initial Full Asset Management. Select Asset Management and Firm Enablement remain prominent intended offerings.

**Development is not launch.** Development and eligibility for commercial launch are separate. Select Asset Management's availability is set out [above](01-business-direction.md#when-select-asset-management-becomes-available); Firm Enablement still needs a separately established launch decision. This direction sets no launch date, certifies no availability, and bypasses no applicable requirement on sources, selected service cards, authority, qualification or release. [Service Model and Offerings](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/services/envero-service-model-and-offerings.md>) owns the boundaries between offers. The [Staff Workspace](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/platform/workspace-and-assistant/envero-staff-workspace-and-human-ai-operations.md>) document and the [deployment vision](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/platform/deployment/envero-self-implementing-deployment-vision.md>) own the Workflow Studio and implementation experience. The programme plan keeps programme sequencing, and existing owners keep the status of their work.

**Acquisitions.** Matthew said on 20 November 2026: "We are likely going to build out the acquisitions very shortly, and maybe in parallel with asset management." Where acquisitions sit today in client work is set out under [Customers and geographic sequence](01-business-direction.md#customers-and-geographic-sequence).

**Other expansion options**, adjacent practices and standalone ways to start are covered under [Focus and future opportunities](01-business-direction.md#focus-and-future-opportunities).


<a id="collaboration-within-the-purchased-responsibility"></a>

## Offer architecture

[Service Model and Offerings](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/services/envero-service-model-and-offerings.md>) owns the complete owner-approved explanation of the offers, with the comparison, boundary examples and worked examples. This section gives a summary and the scope conditions this document keeps.

EnVero sells continuing work and responsibility, supported by AI, software, institutional knowledge and appropriate human participation. Customers delegate a defined body of work, engage ongoing enablement across agreed functions, or delegate asset-management leadership. EnVero operates and maintains the underlying service and handles delivery and recovery; the customer does not administer agents or supervise every execution step.

| Offer | What the customer asks | What EnVero takes on |
|---|---|---|
| Select Asset Management | "Handle this body of work for us." | A purchased body of work under the client's leadership: agreed recurring analysis, investigation and follow-through. Necessary employee collaboration and included employee requests belong in the assignment; broader delegated work is what defines Firm Enablement. |
| Firm Enablement | "Bring this capability into how our people work." | A connected operating capability in authorized employees' everyday work across agreed functions, first for the firm's core work: carrying out employee-delegated work, with conversational access and shared context, and maintaining, recovering and continually improving the agreed service. |
| Full Asset Management | "Lead these asset-management responsibilities for us." | Leading the agreed asset-management responsibilities: analysis, judgment, priorities, coordination and intervention. The owner keeps its reserved decisions, and the property manager its contracted operations. |

Select Asset Management is bounded by the responsibility purchased, not by a calendar: it may respond to included emails, questions, changed evidence and other authorized events. Firm Enablement extends employee-initiated delegation across agreed functions; its recorded longer-term scope across those functions is not withdrawn, and this applies wherever this section describes Firm Enablement. Full Asset Management adds delegated asset-management leadership, and can use the same strong capabilities as Firm Enablement.

Select Asset Management and Firm Enablement are two depths of a service EnVero operates; Full Asset Management changes who holds leadership responsibility. Participant count, software access and integration depth alone do not distinguish the offers; [how to tell which offer fits](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/services/envero-service-model-and-offerings.md#how-to-tell-which-offer-fits-a-customers-request>) is in Service Model and Offerings. Both Select Asset Management and Firm Enablement can serve real-estate firms within actual market scope.

**Further points (Service Model owns the full explanation).** Firm Enablement is a recurring service: EnVero understands the firm, helps uncover needs it has not recognized, carries out the agreed detailed tasks and continually maintains and improves how that work is delivered, with Workflow Studio and Knowledge-to-Software as means of providing it. A one-time software sale or a build-and-handover engagement is not the intended model; recurring revenue is earned through continuing usefulness and delivery responsibility, and a setup fee or separately scoped development fee may support that relationship.

For every offer, within the purchased responsibility, EnVero should coordinate with the people who hold context and decisions, so one client employee does not have to relay and manage every step; keep the service useful when only some people take part, with access suited to each role, and with scheduled or incoming work within the assignment. Include necessary collaborators, and assess expansion by the responsibility, functions, portfolio coverage and workload actually added. The intended reduction in coordination burden requires evidence, and existing exact entitlements, launch conditions and pricing decisions keep their scope. Employee access strengthens the service. An employee can ask EnVero to investigate an expense increase, check supporting invoices, obtain an explanation from the property manager and return with a recommendation. Authorized participants share the same case and history. Conversation, relevant dashboards, decisions and checked outcomes are the intended experience.

**Existing inclusions and exclusions still apply**, as [Service Model and Offerings](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/services/envero-service-model-and-offerings.md#what-is-included-and-what-needs-a-new-scope>) sets out.

<a id="included-clarification-and-client-access"></a>

### Included clarification and client access

What stays included, the agreed channel with named accountability and backup, and when additional work needs its own scope are set out in [Service Model and Offerings](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/services/envero-service-model-and-offerings.md#included-clarification-and-client-access>).

### Onboarding foundation

Onboarding establishes a thorough understanding of the owner, the property and the current property-management practices, agrees the applicable responsibilities and establishes evidenced starting baselines. Keep observed starting conditions separate from targets, and preserve the owner's authority and EnVero's independent findings. The reusable onboarding playbook and template, the detailed task expectations and the completion requirements belong to the service workstream. Onboarding terms, including how onboarding is paid for, are still to be decided (see [onboarding and cancellation](01-business-direction.md#onboarding-and-cancellation)); EnVero's own role in implementation is set out under [product-owned implementation](01-business-direction.md#product-owned-implementation).

<a id="product-owned-implementation--owner-direction-4-november-2026"></a>

### Product-owned implementation

A central requirement for success is that EnVero can enter a new client firm and, with minimal client effort:

- discover its organization and ways of working;
- understand its documents and systems;
- prepare and carry out its implementation;
- establish authorized connections;
- configure the agreed service;
- reach verified live operation.

EnVero owns the implementation work and its recovery; the client provides access and reserved decisions. Keep the approach adaptable across varied firms rather than assuming identical records or systems.

This requirement is broader than an onboarding checklist or a note for technical advisers; it is part of the intended product and operating approach, and it extends the existing [onboarding foundation](01-business-direction.md#onboarding-foundation). Treat repeatable activation, client burden, setup cost, custom engineering and recurring effort on exceptions as constraints on business design and growth. Measure live paid scope separately from portfolios that are only signed or connected. Intended capability is not demonstrated operation or a promise of universal compatibility.

The [Self-Implementing Deployment Vision](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/platform/deployment/envero-self-implementing-deployment-vision.md>) owns the complete capability vision, its business implications, lifecycle, limitations and proposed acceptance evidence. Technical mechanisms and qualification belong with AI Direction and the shared technical sections of the [Complete Company AI System](<../../platform/architecture/envero-complete-company-ai-system.md>); service mandates, pricing and action authority keep their owning records.
## Customers and geographic sequence

**Who and where.**

- Begin with owners or sponsors needing stronger asset management who can authorize an engagement.
- Start in Washington, particularly King, Pierce and surrounding counties. Nationwide service is a later direction.
- Pursue Full Asset Management clients first, with warm private-owner relationships as the primary initial route.

**Conversations with existing asset-management teams.** EnVero may hold active, selective discovery conversations with suitable existing asset-management teams now, so that the two kinds of buyer need can be compared. The earlier expectation of roughly 8–12 months before giving these teams broader commercial priority does not delay these conversations, and it does not automatically shift the lead offer or the allocation of resources. Actual outreach remains with Matthew.

**What kind of work first.** Initial client acquisition prioritizes a repeatable base of operating properties with manageable improvement needs. Complex assignments, acquisitions and turnaround opportunities remain eligible after a separate assessment of scope, resources and economics; this does not remove approved services. (For acquisitions capability, see [the order offers reach the market](01-business-direction.md#the-order-offers-reach-the-market).)

**When to accept an engagement.** Accept ongoing engagements only where the client's ownership of decisions, workable access to information, the property manager's cooperation and viable paid scope provide a reasonable basis for delivery.

- Imperfect records can be addressed through specifically scoped onboarding; how onboarding is paid for is still to be decided (see [onboarding and cancellation](01-business-direction.md#onboarding-and-cancellation)).
- Problems with access or cooperation that cannot be resolved can prevent accepting an engagement; this does not cancel existing obligations.
- No historical unit-count threshold becomes a universal requirement.

## Acquiring clients

The route to a client:

1. Start from a clear owner problem.
2. Explain EnVero's responsibility.
3. Demonstrate relevant work or supported examples.
4. Offer a suitable engagement.

Keep qualification and proposal discussion distinct from substantial client-specific work.

**Warm relationships are the starting route.** Matthew confirmed on 6 October 2026 that warm owner relationships already exist. Use those relationships and introductions as the initial route to develop. Their existence does not establish buying intent, a qualified pipeline or a proven way of winning clients. Matthew leads new business and sales relationships. Prospect stages and specific requests are not yet known, so do not treat the warm relationships as qualified opportunities. Begin with a short list of existing relationships, and owner conversations about actual priorities, current oversight, information gaps and willingness to explore help.

The local conversation guide for first owner conversations (held outside this repository) supports preparation and holds Matthew's initial introduction relationships. It is not permission to send messages or make commitments. No EnVero discussions or prospect qualification have been reported yet, and portfolio facts remain unknown.

**Demand is still to be proven.** Customer acceptance and repeat demand are still to be established. The units EnVero manages are Matthew's own portfolio (see [EnVero is its own first client](01-business-direction.md#envero-is-its-own-first-client)), so acceptance and repeat demand from outside clients are still to be established.

**Before exploratory conversations.** Matthew is comfortable having exploratory conversations once clear materials presenting the product are agreed and ready. First define the packages, for both EnVero and the client:

- onboarding;
- the actual recurring deliverables and their cadence;
- follow-up;
- client responsibilities;
- the differences between packages;
- the specific value of the work.

Coordinate exact services and timing with the Service Lead; prepare the customer explanation here. Matthew's expectation that some buyers want broader delegation and others want routine follow-through is a hypothesis, not reported customer feedback. Clear presentation does not by itself establish readiness to deliver, a final price or approval for external release.

## Simple assistance alongside existing property systems

In its current scope, EnVero complements existing property-management platforms and systems of record; it is not a replacement for them. [AI Direction](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/direction/05-ai-direction.md#ai-assistance-for-property-managers>) owns the capability requirements, including the intended experience for property managers, asset managers and owners; [Service Model and Offerings](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/services/envero-service-model-and-offerings.md#how-property-managers-take-part>) keeps the scope and commercial boundaries.

## Commercial direction and economics

Existing commercial decisions keep their recorded scope. Exact pricing and terms require their applicable approval. This document does not establish a final tariff, and final terms, prices and the authority to quote are established separately.

**How EnVero is paid.** The engagement is scoped and priced as a service: responsibilities and a recurring fee. The pricing basis is undecided for the time being. Recurring revenue should expand with the customer's covered scale, adoption, usage, capabilities and responsibility (see the question under the pricing basis below). Select Asset Management and Firm Enablement must support their complete included delivery.

**Pricing basis.** Pricing is undecided. Matthew said on 20 November 2026: "We're not going to be pricing off of seats and licenses or users. Multifamily asset management will either be based off of a fee or unit count, and we will have to figure out what we do from there on out." On 21 November 2026 he said: "Pricing is undecided.", and later that day: "pricing is undecided for the time being." No rate is set.

- Full Asset Management's recorded working direction is revenue-based pricing, with an engagement minimum to evaluate. How this sits beside "Pricing is undecided" (see the pricing basis above) is a question for Matthew.
- Terms linked to revenue or growth, pricing by property or unit, usage measures and hybrids remain candidates; no final basis or tariff is adopted. How these candidates, and the expectation that revenue grows with adoption and usage, sit beside "Pricing is undecided" is a question for Matthew.

Where the revenue expectation above or these pricing candidates mention adoption, usage or volume, read them as delivered work or covered scope, not software use.

<a id="onboarding-and-cancellation"></a>

**Onboarding and cancellation.** For Full Asset Management and Select Asset Management, the recorded commercial default is a recurring engagement that can be cancelled monthly. The three-offer model does not rescind that default. Onboarding terms, including how onboarding is paid for, and the exceptions to monthly cancellation are to be decided later; they are not rules yet. (The default as first recorded paired separately funded onboarding with exceptions for specific unrecovered investment or non-cancellable commitments; both are now among the matters to decide.) How these terms apply to Firm Enablement, and any changed terms, must be expressly reconciled. Nothing here invents notice periods, refunds, transition terms or executed contract amendments.

**Additional advisory work.** Eligible additional advisory work follows the approved rules on scope, estimates and spending caps.

### Investor and fund support

Investor and fund support is additional work that the client expressly selects, and investor support carries an additional fee; [Service Model and Offerings](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/services/envero-service-model-and-offerings.md#investor-and-fund-support>) sets out its terms and what remains to be specified.

### Delivery quality and capacity

Evaluate sustainable delivery capacity using actual scope, quality, complete operating effort and evidence. Planning examples do not establish staffing commitments, approved prices or demonstrated margins.

## Strategic advantage we intend to earn

**The thesis.** EnVero's intended advantage is an owner-specific asset-management capability that becomes more useful with experience. It combines understanding of the owner and properties, informed judgment, coordinated execution and learning from actual results. That continuity should remain useful across changes in property managers, software, personnel and AI models. The cycle is:

1. Understand the owner and property.
2. Evaluate choices.
3. Carry agreed work forward.
4. Verify results.
5. Improve subsequent decisions.

The centralized program connects information and work across property managers and systems; EnVero turns that continuity into useful owner service. This is a design objective, not a claim that every connector is available or that centralization alone is unique.

The durable advantage is the reinforcing combination of maintained context, repeatable professional judgment, dependable execution, learning from outcomes, trusted relationships and efficient delivery. A mandate, contact list, stored memory or software feature alone does not establish a lasting competitive advantage (a "moat"). Build and measure the combination through [Compounding value and evidence](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/direction/02-value-creation.md#compounding-value-and-evidence>), which owns the mechanisms and measures.

**A trusted owner-side service company.** Build EnVero as a trusted owner-side service company through which clients access experienced judgment, institutional knowledge of their properties and objectives, and the right people for important decisions and transactions. The continuing relationship matters before, during and after an authorized transaction. Full Asset Management and defined support for an owner's asset-management team or for the owner remain the foundation; the current focus on multifamily and on connected mixed-use and commercial property is otherwise unchanged; Matthew said on 20 November 2026 that EnVero "could cover standalone commercial buildings as well".

Analysis, reports and software support that relationship. Clients should gain access to the experienced team within the agreed engagement, useful recommendations and accountable coordination within EnVero's mandate. Describe actual people, availability and authority accurately. The business direction does not promise unlimited access, every specialist service or complete transaction execution in every package.

**Starting advantages.** Matthew identifies his domain expertise and strong mentors as starting advantages. Turn that expertise into repeatable methods, team capability, retained context and useful specialist relationships, so quality can extend beyond any one person's availability. Preserve relevant reasoning, decisions and outcomes under the existing learning rights. Trust, useful relationships, continuity and supported owner improvements are the intended sources of lasting value; network effects, scale benefits and learning advantages remain hypotheses to test.

## Current owner-value priorities

Matthew's priorities for owner value (staying on top of the property manager, timely financial understanding, leading indicators and market developments, risk reduction and a team the owner can trust) are set out in [Value Creation](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/direction/02-value-creation.md#priority-outcomes-and-timely-visibility>) (with risk and trust under [risk reduction and trusted stewardship](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/direction/02-value-creation.md#risk-reduction-and-trusted-stewardship>)), which owns the explanation of outcomes and the evidence standard.

## Company organization

[Organization & Responsibilities](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/how-the-company-runs/organization-and-responsibilities.md>) owns reusable role definitions, organizational relationships, responsibility boundaries and the conditions for future positions. Its generated company chart (held outside this repository) is the visual view. The current personal arrangements and delegated responsibilities in the subsections below remain here as their existing authority; the role catalogue assigns no proposed title to a person.

**The company platform.** EnVero's intended platform, the working environment for its people across client services and company operations, and the point that putting services first sets the order of building rather than a smaller final platform, are set out in [Organization & Responsibilities](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/how-the-company-runs/organization-and-responsibilities.md#one-company-platform-two-connected-maps>).

### Current arrangements and delegations

**What the company design covers.** Client delivery and EnVero's own internal and back-office operations, including finance, administration, sales, staffing, systems and knowledge management. Detailed service specifications remain with the service workstream.

**Who leads.** Matthew and his partner Sean lead EnVero full-time.

- Sean is accountable for day-to-day client-delivery quality, timeliness and coordination within agreed engagements.
- Matthew leads business direction, AI development priorities and the acquisition of new business.
- Reserved decisions, escalations and authority over external release follow the applicable existing delegation and client mandate.
- Sean's existing authority over internal work and its closure, and his escalation authority (K84 and K86), remain intact; this role description does not add an approval step reserved to Matthew.

**Engagement leads, backup and coverage.** Each client engagement has a named relationship lead and backup, with other contributors keeping their agreed responsibilities and authority. Individual assignments remain to be made per engagement. Matthew is the interim backup for urgent client relationships and coordination of owner decisions when Sean is unavailable. Each engagement identifies who can cover its time-sensitive delivery work. Where Matthew cannot provide that coverage, EnVero arranges suitably experienced asset-management support before relying on the promise of coverage. Availability, access and cost are confirmed rather than assumed.

### Founder focus and the continuity test

- **Matthew** concentrates on commercial judgment; defining excellent asset-management work and the cases used to evaluate it; development priorities based on useful delivery; trust and distribution; and making the organization less dependent on his reconstructing the context. He needs enough technical literacy to challenge evidence about reliability, permissions, portability, full cost and recovery; he need not personally implement every general-purpose component.
- **Sean** concentrates on delivery quality, collaboration with property managers, the burden of intervention, coverage and lessons from actual cases.
- **Both** decide commitments, resources and whether evidence supports expansion, through the existing joint planning process.

**The continuity test.** Use a practical test in existing handover and qualification work: can a suitably qualified person take over an active case, understand the owner's objectives and important uncertainties, and continue without a founder reconstructing its history? Preserve relevant context, permissions, open commitments and outcomes in the existing records. This is a test of usable capability, not an additional approval for each task or a claim that backup capacity has been secured.

### Accounting support and other client offerings to evaluate

Alongside EnVero's own books and billing, the shared accounting team's intended contribution to client delivery includes defined reconciliation of financial sources and support on accounting inconsistencies or coding questions. Sean keeps the asset-management interpretation, recommendations and coordination. Matthew confirms capacity is available. Specify the team's actual task allocation, review responsibility and cost allocation before relying on a particular commitment; this is not an assumption of unlimited or free support.

Actively evaluate additional useful AI-enabled client offerings, including accounting and financial support, where reliable work can be delivered efficiently. Under the [working rule](01-business-direction.md#the-three-stages-of-the-business), accounting and financial support that is part of delivering the core work belongs with the core work; a standalone accounting or finance department service is general firm operations, a later stage and not a current client offer. Client bookkeeping and ownership accounting remain a separate assignment that EnVero's people can provide today. Matthew has asked for a broad list of candidates rather than limiting exploration to the initial contribution. Specific offerings require defined scope, qualified review, data rights, workload and economics before being included in a service menu; an idea in the catalogue is not a service launch.

### Staffing and capacity

The likely first staffing constraint is managing an additional portfolio while continuing to grow. Experienced asset-management support is the first need for human capacity that Matthew expects.

- Review additional asset-management support when forecast onboarding and ongoing obligations threaten sustainable capacity, quality or backup coverage.
- Consider scoped experienced support for temporary peaks, and a permanent role for durable funded workload.
- Sean identifies the delivery gap; Matthew and Sean agree the resource scope and cost before any commitment.
- Do not use an illustration based on property count, or an unproved saving from automation, as the trigger for hiring.
- No headcount, start date or ratio of properties to people is approved.

The sourcing brief for asset-management support (held outside this repository) identifies routes and unvetted leads; no outreach or hiring has occurred. As of 7 October 2026, EnVero has no secured external source of asset-management support. Matthew considers a fractional asset-management firm a promising resource to explore. Previously researched routes remain unvetted leads; no available backup capacity or hiring commitment is assumed. This does not negate the separate statement about shared in-house accounting capacity.

**A lean company.** Continue building a lean company, with AI performing substantial work and humans currently concentrating on judgment, decisions, relationships and exceptions. This describes the present delivery model, not a permanent limit: AI earns wider authority by proving itself, and its future role remains governed by [Company Operating Principles](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/how-the-company-runs/03-company-operating-principles.md>). Asset Manager remains the reusable delivery role. Full-time commitment is a fact for resource planning, not evidence of a particular number of weekly hours, units per person or available client capacity. Evaluate capacity and economics using actual scope, quality, existing commitments, unfinished and reworked work, and full cost. Specific coverage arrangements, support allocation and the suitability of candidates remain to be confirmed when needed. Limits on cash spending and the setup budget are still explicitly to be decided.

Leadership and expansion arrangements for future practices remain in Conditional Future Opportunities (held outside this repository). The current company roles and the joint engagement planning below continue to govern asset-management work.

### Engagement commitments and joint delivery planning

Matthew leads commercial approval, with Sean leading the assessment of readiness to deliver. Planning is a joint effort: before a binding commitment to scope or a start date, both discuss and agree what the engagement needs, the people, support or hiring required, and how EnVero will deliver. Both must have a clear, shared understanding of the agreed approach; this is not a decision about delivery or resources for Matthew alone.

The confirmation covers agreed scope, required inputs, named responsibility, backup and available capacity. Record the agreed approach to delivery and resources, and resolve material gaps together before commitment. Existing legal signing authority and ordinary delegated delivery authority remain unchanged. This does not itself authorize a particular hire or spending amount.

### Billing and commercial adjustments

- The shared accounting team administers EnVero's agreed invoicing, payment recording and routine collection follow-up through existing authorized processes.
- Sean confirms the delivery and authorization basis for additional or disputed delivery charges.
- Matthew approves commercial concessions and changes to terms, including discounts, credits, refunds and write-offs, unless a specific standing delegation is approved.
- Accounting does not independently change the engagement's scope, rates or commercial commitments.

Additional charges follow the existing requirements for prior agreement on scope, an estimate and spending approval. Included quality checks and corrections of EnVero's own errors remain included. The named accounting contact and the detailed cost allocation remain unresolved; this decision on responsibilities does not establish them.

### Company review — standard agenda with room for new matters

Matthew and Sean hold a short weekly company review, with a fuller financial and capacity review monthly. Combine it with existing catch-ups and records where practical. Use the same core agenda each time, adding new issues, opportunities and decisions as they arise. Adjust the format as experience shows what is useful.

| Standing item | What to cover |
|---|---|
| Previous decisions and actions | What was agreed, what is complete, what is overdue or blocked, and what needs a decision now. |
| Delivery, quality and clients | Material problems, unresolved client follow-through, relationship concerns and lessons that should change how we work. Sean brings the delivery picture. |
| Capacity, onboarding and support | Existing commitments, potential new portfolios, delivery and backup coverage, and any support or hiring decision. |
| Sales and development | Relevant prospects, next steps, AI and development priorities, and decisions needing either partner. Matthew brings these priorities. |
| New matters | Emerging risks, opportunities and other items either partner adds. Keep unresolved matters with a next action or review point. |
| Monthly financial and capacity review | Actual fees, delivery and shared-support costs, cash needs, client retention and available capacity before taking on more work or proposing a hire. Accounting supports the financial review. |

**Notes of each review** use a reusable format: date and participants; updates under the standing items; added topics; decisions and reasons; actions with a responsible person and an agreed due date or review point.

- Link the supporting evidence and the existing work record rather than copying it into another tracker.
- Use the business workboard for company tasks, and the service workstream's records for detailed client-delivery tasks.
- AI may prepare supported information as capabilities become available; missing or unverified information stays visible.

Urgent issues are handled when they arise. This company rhythm does not change client-service cadence, spending authority or staffing approval. Recording it creates no calendar event or automation. This section owns the current wording; the earlier question packet on company responsibilities (held outside this repository) is kept as review history.

## Evidence for growing or revising the business

**What to evaluate.** Whether EnVero finds issues that matter to owners, whether its conclusions withstand experienced review, whether authorized actions are completed, and whether quantitative and qualitative owner improvements can be substantiated. Separately establish willingness to pay, workable owner mandates, and the ability to repeat results across different owners, properties and property-management arrangements.

**What it costs.** Measure the effort and full costs required to achieve that quality, including coordination, exceptions, unfinished work and rework. More assets per person is a scaling objective to investigate, not a present capacity claim or a fixed ratio of controllers to properties.

**When to revisit the offer or operating approach:**

- owners will not pay for the value;
- information access or the property manager's cooperation prevents delivery;
- each client requires excessive customization;
- results cannot be supported; or
- economics remain unattractive.

These are triggers for a business review, not automatic instructions to cancel engagements or abandon the company. No fixed pilot size or annual rollout schedule is adopted.

## Development priorities

**The first development focus** is identifying meaningful trends, deeply understanding monthly property and portfolio performance, and obtaining accountable follow-through from the property manager. Support that work with reliable information, property context, useful financial analysis, a clear workspace for people and quality checks (sections A, B, C, D, H and M of the development catalogue). The portfolio diagnostic (DEV-K03) follows as the next priority. This selects a focus for development and evaluation; it is not a new universal deadline, final performance measure, service package, fee, authority or implementation release.

This is the first focus inside the [current order of effort](01-business-direction.md#envero-is-its-own-first-client): build the system first on EnVero's own asset-management work (stage 1).

**Build or use existing tools.** EnVero prioritizes development that improves its asset-management work and owner outcomes. For general-purpose functions, assess suitable existing tools before custom development. Build a general-purpose component only when a defined EnVero need, or an assessment of reliability, rights or full cost, justifies it. Specific architecture, suppliers and spending require their own decisions.

**The development catalogue and the AI-native design.** The development and AI opportunity catalogue (held outside this repository) gives a high-level view and proposals, section by section, for Matthew to rule on individually. The protected AI-native design is a substantial reference for connecting evidence, analysis, decisions, follow-through and institutional learning. As a design on paper it does not demonstrate deployed accuracy, capacity or economic gains, and its dated alignment with the business and services must be refreshed before implementation that depends on it. A limited assessment of that design (held outside this repository) records its strengths and gaps. Existing programme gates remain.

**The company design.** The reviewed company design and agentic service plan of October 2026 is an approved design reference; it is not a second programme plan. This document owns company direction; [Value Creation](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/direction/02-value-creation.md#compounding-value-and-evidence>) owns the compounding mechanisms and measures; [Company Operating Principles](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/how-the-company-runs/03-company-operating-principles.md#qualification-for-increasing-autonomy>) owns autonomy for individual actions and the principles of the shared foundation.

**The complete asset-management journey.** Develop the journey for a recurring financial or operating issue: from evidence and reconciliation, through diagnosis, a supported decision, authorized action and follow-through, to verification and communication with the owner. It implements the existing priority on trends, performance and property-manager follow-through rather than replacing the service catalogue. Use one reusable foundation for the context of the owner and property, permissions, decisions, fit and outcomes. Keep the diagnostic's place as the next priority, full service coverage and the existing implementation gates.

**Evaluate broadly.** Evaluate meaningful owner-side responsibility broadly: whether properties serve the owner's objectives, what needs attention, how the authorized response is carried forward and what changed. Keep the existing Monthly Financial Diagnosis Pilot as the initial part of that evaluation, and use complementary tests for important capabilities that do not naturally occur in it. A vendor discrepancy is an illustration, not the limit of the programme's value. Wider coverage of sources and design does not establish implemented capability; the exact proposed candidates, test material and allocation of tests remain with the existing service, product and technical owners.

## Focus and future opportunities

**Current focus.** Build dependable commercial real estate delivery, beginning with Full Asset Management, while actively developing, implementing, testing and refining the intended Select Asset Management and Firm Enablement capabilities in parallel. Firm Enablement for a firm's core work comes first in real estate (stage 2); general firm operations follow, proven on EnVero itself (stage 3). Current focus remains commercial real estate, particularly multifamily. Full Asset Management outcomes, repeatable deployment and useful internal AI operations lead.

**Expansion beyond commercial real estate** is the intended ultimate destination and a later goal, with commercial real estate first.

- Each particular industry entry still requires its own evidence, economics and decision. Specific sectors, entry timing, methods, accountable delivery, professional knowledge, data rights, integrations, distribution and customer economics require their own qualification.
- Keep the current commercial real estate business case separate from expansion models that follow proof in the core business.
- Reuse common foundations where they are useful now or avoid a concrete, expensive constraint. The ambition does not require speculative universal infrastructure or a delay to useful current delivery.
- The Future Industry Expansion brief (held outside this repository) is kept for the fuller industry discussion, but its detailed content is being reassessed at Matthew's request. Do not treat it as independently settled direction.

**Adjacent services stay dormant.** Adjacent businesses such as brokerage or an insurance practice are minor future options, not a main business focus or a current development priority. Their thorough planning, dormant status and exact return conditions are kept in Conditional Future Opportunities (held outside this repository), clearly marked future only. Ordinary professional collaboration within agreed asset-management responsibilities continues unchanged, as do existing asset-management responsibilities.

**Other expansion options** remain in Conditional Future Opportunities (held outside this repository), and existing deferrals continue until Matthew explicitly resumes the relevant work. Conditional adjacent practices and standalone ways to start keep their detail and conditions there. Earlier descriptions of them (R109 and R110) are decision history, not a current claim that those practices or ways to start are available. Other conditional practices, new property categories and deferred specialist work keep their own conditions. Ordinary asset-management support in those subjects continues within existing scope. Expansion into energy coordination is not reinstated; ordinary utility analysis remains.

**Limits of this direction.** Future opportunities do not expand the current property focus or authorize new services, and no sector or service launch follows from this direction. Agreement templates are outside this document. This design is distinct from demonstrated operational readiness, customer demand or profitability. The programme plan (held outside this repository) keeps the existing review, consolidation and implementation gates.

## First principles and service purpose

EnVero helps property owners achieve their investment objectives through dependable stewardship, informed decisions and accountable execution, with less avoidable burden on the owner. The [complete first-principles discussion](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/direction/envero-first-principles-and-service-purpose.md>) preserves the accepted wording, examples, challenges and tests.

- Design around the valuable responsibility carried for the owner: understand the investment, prepare sound choices, coordinate agreed execution, verify what happened and preserve continuity.
- Reports, dashboards, AI and staffing support that responsibility; evaluate them by owner benefit, quality and complete cost.
- Preserve meaningful owner choices, full intended scope and the current professional and authority boundaries.

Full Asset Management is still the offer EnVero pursues first (see [how a prospect may start](01-business-direction.md#the-order-offers-reach-the-market)). The [assessment of how to apply the first principles](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/records/evidence/knowledge-capture/first-principles-application-assessment.md>) identifies existing service methods and the evidence needed to apply them. Strategic acceptance is distinct from demonstrated customer demand, repeatable delivery or profitability.

## Decisions behind this document

The approvals and rulings this explanation rests on, in date order; undated items are placed after the dated items they relate to and are marked. Record locations shown in code formatting refer to files outside this repository, in EnVero's local business records. The version before this rewrite is in the repository history at commit `763aac1cf2e958fe7e476caea6e6803c1d2c3fc2`.

1. **Business direction, approved initially 5 October 2026.** A new combined statement of Matthew's approval of paragraphs 1 to 11 of the business account, with his additions on value creation and future autonomy.
2. **Client explanation, clarified 6 October 2026**, and Matthew's direction of 6 October 2026 on owner-value priorities, and his confirmation the same day that warm owner relationships exist.
3. **Scoped role and development updates, 6–7 October 2026: R042–R043.** R043 (7 October 2026) clarified the first development focus.
4. **Identity and company-design scope, 8 October 2026: R055-01.** It clarified the property focus and the scope of the company design. **Onboarding alignment, 8 October 2026: R057-03** (the original label is "PM onboarding alignment"; "PM" may mean the property manager or property management).
5. **Investor-support transfer, 9 October 2026: R064**, carrying forward K125 and K126 (investor and fund support) at the approved scope of that transfer.
6. **Discovery with existing asset-management teams, 12 October 2026: R084.**
7. **Company commitments, billing and review format, 13 October 2026: R098**, with R097-Q02 (billing) and the existing R041-UQ01 (company review). The engagement-planning part was clarified on 21 October 2026. Exact owner approval and application scope: `_control/owner-ruling-R098.json`; the earlier question packet: `_drafts/01-Business-Decisions/COMPANY-RESPONSIBILITIES-REVIEW.md`.
8. **Sequence for winning clients, 13 October 2026: R100.** Conversation guide: `_drafts/02-Client-Materials/FIRST-OWNER-CONVERSATIONS.md`.
9. **A trusted owner-side service company, 14 October 2026: R107**, from the "Moat Ideas" material.
10. **Applying intelligence, 15 October 2026: R110.** Record: `_control/owner-ruling-R110.json`. Earlier R109 and R110 descriptions of adjacent practices and standalone ways to start are decision history.
11. **Select Asset Management scope and commercial default: R086, R088 and R090** (no date in this document). R086 and R088 record the existing Select Asset Management scope, including its exclusions, under the earlier names; R090, item R090-02, recorded the commercial default for Full Asset Management and Select Asset Management. Records: `_control/owner-ruling-R086.json`, `_control/owner-ruling-R088.json`, `_control/owner-ruling-R090.json`; the retained map of service detail: `_control/owner-review-2026-10-21/SERVICE-DETAIL-HANDOFF.md#offer-and-support-detail` and, for onboarding, `_control/owner-review-2026-10-21/SERVICE-DETAIL-HANDOFF.md#onboarding`.
12. **Company design and the complete asset-management journey: R112** (no date in this document). Record: `_control/owner-ruling-R112.json`; the design: `_drafts/01-Business-Decisions/AGENTIC-COMPANY-DESIGN-2026-10-15/EnVero Company Design and Agentic Service Plan.docx`; requirements and receiving workstreams: `_control/agentic-integration-R112/implementation-handoff.md`.
13. **Sean's authority over internal work and its closure, and his escalation authority: K84 and K86** (no date in this document).
14. **Strategic direction approved by Matthew, 21 October 2026 (recorded as the strategic carry-forward)**: risk reduction, trusted stewardship, compounding capability and adaptive delivery, including the strategic thesis and the founder focus. Existing decisions and later implementation remain separately recorded. Record: `_control/strategy-carry-forward-2026-10-21/APPROVAL-AND-HANDOFF.json`.
15. **Scoped owner review, 21 October 2026**: applied comments, including the company description and the owner emphasis on risk reduction and trust. It was not a new approval of the whole document or evidence of implementation; earlier approval dates keep their original scope. Record: `_control/owner-review-2026-10-21/00-READ-ME.md`.
16. **Organization integration, 21 October 2026: ORG-20261021.** The generated company chart: `EnVero-Company-Map.html`; the sourcing brief for asset-management support: `_drafts/01-Business-Decisions/AM-SUPPORT-SOURCING.md`.
17. **Product-owned implementation, a scoped owner addition, 4 November 2026: SELF-IMPLEMENTATION-20261104.** Record: `_control/self-implementing-deployment-2026-11-04/PUBLICATION.json`.
18. **Emphasis on adjacent services, 5 November 2026**: brokerage and insurance practices are minor future options. Their planning: `_references/CONDITIONAL-FUTURE-OPPORTUNITIES.md`, with future-practice leadership at `_references/CONDITIONAL-FUTURE-OPPORTUNITIES.md#practice-development-and-responsibilities`.
19. **First principles accepted, 6 November 2026.**
20. **Service model, 6 November 2026: SERVICE-MODEL-20261106.** Record: `_control/service-model-2026-11-06/APPROVAL.json`. Firm Enablement emphasis clarified 11 November 2026: `_control/workflow-discovery-prompt-2026-11-07/parallel-subject-reviews-2026-11-10/firm-enablement/service-framing-2026-11-11/RECEIPT.json`.
21. **Collaboration within the purchased responsibility, 7 November 2026: SERVICE-COLLABORATION-20261107.** Record: `_control/service-model-2026-11-06/collaboration-clarification-2026-11-07/APPROVAL.json`.
22. **Assistance alongside existing property systems, 9 November 2026: PM-ASSISTANCE-20261109.**
23. **Directions of 19 November 2026**: what EnVero is, the current order of effort, service first, internal focus, Firm Enablement's first focus, core work and the three stages, the working rule, how the service is organised, the first client, voice and status, how to apply the direction to documents (keep the recorded meaning; replace only superseded wording), and the offer names (the names decision also settled a question of how to present the names that earlier records had left open). The coordinated rename ran on 19 November 2026; the term list records it, including the earlier names, the name "Managed AM Support" recorded on 18 November and then withdrawn, and the same-day preference for "Managed AI Workforce" as an offer name, withdrawn because an offer name should name the service.
24. **Rulings of 20 and 21 November 2026**: how a prospect may start: asked on 20 November 2026 what to tell a prospect who wants to start today, Matthew said "We would take them today and figure it out."; asked on 21 November 2026 whether that meant any offer or only Full Asset Management, he said "For number 3, it doesn't matter. We can figure it out later." The documents record the question as undecided on those two replies; onboarding terms and the exceptions to monthly cancellation are to be decided later; pricing is undecided (his words of 20 and 21 November 2026 are quoted under "Pricing basis"); Select Asset Management is not currently available, with Matthew's stated leaning on its contents; AI earns wider authority by proving itself (his words of 21 November 2026 on rules for AI are quoted in [AI Direction](<https://github.com/EnVeroAI/envero-company/blob/d23be8761ec00d6efb0baebac2e392ea7a2f3d9c/company/direction/05-ai-direction.md#11-increasing-autonomy-and-measuring-value>)); acquisitions capability is expected to be built soon, possibly in parallel with asset management; EnVero's own portfolio is 10 properties and 2,025 units ("plus commercial space" is this document's addition, not his words); EnVero does no property-management work ("we do not do property managed work"; the description that EnVero sets out what the owner needs from the property manager and follows it through is client wording he approved with "Yes." in the client overview that day, not his own words); and this document becomes one current explanation.
25. **Passages placed with their owning documents, 20 November 2026** (an editorial placement, not a new owner ruling), so that each is stated once: the existing inclusions and exclusions, included clarification and client access, investor and fund support, and the separate dimensions of an offer moved to Service Model and Offerings; the owner-value priorities to Value Creation; the company platform to Organization & Responsibilities; the detail of assistance for property managers to AI Direction. The conditions kept by other conditional practices, new property categories, deferred specialist work and energy coordination came here from AI Direction. The decisions behind each are listed above and in the receiving documents.
26. **Further rulings of 20 November 2026**: on standalone commercial buildings ("sure, we could cover standalone commercial buildings as well"); and clients do not need to wait for the system to be built on EnVero's own properties, in the approved client wording "You don't need to wait for that to work with us: Full Asset Management is offered now." Both were approved with the client overview and are applied here so the documents agree. The statement of what EnVero is was approved on 19 November 2026; its portfolio figure, ten properties and 2,025 units, was corrected with Matthew's approval on 20 November 2026.
27. **The first build, 20 and 21 November 2026**: Matthew's answer of 20 November 2026 to the question whether the first build is the general operating system, and his words of 21 November 2026 on the minimum viable product, the operating system, asset management and the monthly reports he has run on his own. All are quoted, with what they leave open, under [The first build](01-business-direction.md#first-build). The later priorities he named on 21 November 2026 were for the technical adviser's information and change no order in this document.
28. **The problem EnVero answers, approved 20 November 2026 and placed here on 21 November 2026**: Matthew approved the statement ("This is all spot on. This needs to be an important piece of our messaging and in our company documents.") and said the same day that it is shown as first presented, in the pitch wording ("I want this displayed exactly how it was presented originally."; "Let's stick with the pitch wording."). It is kept word for word under [The problem EnVero answers](01-business-direction.md#the-problem-envero-answers). The facts to read beside it are under [Where this stands today](01-business-direction.md#where-this-stands-today); that note is an editorial placement and he has not read its wording. The first build also received its own heading, with no change to its words.

Other records this document refers to: the development and AI opportunity catalogue `_drafts/04-AI-and-Workspace/DEVELOPMENT-AND-AI-IDEAS.html`; the assessment of the AI-native design `_drafts/04-AI-and-Workspace/AI-NATIVE-DESIGN-ASSESSMENT.md`; the Future Industry Expansion brief `FUTURE-INDUSTRY-EXPANSION.txt`; the programme plan `../PLAN.md`; and the comparison of workflows and capabilities used for the broad evaluation in development priorities (a research finding, not a ruling) `_control/domain-knowledge-extraction/design-direction/rpa-workflow-research-2026-11-08/REVISION-2-FINDINGS.txt`.
