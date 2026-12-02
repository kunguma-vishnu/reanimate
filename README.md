# reanimate

A Claude Code skill that rebuilds motion graphics in code.

Give Claude Code an MP4, a screen recording, a GIF or a link to a motion graphic.
The skill takes it apart (timing, motion, colours, layers), rebuilds it as an
editable [HyperFrames](https://github.com/heygen-com/hyperframes) composition
(HTML + GSAP), renders it, and compares the render with the original frame by
frame. It repeats the fix and compare loop until the two match closely. Then you
can swap in your own text, photos and colours and keep the motion.

## Demo

The worked example in [`examples/detective-board`](examples/detective-board/README.md)
started from a Pinterest "documentary detective board" clip: a dark room, a
spotlit cork board tilted in 3D, a case file, polaroids, a sticky note, red
strings drawing between pins, a red marker circle, and a camera that pushes in,
glides across the board and pulls out. It was rebuilt as a 4 second 1080x1920
HyperFrames clip. The template in `skills/reanimate/templates/` is the same
scene with placeholder assets, ready for your own text and photos.

## Install

With the skills CLI:

```bash
npx skills add kunguma-vishnu/reanimate
```

Or by hand: copy `skills/reanimate` into `~/.claude/skills/` (or into
`.claude/skills/` inside a project).

```bash
git clone https://github.com/kunguma-vishnu/reanimate
cp -R reanimate/skills/reanimate ~/.claude/skills/
```

## Requirements

- ffmpeg and ffprobe on your PATH
- Python 3 with numpy and Pillow (`pip install numpy pillow`)
- Node 18 or newer (for `npx hyperframes`)
- yt-dlp, optional, for links

## Usage

In Claude Code:

```
/reanimate this mg in ~/Downloads/board.mp4, 9:16, 4 s
/reanimate the motion graphic in this screen recording, swap the text for my brand
/reanimate https://www.pinterest.com/pin/<id>/ as a 1080x1080 loop
```

Or just describe it: "rebuild this animation in code", "clone this motion
graphic", "make this GIF editable".

## How it works

1. **Get the source.** Local file, or a link downloaded with yt-dlp into its own folder.
2. **Probe.** `scripts/probe.py` writes metadata, a contact sheet, frame dumps, a
   motion-energy timeline (when things move and where), scene cuts, a motion
   heatmap, the colour palette and an `analysis.md` template.
3. **Spec.** Claude fills in the analysis and writes a spec table: element,
   property, start, duration, from, to, easing.
4. **Build.** A HyperFrames composition from the template. `gen_scene.py` writes
   the scene from one config block, so each round is a quick edit.
5. **Compare.** After each render, `scripts/compare.py` samples both videos at
   the same times, brings them to one size, and scores every frame.
6. **Twist.** Swap the content, keep the motion.

### The compare loop

```bash
python3 scripts/compare.py ref/source.mp4 renders/v2.mp4 work/cmp_v2 --ref-start 1.2
```

For every sampled frame it computes MAD (mean absolute RGB difference, lower is
better) and SSIM (structural similarity, written in plain numpy, 1.0 means
identical). It writes `report.json`, a `curve.png` of both scores over time, a
`sheet.jpg` with reference, render and a difference heatmap side by side, and the
worst frames in `worst/`. Claude fixes the biggest difference it sees there,
renders again and compares again. Two to five rounds is typical.

Alignment options: `--ref-start` (where the reference lines up with render
0 s), `--ref-end` or `--speed` (if the timing is stretched), `--size` and
`--fit crop|stretch|pad` (different sizes or aspect ratios), `--crop-ref` and
`--crop-render` (cut away letterboxing or app UI in a screen recording).

## Repo layout

```
skills/reanimate/
  SKILL.md              the workflow Claude follows
  scripts/probe.py      take the source apart
  scripts/compare.py    score a render against the source
  templates/            HyperFrames scaffold + gen_scene.py (camera over a board)
examples/detective-board/README.md
```

## Fonts and assets

Nothing third party is bundled. The template draws its textures and photos as
generated SVG placeholders. For the typewriter and marker look, download free
Google Fonts such as Special Elite and Permanent Marker into
`templates/assets/fonts/` (`SpecialElite-Regular.ttf`,
`PermanentMarker-Regular.ttf`). `gen_scene.py` adds the `@font-face` rules when
it finds them and falls back to generic families when it does not.

## Credits

Inspired by NiazMorshed2007/reanimate (MIT).

## License

MIT, see [LICENSE](LICENSE).
