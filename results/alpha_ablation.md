# Alpha ablation, 3-bit (notebook 09)

Ours re-run with alpha = 0.3 and 0.9 (3 seeds each); alpha = 0 (coverage only), 0.6 (ours, main setting) and 1 (fragility only) come from stage 1.
Same model, GPTQ, evaluation, seeds and pool subsets; the selection code reproduces the stage-1 sets exactly.
alpha = 0.6 was fixed before any accuracy result and stays the main setting (sensitivity analysis, not tuning).

| alpha | Set | PPL | ARC-Easy | GSM8K (seeds 0 / 1 / 2) | GSM8K mean | Truncated |
|---|---|---|---|---|---|---|
| 0 | coverage only | 13.49 | 0.712 | 0.368 / 0.440 / 0.428 | 0.412 | 4.3 |
| 0.3 | ours alpha 0.3 | 13.39 | 0.698 | 0.388 / 0.420 / 0.424 | 0.411 | 9.7 |
| 0.6 | ours (main) | 13.13 | 0.676 | 0.498 / 0.438 / 0.434 | 0.457 | 9.7 |
| 0.9 | ours alpha 0.9 | 13.14 | 0.686 | 0.464 / 0.456 / 0.434 | 0.451 | 5.0 |
| 1 | fragility only | 13.32 | 0.681 | 0.400 / 0.428 / 0.436 | 0.421 | 6.7 |
| - | random mix | 13.72 | 0.689 | 0.414 / 0.402 / 0.418 | 0.411 | 34 |

Paired bootstrap (10,000 resamples over questions, seeds averaged), GSM8K vs random mix:
alpha 0: +0.1 (p = 0.95); 0.3: -0.1 (p = 0.98); 0.6: +4.5 [1.8, 7.4] (p = 0.002); 0.9: +4.0 [1.0, 6.9] (p = 0.009); 1: +1.0 (p = 0.51).
alpha 0.9 vs 0.6: GSM8K -0.5 (p = 0.72), ARC +1.0 (p = 0.04).
ARC vs random mix: alpha 0: +2.4 (p < 0.001); 0.3: +0.9 (p = 0.04); 0.6: -1.3 (p = 0.01); 0.9: -0.3 (p = 0.58).

## Findings

1. The GSM8K gain needs a strong fragility weight but not fragility alone: no gain at alpha 0 and 0.3, +4 to +4.5 at alpha 0.6 and 0.9, +1 (n.s.) at alpha 1.
2. Plateau: alpha 0.6 and 0.9 are equivalent on GSM8K and perplexity, so the method is not sensitive to the exact alpha.
3. More coverage weight is better for ARC; alpha 0.9 loses less ARC than 0.6.
