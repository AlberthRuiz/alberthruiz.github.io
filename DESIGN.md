# Design: Christiam Mendoza · Portfolio

North star: **quiet, exact, alive.** A minimal professional portfolio in the spirit of Emil Kowalski's design engineering: grayscale hierarchy, one column of reading, and motion that responds rather than decorates.

## Colors

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | #fafafa | #0b0b0c | Page ground |
| `--surface` | #ffffff | #131315 | Cards, popover, chips |
| `--hover` | #f1f1f2 | #1b1b1e | Hover fills, tags |
| `--ink` | #111113 | #ededef | Headings, primary text |
| `--ink-2` | #5d5f66 | #a0a1a8 | Secondary text (≥4.5:1) |
| `--line` / `--line-2` | #e7e7ea / #d4d4d8 | #232327 / #34343a | Hairlines, borders |
| `--pass` | #11804a | #4ade80 | Passed states and availability only |
| `--term` | #0d0d0f | #111113 | Terminal and contact card |

Primary buttons are ink on ground (black in light, near-white in dark). Green means "passed" and nothing else.

## Typography

- Geist (400/500) for all text; Geist Mono for code, repo names, tags and figures (tabular numbers).
- H1 clamp(2.6rem, 5.6vw, 4rem), weight 500, tracking -0.04em. H2 24px, weight 500, tracking -0.025em.
- Body 16px/1.6; lead 17px; about copy 19px. No eyebrows, no uppercase labels.

## Layout

- Max width 1080px. Hero: two columns (intro + terminal). Sections: 260px sticky heading column + content column; single column under 960px.
- Radius: 8px controls, 10px buttons, 12px small panels, 16px cards, 20px contact card.
- Elevation is declared once: cards use a 1px border; the terminal and popover use a soft offset shadow.

## Motion (Emil Kowalski rules)

- Easing: `--ease-out` cubic-bezier(0.23, 1, 0.32, 1) for enter/exit and presses; `--ease-out-expo` for page entrance and scroll reveals; `--ease-in-out` for things that move on screen (nav hover pill); `ease` for color/hover; `linear` only for the stack marquee and spinners.
- Durations: presses 150–160ms, hovers 150–200ms, popover 200ms in / 150ms out, reveals 700–800ms (marketing surface).
- Only transform, opacity and small blur (≤6px) are animated. Buttons scale to 0.97 on `:active`. Popover scales from 0.96 with its transform-origin at the button that opened it.
- Signature moment: the hero terminal types `./mvnw clean verify` and resolves each Serenity scenario from spinner to drawn check; replayable.
- Hover effects only under `(hover: hover) and (pointer: fine)`. Everything is disabled under `prefers-reduced-motion`.

## Content rules

- Every claim is verifiable: figures from PRODUCT.md, repositories on github.com/AlberthRuiz, live Serenity report.
- English and Spanish are complete and switch together with `lang`, title and share tags (View Transition crossfade).
- Contact never depends on a mail client: the popover offers copy-to-clipboard, Gmail web compose, mail app and LinkedIn.
