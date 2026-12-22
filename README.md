# PhysioTRACE project page

Source of https://physiotrace.github.io, the project page of

**PhysioTRACE: Provenance-Aware Stress Tests for Physiological Foundation Models** (ICLR 2027)
Ayana Mussabayeva, Anuar Aimoldin, Olivier Oullier, Xue Liu, Kun Zhang

- Paper: https://arxiv.org/abs/2609.34466
- Library: https://github.com/AyanaMussabayeva/physiotrace (`pip install physiotrace`)

The page is a single static `index.html` with no build step and no external dependencies.
Figures in `fig/` are taken from the paper. To preview locally:

```bash
python3 -m http.server 8000
```

`og-image.jpg` is the link-preview image (`og:image`). It is the hero captured with headless Chrome
at 1200×630 and device scale 2, with the hero stretched to the viewport height, the brain canvas at
70vh, and `--force-prefers-reduced-motion` so that the EEG traces are drawn in full. Capture it
again when the hero changes.
