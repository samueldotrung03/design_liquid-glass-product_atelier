# Samuel's own components

These are not in the kit. Build them with plain HTML and the tokens, on frosted or plain surfaces, never on kit glass. Shared rules are in [components.md](components.md).

## Chart (bars)
**Use it for:** comparing amounts over days, weeks or projects. **Not for:** one number (Stat Card).
**Look:** each bar is ink, solid at the bottom and fading to almost clear at the top. It has a fine lit top edge and a thin outline, so a tall bar still ends clearly. Top corners 8 px, bottom 3 px; 4 px and 2 px when there are many bars. Bars are at most 36 px wide, 8 px apart, 2 px when dense. The value sits above the bar, the day below, both 13 px. A goal is a dashed line.
**States:** the current period starts at full ink and has a semibold label; the others start a little lighter, so it stands out. A value of zero shows "0" and no bar. No data at all uses the Empty State. In dark, the same recipe uses the light ink.
**Motion:** bars rise from the bottom once, in 360 ms. Changing a filter moves each bar from its old height to its new one.
**Keyboard and focus:** each bar can be focused and read as "Tuesday, 2 h 15 min". The same data is available as a table or list.
**Avoid:**
- The fade the wrong way round. The solid end is always at the bottom.
- Lapis, rainbow or solid flat bars.
- Letting the fade hide the height. The outline or the value must show where the bar ends.
- Seconds in durations.

**Check:**
- [ ] The bottom of a bar is darker than its top, in light and in dark (dark mode: brighter at the bottom).
- [ ] The top edge of the tallest and the shortest bar can be seen at arm's length.
- [ ] Work out one bar by hand and compare it with the label.
- [ ] Switch the filter there and back; the values return.

```css
.bar { border-radius: 8px 8px 3px 3px;
  background: linear-gradient(to top, color-mix(in srgb, var(--ink) 84%, transparent), color-mix(in srgb, var(--ink) 6%, transparent));
  box-shadow: inset 0 1px 0 rgb(255 255 255 / .5), inset 0 0 0 1px color-mix(in srgb, var(--ink) 12%, transparent); }
.bar[data-current] { background: linear-gradient(to top, var(--ink), color-mix(in srgb, var(--ink) 20%, transparent)); }
```

## Stat Card
**Use it for:** one main number and what it means. **Not for:** a paragraph, or several unrelated numbers.
**Look:** frosted panel, 16 px corners. The number is the largest thing, the label is small. One number that matters ("64% left"), not both halves.
**States:** loading keeps the card's size. No data says "No data recorded". A missing value is never shown as 0.
**Motion:** a number may count up once when it first appears. It never replays on return.
**Keyboard and focus:** not focusable unless it opens something. If it does, the whole card is one link or button.
**Avoid:**
- A subtitle that explains the label again.
- History or details on the card. They open on click.

**Check:**
- [ ] Say in one sentence what the number counts and for which dates, then compare with the data.
- [ ] Cards in one row share top, bottom and gap.

## List Row
**Use it for:** one item in a list: a task, file, message or person. **Not for:** a card with many facts.
**Look:** name first at 16 px, one quiet line of details at 13 px at most, actions at the right end. Rows sit on a plain or frosted surface with fine ink dividers. The action shown on hover is also there on keyboard focus, and always visible on touch.
**States:** done is a checked box and grey struck-through text. Overdue or left over from earlier stays visible and highlighted with a word, not colour alone. Saving disables only this row.
**Motion:** a finished row fades and the others close the gap in about 200 ms. Undo brings it back to the same place.
**Keyboard and focus:** Tab reaches the box, the title, then the menu. After a row leaves, focus goes to the next row, or to the list heading.
**Avoid:**
- Checking the item when its title is clicked. Only the box checks it; the title underlines on hover and opens it.
- Rows that look alike but do different things.
- One kit glass button per row in long lists. Use a plain "…" button that opens the menu.

**Check:**
- [ ] Click the box, the title, the empty area and the menu; each does its own thing.
- [ ] Do the same on every other list with the same kind of row.
- [ ] Undo restores everything the action changed.

## Live Bar
**Use it for:** something still running while the person moves around: a timer, a recording, an upload. **Not for:** news (Toast).
**Look:** a slim glass pill under the header: a small dot, the state in a word, the name, the running number, one pause control and one way back. The number has fixed-width digits so the bar does not shake.
**States:** running, paused (the dot stands still and the word says "Paused"), needs attention, finishing. It stays on every page until the session ends, except the page that shows the full session.
**Motion:** starting makes the item fly up into the bar in about 950 ms. Leaving the full view turns the big clock into the bar in the same time. Ending closes the bar from both sides to its centre in about 1160 ms; a small celebration pops only when the work was really completed. Animate the clip, not the scale, so the text stays sharp. Wait until the screen draws smoothly before starting.
**Keyboard and focus:** the flying copy cannot be focused or clicked. When the bar closes with focus inside, focus moves to a place that stays.
**Avoid:**
- Two clocks. The bar and the full view read the same session.
- Celebrating a cancel or a pause.
- Restarting the time when the page changes.

**Check:**
- [ ] Start, change page during the flight, pause, return, finish, then Undo. One correct clock throughout.
- [ ] Watch it at full speed the first time and again.
- [ ] With Reduce Motion the bar appears and leaves at once.

## Day Tile and Week
**Use it for:** choosing a day, or showing a whole week. **Not for:** a far-away date (Plain Field) or a near time (Date Reel).
**Look:** the weekday is small, the date is large, then the month and a count. Today has a mark of its own that differs from selected. The selected day is the see-through pill.
**States:** today, selected, past, no items, full. Unfinished items from earlier days still show.
**Motion:** the pill slides to the chosen day and can be dragged across days.
**Keyboard and focus:** arrow keys move between days, Home and End go to the ends of the week.
**Avoid:**
- One day at a time in a wide window. Show 7, 5, 3 or 1 days, as many as the content area holds.
- Deciding by window width alone.

**Check:**
- [ ] At 390, 640, 830, 1024 and 1280 px and full screen: no empty sides, no cut text, no sideways scrolling.
- [ ] Today and selected can be told apart in light, dark and greyscale.

## Page Header
**Use it for:** naming the page and holding its main action. **Not for:** a slogan.
**Look:** the page name is the largest text, 40 px, or 30 px under 640 px. The date, project or item sits below it, smaller. Switches and actions share one line and one height.
**States:** long names wrap; the actions keep their place.
**Motion:** none of its own. A shared switch stays in exactly the same place when the view changes.
**Keyboard and focus:** after moving to a new page, focus goes to the heading without scrolling.
**Avoid:**
- A subtitle that nobody asked for.
- An item name larger than the page name.

**Check:**
- [ ] The largest text on the screen is the page name or the main number.
- [ ] Switch views and measure the shared controls: they do not move.

## Empty State
**Use it for:** a list, chart or page with nothing to show. **Not for:** loading or errors; those have their own words.
**Look:** "No data recorded" (or "No results") and, if something can be done, one short line or one quiet button. No large picture.
**States:** first use, nothing in this filter, and nothing found are three different messages.
**Motion:** none.
**Keyboard and focus:** a result count that changes is announced to screen readers.
**Avoid:**
- An empty box with no words.
- Showing the empty state while data is still loading.

**Check:**
- [ ] Force empty, loading, failed and offline; each says what is happening.
- [ ] Search for something that does not exist: it says "No results", and clearing the search brings the list back.

## Plain Field
**Use it for:** a far-away date, a number, long text, or a choice the kit's Select cannot hold. **Not for:** a short choice list beside glass controls (Select).
**Look:** a frosted pill in the row's height with a visible edge (3:1 against its background). Long text uses 16 px corners instead of a pill.
**States:** wrong values say what is wrong and how to fix it, next to the field. New due dates cannot be in the past.
**Motion:** colour and shadow only.
**Keyboard and focus:** the focus ring follows the full outer shape of the field, not the inner typing area. It always has a real label.
**Avoid:**
- An unstyled browser dropdown next to glass controls.
- Page-wide `input` or `button` styles that also change the kit. Limit them with `:not([data-slot])`.

**Check:**
- [ ] Tab to it and look at the ring: it follows the outer edge and is not cut off.
- [ ] It lines up with the glass controls in the same row.
