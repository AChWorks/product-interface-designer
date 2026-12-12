# Core Interface Design

Use the relevant sections for product-interface decisions. Change scope and authority come from SKILL.md; platform, locale and verification detail remain with their dedicated owners.

## Contents

[Scope](#change-scope) · [Direction](#product-direction) · [Fidelity](#reference-fidelity) · [Hierarchy/layout](#hierarchy-and-layout) · [Typography/visual roles](#typography-and-visual-roles) · [Icons](#icon-selection) · [Controls/copy](#controls-and-interface-copy) · [Data](#data-presentation) · [Feedback/states](#feedback-and-non-ideal-states) · [Reuse/refinement](#reuse-and-refinement)

## Change scope

| Accepted work | Design decision |
| --- | --- |
| New interface or surface | Derive task structure and visual direction from product truth; extend existing visual language where appropriate. |
| Targeted modification | Preserve incumbent tokens, type, components, information architecture, interaction vocabulary and terminology except where the accepted change requires adjustment. Make the smallest coherent change. |
| Redesign | Deliberately reconsider composition, type, color, density, imagery, component expression and motion. Retain product capabilities, content semantics, validated terminology, business rules, integrations and mandatory constraints unless their authoritative owner changes them. Recoloring the old layout may not solve the accepted problem. |

## Product direction

Trace the user's entry, primary job, decision information, action and resulting state. Remove avoidable steps, repeated input and competing decisions before styling. Keep frequent actions/feedback within reach and reveal secondary complexity when useful. Choose density and prominence from frequency, consequences, content and input context.

For new work, choose type, hierarchy, color, spacing rhythm, imagery and component expression together from product character, brand evidence, real content and use. A console can be dense and distinctive; an introduction spacious and expressive. Aim for contemporary craft, not a prescribed trend. If direction is weak or uncertain, compare relevant alternatives or current references and adapt useful qualities. Use realistic content to expose layout/state problems.

Reconsider generic layouts or default controls that fail the task/product rather than adding decoration. Preserve intentional character and familiar useful conventions. Each visual device needs meaning, affordance or deliberate expression. Record direction only when shared rationale helps.

## Reference fidelity

| Role of the reference | What to carry into the result |
| --- | --- |
| Close or high-fidelity implementation | Treat observable geometry, hierarchy, density, type character, color relationships, visible states and interaction cues as accepted requirements, subject to stronger product or mandatory constraints. Verify material fidelity against rendered evidence when available. |
| Inspiration | Extract useful rhythm, hierarchy, character, imagery treatment or interaction principles, then adapt them to the actual product. |
| Partial visual evidence | Use only what it shows. A screenshot does not establish hidden behavior, data rules, responsive states, factual claims or platform semantics. |

Preserve authoritative product content, terminology and identity when the reference contains unrelated placeholders. [review.md](review.md) owns evidence appropriate to fidelity claims.

## Hierarchy and layout

Make the intended reading and action order apparent through information order, grouping, alignment, type, spacing and emphasis. Containers, cards, borders, labels and badges should express grouping, state, sequence or affordance. Equal visual weight implies equal importance; repeated cards are useful only when that relationship is real.

When a surface is confusing, first reduce unnecessary visual competition, remove redundant labels or duplicate actions, and clarify grouping. Keep one dominant action in a decision area unless the task has genuinely co-equal outcomes. Adding another border or heading will not repair an unclear decision model.

Keep actions near context, line widths readable and spacing deliberate. Related labels/values/help/controls belong closer than independent groups; reuse role-based spacing, alignment and optical padding, not identical gaps. Empty space should serve composition. Exercise short/typical/long content and recompose for available space.

Prefer in-context interaction when it preserves orientation; interrupt only when the decision merits it.

## Typography and visual roles

Use incumbent typefaces for bounded changes. For new work, choose for content, script coverage, intended character, platform and delivery cost; verify availability, licensing and the actual weights/scripts that can ship. Keep an intentional scale and weight range, with readable body text and clear labels at the real density. Additional families or display treatments need a useful role. Script shaping, bidi and locale-specific typography belong to the relevant locale guidance.

Build color from semantic roles: surface, text, action, focus/selection, status and data. Reuse project tokens; place accents where attention or identity is earned. Essential meaning needs a channel beyond color. Themes need deliberate role relationships, not mechanical inversion.

Use shape, border, shadow and elevation to express relationships, with optically coherent nested geometry. Imagery should explain, orient, demonstrate or express the product; choose cropping, aspect ratio and treatment intentionally.

### Icon selection

Inspect icon availability on the actual surface. Reuse a fitting established/native set (e.g. loaded Font Awesome in WordPress or native Dashicons on compatible admin surfaces). If none fits, choose/propose a maintained compatible set or upstream subset based on stack, footprint and license; resolve material dependency/style choices with the owner. Library SVGs are valid; custom drawing needs an unmet semantic/brand need. Keep weight, scale, optical alignment, direction and meaning coherent; label ambiguous actions.

## Controls and interface copy

Use consistent labels exposing action, state and consequence. Match control to semantics: binary toggles show state and change; distinct choices/multi-select show options and selection. Offer useful presets without excluding other valid values. Express ordinary choices in readable units/meanings (off, none, unlimited), not required sentinels. Give prominence by priority and consequence.

Group fields by task, not schema; distinguish fixed choice from editable suggestion. Associate persistent labels, requirements, help and errors. Align related heights, baselines and icon slots; reserve value space, prefixes/suffixes and native affordances for actual direction. Size for content/use, reuse primitives, separate independent actions, retain valid input and collect only needed data.

Write in the user's domain language while preserving authoritative technical terms and identifiers where simplification would lose accuracy. Put decision-relevant information first. If lengthy instructions mainly explain ordinary controls, simplify the interaction before adding prose. Error, empty, blocked and permission states should offer the next useful step when one exists, without blame. Keep guidance beside its decision and use calm, unambiguous language where consequence or stress matters.

Write complete localizable messages with variables/counts separate from sentence structure; allow reordering and expansion instead of assembling fragments or abbreviating to protect a brittle layout. Locale-specific wording belongs to the locale owner.

## Data presentation

Choose the representation from the question the data answers.

| Question | Useful representation |
| --- | --- |
| Exact values, aligned comparison, dense scanning or sorting | Table; also useful as an accessible equivalent |
| Repeated entities with a dominant reading order | List |
| Compare discrete magnitudes | Bars |
| Change over time | Lines |
| Spread and outliers | Distribution plot |
| Relationships between continuous variables | Scatter-style view |
| Rough share of a whole with few categories | Part-to-whole chart; use bars/table for precise comparison |

Maps, funnels, networks, gauges and similar specialized forms need a matching data structure or task. Provide direct labels, a table or a meaningful summary when exact interpretation or non-visual access requires it. Avoid ornamental charts or motion that makes comparison harder.

## Feedback and non-ideal states

Choose feedback by significance, persistence, scope, actionability and interruption cost.

| User need | Appropriate starting point |
| --- | --- |
| Understand or repair a local condition | Feedback beside the affected object/control |
| Notice a routine confirmation that can safely disappear | Transient feedback |
| Understand an ongoing condition affecting current work | Persistent surface-level message |
| Make an immediate decision whose consequence warrants blocking context | Alert or modal-style decision |
| Receive timely, useful information while away from the product | System notification, subject to target-platform behavior and permission |

Do not bury a material failure or recovery action in a disappearing message, or turn routine success into repeated interruption. Exact delivery behavior belongs to the platform; consequential choice and consent belong to [trust-agency.md](trust-agency.md).

Cover states material to the accepted flow: loading/progressive arrival, empty or partial data, overflow, validation/failure/retry, access limits, offline work, unsaved changes, unavailable actions, success and destructive recovery. Explain what happened and the next possible action without inventing backend behavior, permissions or undo.

For first use, get users to a meaningful action and teach features where they become useful. Empty states or working examples may orient better than a tour. Let experienced users skip education unless a real setup or safety requirement prevents it; do not force an educational sequence before ordinary access.

## Reuse and refinement

Reuse authoritative tokens, components and patterns; make only the coherent extension the current task needs. Keep local exceptions local. A new taxonomy, component library or governance process is justified by continuing reuse, not by a single surface needing consistency. [design-systems.md](design-systems.md) owns system-level contracts and migration.

Refine against the product task: clear hierarchy, coherent expression, realistic content/states and the accepted scope. Remove unhelpful competition before adding detail. A generic component pattern should not substitute for information architecture, and a local correction should not redesign neighboring surfaces. When the requested result is supported, further novelty or visible change is unnecessary.
