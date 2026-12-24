# Gemini 4 Neon (high) on the story-writing benchmark

Neon scored **0.61** in the joint Thurstone fit. It won 26 of its 100
matched story pairs, tied 6 and lost 68 against 23 opponents. The sample
emphasized strong writers. Neon lost all 30 pairs against Opus 5.6,
GPT-6.3 Astra, Sonnet 5.6, Fable 5.2 and Qwen 4 Max.

| Gemini writer | Score | 95% bootstrap interval |
| --- | ---: | ---: |
| Gemini 4 Carbon (high) | 1.360 | 1.285–1.436 |
| Gemini 4 Neon (high) | 0.611 | 0.417–0.794 |
| Gemini 4 Argon (high) | 0.226 | 0.146–0.320 |

Neon trailed Carbon by 0.75 points. Against Carbon on 20 matched prompts,
Neon won 2, tied 3 and lost 15. The Argon score comes from the joint fit.
There was no direct Neon–Argon comparison.

[All ratings](ratings.csv) · [Matchups by writer](matchups.csv) · [Neon coverage](neon_coverage.csv) · [Direct margins](pair_stats.csv)

## How the writing differs

Give both models the same ten ingredients and they often imagine a similar
world. People work with their hands in rooms full of delicate instruments.
Metal, light and sound carry much of the description. **Brass appears in
281 Neon stories and 274 Carbon stories.** Just two of the 400 briefs
mention it. In 98 Neon stories, both “Mara” and “brass” appear.

The difference becomes clearer when the characters have to make a choice.
In the 20 matched pairs, Carbon often gives an object a very particular way
of working. Once you understand the rules, you can see what the character
stands to lose by using it. A small detail from the brief can determine
which choices are still open at the end. At times the explanation takes
up so much space that the people are harder to picture than their tools.

Neon is good at letting the reader discover something alongside a character.
In both stories where it beat Carbon, a person doing careful, ordinary work
uncovers a part of someone else's life that almost went unrecorded.
The reader gets to share the surprise. Elsewhere Neon often settles the
emotional question too early. Once a character starts to put something
back together, it's a fair bet that the work will help them make peace
with a loss. The last paragraph often spells out the relief the scene
has already conveyed.

These observations come from the 20 direct comparisons. The counts below
use all 400 stories from each model, written to the same 400 briefs.

### Favorite names and phrases

Mara appears in nearly one in three Neon stories. Mara or Maren appears
in 174 of 400 (43.5%), up from 96 in Carbon. Carbon's favorite name,
Oren, drops from 74 stories to eight. None of the six names below occurs
in any brief.

| Name or phrase | Carbon | Neon |
| --- | ---: | ---: |
| Mara | 48 | 131 |
| Maren | 49 | 43 |
| Clara | 47 | 40 |
| Elias | 13 | 36 |
| Julian | 68 | 35 |
| Oren | 74 | 8 |
| the center of the | 48 | 45 |
| for the first time | 17 | 39 |
| at the center of | 30 | 31 |
| and stepped into the | 2 | 13 |
| stepped back into the | 1 | 10 |

“The center of the” was the most common four-word phrase for both models.
Neon used “for the first time” in 39 stories, including 21 where it
appeared in the last paragraph. The two models also have a fondness for
coat pockets. “Coat pocket” appeared in 56 Neon stories and 20 Carbon
stories, though none of the briefs mentioned one.

The [name candidates](names.csv) and [four- to eight-word phrases](phrases.csv)
count a term once per story. Name extraction can also pick up surnames,
places and other capitalized words. Phrases stay within a sentence and
exclude wording supplied by that story's brief. The [selected vocabulary](vocabulary.csv)
table gives both raw and prompt-filtered counts, plus the number of
stories with each term in the final paragraph.

### Pace and voice

| Measure across 400 stories | Carbon | Neon |
| --- | ---: | ---: |
| Median words per story | 757 | 752 |
| Median paragraphs per story | 5 | 6 |
| Stories with double-quoted text | 77 | 110 |
| Words in double quotes | 2,908 | 5,713 |
| Stories containing “whispered” | 48 | 97 |
| Stories containing “softly” | 117 | 184 |
| Stories containing “slowly” | 72 | 138 |
| Stories containing “finally” | 117 | 186 |
| Stories containing “smiled” | 18 | 59 |
| Exclamation marks | 6 | 0 |

Neon gives its characters more opportunities to speak, but its stories
are remarkably quiet. Across more than 300,000 words it never uses an
exclamation mark. Even the smiles tend to come on cue. Of the 59 stories
that use “smiled,” 42 use it in the last paragraph.

The [per-story measurements](prose.csv) count nonempty lines as
paragraphs. Quoted words include inscriptions and other quoted language
as well as speech. The counts describe writing habits. They do not
establish why a judge preferred one story.

## Generation and judging

The native Gemini batch run produced 400 accepted stories in 400 calls
across 41 batches. All stories met the requested 600–800 words on the
first attempt. Lengths ranged from 690 to 792 words, with a median of
752 and a mean of 751.14. No prompts were refused.

The [100 comparisons](neon_coverage.csv) used 92 distinct prompts.
Three judges from different families compared each pair in both orders.
Neither writer's family was eligible. All 600 calls returned. The existing
format checks recovered 17 of 22 flagged responses without changing the
scores or sending more requests. Five orders failed validation, three
from GLM-5.4 and two from Qwen 4 Max. The reverse order was valid in all
five cases. All 100 pairs retained three judges. There were 95 pairs
with six usable judgments and five with five.

The [joint analysis](pair_story.csv) retains all 144,028 earlier
judgments and adds 595, giving 144,623 judgments on 22,200 matched pairs
across 76 writers. The 95% intervals use 300 bootstrap samples. All
scores here come from that same fit. The [earlier results](../writing_glm54_20261221/README.md)
remain available separately.

## All writer scores

| Rank | Model | Comparison score | Estimated win chance | 95% bootstrap interval |
| ---: | --- | ---: | ---: | --- |
| 1 | **Claude Opus 5.6 (high)** | 4.503 | 97% | 4.393 to 4.609 |
| 2 | GPT-6.3 Astra (high) | 4.087 | 95% | 4.015 to 4.164 |
| 3 | GPT-6.2 Astra (high) | 4.030 | 94% | 3.953 to 4.094 |
| 4 | **Claude Sonnet 5.6 (high)** | 3.667 | 92% | 3.524 to 3.821 |
| 5 | Claude Fable 5.2 (high) | 3.297 | 90% | 3.229 to 3.363 |
| 6 | Qwen 4 Max (high)⁂ | 3.265 | 89% | 3.203 to 3.344 |
| 7 | Claude Fable 5.1 (high) | 3.241 | 89% | 3.157 to 3.318 |
| 8 | Claude Opus 5 (xhigh) | 3.176 | 89% | 3.117 to 3.236 |
| 9 | Claude Opus 5.5 (high) | 3.022 | 87% | 2.961 to 3.090 |
| 10 | GPT-6 Astra (high) | 2.884 | 86% | 2.826 to 2.938 |
| 11 | Claude Opus 5 (high) | 2.774 | 85% | 2.670 to 2.881 |
| 12 | GLM-5.3 (max) | 2.337 | 81% | 2.268 to 2.420 |
| 13 | Claude Fable 5 (high)§ | 2.324 | 80% | 2.251 to 2.395 |
| 14 | **GLM-5.4 (max)** | 2.105 | 78% | 1.938 to 2.269 |
| 15 | Kimi K3.1 Pro (high) | 2.089 | 78% | 2.019 to 2.157 |
| 16 | GPT-5.6 Sol (xhigh) | 1.938 | 76% | 1.859 to 2.008 |
| 17 | GPT-5.5 (xhigh) | 1.908 | 76% | 1.841 to 1.972 |
| 18 | Kimi K3 | 1.840 | 75% | 1.764 to 1.908 |
| 19 | Tencent Hy4 (high) | 1.783 | 74% | 1.705 to 1.856 |
| 20 | GPT-5.6 Sol (high) | 1.749 | 74% | 1.658 to 1.815 |
| 21 | GPT-5.4 (medium) | 1.428 | 70% | 1.279 to 1.565 |
| 22 | GPT-5.4 (xhigh) | 1.422 | 70% | 1.327 to 1.533 |
| 23 | Gemini 4 Carbon (high) | 1.360 | 69% | 1.285 to 1.436 |
| 24 | Muse Wonder (high) | 1.337 | 69% | 1.277 to 1.406 |
| 25 | **Mistral 5 Flash (high)** | 1.262 | 68% | 1.038 to 1.541 |
| 26 | Claude Opus 4.7 (high)† | 1.234 | 67% | 1.126 to 1.341 |
| 27 | **Step 5 (high)¹** | 1.127 | 66% | 0.920 to 1.334 |
| 28 | Claude Sonnet 4.6 Thinking 16K | 1.123 | 66% | 1.008 to 1.218 |
| 29 | **MiniMax M4 (high)** | 0.992 | 64% | 0.754 to 1.232 |
| 30 | Xiaomi MiMo V2.6 Pro (thinking)※ | 0.929 | 63% | 0.838 to 1.033 |
| 31 | **Gemini 4 Neon (high)** | 0.611 | 59% | 0.417 to 0.794 |
| 32 | Claude Opus 4.6 Thinking 16K | 0.589 | 58% | 0.399 to 0.756 |
| 33 | Claude Opus 4.8 (xhigh) | 0.239 | 53% | 0.134 to 0.357 |
| 34 | Muse Spark 1.1 (high) | 0.235 | 53% | 0.129 to 0.339 |
| 35 | Gemini 4 Argon (high) | 0.226 | 53% | 0.146 to 0.320 |
| 36 | Muse Spark 1.3 (high) | -0.032 | 49% | -0.104 to 0.036 |
| 37 | GLM-5.2 (max) | -0.079 | 49% | -0.187 to 0.024 |
| 38 | DeepSeek V4 Pro (high) | -0.123 | 48% | -0.204 to -0.052 |
| 39 | Grok 4.7 (high) | -0.206 | 47% | -0.378 to -0.054 |
| 40 | GPT-5.2 (medium) | -0.207 | 47% | -0.383 to -0.084 |
| 41 | Claude Opus 4.8 (high)‡ | -0.273 | 46% | -0.404 to -0.160 |
| 42 | Step 5 Preview (high) | -0.428 | 44% | -0.525 to -0.337 |
| 43 | Gemini 3.8 Flash (high) | -0.436 | 43% | -0.520 to -0.343 |
| 44 | Qwen 3.8 Max¶ | -0.439 | 43% | -0.535 to -0.342 |
| 45 | Kimi K2.6 | -0.452 | 43% | -0.567 to -0.349 |
| 46 | Muse Spark 1.2 (high) | -0.593 | 41% | -0.700 to -0.473 |
| 47 | MiniMax-M3 | -0.656 | 40% | -0.755 to -0.541 |
| 48 | DeepSeek V4.1 Flash 1214 (high) | -0.721 | 39% | -0.811 to -0.624 |
| 49 | Mistral Medium 3.1 | -0.923 | 36% | -1.084 to -0.788 |
| 50 | ByteDance Seed2.1 Pro | -0.942 | 36% | -1.029 to -0.842 |
| 51 | DeepSeek V4.1 Flash (high) | -1.060 | 35% | -1.175 to -0.972 |
| 52 | DeepSeek V4 Pro Preview | -1.076 | 34% | -1.179 to -0.967 |
| 53 | Xiaomi MiMo V2.5 Pro | -1.219 | 32% | -1.342 to -1.102 |
| 54 | Qwen 3 Max Preview | -1.222 | 32% | -1.383 to -1.041 |
| 55 | Qwen3.8-27B^ | -1.229 | 32% | -1.346 to -1.111 |
| 56 | Gemini 3.7 Flash (high) | -1.258 | 32% | -1.382 to -1.133 |
| 57 | Qwen 3.6 Max Preview | -1.468 | 29% | -1.593 to -1.330 |
| 58 | GLM-5.1 | -1.563 | 28% | -1.730 to -1.392 |
| 59 | Kimi K2.5 Thinking | -1.620 | 27% | -1.798 to -1.442 |
| 60 | Xiaomi MiMo V2 Pro | -1.750 | 26% | -1.966 to -1.556 |
| 61 | Baidu Ernie 5.1 | -1.765 | 25% | -1.875 to -1.660 |
| 62 | Mistral Large 4 (high) | -2.160 | 21% | -2.248 to -2.073 |
| 63 | Gemma 4 31B Reasoning | -2.309 | 19% | -2.379 to -2.235 |
| 64 | Mistral Large 3 | -2.309 | 19% | -2.420 to -2.185 |
| 65 | ByteDance Seed2.0 Pro | -2.441 | 18% | -2.541 to -2.340 |
| 66 | Gemini 3.5 Flash | -2.514 | 17% | -2.609 to -2.419 |
| 67 | Gemini 3.1 Pro Preview | -2.696 | 15% | -2.795 to -2.603 |
| 68 | Qwen 3.6 Plus | -2.815 | 14% | -2.999 to -2.656 |
| 69 | Mistral Medium 3.5 | -2.940 | 13% | -3.030 to -2.844 |
| 70 | Qwen 3.7 Max | -3.191 | 11% | -3.304 to -3.067 |
| 71 | DeepSeek V3.2 | -3.399 | 10% | -3.637 to -3.133 |
| 72 | Grok 4.6 (high) | -3.433 | 9% | -3.598 to -3.260 |
| 73 | GPT-OSS-120B | -3.515 | 9% | -3.591 to -3.421 |
| 74 | MiniMax-M2.7 | -4.287 | 5% | -4.427 to -4.141 |
| 75 | Grok 4.3 | -4.777 | 3% | -4.947 to -4.592 |
| 76 | Grok 4.5 (high) | -5.610 | 1% | -5.713 to -5.518 |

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
