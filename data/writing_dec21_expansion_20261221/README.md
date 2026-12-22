# Creative writing results · December 21, 2026

Claude Opus 5.6 scored **4.307** and Sonnet 5.6 scored **3.652** after 90 additional matched comparisons. Opus won eight of their eleven head-to-head prompts and tied three. Mistral 5 Flash, Step 5 and MiniMax M4 each faced 21 opponents. Their uncertainty intervals overlap, so the score differences among those three warrant caution.

| Writer | Thurstone score | 95% bootstrap interval | Matched pairs | Wins | Ties | Losses |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Claude Opus 5.6 (high)** | 4.307 | 4.168–4.461 | 107 | 97 | 5 | 5 |
| **Claude Sonnet 5.6 (high)** | 3.652 | 3.498–3.804 | 114 | 83 | 13 | 18 |
| **Mistral 5 Flash (high)** | 1.382 | 1.110–1.649 | 46 | 24 | 3 | 19 |
| **Step 5 (high)¹** | 1.253 | 1.031–1.479 | 46 | 23 | 5 | 18 |
| **MiniMax M4 (high)** | 1.126 | 0.897–1.335 | 46 | 20 | 5 | 21 |

¹ Step 5 produced 398 usable stories. Its provider filtered prompts 198 and 308. Mistral 5 Flash and MiniMax M4 each produced 400 usable stories. All accepted stories were 600–800 words long.

The score uses the complete comparison network. Each writer’s win, tie and loss counts cover its own matched prompts. A direct matchup appears once for each participating writer in this table and once in the fit. A margin within ±0.5 counts as a tie.

## Direct comparisons

| Opponent | Opus 5.6 wins / ties / losses | Sonnet 5.6 wins / ties / losses |
| --- | ---: | ---: |
| GPT-6.3 Astra (high) | 6 / 1 / 4 | 1 / 3 / 7 |
| Claude Fable 5.2 (high) | 6 / 0 / 0 | 3 / 4 / 1 |
| Qwen4 Max (high) | 8 / 0 / 0 | 6 / 2 / 1 |
| Kimi K3.1 Pro (high) | 7 / 0 / 0 | 5 / 0 / 0 |
| **Mistral 5 Flash (high)** | 3 / 0 / 0 | 3 / 0 / 0 |
| **Step 5 (high)¹** | 3 / 0 / 0 | 3 / 0 / 0 |
| **MiniMax M4 (high)** | 3 / 0 / 0 | 3 / 0 / 0 |

[All matchups for the five writers](matchups.csv) · [Scheduled and usable orders](matchup_coverage.csv) · [Additional comparisons](additions.csv)

These are small samples for individual opponents. The two Claude models share 210 distinct comparisons, including the [original 120](../writing_claude56_120_20261221/README.md). The 90 additions comprise 68 comparisons against 17 returning writers, four head-to-head prompts and 18 comparisons with the newcomers. Those 18 also appear among the newcomers’ 129 pairs, giving 201 distinct additions in total.

## Opus 5.6 versus Opus 5.5

In a separate study, Opus 5.6 won 50 of 50 matched prompts by a mean margin of **+2.06**. The readers found that its discoveries more often forced a character to revise an earlier belief or decision. Opus 5.5 remained strong at atmosphere and imagery. The study’s 300 judgments are excluded from the leaderboard.

[Quantitative results](../../reports/pair_analysis/claude-opus-5-6-high__vs__claude-opus-5-5-high__comparator_v2_eval_v6_opus56_vs_opus55_20261221_n50_cap3__quantitative.md) · [Qualitative analysis and cited passages](../../reports/pair_analysis/claude-opus-5-6-high__vs__claude-opus-5-5-high__comparator_v2_eval_v6_opus56_vs_opus55_20261221_n50_cap3__subjective_v5_habits_range_strengths.md)

## Fit and coverage

The fit covers 74 writers, 1,328 writer matchups, 21,950 distinct story pairs and 143,128 judgments. The earlier 141,924 judgments remain intact. Of 1,206 additional scheduled orders, 252 were already available and 954 were newly requested. Each pair was assigned three independent judge families in both orders.

Two comparisons have five usable judgments instead of six. Qwen4 Max filtered one order of Kimi K3.1 Pro versus Mistral 5 Flash on prompt 267. GLM-5.4 returned an unusable format for one order of Gemini 3.8 Flash versus Step 5 on prompt 135. Both opposite orders passed. Every scheduled story pair contributed evidence.

The analysis adjusts for presentation side and pools repeated evidence for the same judge and story pair. The bootstrap resamples stories within matchups and evaluators within stories for 300 draws with seed 12345. Its intervals describe the observed schedule. They do not account for every possible choice of opponents or unavailable stories.

[Scores for all writers](ratings.csv) · [Direct margins](pair_stats.csv) · [Story pairs](pair_story.csv) · [Story lengths](word_count_summary.csv) · [Judge agreement](evaluator_agreement.csv)

## All writer scores

| Rank | Model | Comparison score | Estimated win chance | 95% bootstrap interval |
| ---: | --- | ---: | ---: | --- |
| 1 | **Claude Opus 5.6 (high)** | 4.307 | 96% | 4.168 to 4.461 |
| 2 | GPT-6.3 Astra (high) | 4.109 | 95% | 4.023 to 4.199 |
| 3 | GPT-6.2 Astra (high) | 4.063 | 94% | 3.991 to 4.143 |
| 4 | **Claude Sonnet 5.6 (high)** | 3.652 | 92% | 3.498 to 3.804 |
| 5 | Claude Fable 5.2 (high) | 3.320 | 89% | 3.256 to 3.386 |
| 6 | Qwen 4 Max (high)⁂ | 3.286 | 89% | 3.219 to 3.351 |
| 7 | Claude Fable 5.1 (high) | 3.281 | 89% | 3.190 to 3.359 |
| 8 | Claude Opus 5 (xhigh) | 3.216 | 89% | 3.155 to 3.271 |
| 9 | Claude Opus 5.5 (high) | 3.101 | 88% | 3.027 to 3.175 |
| 10 | GPT-6 Astra (high) | 2.920 | 86% | 2.866 to 2.982 |
| 11 | Claude Opus 5 (high) | 2.818 | 85% | 2.718 to 2.923 |
| 12 | GLM-5.3 (max) | 2.368 | 81% | 2.299 to 2.446 |
| 13 | Claude Fable 5 (high)§ | 2.361 | 81% | 2.305 to 2.425 |
| 14 | Kimi K3.1 Pro (high) | 2.121 | 78% | 2.053 to 2.198 |
| 15 | GPT-5.6 Sol (xhigh) | 1.975 | 76% | 1.897 to 2.050 |
| 16 | GPT-5.5 (xhigh) | 1.945 | 76% | 1.866 to 2.004 |
| 17 | Kimi K3 | 1.878 | 75% | 1.802 to 1.947 |
| 18 | Tencent Hy4 (high) | 1.813 | 74% | 1.739 to 1.888 |
| 19 | GPT-5.6 Sol (high) | 1.786 | 74% | 1.702 to 1.873 |
| 20 | GPT-5.4 (medium) | 1.466 | 70% | 1.357 to 1.580 |
| 21 | GPT-5.4 (xhigh) | 1.460 | 70% | 1.347 to 1.566 |
| 22 | Gemini 4 Carbon (high) | 1.391 | 69% | 1.318 to 1.473 |
| 23 | **Mistral 5 Flash (high)** | 1.382 | 69% | 1.110 to 1.649 |
| 24 | Muse Wonder (high) | 1.371 | 69% | 1.310 to 1.438 |
| 25 | Claude Opus 4.7 (high)† | 1.271 | 68% | 1.175 to 1.364 |
| 26 | **Step 5 (high)¹** | 1.253 | 67% | 1.031 to 1.479 |
| 27 | Claude Sonnet 4.6 Thinking 16K | 1.160 | 66% | 1.053 to 1.263 |
| 28 | **MiniMax M4 (high)** | 1.126 | 66% | 0.897 to 1.335 |
| 29 | Xiaomi MiMo V2.6 Pro (thinking)※ | 0.972 | 64% | 0.878 to 1.079 |
| 30 | Claude Opus 4.6 Thinking 16K | 0.627 | 59% | 0.454 to 0.786 |
| 31 | Claude Opus 4.8 (xhigh) | 0.276 | 54% | 0.178 to 0.378 |
| 32 | Muse Spark 1.1 (high) | 0.272 | 54% | 0.159 to 0.384 |
| 33 | Gemini 4 Argon (high) | 0.262 | 54% | 0.176 to 0.353 |
| 34 | Muse Spark 1.3 (high) | 0.006 | 50% | -0.075 to 0.081 |
| 35 | GLM-5.2 (max) | -0.042 | 49% | -0.150 to 0.058 |
| 36 | DeepSeek V4 Pro (high) | -0.080 | 49% | -0.157 to -0.007 |
| 37 | Grok 4.7 (high) | -0.162 | 48% | -0.307 to -0.021 |
| 38 | GPT-5.2 (medium) | -0.170 | 48% | -0.327 to -0.015 |
| 39 | Claude Opus 4.8 (high)‡ | -0.237 | 47% | -0.363 to -0.110 |
| 40 | Step 5 Preview (high) | -0.392 | 44% | -0.496 to -0.294 |
| 41 | Gemini 3.8 Flash (high) | -0.397 | 44% | -0.494 to -0.290 |
| 42 | Qwen 3.8 Max¶ | -0.402 | 44% | -0.498 to -0.319 |
| 43 | Kimi K2.6 | -0.415 | 44% | -0.527 to -0.313 |
| 44 | Muse Spark 1.2 (high) | -0.556 | 42% | -0.668 to -0.444 |
| 45 | MiniMax-M3 | -0.619 | 41% | -0.717 to -0.505 |
| 46 | DeepSeek V4.1 Flash 1214 (high) | -0.679 | 40% | -0.784 to -0.578 |
| 47 | Mistral Medium 3.1 | -0.885 | 37% | -1.005 to -0.737 |
| 48 | ByteDance Seed2.1 Pro | -0.901 | 37% | -0.985 to -0.812 |
| 49 | DeepSeek V4.1 Flash (high) | -1.023 | 35% | -1.104 to -0.937 |
| 50 | DeepSeek V4 Pro Preview | -1.039 | 35% | -1.153 to -0.940 |
| 51 | Xiaomi MiMo V2.5 Pro | -1.181 | 33% | -1.307 to -1.045 |
| 52 | Qwen 3 Max Preview | -1.184 | 33% | -1.369 to -0.982 |
| 53 | Qwen3.8-27B^ | -1.195 | 33% | -1.310 to -1.076 |
| 54 | Gemini 3.7 Flash (high) | -1.220 | 33% | -1.342 to -1.098 |
| 55 | Qwen 3.6 Max Preview | -1.431 | 30% | -1.564 to -1.303 |
| 56 | GLM-5.1 | -1.526 | 29% | -1.698 to -1.348 |
| 57 | Kimi K2.5 Thinking | -1.583 | 28% | -1.735 to -1.409 |
| 58 | Xiaomi MiMo V2 Pro | -1.713 | 26% | -1.928 to -1.492 |
| 59 | Baidu Ernie 5.1 | -1.730 | 26% | -1.846 to -1.617 |
| 60 | Mistral Large 4 (high) | -2.123 | 21% | -2.204 to -2.036 |
| 61 | Mistral Large 3 | -2.272 | 20% | -2.393 to -2.161 |
| 62 | Gemma 4 31B Reasoning | -2.275 | 20% | -2.353 to -2.208 |
| 63 | ByteDance Seed2.0 Pro | -2.405 | 18% | -2.519 to -2.296 |
| 64 | Gemini 3.5 Flash | -2.477 | 17% | -2.578 to -2.381 |
| 65 | Gemini 3.1 Pro Preview | -2.659 | 16% | -2.758 to -2.555 |
| 66 | Qwen 3.6 Plus | -2.778 | 15% | -2.955 to -2.606 |
| 67 | Mistral Medium 3.5 | -2.905 | 13% | -3.001 to -2.812 |
| 68 | Qwen 3.7 Max | -3.154 | 11% | -3.292 to -3.027 |
| 69 | DeepSeek V3.2 | -3.362 | 10% | -3.640 to -3.087 |
| 70 | Grok 4.6 (high) | -3.395 | 10% | -3.553 to -3.261 |
| 71 | GPT-OSS-120B | -3.483 | 9% | -3.565 to -3.388 |
| 72 | MiniMax-M2.7 | -4.250 | 5% | -4.399 to -4.101 |
| 73 | Grok 4.3 | -4.740 | 3% | -4.909 to -4.554 |
| 74 | Grok 4.5 (high) | -5.573 | 1% | -5.663 to -5.484 |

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
