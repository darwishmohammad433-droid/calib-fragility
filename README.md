# calib-fragility

**Keep or Filter? Fragility-aware calibration data selection for low-bit GPTQ quantization of small LLMs**
(COE548 final project, Mohamed Darwish)

Post-training quantization methods such as GPTQ use a small calibration set to decide how to round the weights.
Some inputs are *fragile*: quantization damages them far more than average, and this can be predicted from the
full-precision model before quantizing (Chang et al., 2025). This project tests whether choosing the calibration
data with that signal, combined with outlier-channel coverage (CoverCal), improves a 3-bit model, and whether
fragile inputs should be kept or filtered out.

## Setup

| Item | Value |
|---|---|
| Model | Qwen2.5-1.5B-Instruct (28 layers, hidden size 1,536) |
| Quantizer | GPTQ, 3-bit weights, group 128, asymmetric, act-order, true-sequential, damp 0.05 |
| Calibration | 128 segments of 2,048 tokens |
| Evaluation | WikiText-2 perplexity (2,048-token windows), ARC-Easy (lm-eval, zero-shot), GSM8K (fixed 500 test questions, greedy chain of thought, 768 new tokens) |
| Hardware | Kaggle, 2 x T4 |

## Repository layout

```
notebooks/
  01_fp16_baseline.ipynb                 FP16 reference, fixed GSM8K subset, evaluation protocol
  02_rtn_and_gptqmodel_reference.ipynb   RTN lower bound and the GPTQModel library as reference quantizer
  03_gptq_ours_matched.ipynb             our GPTQ implementation, matched to GPTQModel
  04_pool_detection_sanity_check.ipynb   candidate pool, fragility and outlier scores, measured 3-bit damage
  05_final_scores.ipynb                  final fragility score, outlier coverage, weight of the combined score
  06_calibration_sets.ipynb              the calibration sets of the 6 strategies x 3 seeds
results/
  stage0_baselines.md                    FP16, RTN, GPTQModel and our GPTQ
  stage1_detection_and_scores.md         sanity check, final scores, calibration-set diagnostics
```

All notebooks run on Kaggle. They read the Hugging Face token from a Kaggle secret named `HF_TOKEN`;
no credentials are stored in this repository. Notebooks 04 to 06 take the saved output of the previous
notebook as a Kaggle input.

## Results so far

### Baselines (3-bit, group 128, 128 random C4 samples, seed 0)

| Model | WikiText-2 PPL | ARC-Easy | GSM8K | GSM8K truncated |
|---|---|---|---|---|
| FP16 | 9.649 | 0.7689 | 0.728 | 4 |
| RTN 3-bit (no calibration) | 25.394 | 0.5661 | 0.022 | 370 |
| GPTQModel 3-bit (reference) | 13.104 | 0.6869 | 0.152 | 48 |
| **Our GPTQ 3-bit** | **13.053** | **0.6570** | **0.192** | **34** |

Our implementation reproduces the library (perplexity within 0.05). See `results/stage0_baselines.md`.

### Detection (notebooks 04 and 05)

- 3-bit damage depends mostly on the type of text: math (GSM8K-train) segments lose about 3.7 times more than C4 segments.
- Within C4, the fragility score predicts the damage before quantizing: Spearman rho 0.57 and 55% of the 20% most
  damaged segments caught (chance 20%), on a held-out half of the pool. The full-precision loss alone predicts nothing.
- The score does not rank math segments (they look alike to it), and it ranks math as least fragile overall.
  The calibration set is therefore split into 96 C4 + 32 math segments and every score is ranked within its source.

See `results/stage1_detection_and_scores.md`.

## Strategies (stage 1)

| # | Strategy | Calibration set |
|---|---|---|
| 1 | random C4 | 128 random C4 segments (standard recipe) |
| 2 | random mix | 96 random C4 + 32 random math |
| 3 | filter fragile | drop the 20% most fragile per source, then random 96 + 32 |
| 4 | coverage only | greedy weighted max coverage of outlier channels, per source |
| 5 | fragility only | 96 most fragile C4 + 32 most fragile math |
| 6 | ours | greedy score = 0.4 x coverage gain (0-1) + 0.6 x fragility rank (0-1), per source |

## Status

- [x] Baselines and matched GPTQ
- [x] Fragility detection and sanity check
- [x] Final scores and calibration sets
- [ ] Stage 1 runs (6 strategies x 3 seeds) and paired bootstrap tests
- [ ] Extensions: 4-bit, another Qwen size, Llama-3.2-1B, AWQ

## References

- Frantar et al., 2023. GPTQ: Accurate post-training quantization for generative pre-trained transformers. ICLR.
- Chang et al., 2025. Why do some inputs break low-bit LLM quantization? EMNLP.
- Shihab et al., 2026. Coverage-based calibration for post-training quantization (CoverCal). NeurIPS.
- Liu et al., 2025. Quantization hurts reasoning? An empirical study on quantized reasoning models. COLM.
