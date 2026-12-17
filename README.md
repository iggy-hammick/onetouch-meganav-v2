# OneTouch meganav prototype: version 2

Version 2, for changes from client feedback. Started 14 December 2026 as an exact copy of version 1, which is kept unchanged in `../onetouch-meganav`.

A prototype of the OneTouch website's main navigation and footer only (no page content). The footer is static HTML in `index.html` (Company, Legal, Trust columns, plus a bottom bar). Plain HTML/CSS with a small script. Open `index.html` in a browser; no build step.

## Files

- `index.html`: header markup (logo, menu, country selector, CTAs, mobile menu)
- `styles.css`: all styling
- `script.js`: menu content and behaviour
- `sitemap.html`: static sitemap with a UK / Ireland / Australia toggle (UK filled in; others to come). Linked from the footer; it mirrors the menus, so update it when the nav changes.
- `logo.svg`: OneTouch logo, used by the sitemap

## Where the content lives (`script.js`)

- **`C`**: country-specific items for UK, Ireland and Australia (name, flag, adults/children sectors, inspection wording).
- **`M`**: the dropdowns. UK: Adult care, Children’s care, Who we are, Resources. Ireland: Home care; Australia: Aged care & disability (one dropdown, same layout as UK Adult care; label from `platformLabel` in `C`), Who we are, Resources. Who we help is kept in the code but hidden everywhere (an entry's `show(c)` decides which countries get it). Columns are built with `col(heading, items)`; product lists with `plist(heading, items)`.

**Top bar** (a thin strip above the main bar, right-aligned): "Already a OneTouch customer? **Sign in**", **Support** (links to the Support center), then the country selector last. Support and Sign in are underlined. Below 420px the "Already a OneTouch customer?" prompt is hidden. It stays at every screen size. Right of the main bar: **Talk to us** (primary CTA) and, below 1240px, the burger. The menu is centred on the page when there is room.

**Layout grid:** 12 columns, 20px gutters, 40px margins (`--edge`, `--gut` in styles.css). Press **G** to show or hide it. Dropdown and footer columns sit on it.

## Design rules

- Inter throughout
- Straight edges, no rounded corners
- Clean and pared back
- OneTouch purple `#5a3fe0`

Labels follow the "OneTouch nav terminology keyword evidence" sheet (Dec 2026).
