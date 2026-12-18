# LTSDM Filmmaker

Make a custom film disc for a Little Tikes Story Dream Machine cartridge
from your own photos.

**Use it:** https://mtkimmins.github.io/LTSDM_filmmaker/

## How it works

1. Upload one or many photos. Everything is processed locally in your
   browser — photos are never uploaded anywhere.
2. Frame each photo in the fixed 6:5 crop window (the film frame's exact
   aspect ratio). The parts that will be cut off are shaded dark. Drag the
   photo, zoom, or resize the crop window to get exactly the framing you
   want.
3. Add it to the film disc. Repeat for all 12 frames.
4. Download the print sheet (5 discs on US Letter) or a single-disc SVG,
   print it at 100% / Actual size on transparency film, and cut out a disc
   (Ø38.0 mm, Ø9.5 mm centre hole).

## Film geometry

From measurements of an official cartridge
([LTSDM_hack](https://github.com/mtkimmins/LTSDM_hack)): disc Ø38.0 mm,
12 frames at 30° apart, each frame 4.2 mm radial × 3.5 mm tangential,
frame centre radius 15.0 mm, outer edge 1.9 mm from the disc edge.

Each photo is placed into its frame as an SVG `<image>` with 0.3 mm bleed
on every side, rotated into its slot, and masked by the black disc drawn
over the top with the frame holes knocked out.

## Notes

- Frame 1 is marked with a white triangle; align it opposite the
  carousel's black marker.
- Nub punch guides A–E are printed on each disc: photo-estimated
  2026-12-15 from LTSDM_hack photos, phase confirmed (frame 1 is the
  window 30° counterclockwise from small nub A). All at r = 8.7 mm,
  angles clockwise from frame 1, printed side: A small +30°, B small
  −20°, C small +105°, D big −95°, E big +165°. Guides are
  (small Ø2.1, big Ø2.4 = measured nub + 0.2 mm) with centre dots;
  not yet fit-tested.
- Mounting toggle (hybrid, 2026-12-17): "Official carousel (A–E)" as
  above, or "Easy-mount (P1–P3)" for the printed easy-mount carousel —
  three Ø6.35 mm guides at r = 8.7 mm, +45°/+135°/+255° clockwise from
  frame 1 (spacings 90/120/150, seats one way only), punchable with a
  standard hole punch. Preview and both exports follow the toggle.
- Printed-side toggle (2026-12-17, mirrored is the default):
  "Toward carousel (mirrored)"
  prints the whole disc horizontally flipped — frames, guides and
  photos mirror together — so the disc seats printed-side-down
  against the carousel with the blank side exposed, protecting the
  ink from scratches. Seating and projection are unchanged; disc
  text reads correctly through the film.
- Export formats (2026-12-18): PDF primary (exact Letter size,
  300 dpi sheet inside, opens/prints everywhere incl. Drive/iOS),
  PNG secondary (lossless), SVG demoted to desktop/vector apps —
  Drive/iOS refuse photo-embedded SVG even when valid and small.
- Export fix (2026-12-17): photos embed once in <defs> and discs
  <use> them (previously embedded per disc: 10-25 MB sheet,
  unopenable in Drive/iOS). Thumbs 480x410. Added 300 dpi PNG sheet
  export as the primary download.
- Image orientation on the disc assumes the projector lens inverts the
  image back upright. If a test disc projects upside-down, use the
  orientation flip toggle in the app.

## Development

The whole app is a single self-contained `index.html` (no build step).
Pushes to `main` deploy to GitHub Pages via
`.github/workflows/pages.yml`.

Part of the LTSDM custom cartridge project:
[LTSDM_hack](https://github.com/mtkimmins/LTSDM_hack) ·
[LTSDM-modder](https://github.com/mtkimmins/LTSDM-modder)

## Links
- Repo: https://github.com/mtkimmins/LTSDM_filmmaker
- Report a bug: https://docs.google.com/forms/d/e/1FAIpQLScvv94ex5xm6zr_Z8tzJDoyYgvCsrB4t4Sn9iDDUEu9pznHWQ/viewform
  (Google Form "LTSDM Filmmaker — Bug report", anyone with the link,
  no email collection; answers recorded in the form responses.
  Edit: https://docs.google.com/forms/d/1mpIcAJpVoz2RtZex_QzkAHeniE2l0k7bR6XvTgVwqOs/edit)
- Drag thumbnails in the frame strip to rearrange the sequence
  (added 2026-12-18); framing travels with each photo.
