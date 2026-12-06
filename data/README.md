# Calibration data

- `pool_meta.json`: the 2,000-segment candidate pool, in pool order. C4 entries give the document index in `en/c4-train.00001-of-01024.json.gz` and the token offset of the 2,048-token window (Qwen2.5 tokenizer); GSM8K entries list the training-problem indices packed into the segment.
- `calibration_sets/`: the pool indices chosen by each strategy and draw (`ours` is FragCov). Random C4 is drawn at run time from shard 00000 with the given seed.

| File | Contents |
| --- | --- |
| qwen2.5-1.5b_draws0-2.json | 1.5B, six strategies, draws 0-2 (also used for 1.5B 4-bit) |
| qwen2.5-1.5b_draws3-4.json | 1.5B, FragCov and random mix, draws 3-4 |
| qwen2.5-1.5b_alpha_ablation.json | 1.5B, FragCov with alpha 0.3 and 0.9 |
| qwen2.5-3b_draws0-2.json | 3B, six strategies, draws 0-2 |
| qwen2.5-0.5b_draws0-2.json | 0.5B, six strategies, draws 0-2 (3-bit and 4-bit) |
| qwen2.5-0.5b_draws3-4_and_alpha0.3.json | 0.5B, FragCov and random mix draws 3-4, FragCov alpha 0.3 |
