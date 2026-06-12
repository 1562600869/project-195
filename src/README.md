# Navbar with Search Box — CSS Usage Guide

A lightweight, dependency-free navigation bar built entirely with **Flexbox**.
It contains three regions — a logo, a set of navigation links, and a search
box — and collapses into a stacked, hamburger-driven layout at a single
breakpoint.

| File | Purpose |
| ---- | ------- |
| `navbar.css` | All styles (layout, theming, responsive collapse). |
| `index.html` | A runnable demo wiring the markup to `navbar.css`. |
| `README.md` | This document. |

---

## Quick start

No build step, bundler, or dependencies are required. Open the demo directly:

```bash
# from this folder
open index.html        # macOS
# or just double-click index.html in a file browser
```

To use the navbar in your own page, link the stylesheet and copy the markup:

```html
<link rel="stylesheet" href="navbar.css">
```

---

## Markup structure

```html
<header class="navbar">
  <a class="logo" href="#">◆ Acme</a>

  <!-- Pure-CSS toggle: the checkbox MUST precede .nav-links -->
  <input type="checkbox" id="nav-toggle" class="nav-toggle" hidden>
  <label class="nav-toggle-label" for="nav-toggle"><span></span>…</label>

  <ul class="nav-links">
    <li><a href="#">Home</a></li>
    …
  </ul>

  <form class="search-box" role="search">
    <input type="search" placeholder="Search…">
    <button type="submit">Search</button>
  </form>
</header>
```

> The `#nav-toggle` checkbox must appear **before** `.nav-links` in the DOM so
> the sibling selector `.nav-toggle:checked ~ .nav-links` can expand the menu
> on small screens. The collapse therefore works without any JavaScript.

---

## The flex container — `.navbar`

```css
.navbar {
  display: flex;
  align-items: center;   /* vertically centre every child   */
  gap: 1.5rem;           /* uniform spacing, no child margins */
}
```

`display: flex` lays the three regions out in a single horizontal row.
`align-items: center` keeps the logo, links, and search field on the same
baseline regardless of their individual heights, and `gap` spaces them
consistently without relying on per-child margins.

---

## `.logo`

```css
.logo {
  flex: 0 0 auto;   /* grow:0  shrink:0  basis:auto */
}
```

The shorthand `flex: 0 0 auto` means **do not grow, do not shrink, size to
content**. The logo therefore always keeps its natural width while the other
regions flex around it — it is the fixed anchor of the bar.

---

## `.nav-links`

```css
.nav-links {
  display: flex;        /* nested flex row for the <li> items */
  align-items: center;
  gap: 1rem;
  list-style: none;
  margin: 0;
  padding: 0;
}
```

`.nav-links` is itself a flex container so its list items line up in a row.
As a flex *item* of `.navbar` it uses the initial `flex: 0 1 auto`, so it
occupies only the width its links need and yields remaining space to the
search box.

---

## `.search-box`

```css
.search-box {
  display: flex;
  flex: 1 1 auto;        /* grow:1  shrink:1  basis:auto */
  max-width: 360px;
  margin-left: auto;     /* push to the far right         */
}

.search-box input {
  flex: 1 1 auto;
  min-width: 0;          /* allow the field to shrink properly */
}

.search-box button {
  flex: 0 0 auto;        /* button stays its natural size      */
}
```

`flex: 1 1 auto` lets the search box **grow to absorb leftover space**, capped
by `max-width: 360px` so it never becomes unwieldy on very wide screens.
`margin-left: auto` pushes it to the right edge whenever the links don't
already fill the row.

Inside the box, the `<input>` grows (`flex: 1 1 auto`) while the `<button>`
holds its size (`flex: 0 0 auto`). The `min-width: 0` on the input is the
standard fix that allows a flex item to shrink below its intrinsic content
width — without it the field would refuse to get narrower.

---

## Responsive collapse — breakpoint `768px`

A single media query at **`max-width: 768px`** restructures the bar for narrow
viewports:

```css
@media (max-width: 768px) {
  .navbar      { flex-wrap: wrap; height: auto; }
  .nav-toggle-label { display: flex; }          /* reveal hamburger      */
  .nav-links   { flex-direction: column;        /* stack the links       */
                 flex-basis: 100%;
                 max-height: 0; overflow: hidden;
                 transition: max-height 0.2s ease; }
  .nav-toggle:checked ~ .nav-links { max-height: 320px; }  /* expand */
  .search-box  { flex-basis: 100%; max-width: none; margin-left: 0; }
}
```

What changes at and below 768px:

| Region | Desktop (> 768px) | Collapsed (≤ 768px) |
| ------ | ----------------- | ------------------- |
| `.navbar` | single non-wrapping row | `flex-wrap: wrap`, height grows to fit |
| `.nav-toggle-label` | hidden | shown — the hamburger control |
| `.nav-links` | horizontal row, always visible | vertical stack, hidden until toggled (`max-height` animates open) |
| `.search-box` | right-aligned, max 360px | full-width row of its own |

Because the container is allowed to wrap, each region that sets
`flex-basis: 100%` claims its own line, producing the familiar stacked mobile
layout. Toggling the hamburger checks the hidden checkbox, which animates
`.nav-links` open via the `max-height` transition.

---

## Customization

The look is driven by CSS custom properties on `:root`, so you can re-theme
without touching the rules:

```css
:root {
  --navbar-height: 64px;
  --navbar-bg: #1f2933;
  --navbar-fg: #f5f7fa;
  --navbar-accent: #3b82f6;
  --navbar-gap: 1.5rem;
  --navbar-breakpoint: 768px;
}
```

Override any of these (for example in a later stylesheet or inline on the
`<html>` element) to adjust colours, spacing, or the bar height.
