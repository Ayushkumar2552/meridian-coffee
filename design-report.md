# Design Report — Meridian Coffee Roasters Landing Page

## Note on the brief

No wireframe file came through with this task, so rather than block on it, I defined a
concrete brief myself: a landing page for a small-batch coffee roastery, chosen because
it gives a wireframe's usual anatomy (header/nav, hero, content sections, footer) real
subject matter to hang off — origins, a roasting process, a product grid, a visit/contact
section. If an actual wireframe exists, the HTML structure below maps cleanly onto it;
only the copy and visual motif would need to be swapped.

## 1. Layout analysis

I broke the page into the sections a wireframe for this kind of business typically calls
out, in reading order:

- **Header** — logo, primary nav, one CTA, collapsing to a hamburger on mobile.
- **Hero** — headline, supporting copy, two CTAs, and a supporting visual.
- **Origins** — a three-item feature grid (the farms).
- **Process** — a four-step ordered sequence (the roast stages).
- **Beans** — a three-item product grid (the current lineup).
- **Visit / contact** — address details paired with a signup form.
- **Footer** — logo, nav repeat, copyright.

Each became its own `<section>` with a shared `.wrap` max-width container, so spacing and
alignment stay consistent without repeating layout rules per section.

## 2. Design decisions

**Palette.** Espresso brown, warm cream, and a rust-orange accent, pulled from roasted
coffee itself rather than a generic brand palette — the accent is used sparingly, only for
CTAs, prices, and the roast-curve line, so it stays a signal rather than decoration.

**Type.** Fraunces (a serif with some personality) for headlines, Work Sans for body copy,
and JetBrains Mono for anything data-like — origin codes, step numbers, prices, the roast
curve's axis labels. The mono face is doing real work here: it's used everywhere the
content is a measurement or a label, not just as a stylistic flourish.

**Signature element.** The hero includes an SVG line chart styled like a roast log
(temperature over time, with "first crack" and "drop" marked). It's the one genuinely
custom visual on the page, and it's built from the subject matter rather than a stock
icon or generic gradient blob.

**Numbered steps.** The "How we roast" section uses `01–04` markers. I only used numbering
here, not elsewhere, because roasting *is* an ordered process — the numbers carry real
information about sequence, rather than being decoration applied to a non-sequential list
(which is why the Origins and Beans grids intentionally don't use numbers).

## 3. Semantic structure

- `header` / `nav` / `main` / `section` / `footer` for page landmarks.
- `<h1>` once in the hero; `<h2>` for each section heading; `<h3>` for card-level titles —
  a single unbroken heading hierarchy.
- The process steps are an `<ol>` since order is meaningful; origin and bean cards are
  `<article>` elements since each is independently meaningful content.
- The visit form uses a real `<label for>`/`<input id>` pairing and `dl`/`dt`/`dd` for the
  address block, since that's genuinely definition-style content (term → value).
- A skip-link and visible `:focus-visible` styles are included for keyboard users.

## 4. Responsiveness

Three breakpoints, mobile-first in spirit even though written desktop-down:

- **≥901px** — full grid layouts (3-column origin/bean grids, 2-column hero).
- **641–900px** — grids collapse to 2 columns, hero stacks with the visual moved above
  the copy (`order: -1`) so the page still leads with something visual on tablet.
- **≤640px** — single-column throughout, header nav replaced by a hamburger-triggered
  slide-down menu, buttons and form fields go full-width for easier tapping.

I tested the build at 1440px, 820px, and 390px widths using a headless browser and
confirmed the mobile menu opens, closes, and the hamburger animates into an ✕.

## 5. Challenges & how I resolved them

- **CSS specificity conflicts on spacing.** Early on, section padding rules
  (`.section-head`) and element-based rules were both trying to control the same
  margins, which is a known trap with mixed class/element selectors. I resolved it by
  keeping all vertical rhythm on the parent `section` (via `--space-*` custom properties)
  and never setting top/bottom margin on heading elements directly — headings only get
  `margin: 0` from the reset, and spacing is added by their containers.
- **The SVG roast-curve chart.** Building a chart that looked like real data rather than
  a decorative squiggle took a couple of passes — I ended up plotting a cubic Bézier
  through three implied phases (drying, first crack, development) rather than a smooth
  single curve, since a real roast curve has a visible inflection at first crack.
- **Mobile nav without a framework.** Since this is plain HTML/CSS/JS with no library, the
  hamburger menu is a small vanilla-JS toggle (~10 lines) rather than a CSS-only checkbox
  hack, which kept the markup cleaner and made the `aria-expanded` state easy to manage
  properly for screen readers.

## 6. Files delivered

- `index.html` — semantic page structure and content.
- `styles.css` — all styling, organized into numbered sections with design tokens at the
  top (`:root` custom properties for color, type, and spacing).
- `design-report.md` — this report.
