# Ignacio Osella — Postcard Portfolio

Personal portfolio built as a single self-contained HTML file with zero external image or font assets. Inspired by [ronacher.eu](https://ronacher.eu/).

**Live:** https://nachoosella.github.io/postcard-portfolio/

## Highlights

- **Live procedural paintings**: 9 original landscapes (*Sierra, Costa, Jardín, Pampa, Puerto, Patagonia, Quebrada, Iguazú* and *Mi pueblo*, Villa del Dique: the cerro by the lake with its cross, masts and the white 2026 sign) composed on a canvas in a worker, then repainted on WebGL from broad washes to ever finer brushes. Each painting starts from a blank primed canvas. Once finished the painting stays alive: while composing it, each landscape maps its water, foliage, grass, clouds and falls, and those areas are covered with strokes that pick up the paint beneath them and move it (waves rolling in, leaves stirring in gusts, grass bending from the root, clouds turning, water pouring). On top, the lighthouse beams turn, birds fly in V's, leaves or petals fall with the season, smoke leaves the chimneys, the pampa windmill spins and rain rings the water. On devices reporting four or fewer logical cores or 4 GB of memory or less, and when WebGL2, workers or OffscreenCanvas are unavailable, the lightweight renderer builds the painting in six passes from broad washes to fine, textured strokes. It targets 420,000 pixels and animates a smaller sample at up to about 20 fps. With reduced motion, the painting stays still once complete. Seasons follow each place's climate (snow only in the mountains). Click the painting for the next landscape.
- **Tactile cardstock postcard**: procedural paper tooth & cotton fibers, numbered two-tone stamp sampled from the current painting, dated postmark, handwritten signature, and mobile 3D flip.
- **Bilingual (ES / EN)** with automatic direct PDF CV download matching the selected language (`Ignacio-Osella-Curriculum.pdf` / `Ignacio-Osella-Curriculum-English.pdf`).
- **Keyboard shortcuts**: `N` next landscape, `D` day/night, `Space` pause/resume live painting, `Esc` close panel or unfold postcard.
