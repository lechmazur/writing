# Combined-panel comparison data

[Ratings and 95% bootstrap intervals](ratings.csv) · [Direct margins](pair_stats.csv) · [Unique story pairs](pair_story.csv) · [Evaluator agreement](evaluator_agreement.csv) · [Panel bridges](panel_bridges.csv) · [Story lengths](word_count_summary.csv)

This is a pooled observed-panel fit, using the same Thurstone estimator, side-bias correction and 300 story/evaluator bootstrap draws (seed 12345) as the pre-migration publication. Every accepted historical and current-panel judgment remains in the source ledger. Compatible source scopes are collapsed before fitting: one vote per distinct evaluator/story and one fit row per matched story pair. Grader versions are distinct; repeated source scopes do not confer extra votes.

Bootstrap intervals describe the pooled observed comparison set; they do not provide worst-case bounds for unavailable judgments or incomplete generations. The shaded chart strips restore the earlier density rendering derived from bootstrap interval widths.

[Previous calibrated-v4 analysis](../writing_v4_opus50/README.md) remains a separate snapshot with a different target and uncertainty method. Its wide bounded intervals are not reused as pooled bootstrap intervals.

The tables cover 68 writers, 1,193 direct model pairings, 21,109 distinct story pairs, and 138,084 judgments. All rated writers retain their overall ranks.

| Rank | Model | Comparison score | Estimated win chance | 95% bootstrap interval |
| ---: | --- | ---: | ---: | --- |
| 1 | **GPT-6.3 Astra (high)** | 4.254 | 96% | 4.170 to 4.335 |
| 2 | GPT-6.2 Astra (high) | 4.222 | 95% | 4.147 to 4.290 |
| 3 | Claude Fable 5.2 (high) | 3.477 | 91% | 3.397 to 3.568 |
| 4 | Qwen 4 Max (high)⁂ | 3.450 | 91% | 3.379 to 3.519 |
| 5 | Claude Fable 5.1 (high) | 3.439 | 91% | 3.350 to 3.517 |
| 6 | Claude Opus 5 (xhigh) | 3.380 | 90% | 3.321 to 3.429 |
| 7 | Claude Opus 5.5 (high) | 3.259 | 89% | 3.185 to 3.331 |
| 8 | GPT-6 Astra (high) | 3.088 | 88% | 3.024 to 3.150 |
| 9 | Claude Opus 5 (high) | 2.978 | 87% | 2.881 to 3.095 |
| 10 | Claude Fable 5 (high)§ | 2.526 | 82% | 2.456 to 2.598 |
| 11 | GLM-5.3 (max) | 2.510 | 82% | 2.439 to 2.576 |
| 12 | Kimi K3.1 Pro (high) | 2.276 | 80% | 2.202 to 2.360 |
| 13 | GPT-5.6 Sol (xhigh) | 2.140 | 78% | 2.062 to 2.224 |
| 14 | GPT-5.5 (xhigh) | 2.110 | 78% | 2.043 to 2.185 |
| 15 | Kimi K3 | 2.041 | 77% | 1.964 to 2.118 |
| 16 | GPT-5.6 Sol (high) | 1.951 | 76% | 1.871 to 2.028 |
| 17 | Tencent Hy4 (high) | 1.949 | 76% | 1.861 to 2.021 |
| 18 | GPT-5.4 (medium) | 1.630 | 72% | 1.513 to 1.756 |
| 19 | GPT-5.4 (xhigh) | 1.625 | 72% | 1.517 to 1.724 |
| 20 | Gemini 4 Carbon (high) | 1.539 | 71% | 1.459 to 1.622 |
| 21 | Muse Wonder (high) | 1.524 | 71% | 1.453 to 1.604 |
| 22 | Claude Opus 4.7 (high)† | 1.437 | 70% | 1.330 to 1.537 |
| 23 | Claude Sonnet 4.6 Thinking 16K | 1.325 | 69% | 1.216 to 1.428 |
| 24 | Xiaomi MiMo V2.6 Pro (thinking)※ | 1.115 | 66% | 1.003 to 1.208 |
| 25 | Claude Opus 4.6 Thinking 16K | 0.791 | 62% | 0.635 to 0.971 |
| 26 | Claude Opus 4.8 (xhigh) | 0.442 | 57% | 0.349 to 0.557 |
| 27 | Muse Spark 1.1 (high) | 0.438 | 57% | 0.321 to 0.545 |
| 28 | Gemini 4 Argon (high) | 0.387 | 56% | 0.289 to 0.466 |
| 29 | Muse Spark 1.3 (high) | 0.166 | 53% | 0.083 to 0.234 |
| 30 | GLM-5.2 (max) | 0.122 | 52% | 0.025 to 0.209 |
| 31 | DeepSeek V4 Pro (high) | 0.074 | 51% | -0.019 to 0.152 |
| 32 | GPT-5.2 (medium) | -0.005 | 50% | -0.137 to 0.143 |
| 33 | Grok 4.7 (high) | -0.043 | 50% | -0.189 to 0.123 |
| 34 | Claude Opus 4.8 (high)‡ | -0.070 | 49% | -0.185 to 0.039 |
| 35 | Gemini 3.8 Flash (high) | -0.211 | 47% | -0.303 to -0.121 |
| 36 | Qwen 3.8 Max¶ | -0.242 | 47% | -0.349 to -0.155 |
| 37 | Step 5 Preview (high) | -0.243 | 47% | -0.342 to -0.128 |
| 38 | Kimi K2.6 | -0.250 | 47% | -0.354 to -0.133 |
| 39 | Muse Spark 1.2 (high) | -0.392 | 45% | -0.490 to -0.288 |
| 40 | MiniMax-M3 | -0.448 | 44% | -0.553 to -0.355 |
| 41 | Mistral Medium 3.1 | -0.720 | 40% | -0.856 to -0.573 |
| 42 | ByteDance Seed2.1 Pro | -0.725 | 40% | -0.820 to -0.623 |
| 43 | DeepSeek V4.1 Flash (high) | -0.861 | 38% | -0.960 to -0.772 |
| 44 | DeepSeek V4 Pro Preview | -0.874 | 37% | -0.986 to -0.743 |
| 45 | Qwen3.8-27B^ | -1.006 | 36% | -1.128 to -0.892 |
| 46 | Xiaomi MiMo V2.5 Pro | -1.017 | 35% | -1.129 to -0.882 |
| 47 | Qwen 3 Max Preview | -1.019 | 35% | -1.188 to -0.838 |
| 48 | Gemini 3.7 Flash (high) | -1.056 | 35% | -1.174 to -0.926 |
| 49 | Qwen 3.6 Max Preview | -1.266 | 32% | -1.411 to -1.142 |
| 50 | GLM-5.1 | -1.361 | 31% | -1.520 to -1.207 |
| 51 | Kimi K2.5 Thinking | -1.418 | 30% | -1.600 to -1.255 |
| 52 | Xiaomi MiMo V2 Pro | -1.548 | 28% | -1.781 to -1.320 |
| 53 | Baidu Ernie 5.1 | -1.554 | 28% | -1.682 to -1.447 |
| 54 | Mistral Large 4 (high) | -1.941 | 23% | -2.027 to -1.853 |
| 55 | Gemma 4 31B Reasoning | -2.092 | 21% | -2.168 to -2.006 |
| 56 | Mistral Large 3 | -2.106 | 21% | -2.231 to -1.995 |
| 57 | ByteDance Seed2.0 Pro | -2.242 | 20% | -2.336 to -2.142 |
| 58 | Gemini 3.5 Flash | -2.311 | 19% | -2.391 to -2.213 |
| 59 | Gemini 3.1 Pro Preview | -2.500 | 17% | -2.604 to -2.405 |
| 60 | Qwen 3.6 Plus | -2.612 | 16% | -2.782 to -2.444 |
| 61 | Mistral Medium 3.5 | -2.732 | 15% | -2.818 to -2.636 |
| 62 | Qwen 3.7 Max | -2.989 | 12% | -3.117 to -2.862 |
| 63 | DeepSeek V3.2 | -3.197 | 11% | -3.428 to -2.898 |
| 64 | Grok 4.6 (high) | -3.234 | 11% | -3.395 to -3.082 |
| 65 | GPT-OSS-120B | -3.316 | 10% | -3.405 to -3.215 |
| 66 | MiniMax-M2.7 | -4.084 | 5% | -4.227 to -3.956 |
| 67 | Grok 4.3 | -4.574 | 3% | -4.739 to -4.367 |
| 68 | Grok 4.5 (high) | -5.408 | 1% | -5.505 to -5.310 |

### Coverage Note

- † Claude Opus 4.7: 347 of 400 stories completed.
- ‡ Claude Opus 4.8 high: 399 of 400 stories completed.
- § Claude Fable 5 high: 395 of 400 stories completed.
- ¶ Qwen 3.8 Max: 398 of 400 stories completed. 20 of these required refusal retries (1 retry round).
- ^ Qwen3.8-27B: 389 of 400 stories completed. 46 of these required refusal retries (1 retry round).
- ※ MiMo V2.6 Pro: 375 of 400 stories completed.
- ⁂ Qwen 4 Max (high): 397 of 400 stories completed.

Only completed stories were compared.
