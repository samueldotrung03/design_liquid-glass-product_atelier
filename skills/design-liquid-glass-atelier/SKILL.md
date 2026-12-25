---
name: "design-liquid-glass-atelier"
description: "Design, implement or critique Samuel's Liquid Glass-inspired app screens, landing pages and single components (button, tabs, menu, dialog, chart, list and more). Choose material hierarchy, purposeful fluid motion, readable fallbacks and a distinct composition before coding; verify the real interaction, not just a screenshot."
---

# Liquid Glass Atelier

Make the important content easy to see and the next action easy to understand. Glass and motion explain that structure; they are not decoration quotas. This is a web/Electron design method, not a claim of native Apple Liquid Glass or automatic platform accessibility.

## Samuel’s minimal, interaction-first direction

- Write new UI titles and headings without a trailing full stop. Preserve exact supplied names, abbreviations and approved wording; do not strip punctuation from ordinary sentences or data.
- Show the useful action and its visible result in the first view when that is the task. Use one clear focal interaction, then reveal secondary options as needed. A demo stays labelled as a demo and cannot invent backend success.
- Do not add an explanatory kicker, subtitle or description to every section. Keep the design contract and effect rationale in the work notes, not as instructions on the page. Prefer a working control and changed state to a paragraph announcing what it does. Retain concise labels, necessary help, error/recovery text and accessible names.
- Minimal means low visual and decision load, not sparse but inert. Remove duplicate framing, competing containers and decorative affordances before removing useful controls or meaning. Let a real state change supply feedback; motion reinforces it rather than substituting for it.

## 1. Frame the experience before choosing effects

Read the task, existing product rules, `LIQUID_GLASS.md` and `DESIGN_RULES.md`. Keep the working app, landing page and concept experiment separate. If setup is missing, use `design-liquid-glass-setup`; preserve the framework, local kit and existing user work. A skill does not authorize shipping, installing packages or changing global settings.

For a meaningful new screen or concept, write a compact **design contract** in the existing task notes:

- **Person and decision:** who is here, what they need to do or understand, and the one action or result this view supports.
- **Evidence and truth:** real product state, supplied screenshot or explicitly labelled fictional example. List which promises are implemented, prototypes or unbuilt. Never turn roadmap features into shipping claims.
- **Hierarchy:** the content that must remain sharp; controls that float above it; the area allowed to be expressive. Explain why the chosen glass surface helps, and why another plausible surface stays solid.
- **Continuity:** start, result, recovery and return. Name the object whose identity stays stable, the motion cue, and the no-motion equivalent.
- **Constraint and verification:** palette/asset constraints, narrow/zoom layout, a costly effect to avoid, and one success and one interruption/failure check. Mark assumptions rather than asking about reversible cosmetic details.

Choose the structure from that contract, not from a favorite component or a generic hero template. For alternatives, change a consequential composition, narrative or interaction hypothesis, not merely the gradient. See [Decision examples and comparison](references/decision-and-review.md).

## 2. Select the mode and visual profile

- **Working product:** [Product design](product-design/README.md). Task state, navigation and recovery lead. No marketing hero or testimonial sections inside the app.
- **Landing page / portfolio:** [Landing page](landing-page/README.md). A visitor's question, honest evidence and real destination lead. Keep it outside signed-in product routes; test the transition and Back.
- **Comparison exercise:** use one truthful content/claim set and comparable primary interaction; vary composition, material placement and motion intent. A concept is not an installed app.

Preserve the requested brand and existing design system. The historical Atelier daylight profile is warm paper `#FBF8F1`, ink `#1B1A17`, lapis `#1F4FB8`, Inter text. It is a starting profile, not a compulsory palette. Sepia sketches, IM Fell marginal notes and Da Vinci imagery belong only to that expressly selected historical profile. Do not inject them into a Liquid Glass-only request or erase them from an existing approved design. For a six-concept exploration, test distinct coherent profiles without implying the user has chosen a new default.

## 3. Assign material by role

Use a content plane and a functional plane. Apple separates Liquid Glass navigation/controls from standard content materials; adapt that hierarchy, not its pixels. ([Materials](https://developer.apple.com/design/human-interface-guidelines/materials))

- Keep reading, task lists, long forms and primary product evidence on stable, mostly solid or softly tinted surfaces. Text stays crisp; don't refract letters.
- Selective glass can help navigation, a compact toolbar, a transient panel or control feel separate from what is behind it. Avoid glass inside glass and large repeated frosted layout boxes.
- Clear glass requires useful background structure. Over flat color, weak evidence or noisy text, prefer tint/solid rather than adding an image just to justify refraction.
- A landing-page product vignette may be framed by one floating surface, but it is an **illustrative exception**, not permission to glass every content card. Keep its interior legible and identify simulated states.
- Make the material convincing through a coherent light direction, a readable contour, background depth and a continuous response to interaction. A glow or white border alone is not liquid glass. With the kit, let its lensing do the work; with CSS, use restrained edge highlights/tint/softening and describe the approximation honestly. Compare effects on and off: the effect should add separation or tactile character without taking the content away. ([Meet Liquid Glass](https://developer.apple.com/videos/play/wwdc2025/219/))
- Keep a glass button’s label and icon directly on **one continuous button surface**, not on a separate dark patch, chip or nested pill. Tune ink, full-control tint/opacity, edge and underlying background together; use a readable solid fallback when needed. Numeric kit defaults are not a contrast certificate. Evaluate the composed pixels across relevant bright/dark backgrounds and default, hover, focus and active states, not text CSS alone.
- A scene is optional. Start static. Use ambient motion only when the contract gives it a purpose and it leaves the product/action dominant. Stop or omit it when it competes, wastes resources, or becomes the only source of visual interest.

## 4. Reuse the implementation safely

**Before building or changing any component, read [the component guide](references/components.md)** and the one card file it names. The kit says how to call a component; the card says how Samuel wants it to look, move and be checked. The card colours are the daylight Atelier profile and its dark version. When the contract selects another profile, map the same colour roles to its tokens; the layout, motion and check rules of the cards still apply.

Check the [source registry and control contract](references/decision-and-review.md#source-registry-and-control-contract) before building a requested Atelier control. Samuel’s design workflow and the component runtime are distinct sources. On a compatible, authorized kit project, use the exact component for the job, including its real opener and live content. A glass-looking trigger or a restyled native popup does not deliver an Atelier dropdown.

- Keep `components/liquid-glass/` byte-identical to the authorized kit. No new shader, rewritten engine or package upgrade for visual polish. Use documented props, `className`, sizes, `--glass-tint`, and the app's own CSS where a component card gives it.
- Pick by behavior from the local kit, not by the word “dropdown.” A selected value uses `GlassSelect`; plain commands use `GlassDropdownMenu`. Use the verified direct module, props, theme and supplied interaction; borrow the API pattern, not demo copy, URLs, data or install commands.
- Only `GlassButton`, `GlassActionButton`, `GlassTabs`, `GlassBadge`, `GlassSlideToConfirm`, `GlassCard`, `GlassButtonGroup`, `GlassLens` use the index; other components use their own files. Group items are plain controls, not nested glass buttons.
- Give async controls the actual operation's promise, not a completion timer. Preserve errors, cancellation and retries. Match control sizes within a row; keep useful spacing and touch targets without forcing labels to clip. Dropdowns/selectors also need visually balanced text, indicator and boundary spacing; use the [control geometry gate](references/decision-and-review.md#control-geometry) rather than trusting equal CSS padding.
- Test the kit's supplied reduced-motion and renderer fallback behavior in the integrated page. Do not wrap it with competing animation or reimplement its fallback. If a required outcome fails, use documented customization or an authorized alternative; report unsupported behavior instead of certifying it.

For a plain utility control, unsupported stack, or approved accessible fallback, keep appropriate native semantics. If the requested Atelier component cannot be reused safely, name the gap and label the alternative as native or a CSS approximation, not canonical kit behavior. `backdrop-filter` is not native Liquid Glass refraction. Provide a solid style when filtering is unavailable. Do not port the shader or change the framework solely for a glass effect.

## 5. Make motion explain change

Build a usable static round trip first. Then choose one motion cue that answers **what changed, where did it go, or what remains the same?** Read [Motion and verification](references/decision-and-review.md#motion-contract) for more complex transitions.

- Smooth does not mean slow: preserve continuity when retargeting an interrupted movement using the existing animation primitive, or settle gracefully when continuity is not possible. Use restrained fluid deformation only where it reinforces the same control or object; keep reading text undistorted.
- State/press feedback happens immediately. Never wait for decoration before accepting another input. Motion should be interruptible, reversible or able to settle without duplicated state.
- Keep object identity, focus, history and scroll coherent. Passive scrolling updates an indicator only; it must not steal focus. Move heading focus on explicit navigation when the router does not handle it. Visual duplicates are inert, hidden from assistive technology and never alternate interactive owners.
- Prefer opacity and transforms for page-owned movement. Don't animate full-screen blur, backdrop-filter or a whole reading plane to simulate fluidity. Profile actual work; a transform is not automatically cheap when it repaints a large glass area.
- Kit control motion stays inside the component contract. For custom transitions use project tokens; tune by distance, frequency and task, not a mandatory duration. SamWEB's longer artwork transition is an optional reference, not a default for every click.
- With reduced motion, remove travel, zoom, elastic/staggered/ambient movement and show the same result directly. Handle the preference at initial render and when it changes: cancel or settle running CSS/WAAPI/RAF decoration and prevent old completion callbacks from restoring unwanted motion or hiding content. Keep functional countdowns and data updates accurate. A brief non-spatial fade is optional if comfortable; content must never remain hidden.
- If any autoplay movement lasts beyond five seconds alongside content, supply an accessible pause/stop/hide control unless it is essential. A slow scene still moves. Auto-updating information alongside other content needs a pause/stop/hide or frequency control unless essential, without the five-second exception. Keep controls usable with media blocked. ([Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html))

## 6. Verify what the person can see and do

Use the focused matrix in [Decision and review](references/decision-and-review.md#minimum-evidence). Blocking failures are: wrong/absent result, hidden or unreachable controls, lost meaningful focus/state, unreadable required content, motion preference ignored, or a broken fallback. A screenshot alone cannot clear them.

Test a wide view and a narrow view, including 320 CSS px for web reflow. Separately test genuine 200% text enlargement, including pixel-sized labels; changing only the root font size is insufficient when some text uses px. Label a computed-font stress probe separately from real browser zoom. Inspect children against their containers, not only document width: clipped buttons can hide behind `overflow:hidden` while the page reports no horizontal scroll. Test keyboard, no-hover/touch, reduced motion, interrupted input, no filter/media, light/dark if offered, and the brightest/darkest relevant background states.

For text aim at WCAG AA: normal text 4.5:1; large text 3:1 under its size/weight definition. Evaluate actual composed backgrounds at required states, not token values alone. Required UI boundaries/state cues need 3:1 non-text contrast where that criterion applies; color alone cannot encode the state. Explicitly record measurement limits for dynamic backgrounds. ([Text contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html), [Non-text contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html))

Honor platform preference signals when supported, but web media-query support varies. For effect-heavy pages provide a clear Reduce Effects option: opaque readable surfaces and paused decorative effects, without changing the OS. Preserve access to content and navigation when effects fail. Do not claim WCAG conformance, Apple HIG certification, native VoiceOver coverage or smooth frame rate from a small test set.

## 7. Review, repair and hand back

Each component built or changed passes the Check lines of its card. Before calling each meaningful design pass done, run the [visual acceptance gate](references/decision-and-review.md#visual-acceptance-gate) on the exact revision, including changed states. A previous pass does not clear a new layout or copy change. Record **problem → impact → rule/goal → smallest fix → retest** at each material milestone. Retest the exact new state and adjacent round trip. For an authorized swarm, follow `swarm-engineering`: one owner per file, scoped handoffs, independent behavior review and a single integration queue. Peer opinions do not substitute for observable tests.

Give the user concise findings, the exact concept or build tested, and any gaps. Keep copy plain; show final supplied wording edits before public shipping when required. A multi-concept handoff should ask what to keep, remove or combine, not declare one objectively best. Source links below support principles, while local timings, palettes and component conventions remain design choices.
