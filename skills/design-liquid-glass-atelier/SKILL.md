---
name: "design-liquid-glass-atelier"
description: "Design or restyle an app (BearPlans layout and motion) or a landing page (SamWEB transitions) in Samuel's liquid glass style: calm cinematic daylight scenes under glass, lapis accent, sepia Da Vinci sketches, checked against the design rules after each milestone."
---

# Liquid Glass Atelier

This skill applies Samuel's design: where glass goes, what sits behind it, and how the page looks, reads and moves. Installing the kit and adding tokens is `design-liquid-glass-setup`'s job.

## 0. Make sure the project is set up

Look for `LIQUID_GLASS.md` at the project root. If it is missing, run `design-liquid-glass-setup` first, then come back. Read it to learn the path (React kit or CSS glass) and where the tokens live. Also read `DESIGN_RULES.md`; if it is missing, ask setup to add it before you start. Kit docs are in the local folder `${LIQUID_GLASS_HOME:-$HOME/.claude/vendor/liquid-glass-design_clone}/skills/liquid-glass/`; read them there, never online.

## 1. Kit rules (React path)

- Never edit files in `components/liquid-glass/` or write a shader of your own. Style only with documented props, `className` (`bg-*`, `text-*`, size, position) and `--glass-tint`.
- One component per need, picked by its verb (Press = `GlassButton`, Travel = `GlassTabs`, Hold = `GlassCard`, Share = `GlassButtonGroup`, Unfold = `GlassPopover`, Rise = `GlassDialog`, Arrive = `GlassToaster`; full table in the local kit SKILL.md). Call each one as its example in `references/components.md` does; never copy the example's text or links.
- Import only `GlassButton`, `GlassActionButton`, `GlassTabs`, `GlassBadge`, `GlassSlideToConfirm`, `GlassCard`, `GlassButtonGroup` from the index; everything else from its own file.
- Hand `onAction` and `onConfirm` the real promise, never a timer.
- One row is 40px or 48px tall with one `size` for every control. Glass buttons stay 8px or more apart, or share one `GlassButtonGroup`.
- No WebGL or reduced-motion fallback around a component; it has its own.
- For a full screen, read `references/layout.md` first.

On the CSS path use the `.glass` class from setup, on the same places glass would go below.

## 2. Pick the mode first

| The request is for… | Mode |
| --- | --- |
| An app, a product, a tool, a dashboard, a prototype, or "product design" | App mode (2a). This is the default when unsure. |
| A landing page, a marketing site, a pitch, a portfolio or personal site | Page mode (2b). |

An app is something a person uses, not something that sells itself. Never give an app a hero, a slogan, a promise headline, testimonials or marketing sections, unless Samuel asks for a separate landing page too.

## 2a. App mode (feature-first)

1. **Start from features, not looks.** Before any layout, list the app's core features and the jobs a person does with them (for example: start a session, pick from a library, set an alarm, see history). If the request names no features, propose 4 to 6 and say they are a proposal.
2. **Map the structure.** Decide the navigation: a bottom tab bar on phones (3 to 5 tabs), a sidebar or top bar on desktop. Every feature is reachable from it. Write the screen list and the main flow (from opening the app to finishing the key task) before building.
3. **One screen per task.** Each screen has one clear purpose and one main action. Show the real working parts: lists, forms, settings, players, timers, history, with realistic sample data, never lorem ipsum or empty boxes.
4. **Design every state.** For each screen: empty (first use), loading, error, and done or success. Include onboarding only if the app needs it to work.
5. **Make it work.** Tabs switch, buttons do something, forms check their values, settings persist in local state. A prototype that only looks right is not finished.
6. **Glass on the interface.** Navigation bar, toolbars, controls, sheets, popovers and the occasional focal card are glass. Content areas (lists, text, data) sit on plain or lightly tinted surfaces for reading. The living scene stays quiet in the background: dimmer, slower, and never competing with content.
7. **Density fits use.** App screens are denser than a landing page: no giant headlines, no long scroll of sections. Things a person uses often sit within thumb reach on a phone.

### App reference · BearPlans Atelier (5180)

Use these proportions for a planner or similar desktop tool. Adapt them to the job in step 1.

- **Plan.** Keep the app name left, glass tabs centered and settings right. Give the date more weight than the breadcrumb. Within 1080 px, pair a flexible task list with a 320 px progress card across a 16 px gap. Below 900 px stack the compact summary above the list. At 390 px use 16 px gutters and keep the first task within reach.
- **Reading surfaces.** Group rows on warm paper with fine ink dividers. Use ink #1B1A17 and secondary ink #55524B. Let faint sepia geometry peek out beyond the right edge of the summary. If space runs out, crop the drawing before shrinking text. In repeated actions, give just the recommended next action the solid lapis fill.
- **Track.** When the job narrows to one session, keep the same header and scene. Replace the columns with one centered timer or one empty state that points back to the task list. Leave the surrounding canvas open.
- **Dark mode when requested.** Keep the warm light direction. Start with canvas #16140F, ink #EFE9DC, secondary ink #B8B0A0, lapis #93ADF0 and sepia #C7A67F. Check glass against the lightest part of the scene.

## 2b. Page mode (landing pages, pitches, portfolios)

- Glass is for controls and for one focal pop-up, never for layout boxes. Sidebars, sections and panels are plain.
- Each page has one memorable moment: one short promise, one action, one real product scene. Float one lightly frosted panel (`GlassCard`, or `.glass`) at the edge of that scene so a sliver of the artwork shows through its margin. Inside it, show one real result or changed state.
- Clear glass needs something to bend: the living scene (section 4), a photo, a screenshot or the sepia sketch layer. Over a flat colour, use `material="tinted"` with a `bg-*` class (or `.glass--tinted`).
- Put the strongest evidence next to the promise it supports. Claim only what a real screen, recorded run or demo shows; label concepts as concepts.
- The middle of a page answers the questions a visitor would really ask, each paired with a view of the product. The close returns to the opening motif and names the next action honestly.

## 3. Visual language

- Daylight canvas (`--canvas` #FBF8F1) over most of the page, dark ink text.
- One colour family, lapis (#1F4FB8). Pale lapis tints light the hero; full strength only on the main action. Keep a product's own colours inside real screenshots.
- Da Vinci layer: sepia (#8B6B4A) sketches, construction lines and mirror-writing style notes behind the glass, gathered along one edge and leading the eye to the action or the key product detail. Leave quiet space behind the headline. Van Gogh brushwork can replace the sketches when asked; use one, never both.
- Inter for UI and body; IM Fell English italic only for short margin notes and figure captions.
- Figure titles and captions never end with a period.
- `GlassCard` tint: light `0.85`, dark `0.62`. Push `--glass-tint` toward lapis only when a surface needs colour.

## 4. Mood: calm, immersive, cinematic

The whole experience should feel calm and immersive: minimal glass controls floating over a slow, cinematic scene.

- **Minimal interface.** Few controls per screen, generous empty space, one main action. Remove anything that doesn't help the person's next step.
- **A living scene behind the glass.** Put a slow-moving daylight scene behind the key screens or the hero: soft mist over still water, sun rays through leaves, a pale sky with drifting clouds, or light moving slowly across the product. Use video, a canvas or layered CSS gradients. Mark `GlassCard` as `live` where something moves behind it.
- **Cinematic lighting.** One warm light source from the upper left, light falling off gently across the page, soft depth of field on the scene, and a faint grain. Light should lead the eye to the main action or the key detail, as the sepia sketches do.
- **Daylight stays the default.** The scene sits on the daylight canvas and lapis family. Use a dark scene only when Samuel asks for one.
- **Readable over the scene.** Keep the scene soft enough that text on glass passes WCAG AA contrast. Dim or blur the scene behind long text rather than making the glass heavier.
- **Calm words.** Short, kind, plain sentences. No pressure, urgency or guilt words.
- **Honest concepts.** A UI exploration is labelled as a concept, with no invented reviews, user counts or stats.

## 5. Motion and focus

Plan movement with the screen map in step 2. Build the complete flow with motion off first. Then add one cue at the point where a person could lose their place.

### Map the handoff

For each important path, record the trigger, what stays in view, the destination, and what Back or Close restores. Start with one round trip.

| Path | Visual cue | Keyboard focus and return |
| --- | --- | --- |
| Project card → detail | Carry the same artwork into the detail header. Let the surrounding page fade. | Focus the new heading on forward navigation. Back restores the original card and scroll position. |
| Opening links → section | On a portfolio, the links can settle into a fixed bar. Keep the selected label visible. | On link activation, focus the section below the bar. Passive scrolling only updates the active marker. |
| List → inspector | Keep the selected row visible. Fade in the inspector beside it. | Keep focus on the row for a preview. For a modal, move focus inside, contain Tab, and return to the opener on close. |
| Tab → tab | Keep the frame still. Move the active marker and replace the content. | Keep focus on the selected tab. Let Tab enter the panel. |

Use the router's existing focus and scroll behavior where it meets the plan. For custom heading focus use tabindex="-1" and focus({preventScroll:true}) after mount. Preserve a visible focus ring. If a returning item disappeared, choose the nearest remaining item or list heading.

### App motion reference · one session across screens

BearPlans shows how an action can follow a person across tabs. Use this pattern only when a real activity continues elsewhere.

1. **Start.** In Assistant, accepting a focus proposal starts the clock immediately. A visual copy of that proposal lifts 10 px and settles into the live bar over 720 ms. Reserve this longer movement for a change of location. Ordinary Start buttons need no flight.
2. **Continue.** Keep the task name, time and pause control in the bar across tabs. Track shows the full timer instead. Both read from one session. Changing screens must never reset the clock or duplicate controls.
3. **Finish.** When the session ends, retire the bar. Cancel its exit on Undo. When paused, hold the activity dot still and label the state in words.
4. **Focus.** Opening a task from Feed focuses that task in Plan. Switching tabs keeps focus on the tab. Undo returns focus to the affected row. An animated copy never receives focus.
5. **Test.** Start, switch tabs mid-flight, open Track, pause, return, finish and immediately undo. Verify one correct timer and one usable control set throughout. Repeat with motion off and no measurable destination. Show the current state directly in either case.

### Choose the pace

- **Controls.** Leave kit motion intact. For custom controls use 80–120 ms on press and 160–220 ms on release or hover. Give keyboard focus the same emphasis immediately.
- **App screen entry.** BearPlans fades the content up 6 px over 500 ms with cubic-bezier(0.22, 1, 0.36, 1). Keep the navigation and 40 s background drift continuous. Use this for a distinct workspace change. Skip the rise when a live bar is already moving.
- **Frequent tasks.** Use 160–240 ms for a panel or tab change. A fade or 4–8 px shift is enough. Show input feedback immediately.
- **Page changes.** For a portfolio use SamWEB's overlapping 420 ms exit and 600 ms entrance as a starting point. Keep the shared artwork sharp. If there is no shared object, a subtle scale from 1.015 to 1 can bring the new scene into focus. Keep reading text crisp. Use --ease-out and avoid bounce.
- **Ambient motion.** Slow or pause the scene when a detail opens. Skip scroll reveals during page entry. Keep the result visible even if media, glass or animation fails. Keep timed indicators accurate and provide a text equivalent.

### Implement and verify

Use native View Transitions when supported by the router and browser. Give the same artwork a stable name based on its ID, unique in each view. If duplicates exist, name only the selected instance. Use a single navigation handler and let normal navigation work without the API. Never wait for an animation to finish before accepting input.

Prefer opacity and transforms. Avoid full-screen animated blur on layered glass. If links move into a bar, keep one interactive set at a time. Make visual copies inert, hidden from assistive technology and unable to intercept taps. Preserve focus when switching sets. Reverse from the current position on interruption, or settle immediately on resize.

With prefers-reduced-motion, skip travel, zoom, blur, stagger and scene drift. Show the final state immediately with a still scene and a clear selected marker. Keep the same focus and history behavior.

At each milestone test the round trip using pointer and keyboard. Try rapid Back, a direct detail URL, interrupted navigation, slow images and reduced motion. Check for a jump, double image, hidden heading, stale selection or lost focus. Record what you tested and what remains unverified.

## 6. Writing

Samuel writes in English as a second language. Keep page copy short, plain and in whole sentences. When he gives wording, keep his meaning, fix the grammar, and show him the final lines before shipping. Dialog copy follows Apple's alert rules: verb buttons, Cancel first, main action last, never Yes/No. Before finishing, list all visible text for Samuel to check.

## 7. Review after each milestone

A milestone is: the navigation and screen list are built, each screen (or page section) is finished, and the work is about to be handed back. At each one, check the work against `DESIGN_RULES.md` before going on.

- Check on a 390px narrow render and a wide one, with text size at 200%, with keyboard only, and with reduced motion on.
- Report each problem in three parts:
  - **What:** the problem, on which screen or control.
  - **Why:** the rule in `DESIGN_RULES.md` it breaks.
  - **Fix:** the change, in the project's framework.
- Fix every **(blocking)** problem before the next milestone. List the others for Samuel with your suggested fix.
- End the review with a short line: which milestone, how many rules checked, what was fixed, what is left.

## 8. Before you finish

- The last milestone review is done, with no blocking problems left.
- Kit files untouched, imports from the right file, real promises, one height per row, 8px between glass buttons.
- Glass only on controls and one focal panel; clear glass has something to bend.
- Colours are canvas, ink, lapis and sepia only; full lapis only on the main action.
- No caption or figure title ends in a period.
- The screen feels calm: one main action, a slow scene behind the glass, text on glass at WCAG AA contrast.
- App mode: no hero or marketing sections; every feature is reachable from the navigation; the main flow works end to end; each screen has its empty, loading, error and done states.
- Check a wide and a 390px narrow render: the promise, the action and the proving detail are readable. Tab through the controls and see focus. Turn on reduced motion. Report which states you checked.