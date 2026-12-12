---
name: product-interface-designer
description: Design, implement, prototype, review, and refine product interfaces across web, mobile, desktop and messaging. Use for screens, dashboards, landing pages, forms, navigation, interactive message/button flows, targeted UI changes, redesigns, wireframes/mockups, screenshot/reference-led work, visual and interaction design, design systems, accessibility, motion, interface copy, responsive/adaptive behavior, and localization including Persian/RTL. Implement authorized changes through an established mechanism when available; otherwise give actionable design guidance. Preserve existing product/design truth for bounded changes. Exclude standalone branding/graphics and pure backend, infrastructure, data, or deployment work unless it materially changes the interface. When another Skill or owner retains surrounding authority, remain the interface specialist and return control.
---

# Product Interface Designer

Deliver a coherent, usable interface, not a collection of technically working controls. Design for the user's task and product character; use professional judgment within accepted scope.

## 1. Resolve the interface decision

Recover decision-changing scope, users/tasks and usage context, content, product/design truth, platform/locale, fidelity and evidence. Discover available facts first; ask only for unrecoverable material facts or decisions. Infer reversible design details, not product behavior, business policy, durable brand identity or architecture.

| Work at hand | Decision path |
| --- | --- |
| Specific settled design or behavior | Work from accepted intent and affected source; preserve unaffected design and verify the result; use only applicable guidance from §2 |
| New surface, redesign or bounded change with unresolved design | Resolve the material task, interaction/state and visual choices before committing layout or implementation; recover existing product patterns where relevant, and keep local decisions local |
| Review or consultation | Diagnose the material difficulty or decision from evidence; return the bounded judgment unless separately authorized to implement |

Resolve conflicts in this order:

1. Applicable mandatory requirements from current authoritative sources.
2. Accepted product/user outcome and explicit current requirements.
3. Authoritative product, design-system, behavior, terminology and brand truth.
4. Actual platform and locale/script conventions.
5. User, task, content and usage-context reasoning.
6. Domain design principles.
7. Optional aesthetic suggestions and inspiration.

Preserve the accepted outcome through the closest compliant solution when constraints conflict. Surface only conflicts that materially change the result or require another owner. Existing expressive choices are not defects merely because they resemble a trend.

When an exact accessibility, platform, browser, legal/policy or product-contract requirement changes the decision, retrieve the current primary authority for the actual target. Keep durable principles local; use empirical findings for material open design questions within their applicability, not as mandatory requirements. Unavailable retrieval limits claims of exact compliance or empirical support, not useful bounded work.

## 2. Read only applicable guidance

Select sections that change the decision or evidence, or govern an applicable composition path, early enough to influence the work. Reuse applicable guidance already in context; cross-links identify owners, not mandatory reads.

| Decision needed | Canonical reference |
| --- | --- |
| Unresolved task/visual direction, reference fidelity, layout, icons, controls/copy/data, states or local reuse | [design-core.md](references/design-core.md) |
| Material accessibility, motion or interface-performance choices; interface critique, refinement or verification of material work | [review.md](references/review.md), relevant sections |
| Localization, multiple scripts, RTL/bidi or locale-sensitive numbers, dates, time zones, money, units and sorting | [internationalization.md](references/internationalization.md) |
| Persian language/script or Iranian-local behavior | [persian-rtl.md](references/persian-rtl.md), alongside applicable general internationalization guidance; RTL alone does not imply Persian/Iran |
| The actual target platform changes interaction, semantics, input or layout | [platforms.md](references/platforms.md), only the relevant target section |
| Novel, complex or consequential interaction; material uncertainty about user behavior, cognition, learning, recovery, research/evidence or prototype/test fidelity | [human-factors.md](references/human-factors.md) |
| Information structure, local versus destination navigation, search/filter/sort/facets, multi-step flows or composite widgets | [information-architecture.md](references/information-architecture.md) |
| User-facing permission, consent, privacy, consequential choice or deceptive/obstructive behavior | [trust-agency.md](references/trust-agency.md) |
| Reusable token/component contracts, themes, extension rules or system-wide migration | [design-systems.md](references/design-systems.md); local reuse alone does not require system architecture |
| AI materially mediates content, recommendations, decisions or actions | [ai-mediated.md](references/ai-mediated.md) |
| Shared-resource state, simultaneous editing, presence/locks/history or conflicts | [collaboration-concurrency.md](references/collaboration-concurrency.md) |
| Resize, multiple windows, restoration, fold/occlusion or input transitions change composition | [adaptive-contexts.md](references/adaptive-contexts.md) |
| Bounded work within another owner's active workstream; a distinct question benefits from a compatible specialist; explicit compatible user selection within scope; or standalone transfer of a distinct downstream responsibility to its owner | [composition.md](references/composition.md); preserve the assigned role and return control as appropriate |

## 3. Act through the established owner and capabilities

Implement authorized changes through the established stack and owner; write access grants no additional authority. When approval is required, show the affected experience and material states at fidelity sufficient for the decision before durable product changes. Reuse accepted design and proceed within authorization without repeating approval for settled work.

Return unresolved durable product, platform or engineering decisions to their owners; continue unaffected work. Deliver requested disposable prototypes through available isolated output even if the product is read-only, at necessary fidelity and separate from durable architecture. Visual preference alone does not justify a new dependency, framework or global design system.

Select source, edit, render, inspect, execute, persist and retrieve capabilities by task need, not vendor.

| Missing capability | Useful bounded result |
| --- | --- |
| Source access | Work from supplied artifacts; keep assumptions distinct from product facts |
| Product write access | For a product change, provide a patch or concrete implementation-ready guidance for the established stack |
| Rendering or interaction access | Use available source, images or observations; leave unseen states and unexercised behavior unverified |
| Test/command access | Describe necessary evidence without claiming checks ran |
| Persistent state | Reuse supplied authoritative truth; do not make chat a substitute source of truth |

## 4. Finish against the outcome

Use existing renders or isolated previews early when a visual or interaction uncertainty could change the design. Before completing material interface work, visually inspect the result and exercise the core task and relevant recovery when capabilities allow. Correct and recheck in-scope defects during authorized implementation. Match claims to evidence; missing access narrows conclusions.

Preserve truthful product facts and semantics; make representative prototype content unmistakable as such.

Return the usable result, material decisions and uncertainty affecting confidence or the next action. Use a format that serves the recipient; no ritual brief or narrated passes. A supported review with no material findings is valid.
