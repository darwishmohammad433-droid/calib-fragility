# Stage 0: baselines

Qwen2.5-1.5B-Instruct, 3-bit weights, group 128, asymmetric. Calibration for GPTQ: 128 random C4 segments of
2,048 tokens (shard 00000, seed 0; first documents 220500, 212302, 106536, 286906, 174344).

| Model | Notebook | WikiText-2 PPL | ARC-Easy | GSM8K (500) | GSM8K truncated | GSM8K vs FP16 |
|---|---|---|---|---|---|---|
| FP16 | 01 | 9.649 | 0.7689 | 0.728 | 4 | 100% |
| RTN 3-bit | 02 | 25.394 | 0.5661 | 0.022 | 370 | 3% |
| GPTQModel 3-bit | 02 | 13.104 | 0.6869 | 0.152 | 48 | 21% |
| Our GPTQ 3-bit | 03 | 13.053 | 0.6570 | 0.192 | 34 | 26% |

## Our GPTQ vs GPTQModel

GPTQModel 7.6.0 defaults used as reference: desc_act (act-order) on, asymmetric, true-sequential,
damp_percent 0.05, damp_auto_increment 0.01, no MSE search, no static groups.

Our implementation (notebook 03): act-order, true-sequential (q/k/v, then o, then gate/up, then down), asymmetric
min-max quantizer with one scale and zero point per row and group of 128 columns, block size 128, dampening
5% of the mean Hessian diagonal (raised automatically if the Cholesky factorisation fails). Perplexity differs by
0.05. The ARC-Easy and GSM8K differences (-3 and +4 points) go in opposite directions and are each about two
standard errors, as expected for two separately built 3-bit models (our model stores dequantized fp16 weights,
the library runs a packed integer kernel).

### What had to be fixed to match the library

1. Plain GPTQ (natural column order, all linear layers of a block calibrated at once) left the error of the most
   important input channels poorly compensated. Fix: act-order and true-sequential quantization.
2. Hessian dampening of 1% of the mean diagonal (the value in the original paper) was too small for 128 samples:
   the inverse Hessian amplified noise and the error compensation over-corrected the remaining weights.
   Fix: 5%, as in GPTQModel. This alone cut truncated GSM8K answers from 356 to 34.

## Notes

- Truncated = the answer reached the 768-token limit without finishing. It is a symptom of quantization damage
  (repetition loops), not of the evaluation: FP16 has 4.
- 768 tokens is enough for a healthy model (a GSM8K solution needs about 200 to 400 tokens) and keeps every run
  within the GPU budget; every strategy gets the same budget.
- With 500 GSM8K questions one standard error is about 1.7 points; differences of about 4 points or more are
  detectable.
