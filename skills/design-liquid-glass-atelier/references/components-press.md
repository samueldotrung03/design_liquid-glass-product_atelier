# Press components

Cards for things you press. Shared rules are in [components.md](components.md). Imports come from `@/components/liquid-glass` unless a card says otherwise.

## Button (`GlassButton` from `glass-button.tsx`)
**Use it for:** one instant action, or a link that looks like a button.
**Not for:** async work whose result shows on the button (Action Button), or choosing an option (Tabs).
**Look:** pill. Heights: `sm` 32, `md` 40 (default), `lg` 48, `xl` 64 px. The default material is `clear`, so pass `material="tinted"` and a `bg-*` and `text-*` class for each button role. There is no `surface` prop locally (**v4**).
**States:** disabled dims to 40%. A Promise returned from `onClick` keeps it pending and blocks a second press. It shows no spinner.
**Motion:** kit motion: it swells, and follows a held drag (`pull`, on by default). A changed label or icon blurs in.
**Keyboard and focus:** native button: Enter and Space. With `asChild` on a link: Enter. Focus stays on it.
**Avoid:**
- Leaving a Main button on `clear` glass.
- A `<div>` or router push for navigation. Use `asChild` with a real link.
- An icon-only button without `aria-label`.
**Check:**
- [ ] One Main button per screen or dialog, and it is tinted lapis.
- [ ] On a touch screen the hit area is at least 44 px (`sm` and `md` are smaller: use `lg`).
- [ ] A double click on an async button runs the work once.
```tsx
<GlassButton material="tinted" className="bg-(--lapis) text-white" onClick={save}>Save</GlassButton>
<GlassButton asChild><a href="/docs">Read the docs</a></GlassButton>
```

## Action Button (`GlassActionButton` from `glass-action-button.tsx`)
**Use it for:** one async action whose result belongs on the button.
**Not for:** instant actions or links (Button), or actions a stray tap must not start (Slide to Confirm).
**Look:** pill with a separate arrow droplet. `sm` 32, `md` 40 (default), `lg` 48 px. Colour it by role as for Button.
**States:** idle "Publish", pending "Publishing", success "Published", failed "Not published. Try again" (`errorLabel`). Success stays until `resetAfter` ms (default 0: stays) or `resetKey` changes.
**Motion:** kit motion: the droplet merges, a spinner turns, a check draws, the glass swells once.
**Keyboard and focus:** Enter and Space. Focus stays on the button: pending and success use `aria-disabled`.
**Avoid:**
- `onAction` that does not return the real promise. It shows success at once.
- Catching the error inside `onAction` and returning. It shows success.
- `type="submit"` inside a native form. The form also submits by itself.
- Two on one screen, or the full error reason in the label. Put the reason in a pop-up.
**Check:**
- [ ] Success appears only after the server answers.
- [ ] A forced failure shows `errorLabel`, and the next press runs again.
- [ ] Every label shows in full in all four states.
```tsx
<GlassActionButton pendingLabel="Publishing" successLabel="Published" errorLabel="Not published. Try again"
  onAction={() => publish(draft)} onActionError={report}>Publish</GlassActionButton>
```

## Button Group (`GlassButtonGroup` from `glass-button-group.tsx`)
**Use it for:** two to five actions on the same thing, or a main action with its options.
**Not for:** a choice that stays selected (Tabs), one action (Button), or unrelated actions.
**Look:** one body of glass, `sm` 32, `md` 40 (default), `lg` 48 px. The local default is `tinted`, which is white in light and dark. Give it the quiet role's `bg-*` and `text-*`, or `material="clear"`. Use `GlassButtonGroupItem`, `GlassButtonGroupSeparator` and `GlassButtonGroupText`. Nested groups make separate bodies 8 px apart.
**States:** a disabled item dims, does nothing and stays reachable with arrows.
**Motion:** the whole body swells. `reveal="Back"` shows an icon item's word on hover, focus or touch.
**Keyboard and focus:** one tab stop. Arrows move, Home and End jump, `loop` is on by default. Enter and Space press.
**Avoid:**
- A `GlassButton` inside a group.
- Icon items without `aria-label` or `reveal`.
- `reveal` together with `asChild`.
**Check:**
- [ ] Tab enters once and leaves with the next Tab.
- [ ] In dark, the body is not solid white.
- [ ] On touch, each item's hit area is at least 44 px: `size="lg"` plus the touch areas in components.md.
```tsx
<GlassButtonGroup aria-label="Message" className="bg-(--raised) text-(--ink)">
  <GlassButtonGroupItem onClick={archive}>Archive</GlassButtonGroupItem>
  <GlassButtonGroupItem onClick={report}>Report</GlassButtonGroupItem>
</GlassButtonGroup>
```

## Slide to Confirm (`GlassSlideToConfirm` from `glass-slide-to-confirm.tsx`)
**Use it for:** an action a stray tap must not trigger.
**Not for:** easily undone actions (Button), async work one press may start (Action Button), or consequences to read first (a dialog).
**Look:** full-width track. `sm` 40, `md` 48 (default), `lg` 56, `xl` 96 px. The default fill is the kit's blue: set `fillClassName` to the role token.
**States:** idle "Slide to send", pending "Sending", success "Sent", failed "Not sent. Slide to retry" (`errorLabel`). `resetAfter` defaults to 0: it stays confirmed. `disabled` dims it.
**Motion:** kit motion. Only the thumb starts a drag. It confirms at the end, past `threshold` (0.9) on release, or with a fast flick past half. Otherwise it springs back.
**Keyboard and focus:** arrows move a tenth, Page Up and Down a quarter, Home returns, End confirms. Holding Space or Enter glides to the end. Focus stays on the slider.
**Avoid:**
- `onConfirm` that does not return the real promise, or that swallows its error.
- Using End or a tap on the track as your only test. Drag it too.
- An icon or node as `children`. It must be a string: it is the slider's name.
**Check:**
- [ ] A click on the track or a short drag does nothing.
- [ ] Success appears only after the promise resolves, and a failure returns the thumb.
- [ ] Both drag and keyboard confirm exactly once.
```tsx
<GlassSlideToConfirm pendingLabel="Sending" successLabel="Sent" errorLabel="Not sent. Slide to retry"
  fillClassName="bg-(--lapis) text-white" onConfirm={() => send(payment)}>Slide to send</GlassSlideToConfirm>
```

## Tabs (`GlassTabs` from `glass-tabs.tsx`)
**Use it for:** switching a view or a range inside one section, two to five short options.
**Not for:** moving between pages (real links with `aria-current="page"`, see Tab Bar), or long lists (Select).
**Look:** pill track. Segments are `sm` 28, `md` 32 (default), `lg` 40 px; the track adds 8 px. The default pill is flat white or dark grey, so always pass `highlightClassName` as below.
**States:** selected, hover, focus. The lens copies the pill's colour and drops its alpha: a see-through colour flashes solid white as it lands, and `bg-transparent` turns black. Mix an opaque colour from your surface token, and set that same token as the background of the box around the tabs. This looks see-through on a plain panel only. A truly see-through pill over a picture is not possible with props.
**Motion:** the box slides on click, and can be dragged (also `orientation="vertical"`). Keyboard changes jump. With Reduce Motion or no WebGL2 there is no drag; click still works.
**Keyboard and focus:** a radio group: one tab stop, arrow keys change the selection.
**Avoid:**
- A translucent `highlightClassName` such as `bg-white/60`.
- Using it for page navigation.
- Icon-only options without `aria-label`.
**Check:**
- [ ] Click and drag in light and dark: no solid black or white flash, during the drag or as it lands.
- [ ] All labels show in full at 390 px wide.
- [ ] On touch, the hit area is at least 44 px high: `size="lg"` plus the touch areas in components.md.
```tsx
<div className="bg-(--surface)">
  <GlassTabs aria-label="Range" value={range} onValueChange={setRange} options={ranges}
    highlightClassName="bg-[color-mix(in_srgb,white_62%,var(--surface))] dark:bg-[color-mix(in_srgb,white_13%,var(--surface))] shadow-[inset_0_1px_0_rgb(255_255_255/0.4)]" />
</div>
```

## Tab Bar (`GlassTabBar` from `glass-tab-bar.tsx`) **v4**
**Use it for:** the two to five main sections of an app, always in reach at the bottom.
**Not for:** a view or range inside one section (Tabs), or actions (Button Group).
**Look:** floating glass bar, icon over one short word. If the file is missing, tell Samuel and do not update the kit. Build a `<nav>` of real links with the exported `GlassLens`, as below.
**States:** current link has `aria-current="page"` and the pill. Colour the pill as in Tabs.
**Motion:** the pill slides when the path changes and can be dragged. Keep the bar mounted in the layout and use your router's link, or a page load cuts the slide. Keyboard navigation jumps.
**Keyboard and focus:** ordinary links: Tab moves through each, Enter opens. No arrow keys.
**Avoid:**
- Buttons, or `role="radio"` on the `<a>` itself. The inner hidden span carries it, only so the lens can drag.
- `GlassTabs` as page navigation.
- A bar that covers the last row of the page. Leave room to scroll.
**Check:**
- [ ] Each item is a link: open in a new tab works.
- [ ] Drag to another item: it navigates once, and one Back press returns.
- [ ] A screen reader reads each link's word and the current page.
```tsx
const pill = 'bg-[color-mix(in_srgb,white_62%,var(--surface))] dark:bg-[color-mix(in_srgb,white_13%,var(--surface))] shadow-[inset_0_1px_0_rgb(255_255_255/0.4)]'

<nav aria-label="Main" data-glass-host="" className="fixed bottom-4 left-1/2 isolate flex -translate-x-1/2 rounded-full border border-black/10 bg-black/[0.06] p-1 backdrop-blur-md dark:border-white/15 dark:bg-white/10">
  <GlassLens value={path} />
  {items.map((i) => <a key={i.href} href={i.href} aria-label={i.word} aria-current={path === i.href ? 'page' : undefined} className="flex h-12 min-w-16">
    <span role="radio" aria-hidden className="relative flex flex-1 flex-col items-center justify-center rounded-full text-xs">
      {path === i.href && <span data-glass-highlight="" className={`absolute inset-0 rounded-full ${pill}`} />}
      <span className="relative z-20">{i.icon}</span><span className="relative z-20">{i.word}</span>
    </span></a>)}
</nav>
```

## Badge (`GlassBadge` from `glass-badge.tsx`)
**Use it for:** one short word on a card or tab, such as "New" or "Live".
**Not for:** counts or status read at a glance (plain text): this text moves.
**Look:** 64 x 22 px tinted drop; widen with `w-*`. The default is the kit's blue: set `bg-*` and `text-*` to role tokens. `tint` 0.82 is how solid it is.
**States:** one state. It is not pressable and ignores the pointer.
**Motion:** the word flows round (`speed` 0.4 loops per second) and speeds up when its positioned parent is hovered. With Reduce Motion it is still and centred.
**Keyboard and focus:** never focused. Screen readers read the word once.
**Avoid:**
- More than one in a view.
- Numbers, sentences, or an element as `children`. It takes a string.
- A translucent `bg-*`. Use `tint` instead.
**Check:**
- [ ] The word is readable while it moves, in light and dark.
- [ ] The parent is `relative` and the badge is not clipped at its corner.
- [ ] With Reduce Motion the word is centred and whole.
```tsx
<div className="relative"><Card /><GlassBadge className="absolute -top-2 -right-2 bg-(--lapis) text-white">New</GlassBadge></div>
```

## Sweep (`sweepPage` from `glass-sweep.ts`)
**Use it for:** the one step per app that turns the whole page, such as sign in or pay. At most one.
**Not for:** ordinary links or tabs (just navigate), part of a page (dialog, popover), or news (Toast).
**Look:** a wave of colour crosses the screen with the new page behind it. `from` is `top` (default), `bottom`, `left`, `right` or `center`. `colors` takes four hex values; use only ones the design already gives.
**States:** `work` pending: the page leans in, at least 1500 ms. Resolved: `change` runs. Rejected: nothing turns, so show the error yourself.
**Motion:** kit motion. `sweepPage` returns `false` and does not call `change` with Reduce Motion, missing browser support, a hidden page or a sweep already running.
**Keyboard and focus:** the pressed control is inert during the turn and gets focus back if it is still there. Move focus to the new page's heading in `change`.
**Avoid:**
- Ignoring the `false` return. The page then never turns.
- A `change` that does not update the page at once (use `flushSync` for state).
- Calling it from Action Button by hand. Use its `sweep={{ change }}` prop.
**Check:**
- [ ] The app has one sweep call site.
- [ ] With Reduce Motion the step still completes.
- [ ] A failed request leaves the page usable and says what failed.

After a slide: call `pullPage(slider)` once on its `[role="slider"]` element so the page leans with the drag; it returns a stop function.
```tsx
import { sweepFrom, sweepPage } from '@/components/liquid-glass/glass-sweep'

const work = signIn()
const change = () => flushSync(() => setSignedIn(true))
if (!sweepPage({ ...sweepFrom(button), work, change })) work.then(change)
work.catch(showError)
```
