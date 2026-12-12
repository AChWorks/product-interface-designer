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

Trace entry, primary job, decision information, action and successful outcome. Ground the path in actual user roles, experience, frequency and use conditions where they change the design: an occasional user's orientation needs can differ from a practiced operator's efficiency needs. Identify what must be noticed or compared first and remain visible to decide safely. Remove avoidable steps, repeated input and competing decisions before styling; reveal secondary complexity without hiding needed context.

For a new or redesigned surface, translate task, product character, brand evidence and content into a visual concept: what should draw attention, what should feel familiar or distinctive, and which visual relationships reinforce that intent. Choose type, color, spacing rhythm, density, imagery and component expression together, not as isolated decorations. Frequent operations may favor stable comparison and direct actions; discovery or first use may benefit from more expressive focal points and spacious sequencing. Density, distinctiveness and ornament are independent choices.

When a material direction is unresolved, explore alternatives that vary the actual open decision: composition, information emphasis, interaction model or visual expression. Recoloring alone cannot solve a structural problem. Compare using the same real or clearly representative content, task, required states, platform and constraints; choose for task effectiveness, character, legibility and delivery trade-offs. When existing expression seems generic or dated, compare current relevant products or patterns, extracting useful qualities without copying their brand or mistaking popularity for usability. Use [human-factors.md](human-factors.md) to select evidence/fidelity when user behavior is uncertain. Show alternatives when requested or when they help the recipient decide.

If the main composition of a new or redesigned surface would serve unrelated tasks equally after only swapping names and colors, reconsider its task hierarchy, content and component expression rather than adding decoration. Familiar controls and shared settings patterns remain valuable when they fit. Use strong contrast or expressive form to direct attention, clarify state, afford interaction or communicate product character; preserve intentional expression. Record direction only when shared rationale helps.

## Reference fidelity

| Role of the reference | What to carry into the result |
| --- | --- |
| Close or high-fidelity implementation | Treat observable geometry, hierarchy, density, type character, color relationships, visible states and interaction cues as accepted requirements, subject to stronger product or mandatory constraints. Verify material fidelity against rendered evidence when available. |
| Inspiration | Extract useful rhythm, hierarchy, character, imagery treatment or interaction principles, then adapt them to the actual product. |
| Partial visual evidence | Use only what it shows. A screenshot does not establish hidden behavior, data rules, responsive states, factual claims or platform semantics. |

Preserve authoritative product content, terminology and identity when the reference contains unrelated placeholders. [review.md](review.md) owns evidence appropriate to fidelity claims.

## Hierarchy and layout

Establish a reading and action hierarchy with information order, scale, tonal contrast and space. Equal emphasis suggests comparable priority and can help deliberate comparisons. Balance visual mass around the focal hierarchy, not necessarily symmetrically. Use common alignment axes and deliberate margins/gutters; check optical alignment where mathematical centering looks wrong. Proximity, similarity and shared regions imply related meaning (Gestalt): choose whitespace, containers or separators to express real relationships, not merely decorate. Repeated cards or badges need a meaningful shared role.

When a surface is confusing, first reduce unnecessary visual competition, remove redundant labels or duplicate actions, and clarify grouping. Keep one dominant action in a decision area unless the task has genuinely co-equal outcomes. Adding another border or heading will not repair an unclear decision model.

Keep actions near their scope and align recurring roles. Keep labels/values/help/controls perceptually closer than independent groups; use role-based spacing and optical padding, not identical gaps. Avoid nested treatments that compete with the main hierarchy or filling empty space without a task or expressive purpose. Recompose for actual available space: preserve the primary task, action and necessary comparison rather than scaling the desktop layout or hiding indispensable content. Choose wrapping, stacking, a meaningful alternate representation or contained scrolling according to the content. Exercise realistic short/long content.

Prefer in-context interaction when it preserves orientation; interrupt only when the decision merits it.

## Typography and visual roles

Use incumbent typefaces for bounded changes. For new work, choose for content, script coverage, intended character, platform and delivery cost; verify availability, licensing and the actual weights/scripts that can ship. Derive the type hierarchy from content roles; distinguish headings, labels, body and numerical values by meaningful size/weight/contrast, not ornamental variation. Judge actual legibility: apparent size and letterforms, line measure, line height, spacing, contrast and weight at the intended density. Use aligned baselines and tabular numerals where repeated quantitative comparison benefits. Account for differing font/fallback metrics and reflow at supported text sizes; additional families or display treatments need a useful role. Script shaping, bidi and locale-specific typography belong to the relevant locale guidance.

Build color from semantic roles: surface, text, action, focus/selection, status and data. Reuse project tokens; balance hue, lightness, saturation and occupied area so accents attract attention where intended without competing with content or status. Judge actual color/background combinations in supported themes, not swatches alone; essential meaning needs a channel beyond color. Themes need deliberate role relationships, not mechanical inversion.

Use shape, border, shadow and elevation to express hierarchy, affordance or deliberate character, with optically coherent nested geometry. Imagery should explain, orient, demonstrate or express the product; choose subject, scale, cropping, aspect ratio and treatment to support composition and readable overlays, not fill a decorative slot. Preserve meaningful content when reframing for other sizes.

### Icon selection

Inspect icon availability on the actual surface. Reuse a fitting established/native set (e.g. loaded Font Awesome in WordPress or native Dashicons on compatible admin surfaces). If none fits, choose/propose a maintained compatible set or upstream subset based on stack, footprint and license; resolve material dependency/style choices with the owner. Library SVGs are valid; custom drawing needs an unmet semantic/brand need. Keep weight, scale, optical alignment, direction and meaning coherent; label ambiguous actions.

## Controls and interface copy

Name actions by what they do; show current state separately when the action label alone is ambiguous. Match control to semantics: binary toggles show state and change, single-choice options express exclusion, multi-select expresses independent selection, and commands execute rather than select. Use direct controls for frequent simple changes. Offer useful presets without excluding other valid values. Express ordinary choices in readable units/meanings (off, none, unlimited), not required sentinels. Give prominence by priority and consequence. Make available actions recognizable before interaction; distinguish action, passive content, selected and unavailable states with suitable cues. Where a row or card has a primary action and independent commands, keep their targets and effects unambiguous.

Group fields by task, not schema; distinguish fixed choice from editable suggestion. Associate persistent labels, requirements, help and errors. Define coherent control anatomy (label, value/input, affordance, supporting text); align related heights, baselines and icon slots. Reserve actual value space, prefixes/suffixes and native affordances for the field's direction, not merely the page direction. Fix conflicting shared spacing/padding at its owner rather than compensating per control. Size for content/use, reuse primitives, separate independent actions, retain valid input and collect only needed data.

Write in the user's domain language while preserving authoritative technical terms and identifiers where simplification would lose accuracy. Put decision-relevant information first. If lengthy instructions mainly explain ordinary controls, simplify the interaction before adding prose. Error, empty, blocked and permission states should offer the next useful step when one exists, without blame. Keep guidance beside its decision and use calm, unambiguous language where consequence or stress matters.

Keep messages translatable and intact when text expands; [internationalization.md](internationalization.md#messages-and-script-variation) owns variable, plural and script-sensitive construction.

## Data presentation

Start from the decision the data supports, not the available metrics. Prioritize actionable exceptions, comparison or overview as the job requires. Show material unit, scope, period and freshness; distinguish missing/unknown/partial data from a real zero or empty result. Choose the representation from the question it answers.

| Question | Useful representation |
| --- | --- |
| Exact values, aligned comparison, dense scanning or sorting | Table; also useful as an accessible equivalent |
| Repeated entities with a dominant reading order | List |
| Compare discrete magnitudes | Bars |
| Change over time | Lines |
| Spread and outliers | Distribution plot |
| Relationships between continuous variables | Scatter-style view |
| Rough share of a whole with few categories | Part-to-whole chart; use bars/table for precise comparison |

Maps, funnels, networks, gauges and similar specialized forms need a matching data structure or task. Keep visual comparisons truthful: comparable scales and time intervals where relevant, a meaningful baseline for magnitude encodings, explicit nonlinear or truncated scales, and visible distinctions for missing or estimated values. Provide direct labels, a table or a meaningful summary when exact interpretation or non-visual access requires it. Avoid ornamental charts or motion that makes comparison harder.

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

Cover material states: loading/progressive arrival, empty or partial data, overflow, validation/failure/retry, access limits, offline work, unsaved changes, unavailable actions, success and destructive recovery. Distinguish an accepted action, in-flight work, confirmed outcome and uncertain acknowledgement where they differ. Offer recovery that matches actual state; neither a delayed response nor a display failure proves an action failed. Do not invent backend behavior, permissions or undo.

For first use, get users to a meaningful action and teach features where useful. An empty-state action or working example may orient better than a tour; let experienced users skip optional education.

## Reuse and refinement

Reuse authoritative tokens, components and patterns with the smallest coherent extension. Keep local exceptions local; a single surface needing consistency does not warrant a new system. [design-systems.md](design-systems.md) owns reusable contracts and migration. Judge refinement against the task and realistic content/states, not novelty or quantity of visible changes.
