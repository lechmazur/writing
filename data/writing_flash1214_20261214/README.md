# Combined-panel comparison data

[Ratings and 95% bootstrap intervals](ratings.csv) · [Direct margins](pair_stats.csv) · [Unique story pairs](pair_story.csv) · [Evaluator agreement](evaluator_agreement.csv) · [Panel bridges](panel_bridges.csv) · [Story lengths](word_count_summary.csv)

This is a pooled observed-panel fit, using the same Thurstone estimator, side-bias correction and 300 story/evaluator bootstrap draws (seed 12345) as the pre-migration publication. Every accepted historical and current-panel judgment remains in the source ledger. Compatible source scopes are collapsed before fitting: one vote per distinct evaluator/story and one fit row per matched story pair. Grader versions are distinct; repeated source scopes do not confer extra votes.

Bootstrap intervals describe the pooled observed comparison set; they do not provide worst-case bounds for unavailable judgments or incomplete generations. The shaded chart strips restore the earlier density rendering derived from bootstrap interval widths.

[Previous calibrated-v4 analysis](../writing_v4_opus50/README.md) remains a separate snapshot with a different target and uncertainty method. Its wide bounded intervals are not reused as pooled bootstrap intervals.

The tables cover 69 writers, 1,219 direct model pairings, 21,629 distinct story pairs, and 141,204 judgments. All rated writers retain their overall ranks.

| Rank | Model | Comparison score | Estimated win chance | 95% bootstrap interval |
| ---: | --- | ---: | ---: | --- |
| 1 | GPT-6.3 Astra (high) | 4.264 | 96% | 4.178 to 4.351 |
| 2 | GPT-6.2 Astra (high) | 4.230 | 95% | 4.154 to 4.300 |
| 3 | Claude Fable 5.2 (high) | 3.488 | 91% | 3.414 to 3.563 |
| 4 | Qwen 4 Max (high)⁂ | 3.459 | 91% | 3.390 to 3.529 |
| 5 | Claude Fable 5.1 (high) | 3.452 | 91% | 3.378 to 3.533 |
| 6 | Claude Opus 5 (xhigh) | 3.386 | 90% | 3.326 to 3.438 |
| 7 | Claude Opus 5.5 (high) | 3.272 | 89% | 3.205 to 3.346 |
| 8 | GPT-6 Astra (high) | 3.097 | 88% | 3.032 to 3.157 |
| 9 | Claude Opus 5 (high) | 2.990 | 87% | 2.879 to 3.089 |
| 10 | GLM-5.3 (max) | 2.539 | 83% | 2.470 to 2.613 |
| 11 | Claude Fable 5 (high)§ | 2.531 | 83% | 2.464 to 2.596 |
| 12 | Kimi K3.1 Pro (high) | 2.299 | 80% | 2.224 to 2.378 |
| 13 | GPT-5.6 Sol (xhigh) | 2.144 | 79% | 2.061 to 2.220 |
| 14 | GPT-5.5 (xhigh) | 2.114 | 78% | 2.042 to 2.175 |
| 15 | Kimi K3 | 2.048 | 77% | 1.977 to 2.113 |
| 16 | Tencent Hy4 (high) | 1.977 | 77% | 1.897 to 2.054 |
| 17 | GPT-5.6 Sol (high) | 1.955 | 76% | 1.872 to 2.044 |
| 18 | GPT-5.4 (medium) | 1.636 | 73% | 1.523 to 1.764 |
| 19 | GPT-5.4 (xhigh) | 1.630 | 73% | 1.517 to 1.736 |
| 20 | Gemini 4 Carbon (high) | 1.571 | 72% | 1.493 to 1.650 |
| 21 | Muse Wonder (high) | 1.554 | 72% | 1.482 to 1.627 |
| 22 | Claude Opus 4.7 (high)† | 1.441 | 70% | 1.349 to 1.548 |
| 23 | Claude Sonnet 4.6 Thinking 16K | 1.330 | 69% | 1.232 to 1.422 |
| 24 | Xiaomi MiMo V2.6 Pro (thinking)※ | 1.146 | 66% | 1.042 to 1.250 |
| 25 | Claude Opus 4.6 Thinking 16K | 0.797 | 62% | 0.637 to 0.974 |
| 26 | Claude Opus 4.8 (xhigh) | 0.445 | 57% | 0.339 to 0.543 |
| 27 | Muse Spark 1.1 (high) | 0.441 | 57% | 0.332 to 0.534 |
| 28 | Gemini 4 Argon (high) | 0.430 | 57% | 0.343 to 0.527 |
| 29 | Muse Spark 1.3 (high) | 0.181 | 53% | 0.107 to 0.259 |
| 30 | GLM-5.2 (max) | 0.127 | 52% | 0.041 to 0.219 |
| 31 | DeepSeek V4 Pro (high) | 0.093 | 52% | 0.015 to 0.172 |
| 32 | Grok 4.7 (high) | 0.013 | 51% | -0.145 to 0.177 |
| 33 | GPT-5.2 (medium) | 0.000 | 50% | -0.145 to 0.183 |
| 34 | Claude Opus 4.8 (high)‡ | -0.068 | 49% | -0.169 to 0.030 |
| 35 | Step 5 Preview (high) | -0.222 | 47% | -0.332 to -0.134 |
| 36 | Gemini 3.8 Flash (high) | -0.222 | 47% | -0.330 to -0.119 |
| 37 | Qwen 3.8 Max¶ | -0.231 | 47% | -0.334 to -0.125 |
| 38 | Kimi K2.6 | -0.245 | 47% | -0.357 to -0.138 |
| 39 | Muse Spark 1.2 (high) | -0.386 | 45% | -0.505 to -0.276 |
| 40 | MiniMax-M3 | -0.450 | 44% | -0.552 to -0.349 |
| 41 | **DeepSeek V4.1 Flash 1214 (high)** | -0.507 | 43% | -0.622 to -0.403 |
| 42 | Mistral Medium 3.1 | -0.716 | 40% | -0.851 to -0.578 |
| 43 | ByteDance Seed2.1 Pro | -0.732 | 39% | -0.835 to -0.633 |
| 44 | DeepSeek V4.1 Flash (high) | -0.858 | 38% | -0.940 to -0.745 |
| 45 | DeepSeek V4 Pro Preview | -0.869 | 37% | -0.974 to -0.756 |
| 46 | Xiaomi MiMo V2.5 Pro | -1.011 | 35% | -1.141 to -0.874 |
| 47 | Qwen 3 Max Preview | -1.014 | 35% | -1.188 to -0.845 |
| 48 | Qwen3.8-27B^ | -1.030 | 35% | -1.130 to -0.911 |
| 49 | Gemini 3.7 Flash (high) | -1.050 | 35% | -1.162 to -0.924 |
| 50 | Qwen 3.6 Max Preview | -1.261 | 32% | -1.384 to -1.137 |
| 51 | GLM-5.1 | -1.356 | 31% | -1.524 to -1.172 |
| 52 | Kimi K2.5 Thinking | -1.413 | 30% | -1.565 to -1.246 |
| 53 | Xiaomi MiMo V2 Pro | -1.543 | 28% | -1.764 to -1.330 |
| 54 | Baidu Ernie 5.1 | -1.554 | 28% | -1.674 to -1.438 |
| 55 | Mistral Large 4 (high) | -1.956 | 23% | -2.043 to -1.872 |
| 56 | Mistral Large 3 | -2.102 | 21% | -2.235 to -1.992 |
| 57 | Gemma 4 31B Reasoning | -2.114 | 21% | -2.186 to -2.045 |
| 58 | ByteDance Seed2.0 Pro | -2.235 | 20% | -2.340 to -2.129 |
| 59 | Gemini 3.5 Flash | -2.308 | 19% | -2.389 to -2.222 |
| 60 | Gemini 3.1 Pro Preview | -2.495 | 17% | -2.603 to -2.401 |
| 61 | Qwen 3.6 Plus | -2.608 | 16% | -2.789 to -2.420 |
| 62 | Mistral Medium 3.5 | -2.740 | 14% | -2.834 to -2.632 |
| 63 | Qwen 3.7 Max | -2.985 | 12% | -3.097 to -2.865 |
| 64 | DeepSeek V3.2 | -3.192 | 11% | -3.415 to -2.914 |
| 65 | Grok 4.6 (high) | -3.225 | 10% | -3.379 to -3.062 |
| 66 | GPT-OSS-120B | -3.330 | 10% | -3.417 to -3.238 |
| 67 | MiniMax-M2.7 | -4.080 | 5% | -4.212 to -3.944 |
| 68 | Grok 4.3 | -4.570 | 3% | -4.725 to -4.398 |
| 69 | Grok 4.5 (high) | -5.404 | 1% | -5.491 to -5.309 |

### Coverage Note

- † Claude Opus 4.7: 347 of 400 stories completed.
- ‡ Claude Opus 4.8 high: 399 of 400 stories completed.
- § Claude Fable 5 high: 395 of 400 stories completed.
- ¶ Qwen 3.8 Max: 398 of 400 stories completed. 20 of these required refusal retries (1 retry round).
- ^ Qwen3.8-27B: 389 of 400 stories completed. 46 of these required refusal retries (1 retry round).
- ※ MiMo V2.6 Pro: 375 of 400 stories completed.
- ⁂ Qwen 4 Max (high): 397 of 400 stories completed.

Only completed stories were compared.
