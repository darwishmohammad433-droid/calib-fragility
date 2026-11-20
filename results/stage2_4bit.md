# Stage 2: 4-bit (notebook 11)

Same calibration sets, seeds, alpha (0.6), GPTQ settings and evaluation as stage 1, but 4 bits (group 128). 18 runs, mean ± sd over 3 seeds.
FP16 reference: PPL 9.649, ARC-Easy 0.769, GSM8K 0.728.

| Strategy | WikiText-2 PPL | ARC-Easy | GSM8K | GSM8K per seed (0 / 1 / 2) | Truncated (3 seeds) |
|---|---|---|---|---|---|
| random C4 | 10.13 ± 0.04 | 0.742 ± 0.003 | 0.616 ± 0.026 | 0.612 / 0.644 / 0.592 | 10 |
| random mix | 10.17 ± 0.01 | 0.754 ± 0.004 | 0.663 ± 0.011 | 0.674 / 0.652 / 0.662 | 14 |
| filter fragile | 10.18 ± 0.01 | 0.744 ± 0.013 | 0.656 ± 0.004 | 0.652 / 0.656 / 0.660 | 10 |
| coverage only | 10.17 ± 0.02 | 0.748 ± 0.003 | 0.635 ± 0.011 | 0.634 / 0.646 / 0.624 | 12 |
| fragility only | 10.17 ± 0.02 | 0.743 ± 0.007 | 0.641 ± 0.002 | 0.638 / 0.642 / 0.642 | 7 |
| ours | 10.20 ± 0.02 | 0.744 ± 0.001 | 0.651 ± 0.009 | 0.656 / 0.656 / 0.640 | 8 |

## Paired bootstrap (10,000 resamples over questions, seeds averaged)

| Comparison | GSM8K diff [95% CI], p | ARC diff, p |
|---|---|---|
| random mix − random C4 | +4.7 [1.9, 7.5], p = 0.001 | +1.2, p = 0.002 |
| ours − random mix | −1.2 [−4.0, 1.5], p = 0.39 | −0.9, p = 0.009 |
| filter fragile − random mix | −0.7, p = 0.61 | −0.9, p = 0.002 |
| coverage only − random mix | −2.8, p = 0.04 | −0.6, p = 0.10 |
| fragility only − random mix | −2.2, p = 0.11 | −1.0, p = 0.003 |
| ours − random C4 | +3.5, p = 0.01 | +0.2, p = 0.56 |

## Findings

1. 4-bit damages much less than 3-bit: +0.5 PPL over FP16 (3-bit: +3.4), GSM8K 0.62 to 0.66 (3-bit: 0.17 to 0.46).
2. The domain effect survives but shrinks: math in the calibration set gives +4.7 GSM8K (3-bit: +24).
3. Score-based selection does not help at 4-bit: ours vs random mix −1.2 (n.s.); no score-based strategy beats random mix.
4. Together with stage 1: fragility-aware selection pays off when quantization is severe (3-bit: +4.5, p = 0.004) and fades when it is mild (4-bit).
