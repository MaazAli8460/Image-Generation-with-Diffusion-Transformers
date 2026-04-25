# Q3 Model Results

## Purpose
This folder stores exported artifacts from Q3 experiments comparing Baseline SiT and SiT + REG.

## Folder Contents

| Path | Type | Size (bytes) | Description |
|---|---|---:|---|
| baseline_epoch030.png | Image | 23526 | Baseline sample grid from late training stage. |
| reg_epoch005 (1).png | Image | 24600 | Early REG sample snapshot (duplicate-style filename indicates re-export). |
| reg_epoch030.png | Image | 23077 | Late-stage REG sample grid for visual comparison. |
| training_curves.png | Image | 116221 | Multi-panel training curves comparing baseline vs REG losses and improvements. |
| final_comparison.png | Image | 693198 | Composite visual comparing generated and real samples. |
| class_conditional_generation.png | Image | 185550 | Class-wise generation outputs (cat/dog, baseline/REG). |
| model_comparison.csv | CSV | 221 | Quantitative summary table of baseline vs REG metrics. |
| training_history.json | JSON | 3366 | Per-epoch history arrays (`baseline.loss`, `reg.loss`, `reg.pred`, `reg.align`). |

## Quantitative Snapshot (`model_comparison.csv`)

Key table values in current export:

- Parameters:
  - Baseline SiT: 4,746,768
  - SiT + REG: 5,108,752
- Initial loss:
  - Baseline: 0.2939
  - REG: 0.2127
- Final loss:
  - Baseline: 0.0461
  - REG: -0.2230
- Reported relative training time:
  - Baseline: 1.0x
  - REG: ~1.05x

## Training History Structure (`training_history.json`)

- `baseline.loss`: 30-epoch baseline total loss curve.
- `reg.loss`: 30-epoch REG total loss curve.
- `reg.pred`: REG prediction-component loss.
- `reg.align`: REG alignment-component loss.

This split enables deeper analysis of where REG improvements originate (prediction term vs alignment behavior).

## Interpretation Workflow

1. Use `training_curves.png` to confirm convergence patterns.
2. Use `model_comparison.csv` for concise reporting metrics.
3. Use sample images (`baseline_epoch030.png`, `reg_epoch030.png`, `final_comparison.png`) for qualitative fidelity/diversity checks.
4. Use `class_conditional_generation.png` to verify class-conditional control quality.
