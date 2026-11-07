# Stage 1: paired analysis (notebook 08)

Per-question scores of the 18 stage-1 runs, averaged over the 3 seeds; paired bootstrap over questions
(10,000 resamples; 500 GSM8K, 2,376 ARC-Easy questions). Differences in points, 95% CI, two-sided p.
Random C4 ARC uses seeds 1 and 2 (seed 0 per-question ARC scores were not saved in notebook 03).

| Comparison | GSM8K diff [95% CI], p | ARC diff [95% CI], p |
|---|---|---|
| random mix − random C4 | +23.9 [20.8, 27.1], p < 0.001 | +3.4 [2.1, 4.5], p < 0.001 |
| **ours − random mix** | **+4.5 [1.6, 7.3], p = 0.004** | −1.3 [−2.2, −0.3], p = 0.012 |
| filter fragile − random mix | +3.3 [0.3, 6.2], p = 0.026 | +0.6 [−0.4, 1.5], p = 0.23 |
| coverage only − random mix | +0.1 [−2.7, 2.9], p = 0.96 | +2.4 [1.5, 3.3], p < 0.001 |
| fragility only − random mix | +1.0 [−1.9, 3.9], p = 0.51 | −0.8 [−1.7, 0.2], p = 0.12 |
| ours − coverage only | +4.5 [1.7, 7.3], p = 0.002 | −3.6 [−4.6, −2.7], p < 0.001 |
| ours − fragility only | +3.5 [0.8, 6.3], p = 0.011 | −0.5 [−1.5, 0.5], p = 0.32 |
| ours − filter fragile | +1.3 [−1.4, 4.0], p = 0.36 | −1.8 [−2.8, −0.9], p < 0.001 |

GSM8K difference vs random mix per seed (0 / 1 / 2): ours +8.4 / +3.6 / +1.6; filter fragile +1.6 / +4.6 / +3.6;
fragility only −1.4 / +2.6 / +1.8; coverage only −4.6 / +3.8 / +1.0.

## Truncations (GSM8K, 768 new tokens, total over 3 seeds)

| Strategy | Truncated | Accuracy when truncated | Accuracy when not truncated |
|---|---|---|---|
| random C4 | 84 | 0.024 | 0.181 |
| random mix | 102 | 0.225 | 0.425 |
| filter fragile | 22 | 0.091 | 0.449 |
| coverage only | 13 | 0.000 | 0.416 |
| fragility only | 20 | 0.050 | 0.426 |
| ours | 29 | 0.000 | 0.466 |

Ours answers 68 more questions correctly than random mix over 3 seeds; 18 of them come from runs where random mix was truncated.
After removing truncated answers, ours is still +4.3 points over random mix (filter fragile +2.6, fragility only +0.4, coverage only −0.3).

Question flips (majority of seeds): 73 solved by ours only, 48 by random mix only.

## Conclusions

1. The math share in the calibration data is the main effect (+24 GSM8K points).
2. Ours beats random mix on GSM8K (+4.5, p = 0.004, positive on all seeds), with the best perplexity, and beats each single signal on GSM8K.
3. Cost: a small but significant ARC drop (−1.3). Coverage only is the best on ARC.
4. Filter fragile also improves GSM8K (+3.3, p = 0.026) and ours is not significantly above it (p = 0.36), so the direction of the fragility signal for math is not settled; to be tested with the alpha ablation and the next settings.
