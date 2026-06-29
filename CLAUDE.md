# CLAUDE.md — Tico Brothers Website Workspace

This file is the router. Read it first, then read the files in `content/` before
building or editing anything.

## What this project is

A static marketing website for Tico Brothers, a sport fishing, surf, and water-tour
operator in Santa Teresa / Malpaís, Costa Rica. It replaces an old WordPress +
Elementor site. Hosted on GitHub Pages.

Single job of the site: get a visitor ready to book a tour to the booking step
quickly, on any device, day or night. The old site lost late-night, ready-to-book
visitors because it was slow WordPress with a manual booking flow. This rebuild
fixes speed and the path to booking.

## Build intent: PATH A — FAITHFUL REBUILD

Reproduce the existing site's design closely, on clean static code. Same layout,
same section order, same brand identity. This is NOT a redesign. The look was
approved by the client; the problem was the WordPress engine and the manual
booking, not the visual design. Keep what works, swap the engine.

## Hard constraints — do not violate

- **Static only.** Plain HTML and CSS. No WordPress, no database, no server code.
  No React or build framework unless explicitly asked.
- **Deployment target is GitHub Pages.** Build with that in mind from the start.
  Do not over-engineer hosting or deployment.
- **The site never handles money.** Booking and payment are a SEPARATE system
  (Tilopay + Make, Phase 4). "Book Now" buttons are placeholders that will later
  link out to the booking flow. Never build payment logic into this site.
- **Swen must be able to edit this by talking to Claude.** Keep structure simple
  and legible so a non-coder, directing Claude, can change a photo or price
  without touching layout.

## Folder map

- `CLAUDE.md` (this file) — the router. Start here.
- `content/`
  - `brand.md` — voice, real palette, typography, visual direction. Read before
    any design work.
  - `tours.md` — every tour: name, description, status, price, image filenames.
    Read before building tour content. PRICES ARE UNCONFIRMED (TBC).
  - `site-structure.md` — the real homepage section order and page list.
- `assets/` — REAL imagery, already populated (167 files, all genuine Tico
  Brothers material, no thumbnails, no stock noise):
  - `logos/` (5) — black logo, web logo, website logo (white brush-script),
    favicon, marlin icon.
  - `backgrounds/` (8) — hero/section backgrounds, page headers, photo-frame,
    palm decorations.
  - `tours/` (58) — tour section imagery, multiple options per tour.
  - `gallery/` (22) — gallery photos.
  - `team/` (2) — Captain Swen, Captain Mikey.
  - `fishing/` (32) — catch photos.
  - `instagram/` (40) — fish-holding shots for the Instagram strip.

## Build order

1. Read `content/brand.md`, `content/tours.md`, `content/site-structure.md`.
2. Use the real assets in `assets/`. Pick the best image where multiples exist.
3. Build the home page first, full section order per `site-structure.md`, to a
   high finish.
4. Build the inner pages / tour content.
5. Deploy to GitHub Pages, return the preview URL.

## Status

- [x] Diego's assets received, sorted, placed in `assets/` (167 real files)
- [x] Real brand palette and logo confirmed
- [x] Build intent set: Path A faithful rebuild
- [ ] Hero VIDEO file still missing (only poster frame present) — see brand.md
- [ ] Tour prices confirmed with Swen
- [ ] First build complete
- [ ] Deployed to preview URL
- [ ] Domain pointed (only after Swen approves)

## Booking system decision (locked)

Platform: Rezgo
Hosting: GitHub Pages (static site, free)
Payment: Powertranz → BAC Credomatic (Swen applies for Powertranz account)
Booking fee: 4% per web booking, 0.9% POS/walk-in, no monthly fee
Book Now buttons: placeholder `#book` until Rezgo URL is confirmed
Google Calendar sync: deferred, not required for launch
TiloPay: not used (incompatible with Rezgo/Junglebee)
