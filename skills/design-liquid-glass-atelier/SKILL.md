---
name: "design-liquid-glass-atelier"
description: "Design or restyle an app (BearPlans layout and motion) or a landing page (SamWEB transitions) in Samuel's liquid glass style: calm cinematic daylight scenes under glass, lapis accent, sepia Da Vinci sketches, checked against the design rules after each milestone."
---

# Liquid Glass Atelier

This skill applies Samuel's design: where glass goes, what sits behind it, and how the page looks, reads and moves. Installing the kit and adding tokens is `design-liquid-glass-setup`'s job.

## 0. Make sure the project is set up

Look for `LIQUID_GLASS.md` at the project root. If it is missing, run `design-liquid-glass-setup` first, then come back. Read it to learn the path (React kit or CSS glass) and where the tokens live. Also read `DESIGN_RULES.md`; if missing, use setup section 7 to add it without reinstalling the kit. Kit docs are in the local folder `${LIQUID_GLASS_HOME:-$HOME/.claude/vendor/liquid-glass-design_clone}/skills/liquid-glass/`; read them there, never online.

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

Read the selected guide before planning the first screen.

- [Product design](product-design/README.md) covers BearPlans layouts, task states and session continuity.
- [Landing page](landing-page/README.md) covers SamWEB storytelling, project transitions and navigation.

For a project with both, apply each guide to its own routes. Share tokens and components. Keep the site header outside the working app. Test the landing action into the app and browser Back.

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

Use the router's existing focus and scroll behavior where it meets the plan. For custom heading focus use tabindex="-1" and focus({preventScroll:true}) after mount. Preserve a visible focus ring. If a returning item disappeared, choose the nearest remaining item or list heading.

### Choose the pace

- **Controls.** Leave kit motion intact. For custom controls use 80–120 ms on press and 160–220 ms on release or hover. Give keyboard focus the same emphasis immediately.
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
- Glass follows the selected guide; clear glass has something to bend.
- Colours are canvas, ink, lapis and sepia only; full lapis only on the main action.
- No caption or figure title ends in a period.
- The screen feels calm: one main action, a slow scene behind the glass, text on glass at WCAG AA contrast.
- Check a wide and a 390px narrow render: complete the selected guide’s review. Tab through the controls and see focus. Turn on reduced motion. Report which states you checked.
