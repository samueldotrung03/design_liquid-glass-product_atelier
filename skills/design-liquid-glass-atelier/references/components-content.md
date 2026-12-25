# Content components

Cards for things that hold or deliver content. Shared rules are in [components.md](components.md). Input, Search, Dialog, Accordion and Toast are not exported from the local index: import each from its own file.

## Card (`GlassCard` from `glass-card.tsx`)
**Use it for:** one focal pop-up or small widget over a picture, colour or motion.
**Not for:** layout boxes, forms or long text (an ordinary frosted CSS panel), or one clickable action (Button).
**Look:** frosted glass, tint 0.85 light and 0.62 dark, blur 3, corners 28 px (any `rounded-*` replaces it). A `tint` you pass applies to light and dark. Colour the glass with `optics.tintColor`. `surface`, `tintAmount`, `tintColor` and `adaptive` are **v4**.
**States:** one state. Show the name only; details open on click from a real button or link inside.
**Motion:** none of its own. Set `live` only when something moves behind it, and it then redraws every frame.
**Keyboard and focus:** a plain `div`, never focused. For one thing, add `role="group"` and `aria-label`.
**Avoid:**
- Cards as the page grid, or a card inside a card.
- `onClick` on the card. It has no keyboard support.
- A see-through `background-color` on an ancestor. The glass reads the first one it finds and drops its alpha, so it sees a solid colour.
**Check:**
- [ ] There is something behind it to bend, and text reads over the lightest and darkest part.
- [ ] Moving content behind it shows through as moving (`live`), and stops with Reduce Motion.
- [ ] Details are hidden until a click or Enter.
```tsx
<GlassCard live role="group" aria-label="Now playing" className="w-64 p-5">
  <p>Now playing</p>
  <GlassButton onClick={openDetails}>Details</GlassButton>
</GlassCard>
```

## Input (`GlassInput` from `glass-input.tsx`)
**Use it for:** one line of short text, such as a name, an address or a code.
**Not for:** several lines (a textarea), a known list (Select), or searching many kinds of things (Search).
**Look:** frosted pill, `sm` 32, `md` 40 (default), `lg` 48 px; 18rem wide. Use `lg` on touch screens. `start` and `end` hold an icon or fixed text. There is no `surface` prop (**v4**).
**States:** empty, typed (a clear button splits off; `clearable` is on by default), disabled (40%), invalid. An error says what is wrong and how to fix it: "Enter an email like name@site.com." Wrap in `Field` from `@ui-sdk/react/field` and set `hideAfter={0}`, or the message pill leaves after 2 seconds.
**Motion:** kit motion: the clear droplet splits and melts; a failed check shakes the field.
**Keyboard and focus:** native input. The clear button is the next tab stop only while there is text, and returns the caret to the field. The local kit draws no focus ring on the field, so add one on the pill as below.
**Avoid:**
- A placeholder as the only name. Use a `FieldLabel` or `aria-label`.
- Page-wide `input` or `button` styles. Write them with `:not([data-slot]):not([data-glass-host] *)`: some kit buttons have no `data-slot`.
- A ring on the inner `input` (`inputClassName`).
**Check:**
- [ ] Tab to the field: one ring follows the whole pill.
- [ ] A bad value shows a message that names the fix, and it stays.
- [ ] The message does not cover the next control. It hangs below the field, so leave about 32 px free there.
```tsx
<Field name="email">
  <FieldLabel>Email</FieldLabel>
  <GlassInput type="email" required size="lg" className="has-[input:focus-visible]:outline-2 has-[input:focus-visible]:outline-offset-2 has-[input:focus-visible]:outline-(--focus-ring,#3291FF)" />
  <GlassInputError match="valueMissing" hideAfter={0}>Enter your email.</GlassInputError>
  <GlassInputError match="typeMismatch" hideAfter={0}>Enter an email like name@site.com.</GlassInputError>
</Field>
```

## Search (`GlassSearch` from `glass-search.tsx`)
**Use it for:** finding one thing among several kinds, from one field that opens into results.
**Not for:** a form value (Select), a few actions (Menu), or filtering one simple list (Input).
**Look:** 48 px frosted field, 20rem wide. Results drop over the page, at most `min(20rem, 60vh)` high. Leave room below and at the end. `label` and `layers` are required. There is no `surface` prop (**v4**).
**States:** empty, results, and "No results" (`empty`, already the default). A slow layer (`search`) shows no spinner. A layer that fails is silent and can end as "No results": catch the error inside `search` and, unless the request was aborted, open a failure dialog. Do the same when `onAction` fails; the field only keeps its text.
**Motion:** kit motion. After 2 seconds (`layersAfter`) under focus or pointer, up to four layer buttons split off. `tempo="quick"` opens faster.
**Keyboard and focus:** focus stays in the field. Arrows move, Enter runs, Tab or Right at the end takes the completion. Escape clears the text, then the chosen layer; Backspace in an empty field drops the layer. The local field has no focus ring: add one to the inner glass host.
**Avoid:**
- Your own results list, empty line or clear button.
- A parent with `overflow-hidden` that cuts the results or droplets.
- Ignoring the `signal` in `search`.
**Check:**
- [ ] Nonsense text shows "No results".
- [ ] The open list is fully visible at 390 px wide.
- [ ] A forced search failure opens a dialog that says what failed and what to do.
```tsx
<GlassSearch label="Search" placeholder="Search" layers={layers} onAction={openResult}
  className="[&_[data-glass-host]:has(input:focus-visible)]:outline-2 [&_[data-glass-host]:has(input:focus-visible)]:outline-(--focus-ring,#3291FF)" />
```

## Dialog (`GlassDialog` from `glass-dialog.tsx`)
**Use it for:** a short task the page waits for, a question before an action with side effects, or a failure.
**Not for:** a little more about one control (Popover), or news that asks nothing (Toast).
**Look:** centred pane, 28rem wide (20rem with `alert`), tint 0.6, blur 10.25, page dimmed 0.3, corners 38 px, buttons 48 px. The main button is `variant="solid"`; it is Apple blue, so give it `bg-(--lapis)!`. An answer that deletes something is `variant="destructive"` (red words) instead.
**States:** always a `GlassDialogTitle`. Cancel first, main action last, verb buttons, never "Yes" or "No". Before a side effect, name what happens: "Delete 3 files?" then "Cancel" and "Delete Files". A failure: "Not saved", "The server did not answer. Check your connection, then try again.", "Close" and "Try Again".
**Motion:** kit motion: it fades and grows in, and leaves faster. With Reduce Motion it only fades.
**Keyboard and focus:** focus stays inside and returns to the opener. Escape and Command-period close. With `alert`, focus starts on the first Close button and a press outside does nothing.
**Avoid:**
- Scrolling the pane. Put long content in a child with `min-h-0 overflow-y-auto`, title and buttons outside it.
- The destructive answer first in an `alert`: it gets focus.
- A dialog that opens by itself when the page loads, except for a failure.
**Check:**
- [ ] Escape closes it and focus is back on the opener.
- [ ] The buttons read correctly side by side, and stacked with the main action on top.
- [ ] With long content at a short window, title and buttons stay in view.
```tsx
<GlassDialog alert><GlassDialogTrigger>Delete</GlassDialogTrigger><GlassDialogContent>
  <GlassDialogTitle>Delete 3 files?</GlassDialogTitle>
  <GlassDialogDescription>You cannot get them back.</GlassDialogDescription>
  <GlassDialogFooter><GlassDialogClose>Cancel</GlassDialogClose>
    <GlassDialogClose variant="destructive" onClick={remove}>Delete Files</GlassDialogClose></GlassDialogFooter>
</GlassDialogContent></GlassDialog>
```

## Accordion (`GlassAccordion` from `glass-accordion.tsx`)
**Use it for:** history, long lists and answers that start folded. `variant="tiles"` for long lists and questions; the default pills for a few short features.
**Not for:** switching views where one always shows (Tabs), actions (Menu), or text everyone must read.
**Look:** frosted glass, tint 0.6, blur 10.25; put it over a picture or colour. Pills have a plus and open into a card at most 400 px wide. Tiles are one full-width block with a chevron.
**States:** all closed at first: give no `defaultValue`. One open at a time (`multiple` allows more). The label names what is inside: "History".
**Motion:** kit motion: a pill grows into its card; tiles part with a bounce (`bounce={false}` removes it). `tempo="quick"` is faster.
**Keyboard and focus:** labels are buttons in `h3` headings; Enter and Space open. Pills: focus moves into the card, Escape or Close returns it to the pill, and the open label is hidden, so place `GlassAccordionClose`. Tiles: press the question again to close.
**Avoid:**
- Pills for a long list: tiles fold and scan better.
- Tiles wrapped in `GlassAccordionList`, or pills without it.
- Changing the pill's size with `className`. The motion owns it.
**Check:**
- [ ] Every item is closed on first load.
- [ ] An open card or tile shows all its text at 390 px wide.
- [ ] Open and close with the keyboard only.
```tsx
<GlassAccordion variant="tiles">
  <GlassAccordionItem value="history">
    <GlassAccordionTrigger>History</GlassAccordionTrigger>
    <GlassAccordionContent>{entries}</GlassAccordionContent>
  </GlassAccordionItem>
</GlassAccordion>
```

## Toast (`GlassToaster` and `toast` from `glass-toast.tsx`)
**Use it for:** short news the person cannot already see, or one way back with "Undo".
**Not for:** failures or questions (Dialog with `alert`), a field error (Input), or a change already on screen.
**Look:** frosted pane, at most 22.5rem wide, top end of the screen (`side`, `align`), 16 px from the edges.
**States:** one short title, such as "Message archived", with "Undo" when it can be undone. Pass `duration: 4000` (longer by default). No `toast.error`. Do not use `toast.promise` for work that can fail; await it, then toast success or open the dialog.
**Motion:** set `gather={false}` so the page stays still. The toast still grows in slightly, and can be swiped away.
**Keyboard and focus:** never takes focus by itself. F6 goes to the newest toast and back; Escape closes the focused one. Timers wait under pointer or focus.
**Avoid:**
- A second `GlassToaster` for the same news.
- "Saved" when the saved value is in view.
- An "Undo" that does not restore, or two ways back.
**Check:**
- [ ] It leaves after about 4 seconds, and the page does not warp.
- [ ] "Undo" restores the item; a failed undo opens a dialog.
- [ ] On touch, "Undo" is easy to hit (the kit's button is 32 px; the second form below makes it 44).
```tsx
<GlassToaster gather={false} />
// or, for touch screens:
<GlassToaster gather={false}>{() => <GlassToast><GlassToastTitle /><GlassToastAction className="h-11!" /></GlassToast>}</GlassToaster>

toast('Message archived', { duration: 4000, action: { label: 'Undo', onAction: restore } })
```
