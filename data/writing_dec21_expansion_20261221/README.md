# Creative writing results · December 21, 2026

Claude Opus 5.6 scored **4.566** and Sonnet 5.6 scored **3.676**. Opus won eight of their eleven head-to-head prompts and tied three. All five Opus losses came against the two Astras. Mistral 5 Flash, Step 5 and MiniMax M4 each faced 21 opponents. Their uncertainty intervals overlap, so the score differences among those three warrant caution.

| Writer | Thurstone score | 95% bootstrap interval | Matched pairs | Wins | Ties | Losses |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Claude Opus 5.6 (high)** | 4.566 | 4.452–4.670 | 157 | 147 | 5 | 5 |
| **Claude Sonnet 5.6 (high)** | 3.676 | 3.528–3.832 | 114 | 83 | 13 | 18 |
| **Mistral 5 Flash (high)** | 1.401 | 1.172–1.653 | 46 | 24 | 3 | 19 |
| **Step 5 (high)¹** | 1.272 | 1.052–1.508 | 46 | 23 | 5 | 18 |
| **MiniMax M4 (high)** | 1.144 | 0.908–1.399 | 46 | 20 | 5 | 21 |

¹ Step 5 produced 398 usable stories. Its provider filtered prompts 198 and 308. Mistral 5 Flash and MiniMax M4 each produced 400 usable stories. All accepted stories were 600–800 words long.

The score uses the complete comparison network. Each writer’s win, tie and loss counts cover its own matched prompts. A direct matchup appears once for each participating writer in this table and once in the fit. A margin within ±0.5 counts as a tie.

## Direct comparisons

| Opponent | Opus 5.6 wins / ties / losses | Sonnet 5.6 wins / ties / losses |
| --- | ---: | ---: |
| GPT-6.3 Astra (high) | 6 / 1 / 4 | 1 / 3 / 7 |
| GPT-6.2 Astra (high) | 0 / 1 / 1 | 0 / 0 / 1 |
| Claude Opus 5.5 (high) | 50 / 0 / 0 | — |
| Claude Fable 5.2 (high) | 6 / 0 / 0 | 3 / 4 / 1 |
| Qwen4 Max (high) | 8 / 0 / 0 | 6 / 2 / 1 |
| Kimi K3.1 Pro (high) | 7 / 0 / 0 | 5 / 0 / 0 |
| **Mistral 5 Flash (high)** | 3 / 0 / 0 | 3 / 0 / 0 |
| **Step 5 (high)¹** | 3 / 0 / 0 | 3 / 0 / 0 |
| **MiniMax M4 (high)** | 3 / 0 / 0 | 3 / 0 / 0 |

[All matchups for the five writers](matchups.csv) · [Scheduled and usable orders](matchup_coverage.csv) · [Additional comparisons](additions.csv)

The two Claude 5.6 models took part in 260 distinct comparisons. These include the [original 120](../writing_claude56_120_20261221/README.md), 68 against 17 returning writers, four more head-to-head prompts, 18 against the newcomers and 50 between Opus 5.6 and Opus 5.5. The 18 comparisons against newcomers also appear among the newcomers’ 129 pairs. Counting each comparison once gives 251 additions to the original sample. A dash indicates no direct comparison.

## Opus 5.6 versus Opus 5.5

Opus 5.6 won 50 of 50 matched prompts by a mean margin of **+2.06**. All 300 judgments contribute to the leaderboard and the heatmap. The readers found that discoveries in 5.6 more often forced a character to revise an earlier belief or decision. Opus 5.5 remained strong at atmosphere and imagery.

[Quantitative results](../../reports/pair_analysis/claude-opus-5-6-high__vs__claude-opus-5-5-high__comparator_v2_eval_v6_opus56_vs_opus55_20261221_n50_cap3__quantitative.md) · [Qualitative analysis and cited passages](../../reports/pair_analysis/claude-opus-5-6-high__vs__claude-opus-5-5-high__comparator_v2_eval_v6_opus56_vs_opus55_20261221_n50_cap3__subjective_v5_habits_range_strengths.md)

## Fit and coverage

The fit covers 74 writers, 1,329 writer matchups, 22,000 distinct story pairs and 143,428 judgments. It preserves all 143,128 judgments from the previous fit and adds the 300 existing judgments from the Opus comparison. Each new pair was assigned three independent judge families in both orders.

Two comparisons have five usable judgments instead of six. Qwen4 Max filtered one order of Kimi K3.1 Pro versus Mistral 5 Flash on prompt 267. GLM-5.4 returned an unusable format for one order of Gemini 3.8 Flash versus Step 5 on prompt 135. Both opposite orders passed. Every scheduled story pair contributed evidence.

The analysis adjusts for presentation side and pools repeated evidence for the same judge and story pair. The bootstrap resamples stories within matchups and evaluators within stories for 300 draws with seed 12345. Its intervals describe the observed schedule. They do not account for every possible choice of opponents or unavailable stories.

[Scores for all writers](ratings.csv) · [Direct margins](pair_stats.csv) · [Story pairs](pair_story.csv) · [Story lengths](word_count_summary.csv) · [Judge agreement](evaluator_agreement.csv)

## All writer scores

| Rank | Model | Comparison score | Estimated win chance | 95% bootstrap interval |
| ---: | --- | ---: | ---: | --- |
| 1 | **Claude Opus 5.6 (high)** | 4.566 | 97% | 4.452 to 4.670 |
| 2 | GPT-6.3 Astra (high) | 4.110 | 95% | 4.026 to 4.194 |
| 3 | GPT-6.2 Astra (high) | 4.059 | 94% | 3.986 to 4.140 |
| 4 | **Claude Sonnet 5.6 (high)** | 3.676 | 92% | 3.528 to 3.832 |
| 5 | Claude Fable 5.2 (high) | 3.318 | 89% | 3.247 to 3.396 |
| 6 | Qwen 4 Max (high)⁂ | 3.285 | 89% | 3.210 to 3.349 |
| 7 | Claude Fable 5.1 (high) | 3.273 | 89% | 3.207 to 3.359 |
| 8 | Claude Opus 5 (xhigh) | 3.209 | 89% | 3.150 to 3.259 |
| 9 | Claude Opus 5.5 (high) | 3.056 | 87% | 2.979 to 3.129 |
| 10 | GPT-6 Astra (high) | 2.916 | 86% | 2.856 to 2.979 |
| 11 | Claude Opus 5 (high) | 2.808 | 85% | 2.712 to 2.902 |
| 12 | GLM-5.3 (max) | 2.363 | 81% | 2.289 to 2.434 |
| 13 | Claude Fable 5 (high)§ | 2.357 | 81% | 2.300 to 2.422 |
| 14 | Kimi K3.1 Pro (high) | 2.119 | 78% | 2.048 to 2.191 |
| 15 | GPT-5.6 Sol (xhigh) | 1.970 | 76% | 1.897 to 2.046 |
| 16 | GPT-5.5 (xhigh) | 1.940 | 76% | 1.881 to 2.007 |
| 17 | Kimi K3 | 1.872 | 75% | 1.801 to 1.951 |
| 18 | Tencent Hy4 (high) | 1.810 | 74% | 1.741 to 1.880 |
| 19 | GPT-5.6 Sol (high) | 1.781 | 74% | 1.699 to 1.868 |
| 20 | GPT-5.4 (medium) | 1.461 | 70% | 1.320 to 1.576 |
| 21 | GPT-5.4 (xhigh) | 1.455 | 70% | 1.336 to 1.542 |
| 22 | **Mistral 5 Flash (high)** | 1.401 | 69% | 1.172 to 1.653 |
| 23 | Gemini 4 Carbon (high) | 1.388 | 69% | 1.313 to 1.464 |
| 24 | Muse Wonder (high) | 1.367 | 69% | 1.303 to 1.436 |
| 25 | **Step 5 (high)¹** | 1.272 | 68% | 1.052 to 1.508 |
| 26 | Claude Opus 4.7 (high)† | 1.267 | 68% | 1.157 to 1.377 |
| 27 | Claude Sonnet 4.6 Thinking 16K | 1.155 | 66% | 1.060 to 1.260 |
| 28 | **MiniMax M4 (high)** | 1.144 | 66% | 0.908 to 1.399 |
| 29 | Xiaomi MiMo V2.6 Pro (thinking)※ | 0.969 | 64% | 0.861 to 1.074 |
| 30 | Claude Opus 4.6 Thinking 16K | 0.622 | 59% | 0.427 to 0.791 |
| 31 | Claude Opus 4.8 (xhigh) | 0.272 | 54% | 0.157 to 0.385 |
| 32 | Muse Spark 1.1 (high) | 0.268 | 54% | 0.167 to 0.369 |
| 33 | Gemini 4 Argon (high) | 0.257 | 54% | 0.169 to 0.345 |
| 34 | Muse Spark 1.3 (high) | 0.002 | 50% | -0.072 to 0.082 |
| 35 | GLM-5.2 (max) | -0.047 | 49% | -0.157 to 0.053 |
| 36 | DeepSeek V4 Pro (high) | -0.084 | 49% | -0.180 to -0.010 |
| 37 | Grok 4.7 (high) | -0.166 | 48% | -0.338 to 0.001 |
| 38 | GPT-5.2 (medium) | -0.175 | 48% | -0.355 to -0.033 |
| 39 | Claude Opus 4.8 (high)‡ | -0.241 | 47% | -0.342 to -0.131 |
| 40 | Step 5 Preview (high) | -0.397 | 44% | -0.504 to -0.302 |
| 41 | Gemini 3.8 Flash (high) | -0.401 | 44% | -0.487 to -0.314 |
| 42 | Qwen 3.8 Max¶ | -0.407 | 44% | -0.494 to -0.314 |
| 43 | Kimi K2.6 | -0.420 | 44% | -0.534 to -0.312 |
| 44 | Muse Spark 1.2 (high) | -0.561 | 42% | -0.669 to -0.464 |
| 45 | MiniMax-M3 | -0.624 | 41% | -0.742 to -0.520 |
| 46 | DeepSeek V4.1 Flash 1214 (high) | -0.683 | 40% | -0.778 to -0.582 |
| 47 | Mistral Medium 3.1 | -0.890 | 37% | -1.032 to -0.774 |
| 48 | ByteDance Seed2.1 Pro | -0.905 | 37% | -1.000 to -0.809 |
| 49 | DeepSeek V4.1 Flash (high) | -1.028 | 35% | -1.126 to -0.930 |
| 50 | DeepSeek V4 Pro Preview | -1.043 | 35% | -1.167 to -0.931 |
| 51 | Xiaomi MiMo V2.5 Pro | -1.186 | 33% | -1.316 to -1.049 |
| 52 | Qwen 3 Max Preview | -1.189 | 33% | -1.389 to -1.025 |
| 53 | Qwen3.8-27B^ | -1.198 | 33% | -1.328 to -1.094 |
| 54 | Gemini 3.7 Flash (high) | -1.225 | 33% | -1.327 to -1.106 |
| 55 | Qwen 3.6 Max Preview | -1.435 | 30% | -1.554 to -1.294 |
| 56 | GLM-5.1 | -1.530 | 29% | -1.715 to -1.365 |
| 57 | Kimi K2.5 Thinking | -1.587 | 28% | -1.745 to -1.420 |
| 58 | Xiaomi MiMo V2 Pro | -1.718 | 26% | -1.958 to -1.508 |
| 59 | Baidu Ernie 5.1 | -1.733 | 26% | -1.848 to -1.606 |
| 60 | Mistral Large 4 (high) | -2.128 | 21% | -2.216 to -2.044 |
| 61 | Mistral Large 3 | -2.276 | 20% | -2.392 to -2.158 |
| 62 | Gemma 4 31B Reasoning | -2.278 | 20% | -2.348 to -2.187 |
| 63 | ByteDance Seed2.0 Pro | -2.409 | 18% | -2.504 to -2.316 |
| 64 | Gemini 3.5 Flash | -2.482 | 17% | -2.575 to -2.389 |
| 65 | Gemini 3.1 Pro Preview | -2.664 | 16% | -2.777 to -2.554 |
| 66 | Qwen 3.6 Plus | -2.783 | 15% | -2.952 to -2.627 |
| 67 | Mistral Medium 3.5 | -2.909 | 13% | -3.006 to -2.815 |
| 68 | Qwen 3.7 Max | -3.159 | 11% | -3.289 to -3.047 |
| 69 | DeepSeek V3.2 | -3.366 | 10% | -3.620 to -3.075 |
| 70 | Grok 4.6 (high) | -3.400 | 10% | -3.548 to -3.276 |
| 71 | GPT-OSS-120B | -3.485 | 9% | -3.571 to -3.396 |
| 72 | MiniMax-M2.7 | -4.255 | 5% | -4.410 to -4.116 |
| 73 | Grok 4.3 | -4.744 | 3% | -4.927 to -4.564 |
| 74 | Grok 4.5 (high) | -5.578 | 1% | -5.663 to -5.491 |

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
