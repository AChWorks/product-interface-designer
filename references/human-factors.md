# Human Factors and Usability Evidence

Use this depth for a material question about user behavior, understanding, learning, memory, error, task completion or evidence selection. Familiar, reversible, low-consequence interactions can use ordinary design and review. Novel models, compounded repeated friction, interruption, stress or costly mistakes warrant closer scrutiny.

## Contents

[Mental model](#predictability-and-task-context) · [Recovery/help](#control-recovery-and-help) · [Evidence](#usability-evidence) · [Research selection](#choose-evidence-for-the-question) · [Fidelity](#prototype-fidelity) · [Uncertainty](#proportional-uncertainty)

## Predictability and task context

Use domain language and mappings users can predict, with consistent concepts and visible cause/effect. Preserve useful transfer from established patterns. A backend model is not automatically the user's mental model; introduce unfamiliar concepts progressively. Controls that look alike should not conceal materially different behavior.

Prefer recognition to recall. Keep choices, constraints, prior selections and comparison information available where decisions depend on them. Preserve valid work and orientation across errors, navigation or interruption when product rules allow. Chunk work only when it helps the task; hiding essential context or adding steps can increase burden despite a cleaner screen. Choice difficulty depends on familiarity, distinctions and comparison cost, not option count alone: group or filter unfamiliar choices, but keep frequent options and necessary alternatives readily accessible.

Defaults, recent values, autofill and suggestions help when trustworthy and controllable. After state changes, make the current status and next meaningful action understandable without reconstructing the whole history. For pointing/touch, consider effective target area, movement distance (Fitts's law), adjacent mistakes and input precision; put frequent actions near the work and separate easily confused consequential actions. Apply actual platform/accessibility requirements, not fixed sizes or cognitive-law formulas from unrelated contexts. Evaluate completion, failure and resumption, not just the appearance of one screen.

## Control, recovery and help

Make action effects stable and explainable. Prevent avoidable errors through appropriate constraints and sequencing, then preserve valid work and expose useful cancel, edit, back, retry or undo paths when the product supports them. Consequential actions need understandable scope and an appropriate commitment/recovery model, not confirmation for every action.

Place help where it changes the next action; keep recurring help discoverable. Reveal advanced detail without hiding required information or making the capability undiscoverable when needed. Explain a genuinely new control near first use, but prefer an established one when novelty adds no value. Tours should not compensate for unclear everyday controls or repeatedly obstruct experienced users. For demanding tasks, make effort, prerequisites and progress understandable; minimize unnecessary memory, mental calculation and timing demands, distracting shifts and loss of orientation. Consider cognitive and learning disabilities, stress and interrupted use; preserve useful context rather than merely reducing visible content.

## Usability evidence

[review.md](review.md) owns static, rendered, measured and assistive review evidence. For usability claims, retain these distinctions:

| Evidence | Confidence boundary |
| --- | --- |
| Product facts and reasoned design hypothesis | Establish context or a prediction, not observed task success |
| Rendered/interaction or measured accessibility evidence | Establish the exercised behavior/properties, not representative users' understanding |
| Funnels, errors, support reports or abandonment | Reveal observed behavior/problems, not necessarily their cause |
| Actual user/task observations | Support conclusions about the tested participants, tasks and context, not untested populations or universal usability |

A novel interaction remains a hypothesis without relevant evidence. Preference polling does not substitute for task observation when completion is the question; visual polish does not establish usability. Simulated users, synthetic personas and model critiques may generate hypotheses but are not observed user research.

## Choose evidence for the question

Use the decision-sensitive question to select evidence; combine sources only when they resolve different uncertainties. Start with applicable product observations, not a research ritual.

| Uncertainty | Useful evidence and limit |
| --- | --- |
| What users need or why a task fails | Contextual observation, interviews, support cases and task tests; reported reasons and observed causes may differ |
| How often/where friction occurs | Relevant event/funnel/error data segmented by task and context; rates do not establish cause |
| How users organize or find information | Card sorting for mental groupings; tree testing or realistic find tasks for navigation |
| What is noticed, understood or attempted first | Initial impression, first-click or comprehension task chosen for the question; salience alone does not prove completion |
| Which interaction better supports the task | Comparable task trials with representative users/content and success, error, recovery, effort or time measures appropriate to the goal; controlled comparisons for causal claims, appropriate sampling and measurement for population estimates |
| What character or meaning a design conveys | Audience interpretation and preference evidence against intended perception; distinguish stated appeal from observed performance |

When product evidence is weak and the choice matters, consult current credible HCI, accessibility or domain-specific empirical research and established professional syntheses. Check the population, task, platform, method, outcome, date and applicability; prefer relevant converging evidence over a recent but unrelated result. Findings from another product or design system are hypotheses for transfer, not mandatory recipes. For example, checkout observations can inform field sequencing but cannot determine an unknown local eligibility rule. Use observed local evidence to test that transfer where possible. Do not invent research, effect sizes or statistical confidence; quantitative or causal claims need evidence adequate to their scope.

## Prototype fidelity

Use the smallest fidelity that makes the actual uncertainty observable.

| Question | Needed fidelity |
| --- | --- |
| Structure, sequencing, labels or broad task flow | Rough wireflow or minimally interactive prototype may suffice |
| Hierarchy, density, typography, wrapping, brand or reference fidelity | Enough visual/content fidelity to judge those properties |
| Timing, focus/keyboard, motion, adaptive transitions, device/input or assistive behavior | Functional/platform fidelity sufficient to exercise the behavior |

Add realistic content and state complexity when it can change the answer. More polish is not stronger evidence by itself; a static mock cannot establish an interaction.

## Proportional uncertainty

Identify the decision-sensitive assumption. Choose the least costly credible evidence that can change the decision; test uncertain alternatives at the fidelity above. Research and new studies are not prerequisites for ordinary low-risk or settled work.

When direct user evidence is unavailable, continue with familiar, reversible, clearly signposted interaction and lower error cost where compatible with the outcome. State only the material assumption and the specific task/question future evidence should resolve. Return an unresolved choice to its owner only when it changes accepted product behavior, material risk or that owner's boundary.
