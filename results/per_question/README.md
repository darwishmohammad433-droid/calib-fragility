# Per-question results

Raw per-question outputs of every quantized run used in the paper, collected from the run notebooks (07, 09, 11, 12-14, 16-18, 20, 21, 25, 28; notebook 03 for the implementation check).

- `gsm8k_per_question.csv`: one row per run and GSM8K test question (500 fixed questions). Columns: model, bits, run (strategy, draw and bit-width, e.g. `ours_seed0_3bit`; `ours` is FragCov, `ours_a0.3`/`ours_a03` and `ours_a0.9` are the alpha ablation), question_id (index into the GSM8K test split), pred (extracted answer), gold, correct (1/0), truncated (1 if the answer reached 768 new tokens).
- `arc_easy_per_question.csv`: ARC-Easy test (2,376 questions), one column per run, 1 if correct.

The paired bootstrap tests in the paper are computed from these files.
