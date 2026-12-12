# LLM Creative Story-Writing Benchmark

This benchmark compares short stories written to the same constrained creative briefs. Separate evaluator models read matched stories in both orders and judge which is better. Their judgments produce relative scores for each writer model.

Higher ratings mean stronger estimated performance within this comparison set. Scores are centered at zero across all writer models in the comparison set.

## Current Results

![Comparison ratings](images/inter_llm_comparison_thurstone_ratings.png)

The ranking combines judgments from earlier and newer evaluator models. It covers **68 writer models**, **1,193 direct model pairings**, **21,109 distinct story pairs**, and **138,084 judgments**. Each direct model pairing can include stories from multiple matched prompts. The chart shows 26 selected models; the table lists every rated model with its overall rank.

The shaded ranges show how much scores vary across 300 resamples of stories and evaluators (bootstrap). The table gives the 95% bootstrap intervals. Estimated win chance is a model's average predicted probability of beating another model in the full comparison set.

### Leaderboard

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

Striped bars and badges identify incomplete story sets. Quality comparisons concern completed stories. The latest evaluations returned 58,577/58,770 planned judgments; 193 unavailable judgments are excluded from the scores. The Opus 5.5 high versus Opus 5 high comparison covers 50 matched prompts, with 298/300 usable judgments.

Mistral Large 4 (high) completed all 400 prompts. Stories outside 600–800 words were regenerated from their original prompts, retaining the first response within range; 43 prompts required another draw, for 446 total generation calls. Its comparisons cover 26 opponents, including Mistral Large 3, with 20 matched stories per opponent and 3,112/3,120 usable judgments. [Comparison coverage](data/writing_mistral_large4_20261007/mistral_matchup_coverage.csv).

Muse Wonder (high) completed all 400 prompts. Stories outside 600–800 words were regenerated from their original prompts, retaining the first response within range; 2 prompts required another draw, for 402 total generation calls. Its comparisons cover 21 opponents, including Muse Spark 1.3 (high), with 20 matched stories per opponent and 2,467/2,520 usable judgments. [Comparison coverage](data/writing_gemini_argon_20261013/muse_wonder_matchup_coverage.csv).

Gemini 4 Argon (high) completed all 400 prompts. Stories outside 600–800 words were regenerated from their original prompts, retaining the first response within range; 0 prompts required another draw, for 410 total generation calls. Its comparisons cover 22 opponents, including Gemini 3.8 Flash (high) and Muse Wonder (high), with 20 matched stories per opponent and 2,577/2,640 usable judgments. [Comparison coverage](data/writing_gemini_argon_20261013/gemini_argon_matchup_coverage.csv). 10 provider failures returned no story text; a documented retry recovered 10 stories. Those failed calls are included in the generation total and excluded from the length-redraw count.

Kimi K3.1 Pro (high) completed all 400 prompts, accepting the first 600–800-word response to each prompt. There were 400 generation calls and 0 prompts needing another draw; accepted lengths range from 612 to 776 words. Its comparisons cover 22 opponents, including Kimi K3, with 20 matched stories per opponent and 50 against Kimi K3, for 2,818/2,820 usable judgments. [Comparison coverage](data/writing_kimi_k31_depth50_20261024/kimi_k31_matchup_coverage.csv).

Claude Fable 5.2 (high), Tencent Hy4 (high), Step 5 Preview (high), Gemini 4 Carbon (high) each completed all 400 prompts within the 600–800-word target. Their comparisons cover 94 direct model pairings and 1,880 matched story pairs, with 11,278/11,280 usable judgments. [Comparison coverage](data/writing_november_writers_20261112/november_matchup_coverage.csv).

Claude Fable 5.2 (high) initially refused 58 of the 400 prompts. Three retry rounds recovered 48, 7 and 3 stories. Each recovered story is the first successful output for its prompt; these 58 later generation draws remain a resampling caveat despite complete story availability.

Qwen 4 Max (high) completed 397/400 prompts; ByteDance Seed2.1 Pro completed 400/400 prompts. All accepted stories meet the 600–800-word target. Their comparisons cover 49 direct model pairings and 980 matched story pairs, with 5,880/5,880 usable judgments. [Comparison coverage](data/writing_qwen4_seed21_20261116/qwen_seed_matchup_coverage.csv).

GPT-6.2 Astra (high) completed 400/400 prompts. All accepted stories meet the 600–800-word target. Its initial comparisons covered 25 direct model pairings and 500 matched story pairs, with 2,999/3,000 usable judgments. [Comparison coverage](data/writing_astra62_20261117/astra62_matchup_coverage.csv).

The five highest-ranked current models before the depth update each have at least 650 matched story pairs. The update adds 207 matched pairs and 1,241/1,242 usable judgments. [Comparison depth by model](data/writing_current_top5_650_20261117/current_top5_coverage.csv).

GPT-6.3 Astra (high) completed 400/400 prompts within the 600–800-word target. Three evaluators judged each matchup in both story orders. Across 26 opponents and 520 matched story pairs, 3,120 of 3,120 planned judgments were usable. [Comparison coverage](data/writing_astra63_20261211/astra63_matchup_coverage.csv).

## Head-to-Head Comparisons

![Pairwise margin heatmap](images/inter_llm_comparison_pair_margin_heatmap.png)

Read each cell by row. Red means the row model performed better, blue means the column model performed better, and grey means the models were not directly compared. Near-white cells indicate close results. Both axes follow the leaderboard order. Earlier and newer evaluations contribute to both this chart and the rankings.

The [GPT-6.3 Astra (high) versus GPT-6.2 Astra (high) comparison](reports/pair_analysis/gpt-6.3-astra-high__vs__gpt-6.2-astra-high__comparator_v2_eval_v5_astra63_vs_astra62_20261211_n50__subjective_v5_habits_range_evidence16_compact.md) examines how the two models tell stories from the same 50 briefs. The leaderboard includes the original 20 matched prompts. The [head-to-head results](reports/pair_analysis/gpt-6.3-astra-high__vs__gpt-6.2-astra-high__comparator_v2_eval_v5_astra63_vs_astra62_20261211_n50__quantitative.md) include 30 more prompts selected for this comparison.

Qwen 4 Max (high) won all 50 matched prompts against Qwen 3.8 Max at the story-level margin threshold. Three critics read all 50 pairs, and judges returned all 300 planned scores. Three of the sampled Qwen 3.8 Max stories were completed on retry. [Qualitative comparison](reports/pair_analysis/qwen4-max-high__vs__qwen3.8-max__comparator_v2_eval_v5_qwen4_vs_qwen38_20261118_n50__subjective_v5_habits_range_evidence16_compact.md) · [Quantitative report](reports/pair_analysis/qwen4-max-high__vs__qwen3.8-max__comparator_v2_eval_v5_qwen4_vs_qwen38_20261118_n50__quantitative.md)

The [GPT-6.2 Astra (high) versus GPT-6 Astra (high) qualitative comparison](reports/pair_analysis/gpt-6.2-astra-high__vs__gpt-6-astra-high__comparator_v2_eval_v5_astra62_vs_astra6_20261117_n50__subjective_v5_habits_range_evidence16_compact.md) covers 50 matched prompts. Astra 6.2 won 50, tied 0 and lost 0 at the story-level margin threshold. The [quantitative report](reports/pair_analysis/gpt-6.2-astra-high__vs__gpt-6-astra-high__comparator_v2_eval_v5_astra62_vs_astra6_20261117_n50__quantitative.md) uses 299/300 planned judgments. The original 20 prompts and 30 additional prompts each count once in the leaderboard.

The [Claude Fable 5.2 (high) versus Claude Fable 5.1 (high) qualitative comparison](reports/pair_analysis/claude-fable-5-2-high__vs__claude-fable-5-1-high__comparator_v2_eval_v5_fable52_vs_51_20261112_n50__subjective_v5_habits_range_evidence16_compact.md) examines recurring habits, range and narrative choices across 50 matched prompts, with blinded readings from three independent model families and Astra's synthesis. [Quantitative comparison](reports/pair_analysis/claude-fable-5-2-high__vs__claude-fable-5-1-high__comparator_v2_eval_v5_fable52_vs_51_20261112_n50__quantitative.md): 300/300 usable judgments, retaining the original 20 prompts and adding 30 unused prompts. Fable 5.2 wins 39, ties six and loses five at the story-level margin threshold. These additional comparisons support the focused report and are separate from the main leaderboard's intake sample.

The [Kimi K3.1 Pro (high) versus Kimi K3 qualitative comparison](reports/pair_analysis/kimi-k3.1-pro-high__vs__kimi-k3__comparator_v2_eval_v4_kimi_k31_vs_k3_20261024_n50__subjective_v5_habits_range.md) examines style, narrative control, recurring habits, and range across 50 matched prompts, with blinded readings from three independent model families. [Quantitative comparison](reports/pair_analysis/kimi-k3.1-pro-high__vs__kimi-k3__comparator_v2_eval_v4_kimi_k31_vs_k3_20261024_n50__quantitative.md): 300/300 usable judgments, retaining the original 20 prompts and adding 30 previously unused prompts. All 50 prompts now contribute to the leaderboard and head-to-head chart.

The [Gemini 4 Argon (high) versus Gemini 3.1 Pro Preview comparison](reports/pair_analysis/gemini-4-argon-high__vs__gemini-3.1-pro-preview__comparator_v2_eval_v4_gemini_argon_vs_gemini31_20261013_n50__quantitative.md) covers 50 matched prompts and 294/300 usable judgments. Argon wins all 50 at the story-level margin threshold; six unavailable judgments are excluded. These additional comparisons support the focused report and are separate from the main leaderboard's intake sample.

## Additional Results

### Evaluator Agreement

![Evaluator agreement matrix](images/inter_llm_comparison_evaluator_agreement.png)

The matrix includes earlier and newer evaluator models. Each number shows how similarly two evaluators scored the story pairs they both read. Values closer to 1 indicate stronger agreement; 0 means no consistent relationship, and negative values mean opposing scoring patterns. Orange indicates negative correlations, and blue indicates positive correlations. Blank cells lack enough varied judgments to calculate a correlation; the diagonal is omitted. Agreement on these stories does not establish evaluator accuracy.

GLM-5.1 / Muse Spark 1.1 (high): only two shared stories. [Shared-story counts](data/writing_astra63_20261211/evaluator_agreement.csv) accompany every evaluator pair.

### Word Count Compliance

![Story word counts](images/inter_llm_comparison_word_count_ci.png)

Each dot is one completed story; diamonds mark model averages. Thin vertical lines show uncertainty around the averages. The shaded band is the 600–800-word target. The chart includes 10,361 completed stories from all 26 displayed models. This measures length rather than writing quality.

Before the Mistral intake, six stories that exceeded 800 words were regenerated using their original prompts; the first replacement within 600–800 words was retained. The 12 comparisons that used a replaced story were rerun with the same evaluators and both story orders. The rankings and charts use these replacements.

### Combining Evaluations Over Time

Earlier and newer evaluators use the same instructions and scoring criteria. They have judged 1,200 of the same story pairs, covering all previously tested writer models. Different evaluator versions count separately, with one averaged judgment per evaluator on each story pair. Each story pair receives equal weight in the ranking. Ratings use a Thurstone statistical model with a correction for story presentation order.

The intervals reflect variation in completed comparisons. They do not account for how missing stories or judgments might change the scores, or how results would differ if only newer evaluators were used. Overlapping intervals mean small differences in rank may be uncertain.

---

## What Is Measured

Every story must meaningfully incorporate ten required elements:

- character
- object
- concept
- attribute
- action
- method
- setting
- timeframe
- motivation
- tone

Candidate combinations are proposed for coherence and originality, then independently rated. The strongest combination for each seed becomes a fixed brief used by every writer model. A typical brief might combine a neutron-star researcher, butterfly-wing dust, gradual change, a storm-damaged greenhouse, "after the flood," and kindled humility.

Evaluators reward integration rather than keyword inclusion: the required object should affect the plot, the motivation should produce a consequential choice, and the tone should shape the story's development. Both stories in every comparison answer the same brief, holding prompt difficulty constant. Evaluators also consider prose, coherence, character, originality, and overall effectiveness. The public score combines their choices; it is not an average 0-10 grade.

Because the combinations are pre-screened for creative potential, the benchmark measures story construction under deliberately combinable constraints—not completely free-form writing or recovery from arbitrary incoherent prompts.

---

## Method Summary

1. Generate stories in the benchmark format.
2. Build matched story-comparison prompts for models that wrote to the same required elements.
3. Show each pair in both story orders to reduce first- or second-position effects.
4. Repeat comparisons across evaluators and combine their choices.
5. When evaluator models change, compare their judgments on shared stories before combining results.
6. Calculate relative model scores and their uncertainty ranges.

---

## Qualitative Pair Reports

Each report describes its matched stories and evaluator panel. Reports retain the sources and evaluators used at the time.

[New Models Compared with Their Predecessors](reports/pair_analysis/new_models_compared_with_predecessors.md) collects eighteen release comparisons, including Gemini 4 Argon versus Gemini 3.1 Pro Preview, on a separate page.

New analyses give recurring writing habits, range and adaptability, and consistency separate treatment, with examples across different prompts. They examine repeated phrasing and story patterns as well as how flexibly each model changes its voice, tone, form, and narrative approach.

---

## Data, Stories, and Prompts

Story prompts are available under `prompts_wc/`, and generated stories under `stories_wc/<model>/`.

[Current ratings and chart data](data/writing_astra63_20261211/README.md) include machine-readable leaderboard scores and uncertainty intervals, direct head-to-head results, matched story-pair results, and evaluator diagnostics.

[Earlier benchmark data](data/README.md) links to the immutable August 23, 2026 data release. That archive contains the exact evaluator commentary for both story orders, excluded or superseded responses, and the accompanying source story and prompt texts.

---

## Archived Absolute Ratings

Earlier versions of this benchmark used absolute 0-10 rubric ratings rather than direct story comparisons. Those results remain historical context, but the current public quality ranking should use the pairwise comparison results above.

---

## Recent Updates

- December 11, 2026: Added GPT-6.3 Astra high.
- November 17, 2026: Added GPT-6.2 Astra high.
- November 16, 2026: Added Qwen 4 Max high and ByteDance Seed2.1 Pro.
- November 12, 2026: Added Claude Fable 5.2 high, Tencent Hy4 high, Step 5 Preview high, and Gemini 4 Carbon high.
- October 23, 2026: Added Kimi K3.1 Pro high.
- October 13, 2026: Added Gemini 4 Argon high.
- October 13, 2026: Added Muse Wonder high.
- October 8, 2026: Added Mistral Large 4 high.
- September 26, 2026: Added Claude Opus 5.5 high, Claude Opus 5 high, MiMo V2.6 Pro thinking, DeepSeek V4.1 Flash high, Gemini 3.8 Flash high, and Grok 4.7 high.
- September 5, 2026: Added GPT-6 Astra high, Muse Spark 1.3.
- September 2, 2026: Added Claude Fable 5.1.
- August 23, 2026: Published comparison data and written evaluations.
- August 20, 2026: Added Muse Spark 1.2 high, DeepSeek V4 Pro high, Qwen 3.8 Max, Gemini 3.7 Flash high, and Grok 4.6 high. Added predecessor reports.
- July 25, 2026: Added Claude Opus 5.
- July 18, 2026: Added Kimi K3, updated evaluators.
- July 14, 2026: Added GPT-5.6, Muse Spark 1.1 high, and Grok 4.5.
- July 9, 2026: Added Grok 4.5.
- June 9, 2026: Added Claude Fable 5.
- May 29, 2026: Added Claude Opus 4.8 high and xhigh.
- May 26, 2026: Ernie 5.1, Qwen 3.7 Max, Mistral Medium 3.5, and Grok 4.3 added.
- May 20, 2026: Added Gemini 3.5 Flash.
- Apr 29, 2026: Refreshed the leaderboard with newer models, including GPT-5.5, Kimi K2.6, DeepSeek V4 Pro, Xiaomi MiMo V2.5 Pro, Qwen 3 Max Preview, Gemini 3.1 Pro Preview, ByteDance Seed2.0 Pro, Qwen 3.6 Max Preview, and MiniMax-M2.7.

---

## Related Benchmarks

Multi-agent benchmarks:

- [PACT - Benchmarking LLM negotiation skill in multi-round buyer-seller bargaining](https://github.com/lechmazur/pact)
- [BAZAAR - Evaluating LLMs in Economic Decision-Making within a Competitive Simulated Market](https://github.com/lechmazur/bazaar)
- [Buyout Game - Multi-Agent Negotiation and Coalition Benchmark](https://github.com/lechmazur/buyout_game)
- [LLM Debate Benchmark](https://github.com/lechmazur/debate)
- [Public Goods Game Benchmark: Contribute & Punish](https://github.com/lechmazur/pgg_bench/)
- [Elimination Game: Social Reasoning and Deception Under Pressure](https://github.com/lechmazur/elimination_game/)
- [Step Race: Collaboration vs. Misdirection Under Pressure](https://github.com/lechmazur/step_game/)
- [LLM Persuasion Benchmark](https://github.com/lechmazur/persuasion)

Other benchmarks:

- [LLM Position Bias Benchmark](https://github.com/lechmazur/position_bias)
- [LLM Round-Trip Translation Benchmark](https://github.com/lechmazur/translation/)
- [Extended NYT Connections](https://github.com/lechmazur/nyt-connections/)
- [LLM Thematic Generalization Benchmark](https://github.com/lechmazur/generalization/)
- [LLM Confabulation/Hallucination Benchmark](https://github.com/lechmazur/confabulations/)
- [LLM Deceptiveness and Gullibility](https://github.com/lechmazur/deception/)
- [LLM Sycophancy Benchmark](https://github.com/lechmazur/sycophancy)
- [LLM Divergent Thinking Creativity Benchmark](https://github.com/lechmazur/divergent/)

Follow [@lechmazur](https://x.com/LechMazur) on X for other benchmarks and updates.
