# LLM Creative Story-Writing Benchmark

This benchmark compares short stories written to the same constrained creative briefs. Separate evaluator models read matched stories in both orders and judge which is better. Their judgments produce relative scores for each writer model.

Higher ratings mean stronger estimated performance within this comparison set. Scores are centered at zero across all writer models in the comparison set.

## Current Results

![Comparison ratings](images/inter_llm_comparison_thurstone_ratings.png)

The ranking combines judgments from earlier and newer evaluator models. It covers **69 writer models**, **1,219 direct model pairings**, **21,629 distinct story pairs**, and **141,204 judgments**. Each direct model pairing can include stories from multiple matched prompts. The chart shows 26 selected models; the table lists every rated model with its overall rank.

The shaded ranges show how much scores vary across 300 resamples of stories and evaluators (bootstrap). The table gives the 95% bootstrap intervals. Estimated win chance is a model's average predicted probability of beating another model in the full comparison set.

### Leaderboard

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

Striped bars and badges identify incomplete story sets. Quality comparisons concern completed stories. The latest evaluations returned 61,697/61,890 planned judgments; 193 unavailable judgments are excluded from the scores. The Opus 5.5 high versus Opus 5 high comparison covers 50 matched prompts, with 298/300 usable judgments.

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

DeepSeek V4.1 Flash 1214 (high) completed 400/400 prompts within the 600–800-word target. Three evaluators judged each matchup in both story orders. Across 26 opponents and 520 matched story pairs, 3,120 of 3,120 planned judgments were usable. [Comparison coverage](data/writing_flash1214_20261214/flash1214_matchup_coverage.csv).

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

GLM-5.1 / Muse Spark 1.1 (high): only two shared stories. [Shared-story counts](data/writing_flash1214_20261214/evaluator_agreement.csv) accompany every evaluator pair.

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

[Current ratings and chart data](data/writing_flash1214_20261214/README.md) include machine-readable leaderboard scores and uncertainty intervals, direct head-to-head results, matched story-pair results, and evaluator diagnostics.

[Earlier benchmark data](data/README.md) links to the immutable August 23, 2026 data release. That archive contains the exact evaluator commentary for both story orders, excluded or superseded responses, and the accompanying source story and prompt texts.

---

## Archived Absolute Ratings

Earlier versions of this benchmark used absolute 0-10 rubric ratings rather than direct story comparisons. Those results remain historical context, but the current public quality ranking should use the pairwise comparison results above.

---

## Recent Updates

- December 14, 2026: Added DeepSeek V4.1 Flash 1214 high.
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
