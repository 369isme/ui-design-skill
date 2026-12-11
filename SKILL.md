---
name: ui-design-skill
description: 'Distinctive, production-grade frontend design with strong typography, layout, color, and motion choices'
---

# Interface Design with Intent: Polished, Lightweight, Honest

Design screens that look chosen, not templated: one clear visual direction
serving the product, a tight type and spacing system, every interactive
state drawn, and proof from rendered screenshots at real sizes before
anything is called finished. Beauty that makes the app heavy loses;
lightness wins ties.

Written fresh for Muse work in original wording. The source that inspired
it is credited in `CREDITS.md`; no source text is reproduced here.

## Screens this skill should touch

- A landing page, dashboard, or app screen is being built from scratch.
- An existing interface reads as plain, cluttered, or inconsistent.
- A brand needs a visual direction before components multiply.
- Dense, account-heavy layouts must stay readable in dark and light themes.
- Mobile and desktop both matter and neither may be an afterthought.

It does not replace product decisions: if the screen's job is unclear, fix
that sentence first, then design.

## Pick a direction before pixels

Name the direction in a few words tied to the product: editorial and calm,
technical and dense, playful and bold. Every later choice, font pairing,
corner radius, accent use, motion speed, either serves that direction or
gets cut. The default purple-blue gradient over generic cards is what
happens when nobody picked; it is banned as a starting point, however
pretty the first screenshot looks.

Reference images from the user are law for content: everything in the
photo must survive into the build. Developing beyond it is welcome;
quietly dropping elements from it is not.

## Systems: type, space, colour, motion

- Type scale: a small set of sizes with clear jobs. Headline, label, and
  body must be distinguishable at a glance, and account or card names must
  never truncate just because the list grew.
- Spacing: consistent steps, generous where the eye rests, tight where
  data is dense. Random gaps are what make a screen feel homemade.
- Colour: a defined palette for chrome (background, sidebar, cards,
  borders, text, muted text) plus one accent family. Brand and service
  logo colours are never recoloured to match the theme.
- Logos: the true original mark for the exact product, sharp at tile
  size, on a clean tile that works in both themes. A blurry or wrong-
  product logo fails review even if the layout around it is perfect.
- Motion: cheap CSS transitions for hover, collapse, and tab changes.
  Heavy JavaScript animation that costs frame rate or battery is refused.

## States most templates forget

Draw and build empty, loading, error, hover, focus, active, and disabled
states alongside the happy path. Status language stays honest: an account
that has not really logged in reads as not logged in, a proxy that was
only format-checked reads as unverified, and no decorative button may
pretend to do work it does not do. Fake statistics are a design defect,
not a placeholder.

## Worked example: provider cards that stay readable

AkunHub's Providers screen is the proving ground: dozens of AI providers
grouped into collapsible sections (OAuth, free, API key, compatible),
four cards across, each card carrying the provider's original logo on a
white tile, its name in full, and an honest status line. The design pass
that made it work: dark chrome with vivid but disciplined accents, logo
tiles kept white in both themes so brand marks stay true, section headers
that collapse without reflowing the whole grid, and text sizes checked at
the real window width so names survive at 70 percent zoom as well as at
full size. Screenshots at several widths caught the half-screen zoom
failure that element checks had missed, which is why rendered proof, not
DOM presence, is the gate. The UI text itself stays in Bahasa Indonesia;
only the GitHub documentation describing it is English.

## Design traps in dense dashboards

- Gradient-and-glass everywhere: impressive once, unreadable at forty
  cards, and slow on modest hardware.
- Tiny muted text on low-contrast panels, especially status lines users
  actually need to read.
- Desktop-only thinking: sidebars and grids that collapse into overlap
  or horizontal scrolling on a narrow window.
- Animation that hides content, delays clicks, or keeps background tabs
  burning CPU; sleeping tabs and throttling are design features.
- Truncated names and ellipsised labels wherever lists can grow.
- One theme polished, the other an inverted afterthought with broken
  borders and invisible focus rings.

## Colour and theme discipline in practice

Define chrome tokens once and reuse them everywhere: main background,
sidebar, card surface, border, primary text, muted text, one accent
family, and semantic success, warning, and danger colours. Dark theme is
the default for dense account tools; light theme is a full second design,
not an inversion, with its own border and muted-text values checked for
contrast. Toggle and status colours must mean the same thing on every
screen, so a teal switch or a green status dot never changes meaning
between menus. Logo tiles stay white in both themes so original brand
marks remain true, and accent gradients are reserved for small highlights
rather than large surfaces that fight with card content.

## Rendered-proof gate before delivery

- [ ] One direction, consistently applied across every screen touched
- [ ] Hierarchy readable without reading every word
- [ ] Empty, loading, error, hover, focus, and disabled states present
- [ ] Contrast passes for body and status text in both themes
- [ ] Touch and click targets comfortable; keyboard focus visible
- [ ] Narrow and wide layouts screenshotted, no overlap or sideways scroll
- [ ] Logos original, correct per product, and sharp at actual tile size
- [ ] No fake status, statistics, or decorative controls shipped
- [ ] App still feels light: transitions smooth, background work asleep

Deliver with the screenshots and a short note on what changed and what
was verified at which sizes. If a size or theme was not checked, say so
instead of implying full coverage.
