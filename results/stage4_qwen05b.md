# Stage 4: Qwen2.5-0.5B-Instruct, 3-bit and 4-bit GPTQ (notebooks 16-27)

Same pipeline as stages 1-3; only the model changes. Same 2,000 pool texts, evaluation, GPTQ settings (group 128, asymmetric, act-order, true-sequential, damp 0.05), dev A / dev B split, selection rules, 70% subsets, 96 C4 + 32 math. **alpha = 0.6 carried over from stage 1, not retuned.** Only the fragility window was re-chosen (on dev A, checked on dev B).

## FP16 reference and detection (notebook 16)

| Model | WikiText-2 PPL | ARC-Easy | GSM8K |
|---|---|---|---|
| Qwen2.5-0.5B FP16 | 14.24 | 0.656 | 0.448 |

- 3-bit damage (random C4 seed 0): mean dNLL C4 0.352, math 1.036.
- Fragility window chosen on dev A: layers 0-10 (of 24). rho dev A 0.561, dev B 0.559.

## Stage 4a: 3-bit (notebooks 16, 17, 18) - floor

GSM8K per seed (0 / 1 / 2):

| Strategy | GSM8K |
|---|---|
| random_c4 | 0.016 / 0.016 / 0.018 |
| random_mix | 0.050 / 0.038 / 0.048 |
| filter_fragile | 0.044 / 0.020 / 0.052 |
| coverage_only | 0.028 / 0.072 / 0.032 |
| fragility_only | 0.058 / 0.040 / 0.066 |
| ours | 0.030 / 0.032 / 0.042 |

At 3 bits the 0.5B model collapses (GSM8K 2-7% vs 45% FP16; PPL 22-24 vs 14.2). No calibration set rescues it. Strategies differ by at most 1-3 points.

## Stage 4b: 4-bit (notebooks 20, 21, 25)

| Strategy | seeds | PPL | ARC-Easy | GSM8K (per seed) | GSM8K mean |
|---|---|---|---|---|---|
| random_c4 | 0-2 | 15.59 | 0.650 | 0.238 / 0.232 / 0.190 | 0.220 |
| random_mix | 0-4 | 15.49 | 0.653 | 0.342 / 0.366 / 0.334 / 0.326 / 0.312 | 0.336 |
| filter_fragile | 0-2 | 15.63 | 0.647 | 0.330 / 0.338 / 0.358 | 0.342 |
| coverage_only | 0-2 | 15.52 | 0.651 | 0.356 / 0.334 / 0.328 | 0.339 |
| fragility_only | 0-2 | 15.56 | 0.633 | 0.350 / 0.360 / 0.300 | 0.337 |
| ours (alpha 0.6) | 0-4 | 15.58 | 0.632 | 0.162 / 0.314 / 0.322 / 0.334 / 0.346 | 0.296 |
| ours, alpha 0.3 (ablation) | 0-2 | 15.65 | 0.639 | 0.320 / 0.302 / 0.300 | 0.307 |

## Diagnosis of the ours seed-0 result (notebooks 23, 24, 26)

- Answer format: ours seed 0 switched almost entirely to a short "Step 1 ... The answer is N" template (99.8% of answers; boxed answers 1% vs 40-87% in other runs). random_c4 seed 1 also changed format, so this is not specific to our selection.
- GPTQ reconstruction loss: ours, coverage_only and fragility_only all have ~10% higher loss than random_mix (rising to 1.19x in the last layer); coverage_only and fragility_only do not lose GSM8K, so loss does not explain the drop.
- Fragility score at 0.5B is not saturated: no text has many massive ("sink") tokens, damage rises over all ten score deciles (0.29 -> 0.43), and removing massive tokens changes rho by < 0.01 (notebook 24).
- Extra seeds: ours seeds 3 and 4 beat random_mix (+0.8, +3.4).
- Alpha ablation: alpha = 0.3 is stable (0.300-0.320) but still ~4 points below random_mix; the weight is not the lever. Both pure criteria (alpha 0 and 1) tie random_mix.

## Statistics (notebooks 26, 27)

Two tests: questions bootstrap (seed-averaged, as in earlier notebooks) and seeds + questions bootstrap (also resamples seeds; stricter).

| Comparison (0.5B 4-bit) | diff (pts) | p, questions | p, seeds + questions |
|---|---|---|---|
| ours - random_mix, GSM8K (5 seeds) | -4.0 | < 0.001 | 0.28 |
| ours - random_mix, GSM8K, without seed 0 (sensitivity only) | -0.6 | 0.63 | 0.83 |
| ours - random_mix, ARC (5 seeds) | -2.0 | < 0.001 | < 0.001 |
| ours alpha 0.3 - random_mix, GSM8K | -4.0 | < 0.001 | 0.05 |
| random_mix - random_c4, GSM8K | +12.7 | < 0.001 | < 0.001 |

| Comparison (0.5B 3-bit) | diff (pts) | p, questions | p, seeds + questions |
|---|---|---|---|
| ours - random_mix, GSM8K | -1.1 | 0.13 | 0.28 |
| random_mix - random_c4, GSM8K | +2.9 | < 0.001 | 0.002 |

## Reading

1. At 0.5B, 3-bit GPTQ collapses the model; calibration choice cannot rescue it.
2. At 0.5B 4-bit, adding math helps strongly (+12.7 GSM8K); selection within the fixed math share gives no gain. ours is not significantly different from random_mix on GSM8K once seed variation is counted, but costs ~2 ARC points.
3. The large seed-0 drop is a format change of the quantized model, which also occurs with random C4 calibration.
4. The fragility score itself still works at 0.5B (rho 0.56, monotone damage), so the lack of gain is not a broken predictor.
