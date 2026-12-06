# LFPformer — NeurIPS 2026 poster

Poster for **LFPformer: Geometry-Aware Self-Supervised Electrophysiology Representation Learning**
(NeurIPS 2026).

![poster preview](poster_preview.png)

- `poster.tex`: poster source (140 × 90 cm landscape, NeurIPS 2026 main-conference size, 4 columns)
- `poster.pdf`: compiled poster
- `figures/`: figures cropped from the camera-ready paper (see `figures/README.md`)
- `logos/`, `fonts/Roboto/`: logos and the bundled Roboto font (OFL)
- `social/`: the media for the 7-tweet NeurIPS 2026 announcement thread, named by tweet number: three GIFs from the showcase animation, the poster's zero-shot chronic figure, a transfer bar chart from the animation, a project-page screenshot and the poster; not used by the LaTeX build

## Build

```bash
make            # uses tectonic (conda install -c conda-forge tectonic)
# or, with a full TeX Live install:
latexmk -lualatex poster.tex
```

Under XeLaTeX/LuaLaTeX the fonts are loaded from `fonts/Roboto/static/`, so no
system fonts are needed. Under pdfLaTeX the theme falls back to TeX Live's
`roboto` package (same typeface).

### Overleaf

Import the repo (New Project → Import from GitHub, or upload the zip). Any
compiler works; **XeLaTeX** (Menu → Settings → Compiler) gives exactly the
same output as `make`. With the default pdfLaTeX, glyph widths can differ
slightly, so check that no column runs into the footer.

## Links

- Project page: https://www.neuroinformaticslab.com/lfpformer
- Code: https://github.com/neuroinfolab/LFPformer
- Pretrained Large encoders: https://huggingface.co/Shubhronyu
- Paper on Amazon Science: https://www.amazon.science/publications/lfpformer-geometry-aware-self-supervised-electrophysiology-representation-learning

## Credits

The layout uses the [Gemini](https://github.com/anishathalye/gemini) beamerposter theme
(MIT, see `LICENSE.md`) with the NYU colour theme from the Lfp2vec NeurIPS 2025 poster.

Icons in `logos/icons/`: GitHub mark and globe from [Octicons](https://github.com/primer/octicons) (MIT); the Hugging Face and Google Cloud logos are trademarks of their owners, used to point to those resources and to acknowledge funding. `logos/amazon_science.pdf` is the Amazon Science wordmark (converted from the amazon.science site header SVG), a trademark of its owner, used to point to the paper's Amazon Science page.
