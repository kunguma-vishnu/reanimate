# Example: detective board

A worked example of the reanimate loop. The source was a Pinterest
"documentary detective board" motion graphic (35 s, 720x1280, 30 fps). The goal
was one 4 second 1080x1920 shot of it, rebuilt in HyperFrames.

No frames, photos or text from the source are included here. The template in
`skills/reanimate/templates/` is the rebuilt motion with placeholder assets.

## What the probe showed

- The source is several camera passes over the same board, separated by short
  holds and a few hard cuts. One pass (wide, push in, glide, pull out) was
  picked as the 4 s shot.
- Motion segments in `motion.json` gave the timing of each camera move; the
  peaks have a quick rise and a long tail, so the moves are eased in and out.
- Palette: near black room, warm brown cork, cream paper, pale yellow note,
  saturated red for pins, strings and the marker circle.
- The heatmap showed motion over the whole frame (a camera move), not on one
  element, so the camera is the main animated object.

## Layers (back to front)

1. Dark room with a soft warm glow behind the board.
2. A 3D plane holding the board: cork texture, dark wooden frame, deep shadow.
3. On the board: a case-file paper card with typed lines, two polaroids, a
   sticky note.
4. Red strings between pins, drawn on one after another.
5. Pins on top.
6. A red marker circle drawn around one polaroid.
7. Screen-space spotlight and vignette over everything.

## Camera keyframes in the template (board pixels, board is 1400x1000)

| time s | look-at cx, cy | zoom | tilt rx | roll rz | easing into this key |
|---|---|---|---|---|---|
| 0.0 | 700, 520 | 0.66 | 30 | -7 | |
| 1.1 | 400, 420 | 1.45 | 22 | -3 | power2.inOut (push in to the case file) |
| 2.7 | 1010, 640 | 1.55 | 20 | 2 | sine.inOut (glide to the photos) |
| 4.0 | 700, 520 | 0.82 | 27 | -5 | power2.inOut (pull out) |

The camera is a plain object tweened by GSAP. Its `onUpdate` writes
`translate(540px, 960px) rotateX(rx) rotateZ(rz) scale(s) translate(-cx, -cy)`
onto the inner plane, which sits under a parent with `perspective`.

## Element timing in the template

| element | what happens | start s | duration s | easing |
|---|---|---|---|---|
| case file lines | typed on, one line after another | 0.35 | 0.32 each | steps(characters) |
| polaroid B | drops in with a turn | 1.25 | 0.45 | back.out(1.6) |
| sticky note | slaps on from the top edge | 1.70 | 0.35 | power3.out |
| strings 1 to 5 | draw between pins | 1.45, 1.75, 2.05, 2.35, 2.60 | 0.45 | power1.inOut |
| marker circle | draws around polaroid B | 3.00 | 0.55 | power2.out |

## What was matched, and how

Each round rendered the shot, ran `compare.py` against the picked reference
range, and fixed the biggest difference in the worst triptychs:

- Layout and framing first: board size on screen, where the camera looks, the
  wide zoom. Uniformly low SSIM and big heatmap blobs point here.
- Then camera timing and easing: a dip in the SSIM curve at one moment means a
  move starts, ends or eases differently there.
- Then details: tilt and roll, spotlight falloff, shadow depth, string sag,
  when each string and the circle draw.
- Bugs found on the way, all in the skill's Gotchas: a composition id
  colliding with an element id, a font used without `@font-face`, an inline
  data-URI texture breaking the CSS, a CSS rotation lost to a GSAP scale tween,
  and a dot left by round-capped strings before they draw.

What was not matched on purpose: the photos, names and text on the board. In a
rebuild those are your own content.

## Run it

```bash
cp -R skills/reanimate/templates my-board && cd my-board
python3 gen_scene.py
npx --yes hyperframes@0.9.104 lint
npx --yes hyperframes@0.9.104 render --format mp4 --fps 30 --output renders/board.mp4
python3 ../skills/reanimate/scripts/compare.py <your-reference>.mp4 renders/board.mp4 cmp_v1 --ref-start <seconds>
```
