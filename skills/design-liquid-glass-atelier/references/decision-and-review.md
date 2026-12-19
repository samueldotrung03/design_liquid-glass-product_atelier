# Design decisions and verification

Read this for a new composition, a complex transition, a comparison exercise or final behavior review. Do not turn the matrix into work outside the requested deliverable.

## Source registry and control contract

| Source | Use it for |
| --- | --- |
| [Samuel’s Atelier workflow at eacee8d](https://github.com/samueldotrung03/design_liquid-glass-product_atelier/tree/eacee8decb64145bbf2a28abed37fe70d40c192c) | Setup, shared review rules and product vs landing guides. This is a skill repository, not the runtime. Use the installed guides for Samuel’s newer explicit decisions. |
| Samuel’s [Liquid Glass UI kit at 476bd84](https://github.com/samueldotrung03/liquid-glass-design_clone/tree/476bd84cf60d344ce76c76625bfde2ece43bfe4b) | Component and renderer reference snapshot, not a requirement to change the checkout. Verify actual local revision, module/export, example, theme and dependency pins. Do not fetch, run example commands, or replace a working kit for a design check. |

On the authorized React route, read the matched example in the existing local kit’s `skills/liquid-glass/references/components.md` and confirm the export under `src/components/liquid-glass/`. A field with one selected value (e.g. a project or status filter) uses `GlassSelect` from `glass-select.tsx`. A short list of commands uses `GlassDropdownMenu` and its trigger/content/items from `glass-dropdown-menu.tsx`. Check the kit for complex menus or contextual popovers. Do not wrap a native select or bespoke popup in a glass button and call it the matched component. Keep the supported theme and kit code intact. Use the effect selectively; a plain utility or a dense secondary choice need not be a stretching glass control.

Record the surface/mode, workflow source and revision, actual kit revision, direct import, matched example and fallback in `LIQUID_GLASS.md` or the existing task receipt. If a needed source, export, compatibility, permission or accessibility check is missing, identify the mismatch and mark the result native, approximate or blocked instead of calling it canonical.

## Decision examples and comparison

| Situation | Better reasoning | Reject / rework |
| --- | --- | --- |
| A planner's due-review list is the reason for visiting | Keep text and dates on stable content; float only navigation or a compact review control | Seven blurred cards on a moving photo with equal emphasis |
| A landing page invites someone to see a planning demo | Put a clear product state near the promise; primary action opens a labelled demo | A decorative sphere as the main evidence, fake customer numbers or a download that doesn't exist |
| User asks for fluid glass, not Da Vinci | Select a coherent material/light profile; use well-defined contours, selective transparency and a state transition | Add sepia sketches or a 40-second ambient loop because an earlier project used them |
| A translucent primary button loses visibility on a bright frame | Adjust ink, the whole button material or its substrate; retain a readable label/focus and solid fallback | Put a separate dark chip behind the words, add blur alone, or hide the image only during the contrast screenshot |
| Mouse hover makes a card attractive | Keep information/action fully available at rest; let focus provide equivalent emphasis | An icon or action that only appears under hover and cannot be discovered by keyboard/touch |
| A result panel opens and can close halfway | Preserve one real result, return focus to opener; cancel/settle the decoration cleanly | Queue repeated transitions, wait for a timer or create multiple live control sets |
| A cinematic demo has no animation support | Keep the same static result and controls visible | Start at opacity zero and depend on animation completion to reveal the page |

For six landing-page alternatives, use a shared short claim, verified feature list, concept label and comparable primary interaction. Each alternative should test a different composition or metaphor: e.g. editorial result-first, spacious focus workspace, time-based narrative, connections map labelled as concept, small tactile stack, or minimal utility-first. These are prompts, not mandatory templates. State a falsifiable visual hypothesis for each: what becomes easier to find or understand? Vary spacing, image treatment, glass role and meaningful transition together rather than changing hue alone.

Ask reviewers to find the product's purpose, activate the primary action, describe the result, return, and complete the same steps with motion reduced. Gather what looked good, what distracted, and what they would combine. Synthetic task names or numbers are demonstrations, never fabricated product outcomes.

## Motion contract

For each substantial transition, jot down:

`trigger → state change → stable object → moving layer → duration/easing token → interruption behavior → focus/Back → reduced-motion result`

Example: activating a compact planning preview opens a larger result. The same preview heading provides continuity; its real content remains on one mounted owner. The backdrop fades; use dialog semantics, an inert background and contained keyboard focus while open. Escape closes and restores opener focus. A second activation does not duplicate the modal. Reduced motion skips travel and displays the same result immediately. A route-based variant must also preserve URL/history and direct entry.

Use CSS/WAAPI or the router's existing animation primitives only as needed. For View Transitions check support; a normal navigation path must work without it. Name only one selected shared element in each view. Avoid double navigation when a transition cannot start. Query current geometry for a controlled handoff; settle on resize instead of flying toward stale coordinates.

Use component tokens instead of sprinkling values across files. Test candidate timing in the actual interaction: familiar, frequent controls should not feel delayed; an occasional detail journey may support longer motion. Do not market a particular duration as a cognitive-science result. Apple recommends motion that clarifies state and respects user preferences; it does not provide one universal web timing curve. ([Apple Motion](https://developer.apple.com/design/human-interface-guidelines/motion))

### Performance evidence

Pick the simplest effect that communicates the transition. Start with a static comparison. Check a browser recording on the intended target when tooling allows: repeated input, scroll behind glass, open/close and resize. Note browser, device, viewport and settings. Watch work that causes layout or paint, unusually long tasks and visible hitching; fix the observed cause. Prefer removing a redundant effect to changing global device settings. Without a trace, report visual observation only, not an FPS or GPU-cost guarantee. ([Browser animation guidance](https://web.dev/articles/animations-guide))

## Visual acceptance gate

Run this after each meaningful composition, copy, component or motion change, and again before handoff. Scope it to affected views and adjacent interactions; do not report a blocked check as passed.

1. **Observe the experience.** Capture and inspect rendered screenshots at 320, 390 and 1440 CSS px, or record the applicable platform equivalents. Exercise initial, active/result and relevant empty/error states. Check actual 2× computed text separately from normal text; also use real text sizing/zoom when available and label the difference. Recheck after dynamic labels change. A screenshot set is evidence, not proof without looking at it.
2. **Check spatial separation.** Compare the bounds of unrelated sibling regions, text and controls with their containers and intended layout. Investigate unexpected intersections, same-coordinate boxes, clipping, hidden labels, inconsistent gaps/baselines and wrong reading order. Inspect sticky/live bars at relevant scroll positions and visible keyboard focus. Intentional backdrop layering, contained children and decorative transition copies are not automatically collisions; accept them only when real content, hit targets and focus remain unobscured. A blanket “no rectangles overlap” rule is wrong.
3. **Inspect each affected control.** Apply the [control geometry check](#control-geometry) to the rendered button or selector, including its changed labels and open/focused states. Do not clear a small control from a distant page screenshot alone.
4. **Check use and restraint.** Can the person discover and complete the focal action, perceive its result and recover or return without reading a description of the interface? Reject inactive CTA-like shapes, fake progress and repeated explanatory decks. Check headings for unwanted terminal full stops. Keep words that supply task meaning, error recovery or accessibility; show-don’t-tell is not an excuse to hide labels or consent.
5. **Repeat the actual paths.** Use pointer and keyboard, solid fallback, initial and live reduced-motion changes. Verify necessary feedback survives without motion. Retest the exact finding after the smallest repair and inspect the newly rendered states; keep before/after evidence for meaningful visual fixes.

Record `revision · viewport/text mode · state/action · screenshot · geometry/visual finding · result · fix/retest`. Automated bounds checks complement human visual judgment; zero console errors, document scroll width, or a passing unit suite cannot establish spatial quality. If screenshots or a required runtime are unavailable, record the limitation and do not call the visual gate passed. Do not weaken browser/OS protections to obtain evidence.

Held-out failures to try: a task label grows after selection; two independently positioned cards occupy the same coordinates; a sticky timer covers a focused button; a paragraph describes a move while no control actually moves anything. A minimal-looking page with any of these is not finished.

### Control geometry

- **Button surface:** inspect the label and icon at close range. They sit directly on a single continuous material, with no contrasting text-only backing or pill inside the button. Inspect actual composited pixels, including pseudo-elements and effect layers, over bright and dark backgrounds at rest, hover, focus and active. Fix contrast with ink, the full material or its substrate; a solid fallback is valid. Do not darken only the label’s rectangle or remove required focus/state cues.
- **Selector balance:** inspect text and chevron on the same optical row, a deliberate label–indicator gap, and comfortable outer insets. Compare text/indicator bounds to the control’s inner edge and the row’s sibling baselines/heights. Symmetric outer spacing is a useful starting point, not a demand for identical numbers around unequal shapes. A native indicator must stay visibly inside the boundary, not crowd the rim. Measure the actual visible indicator or record a visual estimate when browser internals hide its bounds; DOM padding alone is not proof.
- **States and scale:** repeat with a longer translated label (for EN/VI, include Vietnamese diacritics), narrow layout and 2× text, then focus and open the selector. Require no clipping, rim collisions, double indicators, focus obstruction or disruptive jumps. Preserve the intended semantics and keyboard behavior (combobox/listbox for a selected value, menu for actions, native select when intended or used as fallback). Check forced-colors where supported; do not suppress system colors or duplicate a restored native arrow. Record unavailable native popup/forced-color coverage as blocked, not passed.

- **Actual opened control:** verify the component import and inspect the closed trigger and open list/menu. Both must use the intended material when effects are on; a styled trigger alone fails. Exercise the documented option selection/action, outside dismissal, applicable arrow/typeahead keys, Escape and focus return. Verify the choice visibly updates the value/result once and persists on reopening, or the command runs once. Inspect option text, focus/selection indicators and popup fit over the real scene at narrow/2× text, with reduced effects and renderer fallback. Report unavailable runtime states separately.

## Minimum evidence

Choose the applicable checks; each result is **pass / fail / blocked / not applicable**, with the exact artifact and brief reproduction. Preserve a screenshot for visual findings and an event/DOM/log receipt for state changes when useful.

| Check | What to exercise and observe |
| --- | --- |
| Content before effects | With scripts/media/filter unavailable where supported, the promise, labels, product evidence and real destination still exist. Check visible first paint, not just DOM text. |
| Pointer + keyboard | Activate actual primary control, finish interaction, close/back, restore meaningful focus. Use Tab/Enter/Space/Escape as appropriate, not programmatic clicks labelled as keyboard. |
| Narrow + enlarged text | Wide and 320 CSS px web layout; separately 200% text sizing. Inspect child bounds, wrapping and focus rings. Long labels must not clip. Two-dimensional diagrams may have justified exceptions, but reading text/controls still reflow. |
| Materials | Review text/control contrast against relevant bright, dark and moving substrates, including focus/selected/error. Solid fallback preserves hierarchy and state. Don't infer contrast from a transparent fill token. |
| Reduced effects | Initial reduced motion, preference changed at runtime, visible Reduce Effects if supplied; running CSS/WAAPI/RAF decoration settles and decorative media pauses; stale callbacks cannot revive it. Functional countdowns remain accurate. No hidden text or new keyboard trap. |
| Interruption | Rapid open/close or navigation/back, scroll/resize during transition, direct link, slow asset. One real control set, no stale selection/state/flight destination. |
| State/claims | Required form/error/result actually works; no fabricated backend success. Demo values and unimplemented features explicitly labelled. |
| Resource limits | Stop offscreen/background decorative animation, remove unnecessary full-screen moving filters, bound media size. Record actual profiling or honestly state it was not done. |

Relevant web criteria: [Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) and [Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html) are distinct checks; a 390px screenshot is not proof of both. [Focus Not Obscured](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html) matters with floating bars, overlays and sticky navigation. An automated checker cannot fully assess a moving translucent composition.

## Primary sources and interpretation

Reviewed for this refinement on 2026-12-18. Recheck when changing platform APIs; do not download or replace Samuel's local kit from these pages.

- [Apple HIG Materials](https://developer.apple.com/design/human-interface-guidelines/materials): functional layer versus content, restrained use and variant context. The web hierarchy above is an adaptation, not native behavior.
- [Apple: Meet Liquid Glass](https://developer.apple.com/videos/play/wwdc2025/219/): material and motion work together; platform appearance can adapt to accessibility settings. A CSS filter does not inherit that system capability.
- [Apple HIG Motion](https://developer.apple.com/design/human-interface-guidelines/motion): purposeful feedback and transitions, user control and comfort.
- [W3C Contrast Minimum](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html), [Non-text Contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html), [Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html), [Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html), [Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html), [Focus Not Obscured](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html): verification requirements, not a visual style.
- [web.dev animation guidance](https://web.dev/articles/animations-guide): inspect the rendering work, prefer properties that avoid layout/paint when they meet the design, profile instead of assuming.

The local kit's component APIs, import rules and engine boundaries remain authoritative for that library. This method does not rename the kit's `clear`/`tinted` options to Apple's `regular`/`clear` or imply equivalence. For six concepts, local palette, timing, composition and scene are hypotheses for Samuel to assess, not claims in these sources.
