# Stroud Film Festival 2027 — starter tickets page

A single-page tickets site based on the current stroudfilmfestival.org look:
same greeny-yellow (#D7D800) on dark charcoal, Oswald-style condensed caps,
and the sponsor logo strip from the live site.

## What's in here

- `index.html` — the whole page, no build step, no dependencies
- `logos/` — the festival logo and all 11 sponsor logos, copied from the
  current site and renamed to sensible filenames

## To go live

1. In Eventive admin: Event Bucket Settings → "Open Eventive Everywhere".
   Copy the script tag and paste it just before `</body>` in `index.html`
   (spot marked with a comment).
2. Replace each `data-event="EVENT_ID_..."` with the real event ID from
   Eventive admin (it's in the URL when you open an event).
3. Replace `data-pass-bucket="PASS_BUCKET_ID"` with the real pass bucket ID.
4. Replace the sample listings with the real January programme — the film
   titles, dates and venues are placeholders guessed from the 2026 programme.
5. Upload the folder anywhere static (Squarespace code-injected page,
   Netlify, GitHub Pages, the festival's own hosting). Buttons must NOT sit
   inside an iframe — Eventive's checkout opens as a modal on top of the page.

## Design notes

- The 24-name partner list from the About page is compressed into a 4-column
  chip grid (2 columns on mobile) instead of the tall single column.
- The 36-name thanks list is one flowing paragraph instead of a vertical list.
- Sponsor strip is a 6-across logo grid on white, like the current site.
- Placeholder buttons show until Eventive's script loads with real IDs; the
  `.tickets-fallback` span inside each button can be deleted once live.
- Accessibility: semantic landmarks, alt text on every logo, visible focus
  ring, reduced-motion support, colour contrast checked against the dark bg.
- The header still uses the 2026 logo (`logos/sff-logo.png`). Swap in Joe
  McGee's 2027 logo when it lands.
