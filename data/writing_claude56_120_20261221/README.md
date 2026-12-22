# Combined-panel comparison data

[Ratings and 95% bootstrap intervals](ratings.csv) · [Direct margins](pair_stats.csv) · [Unique story pairs](pair_story.csv) · [Evaluator agreement](evaluator_agreement.csv) · [Panel bridges](panel_bridges.csv) · [Story lengths](word_count_summary.csv)

This is a pooled observed-panel fit, using the same Thurstone estimator, side-bias correction and 300 story/evaluator bootstrap draws (seed 12345) as the pre-migration publication. Every accepted historical and current-panel judgment remains in the source ledger. Compatible source scopes are collapsed before fitting: one vote per distinct evaluator/story and one fit row per matched story pair. Grader versions are distinct; repeated source scopes do not confer extra votes.

Bootstrap intervals describe the pooled observed comparison set; they do not provide worst-case bounds for unavailable judgments or incomplete generations. The shaded chart strips restore the earlier density rendering derived from bootstrap interval widths.

[Previous calibrated-v4 analysis](../writing_v4_opus50/README.md) remains a separate snapshot with a different target and uncertainty method. Its wide bounded intervals are not reused as pooled bootstrap intervals.

The tables cover 71 writers, 1,268 direct model pairings, 21,749 distinct story pairs, and 141,924 judgments. All rated writers retain their overall ranks.

| Rank | Model | Comparison score | Estimated win chance | 95% bootstrap interval |
| ---: | --- | ---: | ---: | --- |
| 1 | **Claude Opus 5.6 (high)** | 4.209 | 95% | 4.048 to 4.364 |
| 2 | GPT-6.3 Astra (high) | 4.151 | 95% | 4.067 to 4.240 |
| 3 | GPT-6.2 Astra (high) | 4.118 | 94% | 4.037 to 4.195 |
| 4 | **Claude Sonnet 5.6 (high)** | 3.578 | 91% | 3.405 to 3.779 |
| 5 | Claude Fable 5.2 (high) | 3.371 | 89% | 3.302 to 3.436 |
| 6 | Qwen 4 Max (high)⁂ | 3.339 | 89% | 3.262 to 3.412 |
| 7 | Claude Fable 5.1 (high) | 3.338 | 89% | 3.263 to 3.409 |
| 8 | Claude Opus 5 (xhigh) | 3.273 | 89% | 3.212 to 3.328 |
| 9 | Claude Opus 5.5 (high) | 3.157 | 88% | 3.082 to 3.229 |
| 10 | GPT-6 Astra (high) | 2.975 | 86% | 2.912 to 3.044 |
| 11 | Claude Opus 5 (high) | 2.876 | 85% | 2.774 to 2.977 |
| 12 | GLM-5.3 (max) | 2.425 | 81% | 2.354 to 2.496 |
| 13 | Claude Fable 5 (high)§ | 2.419 | 81% | 2.361 to 2.479 |
| 14 | Kimi K3.1 Pro (high) | 2.177 | 78% | 2.098 to 2.258 |
| 15 | GPT-5.6 Sol (xhigh) | 2.032 | 77% | 1.968 to 2.101 |
| 16 | GPT-5.5 (xhigh) | 2.002 | 76% | 1.935 to 2.067 |
| 17 | Kimi K3 | 1.935 | 76% | 1.859 to 2.008 |
| 18 | Tencent Hy4 (high) | 1.857 | 75% | 1.790 to 1.931 |
| 19 | GPT-5.6 Sol (high) | 1.843 | 74% | 1.752 to 1.915 |
| 20 | GPT-5.4 (medium) | 1.524 | 71% | 1.407 to 1.651 |
| 21 | GPT-5.4 (xhigh) | 1.518 | 71% | 1.415 to 1.635 |
| 22 | Gemini 4 Carbon (high) | 1.453 | 70% | 1.378 to 1.526 |
| 23 | Muse Wonder (high) | 1.438 | 70% | 1.372 to 1.503 |
| 24 | Claude Opus 4.7 (high)† | 1.329 | 68% | 1.226 to 1.422 |
| 25 | Claude Sonnet 4.6 Thinking 16K | 1.217 | 67% | 1.122 to 1.330 |
| 26 | Xiaomi MiMo V2.6 Pro (thinking)※ | 1.030 | 65% | 0.916 to 1.133 |
| 27 | Claude Opus 4.6 Thinking 16K | 0.685 | 60% | 0.507 to 0.854 |
| 28 | Claude Opus 4.8 (xhigh) | 0.334 | 55% | 0.236 to 0.435 |
| 29 | Muse Spark 1.1 (high) | 0.329 | 55% | 0.215 to 0.439 |
| 30 | Gemini 4 Argon (high) | 0.318 | 55% | 0.231 to 0.402 |
| 31 | Muse Spark 1.3 (high) | 0.068 | 52% | -0.015 to 0.139 |
| 32 | GLM-5.2 (max) | 0.015 | 51% | -0.098 to 0.125 |
| 33 | DeepSeek V4 Pro (high) | -0.021 | 50% | -0.122 to 0.068 |
| 34 | Grok 4.7 (high) | -0.106 | 49% | -0.262 to 0.063 |
| 35 | GPT-5.2 (medium) | -0.112 | 49% | -0.273 to 0.048 |
| 36 | Claude Opus 4.8 (high)‡ | -0.179 | 48% | -0.289 to -0.067 |
| 37 | Gemini 3.8 Flash (high) | -0.333 | 46% | -0.408 to -0.240 |
| 38 | Step 5 Preview (high) | -0.335 | 46% | -0.447 to -0.225 |
| 39 | Qwen 3.8 Max¶ | -0.345 | 46% | -0.428 to -0.242 |
| 40 | Kimi K2.6 | -0.357 | 45% | -0.483 to -0.251 |
| 41 | Muse Spark 1.2 (high) | -0.499 | 43% | -0.603 to -0.396 |
| 42 | MiniMax-M3 | -0.563 | 42% | -0.654 to -0.449 |
| 43 | DeepSeek V4.1 Flash 1214 (high) | -0.619 | 42% | -0.720 to -0.522 |
| 44 | Mistral Medium 3.1 | -0.828 | 39% | -0.966 to -0.670 |
| 45 | ByteDance Seed2.1 Pro | -0.843 | 38% | -0.946 to -0.732 |
| 46 | DeepSeek V4.1 Flash (high) | -0.968 | 37% | -1.063 to -0.882 |
| 47 | DeepSeek V4 Pro Preview | -0.981 | 36% | -1.105 to -0.841 |
| 48 | Xiaomi MiMo V2.5 Pro | -1.124 | 34% | -1.250 to -0.978 |
| 49 | Qwen 3 Max Preview | -1.127 | 34% | -1.319 to -0.961 |
| 50 | Qwen3.8-27B^ | -1.140 | 34% | -1.236 to -1.021 |
| 51 | Gemini 3.7 Flash (high) | -1.162 | 34% | -1.271 to -1.044 |
| 52 | Qwen 3.6 Max Preview | -1.373 | 31% | -1.509 to -1.236 |
| 53 | GLM-5.1 | -1.468 | 30% | -1.642 to -1.309 |
| 54 | Kimi K2.5 Thinking | -1.525 | 29% | -1.681 to -1.352 |
| 55 | Xiaomi MiMo V2 Pro | -1.655 | 27% | -1.846 to -1.439 |
| 56 | Baidu Ernie 5.1 | -1.665 | 27% | -1.770 to -1.535 |
| 57 | Mistral Large 4 (high) | -2.067 | 22% | -2.149 to -1.979 |
| 58 | Mistral Large 3 | -2.214 | 20% | -2.333 to -2.099 |
| 59 | Gemma 4 31B Reasoning | -2.221 | 20% | -2.290 to -2.153 |
| 60 | ByteDance Seed2.0 Pro | -2.347 | 19% | -2.465 to -2.247 |
| 61 | Gemini 3.5 Flash | -2.419 | 18% | -2.511 to -2.327 |
| 62 | Gemini 3.1 Pro Preview | -2.602 | 16% | -2.695 to -2.496 |
| 63 | Qwen 3.6 Plus | -2.721 | 15% | -2.899 to -2.543 |
| 64 | Mistral Medium 3.5 | -2.849 | 14% | -2.943 to -2.742 |
| 65 | Qwen 3.7 Max | -3.097 | 12% | -3.215 to -2.974 |
| 66 | DeepSeek V3.2 | -3.304 | 10% | -3.621 to -3.055 |
| 67 | Grok 4.6 (high) | -3.338 | 10% | -3.494 to -3.176 |
| 68 | GPT-OSS-120B | -3.435 | 9% | -3.509 to -3.346 |
| 69 | MiniMax-M2.7 | -4.192 | 5% | -4.324 to -4.069 |
| 70 | Grok 4.3 | -4.682 | 3% | -4.849 to -4.505 |
| 71 | Grok 4.5 (high) | -5.516 | 1% | -5.608 to -5.421 |

### Coverage Note

- † Claude Opus 4.7: 347 of 400 stories completed.
- ‡ Claude Opus 4.8 high: 399 of 400 stories completed.
- § Claude Fable 5 high: 395 of 400 stories completed.
- ¶ Qwen 3.8 Max: 398 of 400 stories completed. 20 of these required refusal retries (1 retry round).
- ^ Qwen3.8-27B: 389 of 400 stories completed. 46 of these required refusal retries (1 retry round).
- ※ MiMo V2.6 Pro: 375 of 400 stories completed.
- ⁂ Qwen 4 Max (high): 397 of 400 stories completed.

Only completed stories were compared.

## Claude 5.6 matchups

Each row counts matched prompts from the named Claude model’s perspective. Margins within ±0.5 count as ties. The two head-to-head rows describe the same seven prompts. Small samples can give a misleading impression of how two writers compare.

### Claude Opus 5.6 (high)

| Opponent | Prompts | Wins | Ties | Losses |
| --- | ---: | ---: | ---: | ---: |
| Claude Sonnet 5.6 (high) | 7 | 5 | 2 | 0 |
| GPT-6 Astra (high) | 6 | 6 | 0 | 0 |
| GPT-6.3 Astra (high) | 5 | 3 | 0 | 2 |
| Kimi K3.1 Pro (high) | 4 | 4 | 0 | 0 |
| Qwen 4 Max (high) | 4 | 4 | 0 | 0 |
| Gemini 4 Carbon (high) | 3 | 3 | 0 | 0 |
| GPT-OSS-120B | 3 | 3 | 0 | 0 |
| Tencent Hy4 (high) | 3 | 3 | 0 | 0 |
| Claude Fable 5.2 (high) | 2 | 2 | 0 | 0 |
| DeepSeek V4 Pro (high) | 2 | 2 | 0 | 0 |
| DeepSeek V4.1 Flash (high) | 2 | 2 | 0 | 0 |
| Baidu Ernie 5.1 | 2 | 2 | 0 | 0 |
| Gemini 3.8 Flash (high) | 2 | 2 | 0 | 0 |
| GPT-6.2 Astra (high) | 2 | 0 | 1 | 1 |
| Grok 4.7 (high) | 2 | 2 | 0 | 0 |
| Xiaomi MiMo V2.6 Pro (thinking) | 2 | 2 | 0 | 0 |
| Qwen3.8-27B | 2 | 2 | 0 | 0 |
| DeepSeek V4.1 Flash 1214 (high) | 1 | 1 | 0 | 0 |
| Gemini 4 Argon (high) | 1 | 1 | 0 | 0 |
| Gemma 4 31B Reasoning | 1 | 1 | 0 | 0 |
| Mistral Medium 3.5 | 1 | 1 | 0 | 0 |
| Muse Spark 1.3 (high) | 1 | 1 | 0 | 0 |
| Muse Wonder (high) | 1 | 1 | 0 | 0 |
| ByteDance Seed2.1 Pro | 1 | 1 | 0 | 0 |
| **Total** | 60 | 54 | 3 | 3 |

### Claude Sonnet 5.6 (high)

| Opponent | Prompts | Wins | Ties | Losses |
| --- | ---: | ---: | ---: | ---: |
| GPT-6 Astra (high) | 9 | 8 | 1 | 0 |
| Claude Opus 5.6 (high) | 7 | 0 | 2 | 5 |
| GPT-6.3 Astra (high) | 5 | 1 | 1 | 3 |
| Qwen 4 Max (high) | 5 | 3 | 1 | 1 |
| Claude Fable 5.2 (high) | 4 | 2 | 2 | 0 |
| DeepSeek V4.1 Flash 1214 (high) | 3 | 3 | 0 | 0 |
| Gemini 3.8 Flash (high) | 3 | 3 | 0 | 0 |
| Mistral Large 4 (high) | 3 | 3 | 0 | 0 |
| Muse Spark 1.3 (high) | 3 | 3 | 0 | 0 |
| Muse Wonder (high) | 3 | 3 | 0 | 0 |
| Baidu Ernie 5.1 | 2 | 2 | 0 | 0 |
| Gemini 3.1 Pro Preview | 2 | 2 | 0 | 0 |
| Gemini 4 Argon (high) | 2 | 2 | 0 | 0 |
| Kimi K3.1 Pro (high) | 2 | 2 | 0 | 0 |
| Xiaomi MiMo V2.6 Pro (thinking) | 2 | 2 | 0 | 0 |
| Mistral Medium 3.5 | 2 | 2 | 0 | 0 |
| DeepSeek V4 Pro (high) | 1 | 1 | 0 | 0 |
| DeepSeek V4.1 Flash (high) | 1 | 1 | 0 | 0 |
| Gemini 4 Carbon (high) | 1 | 1 | 0 | 0 |
| Gemma 4 31B Reasoning | 1 | 1 | 0 | 0 |
| GPT-6.2 Astra (high) | 1 | 0 | 0 | 1 |
| GPT-OSS-120B | 1 | 1 | 0 | 0 |
| Grok 4.7 (high) | 1 | 1 | 0 | 0 |
| Tencent Hy4 (high) | 1 | 1 | 0 | 0 |
| Qwen3.8-27B | 1 | 1 | 0 | 0 |
| ByteDance Seed2.1 Pro | 1 | 1 | 0 | 0 |
| **Total** | 67 | 50 | 7 | 10 |
