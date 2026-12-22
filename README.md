# Detection Is Free, Diagnosis Is Not

Companion page for the paper by Pablo Wasinger, Belén Götz and Gastón Castro (InterpScience Workshop at NeurIPS 2026).

[Paper on arXiv](https://arxiv.org/abs/2612.07580)

![Which part broke, the encoder or the predictor?](media/question.jpg)

## Run it locally

The page is plain HTML with no build step.

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Files

- `index.html`: the page, including the chart data (Table 1 and Sec. 4 of the paper)
- `media/`: the animations (MP4) and their poster frames (JPG)
- `fonts/`: Geist, under the SIL Open Font License (`fonts/OFL.txt`)

## Citation

```bibtex
@article{wasinger2026detection,
  title         = {Detection Is Free, Diagnosis Is Not: Externally Validated
                   Failure Characterization for Latent World Models},
  author        = {Wasinger, Pablo and G{\"o}tz, Bel{\'e}n and Castro, Gast{\'o}n},
  journal       = {arXiv preprint arXiv:2612.07580},
  year          = {2026},
  eprint        = {2612.07580},
  archivePrefix = {arXiv},
  primaryClass  = {cs.LG},
  note          = {InterpScience Workshop at NeurIPS 2026}
}
```
