# DeepInverDesign

[Download the code, pretrained weights and examples (ZIP, 16.6 MiB)](https://raw.githubusercontent.com/zouuanzhen/DeepInverDesign/main/DeepInverDesign_GitHub.zip)

DeepInverDesign generates **128 × 128 binary unit-cell patterns** for tunable liquid crystal metasurfaces from three design targets: center frequency, minimum reflection magnitude and phase modulation depth. You can also predict the reflection amplitude and phase of an existing pattern in two bias states over **60–90 GHz**.

This repository accompanies the manuscript *DeepInverDesign: A Coupled-Mode-Theory-Aided Generative Framework for the Inverse Synthesis of Tunable Liquid Crystal Metasurfaces*.

## Generate your first design

Download `DeepInverDesign_GitHub.zip` above and extract it. Open a terminal in the extracted `DeepInverDesign` folder, where `requirements.txt` is located. Use a fresh **Python 3.11** environment. The following commands run the demo on a Windows or Linux CPU.

```bash
python -m pip install torch==2.11.0 --index-url https://download.pytorch.org/whl/cpu
python -m pip install -r requirements.txt
python -m deepinverdesign generate --case 1 --device cpu
```

Case 1 requests **82 GHz, −8 dB and 340°**. One trial generates five candidate patterns. Open `outputs/generate/` to inspect the results.

| File | Contents |
| --- | --- |
| `spectra.png` | First three patterns and their predicted amplitude and phase curves |
| `t001_c1.png` through `t001_c5.png` | All five binary patterns, each with a matching CSV file of predicted spectra |
| `candidates.csv` | Predicted performance and pass/fail flags for each candidate |
| `summary.csv` | Counts and rates for individual metrics and joint success |
| `run.json` | Design target, model condition, seed and sampling settings |

Use a new `--out` directory for each run. The program keeps existing results intact.

## Choose a target

The three presets reuse saved dual-state conditions. Replace `--case 1` with `--case 2` or `--case 3` to try another design.

| Case | Center frequency | Minimum reflection magnitude (r0) | Phase modulation depth |
| --- | ---: | ---: | ---: |
| 1 | 82 GHz | −8 dB | 340° |
| 2 | 79 GHz | −7 dB | 330° |
| 3 | 81 GHz | −6 dB | 350° |

For a **custom target**, enter the frequency in GHz, the minimum r0 reflection magnitude in dB and the phase modulation depth in degrees, in that order.

```bash
python -m deepinverdesign generate --target 80 -7 340 --device cpu --out outputs/custom
```

This command searches the training examples supplied in the archive. The small example set limits which targets it can approximate.

## Predict the response of an existing pattern

```bash
python -m deepinverdesign forward
```

Open `outputs/forward/spectra.png` to compare predictions (solid lines) with archived spectra (dashed lines) for three example structures. The labels `r0` and `r1` follow the archive's state order.

## What the results mean

The inverse model uses coupled-mode theory (CMT) to represent each bias state with six resonance parameters. A multilayer perceptron (MLP) maps the first state to the second. A conditional denoising diffusion probabilistic model (DDPM) uses the paired parameters to generate patterns.

A separate forward model estimates each candidate's response. A joint hit requires the **same candidate** to meet all three tolerances: ±5 GHz, ±2 dB and ±30°. These are surrogate predictions. Verify candidate designs with a full-wave solver before drawing physical conclusions.

## What is included

The archive contains Python source code, pretrained weights, **15 example structures with 30 archived spectra**, and three preset targets. The demos run without CST. The full 3,159-pair dataset and original CST projects are excluded, so the examples alone cannot reproduce the full training run or all manuscript statistics.

After extraction, see `README.md` for training and replay commands, `README.zh-CN.md` for the Chinese guide, and `docs/methods.md` for the fitting and scoring conventions.
