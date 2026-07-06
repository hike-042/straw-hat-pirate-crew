# Straw Hat Pirate Crew — Timeskip Reveal

An interactive scrolling page where moving your cursor over each Straw Hat carves a glowing comet trail that reveals their **post-timeskip** form underneath their **pre-timeskip** self. Ten full-screen sections — one per crew member — stacked with CSS scroll-snap. Built with a single HTML5 `<canvas>` per section, no frameworks, no build step.

The effect uses a smoothed (lerped) cursor that trails a fading line of circles. Those circles act as a mask: the post-timeskip image is composited *into* the trail shape with `source-in`, so it appears in a tapering comet that streaks behind the pointer — finished with a soft glow on the cursor head.

---

## Demo

Because the page loads images from the `images/` folder (not embedded base64), it needs to be served over `http://`, not opened directly as a `file://` path (some browsers block local image fetches from `file://` pages). From this folder, run any static server, for example:

```bash
npx http-server -p 8080
```

Then open **http://localhost:8080/Straw%20Hat%20Pirate%20Crew.html** and scroll. Move your mouse across any section to reveal that character's post-timeskip form. On touch devices, drag a finger instead.

---

## The crew

| # | Character | Pre-timeskip | Post-timeskip epithet |
|---|-----------|--------------|------------------------|
| 1 | Monkey D. Luffy | Straw Hat | Gear Five |
| 2 | Roronoa Zoro | Pirate Hunter | Asura |
| 3 | Nami | Cat Burglar | Zeus |
| 4 | Usopp | Sniper | Pop Green |
| 5 | Vinsmoke Sanji | Black Leg | Raid Suit |
| 6 | Tony Tony Chopper | Cotton Candy Lover | Monster Point |
| 7 | Nico Robin | Devil Child | Gigantesco Mano |
| 8 | Franky | Cyborg | Franky Shogun |
| 9 | Brook | Humming Swordsman | Soul Solid |
| 10 | Jinbe | Knight of the Sea | Fish-Man Karate |

Luffy's artwork is embedded as base64 JPEGs directly in the script (the original single-character version of this page). Every other crew member loads two external files from `images/`: `<name>-pre.jpg` and `<name>-post.jpg`.

---

## Features

- **Comet-trail reveal per section** — each of the 10 hero sections has its own independent canvas, mouse trail, and reveal state.
- **Scroll-snap stacking** — `scroll-snap-type: y mandatory` snaps cleanly from one crew member to the next.
- **Per-image crop tuning** — a `focusPre` / `focusPost` value (0 = top-aligned, 1 = bottom-aligned) controls where each portrait-oriented image gets cropped inside the wide `cover()` frame, so faces stay in frame instead of getting cut off by a one-size-fits-all crop.
- **Per-section overlay control** — an optional `overlayAlpha` lets a section's darkening overlay be tuned independently (used for scenes with naturally dim source art).
- **Responsive `cover` fitting** — images fill the full section without stretching, scaled for device pixel ratio.

---

## File layout

```
Straw Hat Pirate Crew.html   — the page (markup, styles, and the reveal script)
images/
  luffy is embedded inline — everyone else:
  <name>-pre.jpg            — pre-timeskip art
  <name>-post.jpg           — post-timeskip art
```

---

## Using your own images

Each non-Luffy crew member is defined as an entry in the `CREW` array inside the `<script>` block:

```js
{ id:'zoro', name:'Roronoa Zoro',
  epithetPre:'Pirate Hunter', titlePre:'RORONOA<br>ZORO',
  descPre:'...',
  epithetPost:'First Mate &middot; World\'s Strongest Swordsman', titlePost:'ASURA',
  descPost:'...',
  tag:'THE SWORDSMAN &middot; TIMESKIP',
  focusPre:0.05, focusPost:0.34 }
```

`id` determines the image filenames it loads: `images/<id>-pre.jpg` and `images/<id>-post.jpg`. To swap in your own art, drop matching files in `images/` (any resolution — they're scaled to cover the section) and adjust `focusPre`/`focusPost` if the subject's face isn't centered by default.

### Tuning a crop

`focusPre` / `focusPost` run from `0` (show the top of the image) to `1` (show the bottom). For a portrait image squeezed into a wide section, start at `0.15` and adjust up/down while checking where the face lands. If a section's source art is naturally dark and hard to read even after re-centering, add `overlayAlpha:<0–0.42>` to that entry to lighten its darkening overlay.

---

## Tuning (shared knobs)

| What | Where | Default | Effect |
|------|-------|---------|--------|
| Trail length | `const TRAIL_LENGTH` | `60` | Longer = longer comet tail |
| Reveal size | `let HEAD_RADIUS` | `~190`, auto-scaled | Radius of the revealed circle |
| Cursor smoothing | `smooth.x += (mouse.x - smooth.x) * 0.13` | `0.13` | Lower = more lag/drift in the trail |
| Darkness | `overlayAlpha` param to `initReveal` | `0.42` | Higher alpha = darker scene |

---

## How it works

1. The **pre-timeskip** image is drawn to the section's visible canvas, cropped with `cover()` using `focusPre`, then darkened with the overlay.
2. Every animation frame, the smoothed cursor position is pushed to the front of that section's own `trail` array (capped at `TRAIL_LENGTH`).
3. On an **offscreen canvas**, each trail point is drawn as a black circle that shrinks and fades toward the tail.
4. The **post-timeskip** image (cropped with `cover()` using `focusPost`) is composited onto that offscreen canvas with `globalCompositeOperation = 'source-in'`, so it only appears where the trail circles are.
5. The offscreen result is drawn over the visible canvas — the post-timeskip form shows only inside the comet trail.
6. A radial-gradient glow is drawn at the trail head.

```
pre-timeskip image  ──► visible canvas (+ overlay, cropped via focusPre)
trail circles        ──► offscreen canvas
post-timeskip image ──► offscreen canvas (source-in mask, cropped via focusPost)
offscreen             ──► visible canvas
glow                  ──► visible canvas (lighter blend)
```

This whole pipeline (`cover`, `initReveal`) is shared code — it's called once per section, once for Luffy with his embedded images, and once per crew member in a loop over the `CREW` array.

---

## Browser support

Works in all current versions of Chrome, Edge, Firefox, and Safari. Requires Canvas 2D, `requestAnimationFrame`, and CSS scroll-snap (all universally supported). Touch is supported via `touchmove`.

---

## Credits & licensing

- Code: free to use and modify for your own projects.
- **Artwork & "One Piece" / characters**: One Piece is created by Eiichiro Oda; all character art and trademarks belong to their respective rights holders. The images here are fan/demo assets — replace them with art you have the right to use before publishing.
- The official One Piece logo typeface is proprietary and is **not** bundled; the wordmark in this demo is a CSS approximation using the free [Luckiest Guy](https://fonts.google.com/specimen/Luckiest+Guy) font.

---

*Made as a canvas hover-reveal experiment. Set sail.*
