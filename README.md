# DeepInverDesign
| Predict a square, black-on-white mask | `python -m deepinverdesign forward --mask examples/80208/mask.png --out outputs/mask` |
| Inspect a band-edge case | `python -m deepinverdesign forward --ids 100409 --out outputs/edge` |
| Refit both archived states | `python -m deepinverdesign fit --ids 81329 81433 100079` |
| Initialize a fresh fit from the spectra | `python -m deepinverdesign fit --fresh --ids 80208 --out outputs/fresh` |
| Search the small training subset | `python -m deepinverdesign generate --target 80 -7 340 --out outputs/custom` |
| Test training for one epoch per stage | `python -m deepinverdesign train --smoke --device cpu --out outputs/smoke` |
| Test the separate forward training path | `python -m deepinverdesign train --forward --smoke --device cpu --out outputs/smoke-cnn` |

The order for `--target` is center frequency in GHz, minimum r0 amplitude in dB, and maximum phase difference in degrees. `--case` reuses a selected condition after checking its training mixture and MLP prediction. `--target` performs a new, limited search. It may miss the requested target. See the [implementation details](docs/methods.md) before interpreting errors or changing the dataset.

## Replaying the three selected targets

Each batch comprises 50 trials × 5 candidates per target. **All counts are forward-surrogate predictions.** No new full-wave verification or fabrication screening is implied. The targets were selected from 147 combinations using the screening batch. The confirmation batch uses fresh seeds after selection.

| Case | GHz | dB | Degrees | Joint hits, screening | Joint hits, confirmation |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 82 | −8 | 340 | 220/250 | 211/250 |
| 2 | 79 | −7 | 330 | 230/250 | 215/250 |
| 3 | 81 | −6 | 350 | 233/250 | 224/250 |

For a reference CUDA replay, run the commands below. Replace `1` with `2` or `3` in the case and output directory to run the other targets.

```bash
python -m deepinverdesign generate --case 1 --replay screen --out outputs/screen1
python -m deepinverdesign generate --case 1 --replay confirm --out outputs/confirm1
python verify_replay.py outputs/screen1 outputs/confirm1
```

The [reference counts and mask hashes](docs/replay.csv) are from the study implementation. CUDA replay preserves the original batch sizes, noise distribution and precision. Hardware and library versions can affect exact hashes. CPU runs are supported for demonstration.

## Scope

- The 15 examples illustrate inputs, numerical conventions and edge cases. They cannot reconstruct the full training set, the original target search, or all manuscript statistics.
- The score uses a signed phase difference. A separate plot convention can shift the difference by 360°. Both values are exported in the forward summary.
- The guide used for fine-tuning and the three networks used to score generated masks are distinct. The latter estimate a single dominant resonance per state. Check candidate spectra with an independent solver before drawing physical conclusions.
- The example selection, model provenance and train/validation roles are recorded in [examples/README.md](examples/README.md).
