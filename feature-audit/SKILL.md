---
name: feature-audit
description: Audit one feature of a codebase against Clean Architecture and separation of concerns. Covers layer boundaries, dependency direction, the roles of controllers, providers, services, repositories and use cases, state ownership and dependency injection, with evidence for every finding. Use when asked to audit or check the architecture of a single feature or module. Reports only, changes nothing. Not for reviewing a diff or a whole codebase at once.
---

# Feature audit

Version: 0.4

Compare one feature with the standard below. Report the differences, with proof.

**The standard is this file, not the code.** Existing code, its comments and
its architecture docs are what is being audited. "It is done this way
everywhere" does not make it right. Product, security and legal requirements
are different: they are limits on any recommendation, so respect them.

Rules marked **Must** are the standard. Rules marked **Default** are common
practice: a different choice is fine when it has a clear reason.

The `references/` files show correct and incorrect examples. Open one when a
rule is unclear, or before reporting a finding on a rule it covers. Code that
looks different from an example is not a finding by itself.

During an audit, use only this file and `references/`. Do not open
`maintenance/`: it holds proposals that are not approved.

## 1. Layers

Source code dependencies point inward, to the business rules:

    Presentation  -->  Domain  <--  Data

    The composition root sits outside and connects all three.

| Layer | Belongs here | Does not belong here |
|---|---|---|
| **Presentation** | Screens, input handling, screen state, navigation, turning results and errors into text for the user | Business rules, database or network calls, storage formats |
| **Domain** | Entities, business rules, use cases, the interfaces the use cases need, business errors | UI, database, network, file or framework code, storage formats, text for the user |
| **Data** | Implementations of the domain interfaces, database, network, file and device access, caching, mapping between outside formats and domain types | Business decisions, screen state, text for the user |
| **Composition root** | Creating objects, choosing implementations, connecting them, managing their lifetime | Business rules, screen logic, data access logic |

- **L1 Must.** Domain depends on no other layer.
- **L2 Must.** Presentation and data depend on domain, never on each other.
- **L3 Must.** When domain needs something from outside, domain defines the
  interface and an outer layer implements it.
- **L4 Must.** Infrastructure-specific types, such as database rows, network
  responses and SDK models, must not leak outside their infrastructure
  boundary. The data layer maps them to domain types. Presentation-specific
  framework types must remain within the presentation layer.
- **L5 Must.** No dependency cycles between layers or features.
- **L6 Must.** Features must communicate through explicit public interfaces.
  Cross-feature business operations must use public domain contracts.
  Navigation must use public navigation contracts. Features must not depend on
  each other's private implementation details.
- **L7 Default.** Shared code knows no feature.
- **L8 Must.** Judge a file by what it depends on and does, not by its folder
  or name.

Examples for L1, L3, L4 and L6:
[references/layers-and-features.md](references/layers-and-features.md)

## 2. Roles

Clean Architecture does not define "service" or "provider", and teams use the
words differently. Decide which role a class really plays, then judge it by
that role.

| Role | Layer | Responsible for | Not responsible for |
|---|---|---|---|
| **View** (screen, UI component) | Presentation | Shows state, reports user actions, owns short-lived visual detail | Business rules, data access, creating external dependencies |
| **Controller** (also view model, presenter) | Presentation | Receives user actions, calls use cases, holds screen state | Business rules, data access, creating external dependencies |
| **Use case** | Domain | One business action: applies the rules and coordinates repositories and services through interfaces | Screens, storage details, knowing who called it |
| **Repository** | Interface in domain, implementation in data | Reading and saving domain objects; hides where the data lives | Business decisions, screen state, exposing storage types |
| **Domain service** | Domain | A business rule that fits no single entity or use case | Input and output, keeping state |
| **Infrastructure service** | Interface in domain, implementation in data | A technical ability that is not data storage, such as sending, encrypting or notifying | Business decisions, screen state |
| **Provider** | Depends on what it provides | Supplies one thing: a dependency, a value or shared state | Business rules, unexpected side effects when created |

How to judge a provider:

- It creates or hands out dependencies: judge it as composition root.
- It exposes screen state: judge it as a controller.
- It fetches outside data: judge it as data.

Rules:

- **R1 Must.** A class plays one role and has one reason to change. Keep
  related responsibilities together. Do not split a cohesive class merely to
  satisfy a rule, reduce its size or create additional abstractions.
- **R2 Must.** A business rule lives in one place, in domain. This includes
  rules that decide which choices the user is offered or which step comes
  next: the screen shows the answer, domain gives it. A screen may check input
  early to help the user, but domain still enforces the rule.
- **R3 Default.** A controller calls use cases. Calling a repository
  interface directly is fine for a plain read with no rule in it.
- **R4 Default.** Use cases do not call each other in long chains. Move the
  shared rule into a domain service or entity.
- **R5 Default.** Add an interface at a layer boundary or where a test needs
  one, not everywhere.
- **R6 Must.** Code never makes up a value that others will take as real, such
  as an identifier, a date or an amount. When it is missing, the code fails or
  says that it is unknown. A documented default is fine.

If the feature has a UI, also apply the rules in
[references/ui.md](references/ui.md).

Examples for R1, R2 and R3:
[references/roles-and-state.md](references/roles-and-state.md)

## 3. State ownership

| State | Owner |
|---|---|
| Short-lived visual detail, such as focus or an open menu | The view |
| Screen state, such as loading, selection or a form | One controller |
| State shared between screens | One shared owner with a clear lifetime |
| Persistent business data: domain data that must outlive the screen or the app run, stored on the device or on a server, such as records, user settings and saved drafts | The one repository responsible for that data |
| Cached copies of that data | The same repository |

A form the user has not saved yet is screen state. Once saved, it is
persistent business data. A controller may hold loaded data to show it, but
it changes the saved data only through a use case or the repository
interface.

- **S1 Must.** Each piece of state has one owner. Only the owner changes it.
  Others read it or ask for a change.
- **S2 Must.** Values that can be calculated from other state are calculated,
  not stored and kept in sync by hand. A cache is fine when something clearly
  says when it is out of date.
- **S3 Must.** The owner cleans up what it starts: timers, subscriptions,
  listeners and background work. This includes temporary resources when a
  later step fails, such as files, reservations and secrets held in memory.
- **S4 Must.** Changeable state is not global or hidden in static fields.

Examples for S1 and S2:
[references/roles-and-state.md](references/roles-and-state.md)

## 4. Dependency injection and composition root

- **I1 Must.** Inject external dependencies and cross-layer implementations,
  normally through the constructor. A class does not create or look these up
  itself. Allow local construction of cohesive internal implementation
  details, such as value objects and stateless helpers that do no input or
  output.
- **I2 Must.** Only the composition root chooses the implementation of an
  injected dependency. This does not apply to the internal details that I1
  allows a class to create.
- **I3 Must.** The container, if there is one, is used only in the
  composition root. Passing it around hides dependencies.
- **I4 Must.** The lifetime of each object is chosen there on purpose: one
  for the app, one per session or account, or one per screen.
- **I5 Default.** Creating an object has no side effects. Starting work is a
  separate, visible step.
- **I6 Default.** The composition root is one place near the entry point. A
  large app may split it by feature, as long as the parts only connect things.

Examples for I1, I2 and I3:
[references/dependency-injection.md](references/dependency-injection.md)

## 5. Testability

- **T1 Must.** Each component can be tested without starting the whole
  application or unrelated features.
  - Domain: without UI, with control over everything the result depends on,
    including time and randomness.
  - Data: with controlled dependencies, or in integration tests with real
    infrastructure.
  - Controllers: without rendering the application.
  - Screens and UI components: rendered alone in a minimal test environment,
    with their dependencies passed in.

  A plain value or callback is often enough; this rule does not ask for new
  interfaces. A missing test alone does not break it.

## 6. Scope

1. Audit one feature: something a user or a caller can do, from its entry
   point to its storage or outside call.
2. Before judging, write down the entry points, the files in scope and what
   is out of scope.
3. Follow a call out of the feature only far enough to understand its
   contract. Note outside problems in one line and move on.
4. If the feature is too big to read in full, split it.
5. Do not change code. Do not recommend removing a feature to satisfy a rule.

## 7. Evidence

- **E1.** Each finding names the rule, the file and line, what the code does,
  and the effect. If a proven problem fits no rule, report it and write "no
  rule".
- **E2.** Say how you know: **Ran** (saw it happen), **Read** (read the whole
  path) or **Inferred** (concluded from part of it).
- **E3.** Inferred points go under "Needs checking", not under findings.
- **E4.** Before reporting, look for a reason the code is right: read its
  callers and tests.
- **E5.** Size, naming and style are hints. They are not findings on their own.
- **E6.** An empty search proves nothing until the same search finds a known
  case.
- **E7.** Keep secrets and personal data out of the report.
- **E8.** Report one cause once, under the rule closest to it, and list the
  places it affects. Suggest the fix at the shared cause and name the callers
  it touches.
- **E9.** For each fix, name the behaviour that must not change and the test
  that protects it, or say that there is none.

Severity follows the effect, not the rule:

- **High:** causes wrong behaviour, data loss or a security problem.
- **Medium:** makes change or testing clearly harder, or bugs likely. Say how.
- **Low:** breaks a rule with no real effect today.

## 8. Report

    # Audit: <feature>
    Date, version of the code, version of this skill
    ## Summary           worst first, 3 to 5 points
    ## Scope             entry points, files, out of scope
    ## Flow              one line per step, with its layer and role
    ## Findings          rule, severity, file:line, how known, effect,
                         smallest fix, how to check the fix, what must
                         not change
    ## Checked and fine
    ## Needs checking
    ## Outside this audit
    ## Not covered
    ## Skill feedback    where this skill gave no answer, an unclear one or a
                         wrong one: what happened, not a new rule. Or "none"

## 9. After the report

When the report is finished, follow [maintenance/README.md](maintenance/README.md)
for its "Skill feedback". Never change this skill without the user's approval.
