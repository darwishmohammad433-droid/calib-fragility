# Stage 1: detection, final scores and calibration sets

## Candidate pool (notebook 04)

2,000 segments of 2,048 tokens: 1,700 random C4 segments (shard 00001, no overlap with the baseline draws from
shard 00000) and 300 GSM8K-train segments (worked solutions packed together, no overlap with GSM8K test).
One FP16 pass records residual-stream norms, per-channel peak activations at the linear-layer inputs and the loss
of every segment. The model is then quantized with our GPTQ (random C4, seed 0) and the loss is measured again.

Damage of a segment: dNLL = NLL(3-bit) - NLL(FP16), average over the 2,048 tokens.

| Source | Mean dNLL | Mean FP16 loss |
|---|---|---|
| C4 | 0.209 | 2.666 |
| GSM8K-train | 0.766 | 0.488 |

## Does the FP16 score predict the damage? (C4, held-out half of the pool)

| Predictor | Spearman rho | Top-20% hit (chance 0.20) | dNLL from least to most fragile fifth |
|---|---|---|---|
| Draft fragility (all 28 layers) | 0.44 | 0.44 | 0.180 to 0.262 |
| **Final fragility (layers 2-5)** | **0.57** | **0.55** | **0.167 to 0.268** |
| Outlier load (weighted) | 0.45 | 0.45 | 0.176 to 0.249 |
| Control: FP16 loss | -0.02 | 0.25 | flat |

The layer window was chosen on the other half of the C4 segments (rho 0.53) and confirmed here.
Within math no predictor works (rho about 0.1): the packed GSM8K segments look alike to the score and their damage
is also similar. Across sources the score points the wrong way (math has the lowest scores and the highest damage),
so every score is ranked within its source and the calibration set is split into 96 C4 + 32 math.

## Formulas

- Fragility: f(x) = mean over layers 2..5 of the mean norm of the 64 longest residual-stream token vectors
  (first token excluded).
- Within-source rank: f_hat(x) = (rank of f(x) in its source - 0.5) / size of the source, from 0 to 1.
- Outlier element e = (site, layer, channel), sites = attention input, MLP input, down-projection input.
  A segment activates e if the channel's peak |activation| on it exceeds the pool-wide 99.9th percentile of that
  site and layer. Weight w_e = largest peak of e in the pool / threshold. About 53,000 elements; 2,283 are
  activated only by math segments.
- Coverage gain of x given chosen set S: g(x|S) = sum of w_e over elements of x not yet covered by S.
- Ours (greedy): score(x) = (1 - alpha) * g(x|S) / max g + alpha * f_hat(x), alpha = 0.6.
  alpha was fixed by a rule set in advance (most balanced overlap with coverage only and fragility only on C4),
  without any accuracy result. The first form, g * (1 + lambda * f_hat), stayed 65-76% identical to coverage only
  for every lambda up to 16 and was dropped.

## Calibration sets (notebook 06)

For seed s, each source is subsampled to a random 70% (1,190 C4 + 210 math); all strategies of that seed select
from the same subset. Averages over 3 seeds (damage columns from the seed-0 sanity model, diagnostics only):

| Strategy | Fragility rank C4 | Fragility rank math | Outlier weight covered | dNLL C4 | dNLL math |
|---|---|---|---|---|---|
| random mix | 0.48 | 0.50 | 0.30 | 0.198 | 0.766 |
| filter fragile | 0.39 | 0.43 | 0.26 | 0.189 | 0.765 |
| coverage only | 0.74 | 0.67 | 0.40 | 0.302 | 0.788 |
| fragility only | 0.96 | 0.93 | 0.32 | 0.273 | 0.791 |
| ours | 0.91 | 0.90 | 0.38 | 0.300 | 0.791 |

Overlap of the C4 part: ours shares 55% with coverage only and 58% with fragility only; coverage only and
fragility only share 26%; random mix shares about 8% with each strategy.
