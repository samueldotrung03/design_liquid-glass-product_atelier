# Atelier review

Check the applicable rules at each milestone. Record the screen, issue, fix and any untested states. Before declaring each meaningful design pass done, use the Visual acceptance gate in the `design-liquid-glass-atelier` skill when available; the checks below still apply when this template is copied into a project. Inspect affected rendered states and their geometry; document width or console silence alone cannot pass layout.

1. **(blocking)** The main action works with keyboard and pointer. Focus stays visible and returns to a meaningful place.
2. **(blocking)** At 320 CSS px web reflow and desktop width, plus a separate 200% text-size check, primary controls and content stay reachable. Check child bounds and clipping, not just document scroll width.
3. **(blocking)** Required text/control states meet applicable contrast across actual backgrounds and with glass unavailable. Reduced motion/effects preserve the same outcomes and never leave content hidden. Record states measured and any limitations.
4. **(blocking)** Product routes preserve task state across navigation and provide error recovery. Landing routes show authentic evidence and lead to the promised destination.
5. Keep reading areas calm. Use one dominant action, selective glass and a stable layout while media loads.
6. Check interrupted transitions, Back and direct entry. A decorative copy cannot receive focus or clicks.

7. For Samuel’s new UI titles, omit a trailing full stop while preserving exact supplied names/wording. Show one useful focal interaction; remove boilerplate section subtitles, fake progress and decorative controls while retaining functional labels and necessary help.
8. **(blocking)** Unrelated boxes must not collide or occlude content/focus. Inspect screenshots and sibling/container bounds at 320/390/1440 CSS px and actual enlarged text, including changed states. Judge intentional layered backgrounds separately; repair and rerun rather than hiding overflow.
