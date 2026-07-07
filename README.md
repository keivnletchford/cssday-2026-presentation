# This was CSS Day 2026 — presentation

A single-file HTML slide deck recapping the io digital article
*"This was CSS Day 2026: a dive in CSS geekism"*, aimed at a mixed audience with
a slight bias toward non-technical viewers.

The deck is built with the very CSS features it describes — OKLCH wide-gamut
colour, the View Transitions API for slide changes, `offset-path` motion,
`light-dark()`, `@layer` and more. So it's a live demo as you present.

## Run it

Just open **`index.html`** in a browser. No build step, no dependencies, works
offline (web fonts load if online, otherwise it falls back to system fonts).

For the best experience use a Chromium browser (Chrome/Edge) — it has the fullest
support for View Transitions and OKLCH. Firefox and Safari degrade gracefully
(transitions become instant, colours fall back).

## Present

| Key | Action |
| --- | --- |
| `→` `Space` `PgDn` | Next slide |
| `←` `PgUp` | Previous slide |
| `S` / `N` | Toggle speaker notes |
| `F` | Fullscreen |
| `Home` / `End` | First / last slide |
| `?` | Show/hide controls |
| `Esc` | Close notes / help |

You can also click the left/right edges of the screen, or swipe on touch devices.
Each slide deep-links via the URL hash (e.g. `index.html#slide-9`).

## Structure

26 slides. Each conference highlight is a plain-English **topic slide** followed by
one or more **code slides** showing the actual code from that talk in large,
readable type — every code snippet from the article is included, credited to its
speaker and lightly syntax-highlighted. Present the topic slide to the whole room,
then step into the code slide(s) for the developers. The non-code talks
(CSS DOOM/CPU, Ladybird) have no code slides.

**Live demos to point out while presenting**
- The *Dark mode* topic slide has a button that flips it between light and dark.
- The smooth slide transitions and the spark on the title slide are the actual
  View Transitions / `offset-path` features in action.

## Edit

Everything lives in `index.html`:
- Slides are `<section class="slide">` elements in document order; code slides add
  `class="slide slide--code"` (plus `is-dense` for long snippets, and a
  `cs-stack is-two` wrapper to place two short snippets side by side).
- Speaker notes are in each slide's `data-notes` attribute (`|`-separated points).
- Code lives in `<figure class="cs"><figcaption>…</figcaption><pre><code>…</code></pre></figure>`
  blocks (escape `<` as `&lt;`). A small built-in highlighter styles them on load.
- Colours, fonts and the type scale are CSS custom properties in the `@layer tokens` block.
