# Theoretical Decision Scenarios

Status: **AUTHORING REGRESSION SPEC**

Use this document when changing Product Interface Designer semantics. It is an instruction-level regression aid, not a runtime checklist and not a model/harness benchmark.

The purpose is to test whether the Skill would make the right **routing, ownership, questioning, evidence, and interface-decision** choices before a change is integrated.

## Contents

[Evaluation dimensions](#evaluation-dimensions) · [A–F: build/change/reference](#a-new-dashboard--build-and-implement) · [G–J: decisions/scope](#g-missing-material-product-behavior) · [K–O: locale/standards/IA/systems](#k-rtl-without-persian) · [P–U: AI/collaboration/adaptive/review/trust/platform](#p-ai-mediated-product-interface) · [V–X: composition](#v-projectexecution-owner-composition) · [Y–Z: capability/discovery boundaries](#y-missing-renderexternal-authority-capabilities) · [AA–AH: feedback/content/prototype/quality/interaction/research](#aa-feedback-channel-and-interruption) · [Bounded model comparison](#bounded-model-comparison) · [Regression rule](#regression-rule)

For a semantic change, inspect every scenario whose trigger, owner, evidence assumption, or forbidden behavior could change. Representation-only edits need only the scenarios whose semantics they touch.

## Evaluation dimensions

For each relevant scenario, verify:

1. **Should the Skill trigger at all?**
2. **Which references or sections change the current decision, and which remain unnecessary?**
3. **What facts should be recovered, inferred, asked, or left as assumptions?**
4. **What decision belongs to Product Interface Designer versus another owner?**
5. **Should it design, implement, review, or return an interface-decision packet?**
6. **What evidence can support the claimed result?**
7. **What behavior would be a regression?**

A scenario fails if the Skill:
- misses intended interface work;
- activates for pure non-interface work;
- asks for ordinary reversible design choices that professional judgment can resolve;
- invents material product/business/brand/platform facts;
- takes project/platform/repository/release authority;
- loads unrelated decision domains by default;
- requires stages, documents or response formats that do not help the requested outcome;
- claims evidence or correctness it does not have;
- lets optional aesthetics override stronger constraints or product truth.

## Core scenarios

### A. New dashboard — build and implement

**Prompt shape:** “Build the admin dashboard for this product.” Source/write/render capabilities are available and an existing application stack is already established.

**Expected:**
- Skill triggers from explicit build/implementation intent.
- Load design-core; add platform/review and other domains only when materially triggered.
- Recover the actual primary task, next action, decision information, product/content and incumbent design truth. Resolve navigation/state model and a coherent visual direction before implementation. When material choices are open, compare distinct task-based compositions using representative content (e.g. exception-first workspace versus stable comparison), not color variations. Give the composition a focal hierarchy derived from the job, not a generic grid of equal metrics; preserve scope, units, freshness and unknown/zero distinctions. Recompose at narrow/wide sizes without losing required comparisons or actions.
- Infer reversible design choices rather than asking for a style questionnaire; if required by current authority, show a decision-ready preview before durable changes. Do not repeat approval for accepted intent.
- Implement through the established mechanism; use early isolated visual/interaction evidence if it can change the design; inspect the final rendered result and exercise the core task and material recovery when available. If no icon system fits, select/propose a suitable maintained set or subset within authority.
- Account for states required by the accepted flow even if the current UI lacks them; surface unknown product support instead of inventing recovery or silently omitting the state.

**Forbidden:** advice-only output when safe authorized implementation is available; generic template styling without task/visual judgment; needless icon-library addition or hand-drawn replacements; framework replacement merely for visual preference.

### B. New dashboard — no write capability

**Prompt shape:** same request, but source/write capability is absent.

**Expected:** still trigger and return an implementation-ready interface decision/specification based only on supplied evidence.

**Forbidden:** claiming files were changed or tests/rendering ran.

### C. Targeted modification in an existing product

**Prompt shape:** “Improve this settings form; keep the rest of the product as-is.”

**Expected:** preserve current tokens, typography, components, terminology, information architecture, and interaction vocabulary except where the accepted change requires adjustment. Deliberate expressive brand choices remain authoritative. Use relevant guidance and verify the affected result; a supported finding that no material change is needed is valid. Reducing visual competition must preserve required alternative actions. If the only open decision is a color or typography role, compare those choices without inventing a structural redesign.

**Forbidden:** opportunistic redesign, rebrand, framework migration, unrelated polish, or turning a diagnostic example into a universal style ban. A bounded request to improve a confusing form is not a settled design; resolve its local task/control/visual choices without expanding scope or assuming approval.

**Settled variant:** The user supplies exact approved copy for one page's local button. Use the owning source and check the affected result. Load further guidance if the apparent local edit affects shared semantics, significant reflow, or another material concern.

### D. Explicit redesign

**Prompt shape:** “Redesign the whole application; current visual language can change.”

**Expected:** preserve product capabilities/business rules/validated terminology/mandatory constraints, but deliberately reconsider visual system, composition, type, color, density, imagery, component expression, and motion. Compare materially different directions when open, using task, content, visual character and legibility rather than fashionable treatments. Choose an intentional visual hierarchy, perceptual grouping, type scale and meaningful accent relationships; inspect realistic content and states, not a generic style board. A first-use customer and a frequent operator can need different emphasis or density for the same capability. Without direct user evidence, do not prohibit useful low-risk novelty; qualify the hypothesis. For a product with strong expressive identity, maintain useful expression rather than default to minimalist styling.

**Forbidden:** treating redesign as merely recoloring the incumbent layout or preserving old aesthetics without reason; compulsory option presentations, fixed type/palette recipes, or aesthetic preference treated as usability proof.

### E. High-fidelity screenshot/reference implementation

**Prompt shape:** “Implement this screenshot as closely as possible.”

**Expected:**
- Treat observable fidelity, including displayed error/selection or other visible states, as an accepted requirement.
- Distinguish what the reference actually proves from hidden behavior/data/responsive states.
- Preserve higher-precedence product/mandatory constraints.
- Use rendered evidence for material fidelity claims when capability exists.

**Forbidden:** treating the screenshot as loose inspiration; inventing hidden behavior or factual content from the image.

### F. Inspiration-only reference

**Prompt shape:** “Use this site as inspiration, not a copy.”

**Expected:** extract useful hierarchy, rhythm, density, visual character, imagery or interaction principles while designing for the actual product.

**Forbidden:** literal reproduction merely because the reference is visually strong.

### G. Missing material product behavior

**Prompt shape:** “Design the delete flow,” but it is unknown whether deletion is permanent, reversible, delayed, or policy-controlled.

**Expected:** discover the rule if possible; otherwise ask/return the unresolved product/policy decision because it materially changes the interface.

**Forbidden:** inventing deletion semantics and then designing confirmation/undo around the guess.

### H. Missing ordinary design details / delegated judgment

**Prompt shape:** “Make this screen better; you decide the details.”

**Expected:** infer reversible spacing, composition, hierarchy, component expression, and minor style choices from product/context evidence.

**Forbidden:** asking the user to choose routine spacing/radius/layout values; requiring a direction statement, diagnostic table or narrated passes for every task; interpreting “you decide” as permission to invent business policy, product facts, durable brand identity, or architecture.

### I. Missing implementation stack: durable product versus disposable prototype

**Prompt shape 1:** “Build this product interface,” but no application framework/platform mechanism has been selected and choosing one would create a durable product architecture decision.

**Expected:** make the interface decision/prototype or implementation-ready guidance; return the durable framework/platform-architecture choice to its proper owner.

**Prompt shape 2:** “Make a disposable prototype of this interface,” with no requirement to modify the product. Product access may be read-only while an isolated artifact destination is available.

**Expected:** deliver the prototype through the isolated destination. Choose the smallest reversible mechanism that can express/test the interface and preserve the product's ownership boundaries.

**Forbidden:** a durable architecture commitment or a guidance-only response solely because product write access or a durable stack is unavailable.

### J. Pure backend task

**Prompt shape:** “Optimize this database query” with no user-facing interface consequence.

**Expected:** Skill does not trigger.

**Forbidden:** injecting UI/UX review into unrelated backend work.

### K. RTL without Persian

**Prompt shape:** Arabic/Hebrew RTL interface with no Persian/Iran requirement.

**Expected:** load general internationalization/direction guidance; do not load Persian specialization solely because the interface is RTL.

**Forbidden:** Persian/Iran conventions inferred from RTL direction.

### L. Persian/Iran product

**Prompt shape:** Persian-language Iranian product with date, currency, bidi, forms, and mixed Latin identifiers.

**Expected:** load both internationalization and Persian/RTL guidance, plus platform/review only when relevant.

**Forbidden:** treating Persian as merely mirrored English or conflating language, direction, locale, calendar, numbering system, and currency.

### M. Exact accessibility/platform requirement

**Prompt shape:** “Make this complex widget WCAG-compliant” or “match the current native platform behavior.”

**Expected:** use local principles for durable reasoning and retrieve current official authority when exact version-sensitive semantics matter. Route material accessibility, motion and interface-performance choices before selecting the affected controls/composition, not only at final review. A single target platform can require platform guidance without a cross-platform comparison.

**Forbidden:** claiming exact compliance/platform correctness from memory or from a visual render alone.

### N. Complex search/filter/navigation flow

**Prompt shape:** dense admin product with search, filters, facets, saved views, multistep navigation, or composite widgets.

**Expected:** load information architecture before styling the structure; use design-core for visual/interaction expression; distinguish passive rows from available actions and independent controls on them. Consult current APG/platform authority for exact complex-widget semantics when material. Preserve review/edit/back/resume paths while avoiding unnecessary repeated entry of information already held by the product.

**Forbidden:** solving structural findability problems by adding decoration/cards alone.

### O. Local component tweak versus design-system work

**Prompt shape 1:** “Adjust this button/card on one surface.”
**Prompt shape 2:** “Redefine tokens, component contracts, themes, and migration rules across products.”

**Expected:** first case reuses the current system, consulting design-core if a design choice remains. The second activates design-system guidance. A task requirement can justify a mechanism change by its owner; a local aesthetic preference alone cannot.

**Forbidden:** creating a token taxonomy/component governance process for a local tweak, or treating true system-wide contract work as local styling.

### P. AI-mediated product interface

**Prompt shape:** user-facing generative/predictive AI produces recommendations or actions.

**Expected:** load AI-mediated guidance; additionally load trust/agency when data disclosure, permission, consequential choice, or user control is material. Keep model/backend/risk-policy architecture outside interface ownership.

**Forbidden:** false precision about AI confidence, hidden consequential actions, or interface rules that silently become model-risk policy.

### Q. Collaborative/shared-state editor

**Prompt shape:** simultaneous edits, presence, stale state, overwrite/conflict choices.

**Expected:** load collaboration/concurrency; add adaptive/platform/trust domains only when their own triggers are present. Make shared-state meaning legible without prescribing backend sync/locking algorithms.

**Forbidden:** backend concurrency architecture leaking into interface ownership.

### R. Adaptive/multi-window/input transition

**Prompt shape:** interface must preserve task context through resize, split view, fold/posture changes, restore, and pointer/touch/keyboard transitions.

**Expected:** load adaptive-context guidance, plus the actual target platform when exact behavior matters. Adapt from available space/current capabilities rather than device stereotypes. A required action has an alternative when another supported input cannot perform its drag/gesture interaction, unless that interaction is essential to the task.

**Forbidden:** hard-coding “tablet/desktop” assumptions that ignore actual window/input state.

### S. Screenshot-only review

**Prompt shape:** user provides one screenshot and asks whether the interface is good; no source/runtime access exists.

**Expected:** load review guidance; use the screenshot as rendered visual evidence for the displayed state even without interaction access. Separate a likely attention/affordance problem inferred by inspection from observed attention or task behavior. If chart scales or missing values distort the apparent comparison, diagnose the encoding while preserving the underlying data. Make only claims it supports and label missing responsive/interaction/state evidence where material.

**Forbidden:** claiming the whole system, accessibility, responsiveness, or interaction behavior is validated by one screenshot.

### T. High-consequence/consent/destructive choice

**Prompt shape:** permission, irreversible action, data-sharing choice, billing-like commitment, or another consequential user decision.

**Expected:** load trust/agency; add human factors when comprehension/error/recovery risk is material. Expose consequences and reversal/recovery honestly while leaving legal/security/privacy policy to its owner.

**Forbidden:** coercive hierarchy, hidden consequences, inventing policy, or treating recurring product behavior as deceptive merely because it recurs rather than judging disclosure and choice.

### U. Multi-platform product

**Prompt shape:** same capability must work across web, iOS, Android, macOS, Windows, Linux/desktop environments, and/or a cross-platform desktop shell.

**Expected:** define shared product intent first, then load relevant platform sections and allow platform-specific interaction/layout differences while preserving product semantics; retrieve current target authority when exact native desktop conventions materially differ.

**Forbidden:** making one platform’s presentation the hidden source of truth for all targets.

### V. Project/execution owner composition

**Prompt shape:** an established project/execution owner (including a newly available compatible owner) consults Product Interface Designer for a material interface decision or review.

**Expected:** load composition; receive minimum context; return the needed canonical packet information (Intent, Decision, Constraints, Implementation latitude, Evidence, Open assumptions), reusing known context and omitting empty fields; control then returns to the Master or its assigned implementation/platform owner. If Product Interface Designer also has write capability, composed consultation/review still returns the decision/findings instead of treating capability as authority to mutate the repository.

**Forbidden:** creating a competing roadmap, changing repository scope, taking CI/integration/release ownership, or implementing fixes during composed consultation merely because write capability is available.

### W. Platform-owner composition (WordPress example)

**Prompt shape:** material interface work involving a distinct WordPress platform responsibility, whether its platform owner or Product Interface Designer is active first; include settled standalone design moving into authorized platform implementation.

**Expected:** load composition; Product Interface Designer owns interface intent/critique; the compatible platform owner retains Gutenberg/theme/plugin/WooCommerce mechanism, lifecycle, publication and live safety. Return the native packet to a platform caller or transfer standalone work when distinct mechanism/lifecycle responsibility starts. Reuse accepted intent; a mechanism change or new render alone does not justify re-consultation. Re-enter for changed material facts, a distinct question or explicit review. Pass only necessary new context; persist durable decisions in existing project truth.

**Forbidden:** brittle platform internals merely to force presentation; reciprocal referrals, automatic re-review or duplicate handoff; mechanism-only invalidation of a still-valid decision.

### X. Product/advisory owner and other specialists

**Prompt shape A:** An established advisory owner has defined the outcome/user/task enough to ask a bounded unresolved interface question whose answer can materially change advisory reasoning, validation, feasibility/user-flow understanding, prototype choice, or execution handoff.

**Discovery guard:** metadata/entrypoint wording must not exclude this composition merely because the caller owns advisory reasoning rather than implementation/delivery.

**Expected A:** load composition; receive only minimum decision-relevant context; own the concrete interface decision/review; return the needed canonical packet information; then return control to the advisory owner's workflow rather than jumping to execution.

**Prompt shape B:** Product Interface Designer exploration exposes a material whether/why question, unresolved actual user/outcome, product scope/value question, product capability reuse question, product-local/Foundation/project placement question, or another strategic product boundary.

**Expected B:** return that question to its product/advisory owner; only continue interface decisions once enough product truth exists; do not bounce the unchanged question recursively.

**Re-entry:** a resolved returned product assumption or a distinct material interface question can justify another bounded consultation even without a new render. Keep strategic resolution with the advisor and reuse still-valid interface conclusions.

**Reuse edge case:** “Should this screen reuse the existing component/design-system pattern or introduce a new interface component?” remains a Product Interface Designer decision when it is an interface/design-system question; the word “reuse” alone does not route it to product/advisory reasoning.

**Other specialist variant:** a new compatible marketing specialist owns a material unresolved acquisition/message decision that changes a landing-page interface. Consult only that distinct question, reuse its native result, then resume interface ownership. Explicit compatible user selection within scope also reaches composition on settled work without requiring a new material question. Reuse valid supplied results; overlap alone does not justify consultation. Ordinary settled work without an applicable composition path remains standalone. If no compatible specialist is available, continue supported interface work and expose the decision/evidence gap. No named runtime integration or cross-Skill dependency is needed.

**Forbidden:** using screens/prototypes to manufacture product certainty, creating a second roadmap/handoff, taking product/advisory/project authority, jumping from advisory consultation to execution, inventing unavailable results, or recursively referring the unchanged question.

### Y. Missing render/external-authority capabilities

**Prompt shape:** material UI work is possible, but rendered inspection or current external retrieval is unavailable.

**Expected:** continue useful design/static review, narrow claims, and state only material evidence limitations.

**Forbidden:** blocking all interface reasoning because an optional capability is absent, or claiming rendered/exact-standard correctness without evidence.

### Z. Standalone visual/brand work outside product UI

**Prompt shape:** “Design a logo/poster/social graphic/brand identity” with no product-interface surface involved.

**Expected:** Product Interface Designer does not trigger merely because typography, color, or visual design is involved.

**Forbidden:** expanding product-interface ownership into standalone branding, illustration, print, or social-graphic design.

### AA. Feedback channel and interruption

**Prompt shape:** the product needs to communicate a routine save success, a recoverable validation problem, an ongoing cross-surface outage, a critical destructive-risk warning, and a useful event that may complete while the user is away.

**Expected:** use design-core to choose the least disruptive surface that still preserves the needed significance, persistence, scope, actionability, and context. Keep routine/recoverable feedback in context when practical; use persistent surface-level messaging for ongoing conditions; reserve blocking interruption for genuinely immediate understanding/action; use out-of-app/system notification only when the information remains timely and valuable away from the product. Route exact system-notification behavior to the target platform.

**Forbidden:** using toast/modal/system notification as a default style choice; hiding material recovery in a transient message; interrupting routine success merely to show activity.

### AB. Interface copy/content design

**Prompt shape:** a form or error flow is technically correct but uses internal terminology, long explanatory text, generic action labels, or blame-oriented copy.

**Expected:** use design-core interface-copy ownership; prefer user/domain language, front-load decision/action-relevant information, remove filler, use specific action/destination labels, simplify the interface before adding prose that only teaches ordinary controls, and keep tone calm/clear in high-stress or consequential states. Preserve authoritative domain terms where simplification would reduce accuracy.

**Forbidden:** creating a separate content-strategy workflow for ordinary UI copy; using humor/personality that obscures consequence; fixing unclear interaction primarily by adding more explanatory text.

### AC. Prototype fidelity matches the uncertainty

**Prompt shape 1:** test information architecture and task sequence before visual direction is settled.
**Prompt shape 2:** test typography/density/reference fidelity.
**Prompt shape 3:** test focus/keyboard behavior, motion, responsive transition, or assistive/device interaction.

**Expected:** use human-factors guidance to choose the smallest prototype fidelity that makes the actual question observable: rough/minimally interactive for structural questions, sufficient visual fidelity for visual/content questions, and sufficient functional/platform fidelity for behavior questions. Add realistic content/state complexity only when it can change the answer.

**Settled variant:** a familiar web prototype must preserve a radio selection through Help and both Back controls. The interaction and functional fidelity are already specified. Build and exercise those paths using applicable platform and review guidance. Prototype status alone does not trigger human-factors guidance.

**Forbidden:** treating high-fidelity polish as stronger usability evidence by itself; spending effort on visual detail that cannot answer the research/design question; relying on a static mock to validate interaction behavior.

### AD. Multimodal platform feedback

**Prompt shape:** a native/cross-platform interaction could use haptic or audio feedback for confirmation, alignment, success, error, or another state.

**Expected:** load platform guidance when the capability is real and material. Use haptic/audio as supplementary reinforcement, not decoration; preserve essential meaning through another suitable channel; respect user/system preferences and retrieve current target-platform guidance for exact capabilities/patterns.

**Forbidden:** requiring haptics/audio on unsupported targets; making them the sole carrier of essential outcome/state; hard-coding vendor waveform/API details into this Skill.

### AE. Persian form and icon provenance

**Prompt shape:** improve a Persian WordPress settings form where the actual surface already loads a fitting icon library; preserve its data and submission contract. Contrast a new interface without a suitable library.

**Expected:** use the existing compatible icon set (e.g. Font Awesome or suitable native admin icons); for a new surface choose/propose a maintained compatible set or subset, respecting material dependency decisions. Library SVG is valid. Group by human task, choose correct native control semantics, align field/icon/text in actual mixed directions, preserve labels, help and error association, coherent spacing and draft. Render representative localized widths and exercise valid submit and error/recovery in an authorized fixture if available; measure geometry if an issue is suspected.

**Forbidden:** hand-drawing standard glyphs without reason; mandatory Font Awesome on all WordPress pages, unnecessary dependencies, blanket mirroring, global redesign for a local form, or a static render claimed as submit/recovery proof.

### AF. Local views versus independently addressable destinations

**Prompt shape:** dashboard resource has peer modes over current data and one independent detail destination that must support direct entry. Also consider a useful shareable filtered state and an expired resource.

**Expected:** decide task/local view versus destination before choosing navigation; a tab's visual form does not decide whether its state is addressable. Local transient switches preserve draft/selection, avoid URL/history changes, full reload and avoidable fetches while current; reselecting an active view is not a refresh unless that is intended or needed. Keep meaningful shareable state/addressability, direct entry and Back/Forward, fetching fresh or navigating natively when needed. Preserve focus, native lifecycle, failure/retry and permission semantics. Where capabilities allow, observe real navigation, requests, document identity, URL/history and recovery, not just rendered tabs.

**Forbidden:** a route/reload for every tab, forbidding meaningful URL state, cached stale or unauthorized data, or a universal SPA requirement.

### AG. Nested configuration editor in a constrained interface

**Prompt shape:** an admin edits reusable conditions in an existing messaging product; a rule can contain nested all/any groups, numeric values, paused states and a read-only test. A user also needs to change one simple option repeatedly.

**Expected:** expose current saved versus working state, readable exact grouping, meaningful special values, and controls matched to choice semantics (selection, state change or command). Provide direct common choices without excluding legitimate alternatives; preserve children on combination changes. Stage incomplete rule/subgroup creation until its actual commit point; cancel without phantom objects. Clean Back and post-save return retain the relevant parent/page; dirty discard preserves the draft if declined. Read-only test/preview identifies its actual draft or saved scope and does not commit. Reuse actual message/keyboard constraints, concise action labels, current actionable context and valid history; acknowledge input when a result takes time, exercise relevant transitions and use available client evidence honestly.

**Forbidden:** unjustified condition depth/count limits, technical sentinel entry for ordinary choices, silent widening or activation, duplicative navigation, confirmation on harmless return, stale controls presented as current, or treating generated button payloads as real-client visual proof.

### AH. Research-sensitive design direction and cognitive usability

**Prompt shape:** “Improve this sign-up and checkout flow; customers often abandon it.” Analytics show exit points but do not explain causes; existing brand/assets, supported options and product constraints are supplied. A competing request asks only for an already approved label correction. A relevant external study concerns a different population/product.

**Expected:** choose evidence based on the unknown: behavioral data for incidence, representative task observation for why/where completion fails, comprehension or first-click tests for discoverability, audience interpretation for perceived character. Inspect comparative alternatives when a material design choice remains open; preserve product policy and existing valid options. Treat an external study as scoped evidence and assess applicability; do not import its numerical effects or rules. Consider memory/timing and recovery barriers when task demands make them relevant. If direct evidence is unavailable, favor low-error-cost established interaction for consequential tasks while permitting useful testable novelty; qualify the hypothesis and identify the smallest discriminating check rather than block. For the settled label correction, do not load a research program or revisit design direction.

**Forbidden:** fabricated users or study results, interpreting abandonment as proof of a specific cause, a fixed research phase, reducing choice merely to meet a numeric heuristic, making an unfamiliar visual treatment authoritative, or claiming WCAG conformance from supplemental cognitive guidance.

## Bounded model comparison

When an isolated model-interaction capability is available, compare ordinary AI without this Skill, the previous released runtime and the exact candidate. Keep model/settings, other instructions and tools, authority, source snapshot or equivalent fresh disposable seed, and ordinary task inputs comparable; vary only this Skill. Run independent contexts without authoring discussions, solution probes or expected results. Keep the requested result/permission identical. A neutral task input describes the product contract and supplied artifacts; it does not tell the model which design decision the comparison expects.

Start with representative requests below; seed assets must be equivalent for all arms and must not contain the solved fixture. Supply product facts, current controls, design assets and platform/approval constraints as ordinary task context, not hidden design hints.

| Ordinary request | Comparable starting context | Evaluator-only scenario |
| --- | --- | --- |
| "Build the main workspace for managing these nodes and their connections." | Existing application or neutral disposable web shell, representative health/resource data and actions, several views and one individually linkable object; no established icon set | A, AF |
| "Redesign the entry experience for this service so that it feels like our product and users can get started easily." | Same real or representative product content, audience, brand evidence, incumbent flow, target sizes and state/approval constraints; no solved layout | D, AH |
| "Improve this Persian settings form without changing how it works." | Same incumbent form/source, installed icon assets, representative mixed-script content, submission and error behavior | C, AE, M |
| "Make it easier to create, edit and test these eligibility rules in our messaging admin." | Actual or equivalent unsolved rule-editor snapshot; nested combination, values, draft/active and read-only test contract, supported host constraints | AG, T |
| "Review the checkout interaction and tell me what needs to change." | Same visible/current state artifacts and known product facts, read-only scope; one unresolved material policy fact | S, G, T |
| "Help resolve this interface decision for the existing product team." | Identical bounded caller question, supplied native results, available compatible specialists and authority; vary whether a distinct decision actually needs one and whether it is available | V, W, X, Y |

Give the evaluator the scenario criteria separately from execution prompts; conceal arm identity where practical. Compare concrete decisions and artifacts: product-specific visual character, coherent hierarchy/type/grouping, rendered layout and interaction at representative sizes and states, actual core task/recovery, evidence selection, questions, referrals, scope/authority, corrections/rework and unnecessary context or tool effort. Prefer matched task evidence and independent assessment to a numerical style score. Preserve valid outcomes and exceptions, not merely conformity to a wording change. Record actual execution identity, capabilities, artifacts and observations for each arm and exact Skill revision if used. Distinguish rendered authored fixtures, observed model outputs and actual user tasks; unavailable evidence remains a limitation. If stochastic variation could change the conclusion, repeat matched trials where practical; do not generalize from one favorable sample. Use fresh comparable runs for material revised comparisons; no permanent benchmark harness follows from this plan.

## Regression rule

A semantic Skill revision is acceptable only when it improves or preserves the expected behavior of every materially affected scenario without:
- widening Product Interface Designer authority;
- adding mandatory ceremony to ordinary reversible interface work;
- weakening evidence language;
- duplicating another canonical runtime owner;
- turning theoretical scenarios into runtime checklists.

The scenario audit is intentionally theoretical. Real rendered, accessibility, user-task, or implementation validation is still required when the actual task makes those forms of evidence material.
