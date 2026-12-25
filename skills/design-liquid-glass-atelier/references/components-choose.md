# Choice components

Cards for things you choose or set. Shared rules are in [components.md](components.md). Each card names its own file: the local `index.ts` does not export these eight. Slider, Switch and Checkbox are in `liquid-glass/controls/`.

## Select (`GlassSelect` from `glass-select.tsx`)
**Use it for:** one value from a short list that stays shown on the button.
**Not for:** two to five options that fit on one line (Tabs), or actions (Dropdown Menu).
**Look:** label above a 48 px pill, 256 px wide (set `w-*` in `className`). Rows are 40 px, the list scrolls past 288 px. The list opens attached to the button.
**States:** `placeholder` only while nothing is chosen. The chosen row is semibold, with no check mark. Disabled rows are dimmed. Keep the reset choice ("All projects") as a real option, not as `null`.
**Colour:** neutral glass only: no prop paints the button. It reads light or dark from the first painted `background-color` around it and drops the alpha, so a faint black panel reads as black. Put it on an opaque surface token.
**Motion:** kit motion: the list swells out on a neck. `tempo="quick"` is faster.
**Keyboard and focus:** arrows, Home, End and typed letters move, Enter picks. Escape or an outside press closes; focus returns to the button.
**Avoid:**
- `search`, `group`, `empty` or `surface`: all **v4**. For a long list, tell Samuel.
- Several on one screen.
- `bg-*` in `className` expecting to colour the button: it styles the wrapper.
**Check:**
- [ ] After a choice, the reset option and every other option can still be picked.
- [ ] Text is readable on the real panel in light and dark.
- [ ] On touch, rows are 44 px: the component has no row class, so use the touch areas in components.md.
```tsx
<GlassSelect label="Project" value={project} onValueChange={setProject}
  options={[{ value: 'all', label: 'All projects' }, ...projects]} />
```

## Dropdown Menu (`GlassDropdownMenu` from `glass-dropdown-menu.tsx`)
**Use it for:** a few actions on one thing, kept out of the way.
**Not for:** a value that stays chosen (Select), or checks, radios and submenus (Menu).
**Look:** 40 px pill trigger (`GlassDropdownMenuTrigger`), list at least 176 px wide, 40 px rows, attached to the trigger. `destructive` items are red: put them last, after `GlassDropdownMenuSeparator`.
**States:** disabled items are skipped. A press runs `onSelect` and closes; `closeOnSelect={false}` keeps it open.
**Colour:** light or dark is read as in Select. A `bg-*` on the trigger does not show unless you also pass `data-glass-fill=""`; then the kit takes the colour without its alpha. Text turns near-black or white by that colour.
**Motion:** kit motion. Default: a neck, it flips when there is no room. `over="center"` or `"edge"` unfolds the button instead; it then does not flip.
**Keyboard and focus:** Enter opens, arrows and typed letters move, Escape or an outside press closes; focus returns to the trigger.
**Avoid:**
- Deleting straight from `onSelect`. Ask first in a dialog that names what goes.
- An icon-only trigger without `aria-label`.
- `asChild` on anything but a `GlassButtonGroupItem` inside a `GlassButtonGroup`: there is no glass to open from.
**Check:**
- [ ] Opening and closing moves nothing else on the page.
- [ ] Delete looks different and asks before it acts.
- [ ] On touch, pass `min-h-11` to the trigger and to each item.
```tsx
<GlassDropdownMenu><GlassDropdownMenuTrigger className="min-h-11">Options</GlassDropdownMenuTrigger>
  <GlassDropdownMenuContent><GlassDropdownMenuItem onSelect={rename}>Rename</GlassDropdownMenuItem>
    <GlassDropdownMenuItem destructive onSelect={askDelete}>Delete</GlassDropdownMenuItem></GlassDropdownMenuContent></GlassDropdownMenu>
```

## Menu (`GlassMenu` from `glass-menu.tsx`)
**Use it for:** a card's "..." button, checks or one choice inside a menu, groups, a submenu, or a menu that opens to one side.
**Not for:** a few plain actions (Dropdown Menu), a value shown on the control (Select), or a form (Popover).
**Look:** 48 px pill trigger (`w-12 px-0` makes it round) that becomes the menu. `side` is `bottom` (default), `top`, `left` or `right`; `align` is `start` (default), `center` or `end`; `sideOffset` 8. It flips when there is no room. Rows are 40 px.
**States:** `GlassMenuCheckboxItem` shows a check and stays open. `GlassMenuRadioItem` (in `GlassMenuRadioGroup`) shows a dot. A reset choice is one more radio item that always stays. `destructive` is red.
**Colour:** as Dropdown Menu, including `data-glass-fill` on the trigger.
**Motion:** kit motion: the button's glass grows into the menu and shrinks back.
**Keyboard and focus:** arrows move, right opens a submenu, left closes it, Enter or Space runs. Escape or an outside press closes; focus returns to the button.
**Avoid:**
- A `GlassMenu` on every row of a long list: one glass canvas per row is too heavy. Use a plain "..." button with a menu built from `Menu`, `MenuTrigger`, `MenuContent` and `MenuItem` of `@ui-sdk/react/menu`, on your own opaque surface.
- `GlassMenuTrigger asChild` on a plain button. The kit's open motion needs a glass anchor, so the items may stay invisible.
- Deleting straight from `onSelect`.
**Check:**
- [ ] The menu stays on screen next to every edge of the window.
- [ ] The "..." button has an `aria-label`.
- [ ] On touch, pass `min-h-11` to each item (rows are 40 px).
```tsx
<GlassMenu><GlassMenuTrigger aria-label="More" className="w-12 px-0"><Ellipsis /></GlassMenuTrigger>
  <GlassMenuContent align="end"><GlassMenuCheckboxItem value="pin" checked={pinned} onCheckedChange={setPinned}>Pinned</GlassMenuCheckboxItem>
    <GlassMenuItem destructive onSelect={askDelete}>Delete</GlassMenuItem></GlassMenuContent></GlassMenu>
```

## Popover (`GlassPopover` from `glass-popover.tsx`)
**Use it for:** a few choices or a short field that belong to one button.
**Not for:** a list of actions (Dropdown Menu), a form value (Select), a hover hint, or anything long (a dialog).
**Look:** 48 px pill trigger; surface 288 px wide, 26 px corners, 16 px padding, lying over the button. Parts: `GlassPopoverTitle`, `GlassPopoverDescription`, `GlassPopoverClose`. `over="center"` (default) or `"edge"` (then `side` picks up or down).
**States:** `GlassPopoverClose` closes and runs `onClick`. `variant="quiet"` (default) is the Quiet role, `"solid"` the Strong role. For the Main action add `bg-(--lapis)! text-white!`.
**Colour:** as Dropdown Menu, including `data-glass-fill` on the trigger.
**Motion:** kit motion: the button unfolds, `from="bottom"` by default. Around the button it never flips.
**Keyboard and focus:** focus moves in on open. Escape, an outside press, focus leaving or a Close part closes it; focus returns to the button.
**Avoid:**
- A trigger near the top or bottom of the screen with `over="center"`.
- Changes with no way to back out. Keep a draft, with Cancel and a Save.
- Relying on the trigger while open: it is hidden.
**Check:**
- [ ] Cancel, Escape and an outside press each leave the old value.
- [ ] The page below does not move, and the surface is whole on a 390 px screen.
- [ ] On touch, pass `min-h-11` to each Close button (they are 40 px).
```tsx
<GlassPopover><GlassPopoverTrigger>Remind me</GlassPopoverTrigger><GlassPopoverContent>
  <GlassPopoverTitle>Remind me</GlassPopoverTitle>
  <GlassPopoverClose className="min-h-11" onClick={() => remind('hour')}>In an hour</GlassPopoverClose>
  <GlassPopoverClose className="min-h-11">Cancel</GlassPopoverClose></GlassPopoverContent></GlassPopover>
```

## Slider (`RangeSlider` from `controls/RangeSlider.tsx`)
**Use it for:** a rough value on a range: volume, brightness, opacity. It has one thumb, despite the name.
**Not for:** exact numbers (a number input), or confirming an action (Slide to Confirm).
**Look:** label and value above the track; up to 448 px wide. Track 8 (`sm`), 12 (`md`, default), 18 (`lg`) or 26 px (`xl`). Thumb is a white pill that turns to clear glass while held.
**States:** always pass `label`, `value` and `onChange`: the defaults ("Volume", 50) are demo values. The shown value is a rounded whole number, so use whole steps. There is no `disabled` prop. Rolling digits are **v4**.
**Colour:** `color` takes hex, `rgb()` or a named colour, never a CSS variable. Read the token's value at run time, again when the theme changes, or keep one shared light and dark constant beside the tokens.
**Motion:** kit motion. Drag the thumb, or press the track to jump there. A touch taken for a scroll changes nothing only if the thumb had not moved.
**Keyboard and focus:** arrows step, Page Up and Down move a tenth, Home and End jump. Focus ring is around the track.
**Avoid:**
- Saving on every `onChange` call: it runs all through a drag. Wait until the value rests.
- `label=""`: the input loses its name.
- Leaving `color` out (kit blue).
**Check:**
- [ ] Drag, track press and arrow keys all set the value, in light and dark.
- [ ] On touch use `size="lg"` (about 46 px hit area; `md` is about 34).
- [ ] After a theme change the fill has the new token colour.
- [ ] At 390 px wide the page does not scroll sideways: the glass draws about 29 px past the track, so give the page `overflow-x: clip`.
```tsx
<RangeSlider label="Volume" value={volume} onChange={setVolume} size="lg" color={lapis} />
```

## Switch (`Switch` from `controls/Switch.tsx`)
**Use it for:** a setting that applies at once.
**Not for:** a choice saved with a button, or items in a list (Checkbox).
**Look:** track 22 (`sm`), 28 (`md`, default) or 36 px (`lg`) with a white knob. Label 13 px on the right (`labelSide="left"` moves it), optional quieter `description`.
**States:** on, off, disabled. Always pass `label`, `checked` and `onChange`: the label default is "Notifications". No pending state exists.
**Colour:** `color` is the track while on; same rule as Slider.
**Motion:** kit motion: the knob swells to a lens while it crosses. Tap, drag or flick it.
**Keyboard and focus:** Space and Enter flip it. Focus stays on it.
**Avoid:**
- A Save button beside it.
- Leaving `checked` unchanged when saving fails: the switch keeps the new position. Set the new value first, then set it back.
- `label=""`: there is no `aria-label` prop, so the switch has no name.
**Check:**
- [ ] The effect happens on the flip, and a forced failure flips it back and says why in a pop-up.
- [ ] Tap and drag both work, in light and dark.
- [ ] On touch, the hit area is 44 px high: `size="lg"` plus the touch areas in components.md.
```tsx
<Switch label="Notifications" checked={on} color={lapis}
  onChange={(next) => { setOn(next); save(next).catch(() => { setOn(!next); showError() }) }} />
```

## Checkbox (`Checkbox` from `controls/Checkbox.tsx`)
**Use it for:** choices saved with a button, and marking items in a list.
**Not for:** a setting that applies at once (Switch), or one of several (Tabs, Select).
**Look:** glass cap over a box of 18 (`sm`), 22 (`md`, default) or 28 px (`lg`); `shape` `rounded` or `circle`. The mark is white.
**States:** always pass `checked`, `onChange` and `label`: the defaults are checked and "Remember this device". Checked stays visible at rest. There is no mixed state and no `aria-label` prop.
**Colour:** `color` is the box while checked; same rule as Slider.
**Motion:** kit motion: the cap swells under the press and the mark draws in.
**Keyboard and focus:** Space toggles. Focus stays on the box.
**Avoid:**
- Putting an item's title in `label`: a press on it checks the item. Only the box checks; the title is a separate link that opens. Give `label` the name for screen readers ("Mark Buy milk as done") and hide it with the app's CSS as below.
- A scroll area with no side padding: the glass draws past the box. Leave at least 12 px on the left.
- Leaving `checked` unchanged after a failed save: the box keeps the new state.
**Check:**
- [ ] Click the title: the item opens and stays unchecked. Click the box: only the check changes.
- [ ] The left edge is whole at rest, pressed and focused inside the scroll area.
- [ ] A screen reader reads a name for every box.
- [ ] On touch, the hit area is 44 x 44 px: `size="lg"` plus the touch areas in components.md.
```tsx
<Checkbox label="Email me a receipt" checked={receipt} onChange={setReceipt} color={lapis} />
<span className="only-box"><Checkbox label={`Mark ${title} as done`} checked={done} onChange={setDone} color={lapis} /></span>
```
```css
.only-box { position: relative; display: inline-flex; }
.only-box label { position: absolute; width: 1px; height: 1px; min-height: 0 !important; overflow: hidden; clip-path: inset(50%); }
```

## Date Reel (`GlassDateReel` from `glass-date-reel.tsx`)
**Use it for:** a near date or time, mostly on touch: send later, a reminder, a booking.
**Not for:** far or well known dates such as a birthday (a plain field), or choosing by weekday (a calendar).
**Look:** wheels 242 px high in 36 px rows, with a flat band across them, not glass. `mode` is `datetime` (default), `date` or `time`. Open it in a Popover (give the content `w-auto`), with Cancel and a Set button.
**States:** the value is an ISO string: `"2026-12-10T09:00"`, `"2026-12-10"` or `"09:00"`. Always pass `value` or `defaultValue`: without them the wheels show now but your state stays empty. `minuteStep` is 1, 5, 10, 15 or 30.
**Past dates:** `min` does not stop the wheels. An earlier choice only turns the band text red (`min` also sets the first year). Disable Set and refuse the save yourself.
**Motion:** kit motion: drag, flick, mouse wheel, or tap a row off the band. `onValueChange` runs when a wheel rests.
**Keyboard and focus:** Tab goes wheel to wheel; arrows, Page Up and Down, Home, End and digits change it. In a Popover, Escape closes.
**Avoid:**
- Writing straight to stored data from `onValueChange`. Keep a draft until Set.
- A due date with `min` and no check on save.
- A start value from "now" without rounding up: it can be just before `min`.
**Check:**
- [ ] Choosing a past time and saving is refused, and the message says why.
- [ ] Cancel and Escape keep the old value.
- [ ] Set pressed right after a flick saves what the band then shows.
- [ ] All wheels (six, or five with a 24-hour clock) show in full at 390 px wide (six are about 270 px together), and each drags with a finger.
```tsx
<GlassDateReel aria-label="Due" value={draft} onValueChange={setDraft} min={earliest} minuteStep={5} />
<GlassButton disabled={!draft || draft < earliest} onClick={() => save(draft)}>Set</GlassButton>
```
