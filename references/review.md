# Interface Review

This reference owns evidence, visual/interaction QA and design-time accessibility, motion and interface-performance choices. Apply relevant guidance before a design choice becomes expensive to reverse; select concerns, not ordered passes.

## Contents

[Scope and judgment](#scope-and-judgment) · [Evidence](#match-evidence-to-the-claim) · [Rendered behavior](#implementation-and-rendered-behavior) · [Accessibility](#accessibility-and-interaction) · [Motion/performance](#motion-loading-and-performance) · [Diagnosis](#connect-observation-correction-and-evidence) · [Completion](#correct-and-report)

## Scope and judgment

| Change | Sufficient review scope |
| --- | --- |
| Local correction | Changed control/surface and affected states |
| Material surface change | Representative content, sizes, interactions and accessibility concerns |
| Shared system or redesign | Representative surfaces, shared patterns and cross-surface effects |

Judge against the accepted outcome, product/design truth, actual platform/locale and change scope. Separate a **defect** that contradicts these requirements or breaks use, a **risk** that needs stronger evidence, and a **subjective alternative** that is another defensible choice. A preferred style is not evidence that intentional product character is wrong.

## Match evidence to the claim

| Evidence | What it can establish |
| --- | --- |
| Authoritative requirements, tokens, components and behavior | The intended result and constraints |
| Source, styles, structure, state logic and fixtures | Implementation facts and likely failure points |
| Running UI, screenshots and exercised interactions | Observed layout or behavior at those states and sizes |
| Measurement, accessibility tools and actual assistive/input exercise | Findings within the method and coverage used |
| Actual user/task evidence | Usability observations within the tested users, tasks and context; broader claims need appropriate evidence |

Source cannot prove rendered typography/overflow; screenshots cannot prove unseen behavior; automated accessibility checks and working renders cannot establish full accessibility or usability. [human-factors.md](human-factors.md) owns deeper task evidence.

Choose representative content/states/sizes that expose likely failures, not a fixed matrix. An early rendered slice of the actual difficult interaction or composition can discriminate designs better than a fully implemented ideal state. Distinguish visual inspection, automated checks and unseen states. Missing capability narrows claims.

## Implementation and rendered behavior

Static inspection can reveal unreachable conditional states, inappropriate semantics, fragile fixed dimensions, inconsistent shared patterns or missing async/recovery handling. A fixed size or absolute position is a risk only when it conflicts with the actual content or behavior; confirm rendering-dependent conclusions when possible.

In the running result, exercise the task from entry to outcome and material recovery, not isolated controls alone. Select acceptance-relevant concerns:

- **Hierarchy and craft:** inspect the whole composition before details. Trace where attention goes, what is grouped, what can be scanned and what competes with the primary information/action. Compare with accepted direction, relevant alternatives or neighboring surfaces; identify specific mismatches in focal hierarchy, balance, spacing/alignment, density, color roles or component expression. A reduced view can reveal competing visual anchors; judge readability and optical detail at actual use size. Treat perceived attention paths as design hypotheses unless observed with users.
- **Controls and typography:** inspect actual fonts/weights, reading measure, line spacing and baseline relationships, mixed scripts, readable associated labels/help/errors; inspect field/icon/text clearance, centering, direction, native affordances and focus/selection/status in supported themes. Measure suspected geometry failures rather than inferring from source.
- **Layout and reflow:** representative long/localized content, text scaling and narrow/wide compositions preserve information and operation; inspect affected scrolling, overlays, crop and sticky/fixed content.
- **Navigation and continuity:** exercise relevant local switches, destinations, direct entry and Back/Forward. Observe URL/history, document/region updates, necessary requests/freshness, focus/scroll and draft continuity, not just menu appearance.
- **State and recovery:** exercise relevant loading, partial/empty, unavailable, error/retry and success states. In editors check save/preview, clean versus dirty exit, canceled partial creation and retained context; async updates must not erase valid work or misstate acceptance.

Exercise affected orientation/input transitions where supported.

## Accessibility and interaction

Use the applicable accessibility model and current authority for exact requirements. Plan the supported perception and input paths when choosing layout, controls and state transitions, not after styling. Verify relevant contrast/non-color meaning, media alternatives, text reflow, meaningful names/roles/states, logical focus order, visible unobscured focus, usable targets, associated errors and exposed status updates.

Exercise required actions with the actual keyboard, touch or assistive paths available. Essential information must not depend on hover alone. Gesture/drag-only operations need an alternative unless the gesture is genuinely essential. Dialogs, sheets and overlays must handle focus entry, containment and restoration appropriately for their platform without trapping users behind visual layers.

For materially demanding or unfamiliar paths, inspect whether next actions, orientation and earlier input remain available during interruption or error; exercise relevant recovery. Use [human-factors.md](human-factors.md) for cognitive usability and user evidence.

Check the interaction states that exist on the target: focus, hover, pressed, selected, unavailable, in-flight, success, failure and recovery. Look for misleading action cues, dead clickable areas, conflicting nested targets, changed action meaning during loading or disabled actions whose material reason/recovery cannot be found. Do not infer these behaviors from appearance alone.

## Motion, loading and performance

Motion should explain cause/effect, preserve orientation, confirm state or serve intentional product character. Keep frequent interactions calm enough for repeated use; rare meaningful moments may support more expression. Reuse recognizable motion for the same meaning, with movement connected to the control/state users track.

Verify immediacy for direct manipulation, appropriate timing/easing, understandable choreography and interruption by new input. Respect reduced-motion preferences and applicable pause/stop requirements. Avoid rigid external timing presets and nonessential autoplay that competes with the task.

Fast operations should not flicker; slow operations should show real progress without invented certainty. Preserve action context and user input, reserve space to limit layout shift, keep recovery available, and avoid blocking the whole interface for a local busy region.

Flag evident UI cost such as oversized media, excessive font/asset loading, unbounded large lists, repeated layout measurement, expensive animation or gratuitous dependencies. Prefer efficient transformations where practical, but use measurement for quantitative performance claims. Backend/system performance remains with its owner.

## Connect observation, correction and evidence

Diagnose a concrete failure and choose the smallest correction that serves the task. Examples clarify that relationship; they are neither a required output table nor universal style rules.

| Observation | Decision | Evidence that matters |
| --- | --- | --- |
| Long translated labels overlap an action at a supported narrow width | Let content grow or recompose the affected control group; preserve meaningful labels | Render relevant long content at that width and with supported text scaling |
| Search icon overlaps an LTR identifier inside an RTL form | Reserve the control's real leading slot; align the glyph and text without reversing the field or hiding native affordances | Inspect the rendered mixed-direction field and measure clearance if needed |
| Switching local resource views reloads the shell or drops an unsaved draft | Keep the local state/context; reserve navigation history and fresh fetches for meaningful changes | Exercise switches and Back/Forward where applicable; observe document, requests and draft |
| Equally emphasized dashboard tiles conceal the exception users must act on | Change relative prominence and grouping around the task, preserving needed comparisons | Inspect the rendered focal hierarchy; observe finding and acting on the exception when claiming usability |
| An approved expressive brand remains legible and supports the task | Preserve it; resemblance to a trend is not a defect | Authoritative design intent and the relevant rendered result |

A visual correction cannot resolve unknown product behavior. Return that material decision to its owner instead of designing around an invented rule.

## Correct and report

During authorized implementation, correct clear in-scope defects and recheck the affected result. A consulted reviewer returns findings and control. Stop at the supported quality bar, not unrelated redesign or manufactured findings.

Prioritize user harm or blocked tasks, accessibility/interaction failures, broken layout/state behavior, contradictions with product truth, then material polish. Keep subjective alternatives distinct.

A useful finding connects the affected surface, observation, user consequence, smallest justified correction and supporting evidence. Mention missing authority or evidence only when it changes confidence or the next action. A supported review with no material findings is valid.
