# Landing pages and portfolios · SamWEB

- Glass is for controls and for one focal pop-up, never for layout boxes. Sidebars, sections and panels are plain.
- Each page has one memorable moment: one short promise, one action, one real product scene. Float one lightly frosted panel (`GlassCard`, or `.glass`) at the edge of that scene so a sliver of the artwork shows through its margin. Inside it, show one real result or changed state.
- Clear glass needs something to bend: the living scene (section 4), a photo, a screenshot or the sepia sketch layer. Over a flat colour, use `material="tinted"` with a `bg-*` class (or `.glass--tinted`).
- Put the strongest evidence next to the promise it supports. Claim only what a real screen, recorded run or demo shows; label concepts as concepts.
- The middle of a page answers the questions a visitor would really ask, each paired with a view of the product. The close returns to the opening motif and names the next action honestly.

## Storyboard one visit

Choose the evidence before writing the headline. For a new visitor, show the outcome first. For a returning visitor, make the demo or project easy to reopen. Reserve space for screenshots and captions before media loads.

## Motion and focus

| Path | Visual cue | Keyboard focus and return |
| --- | --- | --- |
| Project card → detail | Carry the same artwork into the detail header. Let the surrounding page fade. | Focus the new heading on forward navigation. Back restores the original card and scroll position. |
| Opening links → section | On a portfolio, the links can settle into a fixed bar. Keep the selected label visible. | On link activation, focus the section below the bar. Passive scrolling only updates the active marker. |

- **Page changes.** For a portfolio use SamWEB's overlapping 420 ms exit and 600 ms entrance as a starting point. Keep the shared artwork sharp. If there is no shared object, a subtle scale from 1.015 to 1 can bring the new scene into focus. Keep reading text crisp. Use --ease-out and avoid bounce.

- Let the opening links settle into the header when they reach it. Reverse smoothly if the visitor scrolls back halfway. Keep native anchors usable without animation.
- For a project grid, carry only the selected image into its detail view. Never replay the whole introduction on Back.
- For a guided demo, show one decision and its consequence per step. Give the visitor control of the pace and a visible Skip action for cinematic openings.

## Review

At 390 px and desktop width, check the promise, action and evidence together. Follow the action to its actual destination and back. Open a detail URL directly. Test with images delayed, motion off and keyboard only. Verify that the final result remains readable without scrolling through an animation.
