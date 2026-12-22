# GLM-5.4 in creative writing · December 22, 2026

GLM-5.4 (max) scored **2.088**. GLM-5.3 (max) scored **2.342** in the same fit. Across 100 matched pairs against 23 opponents, GLM-5.4 won 48, tied 8 and lost 44. The judges returned 600 usable judgments out of 600.

## Scores for the latest additions

| Writer | Thurstone score | 95% bootstrap interval | Matched pairs | Wins | Ties | Losses |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Claude Opus 5.6 (high)** | 4.539 | 4.414–4.644 | 163 | 153 | 5 | 5 |
| **Claude Sonnet 5.6 (high)** | 3.678 | 3.544–3.819 | 120 | 89 | 13 | 18 |
| **GLM-5.4 (max)** | 2.088 | 1.929–2.247 | 100 | 48 | 8 | 44 |
| **Mistral 5 Flash (high)** | 1.353 | 1.103–1.605 | 50 | 25 | 3 | 22 |
| **Step 5 (high)¹** | 1.185 | 0.988–1.382 | 50 | 23 | 5 | 22 |
| **MiniMax M4 (high)** | 1.024 | 0.804–1.240 | 50 | 20 | 5 | 25 |

Each row counts that writer’s own matchups. The fit counts each story pair once. The [complete matchup table](matchups.csv) includes all six writers. A mean signed margin within ±0.5 counts as a tie. See the coverage notes below for incomplete story sets.

## Direct comparisons

GLM-5.4 lost all 30 pairs against Opus 5.6, GPT-6.3 Astra, Sonnet 5.6, Fable 5.2 and Qwen 4 Max. It faced GLM-5.3 on 20 prompts. Across the other 50 pairs it won 43, tied 4 and lost 3. Some opponents appear on just two prompts, so individual results warrant caution. All results below are from GLM-5.4’s perspective.

| Opponent | Matched pairs | Wins | Ties | Losses | Judgments |
| --- | ---: | ---: | ---: | ---: | ---: |
| GLM-5.3 (max) | 20 | 5 | 4 | 11 | 120 / 120 |
| Claude Fable 5.2 (high) | 6 | 0 | 0 | 6 | 36 / 36 |
| Claude Opus 5.6 (high) | 6 | 0 | 0 | 6 | 36 / 36 |
| Claude Sonnet 5.6 (high) | 6 | 0 | 0 | 6 | 36 / 36 |
| GPT-6.3 Astra (high) | 6 | 0 | 0 | 6 | 36 / 36 |
| Qwen 4 Max (high)⁂ | 6 | 0 | 0 | 6 | 36 / 36 |
| Tencent Hy4 (high) | 5 | 4 | 0 | 1 | 30 / 30 |
| Kimi K3.1 Pro (high) | 5 | 2 | 2 | 1 | 30 / 30 |
| Gemini 4 Carbon (high) | 4 | 4 | 0 | 0 | 24 / 24 |
| MiniMax M4 (high) | 4 | 4 | 0 | 0 | 24 / 24 |
| Mistral 5 Flash (high) | 4 | 3 | 0 | 1 | 24 / 24 |
| Muse Wonder (high) | 4 | 2 | 2 | 0 | 24 / 24 |
| Step 5 (high)¹ | 4 | 4 | 0 | 0 | 24 / 24 |
| DeepSeek V4 Pro (high) | 2 | 2 | 0 | 0 | 12 / 12 |
| DeepSeek V4.1 Flash 1214 (high) | 2 | 2 | 0 | 0 | 12 / 12 |
| Baidu Ernie 5.1 | 2 | 2 | 0 | 0 | 12 / 12 |
| Gemini 3.8 Flash (high) | 2 | 2 | 0 | 0 | 12 / 12 |
| Gemma 4 31B Reasoning | 2 | 2 | 0 | 0 | 12 / 12 |
| GPT-OSS-120B | 2 | 2 | 0 | 0 | 12 / 12 |
| Grok 4.7 (high) | 2 | 2 | 0 | 0 | 12 / 12 |
| Xiaomi MiMo V2.6 Pro (thinking)※ | 2 | 2 | 0 | 0 | 12 / 12 |
| Muse Spark 1.3 (high) | 2 | 2 | 0 | 0 | 12 / 12 |
| ByteDance Seed2.1 Pro | 2 | 2 | 0 | 0 | 12 / 12 |

## GLM-5.4 and GLM-5.3

The [qualitative study](../../reports/pair_analysis/glm-5.4-max__vs__glm-5.3__comparator_v2_eval_v6_glm54_20261221_n100_cap3__subjective_v5_habits_range_evidence16_compact.md) covers all [20 matched prompts](../../data/pair_analysis/glm-5.4-max__vs__glm-5.3__comparator_v2_eval_v6_glm54_20261221_n100_cap3__subjective_v5_habits_range_evidence16_compact.csv). Ten pairs received a second independent reading. Across individual judgments GLM-5.4 won 22 of 60 when presented first and 26 of 60 when presented second.

Three quotations in two of the readings differed from the stories in punctuation or capitalization. We shortened them to exact excerpts and verified them against the stories. The readers’ interpretations and all scores are unchanged.

Mara or Maren appeared in **132 of GLM-5.4’s 400 stories**, up from 106 for GLM-5.3. Neither name appeared in the prompts. “For the first time” appeared in 57 stories by GLM-5.4 and 64 by GLM-5.3.

The [name candidates](names.csv) and [repeated phrases](phrases.csv) cover 800 stories across both versions. Each term counts once per story. Names are automatically detected and can include places and other capitalized words. The briefs column counts prompts containing the name. Phrases span four to eight words within a sentence. We exclude wording supplied by the story’s own brief and compare the leading recurring phrases from either model.

## Data and method

The [ratings](ratings.csv) cover 75 writers, 1,352 direct model pairings, 22,100 matched story pairs and 144,028 judgments. The joint fit retains all [earlier evidence](../writing_dec21_expansion_20261221/README.md). For each new pair, three judges from different families read both orders. Neither writer’s family can judge that pair. We average each evaluator’s orders before combining the votes. Thurstone scores include an adjustment for presentation order. The intervals use 300 bootstrap draws over stories and evaluators and reflect the comparisons available.

[GLM coverage](glm54_coverage.csv) · [Recent matchup coverage](matchup_coverage.csv) · [Direct margins](pair_stats.csv) · [Story pairs](pair_story.csv) · [Evaluator agreement](evaluator_agreement.csv) · [Panel overlap](panel_bridges.csv) · [Story lengths](word_count_summary.csv)

## All writer scores

| Rank | Model | Comparison score | Estimated win chance | 95% bootstrap interval |
| ---: | --- | ---: | ---: | --- |
| 1 | **Claude Opus 5.6 (high)** | 4.539 | 97% | 4.414 to 4.644 |
| 2 | GPT-6.3 Astra (high) | 4.090 | 95% | 4.014 to 4.175 |
| 3 | GPT-6.2 Astra (high) | 4.035 | 94% | 3.954 to 4.125 |
| 4 | **Claude Sonnet 5.6 (high)** | 3.678 | 92% | 3.544 to 3.819 |
| 5 | Claude Fable 5.2 (high) | 3.302 | 89% | 3.235 to 3.371 |
| 6 | Qwen 4 Max (high)⁂ | 3.267 | 89% | 3.196 to 3.343 |
| 7 | Claude Fable 5.1 (high) | 3.246 | 89% | 3.171 to 3.323 |
| 8 | Claude Opus 5 (xhigh) | 3.182 | 88% | 3.127 to 3.246 |
| 9 | Claude Opus 5.5 (high) | 3.030 | 87% | 2.965 to 3.093 |
| 10 | GPT-6 Astra (high) | 2.890 | 86% | 2.832 to 2.955 |
| 11 | Claude Opus 5 (high) | 2.781 | 85% | 2.671 to 2.879 |
| 12 | GLM-5.3 (max) | 2.342 | 80% | 2.271 to 2.408 |
| 13 | Claude Fable 5 (high)§ | 2.330 | 80% | 2.257 to 2.395 |
| 14 | Kimi K3.1 Pro (high) | 2.089 | 78% | 2.014 to 2.161 |
| 15 | **GLM-5.4 (max)** | 2.088 | 78% | 1.929 to 2.247 |
| 16 | GPT-5.6 Sol (xhigh) | 1.944 | 76% | 1.855 to 2.027 |
| 17 | GPT-5.5 (xhigh) | 1.914 | 76% | 1.840 to 1.991 |
| 18 | Kimi K3 | 1.846 | 75% | 1.769 to 1.911 |
| 19 | Tencent Hy4 (high) | 1.782 | 74% | 1.704 to 1.854 |
| 20 | GPT-5.6 Sol (high) | 1.755 | 74% | 1.680 to 1.824 |
| 21 | GPT-5.4 (medium) | 1.435 | 70% | 1.299 to 1.554 |
| 22 | GPT-5.4 (xhigh) | 1.429 | 70% | 1.328 to 1.536 |
| 23 | Gemini 4 Carbon (high) | 1.353 | 69% | 1.275 to 1.434 |
| 24 | **Mistral 5 Flash (high)** | 1.353 | 69% | 1.103 to 1.605 |
| 25 | Muse Wonder (high) | 1.341 | 68% | 1.272 to 1.412 |
| 26 | Claude Opus 4.7 (high)† | 1.240 | 67% | 1.145 to 1.338 |
| 27 | **Step 5 (high)¹** | 1.185 | 66% | 0.988 to 1.382 |
| 28 | Claude Sonnet 4.6 Thinking 16K | 1.129 | 66% | 1.025 to 1.233 |
| 29 | **MiniMax M4 (high)** | 1.024 | 64% | 0.804 to 1.240 |
| 30 | Xiaomi MiMo V2.6 Pro (thinking)※ | 0.936 | 63% | 0.830 to 1.023 |
| 31 | Claude Opus 4.6 Thinking 16K | 0.596 | 58% | 0.409 to 0.772 |
| 32 | Claude Opus 4.8 (xhigh) | 0.246 | 53% | 0.147 to 0.350 |
| 33 | Muse Spark 1.1 (high) | 0.242 | 53% | 0.125 to 0.336 |
| 34 | Gemini 4 Argon (high) | 0.231 | 53% | 0.142 to 0.326 |
| 35 | Muse Spark 1.3 (high) | -0.024 | 50% | -0.100 to 0.049 |
| 36 | GLM-5.2 (max) | -0.073 | 49% | -0.158 to 0.022 |
| 37 | DeepSeek V4 Pro (high) | -0.113 | 48% | -0.202 to -0.033 |
| 38 | Grok 4.7 (high) | -0.194 | 47% | -0.337 to -0.042 |
| 39 | GPT-5.2 (medium) | -0.201 | 47% | -0.334 to -0.031 |
| 40 | Claude Opus 4.8 (high)‡ | -0.267 | 46% | -0.381 to -0.164 |
| 41 | Step 5 Preview (high) | -0.423 | 44% | -0.529 to -0.328 |
| 42 | Gemini 3.8 Flash (high) | -0.429 | 44% | -0.510 to -0.343 |
| 43 | Qwen 3.8 Max¶ | -0.434 | 44% | -0.525 to -0.331 |
| 44 | Kimi K2.6 | -0.446 | 43% | -0.563 to -0.342 |
| 45 | Muse Spark 1.2 (high) | -0.587 | 41% | -0.689 to -0.476 |
| 46 | MiniMax-M3 | -0.650 | 41% | -0.753 to -0.560 |
| 47 | DeepSeek V4.1 Flash 1214 (high) | -0.713 | 40% | -0.818 to -0.616 |
| 48 | Mistral Medium 3.1 | -0.916 | 37% | -1.077 to -0.790 |
| 49 | ByteDance Seed2.1 Pro | -0.933 | 37% | -1.029 to -0.832 |
| 50 | DeepSeek V4.1 Flash (high) | -1.054 | 35% | -1.159 to -0.969 |
| 51 | DeepSeek V4 Pro Preview | -1.070 | 35% | -1.189 to -0.963 |
| 52 | Xiaomi MiMo V2.5 Pro | -1.213 | 33% | -1.338 to -1.094 |
| 53 | Qwen 3 Max Preview | -1.215 | 33% | -1.389 to -1.045 |
| 54 | Qwen3.8-27B^ | -1.224 | 33% | -1.345 to -1.109 |
| 55 | Gemini 3.7 Flash (high) | -1.251 | 32% | -1.360 to -1.137 |
| 56 | Qwen 3.6 Max Preview | -1.462 | 29% | -1.584 to -1.350 |
| 57 | GLM-5.1 | -1.557 | 28% | -1.717 to -1.363 |
| 58 | Kimi K2.5 Thinking | -1.614 | 27% | -1.755 to -1.458 |
| 59 | Xiaomi MiMo V2 Pro | -1.744 | 26% | -1.998 to -1.506 |
| 60 | Baidu Ernie 5.1 | -1.760 | 26% | -1.886 to -1.629 |
| 61 | Mistral Large 4 (high) | -2.154 | 21% | -2.252 to -2.063 |
| 62 | Gemma 4 31B Reasoning | -2.302 | 19% | -2.379 to -2.220 |
| 63 | Mistral Large 3 | -2.303 | 19% | -2.429 to -2.168 |
| 64 | ByteDance Seed2.0 Pro | -2.436 | 18% | -2.534 to -2.334 |
| 65 | Gemini 3.5 Flash | -2.508 | 17% | -2.605 to -2.410 |
| 66 | Gemini 3.1 Pro Preview | -2.690 | 15% | -2.791 to -2.589 |
| 67 | Qwen 3.6 Plus | -2.809 | 14% | -2.963 to -2.611 |
| 68 | Mistral Medium 3.5 | -2.935 | 13% | -3.040 to -2.830 |
| 69 | Qwen 3.7 Max | -3.185 | 11% | -3.314 to -3.056 |
| 70 | DeepSeek V3.2 | -3.393 | 10% | -3.648 to -3.146 |
| 71 | Grok 4.6 (high) | -3.426 | 10% | -3.594 to -3.270 |
| 72 | GPT-OSS-120B | -3.510 | 9% | -3.589 to -3.433 |
| 73 | MiniMax-M2.7 | -4.281 | 5% | -4.426 to -4.146 |
| 74 | Grok 4.3 | -4.771 | 3% | -4.970 to -4.591 |
| 75 | Grok 4.5 (high) | -5.604 | 1% | -5.703 to -5.513 |

### Coverage Note

- † Claude Opus 4.7: 347 of 400 stories completed.
- ‡ Claude Opus 4.8 high: 399 of 400 stories completed.
- § Claude Fable 5 high: 395 of 400 stories completed.
- ¶ Qwen 3.8 Max: 398 of 400 stories completed. 20 of these required refusal retries (1 retry round).
- ^ Qwen3.8-27B: 389 of 400 stories completed. 46 of these required refusal retries (1 retry round).
- ※ MiMo V2.6 Pro: 375 of 400 stories completed.
- ⁂ Qwen 4 Max (high): 397 of 400 stories completed.
- ¹ Step 5 (high): 398 of 400 stories completed.

Only completed stories were compared.
