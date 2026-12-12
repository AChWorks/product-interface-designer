# Information Architecture and Findability

This reference owns interface structure, wayfinding and complex interaction-pattern choice. [human-factors.md](human-factors.md) owns usability confidence; [platforms.md](platforms.md) and [review.md](review.md) own target behavior and verification.

## Contents

[Structure](#information-structure) · [Wayfinding](#location-scope-and-return) · [Findability](#findability-controls) · [Flows](#multi-step-flows) · [Widgets](#complex-interaction-patterns)

## Information structure

Resolve user objects, tasks and relationships before choosing navigation. Distinguish hierarchy from peers, global destinations from local views and utility/account/help from task structure. Give concepts stable homes/domain labels; cross-links need not create conflicting taxonomies. Backend boundaries are not navigation.

| User intent | Interaction model |
| --- | --- |
| Switch modes or views of the same task/resource | Local controls, preserve draft/selection/context; no full reload or avoidable request with current data, no URL/history mutation for transient state |
| Open a meaningful independent destination or share/resume a specific state | Addressable state with direct entry, refresh and Back/Forward as applicable; update only needed regions when safely supported |
| Refresh stale/missing data or cross a real lifecycle/authority boundary | Fetch or navigate as needed; preserve usable context and native semantics, freshness, errors and recovery |

A tab or menu's appearance does not decide its addressability. Reselecting the active view need not navigate or refetch unless refresh is intended or data needs it. Preserve necessary native form, auth, download and lifecycle semantics; do not prescribe a SPA, framework or cache.

## Location, scope and return

Use the lightest wayfinding that makes current location, contained information, action/filter scope and return understandable. Stable navigation and active states help peers; breadcrumbs explain meaningful hierarchy; object titles should match navigation language. Contextual return can be more useful than hierarchy when preserving an interrupted task.

Keep platform Back useful; preserve meaningful position and refinements when returning from an item. Show search/filter scope when users could misread results.

## Findability controls

| Need | Useful choice |
| --- | --- |
| Small understandable set | Browsing may suffice |
| Known-item lookup or large heterogeneous corpus | Search with clear scope and result feedback |
| Narrowing by meaningful attributes | Filters |
| Repeated multi-attribute exploration | Facets when attributes and counts help decisions |
| Change order without excluding items | Sort |
| Repeated return to a useful state | Recent/saved views when persistence saves work |
| Resume discovery | Preserve query, filters, sort and context when safe and expected |

Use domain labels rather than database names. Distinguish an empty corpus from no matches. Expose active constraints and, when complexity warrants it, individual removal and the meaning of combined filters: intersection, alternatives, ranges or another actual model. Metadata alone does not justify a filter. Do not silently reset useful refinement state.

Search indexing, ranking, storage and backend query design remain outside interface ownership. Locale-sensitive matching belongs to [internationalization.md](internationalization.md).

## Multi-step flows

Use steps for real dependencies or review boundaries, not short independent forms. Show progress, branches and remaining work; permit earlier review/edit where allowed. Preserve valid input through errors and interruption; avoid repeated entry unless required.

For configuration/rule editors, expose the current expression in domain language: nested scope, all/any combinations, operators, units and actual empty/default/unknown meanings. Make common cases direct and complex cases editable without flattening valid semantics. Preserve valid children when regrouping or changing their combination; show the resulting meaning before commitment. Separate saved, draft, active/paused and test/preview state where distinct. Stage incomplete creation until its actual valid commit point, rather than saving/activating a placeholder on navigation. Define actual save/autosave effects.

During repeated edits/saves retain object, parent and position. Return directly when harmless; if dirty work would be lost, offer proportionate keep/discard/recovery. Cancel only the intended draft/subtask. Use authoritative facts for preview/test; make its draft or saved version, scope and actual effects clear, distinct from commitment. Handle expiry, partial completion and resumption from product truth.

## Complex interaction patterns

Prefer a native control when it expresses the need, then an established platform/accessibility pattern. Custom interaction needs a product reason and proportional usability evidence. Visual resemblance does not establish the correct behavior: selecting a value need not be a menu, tabular data need not be an interactive grid, hierarchy need not be a tree, and a temporary surface need not be modal.

Complex widgets couple semantics, focus, keyboard, state and announcement. Use current target documentation for native controls and current W3C/WAI-ARIA Authoring Practices plus applicable standards for web composite widgets when implementation or review depends on exact behavior. Adding ARIA roles does not repair a wrong interaction model.

For novel patterns, minimize unnecessary novelty and define understandable state, escape and recovery. Drag/drop needs clear selection, destination, outcome, failure/recovery and appropriate keyboard/assistive alternatives. Keep exact keyboard maps, role recipes and platform APIs with their current authority rather than copying them into this Skill.
