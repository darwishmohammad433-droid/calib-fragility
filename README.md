# calib-fragility

**Beyond Random C4: Fragility, Coverage and Domain in GPTQ Calibration Data** (COE549 final project, Mohamed Darwish)

Post-training quantization methods such as GPTQ use a small calibration set to decide how to round the weights. The usual set is 128 random C4 segments. This project asks which calibration texts GPTQ should see, and separates two questions: the kind of text (adding math) and the choice of individual texts. Every candidate text is scored with one pass of the full-precision model, using a fragility score (the size of the largest token activations in a layer window chosen per model, which predicts how much 3-bit quantization damages the text) and outlier-channel coverage (after CoverCal; Akter et al., 2026). Chang et al. (2025) showed that per-input quantization errors can be predicted from the full-precision model; our fragility score is a different signal of this kind. The combined selection score is called **FragCov** (fragility-weighted coverage).

## Setup

| Item | Value |
| --- | --- |
| Models | Qwen2.5-0.5B-Instruct, Qwen2.5-1.5B-Instruct, Qwen2.5-3B-Instruct |
| Quantizer | Our GPTQ in PyTorch, 3-bit and 4-bit weights, group 128, asymmetric, act-order, true-sequential, damp 0.05 (matched to GPTQModel 7.6.0) |
| Calibration | 128 segments of 2,048 tokens; all strategies except random C4 use 96 C4 + 32 GSM8K-train segments |
| Candidate pool | 2,000 segments: 1,700 C4 (shard 00001) + 300 GSM8K-train; each draw uses a random 70% subset |
| Evaluation | WikiText-2 perplexity (2,048-token windows), ARC-Easy (lm-eval, zero-shot), GSM8K (fixed 500 test questions, greedy chain of thought, 768 new tokens) |
| Runs | 3 calibration draws per strategy (5 for key comparisons); paired bootstrap over questions, and a stricter bootstrap over draws and questions |
| Hardware | Kaggle, 2 x T4 |

## Strategies

| # | Strategy | Calibration set |
| --- | --- | --- |
| 1 | random C4 | 128 random C4 segments (standard recipe) |
| 2 | random mix | 96 random C4 + 32 random math |
| 3 | filter fragile | drop the 20% most fragile per source, then random 96 + 32 |
| 4 | coverage only | greedy weighted max coverage of outlier channels, per source |
| 5 | fragility only | 96 most fragile C4 + 32 most fragile math |
| 6 | FragCov (ours) | greedy score = 0.4 x coverage gain (0-1) + 0.6 x fragility rank (0-1), per source |

## Main results

GSM8K accuracy (%), mean over draws; perplexity on WikiText-2 (lower is better).

| Setting | random C4 | random mix | filter | coverage | fragility | FragCov |
| --- | --- | --- | --- | --- | --- | --- |
| 1.5B 4-bit | 61.6 | 66.3 | 65.6 | 63.5 | 64.1 | 65.1 |
| 3B 3-bit | 54.1 | 73.1 | 72.3 | 73.0 | 70.7 | 73.5 |
| 0.5B 4-bit | 22.0 | 33.6 | 34.2 | 33.9 | 33.7 | 29.6 |
| 1.5B 3-bit | 17.2 | 41.1 | 44.4 | 41.2 | 42.1 | 45.7 |
| 0.5B 3-bit | 1.7 | 4.5 | 3.9 | 4.4 | 5.5 | 3.5 |

- **Fragility predicts per-text damage** on held-out C4 text (Spearman rho 0.57 at 1.5B, 0.62 at 3B, 0.56 at 0.5B; FP16 loss as control: about 0), but not within math (rho about 0.1 to 0.21).
- **Adding math is the main effect:** random C4 to random mix raises GSM8K by 2.9 to 23.9 points.
- **Selecting texts matters much less:** within the fixed 96 + 32 mix, strategies change GSM8K by -4.0 to +4.5 points. FragCov's +4.5 at 1.5B 3-bit has p = 0.004 over questions but p = 0.074 when draws are also resampled (+3.0, p = 0.18 with 5 draws).
- **0.5B 4-bit:** one FragCov draw switched the model to a terse answer format (16.2%); the other four tie random mix. Random C4 showed the same format switch once.

Details per stage are in `results/`; per-question results are in `results/per_question/` and the calibration sets in `data/`.

## Repository layout

```
notebooks/
  01_fp16_baseline.ipynb                  FP16 reference, fixed GSM8K subset, evaluation protocol
  02_rtn_and_gptqmodel_reference.ipynb    RTN lower bound and GPTQModel as reference quantizer
  03_gptq_ours_matched.ipynb              our GPTQ implementation, matched to GPTQModel
  04_pool_detection_sanity_check.ipynb    candidate pool, fragility and outlier scores, measured 3-bit damage
  05_final_scores.ipynb                   final fragility score, outlier coverage, weight of the combined score
  06_calibration_sets.ipynb               calibration sets of the 6 strategies x 3 draws
  07_stage1_runs.ipynb                    stage 1: 1.5B 3-bit, 6 strategies x 3 draws
  08_stage1_analysis.ipynb                stage 1 paired bootstrap and truncation analysis
  09_alpha_ablation.ipynb                 alpha = 0.3 and 0.9
  11_stage2_4bit.ipynb                    stage 2: 1.5B 4-bit
  12-15_qwen3b_*.ipynb                    stage 3: 3B 3-bit (pipeline, runs, analysis)
  16-18_qwen05b_*.ipynb                   stage 4a: 0.5B 3-bit
  20-22_qwen05b_*_4bit_*.ipynb            stage 4b: 0.5B 4-bit
  23-26_qwen05b_*.ipynb                   0.5B 4-bit diagnosis, alpha 0.3, extra draws
  27_all_stages_strict_bootstrap.ipynb    stricter bootstrap over draws and questions, all stages
  28_stage1_extra_seeds.ipynb             draws 3 and 4 at 1.5B 3-bit
data/
  pool_meta.json                          source of every candidate segment (C4 document and offset, or GSM8K problems)
  calibration_sets/                       pool indices chosen by each strategy and draw, per model
results/
  per_question/                           per-question GSM8K and ARC-Easy results of every run (used by the bootstrap tests)
  stage0_baselines.md                     FP16, RTN, GPTQModel and our GPTQ
  stage1_detection_and_scores.md          pool, scores, calibration-set diagnostics
  stage1_strategies.md                    stage 1 results
  stage1_paired_analysis.md               stage 1 paired tests
  alpha_ablation.md                       alpha sweep at 1.5B 3-bit
  stage2_4bit.md                          1.5B 4-bit
  stage3_qwen3b.md                        3B 3-bit
  stage4_qwen05b.md                       0.5B 3-bit and 4-bit
```

All notebooks run on Kaggle. They read the Hugging Face token from a Kaggle secret named HF_TOKEN; no credentials are stored in this repository. Later notebooks take the saved output of earlier ones as a Kaggle input.

## References

- Akter, S., Shihab, I. F., and Sharma, A. (2026). Coverage-based calibration for post-training quantization via weighted maximum coverage over outlier channels. NeurIPS.
- Chang, T.-Y., Zhang, M., Thomason, J., and Jia, R. (2025). Why do some inputs break low-bit LLM quantization? EMNLP.
- Frantar, E., Ashkboos, S., Hoefler, T., and Alistarh, D. (2023). GPTQ: Accurate post-training quantization for generative pre-trained transformers. ICLR.
- Liu, R., Sun, Y., Zhang, M., Bai, H., Yu, X., Yu, T., Yuan, C., and Hou, L. (2025). Quantization hurts reasoning? An empirical study on quantized reasoning models. arXiv:2504.04823.
