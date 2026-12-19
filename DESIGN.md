---
name: Christiam Mendoza · QA automation and RPA bots
description: A bilingual one-page portfolio for a QA automation and RPA engineer, set as a test runner's console with one pale-lime signal.
colors:
  console-black: "#0f0f0f"
  runner-grey: "#1a1a1a"
  window-black: "#141414"
  mock-graphite: "#202020"
  signal-white: "#ffffff"
  log-grey: "#8f8f8f"
  pass-lime: "#dafa9c"
  sheet-white: "#ffffff"
  sheet-grey: "#ececec"
  sheet-ink: "#0f0f0f"
  sheet-muted: "#5f5f5f"
  fail-coral: "#ff8f80"
typography:
  display:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "clamp(38px, 3.24vw + 25.4px, 72px)"
    fontWeight: 400
    lineHeight: 1.02
    letterSpacing: "-0.042em"
  headline:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "clamp(30px, 1.72vw + 23.3px, 48px)"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: "-0.035em"
  title:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "18px"
    fontWeight: 500
    lineHeight: 1.45
    letterSpacing: "-0.012em"
  body:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  lead:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 500
    lineHeight: 1.4
  code:
    fontFamily: "JetBrains Mono, ui-monospace, Consolas, monospace"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.5
    fontFeature: "tnum"
rounded:
  sm: "4px"
  md: "6px"
  lg: "8px"
  btn: "4px"
  pill: "999px"
spacing:
  s-1: "4px"
  s-2: "8px"
  s-3: "12px"
  s-4: "16px"
  s-5: "24px"
  s-6: "32px"
  s-7: "48px"
  s-8: "64px"
  s-9: "96px"
components:
  button-primary:
    backgroundColor: "{colors.pass-lime}"
    textColor: "{colors.console-black}"
    rounded: "{rounded.btn}"
    padding: "0 24px"
    height: "44px"
  button-secondary:
    backgroundColor: "{colors.console-black}"
    textColor: "{colors.signal-white}"
    rounded: "{rounded.btn}"
    padding: "0 24px"
    height: "44px"
  card:
    backgroundColor: "{colors.runner-grey}"
    textColor: "{colors.signal-white}"
    rounded: "{rounded.lg}"
    padding: "32px"
  app-window:
    backgroundColor: "{colors.window-black}"
    textColor: "{colors.signal-white}"
    rounded: "{rounded.lg}"
  chip-pass:
    textColor: "{colors.pass-lime}"
    rounded: "{rounded.sm}"
    padding: "0 10px"
    height: "26px"
  chip-fail:
    textColor: "{colors.fail-coral}"
    rounded: "{rounded.sm}"
    padding: "0 10px"
    height: "26px"
  tag-step:
    textColor: "{colors.sheet-ink}"
    rounded: "{rounded.pill}"
    size: "28px"
---

# Design System: Christiam Mendoza · QA automation and RPA bots

## Overview

**Creative North Star: "The Test Runner's Console"**

The page reads like the screen an automation engineer watches all day: a near-black console, white output, grey log lines, and one pale-lime signal that means *passed*. Everything that proves the work is drawn as product UI, never as decoration. The hero shows a runner window, the workflows section shows a CI workspace with tabs, the projects show what each repository does, and the services end in a pipeline diagram. The words stay short and concrete because the windows carry the detail.

Density is calm and even: one section per screen at 1440x900, wide air between sections, and tight, ruled detail inside the windows. One white sheet (the technology and process section) breaks the dark run once, carried in by a single lime line as the page scrolls. There is no gradient haze, no glow, no pulsing status dot and no violet anywhere outside real brand marks.

**Key Characteristics:**
- Near-black console ground with one pale-lime action and pass signal.
- Product UI as the picture: runner window, CI workspace, repository windows, pipeline diagram.
- Flat surfaces with hairline borders; depth comes from tone steps, not shadows.
- Sharp, small radii (4 to 8px) on everything but the step numbers and the small "Roll" pill.
- Bilingual by design: every string, label and diagram node has an English and a Spanish form.

## Colors

A monochrome console with a single lime signal and a coral failure state, plus one white sheet.

### Primary
- **Pass Lime** (pass-lime): the one action colour (every primary button, the nav's current-section line, focus rings, text selection) and the *passed* state inside the drawn windows (ticks, "Passed" chips, "Matching window closed").

### Neutral
- **Console Black** (console-black): the page ground, the footer, the text on lime buttons.
- **Runner Grey** (runner-grey): cards and the one raised surface step.
- **Window Black** (window-black): the ground of drawn app windows and the diagram frame; a half-step below the cards so a window reads as a screen, not a panel.
- **Mock Graphite** (mock-graphite): the small repository windows inside the project cards.
- **Signal White** (signal-white): headings, body ink and code on dark.
- **Log Grey** (log-grey): captions, labels and secondary lines only (5.9:1 on console black). Inside the small windows it lifts to #a6a6a6 to keep 4.5:1 on their graphite rows.
- **Sheet White / Sheet Grey / Sheet Ink / Sheet Muted** (sheet-white, sheet-grey, sheet-ink, sheet-muted): the inverse set for the white technology sheet. Sheet Grey also lights the panels behind the project windows.

### Tertiary
- **Fail Coral** (fail-coral): failure only: "Received HTTP 500", "Failed" chips, "CI check failed". Never decorative.

### Named Rules
**The One Signal Rule.** Lime means "act" or "passed". It never fills a section, a card or a band; it appears as buttons, ticks, chips and one 2px line.

**The No Violet Rule.** No hue in the 270–330° range in the page's own colours. Real brand marks (C#, .NET, Kotlin, k6, Appium, CSS, TeamCity) keep their own colours.

**The Three Grounds Rule.** Full-width grounds are console black, runner grey (on cards only) and the white sheet. The footer sits on console black, not a darker step.

## Typography

**Display Font:** Schibsted Grotesk (with system-ui)
**Body Font:** Schibsted Grotesk (with system-ui)
**Label/Mono Font:** JetBrains Mono (with ui-monospace, Consolas) for code, endpoints, file names and numbers in the windows.

**Character:** A sturdy, newsroom grotesk set light and tight for headings, paired with a plain monospace that marks anything a machine would print.

### Hierarchy
- **Display** (400, clamp 38–72px, 1.02): the hero h1 only, centred, two lines at most.
- **Headline** (400, clamp 30–48px, 1.1): one h2 per section, left on the grid; it names the section ("GitHub projects", "QA and RPA services").
- **Title** (500, 18px): card and project names, step names.
- **Lead** (400, 20px at 1440): the one line under each h2 and the hero line, in the ink at 84% so it stays above 7:1.
- **Body** (400, 16px, 1.5): card text and list items, 52–65ch.
- **Label** (500, 13px): window labels, chips, tags, the close's location line. Nothing on the page is set under 13px.
- **Code** (400, 13px mono, tabular figures): `POST /api/orders`, `config.xml`, `WindowKiller.exe`, amounts.

### Named Rules
**The No Eyebrow Rule.** No kicker, pill or label above an h1 or h2. The heading comes first.

**The Machine Voice Rule.** Anything the software would print (an endpoint, a file, a status code, an amount) is set in JetBrains Mono with tabular figures; people's words stay in Schibsted.

## Layout

A 12-column grid in a 1280px container with 80px gutters at the page edge (48px on tablets, 24px on phones). Each section is one screen tall at 1440x900, its h2 first. From 640 to 1279px a section may grow but never past two screens: #projects is set to two screens at 1024–1279, where its cards stack their pictures over their words. On a phone, #services, #projects and #stack are exactly two screens; #services is two groups (heading and pipeline, then the cards).

Splits share one line: the workflows heading takes 5 columns and its line starts at column 7. Card rows sit on the container's edges: three `span-4` service cards, four `span-6` project cards (two by two). Spacing steps by 4px (4, 8, 12, 16, 24, 32, 48, 64, 96).

## Elevation & Depth

Flat. Depth is tonal: console black ground, runner grey cards, window black screens, graphite windows, each with a 1px hairline (ink at 11–26%). The only shadow is the hero runner window's soft drop (0 24px 48px -24px at 70% black), which lifts the one product shot off its frame. Cards never lift on hover.

### Named Rules
**The Hairline Rule.** A surface is told apart by a one-step tone change and a 1px line, never by a glow, a halo or a gradient haze.

## Shapes

Sharp and small: 4px on buttons, chips and tags, 6px on rows and inner boxes, 8px on cards, windows and frames. Circles appear only for the step numbers (28px) and the window-dot trio in the browser mock. The project panels are inset 8px inside their card, with the card's radius less that inset.

## Components

### Buttons
- **Shape:** sharp corners (4px), 44px tall.
- **Primary:** Pass Lime ground, Console Black label, 24px side padding; "Send project brief" everywhere, with a small arrow that moves on hover in the hero and the close.
- **Hover / Focus:** the lime mixes 14% toward the ink on hover; a 2px lime focus ring 2px out; a 1px press on active.
- **Secondary:** Console Black ground, Signal White label, a 26% hairline; used once ("View GitHub").

### Chips
- **Style:** tinted, never filled: Pass Lime text on 12% lime, Fail Coral text on 14% coral, 26px tall, 13px label.
- **State:** a chip shows a test or process state; it is never a filter or a button.

### Cards / Containers
- **Corner Style:** 8px.
- **Background:** Runner Grey on the console ground.
- **Shadow Strategy:** none (see Elevation & Depth).
- **Border:** the kit's hairline.
- **Internal Padding:** 32px on desktop, 20px on phones.

### Navigation
- **Style:** a centred bar: the arc mark and name on the left, four section words in the middle, the language link and the primary button on the right. 15px, 500 weight, white.
- **States:** a 2px line draws under a word on hover; the word for the section on screen keeps a still lime line (aria-current="location").
- **Mobile:** under 1024px the words go to a full-screen sheet; on a phone the bar keeps the mark, the primary button and the menu button.

### App Window (signature)
The CI workspace in #inspection: a Window Black frame with a tab bar (two real ARIA tabs with the kit's sliding ink pill), a header with the run's name, a two-pane body (the test list with status chips, and the open result as ruled key/value rows), and a results footer separated by one hairline. It is a drawn mock (`data-ui`), labelled for screen readers through its tabs and panels.

### Repository Windows (signature)
Each project card pairs its words with a small graphite window on a lit Sheet Grey panel, placed four ways: a test run anchored top-left, a legacy app with its closed dialog top-right, a browser rising from the foot, a phone with two dice rising in the middle. Each window shows what the code does; none is a screenshot.

### Pipeline Diagram
The services pipeline (Scheduled run → Test suite and RPA bot → CI validation → Execution report) is drawn by the kit's diagram engine on a flat Window Black frame, with elbow edges and real tool icons; its labels switch with the language.

## Do's and Don'ts

### Do:
- **Do** keep Pass Lime for actions and *passed* states only.
- **Do** show proof as drawn product UI (runner, workspace, repository windows, pipeline) with real tool marks from the icon set.
- **Do** give every visible string, aria-label and diagram label a Spanish form and flip them together with the html lang, title and share tags.
- **Do** keep text at 13px or more, body text at 7:1, and captions at 4.5:1 or more.
- **Do** keep bordered rows at 12px or more of vertical padding.

### Don't:
- **Don't** add eyebrows, pulsing status dots, radial halos, cream or beige grounds, or violet hues.
- **Don't** number cards that have no order (01 / 02 / 03); only the four project steps are numbered.
- **Don't** add a second action label: "Send project brief" / "Enviar brief del proyecto" is the one primary action.
- **Don't** draw look-alike logos for tools the icon set lacks (Power Automate, Blue Prism, Automation Anywhere, Zephyr, Serenity BDD, SQL Server): name them in text.
