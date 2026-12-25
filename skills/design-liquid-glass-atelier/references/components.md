# Component guide

Samuel's choices for every component, for any project. Where he has not named an exact number, the number is taken from a design he approved; change it when he says so. The kit's own `references/components.md` holds the props and examples; this guide says when to use a component and how it looks, moves and behaves in his style. If a project's `DESIGN_RULES.md` or Samuel's latest message says otherwise, that wins.

Read the shared rules below, then open only the file that holds the component you are building or changing.

| File | Components |
| --- | --- |
| [components-press.md](components-press.md) | Button, Action Button, Button Group, Slide to Confirm, Tabs, Tab Bar, Badge, Sweep |
| [components-choose.md](components-choose.md) | Select, Dropdown Menu, Menu, Popover, Slider, Switch, Checkbox, Date Reel |
| [components-content.md](components-content.md) | Card, Input, Search, Dialog, Accordion, Toast |
| [components-own.md](components-own.md) | Chart, Stat Card, List Row, Live Bar, Day Tile and Week, Page Header, Empty State, Plain Field |

## Shared rules

**Colour roles.** Light first, then dark. Each value is a token, never typed into a component.

| Role | Light | Dark | Use |
| --- | --- | --- | --- |
| Canvas | `#FBF8F1` | `#121214` | Page |
| Surface | `#FDFBF6` | `#1C1C1F` | Panels |
| Raised | `#FFFFFF` | `#2A2A2E` | Cards, tint of quiet buttons |
| Ink | `#1B1A17` | `#F2F1EE` | Text, chart bars |
| Second ink | `#55524B` | `#C9C8C4` | Secondary text |
| Lapis fill | `#1F4FB8` | `#3C66D4` | The one main action, white text on it |
| Lapis text | `#1F4FB8` | `#9DB8F5` | Links, lines |
| Sepia | `#8B6B4A` | `#D9BC94` | Sketch and notes; for small text use `#6F5237` in light |

**Button roles.** Every button on a screen has one of three roles.

| Role | Look | How many |
| --- | --- | --- |
| Main | Tinted glass, lapis fill, white text | One per screen or dialog |
| Strong | Tinted glass, ink fill, canvas-coloured text | Only when a second action is nearly as important |
| Quiet | Tinted glass on the raised surface, ink text | Everything else |

**Selected means see-through.** A selected pill (tabs, navigation, day) is glass: white at about 62% in light, white at about 13% in dark, with a bright top edge. Never flat white and never black, at rest or while dragged. The kit's moving lens copies the pill's colour but drops its transparency, so for kit tabs mix an opaque colour that looks the same (the Tabs card has it). A pill you draw yourself can be truly see-through.

**Size and space.** One row has one height: 40 px, or 48 px when it holds a Select, Search, Input, Menu or Popover button; then every control in that row uses `lg` (a Dropdown Menu button has no `size`: give it `h-12`). 32 px only for small controls inside a row or card. On touch screens every control answers to at least 44 x 44 px. Separate glass buttons sit 8 px apart. Spacing steps: 4, 8, 12, 16, 24, 32, 48. Corners: full pill for controls, 16 px for panels, 8 px for rows and small cards.

**Motion.** Leave the kit's own motion alone. For custom parts:

| What moves | Time |
| --- | --- |
| Press | 80–120 ms |
| Release, hover | 160–220 ms |
| Selection sliding to a new option | 180–220 ms |
| Panel or tab content | 160–240 ms |
| New screen | 500 ms, rising 6 px |
| A session flying to the live bar | about 950 ms |
| The live bar closing | about 1160 ms |

Ease with `cubic-bezier(0.22, 1, 0.36, 1)`. The selected box always slides, never jumps. Controls of the same kind move the same way: if one can be dragged, so can the others. With Reduce Motion the final state shows at once.

**Words.** Verbs on buttons. No helper line that repeats what the screen shows, no line announcing what the person just did. Shortcuts are listed in Settings only.

**Every component is checked** at rest, hovered, pressed, focused, selected, dragged, disabled and loading where those states exist, in light and dark, and with the label shown in full in each state.

**Kit files stay unchanged.** Adjust a component with its props, its `className`, or the app's own CSS aimed at its `data-slot` or `role`, or at your own wrapper around it. If none of these is enough, tell Samuel instead of editing the copy.

**What the kit decides.** Its default colours (white groups, blue fills) are not Samuel's: always pass the role's `bg-*` and `text-*`. Its focus ring is its own blue; leave it. Input and Search draw no ring, so add one (their cards show how) in the same blue, from the token `--focus-ring`, so that every ring on a page matches.

**Touch areas.** Several kit controls are smaller than 44 px. Use `size="lg"` on touch screens and add this once to the app's CSS. It enlarges what the finger can hit, not what is drawn.

```css
@media (pointer: coarse) {
  [data-slot="select-item"] { min-height: 44px; }
  [data-slot="toolbar-button"] { position: relative; }
  :is([data-slot="segmented-control-item"], [data-slot="toolbar-button"],
      [data-slot="switch"], [data-slot="checkbox"])::after { content: ""; position: absolute; inset: -4px 0; }
  [data-slot="checkbox"]::after { inset: -8px; }
}
```

## Kit version

Check before using a component: `ls src/components/liquid-glass`. The site is at version 4 and Samuel's local kit may be older. If a component's file is missing, use the fallback its card names and tell Samuel; update the kit only when he asks. Card details marked **v4** do not exist in older kits.
