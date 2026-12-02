# Asset workflow for future agents

## Visual direction

- Keep the classical, autumnal field-guide character: warm light, natural textures, quiet storybook presence, and generous negative space.
- Use forest creatures as characters. Do not depict future companions as product tokens, blobs, or store inventory unless a later brief explicitly changes that direction.
- Keep experiments in assets/workbench/ and promote only approved delivery assets to assets/published/.

## Creating and reviewing images

1. Use the imagegen skill for raster creation and edits. Inspect every local target before editing it.
2. State the exact target, aspect ratio, intended placement, and invariants. Keep original source art; never overwrite an approved illustration while experimenting.
3. Review generated edits at full size. Generative edits can redraw faces, hands, light, and composition, so do not describe one as a faithful pixel edit unless it is visually verified.

## Watermarks

- Current mark source: assets/workbench/branding/watermark.jpg.
- Current Boagaphish placement study: assets/workbench/branding/boagaphish-watermark-test.png.
- Current clearing placement study: assets/workbench/branding/clearing-characters-watermark-test.png.
- Place the mark in the image's least narrative area: away from story action, focal characters, faces, the central object, and—when animating—the expected path of movement. Do not default to a corner before checking the composition.
- For Boagaphish, lower-right ground/tree texture is the current example. For the clearing image, the open lower-left meadow is the approved starting position.
- Keep the mark small (about 8% of image width), warm off-white, quiet but legible, with no added copy, date, heavy badge, or border unless requested.
- Make a test first, preserve the unwatermarked original, and replace a live image only after approval.
- This mark was extracted from a third-party technical PDF. Confirm ownership or permission before publishing it as an authorship or brand mark; never imply affiliation without that confirmation.
- Prefer a deterministic overlay that leaves source pixels intact whenever active tooling permits it. Image-generation watermark trials can redraw the underlying illustration and are placement studies rather than forensic protection.

## Optimizing delivery images

1. Keep PNG source art in assets/workbench/. Ship approved raster illustrations from assets/published/ as WebP unless transparency requires another format.
2. Preserve the source aspect ratio. Current story images are 3:2; never force them into 4:3 frames or use cover cropping in a mismatched box.
3. ImageMagick example: magick input.png -quality 88 -define webp:method=6 output.webp
4. Verify dimensions, visual quality, file size, alt text, and every index.html reference. Remove redundant delivery exports only once they are confirmed unused.

## Motion and animation

- Prefer restrained CSS transform/opacity motion over heavy video, canvas, or animation libraries.
- Motion should support the story—a faint spark, leaf drift, gentle reveal—not compete with it.
- Respect prefers-reduced-motion: reduce, disable non-essential motion there, and keep the page understandable without scripts or animation.
- Avoid layout-affecting loops, autoplay audio, flashing, or continuous motion. Test desktop and narrow mobile layouts before promotion.

## Before handoff

- Run git diff --check.
- Confirm live references point only to approved assets/published/ files.
- State exactly which assets changed, whether a live image changed, and whether changes have been committed.
