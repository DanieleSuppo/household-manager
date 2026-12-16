# Household Manager

**Less managing. More living.**

An open-source household and family assistant that takes responsibility for the ongoing work of everyday life, so people can spend less time managing it and more time living it.

> Project status: product definition. This repository starter describes the intended product, not an available or operational service. Implementation, installation instructions and license selection are pending.

## Why Household Manager?

Running a household means more than completing tasks. Someone has to notice what will be needed, find options, coordinate people, remember deadlines, follow up and make sure things actually happened. Delegating a task often leaves that invisible responsibility with the person who delegated it.

Household Manager is inspired by the work of a professional virtual house manager, extended to everyday family life. It builds an evolving understanding of the household and takes on explicitly delegated responsibilities, within clear limits. It helps prevent problems, reduce cognitive work and discover worthwhile experiences without filling every spare moment.

## What it is designed to do

| Area | Intended experience |
| --- | --- |
| Household Management | Maintenance, vehicles, warranties, contracts, documents, suppliers, purchases, returns and refunds. |
| Family Management | School communications, children's activities, transport, administrative healthcare, appointments and support networks. |
| Everyday Life | Context-aware meals, shopping, estimated supplies, routines and simpler plans when the week gets difficult. |
| Family Experience | Rediscover games and books, find suitable activities, prepare weekends and trips, and protect intentional downtime. |

A household can be one person, a couple, a family with children or another consenting group. Other members do not need to use the same application to benefit. Children are people with evolving needs and rights, not subjects to score or monitor.

## From reminders to responsibilities

A responsibility is a persistent agreement, not a task. For each responsibility, Household Manager should make clear what it monitors, what it can prepare or do, what remains with people, and what it cannot observe. It follows open processes through an evidenced outcome, including missing replies and other expected events that never happened.

Example: a school notice describes a trip, early pickup, permission form and packed lunch. Household Manager should extract those consequences, check logistics against authorized calendars, prepare a plan, adapt the shopping list and track the outstanding permission form. A proposed pickup is not treated as confirmed until someone accepts it.

Another example: when a repair is requested, the assistant keeps the process open, notices a missing reply, prepares a follow-up or a concise human action brief, and continues monitoring after the person has made the call. A sent message is not a completed repair.

A rainy weekend can be a reason to suggest a forgotten game already in the house. It can also be a reason to suggest nothing at all.

## Product design

```mermaid
flowchart TD
  S[Authorized signals and time] --> W[Household World Model]
  W --> E[Events and expectations]
  E --> N[Needs and commitments]
  E --> O[Optional opportunities]
  M[Delegated responsibilities and coverage] --> P[Plans and open loops]
  N --> P
  O --> Q[Attention and opportunity policy]
  Q -->|Accepted| P
  Q -->|Ignored| Z[Silence]
  P --> G[Authorization and privacy policy]
  G --> A[Permitted actions or human action briefs]
  A --> R[Outcomes and evidence]
  R --> W
  R --> L[Learning and trust]
  L --> M
  P -->|Missing outcome| X[Exception or handback]
  X --> P
```

The intended design combines persistent knowledge, explicit responsibility and durable operations with AI-assisted interpretation and reasoning. Authorization, deadlines and operational state must not depend solely on an LLM's conversational memory. This diagram is conceptual, not a selected software architecture.

### Core product principles

- **Know progressively:** natural inputs, provenance, time validity and uncertainty; no mandatory household database maintenance.
- **Own the follow-through:** track responsibilities, expectations and evidence of outcomes, not just reminders.
- **Make coverage honest:** explain what is covered, what is not, and when a source or capability stops working.
- **Earn autonomy:** explicit, scoped, revocable permissions; prepare decisions and actions before expanding autonomy.
- **Respect people:** private and shared contexts, selective disclosure, no household surveillance, no behavioral scoring.
- **Protect attention:** relevant briefings, proportionate escalation, optional opportunities that expire silently.
- **Work with existing tools:** integrations are optional; human action briefs bridge gaps when external actions are not supported.

## First usable experience: the family week

The proposed first release covers six connected responsibility groups at deliberately different depths:

1. School, activities and transport coordination.
2. Healthcare logistics and documented preventive appointments.
3. Context-aware meals and shopping.
4. Home assets, maintenance, documents and mobility.
5. Supplier follow-up, purchases, returns and refunds.
6. Games, free time and weekend discovery.

The initial product emphasizes observation, preparation, monitoring and explicitly approved external actions. It does not promise autonomous payments, contract signing, phone calls or universal access to external portals. The first release is not a collection of separate chatbots: all six groups share knowledge and operational responsibilities within the applicable permissions.

## Privacy and boundaries

Household Manager is not a medical, educational, legal or financial decision-maker. It can organize appointments, documents and decisions without diagnosing, prescribing, judging parenting or replacing professional advice. It is not a safety-critical alarm, a monitoring system for family members or a replacement for physical work.

Personal information is private by default. Sharing, derived context and explanations must respect the same scope. The intended product supports consent, revocation, auditability, data export and handback of responsibilities. Self-hosting is a design goal, not a guarantee of absolute privacy; external providers and the infrastructure operator may have access depending on deployment.

## Open source and interoperability

The project aims for an OSI-approved license, provider-agnostic AI, documented self-hosting, portable data and optional integrations. The license and technology stack have not yet been selected. No installation or runtime capabilities are claimed at this stage.

Potential integration categories include calendars, email, messaging, document archives, shopping services, smart-home systems and existing AI assistants. No individual external service is a mandatory dependency. Related portfolio projects such as PieceTogether and Personal World Model are potential collaborators, not required components.

## Documentation

- [Product Requirements Document](docs/PRD.md) - intended product behavior, initial scope, acceptance criteria and boundaries (Italian).

The research and Product Vision are retained as upstream design references. They are not required to understand this README or the PRD. No real household data should be committed to this repository.

## Project status

Product discovery and Product Vision are complete. Product requirements are defined for the proposed first experience. Technical architecture, implementation specifications, license, code and deployment remain to be established.
