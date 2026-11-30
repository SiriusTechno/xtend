---
name: xTend
description: A station hall in daylight, where a business's recurring chores are departures on a split-flap board.
colors:
  signal: "#f5c400"
  signal-lift: "#ffd21a"
  signal-ink: "#1a1600"
  late: "#e2483d"
  late-soft: "#ff8a80"
  hall: "#d6d9d8"
  ink: "#18191a"
  ink-2: "#45474a"
  rule: "#adb2b1"
  board: "#151617"
  board-deep: "#0f1011"
  cell: "#26282b"
  cell-hi: "#2e3034"
  cell-edge: "#3a3d41"
  seam: "#0c0d0e"
  flap: "#f1efe9"
  flap-dim: "#a9aaa6"
typography:
  display:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(2.6rem, 6.4vw, 5.4rem)"
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(2.25rem, 5vw, 3.75rem)"
    fontWeight: 700
    lineHeight: 0.98
    letterSpacing: "-0.005em"
  title:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "1.6rem"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.01em"
  board-row:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(1.15rem, 1.9vw, 1.5rem)"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "0.02em"
  body:
    fontFamily: "Barlow, system-ui, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.6
    fontFeature: "tnum"
  lede:
    fontFamily: "Barlow, system-ui, sans-serif"
    fontSize: "1.15rem"
    fontWeight: 400
    lineHeight: 1.6
  signage:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "1rem"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.08em"
  button:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "1.15rem"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.06em"
  label:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "0.8rem"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.16em"
rounded:
  cell: "3px"
  chip: "5px"
  control: "8px"
  panel-sm: "12px"
  panel: "14px"
spacing:
  seam: "1px"
  xs: "8px"
  sm: "16px"
  md: "24px"
  lg: "28px"
  xl: "48px"
  2xl: "56px"
  container: "1240px"
components:
  button-primary:
    backgroundColor: "{colors.signal}"
    textColor: "{colors.signal-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.control}"
    padding: "0 22px"
    height: "52px"
  button-primary-hover:
    backgroundColor: "{colors.signal-lift}"
    textColor: "{colors.signal-ink}"
  button-board-dock:
    backgroundColor: "{colors.signal}"
    textColor: "{colors.signal-ink}"
    rounded: "{rounded.control}"
    padding: "0 28px"
    height: "56px"
  flap-cell:
    backgroundColor: "{colors.cell}"
    textColor: "{colors.flap}"
    rounded: "{rounded.cell}"
    width: "1em"
    height: "1.5em"
  flap-cell-late:
    backgroundColor: "{colors.cell}"
    textColor: "{colors.late}"
  flap-cell-done:
    backgroundColor: "{colors.cell}"
    textColor: "{colors.signal}"
  board-panel:
    backgroundColor: "{colors.board}"
    textColor: "{colors.flap}"
    rounded: "{rounded.panel}"
  board-footer:
    backgroundColor: "{colors.board-deep}"
    textColor: "{colors.flap-dim}"
    padding: "18px 48px"
  board-row:
    textColor: "{colors.flap}"
    typography: "{typography.board-row}"
    height: "60px"
    padding: "0 48px"
  input-field:
    backgroundColor: "{colors.cell}"
    textColor: "{colors.flap}"
    typography: "{typography.body}"
    rounded: "{rounded.control}"
    padding: "14px 16px"
  nav-link:
    textColor: "{colors.flap-dim}"
    typography: "{typography.signage}"
    padding: "8px 0"
  nav-link-hover:
    textColor: "{colors.flap}"
  group-chip:
    backgroundColor: "{colors.signal}"
    textColor: "{colors.signal-ink}"
    rounded: "{rounded.chip}"
    width: "1.7em"
    height: "1.7em"
---

# Design System: xTend

## Overview

**Creative North Star: "The Station Hall in Daylight"**

The page is a railway concourse at midday. The ground is pale, cool concrete; on it hang matte black departure boards made of charcoal flap cells, lettered in white. A business's recurring chores are the departures. They start the day flagged in red as late and flip, cell by cell, to automated in signal yellow. Everything else in the system follows from that one object: tables are boards, the method is an itinerary with stops, the FAQ is traveller information, and the contact form is the ticket counter.

The world runs in two materials, alternating like the hall and its signage: light concrete sections carry reading copy in near-black ink, and dark board panels carry the data, the status and the primary action. The density is that of a real board: tight rows, hairline seams, uppercase condensed lettering. The light sections around the boards get generous air. The world deliberately refuses the AI-agency default of a dark gradient, a glowing network illustration and three feature cards. There is no glow and no gradient anywhere, and no raster imagery: the board itself is the illustration.

**Key Characteristics:**
- Two materials only: concrete hall (light) and board panel (dark), never a third surface family.
- Signal yellow is the single accent: status "done", the time column, the primary action, focus.
- Red exists only as the "EN RETARD" status and form errors, never as decoration.
- Display type is uppercase Barlow Condensed 700; reading copy is Barlow 400 in sentence case.
- Split-flap cells are the signature device, animated with a short mechanical fall, and fully static under reduced motion.
- No images, no glow, no gradients: depth comes from panel shadow and dark-on-light contrast.

## Colors

A cool, near-neutral grey world with one yellow signal and one red alarm, taken from European station signage.

### Primary
- **Signal Yellow** (`signal`): the only accent. Marks the time column on the board, the "AUTOMATISÉ" status, the primary "Réserver un appel" button, the itinerary progress line, the group chips, the wordmark's "T", text selection and every focus ring. It always means "on time / go".
- **Signal Lift** (`signal-lift`): the hover state of the yellow button only.
- **Signal Ink** (`signal-ink`): the near-black, faintly olive text set on yellow (11:1 contrast). Never pure black.

### Secondary
- **Retard Red** (`late`): the "EN RETARD" flap status and the invalid-field border. Only ever appears on the board at board-row size or larger, where its 3.7:1 contrast on the cell passes as large bold text.
- **Soft Retard** (`late-soft`): error message text on dark panels, where the full red would be too dim to read at body size.

### Neutral
- **Daylight Concrete** (`hall`): the page ground. A cool grey, deliberately not cream; it was cooled from a warmer `#dedcd6` during the build so the hall reads as concrete, not paper.
- **Hall Ink** (`ink`): headings and body copy on concrete; also the itinerary track.
- **Hall Ink Soft** (`ink-2`): ledes, paragraph copy and FAQ answers on concrete (6.6:1 on the ground).
- **Hall Rule** (`rule`): hairline dividers between FAQ items and contact details on concrete.
- **Board Black** (`board`): every board panel, the header and footer signage bars, the dark section band and the counter form.
- **Board Deep** (`board-deep`): the board's footer strip and the column-header row of the second board; one step darker than the panel.
- **Flap Charcoal** (`cell`): split-flap cell faces and input fields.
- **Flap Charcoal Lit** (`cell-hi`): the falling upper leaf during a flip.
- **Cell Edge** (`cell-edge`): input borders and the dashed outline of placeholder slots on dark.
- **Seam** (`seam`): the hairline between flap halves, rows and board sections.
- **Flap White** (`flap`): characters on flaps and primary text on board panels. Warm-white, never pure white.
- **Flap White Dim** (`flap-dim`): secondary text on boards: column headers, service column, nav links, notes (7.8:1 on the panel).

### Named Rules
**The One Signal Rule.** Yellow is the only accent and it always means "on time, go, or here". It is never used as a background for a section, a card or a decorative shape.

**The Red Means Late Rule.** Red marks lateness and errors. Nothing else on the page is red.

**The Concrete, Not Cream Rule.** The ground stays a cool grey. A warm or paper-toned ground turns the hall into a stationery shop.

## Typography

**Display Font:** Barlow Condensed 700 (with Arial Narrow, sans-serif)
**Body Font:** Barlow 400 (with system-ui, sans-serif)
**Flap Font:** Barlow Condensed 700, set one character per fixed-width cell

**Character:** A condensed grotesque for everything the hall announces (signage, board rows, headlines, buttons), always uppercase; its plain wide sibling for everything a visitor reads at length, always sentence case. Both are self-hosted (`assets/fonts/`, latin and latin-ext subsets, `font-display: swap`); the condensed 700 latin file is preloaded.

### Hierarchy
- **Display** (700, clamp 2.6rem to 5.4rem, 0.95): the board's title row in the hero only. Uppercase, balanced wrap, the key phrase picked out in signal yellow.
- **Headline** (700, clamp 2.25rem to 3.75rem, 0.98): section headings, uppercase, capped at 18ch.
- **Title** (700, 1.6rem, 1): itinerary stop names and the counter heading (1.75rem there).
- **Board Row** (700, clamp 1.15rem to 1.5rem, 1.15, +0.02em): departure rows and flap characters, uppercase.
- **Body** (400, 1.0625rem, 1.6): reading copy, with tabular figures on by default. FAQ answers cap at 68ch, ledes at 60ch.
- **Lede** (400, 1.15rem, 1.6): the paragraph under a section headline, in `ink-2` on concrete or `flap-dim` on board.
- **Signage** (700, 1rem, +0.08em, uppercase): header navigation and other hall signs.
- **Button** (700, 1.15rem, +0.06em, uppercase): button labels; the board-docked and counter buttons step up to 1.25 and 1.3rem.
- **Label** (700, 0.8rem, +0.16em, uppercase): board column headers ("HEURE / TÂCHE / SERVICE / ÉTAT"), form labels (0.9rem, +0.12em) and the disclosure line that marks demonstration rows as examples.

### Named Rules
**The Lettered Flap Rule.** Flap characters are Barlow Condensed 700 inside fixed-pitch cells, not a monospace face. Real Solari flaps are lettered in a condensed grotesque, and the cell, not the font, fixes the pitch. Do not swap in a monospace font to get alignment.

**The Two Voices Rule.** Uppercase condensed announces; sentence-case Barlow explains. Never set a paragraph in the condensed face, and never set a heading in the body face.

## Layout

A single centred column with a 1240px container and a fluid side gutter of `clamp(16px, 4vw, 56px)`. Light sections breathe with `clamp(64px, 9vw, 128px)` vertical padding; boards are dense inside, with row padding of `clamp(20px, 4vw, 48px)` and a 60px minimum row height.

The hero board fills the first viewport: signage bar (64px), title row, the five departure rows, and a footer strip that docks the primary button so it sits above the fold. Board rows use a four-column grid (time 6.5ch, task flexible, service 11ch, status auto). The itinerary is a four-stop horizontal line that becomes a vertical line on narrow screens. The contact block splits 5:7 between the explanation and the counter form.

Responsive steps:
- **At 900px and below:** header nav hides and the clock moves right; the board drops its service column and date meta; the itinerary turns vertical; the contact block stacks.
- **At 560px and below:** each departure becomes a stacked three-line row (time, task, status) and only the first three rows show; the docked button goes full width and its note hides; form field pairs stack.

## Elevation & Depth

Depth is physical, not atmospheric. The page is flat concrete; the only lifted objects are the boards that hang on it, carried by one long, soft drop shadow so they read as heavy panels mounted in a hall. Inside a board, depth is tonal: the panel, a darker footer strip, charcoal cells, and black seams. There is no glow, no blur halo and no gradient fill anywhere.

### Shadow Vocabulary
- **Hanging board** (`box-shadow: 0 30px 60px -30px rgba(20,20,18,.55), 0 2px 6px rgba(20,20,18,.25)`): the hero board. The counter form uses the same long shadow without the contact term.
- **Flap underside** (`box-shadow: inset 0 -1px 0 rgba(0,0,0,.35)`): the bottom lip of each flap cell.
- **Button press-up** (`box-shadow: 0 8px 18px -8px rgba(0,0,0,.6)`): the yellow button on hover only.

### Named Rules
**The Hung Panel Rule.** Only board panels on the concrete ground cast shadows. Nothing inside a board, and nothing in a light section, is lifted.

## Shapes

Industrial and softly radiused. Panels have 14px corners (12px for nested boards and slots), controls 8px, group chips 5px, flap cells 3px. Structure is drawn with seams: 1px black hairlines between flap halves and rows, 2px between board sections. Placeholder content that does not exist yet (testimonials) is drawn as a 2px dashed outline on the board, so an empty slot reads as empty, not as filled. Itinerary stops are 28px rings on a 6px track; the last stop is a rounded square, a terminus.

## Components

### Split-flap cell (signature)
The device the whole world is built around.
- **Shape:** one character per cell, 1em by 1.5em, 3px corners, 1px gap between cells, a black seam across the middle.
- **Colors:** charcoal face, flap-white character; status cells switch the character to red ("EN RETARD") or yellow ("AUTOMATISÉ", "OUVERT", "REÇU").
- **Motion:** each character cycles through random glyphs before landing (about 55ms per step, cells staggered 25ms) while an upper leaf falls away in 100ms. Under reduced motion the final text is set directly, with no cycling.
- **Accessibility:** the cells are `aria-hidden`; the status's final value is carried by an `aria-label` on its container.

### Departure board
- **Panel:** board black, 14px corners, hanging shadow, clips its contents.
- **Title row:** display type, uppercase, with a dim sentence-case sub-line and the date as signage.
- **Rows:** board-row type, 60px minimum height, a seam below each, a faint lightening on even rows; time column in yellow, service column dim.
- **Footer strip:** board-deep background, 2px top seam, a dim note on the left and the docked yellow button on the right.
- **Disclosure:** demonstration rows are introduced by a label line stating they are examples.

### Buttons
- **Shape:** gently radiused (8px), 52px tall, 22px side padding; board-docked variant 56px tall with 28px padding; counter variant full width at 58px.
- **Primary:** signal yellow with signal ink, uppercase condensed label, trailing arrow.
- **Hover / Focus:** background lifts to Signal Lift, a short drop shadow appears and the arrow nudges 3px right (250ms, expo-out). Press moves the button down 1px. Focus is the global 3px yellow ring offset 3px.
- **Disabled:** 55% opacity, not-allowed cursor.
- There is one button style. No secondary or ghost button exists.

### Inputs / Fields
- **Style:** charcoal fill, flap-white text, 1px cell-edge border, 8px corners, 14px by 16px padding, yellow caret. Labels sit above in uppercase condensed label type.
- **Hover:** the border lightens a step.
- **Focus:** 2px yellow outline offset 1px, with a yellow border.
- **Error:** red border; the message below in Soft Retard, written as guidance ("Cet email semble incomplet…"), shown on blur and on submit.

### Navigation
- **Style:** a board-black signage bar holding the wordmark (yellow square mark, "x**T**end" with a yellow T), nav links in dim uppercase signage type, and a live clock (Paris time) in yellow.
- **Hover:** link brightens to flap white with a 2px yellow underline.
- **Mobile:** links hide below 900px; wordmark and clock remain.

### Itinerary line
A horizontal track with four stops. On scroll into view, a yellow fill runs along the black track over 1.6s; stop names in title type, descriptions in body copy capped at 30ch. It turns vertical below 900px.

### Group chip
A 1.7em yellow square with 5px corners holding a group letter (A, B, C, D), used as the row-group marker in the second board.

### Traveller information (FAQ)
Native disclosure rows under a 2px ink top rule, hairline rules between items, uppercase condensed questions, a plus icon that rotates 45 degrees when open, answers in body copy capped at 68ch.

## Do's and Don'ts

### Do:
- **Do** put data, status and the primary action on a board panel, and reading copy on concrete.
- **Do** keep Signal Yellow as the single accent, on status "done", time, the primary action and focus.
- **Do** set flap characters in Barlow Condensed 700 inside fixed-pitch cells.
- **Do** keep reading copy in Barlow 400 sentence case at 1.6 line height, capped between 60 and 68ch.
- **Do** draw structure with seams (1px between rows, 2px between board sections) rather than with boxes and cards.
- **Do** label demonstration content as examples, and show missing proof as a dashed empty slot.
- **Do** make every flip and fill fall back to its final state under reduced motion.

### Don't:
- **Don't** use a gradient, a glow, a blurred halo or a network illustration.
- **Don't** use red for anything except lateness and errors.
- **Don't** warm the ground toward cream or paper; the hall is cool concrete.
- **Don't** substitute a monospace face for the flap lettering.
- **Don't** add a secondary or ghost button style; there is one yellow button.
- **Don't** add raster imagery; the board is the illustration.
- **Don't** put small uppercase labels above section headlines.
