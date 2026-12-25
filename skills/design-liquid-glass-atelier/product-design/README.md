# Product design

Apply the main skill’s design contract first. The proportions, palette and timings below are optional references from an earlier planner app, not product requirements or automatic permission to add features. Current project decisions and the user’s selected profile take precedence.

1. **Start from features, not looks.** Before any layout, list the app's core features and the jobs a person does with them (for example: start a session, pick from a library, set an alarm, see history). Inspect existing behavior first. If a material feature is unclear, identify the missing decision; any suggestion is a proposal, not permission to implement it.
2. **Map the structure.** Decide the navigation: a bottom tab bar on phones (3 to 5 tabs), a sidebar or top bar on desktop. Every feature is reachable from it. Write the screen list and the main flow (from opening the app to finishing the key task) before building.
3. **One screen per task.** Each screen has one clear purpose and one main action. Show the real working parts: lists, forms, settings, players, timers, history, with realistic sample data, never lorem ipsum or empty boxes.
4. **Design every state.** For each screen: empty (first use), loading, error, and done or success. Include onboarding only if the app needs it to work.
5. **Make it work.** Tabs switch, buttons do something, forms check their values, settings persist in local state. A prototype that only looks right is not finished.
6. **Selective functional glass.** Use glass where separation benefits navigation, compact controls or a transient interactive surface; not every control, popover or sheet needs it. Keep long edit sheets, lists, text, data and repeated cards on stable plain or lightly tinted reading surfaces. A brief dialog and a long form need different material treatment. If a scene is justified, start with a still frame and keep it subordinate; a solid background is valid. Ambient motion is optional, with pause and reduced-effects behavior.
7. **Density fits use.** App screens are denser than a landing page: no giant headlines, no long scroll of sections. Things a person uses often sit within thumb reach on a phone.

## Optional app layout reference

Use these proportions for a planner or similar desktop tool. Adapt them to the job in step 1.

- **List and summary.** Keep the app name left, glass tabs centered and settings right. Give the date more weight than the breadcrumb. Within 1080 px, pair a flexible task list with a 320 px progress card across a 16 px gap. Below 900 px stack the compact summary above the list. At 390 px use 16 px gutters and keep the first task within reach.
- **Reading surfaces.** Group rows on warm paper with fine ink dividers. Use ink #1B1A17 and secondary ink #55524B. Only for the explicitly selected historical Atelier profile, let faint sepia geometry peek out beyond the right edge of the summary. If space runs out, crop the drawing before shrinking text. In repeated actions, give just the recommended next action the solid lapis fill.
- **One session.** When the job narrows to one session, keep the same header and scene. Replace the columns with one centered timer or one empty state that points back to the task list. Leave the surrounding canvas open.
- **Dark mode when requested.** Keep the warm light direction. Use a neutral dark page with lighter cards on top, never brown-grey: canvas #121214, surface #1C1C1F, raised #2A2A2E, ink #F2F1EE, secondary ink #C9C8C4, lapis fill #3C66D4, lapis text #9DB8F5 and sepia #D9BC94. Check glass against the lightest part of the scene.

## Prototype one task first

Choose the most frequent action. Build its starting state, result, error recovery and return path before expanding the screen set. Keep feedback beside the control. A visible result can confirm success on its own.

| Path | Visual cue | Keyboard focus and return |
| --- | --- | --- |
| List → inspector | Keep the selected row visible. Fade in the inspector beside it. | Keep focus on the row for a preview. For a modal, move focus inside, contain Tab, and return to the opener on close. |
| Tab → tab | Keep the frame still. Move the active marker and replace the content. | Keep focus on the selected tab. Let Tab enter the panel. |

- **App screen entry.** Fade the content up 6 px over 500 ms with cubic-bezier(0.22, 1, 0.36, 1). Keep navigation stable. A drifting scene is not required; use an optional scene only under the main skill’s effect controls. Treat the 500 ms entry as a historical reference for a distinct workspace change, not a delay for every task. Skip the rise when a live bar is already moving.
- **Frequent tasks.** As a local starting heuristic, try 160–240 ms for a panel or tab change, then tune to distance and frequency. A fade or 4–8 px shift is enough. Show input feedback immediately.

## App motion reference · one session across screens

An action can follow a person across tabs. Use this pattern only when a real activity continues elsewhere. The Live Bar card in the [component guide](../references/components.md) has the details.

1. **Start.** Accepting or starting the activity starts its clock immediately. A visual copy of the item rises and settles into the live bar over about 950 ms; tune it to the distance. Reserve this longer movement for a change of location. Ordinary Start buttons need no flight.
2. **Continue.** Keep the task name, time and pause control in the bar across tabs. The activity's own page shows the full timer instead. Both read from one session. Changing screens must never reset the clock or duplicate controls.
3. **Finish.** When the session ends, close the bar from both sides over about 1160 ms. Cancel its exit on Undo. When paused, hold the activity dot still and label the state in words.
4. **Focus.** Opening an item from a list focuses that item where it can be acted on. Switching tabs keeps focus on the tab. Undo returns focus to the affected row. An animated copy never receives focus.
5. **Test.** Start, switch tabs mid-flight, open the activity's page, pause, return, finish and immediately undo. Verify one correct timer and one usable control set throughout. Repeat with motion off and no measurable destination. Show the current state directly in either case.

## Review

- Complete one real task with keyboard only and repeat at 390 px. Check that selection, drafts and scroll survive a round trip.
- Trigger a failed save and retry. Confirm there is one result, then undo it where supported.
- Check every feature from navigation. Verify empty, loading, error and success states. Keep marketing content outside the working interface.
