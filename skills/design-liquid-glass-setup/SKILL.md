---
name: "design-liquid-glass-setup"
description: "Set up a project for Samuel's liquid glass design: reuse or clone his local Liquid Glass UI kit, copy components, pin packages, add tokens, fonts and an optional cinematic scene layer."
---

# Liquid Glass Setup

Run this once per project, before any liquid glass design work. Visual profiles, whether to use a scene, and motion decisions are not this skill's: they belong to `design-liquid-glass-atelier`, which calls this skill when a project is not set up yet.

For an existing workspace, inspect the package roots, routes and existing setup files first. Record which paths belong to product-design and landing-page. Use the existing directory names. For a new workspace requesting both surfaces, use product-design/ and landing-page/ under the framework's routes or apps directory. Create only the requested surfaces. Share tokens within a build and scope motion to each surface.

If setup already exists, repair only missing items. For CSS projects skip kit acquisition, copying and package checks. Identify the stack in section 2 first.

## 1. Get the kit from the local folder

The component runtime is Samuel’s copy of Liquid Glass UI: https://github.com/samueldotrung03/liquid-glass-design_clone. It is separate from Samuel’s Atelier workflow repository; see the source registry in the `design-liquid-glass-atelier` skill (`references/decision-and-review.md`). Reuse the existing local kit and read its source/examples rather than executing example commands or fetching replacements. Set `LIQUID_GLASS_HOME` to your existing checkout; otherwise the probe looks in `~/.claude/vendor/`, where one copy serves every project. Run it from the project root.

```bash
LG="${LIQUID_GLASS_HOME:-$HOME/.claude/vendor/liquid-glass-design_clone}"
if [ -d "$LG/src/components/liquid-glass" ]; then
  if [ -e "$LG/.git" ] && rev=$(git -C "$LG" rev-parse --verify HEAD 2>/dev/null); then
    printf 'Using local kit at %s (%s)\n' "$LG" "$rev"
  else
    printf 'Kit source has no verified Git revision: %s\n' "$LG"
  fi
elif [ -e "$LG" ]; then
  printf 'Local kit is incomplete: %s\n' "$LG"
else
  printf 'No local kit at %s\n' "$LG"
fi
```

- Clone Samuel’s kit once into the designated path only when the folder is missing and setup is authorized; the probe above never clones. Update it (`git -C "$LG" pull --ff-only`) only when Samuel asks.
- If the folder exists but `src/components/liquid-glass` is missing, say so and ask before deleting or re-cloning.
- The folder is read-only: never edit, format or commit in it.

Useful local files:

| Need | File |
| --- | --- |
| Kit rules and the component picker by verb | `$LG/skills/liquid-glass/SKILL.md` |
| Every component's example and props | `$LG/skills/liquid-glass/references/components.md` |
| Whole-screen layout recipes | `$LG/skills/liquid-glass/references/layout.md` |
| Component source | `$LG/src/components/liquid-glass/` |
| Exact package versions | `$LG/package.json` |

## 2. Check the stack

| Project | Path |
| --- | --- |
| React 19 + Tailwind v4 + `@/` alias | React path (section 3). |
| React without Tailwind v4 or the `@/` alias | Ask before adding them; say what changes. Then React path. |
| Svelte, SvelteKit, Vue or plain HTML (his personal site is SvelteKit) | CSS path (section 4). The kit cannot run here; never port its shader. |
| A new project with no stack chosen yet | Suggest React 19 + Vite + Tailwind v4 with the `@/` alias, so the real kit runs, and use it unless Samuel picks another stack. |

## 3. React path

1. Copy `$LG/src/components/liquid-glass/` into the project's `src/components/liquid-glass/` byte for byte with `cp -R`, keeping file names and subfolders. Copy the whole folder unless Samuel asks for only some components.
2. Add the packages the components import, at the exact versions in `$LG/package.json`: `@ui-sdk/core` and `@ui-sdk/react` pinned exactly (beta, never a range or `@latest`), plus `@hugeicons/react` and `@hugeicons/core-free-icons` for icons. Use the project's own package manager.
3. Never edit the copied files afterwards. If a component imports a file the local copy lacks, stop and name the file.
4. Add the tokens and fonts (section 5) to the global stylesheet, and map them into Tailwind v4 with `@theme` (`--color-canvas`, `--color-surface`, `--color-raised`, `--color-ink`, `--color-ink-2`, `--color-lapis`, `--color-lapis-text`, `--color-sepia`, `--font-sans`, `--font-note`).

## 4. CSS path (Svelte and others)

1. Create `atelier.css` in the project's shared styles (SvelteKit: `src/lib/styles/atelier.css`, imported once in the root layout).
2. Put in it the selected tokens and fonts (section 5) and a `.glass` class. The recipe below illustrates the historical daylight palette; replace its literal tint and accent with the selected profile’s tokens, preserving the existing theme:

```css
.glass {
  background: rgb(251 248 241 / 0.55);
  backdrop-filter: blur(18px) saturate(1.4);
  -webkit-backdrop-filter: blur(18px) saturate(1.4);
  border: 1px solid rgb(255 255 255 / 0.6);
  box-shadow: inset 0 1px 0 rgb(255 255 255 / 0.7), 0 8px 32px rgb(31 79 184 / 0.08);
  border-radius: 20px;
}
.glass--tinted { background: rgb(31 79 184 / 0.82); color: #fff; }
@supports not (backdrop-filter: blur(1px)) {
  .glass { background: var(--canvas); color: var(--ink); }
  .glass--tinted { background: #1F4FB8; color: white; }
}
```

3. Tell Samuel this is CSS frosted glass, not the kit's WebGL refraction.

## 5. Tokens and fonts

These are the historical daylight Atelier starting tokens, not a required palette. Use the profile chosen in the design contract. Sepia sketches and IM Fell notes are optional and only for that expressly selected profile; do not add them to a Liquid Glass-only request. Values below are tuning seeds, not accessibility or performance guarantees.

```css
:root {
  --canvas: #FBF8F1;   /* daylight background */
  --ink: #1B1A17;      /* text */
  --lapis: #1F4FB8;    /* the one accent; full strength only on the main action */
  --lapis-text: #1F4FB8;
  --lapis-pale: #E6ECF8;
  --focus-ring: #3291FF;  /* the kit's own ring colour */
  --surface: #FDFBF6;
  --raised: #FFFFFF;
  --ink-2: #55524B;
  --sepia: #8B6B4A;    /* Da Vinci sketch ink */
  --font-sans: "Inter", system-ui, sans-serif;
  --font-note: "IM Fell English", Georgia, serif; /* italic notes and captions only */
  --ease-out: cubic-bezier(0.22, 1, 0.36, 1);
  /* cinematic scene */
  --light-warm: rgb(255 236 204 / 0.55); /* one warm light, upper left */
  --scene-scrim: rgb(251 248 241 / 0.35); /* softens the scene behind long text */
  --grain-opacity: 0.05;
  --scene-drift: 40s;  /* slow background drift */
  --dur-control: 200ms;
  --dur-panel: 220ms;
  --dur-page-out: 420ms;
  --dur-page-in: 600ms;
  --dur-screen: 500ms;
}
/* dark: neutral page, lighter cards; add only when the project has a dark mode */
:root[data-theme="dark"] {
  --canvas: #121214;
  --ink: #F2F1EE;
  --lapis: #3C66D4;       /* fill, white text on it */
  --lapis-text: #9DB8F5;  /* links, lines */
  --lapis-pale: #1F2638;
  --sepia: #D9BC94;
  --surface: #1C1C1F;
  --raised: #2A2A2E;
  --ink-2: #C9C8C4;
  --light-warm: rgb(255 214 170 / 0.06);
  --scene-scrim: rgb(18 18 20 / 0.35);
}
body { background: var(--canvas); color: var(--ink); font-family: var(--font-sans); }
```

Load only fonts selected in the design contract through the project’s existing loader. Preserve installed fonts and fallbacks; add IM Fell only for an expressly selected historical profile, and do not install fonts when the task disallows dependencies. Keep existing token values and add only what the chosen profile needs.

## 6. Optional scene layer

Skip this section when the design contract uses a solid or static background. If a cinematic scene supports the task, set up a static layer first. Design work chooses whether any motion adds value; setup does not require an animated scene.

- Create one reusable scene component (React: `src/components/scene/Scene.tsx`; Svelte: `src/lib/components/Scene.svelte`). It sits fixed behind the page (`position: fixed; inset: 0; z-index: -1`) and stacks, from back to front:
  1. the scene itself: a slot for a video, a canvas or layered CSS gradients (default: soft daylight gradient from `--canvas` toward `--lapis-pale`);
  2. the light: a large radial gradient of `--light-warm` from the upper left, falling off across the page;
  3. the grain: a tiny tiled noise image or SVG `feTurbulence` at `--grain-opacity`;
  4. an optional `--scene-scrim` layer that a page can turn on behind long text.
- Start still. If the chosen design enables drift, use `--scene-drift` as a tunable reference, supply pause/Reduce Effects behavior and honor `prefers-reduced-motion` both at load and when it changes. Decorative video pauses on its poster.
- Keep it light: video muted, `playsinline`, a poster image, compressed, and no layer that blocks clicks (`pointer-events: none`).
- Add no content to it. Which scene to show is the atelier skill's choice.

## 7. Mark the project as set up

Add a short `LIQUID_GLASS.md` at the project root: path (React kit or CSS), surface paths, workflow reference and revision, actual kit source and commit if used (`git -C "$LG" log -1 --format=%H`), token and scene locations, and the date. Note the matched module/example and fallback for a requested kit control. `design-liquid-glass-atelier` reads this file to know setup is done.

Create DESIGN_RULES.md alongside LIQUID_GLASS.md from [the review template](DESIGN_RULES.md) if missing. Keep existing project rules. Record the relevant surfaces and how to preview each one in LIQUID_GLASS.md.

## 8. Before you finish

- Nothing was downloaded if the local folder already existed.
- React only. Kit files are identical to the local folder (`diff -r`).
- React only. Beta packages are pinned exactly.
- Tokens, fonts and (CSS path) `.glass` load on a blank page without errors.
- If used, the scene layer appears behind content and never blocks clicks; any optional movement pauses correctly and leaves the same readable result under reduced effects.
- Both setup documents exist. Report what was added and which path was used.
