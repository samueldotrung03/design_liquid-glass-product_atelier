# Liquid Glass Atelier

A design workflow for apps and portfolios with daylight scenes, lapis controls and sepia sketches.

## Start here

1. Use [Setup](design-liquid-glass-setup.skill) to prepare the project, tokens and design rules.
2. Use [Atelier](design-liquid-glass-atelier.skill) to map the main task and its return path. [Read the skill](skills/design-liquid-glass-atelier/SKILL.md).
3. Build one complete round trip with motion off. Check focus and scroll restoration. Add one visual cue and test it on phone and desktop before applying it elsewhere.

For a portfolio, try opening a project and going back. The artwork connects the two views. On return, the same card should be visible and ready for keyboard input.

The motion guidance draws on [SamWEB's project artwork](https://github.com/samueldotrung03/SamWEB-workspace/blob/b224cc8/src/lib/components/Plate.svelte), [page transitions](https://github.com/samueldotrung03/SamWEB-workspace/blob/b224cc8/src/app.css) and [navigation](https://github.com/samueldotrung03/SamWEB-workspace/blob/b224cc8/src/lib/lead.js). The skill describes the behavior. Projects implement it in their own framework.

The [original upload](archive/design-liquid-glass-atelier.skill) and v3 ZIP are older versions. Use the root Atelier file for the revised guidance.

## App reference

BearPlans Atelier (port 5180) informs the [app layout](skills/design-liquid-glass-atelier/SKILL.md#app-reference--bearplans-atelier-5180) and session behavior. Try accepting a focus proposal, switching tabs and opening the timer. The task stays recognizable as the available space changes. Save the longer animation for that handoff and keep repeated actions quick.
