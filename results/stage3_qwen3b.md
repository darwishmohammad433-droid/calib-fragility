# Stage 3: Qwen2.5-3B-Instruct, 3-bit GPTQ (notebooks 12-15)

Same pipeline as stage 1, only the model changes. Same 2,000 pool texts, evaluation, GPTQ settings (3-bit, group 128, asymmetric, act-order, true-sequential, damp 0.05), dev A / dev B split, selection rules, seeds 0-2, 70% subsets, 96 C4 + 32 math. **alpha = 0.6 carried over from stage 1, not retuned.** Only the fragility window was re-chosen (on dev A, checked on dev B), because the 3B model has 36 layers. FP16 re-run for the 3B model.

## FP16 reference (3B)

| Model | WikiText-2 PPL | ARC-Easy | GSM8K |
|---|---|---|---|
| Qwen2.5-1.5B FP16 | 9.65 | 0.769 | 0.728 |
| Qwen2.5-3B FP16 | 8.56 | 0.769 | 0.864 |

## Detection and scores (notebook 12)

- 3-bit damage (random C4 seed 0): mean dNLL C4 0.158, math 0.877 (math 5.5x more damaged).
- Fragility window chosen on dev A: layers 3-23 (of 36).

| Predictor | rho dev A | rho dev B | top-20% hit dev B |
|---|---|---|---|
| top-k norm, all layers | 0.391 | 0.415 | 0.43 |
| **FINAL: top-k norm, layers 3-23** | **0.601** | **0.618** | **0.56** |
| best single layer (8) | 0.564 | 0.562 | 0.52 |
| mean token norm, 3-23 | 0.476 | 0.503 | 0.53 |
| max token norm, 3-23 | 0.509 | 0.512 | 0.47 |
| outlier load (weighted) | 0.495 | 0.546 | 0.51 |
| control: FP16 loss | -0.054 | -0.073 | 0.22 |

Within math, rho = 0.15 (fragility does not rank math texts; same as 1.5B). Damage by fragility fifth on dev B: 0.117, 0.142, 0.149, 0.182, 0.227.

## Results, mean +- sd over 3 seeds

| Strategy | PPL | ARC-Easy | GSM8K | GSM8K truncated (mean) |
|---|---|---|---|---|
| random_c4 | 10.78 +- 0.09 | 0.705 +- 0.028 | 0.541 +- 0.018 | 62.0 |
| random_mix | 11.07 +- 0.04 | 0.697 +- 0.021 | 0.731 +- 0.015 | 7.7 |
| filter_fragile | 11.00 +- 0.07 | 0.722 +- 0.022 | 0.723 +- 0.025 | 15.7 |
| coverage_only | 10.86 +- 0.06 | 0.712 +- 0.015 | 0.730 +- 0.019 | 5.7 |
| fragility_only | 10.81 +- 0.04 | 0.732 +- 0.021 | 0.707 +- 0.072 | 15.0 |
| **ours** | **10.80 +- 0.05** | 0.719 +- 0.007 | **0.735 +- 0.016** | 10.0 |

Per-run values (PPL / ARC / GSM8K):

| Strategy | seed 0 | seed 1 | seed 2 |
|---|---|---|---|
| random_c4 | 10.681 / 0.7125 / 0.558 | 10.850 / 0.6738 / 0.542 | 10.817 / 0.7273 / 0.522 |
| random_mix | 11.064 / 0.6730 / 0.748 | 11.114 / 0.7045 / 0.728 | 11.038 / 0.7134 / 0.718 |
| filter_fragile | 10.951 / 0.7424 / 0.696 | 10.977 / 0.6995 / 0.726 | 11.082 / 0.7243 / 0.746 |
| coverage_only | 10.866 / 0.7189 / 0.718 | 10.796 / 0.7218 / 0.752 | 10.922 / 0.6940 / 0.720 |
| fragility_only | 10.817 / 0.7176 / 0.624 | 10.839 / 0.7567 / 0.748 | 10.762 / 0.7222 / 0.748 |
| ours | 10.849 / 0.7197 / 0.720 | 10.819 / 0.7113 / 0.752 | 10.747 / 0.7260 / 0.732 |

## Paired bootstrap (notebook 15; 10,000 resamples over questions, seeds averaged)

| Comparison | GSM8K diff (pts) [95% CI], p | ARC diff (pts) [95% CI], p |
|---|---|---|
| random_mix - random_c4 | +19.07 [16.20, 21.87], p < 0.001 | -0.76 [-1.81, 0.22], p = 0.14 |
| ours - random_mix | +0.33 [-1.93, 2.53], p = 0.74 | **+2.20 [1.19, 3.21], p < 0.001** |
| filter_fragile - random_mix | -0.87 [-3.33, 1.67], p = 0.52 | +2.51 [1.52, 3.55], p < 0.001 |
| coverage_only - random_mix | -0.13 [-2.60, 2.33], p = 0.92 | +1.46 [0.45, 2.46], p = 0.006 |
| fragility_only - random_mix | -2.47 [-5.07, 0.13], p = 0.06 | +3.52 [2.48, 4.55], p < 0.001 |
| ours - filter_fragile | +1.20 [-1.53, 3.87], p = 0.38 | -0.31 [-1.30, 0.70], p = 0.55 |
| ours - coverage_only | +0.47 [-2.07, 2.93], p = 0.71 | +0.74 [-0.22, 1.70], p = 0.14 |
| ours - fragility_only | +2.80 [0.13, 5.47], p = 0.036 | -1.32 [-2.33, -0.32], p = 0.009 |

Per-seed GSM8K difference vs random_mix (pts): ours -2.8 / +2.4 / +1.4; coverage_only -3.0 / +2.4 / +0.2; filter_fragile -5.2 / -0.2 / +2.8; fragility_only -12.4 / +2.0 / +3.0.

Truncations (3 seeds): random_c4 186, random_mix 23, filter_fragile 47, coverage_only 17, fragility_only 45, ours 30. With truncated answers removed, ours - random_mix = +0.49 pts.
Questions solved (majority of seeds): ours only 30, random_mix only 31, both 350, neither 89.

## Reading

1. The 3B model is damaged much less: random C4 keeps 63% of FP16 GSM8K (1.5B: 24%).
2. Adding math still helps GSM8K strongly (+19.1 pts, 1.5B: +23.9) at no significant ARC cost.
3. With the math share fixed, the selection strategies tie on GSM8K (all within +-1 pt of random_mix, none significant except fragility_only being worse vs ours). Ours: +0.3 pts (1.5B: +4.5, p = 0.004).
4. Every selection strategy improves ARC over random_mix (ours +2.2, p < 0.001) and lowers the PPL cost of adding math (ours 10.80 vs random_mix 11.07; ours is also level with random_c4).
5. Fragility still predicts damage on C4 (rho 0.62 on dev B), not within math (0.15).
6. The benefit of selection on GSM8K scales with damage severity: +4.5 (1.5B 3-bit) > +0.3 (3B 3-bit) ~ -1.2 (1.5B 4-bit).
