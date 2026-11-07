# Stage 1: calibration strategies (notebook 07)

Qwen2.5-1.5B-Instruct, GPTQ 3-bit, group 128, 128 calibration samples x 2048 tokens.
Mix strategies use 96 C4 + 32 math (GSM8K train); random C4 uses 128 C4 samples.
3 seeds per strategy. Evaluation: WikiText-2 perplexity, ARC-Easy (0-shot), GSM8K (500 fixed test questions, 768 new tokens).
Random C4 seed 0 comes from notebook 03 (same code and data).

FP16 reference: PPL 9.649, ARC-Easy 0.769, GSM8K 0.728.

## Mean ± sd over 3 seeds

| Strategy | WikiText-2 PPL | ARC-Easy | GSM8K | GSM8K truncated |
|---|---|---|---|---|
| random C4 (default) | 13.25 ± 0.17 | 0.656 ± 0.041 | 0.172 ± 0.030 | 28 |
| random mix | 13.72 ± 0.24 | 0.689 ± 0.018 | 0.411 ± 0.008 | 34 |
| filter fragile | 14.02 ± 0.30 | 0.695 ± 0.007 | 0.444 ± 0.013 | 7 |
| coverage only | 13.49 ± 0.15 | 0.712 ± 0.004 | 0.412 ± 0.039 | 4 |
| fragility only | 13.32 ± 0.03 | 0.681 ± 0.025 | 0.421 ± 0.019 | 7 |
| ours (alpha = 0.6) | 13.13 ± 0.15 | 0.676 ± 0.003 | 0.457 ± 0.036 | 10 |

## All runs

| Strategy | Seed | PPL | ARC-Easy | GSM8K | Truncated |
|---|---|---|---|---|---|
| random c4 | 0 | 13.053 | 0.6570 | 0.192 | 34 |
| random c4 | 1 | 13.362 | 0.6961 | 0.138 | 32 |
| random c4 | 2 | 13.329 | 0.6145 | 0.186 | 18 |
| random mix | 0 | 13.950 | 0.7058 | 0.414 | 77 |
| random mix | 1 | 13.745 | 0.6705 | 0.402 | 16 |
| random mix | 2 | 13.467 | 0.6902 | 0.418 | 9 |
| filter fragile | 0 | 14.295 | 0.6877 | 0.430 | 6 |
| filter fragile | 1 | 13.703 | 0.6940 | 0.448 | 2 |
| filter fragile | 2 | 14.073 | 0.7020 | 0.454 | 14 |
| coverage only | 0 | 13.420 | 0.7088 | 0.368 | 1 |
| coverage only | 1 | 13.387 | 0.7163 | 0.440 | 2 |
| coverage only | 2 | 13.656 | 0.7121 | 0.428 | 10 |
| fragility only | 0 | 13.294 | 0.7041 | 0.400 | 6 |
| fragility only | 1 | 13.314 | 0.6553 | 0.428 | 5 |
| fragility only | 2 | 13.348 | 0.6839 | 0.436 | 9 |
| ours | 0 | 13.227 | 0.6793 | 0.498 | 12 |
| ours | 1 | 13.211 | 0.6738 | 0.438 | 15 |
| ours | 2 | 12.964 | 0.6755 | 0.434 | 2 |

## Findings

1. The calibration domain is the largest effect: random C4 to random mix raises GSM8K by about 24 points (0.17 to 0.41) and ARC by about 3 points, for about +0.5 perplexity.
2. Ours has the best perplexity (13.13, lower than random C4) and the best GSM8K (+4.5 points over random mix).
3. Trade-off on ARC: ours is about 1 point below random mix; coverage only is the best on ARC.
4. Filtering fragile samples also helps GSM8K (+3.3 points) but gives the worst perplexity.
5. Strategies that use the scores reduce looping answers (4-10 truncated per 500 questions, against 28-34 for random selection).

Pending: paired bootstrap on per-question GSM8K and ARC scores; alpha ablation (0.3, 0.9).
