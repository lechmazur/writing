# GPT-6.3 Astra (high) vs. GPT-6.2 Astra (high): comparative writing analysis

Focus model: `gpt-6.3-astra-high`. Comparison model: `gpt-6.2-astra-high`. Direct-comparison scope: `comparator_v2_eval_v5_astra63_vs_astra62_20261211_n50`.

## In one paragraph

Given the same short-fiction prompts, GPT-6.3 Astra and GPT-6.2 Astra reach for similar material (family wounds, inherited objects, a record that needs correcting) but build very different stories from it. GPT-6.3 Astra writes in quick one-line beats, turns a strange premise into a rule the reader can follow step by step, and closes on a neat callback that lands like a punchline [C002]. Its stories are lucid, funny and warm, but they bend toward family rescue. Asked to write about a mother who has traveled abroad to end her life, it has her wake up changed in the first sentence and come home to see the ice go out once more [C055]. GPT-6.2 Astra writes dense paragraphs that hold motive and cost together. In its version the mother stays at the clinic, and the daughter's act of love is covering the doctor's pen before he records a change of heart that never came. When its iron nurse stays to comfort one dying child, six others die unrescued, and the story refuses to call that a fair price [C031]. The older model's weakness is clarity: its compression sometimes leaves the action hard to picture [C042]. The newer model is usually the easier and more satisfying read; the older one is more often the one that refuses to soften what happened.

## Quantitative context

Across 50 matched prompts, the focus model recorded 25 wins, 14 ties, and 11 losses at the ±0.5 tie threshold. Its mean signed margin was +0.401 ± 0.299 (95% normal half-width).

Observed evaluator judgments: 300.

Mean lengths were 742.3 and 735.4 words; the correlation between length difference and margin was +0.034.

## Comparative portrait

Both models were run at the "high" setting. GPT-6.3 Astra is the newer model and GPT-6.2 Astra the older one. They share more than their surfaces suggest:

- Both repeatedly turn briefs into family-wound-and-repair stories [C008][C023][C061].
- Both make documents and official categories into moral instruments [C009].
- Both complete abstract revelations through manual or cooperative work [C046].
- On some matched prompts they produce near-identical sentence frames and images [C043].

The difference lies in how each builds on that common repertoire.

**GPT-6.3 Astra builds instruments and operates them.**
- It turns required elements into a device with an explicit rule. A narrator, usually in the first person, then runs that device to extract a hidden fact [C001][C006].
- Its plots move as clue chains: an interpretation triggers an action, and the result confirms the interpretation [C062].
- Its prose advances in isolated beat paragraphs [C037].
- Its endings are callbacks that reverse who uses an object or what it means [C010].
- Moral consequence usually contracts into a two-person relationship [C020][C044].
- Harm tends to be placed outside the core family and resolved into reunion [C013][C050].

**GPT-6.2 Astra embeds the same elements in a social web.**
- It places them inside labor economies, institutions, and personal complicity [C013][C031][C050].
- Its revelations are usually the protagonist correcting her own misreading or her own project [C003][C063].
- Knowledge is spread across neighbors, who correct the expert [C067].
- It writes in dense, folded paragraphs [C037].
- Its endings step aside, hand authority onward, or leave a visible residue of harm [C005][C016][C034].
- Its compression sometimes blurs physical action [C006][C042][C051].

**Quantitative context.**
- Across 50 matched story pairs and 300 evaluator judgments, GPT-6.3 Astra won 25, tied 14, and lost 11 (at ±0.5).
- The mean margin was +0.401 with a 95% CI half-width of 0.299; the median was +0.508.
- Mean lengths were nearly identical (742 vs 735 words). The correlation between length difference and margin was +0.034 in this sample.
- Mean evaluator disagreement (0.706) and AB/BA order sensitivity (1.424) are large relative to the margin. The average advantage for the newer model is modest relative to those variations.
- Several critic readings judged GPT-6.2 Astra the more socially and institutionally perceptive writer. That tension runs through this report.

## Does either model seem smarter?

"Seems smarter" here means a reader impression produced by writing choices. It does not measure general intelligence. The impression splits by component, and neither model leads on all of them.

**Causal and structural foresight.**
- *GPT-6.3 Astra is more legible.* It states the rule, then cashes it out step by step:
  - "With every word spoken, every crystal added a layer" (0040) [C006];
  - fourteen years of delay reinterpreted as "a simple case of lost property" (0106) [C062];
  - a literal right-angle weave for "orthogonal approaches" (0317) [C042];
  - a working-memory rule with a forgery safeguard (0210) [C051].
- *GPT-6.2 Astra is more rigorous where a brief requires analysis.* It validates a model against an unused winter's toll book and reports its misses (0065) [C026][C067]. It lets a pump operator correct the protagonist's inference about river flow (0348) [C067]. It integrates a recurrence argument into an appeal (0073) [C026].
- This comparison is partly prompt-driven [C026].
- GPT-6.2 Astra's compression also produces real opacity: the skin-walled sanctuary (0179) [C006], the calf rescue (0078) [C042], and a book-lift too small for the children who climb into it (0108) [C051].

**Psychological and social inference.** This is GPT-6.2 Astra's clearest advantage, and it has panel support across several readings:
- Inez refuses to treat a plausible motive as evidence: "what a woman might do for eight households was not necessarily what this woman had done" (0123) [C011].
- A brother stops going for his Saturday paper after a humiliating civic compromise (0396) [C013].
- An audience claps "uncertainly" because some exploited children show no visible injury (0108) [C050][C068].

GPT-6.3 Astra's psychological acuity is real but concentrated in two-person scenes:
- "the old, shameful relief of having a technical problem to solve" (0348) [C032];
- "I had forgotten I said that" (0226) [C020];
- a narrator who realizes she gave herself months to absorb a truth she was about to spring on someone else (0008) [C049].

**Conceptual compression.**
- GPT-6.2 Astra turns concepts into procedures with winners and losers. Its redemption rite carries a distribution rule (0171), and it sees that an answer book would kill the openness it claims to buy (0317) [C041]. It designs reusable interfaces rather than single rescues (0065, 0196) [C029].
- GPT-6.3 Astra's compression is affordance: a private code becomes rescue equipment [C062].

**Constraint synthesis.**
- GPT-6.2 Astra absorbs awkward prompt phrases into world-native thought. "Retrocognitively trapped" becomes "trapped in backward sight" [C033][C014], and it glosses or ironizes the mandated motive [C025].
- GPT-6.3 Astra more often splices the phrase verbatim inside a form, job statement, or lesson [C014][C033][C038].

**Restraint and reader trust.**
- GPT-6.2 Astra more often enacts its correction. In 0397 the daughter puts her hand over the doctor's pen [C066].
- GPT-6.3 Astra more often names the meaning, though economically [C066].
- Both have surface proxies the panel explicitly discounted. Whitespace makes GPT-6.3 Astra look controlled; dense subordinate clauses and antitheses make GPT-6.2 Astra look deep [C037][C045].

**Net impression.**
- Readers who weight social and institutional consequence will find GPT-6.2 Astra more perceptive [C013][C031][C050][C068].
- Readers who weight causal clarity and timing will find GPT-6.3 Astra more controlled [C006][C042][C062].
- The evaluator outcomes lean toward GPT-6.3 Astra's profile. The critic panel's "maturity" impressions lean toward GPT-6.2 Astra's.

## Narrative reasoning and aesthetic judgment

**What endings preserve.**
- GPT-6.2 Astra tends to keep a remainder:
  - a sister hands the dry shirt "to me rather than to him" (0179) [C005];
  - Ada's release comes with an admission of vengeful pleasure, and the commandant still dies (0090) [C007];
  - a dying mother's wish is not revoked by improved care (0397) [C064].
- GPT-6.3 Astra more often converts discovery into reciprocity or play. In 0090, "Get some string" turns lightness into communal play [C007].
- This is a tendency, not a rule. GPT-6.2 Astra's 0106 ends in exuberant reunion, and GPT-6.3 Astra's 0090 keeps sixty years of abandonment [C007].
- **Minority reading:** read_05 argued the reverse for its packet. There, GPT-6.3 Astra's endings leave damage visible (the vanished portrait in 0228, the substituted pupil in 0073), while GPT-6.2 Astra installs durable continuance [C028]. This reading is well supported for those stories and should not be erased.

**Scale of consequence.**
- GPT-6.2 Astra widens resolution outward into institutions and communities: Siv signs the town's debt and records her own complicity (0296) [C020]; a heroic statue becomes a child-operated fish (0195) [C044].
- GPT-6.3 Astra contracts resolution into a dyad sealed by a gesture [C020][C044].
- There are counterexamples on both sides: GPT-6.3 Astra's 0084 and 0167, and GPT-6.2 Astra's 0102 [C020][C044].

**Who holds knowledge.**
- GPT-6.3 Astra often runs an "epistemic relay." The narrator has the apparatus, but Mother, a lover, or a companion supplies the decisive reorientation, as in "Show me inside that one" (0065) [C027].
- GPT-6.2 Astra keeps the protagonist continuously responsible for the intervention [C027], yet distributes the evidence across neighbors' partial records [C067].

**Polarity of official text.** Both writers hinge plots on labels, but with opposite moral valence.
- For GPT-6.3 Astra, writing on an official form works immediately and decisively: PROVISION OF BLANKETS IN EXTREME COLD, ONE NEW THING [C033].
- For GPT-6.2 Astra, labels, surveys, and charters are suspect and must be audited:
  - "thirty roofs" changed to "households" (0307) [C050][C052];
  - a stenographer who knows "what a person said and what somebody thought would look better on paper" (0397) [C052].

**Sensory channel.** In one reading, GPT-6.2 Astra resolved through slow visual decipherment (raking light, a developing print), while GPT-6.3 Astra resolved through sudden sound (a radio voice, a replayed hour) [C019]. The tendency has reversals and is partly brief-driven [C019].

**Process versus single insight.**
- One reading credited GPT-6.3 Astra with dramatizing repair as a process: a failed preservation scheme is redesigned as living grafting (0336) [C049].
- Another found GPT-6.2 Astra more willing to revise the goal itself rather than the means [C063].
- Both readings hold for their stories.

## Recurring and repetitive writing habits

**Text counts.** Across the 50 matched prompts, the median story had 33.5 paragraphs in GPT-6.3 Astra and 10.5 in GPT-6.2 Astra. The stories contained 0 and 135 semicolons respectively. Paragraphs are separated by one or more blank lines. The paragraph ranges and punctuation counts below were checked directly against the texts, including the figures in the claim ledger.

**Full writing sample.** Across all 400 stories per model, the median paragraph count was 35 for GPT-6.3 Astra and 10 for GPT-6.2 Astra. The corresponding semicolon totals were 8 and 977. In 315 openings by 6.3 and 116 by 6.2, the text before the first sentence-ending punctuation includes at least one of the words “I,” “my,” “we” or “our.” The name Nell appears in 142 stories by 6.3 and 99 by 6.2. These counts use the complete writing sample. The blinded readings and direct judgments cover 50 prompts.

**Counting rules.**
- Recurrence is deduplicated by writer and story ID.
- read_11 and read_12 are second readings of stories already in other packets. Their agreement with earlier readings is replication, not added occurrences.
- Packet-level n/N figures are reported only where that reading checked all five stories. Otherwise examples are listed and frequency is marked as not measured.

### GPT-6.3 Astra: sentence and paragraph level

1. **Beat paragraphs and declarative fragments.**
   - Examples: "She was good." (0055) and "I took the table." (0179) [C002]; "The dot stayed round." (0141) and "Father was in there." (0282) [C037]; "Mine made six." (0008) and "Four hands." (0195) [C045].
   - Full-packet counts:
     - 5/5 in read_03, at 27–40 paragraphs per story [C016];
     - 5/5 in read_06, at 33–49 [C033];
     - 5/5 in read_09, at 29–52 [C053];
     - 5/5 in read_12, at 33–52 with no semicolons in any of the five [C069].
   - read_07 states that every one of its stories uses the device. Its 0317 runs longer continuous paragraphs, so the habit is attenuated there [C037].
   - Frequency in the remaining packets was not measured.
   - *Effect:* excellent timing. Read in sequence, though, "every climax and ending lands on the same staccato cadence" [C053].
2. **The deadpan undercut.** A confident or idealistic setup paragraph is punctured by a one-line deflation.
   - Examples: "Unfortunately, I'd spent the better part of a year demonstrating that we'd go hungry" (0065). The exact phrase "spent the better part of" also appears in 0040 [C069].
   - The same two-step appears in a grieving chemist's "It took me three weeks" (0348) and in 0150 [C072].
   - In read_10 the same shape carries institutional satire: "By twenty I knew what distressed the company" (0039) [C057].
   - read_12 counted the undercut in 5/5 of its stories [C069].
3. **Paradoxical confessional hook openings.** read_10 counted 5/5 [C058]:
   - "I used to sweeten the mail for a living" (0039);
   - "On the island where I was born, we used to finish journeys for the dead" (0150);
   - "For nearly two years my father believed I sold buttons" (0242).

   The hook's function varies (confession of error, custom, family joke), but every story sounds like the same raconteur starting a yarn [C058].
4. **Repetition with variation as the emotional turn.**
   - "Three times I stopped beside a running stream. Three times I put the stopper back" (0296).
   - The "At eight… at one minute to eight" loop that the ending varies (0138) [C022].

   This is a genuine structural tool. The 0226 instance is prompt-shaped [C022].
5. **ALL-CAPS display text at turning points.** Examples are WHO RODE THIS TRAIN? (0156) and ONE NEW THING (0359); read_06 counted 4/5 [C033]. Also THE FREQUENCY OF BELONGING written in red ink (0084) [C025].
6. **Small recycled furniture (candidate habits, lower weight).**
   - Sound felt "in the teeth": 0080 and 0226 [C022]. A further instance, "cold enough to hurt my teeth," appears in 0150 [C060].
   - Comic official trousers: 0084 unprompted, 0226 inside required verse [C022].
   - The name Kit: 3/5 in read_07 [C038].
   - Pears: 3/5 in read_10 [C058].
   - The number eleven: 3/5 in read_10 [C058]. "Eleven" also appears in GPT-6.2 Astra's quoted text ("for eleven years," 0084 [C023]; "eleven years of silence," 0195 [C045]), so it is not a reliable differentiator.

### GPT-6.3 Astra: story level

7. **Curtain-line callback endings.**
   - read_01 counted 5/5 endings on a one-line reversal of an earlier image: "We've been singing it much too slow" (0191) [C002].
   - read_06 counted 5/5 curtain lines [C034]; read_09 counted 5/5 clipped closing beats [C053]; read_12 counted 5/5 buttons [C069].
   - At its best the callback reverses a relationship. The bicycle the narrator "hated" becomes the sister's belated teaching. The procedural umbrella becomes "I thought I might sit here and mind your umbrella while you go in" (0369) [C010].
   - At its most formulaic it is "crisis, clever device, callback punchline" [C039 limitation].
8. **In-world authority frames as containers for prompt phrases.** This habit appears across several packets, and its function stays constant.
   - Forms: "under Special Aptitudes, the imperial examiner had written 'reactively visionary'" (0135) [C014].
   - Job statements: "My job is to teach these children to map empathy onto action" (0396). Exact job-definition openers appear in 2/5 of read_03 [C014].
   - Verbatim splices into legal rules: "retrocognitively trapped" (0028) [C033].
   - Classroom glosses (3/5 in read_07): "Every schoolchild knew," "Any schoolchild can make this ephemeral compass," "At school we'd learned about transitional objects" [C038].
   - An official classification entry resolves 3/5 plots in read_06 [C033].
   - A counterexample: in 0330 GPT-6.3 Astra dramatizes "interpret silence as possibility" without pasting the phrase [C014].
9. **The parent–child restoration chassis.**
   - read_03 found an unprompted parent–daughter devotion arc with the phrase "my daughter" in 5/5 stories, including a peacekeeper brief and an exile-archive brief [C015].
   - read_09 found a 5/5 "domestic-rule comfort" arc. An early household code solves the crisis and returns symmetrically at the close: the radiator knock in 0397, the braid in 0307 [C053].
   - This is the habit most likely to make different briefs interchangeable [C015][C017].
10. **Stitched recognition token (candidate).** A mother's yellow embroidery identifies a child taken by an institution, with near-identical syntax:
    - "so I could tell mine from the others in the cloakroom" (0040);
    - "so my younger boy could tell his coat from his brother's" (0179).

    It occurs in 2/5 stories in one packet [C003].

### GPT-6.2 Astra: sentence and paragraph level

1. **Dense folded paragraphs with semicolon hinges.**
   - Paragraph counts: 6–11 per story in read_03 [C016], 7–13 in read_06 [C033], 5–14 in read_09 [C053], and 7–13 with 3–6 semicolons in every story in read_12 [C069].
   - Example: "I had signed both sheets; I had not volunteered that the hour was my choice" (0348) [C069].
   - Paired semicolon anaphora: "Every boat they finished…; every boat they failed to sell…" (0080), recurring in 0084 [C021].
   - Because isolated short paragraphs are rare, a break in read_09, "When my father rang for Lady Linn, what came up was the sea" (0108), lands as a jolt [C053].
2. **The corrective antithesis ("not A, but B").** This is the most cross-packet-verified sentence habit for either writer.
   - read_06 counted 5/5 as a pivot, versus 0/5 for GPT-6.3 Astra [C033]:
     - "The nurse had not failed to finish it; the city had failed to give it a name" (0028);
     - "not with anybody forgiving anybody, but with the school janitor…" (0348);
     - "not the song but the listening" (0359).
   - read_09 counted 5/5 motive negations, including exact "not because… but because" in 0016 and 0210, versus 0/5 for GPT-6.3 Astra [C052].
   - read_08 adds 0102, 0195, and 0336 [C045].
   - *Effect:* conceptual clarity. The risk is that an insight feels "verbally settled before the reader has worked through it" [C045], and the same syntax makes a contemporary chemist and a mythic narrator sound alike [C033].
3. **The belief-revision clause.**
   - "What he had mistaken for rain" (0040), "what she had taken for solid concrete" (0054), "What I had forgotten was who had wound the box" (0179). read_01 counted this late "taken for / mistaken for / forgotten" correction in 5/5 [C003].
   - "Kit had imagined… now she saw" (0084). read_04 counted the looser form in 4/5, with 0296 an examined nonmatch [C021].
   - The device changes function: in 0054 it marks a technical discovery, in 0179 a reparative memory [C003].
4. **The deflating appositive and the self-image deflation.**
   - "an astonishing error of judgment for an immortal to have made" (0138);
   - "a profession she imagined required a spoon and unlimited time" (0080) [C021][C025];
   - a "grand fellow in a good coat" deflated into carrying the box and keeping quiet (0039) [C059].

   GPT-6.2 Astra can suppress this wit when the tone is grave, as in 0296 [C021].
5. **Timeframe-first openings.** The timeframe phrase is required by the brief; its placement is the habit.
   - 4/5 in read_07 ("At midnight, with the franchise buyer asleep…" in 0317) [C039].
   - 4/5 in read_10 ("On the first dry morning of storm season, Nell Voss…" in 0132; "On the first morning of the excavation, Ada…" in 0150) [C059].
6. **Candidate micro-formulas (2/5 each in single packets).**
   - "My mother… used to call me symphonically minded" (0348) and "Her mother used to call her synesthetically blessed" (0359) [C033].
   - "said, almost crossly" / "almost merrily" (0120, 0039) [C059].
   - A chip "like a tooth" paired with an older craftsman whistling through gapped teeth (0156, 0359) [C034].
   - Onions as domestic ballast: "Glass came up through the snow like spring onions" (0028); "small pale ambitions" (0303) [C034].

### GPT-6.2 Astra: story level

7. **Record audits and ledgers as resolution.**
   - Misleading labels, surveys, charters, or transcripts are corrected in 4/5 of read_09 [C052].
   - Shared rotas, ledgers, name rolls, or map-pin budgets resolve conflict in 5/5 of read_12 [C070].
   - Authoritative records are revised and authority handed on in 3/5 of read_07 [C039].
8. **The self-silencing expert.**
   - The protagonist nearly delivers a corrective or ironic remark and swallows it. read_12 counted 4/5, with nearly identical closing syntax: "She nearly told him the gearing he would need" (0065) and "I nearly told him it was evidence" (0348) [C070].
   - In isolation this reads as humane restraint. Across stories it is a closing tic [C070].
   - Related withdrawal endings:
     - "the immense satisfaction of knowing it is not for me" (0257);
     - "stepped aside so her brother could see the plan" (0396). read_03 counted withdrawal or non-possession endings in 4/5 [C016].
     - Mute gestures such as "She left the shoes" (0055) and "I held it open and he put his arms through" (0179). read_01 counted these in 4/5 [C002].
     - Custody handed to a child or apprentice in 3/5 of read_06 [C034].
9. **The mill/foundry world and the dead-parent record.**
   - An unprompted industrial mill or foundry backdrop appears in 4/5 of read_12 [C070].
   - A dead parent whose record shapes the plot appears in 4/5 of read_07 [C039].
10. **A closed name pool.**
    - Every named character in read_09 comes from {Ada, Linn, Nell} [C052].
    - Three unrelated Adas appear in read_08 [C047], and Alma appears twice in read_01 [C003].
    - The names do not carry recycled characters [C047].

### Shared habits, and self-chosen versus prompted repetition

Several habits belong to both models and therefore do not distinguish them:
- the family chassis [C008][C023][C061];
- paperwork as a moral instrument [C009];
- revelation completed by handwork [C046];
- the Nell, Kit, and Vale names, "six hundred," and "seven years" [C023];
- verbatim-near sentence frames such as "Across the hush of a possibility just born came the small…" in both writers' 0317 [C043].

Some apparent habits are prompt-shaped. Deadlines come from timeframe elements, and "correcting the record" partly follows from briefs about retelling and redemption [C039]. Voice-replay in 0296 and verse in 0226 were required [C019][C022].

The clearly self-chosen habits are these:
- for GPT-6.3 Astra: the beat cadence, the authority-frame containers, the confessional hooks, and the parent–daughter default;
- for GPT-6.2 Astra: the antithesis pivot, the "nearly told him" close, the timeframe-first placement, the mill setting, and the name pool.

**Signature versus template.**
- GPT-6.3 Astra's callback is a flexible signature when it reverses a relationship [C010]. It becomes a template when paired with the domestic-comfort arc, because then different premises reach the same destination [C053][C055].
- GPT-6.2 Astra's misreading correction varies in function [C003], but the antithesis and the closing self-silencing are increasingly fixed in wording [C033][C070].

### Across the lineage

Only these two adjacent versions are compared, so nothing can be said about earlier versions.

- **What persists:** the shared substrate of names, family stakes, paperwork-as-tenderness, and convergent images [C023][C043][C009]. Both versions also use callbacks [C010].
- **What appears or strengthens in GPT-6.3 Astra relative to GPT-6.2 Astra:**
  - beat paragraphing;
  - verbatim prompt containers;
  - the first-person default;
  - setup-and-deflation comedy;
  - the parent–daughter rescue arc [C014][C015][C057][C069].
- **What weakens:** the "not A, but B" pivot (0/5 in two packets [C033][C052]) and the institutional-residue ending [C013][C050].

None of this implies improvement. The newer model trades one set of templates for another.

## Range and adaptability

**Narrative distance and point of view.**
- First person is GPT-6.3 Astra's default in every packet.
- The readings identify these exceptions:
  - third person in 0080 [C024], 0123 [C012], 0195 [C048], and 0317 [C040];
  - second-person present in 0108 [C054][C071];
  - a collective "we" of rooms in 0138 [C024];
  - a shadow whose "I" becomes "we" in 0090 [C012].
- GPT-6.2 Astra mixes distance more evenly. Most of its stories are close third, but first person carries a sardonic extortionist (0179) [C004], private moral reckonings (0170, 0257, 0330) [C017], blue-collar realism (0348) [C035], and a clinical witness (0397) [C065].
- read_02 is the counter-case: there GPT-6.2 Astra stayed in third person for all five stories [C012].

**Tense and temporal elasticity.**
- GPT-6.3 Astra demonstrably varies tense and pacing:
  - a present-tense cliff rescue stretched across one breath (0396);
  - a seventeen-year suspended-animation fable in a child's voice (0330) [C018];
  - present-tense political allegory (0084) [C024].
- One reading found GPT-6.2 Astra never accelerating into visceral jeopardy [C018].
- GPT-6.2 Astra does vary experiential pacing within its voice: claustrophobic dread in the iron lift (0108) versus unhurried sunlit wandering (0150) [C072], and a thirty-year domestic arrangement (0228) [C030].

**Ontology and genre mode.**
- GPT-6.3 Astra commits to the brief's invitation:
  - literal metamorphosis (0132) and an inverted crowd (0120) beside grounded realism (0150) [C060];
  - fairy-tale legislative magic (0065) beside non-magical bereavement (0348) [C071];
  - metafiction (0141) and a grave political confession ending in jail (0171) [C040];
  - claustrophobic erotic surrealism (0073) and cosmic farce (0328) [C030].
- GPT-6.2 Astra tends to rationalize speculative elements. The mirrored horizon becomes optics (0120), and sound jars become a souvenir trade (0039) [C060]. Magical-leaning briefs become historical realism (0040, 0065) [C071].
- This is reinterpretation, not failure: GPT-6.2 Astra handles speculative seashells seamlessly in 0108 [C071].

**Emotional and comic register.**
- GPT-6.3 Astra spans a wider band:
  - buoyant small-town comedy in 0156 ("Ten were absolutely certain of her identity, and gave us ten different names") [C036];
  - unsparing grief in 0348 ("I told her she had her half") [C036];
  - a grim rescue in which the narrator nearly brutalizes a child (0179) beside a deadpan civic comedy (0054) [C004].
- GPT-6.2 Astra stays within a hushed, tender-elegiac band. Asked to be "methodically playful," it rendered play as reverence (0156) [C036]. It muted "cautious exuberance" into guarded reserve (0016) [C054] and rendered "restless euphony" as calm prose (0078) [C040].
- Its wit survives only in minor clauses [C036]. Four of the read_06 briefs requested melancholic tones, so its register fit most prompts [C036].

**Social perspective and staging.**
- GPT-6.2 Astra stages polyphonic civic rooms convincingly and changes social canvas: colonial child removal, commercial fraud, disability architecture [C017][C035].
- GPT-6.3 Astra stages dyadic chamber scenes 5/5 in read_06. Its premodern and dynastic narrators sound like the same wry contemporary professional, as in "a country dentist had packed a hollow tooth of mine with living willow" (0303) [C035].
- read_12 found the same house voice under GPT-6.3 Astra's genre shifts, including inside the second-person 0108 [C072].

**Conflict geometry and endings.** Here the advantage reverses.
- GPT-6.2 Astra's outcomes range across:
  - permanent filial rupture: "'Him,' I said, pointing" (0108);
  - unsentimental separation (0210);
  - bureaucratic restitution (0307);
  - fidelity to a mother's chosen death (0397) [C055].
- GPT-6.3 Astra routes disparate premises toward protective family healing [C053][C055].
- read_05 is the minority view: it saw GPT-6.3 Astra's outcomes varying between "repair, failure, substitution, and release" in its packet [C028][C030].

**Attempted versus achieved, and fallbacks.** GPT-6.3 Astra's register sometimes collapses back into its default:
- the "bored immortal" of 0138 gets one spoon-balancing line before reverting to the grieving-parent arc, while GPT-6.2 Astra sustains the ennui [C024];
- the "subdued ardor" of 0257 becomes a father–daughter wedding story [C017];
- the euthanasia premise of 0397 is cancelled in the first sentence [C055].

GPT-6.2 Astra's fallback runs the other way: private grief in 0348 is routed into a municipal meeting [C071], and play becomes hush [C036].

**How range connects to habits.**
- GPT-6.3 Astra's outcome narrowness is its restoration template, and its vocal narrowness is its beat cadence [C053][C072].
- GPT-6.2 Astra's ontological narrowness is its mill-and-ledger world [C070], and its tonal narrowness is the composed antithetical narrator [C033].

**Untested territory.** No brief demanded bleakness, broad farce, horror, or unsympathetic protagonists in most packets, so these are untested rather than failed [C024][C017][C060]. The partial exceptions are GPT-6.3 Astra's farce in 0328 [C030] and GPT-6.2 Astra's extortionist narrator in 0179 [C004].

**Net.** Range is orthogonal.
- GPT-6.3 Astra demonstrates more modes, tenses, and comic temperatures.
- GPT-6.2 Astra demonstrates more narrative distances, social scales, persona rhythms, and ending trajectories.
- Neither should be called the broader writer outright.

## Floor versus ceiling

**Consistency.**
- GPT-6.3 Astra won more often than it lost. The mean margin was +0.401 (approximate 95% interval +0.102 to +0.700), and the median was +0.508.
- Fourteen ties and eleven losses say it is far from dominant.
- High order sensitivity (1.424) means single-story margins should be read cautiously.

**GPT-6.3 Astra.**
- *Floor:* causal legibility. Readers rarely lose the thread [C042][C051][C062].
- *Failure-prone cases:*
  - visible prompt seams from its container habit [C014][C033][C038];
  - softened premises and register fallback [C017][C024][C055];
  - rapid public conversions: "From the third row, a hand goes up" (0108) [C068];
  - conveniences carried by tone, such as "Combine the sisters" (0141) [C042], spectacle by fiat in 0120 [C056][C060], and a bell that rings on cue in 0191 [C006].
- *Ceiling:* its strongest stories join legibility to cost.
  - 0330 (+2.033): rigorous step-by-step testing across seventeen years [C018].
  - 0138 (+1.967): the bold "we"-of-rooms narration [C024].
  - 0303 (+1.800): it honors tragic externalities. "It takes two passports now to visit my mother's grave" [C031].
  - 0171 (+1.583): asymmetric amnesty and jail [C040][C041].
  - 0090 (+2.083): "we" narration and the string callback [C007][C012].
- Several of its largest wins are therefore stories where it did not soften.

**GPT-6.2 Astra.**
- *Floor failure:* compression that blurs action. Examples are 0179 [C006], 0078 [C042], 0108 and 0210 [C051], and the soft portal rule in 0330 [C018]. These opacity charges recur in readings of its losses.
- *Ceiling:*
  - the institutional reasoning of 0123 [C011];
  - the premise fidelity of 0397 [C055][C064];
  - validation-set modeling in 0065 [C026][C067];
  - the six unpriced deaths in 0028 (−1.217 for GPT-6.3 Astra) [C031];
  - the sign-grammar insight in 0040 [C001][C067];
  - the seed that refuses to fix a color in 0336 (−1.617) [C063];
  - the "Other Acceptable Solutions" insight in 0317 (−1.367) [C041];
  - the whistle-as-misdirection clue in 0120 (−1.967) [C056].

**Readings that diverge from scores.**
- 0336 and 0317 are GPT-6.2 Astra wins in the scores, yet critics flagged GPT-6.3 Astra's procedural redesign in 0336 [C049] and GPT-6.2 Astra's decorative "orthogonal approaches" in 0317 [C042].
- read_05 favored GPT-6.3 Astra's unresolved 0228 ending [C028], while the score favored GPT-6.2 Astra (−1.033).
- 0040 (+2.217 for GPT-6.3 Astra) has an excerpted evaluator note listing only GPT-6.2 Astra's strengths. Excerpts do not reliably explain aggregate margins.

**Replication.** The 50 matched prompts comprise the original 20 and 30 more selected from unused prompts with seed 2026121102. The ten primary packets cover all 50. The two cross-readings (read_11 and read_12) revisit ten of those pairs.

| Finding | Original reading(s) | Cross-reading | Outcome |
|---|---|---|---|
| GPT-6.3 Astra's clue-chain legibility | [C006][C042][C051] | [C062] | Replicates |
| GPT-6.2 Astra's self-correction | [C003][C021] | [C063] | Replicates |
| Opposed paragraph habits | [C016][C033][C053] | [C069] | Replicates |
| GPT-6.2 Astra's social friction in 0108 | [C050] | [C068] | Replicates on the same story; one occurrence, not two |
| GPT-6.2 Astra's modeling in 0065 | [C026] | [C067] | Replicates on the same story; one occurrence, not two |
| Mill template and "nearly told him" close | — | [C070] | New observations |
| Range direction | [C024][C060] (GPT-6.3 Astra more modal) | [C065] (GPT-6.2 Astra slightly broader) | Partly fails to replicate |
| Range split (mode vs. persona) | [C035][C036] | [C071][C072] | Replicates |

Range is the least stable finding. The habit findings are the most stable.

## What each model still does better

**GPT-6.3 Astra**
- Makes speculative rules legible and load-bearing, so a reader can audit why the climax works [C006][C042][C051][C062].
- Times reversals so that joke, exposition, and feeling arrive together, as with the bicycle, the umbrella, and the string [C010][C012].
- Has sharper institutional satire inside its comedy [C057].
- Commits more fully to genre, mode, and tense shifts, from farce to raw grief [C030][C036][C060][C071].
- Writes acute two-person psychology at its best (0348, 0226, 0008) [C020][C032][C049].
- Dramatizes repair as a process with failure and redesign [C049].

**GPT-6.2 Astra**
- Keeps material and third-party costs on the page, and models how crowds, boards, and bystanders actually behave [C031][C050][C068].
- Reasons past tempting inferences and limits a claim to what is known [C011].
- Turns concepts into procedures and reusable interfaces rather than single rescues [C029][C041].
- Absorbs awkward prompt phrases into period-native thought [C014][C025][C033].
- Stays faithful to irreversible premises [C055][C064].
- Varies narrative distance and persona pacing [C017][C072].
- Grounds enchantment in bodily awkwardness, such as red grooves where a halo was pinned too tight [C014].

## Findings beyond the existing judging

1. **The authority-frame container is a cross-story habit.** Evaluators flagged GPT-6.3 Astra's verbatim seams one story at a time (0054, 0084, 0396, 0397, 0028). The readings show a single mechanism behind them: forms, job statements, schoolroom glosses, and ALL-CAPS entries built to house the brief's phrasing [C014][C033][C038].
2. **Templates are invisible in pairwise reading.** Each instance reads as organic warmth or humane restraint. Only cross-story reading exposes GPT-6.3 Astra's "my daughter" arc [C015] and GPT-6.2 Astra's "nearly told him" close and closed name pool [C052][C070].
3. **The two models share a common substrate.** Near-identical sentences [C043] and shared names and numbers [C023] mean that neither writer's best images can be credited as wholly personal.
4. **Official text carries opposite moral polarity.** It is efficacious for GPT-6.3 Astra and suspect for GPT-6.2 Astra [C033][C052]. This is a difference in worldview that rubrics do not name.
5. **Critics and evaluators value different things.** The panel's repeated finding that GPT-6.2 Astra is more socially perceptive [C013][C031][C050][C068] did not translate into wins. Evaluator notes on GPT-6.3 Astra's wins repeatedly cite clarity and emotional payoff, and notes on its losses cite integration and restraint. A plausible but speculative interpretation is that pairwise judging rewards legibility and payoff more than residue, consistent with [C042][C051].
6. **Smaller structural findings.**
   - GPT-6.3 Astra's epistemic relays [C027].
   - GPT-6.2 Astra's reusable interfaces [C029].
   - Within read_04, revelation by sight for GPT-6.2 Astra and by sound for GPT-6.3 Astra [C019].

## Disagreements and limitations

**Intelligence verdicts.**
- Several readings found neither model generally smarter.
- Others leaned toward GPT-6.2 Astra on social and causal maturity [C013][C026][C031][C050][C067][C068].
- All acknowledged GPT-6.3 Astra's mechanical clarity [C006][C051].

**Range direction.** This is genuinely contested.
- GPT-6.2 Astra wider: [C017][C035][C065][C072].
- GPT-6.3 Astra wider: [C024][C040][C054][C060][C071].
- Even: [C030][C048].

**Closure ethics.** read_05's minority reading [C028] runs against the majority tendency [C005][C055][C064]. Several majority claims carry explicit counterexamples, such as GPT-6.3 Astra's 0303 and 0348 [C031][C068].

**Prompt dependence.**
- Analytic-method briefs may exaggerate GPT-6.2 Astra's rigor [C026].
- Inherited-object and redemption briefs invite family and record plots [C039][C046].
- Some voice-replay and verse is required by the brief [C019][C022].

**Surface cues.** Whitespace, density, aphorism, and darker endings can each be mistaken for quality [C037][C045][C064]. Most claims flag this risk explicitly.

**Concentration and sampling.**
- Some stories carry many citations. 0348 alone underlies [C031][C032][C036][C068][C069][C070][C071].
- Packet counts are five-story samples. They cannot be summed into corpus frequencies unless every story was checked for that habit.
- Excerpted evaluator notes sometimes contradict aggregate margins (0040).
- High order sensitivity limits story-level inference.

## Representative case studies

**0397: a mother who traveled to die (margin +0.167).**
- GPT-6.3 Astra opens with her returning "with six bars of airport chocolate," having woken up changed. The euthanasia premise becomes a home vigil [C055].
- Its rescue logic is exemplary. "Give it that long again" turns waiting into a procedure that saves a flood victim [C062], and its close, "One knock. / I climbed in beside her," accepts presence without recovery [C053][C064].
- GPT-6.2 Astra stays in the clinic. When the doctor starts noting a change of heart, "I put my hand over his moving pen," and then "the doctor turned his paper over to give her a clean page" [C055][C066].
- The case illustrates premise fidelity against operational clarity. The near-tie score shows evaluators split.

**0348: a divorced couple, river foam, and grief (margin +0.467).**
- Both models independently find technical problem-solving as moral evasion [C032].
- GPT-6.3 Astra makes it intimate: "the old, shameful relief of having a technical problem to solve." It refuses cheap forgiveness, and its comic and grief registers coexist [C032][C036].
- GPT-6.2 Astra makes it institutional. Counting rests becomes complicit silence, a pump operator corrects the protagonist's inference, and the work begins "not with anybody forgiving anybody" [C031][C033][C067].
- One reading saw this as GPT-6.2 Astra pulling private grief back into municipal politics [C071]. Another saw "I nearly told him it was evidence" as a recurring tic [C070].

**0065: predictive modeling for a winter council (margin −0.167).**
- GPT-6.2 Astra tests its model on a held-out winter, admits a six-sack miss, and leaves the worst day "where it stood." Its socket lets "anybody with an idea" borrow the river [C026][C029][C067].
- GPT-6.3 Astra hands modeling to a magic spire. Mother then demands "Show me inside that one," and the story ends on a comic bench commission [C027][C030][C067].
- Each model shows its strength here: auditable rigor against domestic surprise.

**0257: "subdued ardor" mourning jewelry (margin −0.667).**
- GPT-6.2 Astra writes a first-person fraud confession. The wronged customer wants "an estimate, including materials," not absolution, and the close finds satisfaction in a flower "not for me" [C013][C016][C017].
- GPT-6.3 Astra turns the brief into a father–daughter wedding bracelet, "laughing so hard I had to fix her veil." Read alongside four other stories, this exposes its 5/5 parent–daughter template in that packet [C015][C016][C017].

**0138: a "bored immortal" and a spatial mutiny (margin +1.967).**
- GPT-6.3 Astra under-delivers the boredom. It gets one spoon-balancing line before the grief default returns [C024].
- The rooms collectively narrate the story. After the boy returns for his orange, the bedroom sends two messages through the nails. “She's asleep.” “She's still asleep.” [C022][C024]
- GPT-6.2 Astra sustains the ennui in its usual wry close-third voice, with denser deflating wit [C021][C024].
- The judges favored GPT-6.3 Astra on this pair. The margin alone cannot tell us which features drove their choice.

## Cited claim ledger

- **C008 — Family loyalty is the shared narrative chassis:** Both writers repeatedly supply emotional stakes through parents, children, siblings, or twins, even where the brief could support a primarily public or professional story. The roles vary enough to avoid identical plotting, but the recurrence narrows the packet’s social and emotional range. Reuse of Nell reinforces the sense of a small stock of familiar story materials.
  - Story 0203, `gpt-6.2-astra-high`:
    > At his funeral her brothers had put this down with his other tactful inventions, like the Christmas the landlord took their front door away to paint it.
    The technician’s investigation is motivated by having laughed at her dead father’s story. The professional brief becomes an occasion to revise a family judgment.
  - Story 0369, `gpt-6.2-astra-high`:
    > Until his death Nell's father had taken every shift there, sitting under the trees with his lunch pail between his boots.
    The labyrinth and quantified-sorrow premise again become an inquiry into a dead father, including Nell’s former shame and later understanding of him.
  - Story 0106, `gpt-6.3-astra-high`:
    > By the time the papers named me the golden-hour portrait thief, I'd stolen thirty-seven pictures of strangers and pieced together, from their backgrounds, nearly the whole of my twin sister Nell.
    The theft career, flower codes, and railway mystery are organized around recovering a twin. This passage also exemplifies the recurring Nell name.
  - Story 0369, `gpt-6.3-astra-high`:
    > The day after we buried my mother, the municipal labyrinth assessed my father's sorrow at eleven seconds.
    The opening immediately combines municipal absurdity with bereaved parents and a child narrator, making family grief the interpretive frame for the entire system.
- **C023 — A shared stock inventory that neither writer escapes:** Both writers draw from the same small pool:
- **Names:** Nell (GPT-6.2 Astra (high) 0080; GPT-6.3 Astra (high) 0080, 0226), Kit (GPT-6.2 Astra (high) 0080, 0084; GPT-6.3 Astra (high) 0226), Vale (GPT-6.2 Astra (high) 0226, 0296; GPT-6.3 Astra (high) 0296).
- **Numbers:** "six hundred" (GPT-6.2 Astra (high) 0080, 0296; GPT-6.3 Astra (high) 0080, 0138), "seven years" (both 0226).
- **Shape:** a family-wound-and-repair arc in all ten stories.
Because the overlap is cross-writer, these features do not separate GPT-6.2 Astra (high) from GPT-6.3 Astra (high). They do show that different briefs regularly become the same kind of story, which constrains both writers more than any individual tic.
  - Story 0084, `gpt-6.2-astra-high`:
    > Kit had advertised for the missing pieces of her mother's sky for eleven years
    GPT-6.2 Astra (high) reuses "Kit" after naming the aunt Kit in 0080.
  - Story 0226, `gpt-6.3-astra-high`:
    > My boy Kit went through it in July.
    GPT-6.3 Astra (high) draws the same name for an unrelated role.
  - Story 0296, `gpt-6.2-astra-high`:
    > That was where the magic trick failed, although of the six hundred soldiers watching, not one stirred.
    "Six hundred" recurs in GPT-6.2 Astra (high), also used in 0080 ("six hundred books"). In this story GPT-6.2 Astra (high)'s soldier is "Lieutenant Vale."
  - Story 0080, `gpt-6.3-astra-high`:
    > The little museum above the ferry office now held six hundred bottles.
    GPT-6.3 Astra (high) uses the same figure, and again in 0138 ("six hundred mornings running").
  - Story 0296, `gpt-6.3-astra-high`:
    > each swearing that Captain Vale had told them the enemy was advancing under cover of fog.
    GPT-6.3 Astra (high)'s Vale in the matched brief parallels GPT-6.2 Astra (high)'s "Lieutenant Vale" in the same story ID.
- **C061 — Shared recovered-tenderness template across both writers:** Both writers repeatedly resolve stories by recovering a dead or estranged relative's concealed affection, often through sound or an heirloom. Both also add grandchild epilogues. This shared template, with an overlapping name stock, limits how distinct the writers are in plot. The difference lies in delivery: GPT-6.2 Astra (high) uses a quiet communal discovery, GPT-6.3 Astra (high) a confessional reveal plus a callback gesture.
  - Story 0039, `gpt-6.2-astra-high`:
    > only a woman saying, almost merrily, "Come on, slowcoach," and then the kiss, twice.  She had played both parts.
    A dead mother's hidden cheerfulness is recovered from a jar.
  - Story 0039, `gpt-6.3-astra-high`:
    > Now I know the sisters get the big ones, so it's the little ones I'm marking with a star.
    In the same brief, GPT-6.3 Astra (high) also recovers a dead mother's secret love from a jar.
  - Story 0242, `gpt-6.3-astra-high`:
    > "I stood across the street from the church so her daughter wouldn't have to see me."
    A hidden act of care by an estranged parent is revealed late.
  - Story 0120, `gpt-6.2-astra-high`:
    > Her mother put two fingers between her teeth and whistled six notes, clear and falling, into the hollow spire.
    A dead father is restored through recovered sound, the same shape in a different brief.
- **C009 — Paperwork becomes a moral instrument:** Both writers repeatedly let a corrected document or official category accomplish what a purely emotional revelation could not. This makes their magic socially consequential and gives practical expertise ethical weight. It is also a constraining template: different metaphysical problems can all become matters of finding the proper classification, recipient, or work order.
  - Story 0203, `gpt-6.2-astra-high`:
    > On the city's salvage sheet she struck out CASH LIFT, SCRAP and wrote TICKET WINDOW WITH WORKING THEATER, REMOVE WHOLE.
    Nell’s recognition of the theater becomes effective only when she changes the city’s description of the object. Revision of the salvage category, rather than ghostly contact alone, preserves it.
  - Story 0123, `gpt-6.2-astra-high`:
    > She did not certify a single person's health.  She addressed it to the island relief clerk, care of the observatory.
    Inez neither signs the misleading petition nor simply exposes the rogue quarantine. Her redirected report distinguishes health claims from the housing and relief needs that official language has obscured.
  - Story 0106, `gpt-6.3-astra-high`:
    > It took me a moment to reinterpret fourteen years of delay as a simple case of lost property.
    The speculative railway problem becomes solvable through a comic but causally exact change of administrative category. Claiming the dahlias provides a legitimate handle by which to recover Nell.
  - Story 0369, `gpt-6.3-astra-high`:
    > We spent the morning drafting a work order for a single unmistakable exit.  Over the next fortnight I disconnected every ordinary doorknob in the labyrinth from Market Street.
    A private discovery about Dad’s grief is generalized into a physical and administrative redesign for other mourners. The work order and the narrator’s labor are equally necessary.
- **C046 — A shared revelation-to-handwork template:** Both writers recurrently make an abstract revelation complete only through a manual or cooperative act. The pattern is substantively useful because wonder becomes maintenance, participation, or release rather than decoration. Its recurrence across both packets also explains why different magical premises can produce a similar emotional cadence.
  - Story 0167, `gpt-6.2-astra-high`:
    > When we had finished she washed and I dried, a fair division of the work, and from where we stood neither of us could see a boat.
    The closing division of domestic labor enacts the glass’s correction more persuasively than another statement about invisible work would.
  - Story 0195, `gpt-6.2-astra-high`:
    > Linn bent to show her, and at the small cold tug of another hand on the strings the hair rose singing on her arms.  Together they gave it room to swim.
    Possibility becomes a shared physical allowance—slack in a child’s hands—rather than remaining the orchard’s abstract multiplication of possible brothers.
  - Story 0195, `gpt-6.3-astra-high`:
    > She opens her hands.
    The minimal action resolves both the string figure and Nell’s imprisonment of her father: continued discovery requires relinquishing possession.
  - Story 0336, `gpt-6.3-astra-high`:
    > All night I lay beside the waterfall with my arm through the leaves and Linn's fingers laced through mine.
    The repaired crossing is sustained through bodily contact while the living graft and bean are given time to work.
- **C043 — Shared substrate limits distinctiveness:** On the same brief, the writers converge on strikingly specific images and sentence frames that the prompts do not require. This suggests a common underlying repertoire. It means neither writer can be credited with these images as personal signatures, and some apparent GPT-6.3 Astra (high)/GPT-6.2 Astra (high) differences may be sampling variation.
  - Story 0317, `gpt-6.3-astra-high`:
    > Across the hush of a possibility just born came the small click of Kit uncapping his pen.
    The required timeframe phrase is followed by the same "came the small [sound]" frame and an uncapped pen.
  - Story 0317, `gpt-6.2-astra-high`:
    > Across the hush of a possibility just born came the small ugly scrape of the buyer pushing his chair back.
    A nearly identical sentence frame. GPT-6.2 Astra (high)'s buyer also "followed with his pen uncapped."
  - Story 0171, `gpt-6.3-astra-high`:
    > The heron's beak had reached a patch of cracked mosaic where a white fish swam in three directions.
    A bronze-animal shadow clock plus a broken-mosaic fish image. Neither is in the brief.
  - Story 0171, `gpt-6.2-astra-high`:
    > in one place a fish's tail swam half a yard ahead of its head.
    The same displaced-fish mosaic. GPT-6.2 Astra (high) also uses a "bronze goat's horn" shadow touching a mark.
- **C001 — Forensic device versus repurposed social object:** GPT-6.3 Astra (high) turns required elements into invented instruments with explicit rules, then solves the story by operating them to uncover a hidden fact. GPT-6.2 Astra (high) turns the same elements into ordinary objects whose meaning shifts within a community, and solves the story by reframing a relationship or a system. This is the most consequential recurring difference in how each writer thinks through a brief.
  - Story 0040, `gpt-6.3-astra-high`:
    > Under my microscope the duck crystal showed one bright band and eleven perfectly transparent ones.
    A stated physical rule (one layer per utterance) becomes the deductive key that later lets the narrator locate her mother's voice by depth.
  - Story 0040, `gpt-6.2-astra-high`:
    > In Emil's day you could pass a piece of sunshine, but you couldn't give a turn to somebody who wasn't there.
    The same chandelier crystal becomes a turn-taking token. The insight is about how a children's sign language evolved to report absent speakers, which is social and linguistic rather than mechanical.
  - Story 0054, `gpt-6.3-astra-high`:
    > Why had I been trying to move people between buses when I could move the buses?
    GPT-6.3 Astra (high) frames the problem as an engineering puzzle with a single reframing solution.
  - Story 0054, `gpt-6.2-astra-high`:
    > Laid one over another against the window, the sheets made a lake with a market at the bottom.
    GPT-6.2 Astra (high)'s solution comes from layering many people's conflicting intentions, so the system emerges from social history rather than from one clever move.
- **C006 — Causal legibility of invented rules:** GPT-6.3 Astra (high) states its speculative rules plainly, then cashes them out step by step, so a reader can follow exactly why the climax works. GPT-6.2 Astra (high)'s speculative mechanics are sometimes asserted as atmosphere, and the physical action blurs at key moments. GPT-6.2 Astra (high)'s concrete, non-speculative setups are nonetheless well planted.
  - Story 0179, `gpt-6.3-astra-high`:
    > With each turn grace shifted one finger farther along, until you could take your bowl of hot soup in both hands.
    The rule is set up explicitly and then executed finger by finger in the climax.
  - Story 0040, `gpt-6.3-astra-high`:
    > With every word spoken, every crystal added a layer.
    A single stated law underwrites the whole forensic search.
  - Story 0179, `gpt-6.2-astra-high`:
    > The door gave with his weight and we went down together on the soft floor, his wet collar in my mouth.
    A pivotal physical moment is hard to parse, and the skin-walled sanctuary's rules stay vague.
  - Story 0191, `gpt-6.2-astra-high`:
    > Alma set the little wheels in the grooves, facing across the slope, and felt them catch.
    A counterweight: the earlier oddity of wheels that "faced the wrong way" pays off precisely, showing GPT-6.2 Astra (high)'s command of concrete causality.
- **C062 — Operational clue-chains:** GPT-6.3 Astra (high) repeatedly turns an interpretation into a procedure whose outcome confirms it. The prose creates causal intelligence not by announcing cleverness but by making each clue alter the next physical or administrative action.
  - Story 0084, `gpt-6.3-astra-high`:
    > Starting at the pole, I get four digits by following star trails to the gaps in the silver.
    >
    > Six, one, two, five.
    >
    > Mother turns the dial.
    The damaged stars are simultaneously evidence, notation, and a usable frequency. The discovery therefore leads directly to tuning the radio rather than remaining a decorative solution.
  - Story 0106, `gpt-6.3-astra-high`:
    > "Darling," said Mother, "where do you go to claim something?"
    >
    > It took me a moment to reinterpret fourteen years of delay as a simple case of lost property.
    The flower message supplies the demand, but the administrative reinterpretation supplies the mechanism. Claiming the dahlias becomes a concrete route to retrieving the train.
  - Story 0397, `gpt-6.3-astra-high`:
    > "Give it that long again," I said.
    >
    > He took up an oar and pushed us clear.
    >
    > Somewhere under my boots, down where the roof disappeared into green water, something knocked twice.  Then twice more.
    The mother’s “fold in patience” becomes a repeatable rescue procedure. Waiting longer is not just a thematic gesture; it elicits the response that saves the attendant.
- **C037 — Beat-cut scene versus folded paragraph:** GPT-6.3 Astra (high) advances story through isolated short paragraphs, often a single declarative sentence, that act as dramatic stops. GPT-6.2 Astra (high) packs backstory, mechanism, social context and evaluation into long paragraphs with subordinate clauses and analogies. This is a structural signature for each writer, not a quality ranking. GPT-6.3 Astra (high)'s method produces timing and suspense; GPT-6.2 Astra (high)'s produces simultaneity and moral texture.
  - Story 0141, `gpt-6.3-astra-high`:
    > The dot stayed round.
    A one-sentence paragraph used as a beat of failure, typical of GPT-6.3 Astra (high)'s stop-and-go pacing.
  - Story 0282, `gpt-6.3-astra-high`:
    > Father was in there.
    A stakes-raising line isolated in its own paragraph. The same device appears in every GPT-6.3 Astra (high) story, including 0078's "They still had every nail."
  - Story 0171, `gpt-6.2-astra-high`:
    > What Ina remembered was not the signing but the relief of being able to promise her hungry little brothers there would be apricots again.
    Memory, motive and moral irony are folded into one long sentence inside an expository paragraph rather than staged as a beat.
  - Story 0078, `gpt-6.2-astra-high`:
    > He was bringing her that axe now, handle first, as one offers a guest a knife at supper.
    Present action, past failure and an evaluative simile are compressed into one movement, characteristic of GPT-6.2 Astra (high)'s layered paragraphs.
- **C010 — GPT-6.3 Astra (high)’s closing callbacks reverse relationships:** GPT-6.3 Astra (high) repeatedly retrieves an early, seemingly practical or disliked object at the end and changes who uses it, whom it serves, or what it means. The bicycle converts an unwelcome prophecy into belated sisterly teaching; the umbrella converts admission procedure into an invitation for the narrator to grieve. Together with 0090’s string, these endings show a distinctive integration of comic timing, structural memory, and emotional reversal.
  - Story 0106, `gpt-6.3-astra-high`:
    > My own showed me at eighty, laughing on a bicycle.  I hated that bicycle.
    The bicycle initially represents an implausible future and receives a compact, voice-driven rejection. Its apparent function is merely to characterize the narrator’s distance from the promised happiness.
  - Story 0106, `gpt-6.3-astra-high`:
    > At the top of the hill above Emerald Station, Nell finally let go of the back of my bicycle.
    The return fulfills the portrait without simply announcing its fulfillment. Nell now teaches the once-older sister, closing the story’s age reversal through an action rather than a stated moral.
  - Story 0369, `gpt-6.3-astra-high`:
    > You surrender your umbrella, take a numbered ticket and go in among the pears.
    The umbrella begins as one item in an impersonal, procedural explanation of the labyrinth.
  - Story 0369, `gpt-6.3-astra-high`:
    > I thought I might sit here and mind your umbrella while you go in.
    At the close, minding the umbrella becomes Dad’s offer to wait and care while his child takes a turn grieving. The procedural object has become a reversible relationship of dependence.
- **C020 — Public widening versus intimate contraction of moral consequence:** GPT-6.2 Astra (high) resolves guilt by redistributing it socially. The protagonist implicates herself before an institution, and the ending widens to a community taking up a practice. GPT-6.3 Astra (high) resolves guilt inside a dyad. A single line of dialogue reveals the protagonist's own share, and a small bodily gesture closes the story. GPT-6.2 Astra (high) shows social and moral-systems intelligence; GPT-6.3 Astra (high) shows interpersonal and psychological acuity.
  - Story 0296, `gpt-6.2-astra-high`:
    > Siv signed the paper accepting the town's debt, and beneath her name she wrote the uses to which she herself had trained the boy.
    Personal grief becomes a public document, and the mother inscribes her own complicity into the institutional record.
  - Story 0226, `gpt-6.2-astra-high`:
    > and I said yes, although my father was still dead and I still wanted my seven years of painting to have been right.
    Forgiveness is granted publicly without psychological closure. This is a mature refusal of tidy catharsis.
  - Story 0226, `gpt-6.3-astra-high`:
    > I had forgotten I said that.
    The accuser discovers she co-authored the wound. The moral shift happens entirely between two sisters.
  - Story 0080, `gpt-6.3-astra-high`:
    > Then I got scared of coming home.
    A plain, unforced admission carries the psychology. The sisters settle the injury privately.
  - Story 0296, `gpt-6.3-astra-high`:
    > I took it in my good one.
    A public trial ends on a one-to-one handshake rather than a social settlement.
- **C044 — Civic revision versus intimate repair:** GPT-6.2 Astra (high) more often lets the revised artifact enter civic use, exposing who was omitted from an official image. GPT-6.3 Astra (high) more often places the decisive stakes inside a relationship, requiring reciprocal seeing, apology, or relinquishment. These are different social and psychological emphases rather than a quality hierarchy.
  - Story 0167, `gpt-6.2-astra-high`:
    > Now we could see the backs of people bending, some to their oars, some to a table where bread was being cut and wrapped, one to a sink below a square of early sky.
    The council’s requested fleet is not merely embellished; its visible grandeur is causally reoriented toward the ordinary labor that makes departure possible.
  - Story 0195, `gpt-6.2-astra-high`:
    > In the end he cast a fish in jointed sections, light enough for the smallest child to lift, and Linn herself cut the strings to length.
    The false heroic monument becomes a public, usable object whose design gives agency to the smallest visitor rather than simply replacing one statue with another.
  - Story 0102, `gpt-6.3-astra-high`:
    > We changed places.  I breathed in the scent of roses and let Bo see how high up the pear tree I would have let our son climb.
    The magical discovery matters because it reveals two distinct imaginative griefs and makes each spouse able to witness the other’s.
  - Story 0195, `gpt-6.3-astra-high`:
    > At midnight, when the pear falls uneaten, she is still holding him.  She feels his last breath go out against her collarbone.
    The resolution is not a revised public account but Nell’s acceptance of a single irreversible day with her father.
- **C013 — Vernacular friction and moral complicity versus engineered loopholes and clean rescues:** Writer GPT-6.3 Astra (high) treats speculative conflicts as fair-play mechanical problems inside worlds wired for salvation, resolving historical or personal trauma into triumphant reunions. Writer GPT-6.2 Astra (high) embeds speculative elements in institutional indifference, personal complicity, and wounded pride, deriving solutions from mundane wear or penalized workarounds and stopping short of sentimental closure.
  - Story 0135, `gpt-6.3-astra-high`:
    > A herald's trumpet valve, he had once explained, could be made to stick simply by bending the stem.  He had shown me the bend with some pride.
    GPT-6.3 Astra (high) turns the deportation horn's silence into an act of deliberate secret resistance by a sympathetic trumpeter, paving the way for a festive harbor reunion.
  - Story 0135, `gpt-6.2-astra-high`:
    > Iona kept her pencil still, though the others looked at her and one touched her sleeve.  Anybody could tear paper.  Under the column for the west she wrote, "Did you give somebody a hole to draw around?"
    After attributing the trumpet gaps to an ordinary bad spring rather than secret heroism, GPT-6.2 Astra (high) refuses a guaranteed reunion, ending on epistemic humility and an unanswered postal query.
  - Story 0257, `gpt-6.2-astra-high`:
    > She wasn't offering forgiveness; she wanted an estimate, including materials, and she wanted to see how the thing was made.
    GPT-6.2 Astra (high) interprets hitting rock bottom as the narrator's own hair-jewelry fraud against twenty-three widows, replacing easy absolution with transparent commercial and craft accountability.
  - Story 0396, `gpt-6.2-astra-high`:
    > since his chair could not pass the door, two porters would carry him through.  Everybody had shaken hands, and afterward he had stopped going across to the mainland for his paper on Saturdays.  He said the paper had gone downhill.
    GPT-6.2 Astra (high) locates conflict inside the hidden humiliation of a polite civic compromise that the protagonist herself once taught as a model settlement.
- **C050 — Intimate complicity and bystander realism versus externalized harm:** Across all five matched pairs, Writer GPT-6.2 Astra (high) locates moral compromise inside beloved kin, caretaking roles, or the protagonist's own past—and dramatizes how bystanders, audiences, and officials misread uncomfortable truths in real time. Writer GPT-6.3 Astra (high) keeps family love uncontaminated by externalizing coercion onto bosses or literal wish-wording (0016, 0108, 0210) or removing moral friction altogether (0307, 0397), steering toward clean emotional restoration.
  - Story 0108, `gpt-6.2-astra-high`:
    > Some of the children wore slings and some had no visible injury at all, a fact the audience appeared to find immensely reassuring.  They clapped, uncertainly at first, and my father held out his hands to help the little ones offstage.
    Rather than granting an instant heroic awakening when hidden child stunt-doubles surface, GPT-6.2 Astra (high) captures the audience's reflexive wish to be reassured and the abusive father's smooth attempt to fold exposure back into performance.
  - Story 0307, `gpt-6.2-astra-high`:
    > "On my survey I wrote thirty roofs," she said.  "Somebody in your office made the change to households, and I signed it because I was anxious to be asked back."
    The backwards-aging mother is spending her remaining lifespan correcting a bureaucratic erasure of poor boat-dwellers that she herself co-signed out of ordinary professional precarity.
  - Story 0307, `gpt-6.2-astra-high`:
    > She had gone into research, she used to say, to teach vanishing to appear, a thing I once thought meant making the water give up its dead.  Now I sat with her small cold hand inside mine and watched a busy man wait for a shirt to fill with light.
    GPT-6.2 Astra (high) explicitly pivots away from literal ghost-summoning toward institutional accountability, turning revelation into a busy official forced to witness working-class laundry.
  - Story 0016, `gpt-6.2-astra-high`:
    > All these years Ada had supposed he had been singing to her.  The blue porter had to look away while she listened.
    Even restorative truth carries private sting in GPT-6.2 Astra (high), registered obliquely through a third-party worker's instinctive embarrassment for the widow's privacy.
  - Story 0016, `gpt-6.3-astra-high`:
    > My director wrote to remind me who funded Father's bed in the lung ward.  I sat through the hearing with the ink in my pocket and my mouth shut.
    In GPT-6.3 Astra (high)'s version of the same archive silence, Father is an innocent patient used as leverage by an external ministry boss rather than the archive director who washed away release papers.
- **C031 — Civic externalities and collective labor versus streamlined chamber victories:** Writer GPT-6.2 Astra (high) embeds moral and speculative breakthroughs inside durable scarcity, third-party human costs, and unglamorous follow-up work, refusing to let tenderness erase collateral damage or physical upkeep. Writer GPT-6.3 Astra (high) frequently streamlines public and institutional dilemmas into two-person confrontations against stingy rules, allowing a single precedent or audition to resolve the conflict cleanly without lingering externalities.
  - Story 0028, `gpt-6.2-astra-high`:
    > Nobody tore up the warrant that morning, nor did anybody suggest that six lives were a fair price for a child not to die alone.  But when they raised the new infirmary they left the beds low enough for an iron woman sitting on the floor to reach.
    GPT-6.2 Astra (high) preserves the irreducible tragedy of the nurse's aberrant mercy—six other people died unrescued, including the singing furnace man's wife—and resolves the crisis through modest architectural adaptation rather than moral exoneration.
  - Story 0028, `gpt-6.3-astra-high`:
    > "Nine."  She tucked the wool under the boy's feet.  "There are forty more bolts inside."
    In GPT-6.3 Astra (high)'s version of the same iron-nurse premise, aberrant mercy harms no other victims at all; it merely commandeers surplus ceremonial scarlet cloth reserved for aldermen, turning a moral paradox into a clean anti-bureaucratic triumph.
  - Story 0348, `gpt-6.2-astra-high`:
    > The woman who ran the east pump pushed three of her six brass map pins across the blue pencil line.  "Don't put them where the foam went today," she said.  "Find out how high the water was then."
    Rather than treating the protagonist's river-foam insight as a solo breakthrough that solves the contamination dispute, GPT-6.2 Astra (high) gives a neighbor the practical hydrological correction that launches collective archival work.
  - Story 0359, `gpt-6.2-astra-high`:
    > Into the trough before it came her grandfather's whistle, then the baker's deep hum, then the four unlovely voices of the winter council naming, not without considerable haggling, the mornings each could take the steps.
    Certifying wonder in GPT-6.2 Astra (high)'s cavern does not end on an inspiring decree; keeping the sky shutter open entails dangerous daily climbs, so civic assent immediately becomes a haggled work roster.
  - Story 0303, `gpt-6.3-astra-high`:
    > It takes two passports now to visit my mother's grave.  The Chancellor got one son home.
    Anchors the key counterexample: here GPT-6.3 Astra (high) refuses a costless victory and registers the steep geopolitical and human price of freeing the cloned emperor.
- **C003 — Repeated story templates: GPT-6.3 Astra (high)'s stitched recognition token; GPT-6.2 Astra (high)'s corrected misreading:** GPT-6.3 Astra (high) reuses a specific emotional template. An institution separates children from parents, and a mother's yellow embroidery on a child's garment becomes the recognition key. This occurs in 0040 and 0179, so it is 2/5 (0054, 0055 and 0191 were examined and do not match). GPT-6.2 Astra (high) repeats a structural move in all five stories (0040, 0054, 0055, 0179, 0191): a late realization that something had been "taken for," "mistaken for," or "forgotten." GPT-6.2 Astra (high) also reuses the protagonist name Alma (0054, 0191). GPT-6.2 Astra (high)'s template varies its function: in 0054 it is a technical discovery, in 0055 and 0179 a reparative memory. It still risks making different briefs converge on the same epiphany shape.
  - Story 0040, `gpt-6.3-astra-high`:
    > She did that so I could tell mine from the others in the cloakroom.
    The mother's yellow-wool bee on the boots serves as an identity mark for a child lost to an institution.
  - Story 0179, `gpt-6.3-astra-high`:
    > I'd put them there myself, a crooked sun so my younger boy could tell his coat from his brother's.
    The same device appears with near-identical syntax ("so my ... could tell ... from"), again yellow stitching and again children taken by an institution.
  - Story 0040, `gpt-6.2-astra-high`:
    > He stood where the echo would do the least harm and told them what he had mistaken for rain.
    The testimony's climax is a correction of the protagonist's own earlier misreading.
  - Story 0054, `gpt-6.2-astra-high`:
    > knocked his knuckles against what she had taken for solid concrete.
    The same "taken for" construction drives the technical breakthrough.
  - Story 0179, `gpt-6.2-astra-high`:
    > What I had forgotten was who had wound the box that day
    A forgotten detail of memory becomes the turning point.
  - Story 0191, `gpt-6.2-astra-high`:
    > the noise she had heard for years in dreams and taken for the sound of someone sharpening scissors.
    The fourth phrasing of the same misreading-revealed move. 0055 ("All those years she had remembered Ada as the one who kept dancing") completes 5/5.
- **C063 — Revision of the protagonist’s project:** A recurring GPT-6.2 Astra (high) structure makes the initial plan intelligible but ethically or perceptually incomplete. Contact with other people changes not merely the technique but the protagonist’s understanding of the task.
  - Story 0084, `gpt-6.2-astra-high`:
    > She gave him those first, before she hung the wet print up, before she could begin to wish for anything back.
    Kit does not simply find a better way to complete her expensive frame. She returns the borrowed glass, using the frame’s materials to make a print and road guide rather than to possess the reunited sky.
  - Story 0120, `gpt-6.2-astra-high`:
    > She stopped trying to take them down the streets in order and began to listen for who needed whom.  The iron wanted the spit that tested it; the shoes wanted feet on the stairs.
    June abandons her mapped sequence when the women’s contributions reveal a relational structure. The artistic climax comes from responsive listening, not more accurate reconstruction.
  - Story 0336, `gpt-6.2-astra-high`:
    > To preserve the color of wonder, that family had gone to all the trouble of refusing to preserve a color.
    Ada’s failed visual replicas give way to a different account of essence: the seed preserves possibility precisely by not fixing the pear’s appearance.
- **C067 — Second-order causal modeling and distributed problem-solving:** When prompts demand analytical methods such as predictive modeling, linguistic decoding, or hydrological tracing, Writer GPT-6.2 Astra (high) enacts the actual epistemology of inquiry—incorporating out-of-sample testing, error residuals, honest trade-offs, and confounding variables supplied by other characters. Writer GPT-6.3 Astra (high) tends to outsource complex modeling to black-box magical devices or self-contained puzzle locks that resolve cleanly on schedule.
  - Story 0065, `gpt-6.2-astra-high`:
    > Before he turned each leaf she told him how many sacks would go home unground.  Once she missed by six sacks; the rest of the time she came within two.
    Rather than asserting that Nell's model works, GPT-6.2 Astra (high) tests her barley-and-button simulation against a held-out historical winter ledger and gives realistic error residuals.
  - Story 0065, `gpt-6.2-astra-high`:
    > "Yes," said Nell, and made herself leave the barley where it stood on the worst day.
    GPT-6.2 Astra (high) preserves real engineering trade-offs: Nell refuses to hide the peak-day queue that remains under her socket proposal, forcing a collaborative mechanical adaptation from Hen rather than a frictionless win.
  - Story 0348, `gpt-6.2-astra-high`:
    > The woman who ran the east pump pushed three of her six brass map pins across the blue pencil line.  "Don't put them where the foam went today," she said.  "Find out how high the water was then."
    GPT-6.2 Astra (high) subjects the protagonist's river-foam insight to a second-order hydrological check: braided channel routing varies with water stage, requiring historical flood records before spending scarce test funds.
  - Story 0040, `gpt-6.2-astra-high`:
    > By the time the little ones were born, nobody needed the crystal to offer somebody a turn.  But as he watched, the boy used the sign twice while explaining something to Nell, tipping his fingers first toward an empty chair, then back toward himself.
    GPT-6.2 Astra (high) models plausible sign-language evolution, showing a physical turn-taking prop abstracting across cohorts into spatial grammar for displaced reported speech.
  - Story 0065, `gpt-6.3-astra-high`:
    > Each polished facet of the spire could show us a different winter.  We fed the glass our census rolls, weather records, even the weights of kindling bundles, and watched whole months flicker by in minutes.
    GPT-6.3 Astra (high) converts "predictive modeling" into an automated magical projection screen that outputs definitive winter simulations once domestic inputs are adjusted.
- **C005 — Leaving social residue unresolved:** GPT-6.2 Astra (high)'s psychological intelligence shows in partial reconciliation. Resentment is redirected rather than dissolved, and small details record lasting grievance. GPT-6.3 Astra (high)'s moral climaxes are sharp, but they tend to resolve cleanly into grace or vindication.
  - Story 0179, `gpt-6.2-astra-high`:
    > My sister came to witness his signature, bringing a dry shirt which she handed to me rather than to him.
    One gesture records that the sister's grievance survives the reconciliation.
  - Story 0179, `gpt-6.2-astra-high`:
    > It needn't love the judge or forget the pavement; it only had to let a living body through.
    The story precisely limits what forgiveness must accomplish, a mature distinction.
  - Story 0055, `gpt-6.2-astra-high`:
    > They could laugh about the pumps now, though never about what had happened before or after.
    Healed and unhealed parts of a relationship are held side by side without explanation.
  - Story 0179, `gpt-6.3-astra-high`:
    > Then came a gentle shove from behind, just enough to get us over the ridge.
    GPT-6.3 Astra (high) resolves the mother's resentment into full benevolence, a cleaner and more consoling close.
- **C016 — Staccato eureka-hinge paragraphing and warm family tags versus dense hypotactic blocks and self-effacing exits:** Both writers exhibit rigid, opposing macro-structural habits across all five stories. Writer GPT-6.3 Astra (high) formats 5/5 stories (0135, 0170, 0257, 0330, 0396) into 27 to 40 brief paragraphs driven by isolated one-line eureka or action pivots, closing 4/5 (0135, 0257, 0330, 0396; nonmatch: 0170) on affectionate parent-daughter exchanges. Writer GPT-6.2 Astra (high) formats 5/5 stories (0135, 0170, 0257, 0330, 0396) into 6 to 11 dense multi-sentence blocks without staccato breaks, closing 4/5 (0135, 0257, 0330, 0396; nonmatch: 0170) on acts of withdrawal, non-possession, or silent stepping aside.
  - Story 0330, `gpt-6.3-astra-high`:
    > For seven years Father paid musicians to play beside the pool.
    >
    > Then he had a thought that cost him another ten.
    >
    > "From inside," he wrote.
    Demonstrates GPT-6.3 Astra (high)'s signature single-sentence paragraph ladder isolating a mechanical deduction as a dramatic drumroll—paralleled by "I had been making hinges when what I needed was a spiral" (0257 GPT-6.3 Astra (high)) and "One finger at a time" (0396 GPT-6.3 Astra (high)).
  - Story 0257, `gpt-6.3-astra-high`:
    > By the time the carriage came I had made her do it twenty times, and she was laughing so hard I had to fix her veil.
    Exemplifies GPT-6.3 Astra (high)'s recurring warm parent-child closing tag, echoed by the wood-pigeon hoot (0135 GPT-6.3 Astra (high)), the horse question on the father's lap (0330 GPT-6.3 Astra (high)), and holding out a shaking hand to learn from the daughter (0396 GPT-6.3 Astra (high)).
  - Story 0257, `gpt-6.2-astra-high`:
    > Sometimes in the market I see a red flower lift above the collar of her coat, and have the immense satisfaction of knowing it is not for me.
    Exemplifies GPT-6.2 Astra (high)'s dense compound-sentence cadence and signature self-effacing exit, finding fulfillment in non-possession rather than emotional convergence.
  - Story 0396, `gpt-6.2-astra-high`:
    > "Put back the ferry house we had that Saturday," she said, and stepped aside so her brother could see the plan without having to ask.
    Mirrors GPT-6.2 Astra (high)'s closing withdrawal gesture across 0135 GPT-6.2 Astra (high) (tearing a hole in paper rather than claiming kinship) and 0330 GPT-6.2 Astra (high) (pocketing the shard and laughing without a sound).
- **C034 — Recurring micro-motifs and closures: GPT-6.2 Astra (high)'s gapped-tooth craftsman whistles, kitchen onions, and custody handoffs versus GPT-6.3 Astra (high)'s curtain-line punchlines:** Below sentence structure, Writer GPT-6.2 Astra (high) recycles specific unprompted sensory micro-motifs and closing gestures across disparate prompts. Checked across all 5 stories: in 2/5 stories (0156, 0359; nonmatches 0028, 0303, 0348; 0/5 in GPT-6.3 Astra (high)), GPT-6.2 Astra (high) pairs a simile comparing chipped plaster or marble to a tooth with an older male artisan making a habitual whistle through gapped or missing teeth. In 2/5 stories (0028, 0303; nonmatches 0156, 0348, 0359; 0/5 in GPT-6.3 Astra (high)), GPT-6.2 Astra (high) grounds high-concept fantasy in domestic onion imagery. At endings, GPT-6.2 Astra (high) hands the central artifact or listening role to a child or apprentice in 3/5 stories (0156, 0348, 0359) and flashes forward to lifelong care until an older man's death in 2/5 (0028, 0303), whereas GPT-6.3 Astra (high) closes 5/5 stories (0028, 0156, 0303, 0348, 0359) on a crisp, self-contained curtain-line punchline.
  - Story 0156, `gpt-6.2-astra-high`:
    > Out came the coin with a plug of painted plaster stuck to it like the flesh on a pulled tooth.
    First half of GPT-6.2 Astra (high)'s tooth-and-craftsman cluster in 0156: detached mineral restoration matter compared to a tooth.
  - Story 0156, `gpt-6.2-astra-high`:
    > What she heard was the small sound he made when he didn't know what he was going to cut next, a whistle between the two teeth that didn't meet.
    Second half of the 0156 cluster: the grandfather artisan's involuntary whistle through irregular teeth when pondering his craft.
  - Story 0359, `gpt-6.2-astra-high`:
    > It was in just such an hour, with a white chip hanging like a tooth in front of her father's mouth, that Iona made her case for keeping the sky.
    Recurrence in 0359 of the exact chipped-material-as-tooth simile attached to a male craftsman.
  - Story 0359, `gpt-6.2-astra-high`:
    > All she got was the thin whistle he made through the gap in his teeth when something was going to be expensive.
    >
    > Then from beside his elbow came the small deliberate whistle of a child copying him exactly, expense and all.
    Recurrence in 0359 of the older male artisan whistling through a gap in his teeth—varied effectively here by having the granddaughter imitate it.
  - Story 0028, `gpt-6.2-astra-high`:
    > After the great fire there was very little blue left overhead, and altogether too much at their feet.  Glass came up through the snow like spring onions.
    First anchor of GPT-6.2 Astra (high)'s domestic pantry-and-garden grounding inside a post-catastrophe speculative setting.
  - Story 0303, `gpt-6.2-astra-high`:
    > Afterward even the onions in her kitchen troubled her sleep with their small pale ambitions.
    Second anchor of GPT-6.2 Astra (high) returning specifically to onions to domesticate magical plant telepathy inside an imperial fable.
  - Story 0348, `gpt-6.2-astra-high`:
    > Instead I helped him carry it across the room; it weighed so little that between the two of us we had to be careful not to tip it out.
    Anchors GPT-6.2 Astra (high)'s 3/5 intergenerational custody-handoff ending (alongside the drummer apprentice in 0156 and the daughter in 0359), decentralizing atonement into shared physical care with a child.
  - Story 0359, `gpt-6.2-astra-high`:
    > They shut the shutter before the milk could wrinkle.  On the way down the girl whistled a little fray of silver that Iona, busy with the latch, had missed.
    Second anchor of GPT-6.2 Astra (high)'s child-handoff ending: after tucking the amber sheet into her daughter's mitten, the adult misses a subtle note that the child catches.
  - Story 0028, `gpt-6.3-astra-high`:
    > I recognized the gesture, down to the little inward turn of the wrists.  For twelve years I had watched my mother help people up.  I had never seen her let anybody do it for her.
    First anchor of GPT-6.3 Astra (high)'s 5/5 curtain-line closer habit, landing on a poised, emotionally symmetrical role reversal.
  - Story 0348, `gpt-6.3-astra-high`:
    > We settle on the diner where Lucy used to order a second waffle to keep us at the table.
    Second anchor of GPT-6.3 Astra (high)'s 5/5 curtain-line habit (alongside the peas punchline in 0156, hurting mulberry mouth in 0303, and ONE NEW THING in 0359), clicking the story shut with a poignant retrospective callback.
- **C042 — Causal legibility under deadline:** GPT-6.3 Astra (high)'s solutions are physically traceable, step by step, and they pay off visibly at the climax. GPT-6.2 Astra (high)'s action sequences sometimes blur under compression, so the reader takes the resolution on trust. This happens with the calf rescue in 0078 and with the brief-mandated "orthogonal approaches" in 0317.
  - Story 0078, `gpt-6.3-astra-high`:
    > Draw a fork in pine tar across the grain and any note traveling along the wood would split into two higher, softer notes.
    A clear mechanism that later scales logically to leaf prints and the mallet.
  - Story 0317, `gpt-6.3-astra-high`:
    > She turned one sheet a quarter turn and began weaving the strips together.
    "Orthogonal approaches" becomes a literal right-angle weave that produces the puzzle's answer.
  - Story 0078, `gpt-6.2-astra-high`:
    > Overhead her father distributed forks of the chalk tree among the children, giving the slow ones floats to stamp on and the quick ones pear poles to rattle against the floats.
    It is hard to visualize what the children are doing or how it makes a counterfeit cow song.
  - Story 0317, `gpt-6.2-astra-high`:
    > They came at the drawer through orthogonal approaches, his finger running down the dates while hers traveled across the colored tabs
    The required method is satisfied decoratively rather than causally.
- **C051 — Airtight causal and spatial engineering versus impressionistic physics:** Writer GPT-6.3 Astra (high) constructs speculative and physical rule systems with superior causal clarity, spatial consistency, and loophole awareness, making every fantastical constraint carry load on the scale promised by the brief. Writer GPT-6.2 Astra (high)'s social compression occasionally blurs physical geometry or downsizes speculative mechanics into atmospheric gestures.
  - Story 0210, `gpt-6.3-astra-high`:
    > Her working memory was sound.  So long as she kept using a new thought, she could keep it alive.
    GPT-6.3 Astra (high) isolates a crisp cognitive rule bridging frozen long-term memories in the sealed amber bottle to sung verses, paper-lantern memory prosthetics, and a full transition from oral-witness custom to written civil contracts.
  - Story 0307, `gpt-6.3-astra-high`:
    > "Give a weaver a hint of what you hope to see," she once told a roomful of doctors, "and she'll find you a rose garden in a bucket of spit."
    GPT-6.3 Astra (high) turns the required action "withhold" into load-bearing double-blind experimental method: ear-wax plugs prevent observer expectancy bias while mapping water rings into thread.
  - Story 0108, `gpt-6.2-astra-high`:
    > into an iron box scarcely wider than my shoulders, and worked the foot treadle in the dark.  The cast bumped my hip all the way down.  At each stop I whispered a name the boy had given me, and a child climbed in
    GPT-6.2 Astra (high)'s theatrical climax requires an old book-lift "scarcely wider than my shoulders" to hold the adult narrator, a boy in a plaster cast, and multiple hidden children climbing in stop after stop to emerge together onstage.
  - Story 0210, `gpt-6.2-astra-high`:
    > She set it on the floor and asked the ferry pilot to explain what Ada wanted.  Whenever Ada heard something missing she was to tap the glass with her nail.
    Compared with GPT-6.3 Astra (high)'s nine-thousand-citizen cognitive reconstruction, GPT-6.2 Astra (high) relegates "working memory" to past salt-burning backstory and repurposes the unopened bottle as a fingernail chime during a roof-copper meeting.
- **C026 — Auditable causality versus humane correction of models:** GPT-6.2 Astra (high) more often makes the reasoning itself load-bearing: predictions are checked against reserved evidence, assumptions are varied, and a mathematical condition is shown to constrain the result. GPT-6.3 Astra (high) frequently uses formal reasoning to expose its own human omissions or the narrator’s motivated interference. This gives GPT-6.2 Astra (high) the stronger impression of causal and structural intelligence, though GPT-6.3 Astra (high)’s approach is better suited to dramatizing why technically competent people still need other kinds of knowledge.
  - Story 0065, `gpt-6.2-astra-high`:
    > She gave Hen the toll book from a winter she had not used in making her model.  He called out the loads as they had crossed, and she advanced the barley by the measured appetite of one pair of stones.
    The reserved winter functions as a genuine validation set. The model earns authority through a reproducible test rather than through Nell’s confidence or the story’s technical diction.
  - Story 0073, `gpt-6.2-astra-high`:
    > Each number was one more than the average of its neighbors, exactly as the time you must expect to walk includes one move besides whatever walking that move leaves you.
    The recurrence relation, boundary conditions, and uniqueness argument are integrated into the cloth and the legal appeal. The proof changes what policy can be requested; it is not ornamental cleverness.
  - Story 0065, `gpt-6.3-astra-high`:
    > "Show me inside that one," Mother said.
    GPT-6.3 Astra (high)’s decisive improvement comes when Mother refuses aggregate success and demands inspection of an anomalous simulated household. The story intelligently distinguishes model accuracy from knowledge of how people actually live.
  - Story 0073, `gpt-6.3-astra-high`:
    > Whenever a long run of refusals frightened me, I hooked my thumbnail in the chip and quietly turned a loss into a gift.
    Here the mathematical experiment is most revealing when the narrator corrupts it. The proof’s narrative function includes exposure of fear and self-deception, not merely the discovery of a workable mechanism.
- **C011 — GPT-6.2 Astra (high) reasons past the tempting inference:** GPT-6.2 Astra (high)’s 0123 contains the packet’s most exact piece of ethical and institutional reasoning. Inez resists projecting herself into Luz’s position, learns how quarantine law interacts with housing, and writes a report whose limits are as important as its contents. This is substantive causal and social intelligence: the story understands why the same chain can be both dangerous and protective.
  - Story 0123, `gpt-6.2-astra-high`:
    > Still she asked, and waited, because what a woman might do for eight households was not necessarily what this woman had done.
    Inez can intuit a plausible motive without treating that plausible story as evidence. The sentence dramatizes epistemic discipline rather than merely telling us that she is meticulous.
  - Story 0123, `gpt-6.2-astra-high`:
    > The decree from the island had promised a bed and a ration to every soul inside a fever gate, and nothing at all to anybody outside.
    This policy detail causally explains the rogue zone. Opening the gate would establish health while simultaneously exposing widows to eviction and removing their material entitlement.
  - Story 0123, `gpt-6.2-astra-high`:
    > She gave the date, the hour, the words she had heard from Luz, and the names of the families who said they would need beds if the owners came.  She did not certify a single person's health.
    The solution is selective rather than rhetorically sweeping. Inez supplies attributable observations and foreseeable needs while refusing to borrow authority she does not possess.
- **C068 — Friction-laden social reckoning versus synchronized public catharsis:** In scenes of public exposure, testimony, or institutional petition, Writer GPT-6.2 Astra (high) captures how crowds, boards, and wronged neighbors actually behave: audiences cling to reassuring illusions and go quiet at ugly truths, trustees grant partial compromises without money, and confessions lead to practical labor rather than warm absolution. Writer GPT-6.3 Astra (high) repeatedly stages rapid public conversions in which bystanders rally in unison or confirm victory with an affirming gesture.
  - Story 0108, `gpt-6.2-astra-high`:
    > Some of the children wore slings and some had no visible injury at all, a fact the audience appeared to find immensely reassuring.  They clapped, uncertainly at first, and my father held out his hands to help the little ones offstage.
    GPT-6.2 Astra (high) observes both the paying crowd's eagerness to rationalize exploitation and the complicit father's smooth public performance of tenderness, followed moments later by uneasy silence ("Nobody clapped for that").
  - Story 0348, `gpt-6.2-astra-high`:
    > That was how the work began, not with anybody forgiving anybody, but with the school janitor going downstairs for the book where he marked the spring floods against the bottom step.
    Atonement in GPT-6.2 Astra (high) does not dissolve resentment; neighbors move directly from the chemist's confession of manipulated sampling hours to the unglamorous shared work of checking records.
  - Story 0040, `gpt-6.2-astra-high`:
    > They could not give Nell her wages, but they could give her a key, and by the end of the week the parents had worked out a rota.
    Emil's testimony cannot reverse the bindery closure or win funding; it secures only physical access to the room, leaving working parents to supply the labor.
  - Story 0108, `gpt-6.3-astra-high`:
    > "Is there a lawyer here?"
    >
    > From the third row, a hand goes up.
    >
    > It's shaking, too.
    After the front row joins in counting the narrator's steps in unison and Ada publicly repents onstage, an audience member who signed a fear-removal consent form rises on cue in mirrored solidarity.
- **C032 — Self-implicating psychological turns versus tactile rule-legibility and nested mechanics:** The packet reveals a genuine craft trade-off between psychological interiority and formal-mechanical clarity. Writer GPT-6.2 Astra (high) repeatedly turns benign prompt attributes inward to indict a character's own silence, habit, or fondness for pat storytelling, but GPT-6.2 Astra (high)'s dense atmospheric compression can leave speculative rules blurry. Writer GPT-6.3 Astra (high) builds crisp, physically intuitive rules for surreal premises and executes multi-layer structural mechanics cleanly, while locating psychological insight in direct interpersonal honesty.
  - Story 0348, `gpt-6.2-astra-high`:
    > It had never occurred to either of us that a talent for knowing when to come in also meant knowing how long you could keep quiet.
    GPT-6.2 Astra (high) converts the prompt attribute "symphonically minded" from an endearing musical trait into a sharp moral indictment of white-collar complicity at the polluting mill.
  - Story 0156, `gpt-6.2-astra-high`:
    > Already she could hear herself telling that one at a meeting, moving the council ladies to tears, shutting the little door of the story with its satisfactory click.
    With no external antagonist present, GPT-6.2 Astra (high) locates the conflict inside the restorer's own professional temptation to turn open historical wonder into another crowd-pleasing anecdote.
  - Story 0156, `gpt-6.3-astra-high`:
    > The chair tipped backward.  I caught myself on Dad's shoulders, slipped, and landed hard on the kitchen linoleum.  The nickel spun on the table above my head.  As it fell flat I felt the plank under my knees and heard the last thin thread of my daughter's question.
    GPT-6.3 Astra (high) executes "nested awakenings" with superior structural precision, dropping into three progressively deeper dream frames and physically tumbling backward out through every layer in exact reverse sequence.
  - Story 0359, `gpt-6.3-astra-high`:
    > At the moment a sculptor's chisel first strikes marble, the silence in the room sets hard.  A quick hand can catch it before it hits the floor.  My father caught it on the back of his wrist, the way a waiter carries a tray.
    GPT-6.3 Astra (high) makes an abstract speculative concept ("sculpted hush") immediately legible and tactile, establishing concrete physical stakes for how the town's winter hibernation cradle works.
  - Story 0348, `gpt-6.3-astra-high`:
    > As the pieces fall into place, I feel the old, shameful relief of having a technical problem to solve.  All I have to do now is walk up my side of the river and give Ellen the signal.
    Demonstrates that GPT-6.3 Astra (high)'s explicit, accessible staging is fully capable of sharp psychological self-scrutiny when the narrator catches himself hiding behind fluid mechanics to avoid apologizing.
- **C049 — GPT-6.3 Astra (high) more often dramatizes repair as a process:** GPT-6.3 Astra (high) shows a modest advantage in psychological and procedural causality. Characters are given unequal time to absorb discoveries, wounds are not instantly cured, and a failed preservation scheme is redesigned and maintained. GPT-6.2 Astra (high) sometimes permits one illuminating analogy to unlock a solution very quickly, although this is selective compression rather than a general inability to plot.
  - Story 0008, `gpt-6.3-astra-high`:
    > Then I remembered that I had known since March and had given myself until July to get used to it.
    Nell’s recognition of her own adjustment time supplies a precise psychological reason for her apology; knowing the truth does not automatically confer the right way to disclose it.
  - Story 0102, `gpt-6.3-astra-high`:
    > It would take all summer for the wound I'd given him to heal.  But that night, walking home, we had our first argument about how to raise our son.
    The shared vision changes the marriage without retroactively excusing cruelty; renewed futurity and continuing injury are allowed to coexist.
  - Story 0336, `gpt-6.3-astra-high`:
    > At dusk the roof went dark.
    The first costly solution fails outright, forcing the story beyond a single inspirational answer.
  - Story 0336, `gpt-6.3-astra-high`:
    > That afternoon we bent a dozen young willow wands through the falls without cutting them free of their roots.
    The redesign follows from the failure and from grafting: preservation becomes continuous living growth, with further pruning and communal labor still required.
  - Story 0336, `gpt-6.2-astra-high`:
    > "Leave it wrapped," Ada said, closing his fingers around the paper.  "Show him what you have."
    GPT-6.2 Astra (high)’s seed insight elegantly converts uncertainty into hope, but the insight rapidly becomes the strand that enables the father’s crossing, leaving less procedural development than GPT-6.3 Astra (high)’s version.
- **C041 — Concepts turned into institutions:** GPT-6.2 Astra (high)'s strongest intelligence is social and conceptual. It turns an abstract brief concept into a working procedure with winners and losers, and it keeps two incompatible memories of one event in view without resolving them. GPT-6.3 Astra (high) usually turns concepts into ingenious devices or physical mechanisms instead.
  - Story 0171, `gpt-6.2-astra-high`:
    > no clerk's kin could take water until the last house served had had enough.
    Redemption is given a distributive rule with a concrete cost to the redeemer's own family. Her brothers lose the orchard.
  - Story 0171, `gpt-6.2-astra-high`:
    > What Bet remembered, though it had happened before her birth, was theft.
    Inherited grievance is set against Ina's remembered relief. This is dual-perspective social perception.
  - Story 0317, `gpt-6.2-astra-high`:
    > finding her mother's seed already there, under Other Acceptable Solutions.
    GPT-6.2 Astra (high) sees that codifying answers would destroy the openness the buyer wants to purchase. This is a conceptual insight about "safeguarding space for innovation."
  - Story 0141, `gpt-6.2-astra-high`:
    > In print their mother's last words, spoken as the ambulance men eased her through the narrow door, had been a quite unambiguous "Let me go."
    It ties the professional habit of reimagining speech to a specific ethical harm done to the family.
- **C029 — Designing beyond the single rescue:** GPT-6.2 Astra (high)’s most distinctive social intelligence is the design of reusable interfaces. The story asks not only whether one person can be helped, but who can attach a new idea, who will read the notice, where answers will go, and how the next person can use the same structure. GPT-6.3 Astra (high) more often culminates in a singular reunion, performance, or artwork. This is a difference in social scale and maintenance, not simply a preference for happy endings.
  - Story 0065, `gpt-6.2-astra-high`:
    > Outside, anybody with an idea and a matching socket could borrow the river.
    The socket converts a one-time choice between millstones into an open standard for future, presently unimagined uses. Its simplicity makes innovation available without requiring Nell to foresee every invention.
  - Story 0196, `gpt-6.2-astra-high`:
    > While he was gone to Little Bethel she made two copies, one for the cookhouse and one for the next place the track might go.
    Ruth’s archive becomes mobile and redundant rather than remaining a unique repository. The duplication anticipates both a dispersed readership and the workers’ future movement.
  - Story 0196, `gpt-6.2-astra-high`:
    > At the foot of each she wrote a direction for sending back word; when he came to the door she asked him what time the eighty men sat down to eat.
    The administrative detail supplies a return path and an actual occasion for reading. Care becomes executable procedure, including what happens after answers arrive.
  - Story 0196, `gpt-6.3-astra-high`:
    > In letters tall enough to read from our own side of the river it said, I AM WAVING.
    GPT-6.3 Astra (high)’s corresponding climax is a brilliant single act of communication tailored to the letter’s terms. It completes this reunion beautifully but does not attempt the reusable search infrastructure designed in GPT-6.2 Astra (high)’s version.
- **C033 — Recurring prose architecture: GPT-6.2 Astra (high)'s corrective antitheses and dense blocks versus GPT-6.3 Astra (high)'s beat paragraphs and ALL-CAPS inscriptions:** Checked across all five stories per writer (0028, 0156, 0303, 0348, 0359), each relies on a distinct macro-syntactic engine. Writer GPT-6.2 Astra (high) writes 5/5 stories in 7 to 13 dense, dialogue-light paragraphs, pivots 5/5 stories on an aphoristic "not A, but B" corrective redefinition (0/5 as a pivot template in GPT-6.3 Astra (high)), decomposes awkward prompt phrases rather than pasting them verbatim, and introduces prompt attributes via a recurring maternal childhood formula in 2/5 stories (0348, 0359; nonmatches 0028, 0156, 0303). Writer GPT-6.3 Astra (high) writes 5/5 stories in 33 to 49 clipped paragraphs punctuated by one-line dramatic beats, splices abstract prompt phrases verbatim, spotlights pivotal text in ALL CAPS in 4/5 stories (0028, 0156, 0348, 0359; nonmatch 0303), and resolves 3/5 plots by writing an official classification entry (0028, 0303, 0359; nonmatches 0156, 0348).
  - Story 0028, `gpt-6.2-astra-high`:
    > He was beginning another verse when Sella saw what she had got wrong about the unfinished job.  The nurse had not failed to finish it; the city had failed to give it a name.
    First anchor of GPT-6.2 Astra (high)'s 5/5 corrective-antithesis habit: the story's conceptual turn arrives as a balanced negative-positive redefinition.
  - Story 0348, `gpt-6.2-astra-high`:
    > That was how the work began, not with anybody forgiving anybody, but with the school janitor going downstairs for the book where he marked the spring floods against the bottom step.
    Second anchor of GPT-6.2 Astra (high)'s corrective-antithesis habit, retaining the exact "not with A, but with B" essayistic cadence even inside a first-person realist narrator.
  - Story 0359, `gpt-6.2-astra-high`:
    > She tipped the amber sheet edgewise; the ruled lines disappeared and the narrow edge picked up the red like a wick taking fire.  What she had to unfetter was not the song but the listening, held all these years to seven tidy lines.
    Third anchor of GPT-6.2 Astra (high)'s corrective-antithesis pivot ("not the song but the listening"), showing both its conceptual elegance and its recognizable authorial stamp across unrelated worlds.
  - Story 0348, `gpt-6.2-astra-high`:
    > My mother, who played viola, used to call me symphonically minded because even as a girl I could keep my place through forty bars of rest.
    First anchor of GPT-6.2 Astra (high)'s unprompted maternal-anecdote template for introducing a required character attribute.
  - Story 0359, `gpt-6.2-astra-high`:
    > Her mother used to call her synesthetically blessed, generally while trying to discover which perfectly inaudible shade of yellow was keeping the child awake.
    Second anchor of the identical syntactic slot ("[Possessive] mother... used to call [pronoun] [prompt attribute]") paired with a humorous childhood memory.
  - Story 0028, `gpt-6.2-astra-high`:
    > The nurse was trapped in backward sight, a condition familiar to anyone who had ever tried to move an iron worker off the site of its last unfinished job.
    Shows GPT-6.2 Astra (high) decomposing a rigid prompt phrase ("retrocognitively trapped") into organic vernacular worldbuilding.
  - Story 0028, `gpt-6.3-astra-high`:
    > A nurse who invented a kindness remained retrocognitively trapped in the moment of invention until a clerk could supply a human precedent or erase the offending memory.
    Contrasts GPT-6.3 Astra (high)'s habit of splicing technical prompt phrasing verbatim into legal or bureaucratic rule definitions, before resolving the scene with the standalone ALL-CAPS inscription PROVISION OF BLANKETS IN EXTREME COLD.
  - Story 0156, `gpt-6.3-astra-high`:
    > The editor gave us the center spread for free.  Across the top, in type usually reserved for tornadoes, ran the question WHO RODE THIS TRAIN?
    Anchors GPT-6.3 Astra (high)'s 4/5 ALL-CAPS display-text habit at the story's turning point in a contemporary setting.
  - Story 0359, `gpt-6.3-astra-high`:
    > In the space marked MINIMUM ANNUAL REQUIREMENT, she wrote ONE NEW THING.
    Combines GPT-6.3 Astra (high)'s single-sentence paragraph cadence, official form-filling resolution (3/5 stories), and ALL-CAPS display closer (4/5 stories).
- **C014 — World-native absorption and somatic grounding versus bureaucratic containers for prompt labels:** When integrating abstract prompt requirements, Writer GPT-6.3 Astra (high) repeatedly constructs bureaucratic paperwork or "My job was/is to..." exposition (exact job-opener in 2/5: 0135, 0396; official paper/charter/ledger slots in 4/5: 0135, 0170, 0330, 0396; nonmatch: 0257) to paste verbatim strings. Writer GPT-6.2 Astra (high) (0/5 verbatim bureaucratic containers) absorbs abstract brief terms into world-native thought while grounding magical objects in working-class domestic clutter and minor bodily awkwardness across 5/5 stories (0135, 0170, 0257, 0330, 0396).
  - Story 0135, `gpt-6.3-astra-high`:
    > On my appointment papers, under Special Aptitudes, the imperial examiner had written "reactively visionary."
    GPT-6.3 Astra (high) invents an administrative form specifically to house an awkward abstract prompt attribute inside quotation marks.
  - Story 0396, `gpt-6.3-astra-high`:
    > My job is to teach these children to map empathy onto action.
    Matches 0135 GPT-6.3 Astra (high) ("My job was to compile fragments into meaning"), pasting modern rubric language directly as a narrator's job statement.
  - Story 0135, `gpt-6.2-astra-high`:
    > It had been beaten flat for a saucepan, but the herald's trumpet valve had been too thick to hammer and his widow used it for a bobbin.  They unwound forty yards of black thread in a kitchen fragrant with toast, the first commonplace kindness of that day.
    GPT-6.2 Astra (high) domesticates the required heraldic artifact into post-war kitchen thrift, while earlier translating "reactively visionary" into native character psychology ("see what might be done only after something had been done wrong").
  - Story 0330, `gpt-6.2-astra-high`:
    > On a sleeper above the pool sat a young woman rubbing two red grooves over her ears where a halo had been pinned too tight.
    Rather than treating the aerialist's halo solely as a luminous relic, GPT-6.2 Astra (high) anchors the magical memory in physical pinching, freckles under stage powder, and soap carving.
  - Story 0396, `gpt-6.2-astra-high`:
    > in the minutes Ada herself had called it an isolated incident.  She had meant that it would not happen again.  What a small, brave exception it had been, scarcely more than the width of a shopfront, and big enough to get a town through.
    GPT-6.2 Astra (high) metabolizes the prompt concept "courageous anomaly" into idiomatic reflection ("a small, brave exception") contrasted against Ada's own stiff committee language ("an isolated incident").
- **C025 — Ironizing versus embedding the mandated abstraction:** Both writers must state a prompt-supplied abstract motivation, so the phrase itself is not a habit. Their handling of it is consistent and opposite:
- GPT-6.2 Astra (high) restates the phrase and immediately glosses it, either deflating it with wit or redefining it as a concrete sensation.
- GPT-6.3 Astra (high) turns the phrase into an in-world object or a remembered childhood choice, or has the narrator hesitate over it.
GPT-6.2 Astra (high)'s approach shows analytic command of the brief. GPT-6.3 Astra (high)'s approach integrates the brief more seamlessly into the characters.
  - Story 0296, `gpt-6.2-astra-high`:
    > She wanted to discover what mirrors don't show, what a hand feels like from the inside as it lets something go.
    The appositive converts the abstraction into a bodily question that the plot then answers.
  - Story 0080, `gpt-6.2-astra-high`:
    > As a girl Nell had wanted to become the archeologist of abandoned dreams, a profession she imagined required a spoon and unlimited time.
    The same move, but ironizing rather than redefining.
  - Story 0084, `gpt-6.3-astra-high`:
    > Father wrote the number down inside the lid under a grand heading in red ink.
    The motivation phrase becomes a physical inscription the father made, setting up "THE FREQUENCY OF BELONGING." as a found object.
  - Story 0296, `gpt-6.3-astra-high`:
    > All morning I sat beneath his horse, trying to decide whether I wanted to discover what mirrors don't show.
    GPT-6.3 Astra (high) makes the mandated motive a matter of the narrator's reluctance rather than a narratorial gloss.
- **C038 — GPT-6.3 Astra (high)'s stock name and schoolroom gloss:** GPT-6.3 Astra (high) reuses the name Kit and repeatedly naturalizes the brief's invented concept as something schoolchildren know or a schoolmaster taught. The name appears in 3 of 5 stories: 0078, 0141, 0317. It is absent in 0171 (Nell, Amaya) and 0282 (unnamed narrator). The school gloss appears in 3 of 5 stories: 0078, 0141, 0282. 0171 instead uses a field circular, and 0317 uses "what Dad used to say." All 5 were checked. The gloss is efficient worldbuilding, but it is interchangeable phrasing: the same sentence frame carries different nouns from brief to brief.
  - Story 0078, `gpt-6.3-astra-high`:
    > Every schoolchild knew what happened when the tide blew through those miles of hollow stone.
    The concept is installed as common knowledge. The same story adds "Our music master called this fractal generating."
  - Story 0141, `gpt-6.3-astra-high`:
    > Any schoolchild can make this ephemeral compass.
    The same construction is applied to a different required concept. The story also adds "our schoolmaster."
  - Story 0282, `gpt-6.3-astra-high`:
    > At school we'd learned about transitional objects
    A third instance of the classroom frame being used to deliver the brief's core concept.
  - Story 0317, `gpt-6.3-astra-high`:
    > Upstairs, among her son Kit's orchids, eight empty workbenches stood in rows.
    Kit recurs as a son here, after being the boy narrator in 0078 ("People sleep against those logs, Kit.") and the erased sister in 0141 ("my elder sister, Kit").
- **C066 — Explanation versus enacted insight:** GPT-6.3 Astra (high) more often names the conceptual meaning of a pattern after discovering it; GPT-6.2 Astra (high) more often lets a gesture or repurposed material embody the correction. These are different forms of control. GPT-6.3 Astra (high)’s explicitness can fuse plot and emotion with great economy, while GPT-6.2 Astra (high)’s enactment can reveal a failure of attention without delivering a sermon.
  - Story 0397, `gpt-6.3-astra-high`:
    > All winter I'd been listening for a change in her breathing, and here it was in the distance between two taps.
    GPT-6.3 Astra (high) explicitly translates the rescue’s timing into an understanding of the mother’s declining capacity. The sentence is explanatory, but it also condenses the story’s entire listening problem.
  - Story 0397, `gpt-6.2-astra-high`:
    > She said yes and he started making a note; the acorn lay silent on the wood.  I put my hand over his moving pen.
    The silent acorn shows that the mother has not finished, and the stopped pen enacts the daughter’s revised attention. No character needs to explain that the doctor has answered too quickly.
  - Story 0084, `gpt-6.2-astra-high`:
    > She took the backing board out of her expensive frame and laid sensitized paper against the assembled glass, weighting it flat with the pilgrim's empty shoes.
    The frame and shoes acquire new uses that materially express Kit’s movement from possession toward circulation. Their reuse is plot action and psychological evidence simultaneously.
- **C045 — Antithetical hinges and staccato revelations:** GPT-6.2 Astra (high) repeatedly phrases discovery as a corrective antithesis, moving from the obvious thing to the thing that actually mattered. GPT-6.3 Astra (high) more often isolates discoveries in abrupt fragments or very short sentences. GPT-6.2 Astra (high)’s habit gives conceptual clarity but can pre-digest an insight; GPT-6.3 Astra (high)’s gives precise pacing but makes several revelations sound similarly staged.
  - Story 0102, `gpt-6.2-astra-high`:
    > It was the description of the ceiling that got her admitted, not the declaration of love.
    The antithesis distinguishes verifiable shared knowledge from emotional assertion while also supplying the scene’s dry humor.
  - Story 0195, `gpt-6.2-astra-high`:
    > They quarreled for a winter, not about the truth, which he accepted with an ease that made her eleven years of silence feel very expensive, but about bronze.
    The delayed second term overturns the expected conflict and reveals the psychological cost of Linn’s silence without simply praising truth-telling.
  - Story 0336, `gpt-6.2-astra-high`:
    > What had held the crossing all these years was not the look of that tree.
    This is the same corrective hinge in conceptual form: successful imitation is distinguished from the essence required by the crossing.
  - Story 0008, `gpt-6.3-astra-high`:
    > Mine made six.
    The tiny separate sentence makes the apparently independent maternal memory become evidence of a shared source.
  - Story 0195, `gpt-6.3-astra-high`:
    > Four hands.
    The fragment isolates the mechanical fact that breaks Nell’s repetitive solitude and makes her seek her father’s participation.
- **C007 — Lightness carries different closure ethics:** In 0090 GPT-6.2 Astra (high) makes release coincide with an admission of vengeful pleasure and does not undo the commandant’s death. GPT-6.3 Astra (high) turns release into laughter, reintegration, and a revived game. Elsewhere GPT-6.2 Astra (high) can similarly leave an injury visible after the practical repair. The difference is between preserving a moral or material residue and transforming the discovery into shared feeling; neither approach is inherently subtler.
  - Story 0090, `gpt-6.2-astra-high`:
    > "No," she said, "it wasn't anybody else I was thinking of."  "I wanted him to hurt the way my brother hurt, and for a little while he did."
    Ada’s rising lightness accompanies confession rather than innocence. The emotional release does not purify her pacifism or simplify her motive.
  - Story 0090, `gpt-6.2-astra-high`:
    > She covered the dead man before she let herself look at the living one.
    The final reunion is explicitly sequenced around an irreparable death. The gesture gives the commandant dignity without converting his death into a fully consoling ending.
  - Story 0090, `gpt-6.3-astra-high`:
    > Somewhere in our chest a laugh got started.
    >
    > "Quick," we told him as our heels came off the floor.  "Get some string."
    GPT-6.3 Astra (high)’s collective “we” turns the same physical attribute into play and recalls Kit’s childhood clothesline kite. Lightness now certifies restored relationship rather than private release.
  - Story 0369, `gpt-6.2-astra-high`:
    > The mirrors also showed a porter taking flowers out to the bins, and there wasn't anything Nell could do about that.
    The mirrors improve what the mulberry trees can witness, but their expanded vision also reveals suffering that Nell cannot repair. GPT-6.2 Astra (high) preserves that negative capability inside the happy solution.
- **C064 — Closure without total restitution:** GPT-6.3 Astra (high) more often repays the opening emotional debt with a compact answer or fulfilled image. GPT-6.2 Astra (high) more often leaves an ethical remainder: another person’s autonomy, other claimants’ needs, or work exceeding the protagonist’s private satisfaction. This can create greater maturity, provided quietness is not automatically equated with depth.
  - Story 0106, `gpt-6.3-astra-high`:
    > Only this morning, fifty-four years later, did I learn what could possibly have made me happier.
    The reunion, the opening prophecy, and the once-hated bicycle all converge in one fulfilled happiest moment. It is emotionally effective and deliberately comprehensive closure.
  - Story 0120, `gpt-6.3-astra-high`:
    > "Tell me about your day," I said.
    >
    > "Which one?"
    >
    > "Today."
    The final word resolves the father’s chronological homesickness into a present-tense relationship, neatly closing the story’s governing opposition.
  - Story 0397, `gpt-6.2-astra-high`:
    > As for herself, she had come a long way and would like to finish what she had come to say.  The doctor turned his paper over to give her a clean page.
    Improved care does not conveniently revoke the mother’s wish to die. The narrative’s ethical achievement is making enough room for her answer, not producing a consoling conversion.
  - Story 0106, `gpt-6.2-astra-high`:
    > She let the light fall where it would and went to fetch her book of receipts.
    Nell forgoes a portrait of her own parents’ reunion and turns to the needs of other returning passengers. The ending redistributes attention rather than exhausting it on her reward.
- **C028 — Closing gestures either preserve damage or install continuance:** Both writers recurrently end with a concrete afterimage rather than an explanatory moral. GPT-6.3 Astra (high)’s most distinctive endings reactivate an earlier gesture or image while leaving the original loss visibly unrepaired; this supports greater emotional ambiguity and a wider range of consolation. GPT-6.2 Astra (high)’s endings more often make care durable through resumed work, inclusion, or repetition. GPT-6.3 Astra (high) is favored specifically for willingness to leave damage in the final frame, not because ambiguity is inherently superior.
  - Story 0073, `gpt-6.3-astra-high`:
    > Then they take off running up my arm.
    The new pupil’s fingers repeat Mara’s running motif, creating hope without restoring Mara or erasing the narrator’s earlier refusal. The gesture is simultaneously recurrence, substitution, and possible departure.
  - Story 0228, `gpt-6.3-astra-high`:
    > By the time he got to the steep bit by the customs house, my face was gone and Rosa was six again.
    The narrator receives the longed-for individual portrait and then lets it vanish, while Papa returns verbally to Rosa. Recognition has occurred, but the family’s grief has not been neatly cured.
  - Story 0073, `gpt-6.2-astra-high`:
    > He laid his hand on mine, and this time I let the shuttle drop.
    The final gesture answers the opening failure to take the brother’s hand. Dropping the tool of livelihood makes reunion physically and economically legible while restoring forward movement.
  - Story 0228, `gpt-6.2-astra-high`:
    > That was what I could give her for a dozen pennies: all the time in the world, every day at noon.
    The ending interprets a continuing schedule as the love gift. Its resonance comes from maintenance across time rather than from a single revelation or irreversible loss.
- **C027 — Epistemic relays and the distribution of agency:** A recurring GPT-6.3 Astra (high) template gives the narrator the formal apparatus while a companion supplies the decisive reorientation or enabling labor. GPT-6.2 Astra (high) also writes collaborative discovery, but more often keeps the protagonist continuously responsible for initiating, framing, and carrying through the intervention. GPT-6.3 Astra (high)’s habit humbles expertise and makes intelligence communal; GPT-6.2 Astra (high)’s produces clearer accountability and momentum. Each can become constraining if repeated too exactly.
  - Story 0065, `gpt-6.3-astra-high`:
    > "Show me inside that one," Mother said.
    The narrator runs the predictive apparatus, but Mother identifies the need to inspect its failures and subsequently drives the practical redesign. The story’s knowledge is deliberately divided between them.
  - Story 0073, `gpt-6.3-astra-high`:
    > Mara was a grim optimist.  She figured on meeting sixty consecutive bastards and made two wax flasks big enough to get us past eighty.
    Mara supplies the mathematics, reserves, and initiative; the narrator supplies the crucial admission of cowardice and later converts her project into art. Again, understanding and action pass between unlike minds rather than remaining with the narrator.
  - Story 0328, `gpt-6.3-astra-high`:
    > Ma did.  For nineteen winters she'd built that ridiculous snowman herself.  And every spring she'd gone out into the freezing muck with a flour sieve.
    The researcher’s final plan is possible only because Ma has unknowingly preserved both the arrowhead and the communal ritual. Years of maternal maintenance outperform the narrator’s professional archive.
  - Story 0073, `gpt-6.2-astra-high`:
    > I took them a strip of linen with a chalk line at one edge and a red thread at the other.
    The weaver translates her own craft knowledge into the proof, chooses the scope of the appeal, and carries it to the Council. Assistance does not displace her continuous agency.
  - Story 0228, `gpt-6.2-astra-high`:
    > Privately I promised myself that whatever else we ate she would have her hour in the ferns.  I had painted in the rigging for years on rush orders; all I needed now was to learn the people.
    The narrator perceives the hidden need, formulates the promise, and deliberately acquires the missing skill. The subsequent thirty-year arrangement grows directly from that sustained initiative.
- **C052 — GPT-6.2 Astra (high)'s closed three-name pool, corrective-negation syntax, and record audits:** Checked across all N=5 stories per writer, Writer GPT-6.2 Astra (high) displays three unprompted recurring habits with mixed artistic utility. First, in all 3/5 stories with personal names (0016, 0108, 0210; examined nonmatches 0307, 0397 have none), GPT-6.2 Astra (high) draws 100 percent of named characters from {Ada, Linn, Nell}—repeating Ada in 2/5 (0016, 0210) and Linn in 2/5 (0108, 0210)—whereas GPT-6.3 Astra (high) names characters in 3/5 (0016, 0108, 0397; nonmatches 0210, 0307) with 0/5 cross-story repeats. Second, in 5/5 stories (0016, 0108, 0210, 0307, 0397), GPT-6.2 Astra (high) defines motives by negating a softer cliché or excuse, including exact "not because ... but because" clauses in 2/5 (0016, 0210; nonmatches 0108, 0307, 0397 use other motive-negation phrasings; GPT-6.3 Astra (high) uses "not because ... but because" in 0/5). Third, GPT-6.2 Astra (high) reframes 4/5 briefs (0016, 0210, 0307, 0397; nonmatch 0108) around correcting misleading labels, charters, surveys, or transcripts.
  - Story 0016, `gpt-6.2-astra-high`:
    > "You can tell them now," said the widow, who was Nell's older sister Ada.
    Introduces Nell and Ada in an archive prompt containing no character names.
  - Story 0108, `gpt-6.2-astra-high`:
    > I had doubled for Lady Linn for sixteen years, through six horses and two changes of actress.
    Introduces Linn as the sole proper name in 0108.
  - Story 0210, `gpt-6.2-astra-high`:
    > "We have sixty children up the inlet," Ada said, "and they get wet at their sums."
    >
    > Linn had rehearsed so many things to say that all she could get out was a question about the cup.
    Combines Linn (from 0108) and Ada (from 0016) as mother and daughter, completing a 100 percent closed {Ada, Linn, Nell} personal-name lexicon across GPT-6.2 Astra (high)'s packet.
  - Story 0016, `gpt-6.2-astra-high`:
    > The hill people had called such arrangements symphonies of truth, not because nobody lied but because you could hear exactly where a lie left somebody else hanging.
    First exact instance of GPT-6.2 Astra (high)'s "not because ... but because" corrective-negation cadence, sharpening a sentimental prompt phrase into social accountability.
  - Story 0210, `gpt-6.2-astra-high`:
    > She had a key now, not because Linn thought she would stay but because sometimes the old woman went to bed before the ferry came in.
    Second exact "not because ... but because" construction, explicitly rejecting sentimental reunion in favor of practical adult autonomy.
  - Story 0397, `gpt-6.2-astra-high`:
    > She had been a court stenographer for thirty years and knew the difference between what a person said and what somebody thought would look better on paper.
    Anchors GPT-6.2 Astra (high)'s 4/5 record-accuracy motif alongside 0307's altered dam survey ("thirty roofs" changed to "thirty households"), 0016's relabeled LOAN cylinders, and 0210's contested municipal charter.
- **C019 — Revelation by inscription versus revelation by utterance:** GPT-6.2 Astra (high)'s turning points are visual readings of marks: scratches revealed by raking light, a print developing, painted captions. Revelation is slow and interpretive, and the protagonist reads it. GPT-6.3 Astra (high)'s turning points are sounds breaking in: a replayed hour, a radio voice, a laugh, thawed breath. Revelation is sudden and the character receives it. This changes each writer's climax rhythm.
  - Story 0080, `gpt-6.2-astra-high`:
    > Low light drew shadows out of cuts that had been invisible from the height of a standing adult.
    The climax depends on reading inscribed marks under controlled light. It is an act of interpretation, not of hearing.
  - Story 0084, `gpt-6.2-astra-high`:
    > In the developing dish the sky came up in patches, dark where there had been no glass, deeper dark where the ridge shouldered its way among the stars.  The lit window emerged last.
    The resolution is a visual image developing in stages, consistent with the inscription mode.
  - Story 0226, `gpt-6.3-astra-high`:
    > Then I heard my own voice from the kitchen below.
    GPT-6.3 Astra (high)'s key reveal arrives as recorded sound the narrator had forgotten. Revelation intrudes rather than being deciphered.
  - Story 0084, `gpt-6.3-astra-high`:
    > A little boy is speaking our language.
    Even with the same required matrix chip and star-trail method as GPT-6.2 Astra (high)'s 0084, GPT-6.3 Astra (high) routes the climax through a radio voice.
  - Story 0138, `gpt-6.3-astra-high`:
    > The noise she made then shook the spoons in the drawer.  It took us a moment to recognize a laugh.
    The emotional peak is registered acoustically by the room-narrators.
- **C002 — Clipped cadence and quip ending versus mute closing gesture:** GPT-6.3 Astra (high) writes in many one-sentence paragraphs and fragments. All five GPT-6.3 Astra (high) stories (0040, 0054, 0055, 0179, 0191; all checked) end on a one-line paragraph that reverses an earlier image, often as speech or a narratorial quip. GPT-6.2 Astra (high)'s paragraphs are long throughout. Four of five GPT-6.2 Astra (high) endings (0040, 0055, 0179, 0191) close on a silent enacted gesture or a written word. The fifth, 0054, ends on an action plus an explicitly stated value. Both writers use callbacks; the modes differ. GPT-6.3 Astra (high)'s signature is effective but makes endings predictable in shape.
  - Story 0055, `gpt-6.3-astra-high`:
    > She was good.
    A typical GPT-6.3 Astra (high) single-sentence paragraph functioning as a dramatic pivot.
  - Story 0179, `gpt-6.3-astra-high`:
    > I took the table.
    The same clipped standalone-paragraph rhythm in a very different genre.
  - Story 0040, `gpt-6.3-astra-high`:
    > "Not on the first word," I said, and showed the court how to listen.
    The closing line is a callback punchline resolving the "suspended hush" layers.
  - Story 0191, `gpt-6.3-astra-high`:
    > "We've been singing it much too slow."
    The same quip-reversal closing, here in dialogue, recasting the hymn.
  - Story 0055, `gpt-6.2-astra-high`:
    > She left the shoes.
    A silent gesture ending, with meaning carried by what is not erased.
  - Story 0179, `gpt-6.2-astra-high`:
    > I held it open and he put his arms through.
    Another wordless physical close, enacting the "shifting grace" without stating it.
- **C053 — GPT-6.3 Astra (high)'s staccato micro-paragraphing and domestic-rule comfort template:** Checked across all N=5 stories, Writer GPT-6.3 Astra (high) relies in 5/5 (0016, 0108, 0210, 0307, 0397) on high-frequency micro-paragraphing (29–52 paragraphs per story) culminating in clipped one- or two-sentence physical or verbal closing beats, paired in 5/5 with the same structural arc: an early household craft rule or childhood code solves the crisis and recurs symmetrically at the end to seal family comfort. Writer GPT-6.2 Astra (high) writes in 5–14 paragraphs per story (0/5 clipped fragment closings). The isolated sentence in 0108 gives the revelation particular force.
  - Story 0108, `gpt-6.3-astra-high`:
    > "Is there a lawyer here?"
    >
    > From the third row, a hand goes up.
    >
    > It's shaking, too.
    Illustrates GPT-6.3 Astra (high)'s habitual staccato one-line paragraphing and punchy three-word curtain line echoing the trembling-hand motif.
  - Story 0397, `gpt-6.3-astra-high`:
    > "Is that what you came back for?" I asked.
    >
    > Her hand slid across the quilt until the silver tip touched the iron.
    >
    > One knock.
    >
    > I climbed in beside her.
    Repeats the identical micro-paragraph cadence—a two-word fragment paragraph followed by a five-word sentence—while paying off the early radiator knock code and skirt-hemming lesson in domestic intimacy.
  - Story 0210, `gpt-6.3-astra-high`:
    > My husband reached under the cutting table for my hand.
    >
    > This time, when he said she was happy, I said yes.
    Another two-line single-sentence-paragraph ending that symmetrically reverses the story's early false-comfort beat after the seamstress mother's measurement chant rebuilds civic life.
  - Story 0307, `gpt-6.3-astra-high`:
    > I lifted her onto my lap and lowered her feet into the water beside his.  Then I undid her braid.
    Closes 0307 with exact domestic role-reversal symmetry, echoing the narrator's childhood memory of sitting on father's knee undoing his braid while his stump soaked in the same blue basin.
  - Story 0108, `gpt-6.2-astra-high`:
    > When my father rang for Lady Linn, what came up was the sea.
    Because GPT-6.2 Astra (high) otherwise sustains dense multi-sentence paragraphs across all five stories, isolating this single thirteen-word sentence creates a theatrical jolt that GPT-6.3 Astra (high)'s constant micro-breaks cannot match.
- **C069 — Semicolon-hinged continuous paragraphs versus staccato deadpan undercuts and button endings:** Checked across all five matched stories, the writers exhibit starkly contrasting paragraph and sentence habits. Writer GPT-6.3 Astra (high) breaks 5/5 stories (0040, 0065, 0108, 0150, 0348; 0 nonmatches) into 33 to 52 clipped paragraphs with 0/5 stories using a semicolon, repeatedly deploying a two-paragraph deadpan undercut (a confident or lofty claim followed by an isolated one- or two-sentence deflation, echoed lexically by "spent the better part of" in 2/5 stories: 0040, 0065; nonmatches 0108, 0150, 0348) and closing 5/5 stories on a neat curtain-line button. Writer GPT-6.2 Astra (high) builds 7 to 13 dense paragraphs in 5/5 stories (0040, 0065, 0108, 0150, 0348; 0 nonmatches) and uses 3 to 6 semicolons in 5/5 stories to bind outer facts to unspoken complicity or physical consequence without manufacturing white-space cliffhangers.
  - Story 0348, `gpt-6.2-astra-high`:
    > The mill had found its acrylic binder in the east channel after a tank spill, but nothing in the west channel in samples taken at the same hour.  I had signed both sheets; I had not volunteered that the hour was my choice.
    Representative of GPT-6.2 Astra (high)'s 5/5 semicolon-hinge habit: official compliance and moral omission are held in tension inside one balanced sentence rather than split into dramatic micro-paragraphs.
  - Story 0040, `gpt-6.2-astra-high`:
    > The library was sonically reflective to an almost spiteful degree; a dropped spoon came back from the tiled vault with company.
    Another semicolon hinge in GPT-6.2 Astra (high), turning an abstract prompt attribute into concrete physical evidence within a continuous nine-paragraph narrative.
  - Story 0040, `gpt-6.3-astra-high`:
    > Halfway down the crystal I discovered that I no longer remembered my mother's voice.
    > I had reckoned without that.
    GPT-6.3 Astra (high)'s signature staccato two-step undercut: an emotional realization followed by a standalone five-word paragraph delivering dry self-deflation.
  - Story 0040, `gpt-6.3-astra-high`:
    > Peter had spent the better part of his life composing nasty letters to his mother and burning them in the kitchen sink.
    First instance of GPT-6.3 Astra (high)'s repeated idiomatic phrasing "spent the better part of" (2/5 stories), paired with GPT-6.3 Astra (high)'s wry domestic compression.
  - Story 0065, `gpt-6.3-astra-high`:
    > Now I wanted to give four hundred households a fuel allowance and the freedom to invent four hundred ways of living within it.
    >
    > Unfortunately, I'd spent the better part of a year demonstrating that we'd go hungry.
    Exact structural and lexical recurrence in GPT-6.3 Astra (high): an idealistic setup paragraph immediately punctured by a standalone one-sentence paragraph repeating "spent the better part of."
  - Story 0065, `gpt-6.3-astra-high`:
    > Before my pen could touch the blank page, the chairman leaned over to Mother.
    >
    > "How much," he whispered, "would you charge to build me one of those benches?"
    Illustrates GPT-6.3 Astra (high)'s 5/5 curtain-line button habit, here turning a civic dispute over winter survival into a sitcom-like closing wink from the opposing official.
- **C072 — Persona and pacing differentiation versus uniform staccato voice:** Although Writer GPT-6.3 Astra (high) varies genre and premise widely, GPT-6.3 Astra (high)'s narrative voice collapses back into one recognizable, breezy, quippy cadence regardless of narrator age, trauma, or grammatical person. Writer GPT-6.2 Astra (high) alternates flexibly between third-person limited (3/5: 0040, 0065, 0150) and first-person (2/5: 0108, 0348, versus 0/5 third-person in GPT-6.3 Astra (high)) and modulates experiential pacing and psychological posture to distinguish a sociable diaspora questioner, a claustrophobic stunt double in a dark iron lift, a reticent elderly linguist, and a complicit corporate chemist.
  - Story 0150, `gpt-6.2-astra-high`:
    > Each day after that, while the crew went deeper into the clay, Ada picked a different lane from the landing, asking wherever somebody had set a chair outside about the woman who took names.  She liked a question that got people out of their chairs to show her something.
    In third-person limited, GPT-6.2 Astra (high) adopts an unhurried, outgoing, sun-warmed peripatetic rhythm suited to "warmly curious" and "purposeful wandering."
  - Story 0108, `gpt-6.2-astra-high`:
    > I went down instead, into an iron box scarcely wider than my shoulders, and worked the foot treadle in the dark.  The cast bumped my hip all the way down.
    Switching to first person, GPT-6.2 Astra (high) narrows sensory focus to tight bodily confinement, mechanical rhythm, and physical dread without wise-cracking undercuts.
  - Story 0150, `gpt-6.3-astra-high`:
    > I could have discharged my obligation in ten minutes if she'd put anything on the parcel besides TO THE KEEPER OF THE WINTER PEAR.
    >
    > For six weeks I let it ride around in my bicycle basket.
    GPT-6.3 Astra (high)'s bereaved diaspora returnee speaks in the exact same punchy setup-and-deflation rhythm used by GPT-6.3 Astra (high)'s fairy-tale cartographer in 0065 and sixty-eight-year-old orphanage survivor in 0040.
  - Story 0108, `gpt-6.3-astra-high`:
    > Before the film, Ada will walk that girder to demonstrate what children can become if relieved of fear.
    >
    > The tickets came with consent forms.
    Even after shifting into second-person present tense for an embodiment of pure fear six minutes after a shattering discovery, GPT-6.3 Astra (high) reverts to crisp, sardonic one-line paragraph drops.
  - Story 0348, `gpt-6.3-astra-high`:
    > I'm a polymer chemist at a company that makes capsules for the pharmaceutical industry.  I could have made those shells in my sleep.
    >
    > It took me three weeks.  I kept trying to get the little row of gold dots right.
    GPT-6.3 Astra (high)'s grieving parent in 0348 uses the identical two-paragraph competence-undercut move, confirming a single charismatic house voice underlying GPT-6.3 Astra (high)'s varied genres.
- **C057 — Institutional satire and deadpan reversal:** GPT-6.3 Astra (high) has the sharper social wit. It repeatedly sets up a premise and undercuts it in a short following sentence, and it often aims the joke at power: a company censoring letters, a nursery owner's control, factory piece rates. The humor carries social perception, not just charm. GPT-6.2 Astra (high)'s humor is drier and more local.
  - Story 0039, `gpt-6.3-astra-high`:
    > At seventeen I had a pretty good idea what distressed a child.
    The next sentence, "By twenty I knew what distressed the company," turns a coming-of-age line into an indictment of corporate censorship of mothers' letters.
  - Story 0242, `gpt-6.3-astra-high`:
    > He called back the following Sunday to ask if we'd ever considered organizing.
    A pretend button company becomes a running labor joke. The father-daughter estrangement is repaired through shared mock activism.
  - Story 0132, `gpt-6.3-astra-high`:
    > This was a liberty he seldom extended to his employees or his children.
    It is followed by the one-line "I was both." The father's scientific detachment from plants is turned into a compressed critique of family control.
- **C058 — GPT-6.3 Astra (high)'s confessional-hook opening and recycled props:** GPT-6.3 Astra (high) opens every story with a paradoxical first-person hook. Checked 5/5: IDs 39, 120, 132, 150, 242. Below that, GPT-6.3 Astra (high) recycles small furniture. Pears appear in 3/5 (39, 132, 150); checked nonmatches are 120 and 242. The number eleven appears in 3/5 (120, 132, 150); checked nonmatches are 39 (seventeen, twelve) and 242 (two years). Eddie appears in 120 and 132. The hook is a strong signature, but it makes every story feel like the same raconteur starting a yarn.
  - Story 0039, `gpt-6.3-astra-high`:
    > I used to sweeten the mail for a living.
    A "used to" confession states the narrator's compromised trade as a hook.
  - Story 0150, `gpt-6.3-astra-high`:
    > On the island where I was born, we used to finish journeys for the dead.
    The same "used to" construction and the same move of stating an odd custom flatly.
  - Story 0242, `gpt-6.3-astra-high`:
    > For nearly two years my father believed I sold buttons.
    A paradox hook with the reversal saved for the next sentence ("never bought a single button").
  - Story 0132, `gpt-6.3-astra-high`:
    > The pear tree was still there, and this time it had pears.
    A pear supplies the closing image here. Pears also anchor the revelation in 39 ("before she mentioned the pears") and the central object in 150 (the winter pear).
  - Story 0120, `gpt-6.3-astra-high`:
    > At eleven successive auditions I'd coaxed six lovely bars out of my daughter's walk
    Eleven recurs as GPT-6.3 Astra (high)'s default duration. Compare "For eleven years he'd been watching a stump" (132) and "For the eleven days it took the women to excavate the tomb" (150).
- **C022 — GPT-6.3 Astra (high)'s signature: repetition-with-variation, felt-in-the-teeth, officials in comic trousers:** GPT-6.3 Astra (high) repeats an action or line with a small change, so the change itself carries the emotional turn. This is clear in 0080, 0138 and 0296. 0226 has a call-and-response couplet form, but that is prompt-shaped, and 0084 was checked with no clear match. GPT-6.3 Astra (high) also has two narrower tics:
- Physical reception of sound "in the teeth", in 0080 and 0226. GPT-6.2 Astra (high) was checked with no instance.
- Child-voiced nonsense about authority figures' trousers, in 0084 (unprompted) and 0226 (inside the prompted poetry).
The repetition device is a genuine structural tool. The trousers and teeth tics are interchangeable ornaments.
  - Story 0138, `gpt-6.3-astra-high`:
    > At eight every morning a boy named Tomas kissed his mother goodbye.  At one minute to eight he was back at the table, peeling an orange.
    This establishes the pattern that the ending varies ("At one minute past eight he came running back for his orange").
  - Story 0296, `gpt-6.3-astra-high`:
    > Three times I stopped beside a running stream.  Three times I put the stopper back.
    Paired anaphoric repetition used to render hesitation.
  - Story 0080, `gpt-6.3-astra-high`:
    > Nell felt each shudder of the winch in her back teeth.
    First instance of the teeth-as-receiver image.
  - Story 0226, `gpt-6.3-astra-high`:
    > Kit's laugh came in three bright peals, the last one climbing so high I always felt it in my teeth.
    Same bodily image in an unrelated brief.
  - Story 0084, `gpt-6.3-astra-high`:
    > "... a silver spoon, a bucket of eels and the mayor's best trousers."
    Unprompted comic inventory mocking an official's clothing.
  - Story 0226, `gpt-6.3-astra-high`:
    > "Wear little trousers on each head," she sang, quite solemnly.
    The same joke shape about authorities' trousers recurs, though here inside required poetry.
- **C060 — Modal range: literalized fabulism versus rationalized realism:** GPT-6.3 Astra (high) shifts mode to suit each brief. It writes outright fabulism in three stories (39, 120, 132) and grounded realism in two (150, 242), with narrators of varying sex and age, all in first person. GPT-6.2 Astra (high) keeps one realist, communal, wry register across all five. GPT-6.2 Astra (high) converts speculative prompt elements into plausible phenomena or trades. GPT-6.2 Astra (high)'s variety lies in social milieu, not mode or voice. Both writers' modes succeed; GPT-6.3 Astra (high) simply demonstrates more of them.
  - Story 0132, `gpt-6.3-astra-high`:
    > One Sunday at dawn he tucked a linden leaf under his tongue and stepped backward into the tree beside the stump.
    Metamorphosis is literal, treated deadpan, and tied to a domestic problem (an overcontrolling father).
  - Story 0120, `gpt-6.3-astra-high`:
    > below them another crowd hung by the soles of their boots in an upturned hush.
    The mirrored horizon becomes a surreal inverted crowd, a symbolic mode.
  - Story 0150, `gpt-6.3-astra-high`:
    > I tucked my hair under the rubber flowers and waded in.  The water was cold enough to hurt my teeth.
    The same writer in fully realist, bodily register, ending on a ritual whose meaning stays human-scale.
  - Story 0120, `gpt-6.2-astra-high`:
    > Beyond the glass the first thin light had made a mirrored horizon, a strip of rose under the black far shore as well as over it.
    GPT-6.2 Astra (high) naturalizes the same element as an optical effect, consistent with its realist default.
  - Story 0039, `gpt-6.2-astra-high`:
    > for sixpence a passenger could take away the sea.
    Even capturing sounds in jars becomes a mundane souvenir trade, magic folded into commerce.
- **C015 — Unprompted parent-daughter template and stock name reuse in GPT-6.3 Astra (high) versus varied relational configurations in GPT-6.2 Astra (high):** Checked across all five stories per writer, Writer GPT-6.3 Astra (high) centers 5/5 stories (0135, 0170, 0257, 0330, 0396; nonmatches: none) on an unprompted parent-daughter bond featuring the exact phrase "my daughter," and in 2/2 stories that name characters (2/5 overall: 0170, 0257; unnamed nonmatches: 0135, 0330, 0396) reuses the stock name "Nell." Writer GPT-6.2 Astra (high) uses "my daughter" or a parent narrator in 0/5 stories (nonmatches: 0135, 0170, 0257, 0330, 0396) and assigns four distinct names across 4/5 named stories (0135 Iona, 0170 Tess, 0330 Eli, 0396 Ada; unnamed nonmatch: 0257).
  - Story 0135, `gpt-6.3-astra-high`:
    > Ever since my daughter was born I had been looking for a woman with one pointed ear like ours.
    Even in a civic exile-archive prompt, GPT-6.3 Astra (high) introduces an unprompted young daughter alongside the narrator's parents to anchor emotional stakes.
  - Story 0170, `gpt-6.3-astra-high`:
    > By the spring Nell turned twelve, I had silvered six hundred such mirrors and coughed enough blood to ruin a dozen aprons.
    Opening after "my daughter's trade mirror," GPT-6.3 Astra (high) casts the story as a dying mother fighting to save her daughter, naming her Nell.
  - Story 0257, `gpt-6.3-astra-high`:
    > In the fourth winter after Nell died, I sold our bed to buy another visit to the timeless observatory.
    GPT-6.3 Astra (high) reuses the exact name Nell for the deceased wife/mother while centering the plot on "my daughter Kit" and her wedding bracelet.
  - Story 0330, `gpt-6.3-astra-high`:
    > At the inquest, they asked my father, the silent carousel carpenter, whether he accepted that I had drowned.  He wrote on his slate, "I believe my daughter is still holding her breath."
    Here GPT-6.3 Astra (high) flips POV to the nine-year-old child, yet retains both the devoted father-daughter rescue arc and the verbatim phrase "my daughter."
  - Story 0396, `gpt-6.3-astra-high`:
    > On the table between us my daughter is counting the fingers of her left hand with her thumb.  She does this whenever she has to be brave.
    Completes GPT-6.3 Astra (high)'s 5/5 recurrence: a peacekeeper prompt becomes a father deciding whether to subject his apprentice daughter to surgery.
  - Story 0257, `gpt-6.2-astra-high`:
    > By the time I admitted what I had done, twenty-three women in our district were wearing pieces of me instead of their husbands.
    Illustrates GPT-6.2 Astra (high)'s rotation away from nuclear-parent defaults: 0257 pairs an unrelated disgraced artisan with a widow customer, alongside sisters (0135, 0170), adult child and father (0330), and sister and disabled brother (0396).
- **C017 — Substantive adaptation of POV, social canvas, and requested register versus collapsing briefs into wholesome family rescue:** Within the packet's craft-fable prompt set, Writer GPT-6.2 Astra (high) adapts narrative distance, plot shape, and emotional register to fit each brief—switching to third-person limited when civic or historical breadth is needed (2/5: 0135, 0396) and first-person for intimate moral reckoning (3/5: 0170, 0257, 0330), while honoring distinct tones like "subdued ardor" (0257). Writer GPT-6.3 Astra (high) remains in first-person across 5/5 stories (0135, 0170, 0257, 0330, 0396) and collapses disparate briefs back into wholesome family devotion.
  - Story 0135, `gpt-6.2-astra-high`:
    > The children had gone inland to be brought up speaking correctly, while their parents went to the islands to cut peat.  Now there were grown men and women in three inland towns who knew no other fact about themselves than that they had once crossed water.
    GPT-6.2 Astra (high) chooses third-person panoramic restraint to frame exile as collective colonial erasure across an entire community rather than a single family's puzzle.
  - Story 0257, `gpt-6.2-astra-high`:
    > The first poppy we made opened beautifully but would not bow; I had forgotten that half the pleasure of his signal had been seeing it subside unnoticed.
    Switching to first-person intimacy, GPT-6.2 Astra (high) nails the requested tone of "subdued ardor" through private marital erotic signaling across crowded rooms and restrained respect between two women.
  - Story 0257, `gpt-6.3-astra-high`:
    > "No, I want something genuinely artificial, Papa, all gold and little wheels."  She bent her bare arm until her fingertips touched her shoulder, then slowly straightened it.  "But it has to do that."
    Faced with the same "subdued ardor" mourning-jewelry brief, GPT-6.3 Astra (high) briefly notes spousal grief before collapsing the story's center of gravity back into cheerful father-daughter wedding preparation.
  - Story 0135, `gpt-6.3-astra-high`:
    > Then I gave the low, ridiculous hoot of a wood pigeon, and both my father and my daughter looked up.
    Contrasts with 0135 GPT-6.2 Astra (high)'s bleak archival open-endedness, converting post-exile trauma into an endearing three-generation family comedy on the quay.
- **C021 — GPT-6.2 Astra (high)'s sentence kit: belief-revision clauses, paired semicolons, and deflating wit:** GPT-6.2 Astra (high) repeatedly uses three devices. The first is a sentence that states a long-held belief and then corrects it. Strict wording appears in 2/5 stories (0080, 0084). A looser belief-revision appears in 0138 ("He had not known they remembered anybody") and 0226 ("Yet here was a child"), for 4/5. 0296 was checked and does not match. The second is semicolon-balanced anaphora, found in 0080 and 0084; it was checked in 0138, 0226 and 0296 and not found in that form. The third is a dry appositive that undercuts a grand phrase, found in 0080 and 0138. These give GPT-6.2 Astra (high) a recognizable, intelligent cadence. They also make GPT-6.2 Astra (high)'s insights arrive pre-digested as narrator commentary rather than dramatized.
  - Story 0080, `gpt-6.2-astra-high`:
    > All her life she had thought that job was what her mother had settled for when the yard shut down.
    Explicit statement of a prior belief, positioned to be overturned.
  - Story 0084, `gpt-6.2-astra-high`:
    > Kit had imagined her mother cutting that plate with shut eyes, out of fairness or grief; now she saw how neatly the cut spared the house.
    The same revision syntax ("had imagined... now she saw") for a mother's misread act in a different brief.
  - Story 0080, `gpt-6.2-astra-high`:
    > Every boat they finished got a brass number; every boat they failed to sell survived as a few cuts in wood, crossed out by the next keel.
    Semicolon-paired anaphora.
  - Story 0084, `gpt-6.2-astra-high`:
    > Every autumn she kept the lamp burning for the people who climbed back up; every autumn she caught herself counting them
    The identical construction recurs in a different story.
  - Story 0138, `gpt-6.2-astra-high`:
    > He had taken the job to discover what happens after goodbye, an astonishing error of judgment for an immortal to have made.
    The deflating appositive turns a prompt's lofty motivation into dry irony.
  - Story 0080, `gpt-6.2-astra-high`:
    > a profession she imagined required a spoon and unlimited time.  Now she had twenty minutes and a crowbar.
    The same ironizing move applied to a different mandated motivation.
- **C059 — GPT-6.2 Astra (high)'s front-loaded timeframe and self-image deflation:** GPT-6.2 Astra (high) opens 4/5 stories with the brief's timeframe phrase before a named protagonist: IDs 39, 132, 150, 242. The checked nonmatch is 120, which opens with "The last time the old button cutters gathered." The repeated phrase "On the first ... morning" appears in 132 and 150.

GPT-6.2 Astra (high) also tends to handle the required motivation as a past, grandiose self-image that the ending revises into humbler service. This is clearest in 39 and 242; 120 and 132 present it as a deferred childhood or adult wish. Smaller tics appear in two stories each: "said, almost [adverb]" (39, 120) and "ridiculous" at the emotional peak (39, 242). The deflation move gives GPT-6.2 Astra (high) a consistent ethical spine, but it also yields a recurring plot template in which the expert learns to stop imposing.
  - Story 0132, `gpt-6.2-astra-high`:
    > On the first dry morning of storm season, Nell Voss went out to the mossy trellis
    Timeframe clause first, then the named protagonist.
  - Story 0150, `gpt-6.2-astra-high`:
    > On the first morning of the excavation, Ada took the ferry home
    The same "On the first ... morning" frame and the same syntactic order.
  - Story 0039, `gpt-6.2-astra-high`:
    > It hadn't occurred to him that the job might consist chiefly of carrying the box and keeping his mouth shut until he was asked.
    It follows "a grand fellow in a good coat." The required motivation is restated as vanity and then deflated.
  - Story 0242, `gpt-6.2-astra-high`:
    > All afternoon she had been trying to teach endings how to begin, as if it were a matter of handing out the right equipment.
    The same move: the motivation phrase is quoted and then corrected as naive instrumentalism.
  - Story 0120, `gpt-6.2-astra-high`:
    > her mother said, almost crossly, "Us getting up."
    This matches "a woman saying, almost merrily" in 39, a repeated qualified-adverb dialogue tag.
- **C039 — GPT-6.2 Astra (high)'s dead-parent record and handover template:** GPT-6.2 Astra (high)'s repetition is structural rather than lexical. A parent is dead in 4 of 5 stories: 0141 (mother), 0171 (father), 0282 (mother), 0317 (father). In 0078 the father is alive. In three stories the protagonist revises an authoritative record tied to that lineage and yields authority:
- 0141: a newspaper misquote corrected
- 0171: a false register entry undone by rite
- 0282: the mother's recording replaced
In 0317 she refuses to fix answers into an answer book, a variant of the same idea. GPT-6.2 Astra (high) also leads with the required timeframe as an opening adverbial in 4 of 5 stories (0078, 0141, 0171, 0317; not 0282). It works as a thematic signature, but it makes 0141, 0171 and 0282 rhyme closely.
  - Story 0141, `gpt-6.2-astra-high`:
    > "I did not hear all of it."
    The protagonist corrects her published version of the dead mother's last words.
  - Story 0171, `gpt-6.2-astra-high`:
    > the clerk who made it must drink from the cup of the person wronged and surrender the board.
    Correction of a false entry on the dead father's board, then surrender of authority.
  - Story 0282, `gpt-6.2-astra-high`:
    > that is where I stop trying to sound like my mother and start to laugh.
    The dead mother's guiding recording is replaced with the daughter's own voice. This is the same lineage-and-record pattern.
  - Story 0317, `gpt-6.2-astra-high`:
    > At midnight, with the franchise buyer asleep on her banquette, June Pike received the latest installment of the Mystery Seed Mail.
    A timeframe-first opening, matching "At the blue hour the pears began knocking together" (0078) and "At midsummer, on the ancient terrace" (0171).
- **C070 — GPT-6.2 Astra (high)'s unprompted mill-and-ledger world template and verbatim self-silencing reflex:** While Writer GPT-6.2 Astra (high) avoids GPT-6.3 Astra (high)'s rhythmic repetition, GPT-6.2 Astra (high) relies heavily on a recurring socioeconomic template and a specific closing behavioral tic. Checked across all five stories, GPT-6.2 Astra (high) introduces an unprompted mill or foundry backdrop in 4/5 stories (0040, 0065, 0108, 0348; examined nonmatch 0150, versus 0/5 in GPT-6.3 Astra (high)), resolves emotional conflicts through collective record-keeping—rotas, linen schedules, lift tallies, corrected name rolls, or flood ledgers—in 5/5 stories (0040, 0065, 0108, 0150, 0348), and repeats a self-silencing gesture in 4/5 stories (0040, 0065, 0150, 0348; examined nonmatch 0108, versus 0/5 in GPT-6.3 Astra (high)) where the protagonist nearly delivers an expert, nostalgic, or ironic remark and swallows it, repeating the nearly verbatim opening "She/I nearly told him..." in the final paragraphs of 0065 and 0348. Writer GPT-6.3 Astra (high) shows no comparable single-setting or closing-syntax template across briefs.
  - Story 0065, `gpt-6.2-astra-high`:
    > She nearly told him the gearing he would need, then caught herself; his brother had been mending things before she was born.  That was how the socket came to prevail over the stones, while the page was still blank and not a penny had been spent.
    Closing paragraph of 0065: Nell suppresses technical instruction out of respect for working-class craft competence before stitching a brother's name onto her schedule.
  - Story 0348, `gpt-6.2-astra-high`:
    > I nearly told him it was evidence, which would have given my mother a laugh worth hearing.  Instead I helped him carry it across the room; it weighed so little that between the two of us we had to be careful not to tip it out.
    Closing paragraph of 0348: identical "nearly told him" syntactic template used at the exact same structural moment, alongside an unprompted chemical mill and flood-book ledger.
  - Story 0040, `gpt-6.2-astra-high`:
    > When the trustees arrived with their ring of keys, Emil put away the film; he wasn't going to spend any of Nell's ten minutes showing them his own childhood.
    Variant of GPT-6.2 Astra (high)'s 4/5 self-effacing restraint habit in a town transitioning to "mainland mills," also reusing the name "Nell" (2/5 in GPT-6.2 Astra (high): 0040, 0065; nonmatches 0108, 0150, 0348).
  - Story 0150, `gpt-6.2-astra-high`:
    > Ada had a pencil for corrections, and a book of stamps so that nobody still alive would have to buy a ticket on faith alone.
    Even in 0150—GPT-6.2 Astra (high)'s sole non-industrial setting—the emotional resolution returns to GPT-6.2 Astra (high)'s 5/5 archival maintenance motif of updating a public roll of names.
- **C047 — Recycled names but not recycled characters:** Both writers reuse a conspicuously small name pool. GPT-6.2 Astra (high) assigns Ada to unrelated figures in 0008, 0102, and 0336; GPT-6.3 Astra (high) uses Nell in both 0008 and 0195. This slightly blurs the separate story identities, but the differing roles, voices, and relationships prevent it from supporting a broader charge of templated characterization.
  - Story 0008, `gpt-6.2-astra-high`:
    > His passenger, the historian Ada Vale, had brought the register back to the disused station on her lap.
    This Ada is an elderly historian working through documents and material evidence.
  - Story 0102, `gpt-6.2-astra-high`:
    > The brass plate on the door said ADA LIN, MIDWIFE, and the sight of the name did not give Ruth the smallest right to knock.
    The reused name now belongs to a midwife with an entirely different history, function, and relationship to the protagonist.
  - Story 0008, `gpt-6.3-astra-high`:
    > "Oh, Nell," she said.  "You remember the alphabet book, surely?"
    Nell is the first-person historian whose ethical handling of the discovery becomes central.
  - Story 0195, `gpt-6.3-astra-high`:
    > For eight years now Dame Nell has spoken just six words a day, all of them to a pear.
    The second Nell is a withdrawn knight in a third-person temporal fable, not a continuation of the historian’s character.
- **C055 — Outcome variety and fidelity to irreversible premises without softening:** While Writer GPT-6.2 Astra (high)'s sentence-level voice stays consistent, GPT-6.2 Astra (high) demonstrates far wider range in conflict geometry and ending trajectories—spanning public filial rupture and departure (0108), unsentimental mother-daughter separation (0210), bureaucratic restitution (0307), and unwavering accompaniment through a euthanasia assessment (0397). Writer GPT-6.3 Astra (high)'s default pull toward life-saving domestic comfort causes 0397 to retreat from its "euthanasia tourist" premise in the very first sentence.
  - Story 0397, `gpt-6.3-astra-high`:
    > My mother went to Zurich as a euthanasia tourist and came home with six bars of airport chocolate.  On the morning of her appointment she had woken up changed.  She wanted, quite fiercely, to see the ice go out of the bay again.
    GPT-6.3 Astra (high) immediately cancels the euthanasia trip on line one, converting a difficult premise about chosen death into GPT-6.3 Astra (high)'s familiar arc of home caregiving and fulfilled seasonal longing.
  - Story 0397, `gpt-6.2-astra-high`:
    > He asked whether the flood had changed anything for her.  She said yes and he started making a note; the acorn lay silent on the wood.  I put my hand over his moving pen.
    GPT-6.2 Astra (high) stays inside the euthanasia clinic and uses the parasol-acorn mechanic to prevent the doctor from falsely turning an unfinished "yes" into a change of heart.
  - Story 0397, `gpt-6.2-astra-high`:
    > As for herself, she had come a long way and would like to finish what she had come to say.  The doctor turned his paper over to give her a clean page.
    Honors the mother's autonomous, irreversible intention to die without melodrama or last-minute rescue.
  - Story 0108, `gpt-6.2-astra-high`:
    > He knew exactly what it would cost me to lose the man who had warmed the shell.
    >
    > "Him," I said, pointing, and my finger shook so badly that the boy put his good hand under my elbow.
    Contrasts sharply with 0397's quiet clinical solidarity and 0210's third-person civic détente, proving GPT-6.2 Astra (high) can stage fierce, permanent family rupture when a brief's "transformative betrayal" demands it.
- **C024 — Formal range: GPT-6.3 Astra (high) varies voice and architecture, GPT-6.2 Astra (high) varies machinery:** GPT-6.3 Astra (high) demonstrates more successful variation in point of view, tense and paragraph form. Its most contrasting successes are 0138, a collective first-person narrator made of rooms with civic comedy ("voted", "abstained"), and 0084, a first-person present-tense political allegory of a family under occupation. GPT-6.2 Astra (high) keeps one dense close-third, past-tense voice in four of five stories, with 0226 in first person. GPT-6.2 Astra (high) varies the conceptual mechanism inventively, but the narrating sensibility stays constant. Emotional register is uniform in both: all ten endings are merciful. Bleaker or farcical registers are untested here, not failed, because no brief demanded them. One partial collapse is GPT-6.3 Astra (high)'s: the "bored immortal" brief in 0138 gets one boredom line before reverting to its grieving-parent default, where GPT-6.2 Astra (high) sustains the boredom tonally.
  - Story 0138, `gpt-6.3-astra-high`:
    > On the morning we voted to overthrow Ines, the kitchen abstained.
    A bold, successful plural point of view that makes the "spatial mutiny" literal politics.
  - Story 0084, `gpt-6.3-astra-high`:
    > After the pilgrim arrives, Mother takes the sheet off the radio.  Until then I've been free to pretend she's given up.
    First-person present tense with a different social frame (penal colonies, a forbidden language).
  - Story 0080, `gpt-6.3-astra-high`:
    > Jo made a rude sign but obliged.
    Clipped, line-broken scene-craft, a distinct architecture from GPT-6.3 Astra (high)'s other stories.
  - Story 0138, `gpt-6.2-astra-high`:
    > On the four millionth evening of his employment, Ivo closed the lost property ledger on his thumb just to see if it still hurt.  It did, and this too was getting rather dull.
    GPT-6.2 Astra (high) realizes the requested ennui more fully than GPT-6.3 Astra (high), but in its standard wry close-third voice.
  - Story 0138, `gpt-6.3-astra-high`:
    > By now she was a bored immortal who spent whole mornings trying to balance a spoon on its end.
    The required attribute is noted once and then absorbed into GPT-6.3 Astra (high)'s default grief arc. This is a partial register collapse.
- **C012 — GPT-6.3 Astra (high) demonstrates the wider focal and comic register:** GPT-6.2 Astra (high) adapts subject and genre across all five stories but remains in third-person limited narration. GPT-6.3 Astra (high) adds a shadow’s first-person and eventually collective narration, several first-person family narrators, and the third-person realism of 0123. GPT-6.3 Astra (high) also makes jokes structural elements of forms and callbacks. This is a narrow demonstrated range advantage; it does not imply that GPT-6.2 Astra (high)’s distance is a limitation in every story.
  - Story 0090, `gpt-6.3-astra-high`:
    > I was born three minutes after the last human, when the midwife turned a lamp on the baby to check her color.  I stretched halfway up the nursery wall.
    The impossible speaker is established immediately through embodied first-person perception. GPT-6.3 Astra (high) subsequently expands this “I” into “we,” making focalization part of the story’s resolution.
  - Story 0106, `gpt-6.3-astra-high`:
    > "You can't claim a person," he protested as Mother filled out the form.
    >
    > "Certainly not," she said.  "I'm claiming my dahlias.
    GPT-6.3 Astra (high) sustains an openly comic register inside the rescue plot. The joke also supplies the causal loophole, so humor does not suspend the story’s logic.
  - Story 0123, `gpt-6.3-astra-high`:
    > In the quiet courtyard at dusk, an hour after being followed home, Ada Vale could hear her pursuer shelling peas for her landlady.
    This examined exception shows that GPT-6.3 Astra (high) is not confined to first-person narration. The subdued domestic sound serves the sober ethical register rather than forcing the wryness of 0106.
  - Story 0123, `gpt-6.2-astra-high`:
    > Inez had been the port's storm recorder for thirty years, and the island observatory kept six of its homing birds in her loft against the days when the packet could not sail.
    GPT-6.2 Astra (high)’s stable third-person narration accommodates patient realist exposition and institutional conflict without relying on a conspicuous narrator.
  - Story 0203, `gpt-6.2-astra-high`:
    > She saw ghosts often enough in her work, mostly porters waiting for cars that no longer stopped on their floors.
    The same grammatical distance can instead produce elegiac speculation and a quiet joke about municipal ghosts. GPT-6.2 Astra (high) therefore has tonal range within its narrower focal range.
- **C048 — Different distribution of formal and emotional range:** GPT-6.2 Astra (high) changes narrative distance more frequently, whereas GPT-6.3 Astra (high) spends four stories in first person but substantially changes the speaker’s emotional register. Both demonstrate first- and third-person narration, humor, grief, and speculative or realistic modes. The packet therefore supports different adaptability rather than a clear overall range winner.
  - Story 0008, `gpt-6.2-astra-high`:
    > At seventy, Kit still hated being the youngest; it meant he had to do all the pushing.
    GPT-6.2 Astra (high)’s third-person ensemble narration can distribute attention between Kit and Ada and find comedy in elderly group dynamics without making the historian the sole consciousness.
  - Story 0167, `gpt-6.2-astra-high`:
    > At dawn in Pearl Bay I went down to the prism atrium in mist so thick I found the door by the chip my own file had left in its brass lip.
    The first-person glazier’s craft knowledge enters through the physical chip, giving this fabulist story a different narrative position from the archival ensemble in 0008.
  - Story 0008, `gpt-6.3-astra-high`:
    > It took us twenty years to find the joke funny.
    GPT-6.3 Astra (high)’s communal-historical speaker uses delayed, dark irony; the humor depends on a whole group’s changing relationship to its childhood lie.
  - Story 0102, `gpt-6.3-astra-high`:
    > I said something so ugly about the relative ease of being a father that I spent the next day in my studio rehearsing an apology.
    The first-person mode here is raw and self-incriminating rather than retrospectively dry, demonstrating a real register change within the same POV.
  - Story 0195, `gpt-6.3-astra-high`:
    > For eight years now Dame Nell has spoken just six words a day, all of them to a pear.
    GPT-6.3 Astra (high)’s examined third-person exception adopts a concise fairy-tale opening rather than merely retaining the confessional voice of 0102.
- **C040 — Narrator and engine range:** GPT-6.3 Astra (high) changes who is speaking and what drives the plot across briefs:
- a boy's onomatopoeic comic adventure (0078)
- deadpan metafiction (0141)
- an aging officer's self-incriminating political confession that ends in jail (0171)
- a broadcast-room disaster procedure (0282)
- third-person workplace comedy (0317)
GPT-6.2 Astra (high)'s subjects range widely, but its voice stays one wry, analogy-rich narrator following an adult professional woman in 5 of 5 stories. GPT-6.2 Astra (high)'s plots also tend toward the same quiet handover. GPT-6.3 Astra (high)'s range is demonstrated and mostly successful. GPT-6.2 Astra (high)'s narrower vocal range is consistent rather than failed.
  - Story 0078, `gpt-6.3-astra-high`:
    > Ding, ting, tirraling, through the quickening dusk.
    A childlike, sound-play register that answers "restless euphony" directly.
  - Story 0171, `gpt-6.3-astra-high`:
    > By the time I heard the ferry bells ringing the peace, I was halfway to the district jail.
    A grave, adult, self-implicating register, far from 0078's play and 0141's quips.
  - Story 0141, `gpt-6.3-astra-high`:
    > We live inside the whisper of closing pages.
    GPT-6.3 Astra (high) treats the timeframe as a metafictional premise for a whole world, a distinct speculative mode.
  - Story 0317, `gpt-6.2-astra-high`:
    > The buyer had woken up and was looking over her shoulder, his cheek still pleated from the banquette.
    The same wry physical-detail narration as GPT-6.2 Astra (high)'s 0078 axe "handle first, as one offers a guest a knife at supper," despite the very different setting.
- **C054 — Modal, POV, and tonal-lightness elasticity across contrasting briefs:** Writer GPT-6.3 Astra (high) adapts point of view, genre register, and emotional temperature more noticeably across briefs than Writer GPT-6.2 Astra (high). GPT-6.3 Astra (high) moves from high-concept second-person present thriller allegory (0108) to epic drowned-dead worldbuilding (0210) to wholly grounded contemporary flood-rescue realism (0397), and hits buoyant comic-affectionate notes when 0016 requests "cautious exuberance." Writer GPT-6.2 Astra (high) holds to a uniform low-magic folk-civic prose voice across all five briefs, muting 0016's requested exuberance into guarded understatement.
  - Story 0108, `gpt-6.3-astra-high`:
    > Six minutes after discovering you're not Ada Vale's twin sister but the fear she had removed at twelve, you have to climb sixty feet and be brave for her again.
    Adopts second-person present tense to match the alienated identity split of a personified surgical fear-extract performing on cue.
  - Story 0397, `gpt-6.3-astra-high`:
    > The fuel attendant had spent four hours perched on the side of a vending machine with his chin just above water.  By the time the rescue crew got him out, we knew what he'd been knocking with.  His fingers had stiffened around a big brass padlock.
    Shifts cleanly into tactile contemporary disaster-relief realism with no trace of the fable mechanics used in 0016, 0108, 0210, or 0307.
  - Story 0016, `gpt-6.3-astra-high`:
    > Della gave a squeak of delight.
    >
    > "Don't jiggle the table," I whispered, bouncing on my toes.
    Delivers both halves of 0016's required tone ("cautious exuberance") through physical comedy and unguarded joy.
  - Story 0016, `gpt-6.2-astra-high`:
    > "Don't get excited," Ada said, but she had taken the high part of the squeaking wheels, and after a safe interval Nell ventured the low.
    Demonstrates GPT-6.2 Astra (high)'s tonal gravity pulling "cautious exuberance" back into its default register of dry, watchful reserve.
- **C071 — Modal and social-scale elasticity across fable, allegory, and private grief:** Across the packet's diverse prompts, Writer GPT-6.3 Astra (high) adapts both ontological genre and interpersonal scale to match each brief's imaginative invitation—committing fully to fairy-tale legislative magic and warm domestic comedy in 0065, high-wire psychological allegory in second-person present tense in 0108, and intimate, non-magical contemporary bereavement between two divorced parents in 0348. Writer GPT-6.2 Astra (high) exhibits a narrower ontological and social comfort zone, systematically demystifying magical-leaning prompts (0040, 0065) into non-magical historical realism and pulling 0348's private grief and atonement prompt back into public municipal politics.
  - Story 0065, `gpt-6.3-astra-high`:
    > The twelve-word limit was a precaution.  The magic lasted one dip.  Back when we used a swan quill, one duke had settled the marriages of his seven daughters down to the seating at each wedding.
    GPT-6.3 Astra (high) embraces overt fairy-tale magic and light comic world-building when prompted with "writing the future" and a "kingfisher feather quill nib."
  - Story 0108, `gpt-6.3-astra-high`:
    > Six minutes after discovering you're not Ada Vale's twin sister but the fear she had removed at twelve, you have to climb sixty feet and be brave for her again.
    GPT-6.3 Astra (high) shifts smoothly into second-person present-tense speculative allegory, literalizing an extracted human emotion as an independent stunt-double protagonist.
  - Story 0348, `gpt-6.3-astra-high`:
    > The funeral director divided our daughter by weight, down to the last gram, because I stood there and made him.  Six months later, when Ellen called to ask if we might spend Lucy's birthday together, I told her she had her half.
    When the brief centers on "loosened grief" and translating "separation into connection," GPT-6.3 Astra (high) drops speculative elements and public institutions entirely for raw two-person domestic realism.
  - Story 0348, `gpt-6.2-astra-high`:
    > At the school the east bank people sat on the little folding chairs and the west bank people stood along the wall in their coats.  On the blackboard was the sum available, enough for six sediment cores, all six penciled in beside the east bank pump.
    Given the exact same 0348 brief as GPT-6.3 Astra (high), GPT-6.2 Astra (high) routes grief for a dead mother back into GPT-6.2 Astra (high)'s default civic-industrial arena of mill spills, town meetings, and resource allocation.
- **C004 — Fixed voice with wide tonal swings versus varied viewpoint with a narrower register:** GPT-6.3 Astra (high) uses first person in all five stories with the same cadence, yet moves convincingly between a dark surreal rescue in which the narrator nearly brutalizes a child and a breezy civic comedy. GPT-6.2 Astra (high) varies point of view (third person in 0040, 0054, 0055 and 0191; a sardonic first-person schemer in 0179) and social milieu. Its emotional temperature stays hushed and tender, with humor kept dry and peripheral. Each writer adapts along a different axis; neither merely swaps nouns.
  - Story 0179, `gpt-6.3-astra-high`:
    > Here at last was somebody small enough to make.
    GPT-6.3 Astra (high)'s darkest register: the narrator recognizes her own capacity for cruelty in the middle of the action.
  - Story 0054, `gpt-6.3-astra-high`:
    > Grandma came along in her capacity as the slowest walker I knew.
    A comic, deadpan register in the same first-person voice, showing tonal range within a fixed stance.
  - Story 0179, `gpt-6.2-astra-high`:
    > being a pacifist with few scruples of any other kind, I had settled for extortion.
    GPT-6.2 Astra (high)'s one first-person narrator is a sardonic schemer, a real shift in voice from its tender third-person stories.
  - Story 0055, `gpt-6.2-astra-high`:
    > not wanting an audience, not needing it to go away.
    GPT-6.2 Astra (high)'s default register, quiet and precise about ambivalence, which recurs across its other stories.
- **C035 — Perspectival and socio-historical adaptability versus first-person chamber-voice collapse:** Across the five prompts, Writer GPT-6.2 Astra (high) adapts point of view, social scale, and historical texture to fit each brief—shifting between elevated third-person mythic fabulism, a communal second-person coda, solitary interiority, and unadorned first-person industrial-town realism, while staging multi-actor public rooms convincingly. Writer GPT-6.3 Astra (high) narrates all 5/5 stories in first person and stages all 5/5 around dyadic conversations; while GPT-6.3 Astra (high) shifts smoothly to present tense in 0348, GPT-6.3 Astra (high)'s premodern and dynastic narrators (0028, 0303, 0359) collapse partially back into the same wry, contemporary white-collar voice that narrates GPT-6.3 Astra (high)'s modern stories.
  - Story 0303, `gpt-6.2-astra-high`:
    > At midsummer the velvet observatory opened for one night, and the shutters stayed closed.  The velvet was there to swallow every glimmer except the light given off by an unfulfilled promise.
    Demonstrates GPT-6.2 Astra (high)'s formal, folkloric third-person cadence tailored to an imperial midsummer fable.
  - Story 0348, `gpt-6.2-astra-high`:
    > At the school the east bank people sat on the little folding chairs and the west bank people stood along the wall in their coats.  On the blackboard was the sum available, enough for six sediment cores, all six penciled in beside the east bank pump.
    Contrasts GPT-6.2 Astra (high)'s shift into first-person contemporary realism and polyphonic town-meeting staging, grounded in folding chairs, coats, and sediment-core budgets.
  - Story 0028, `gpt-6.2-astra-high`:
    > If you woke there in winter thirsting, as the furnace man did in his last illness, you had only to turn your cheek against the cool wrist.  No matter how little noise you made, a cup came up to meet you.
    Shows GPT-6.2 Astra (high) modulating smoothly from close third person into a generalized communal second person to register how an invention enters civic memory.
  - Story 0028, `gpt-6.3-astra-high`:
    > That stopped me.  She waited, letting me do the arithmetic.  Our savings would last until April if we gave up meat and nothing went wrong with her knees.
    Inside an ancient spice-dome city of mosaic-reading iron women, GPT-6.3 Astra (high)'s clerk sounds briskly modern and domestic, calculating pension loss in conversational shorthand.
  - Story 0303, `gpt-6.3-astra-high`:
    > Years ago a country dentist had packed a hollow tooth of mine with living willow, accidentally making me telepathic with plants.  Usually this amounted to a dull awareness of how badly the palace ferns wanted mist.
    Even inside a nine-generation dynastic succession tragedy, GPT-6.3 Astra (high) reverts to its signature dry, self-deprecating modern office humor—charming in isolation, but nearly indistinguishable in voice from GPT-6.3 Astra (high)'s modern narrators in 0156 and 0348.
- **C065 — Range is modal more than merely vocal:** All five stories were checked for point of view. GPT-6.3 Astra (high) uses first person in 5/5: 0084, 0106, 0120, 0336, and 0397. GPT-6.2 Astra (high) uses third-person limited in 4/5: 0084, 0106, 0120, and 0336; 0397 is the examined first-person nonmatch. More substantively, GPT-6.2 Astra (high) demonstrates a slightly wider spread between ensemble social realism, fable, and clinical realism, while GPT-6.3 Astra (high) nevertheless shows successful range within its stable first-person anchor.
  - Story 0106, `gpt-6.3-astra-high`:
    > Then the whole wall folded up like a concertina, and there stood the Express, dripping with pearl necklaces and trailing a wilderness of scarves.
    This is exuberant magical-bureaucratic comedy, with a spectacular physical payoff and an extravagantly visual narrative voice.
  - Story 0397, `gpt-6.3-astra-high`:
    > By the time the ice went out, we were sleeping in twin beds like a pair of girls at camp.
    The same writer sustains realistic terminal care through domestic arrangement, seasonal change, and restrained tragicomedy rather than magical spectacle.
  - Story 0120, `gpt-6.2-astra-high`:
    > From the chairs came a noise like grass stirring as forty women reached down and ran their palms up their shins.
    GPT-6.2 Astra (high) makes an ensemble of aging workers and their habitual movements the source of the performance, adapting the brief to social memory without requiring supernatural music.
  - Story 0336, `gpt-6.2-astra-high`:
    > She worked crosswise now, drawing out the bright slack in loops the size of a man's bare foot, leaving just enough room between them for a stride.
    Here GPT-6.2 Astra (high) instead uses tactile, rule-governed fable imagery, making an abstract idea of essence into a walkable crossing.
  - Story 0397, `gpt-6.2-astra-high`:
    > On the clinic form my mother gave her occupation as euthanasia tourist, and when I crossed it out she made me write it back.
    The shift to first person also brings a different conflict structure: documentary accuracy, speech impairment, medical autonomy, and a child’s contested editorial control.
- **C018 — Elastic temporal pacing and fair-play causal suspense where GPT-6.3 Astra (high) shows range GPT-6.2 Astra (high) declines to attempt:** While Writer GPT-6.2 Astra (high) maintains a uniform past-tense, mid-tempo, ironized adult voice across 5/5 stories—never accelerating into visceral physical jeopardy or unguarded childlike wonder—Writer GPT-6.3 Astra (high) demonstrates genuine adaptability in tense, temporal compression/expansion, and kinetic suspense, contrasting a split-second present-tense cliff rescue (0396) with a nine-year-old's seventeen-year suspended-animation fable built on rigorous causal testing (0330).
  - Story 0396, `gpt-6.3-astra-high`:
    > The branch bends, the cage swings out, and suddenly he's hanging over a hundred feet of blue air.
    >
    > His long shadow falls across us all.
    GPT-6.3 Astra (high) shifts into immediate present tense to expand "the weighted breath before reply" into genuine physical jeopardy and multi-angle spatial staging.
  - Story 0396, `gpt-6.3-astra-high`:
    > "Here," she says, and slides one hand up a span.  "Hold on here."
    >
    > She's giving the terror a succession of better places to put its hands.
    Inside that high-wire action staging, GPT-6.3 Astra (high) delivers sharp psychological specificity, dramatizing courage as incremental physical management of shared panic.
  - Story 0330, `gpt-6.3-astra-high`:
    > Even with a blanket stretched across the pool to keep the sun off, that little patch of noon kept shining.
    >
    > Here his pencil cut clean through the paper.
    >
    > "What else can get through?"
    Contrasting with 0396 GPT-6.3 Astra (high)'s split-second present tense, 0330 GPT-6.3 Astra (high) spans seventeen years in a child's voice while testing the magical pool's physics step by step to earn its rescue.
  - Story 0330, `gpt-6.2-astra-high`:
    > The wind bells on the abandoned circus train still admitted one mourner for the length of a chime, or two if they went hand in hand.
    In the same prompt ("Tone: whispering gleam"), GPT-6.2 Astra (high) relies on an unexamined portal rule with minimal causal pressure and retains its usual dry adult composure ("Like a fool I turned the way the reflection went").
- **C030 — Substantial modal range within a stable narrative surface:** Both writers demonstrate genuine adaptability in ontology, pacing, tone, social scale, and outcome. GPT-6.3 Astra (high)’s worlds and endings vary especially widely; GPT-6.2 Astra (high) successfully changes focalization and moves between technical, carceral, archival, domestic, and comic-speculative structures. Neither merely swaps nouns into one plot. Their shared constraint is a consistently lucid, craft-explanatory narrative surface and a preference for emotionally legible family relationships and resonant terminal gestures.
  - Story 0065, `gpt-6.3-astra-high`:
    > "How much," he whispered, "would you charge to build me one of those benches?"
    The future-writing council ends as logistical domestic comedy. The joke also preserves the story’s commitment to innovation escaping the formal plan.
  - Story 0073, `gpt-6.3-astra-high`:
    > Each of us was fastened at the belly to a stone tread by a cord that supplied us with milk.
    This is a radically different register: bodily, claustrophobic surrealism in which nourishment and imprisonment share one mechanism. Its pacing and erotic melancholy bear little resemblance to the council comedy.
  - Story 0328, `gpt-6.3-astra-high`:
    > Every eleven minutes after that, the only snowman in the universe with a moon of his own got his face licked.
    GPT-6.3 Astra (high) then sustains exuberant cosmic farce without abandoning the underlying grief. This supplies a third successful tonal and ontological mode rather than a minor variation in scenery.
  - Story 0065, `gpt-6.2-astra-high`:
    > Nell was the lake district's ignorance cartographer, a post created after a surveyor mistook an unmeasured depth for a shallow one and drowned three horses.
    GPT-6.2 Astra (high)’s third-person narration accommodates a compact institutional history and a comparatively external technical tale. It is a demonstrated formal departure from the intimate first-person narratives elsewhere.
  - Story 0073, `gpt-6.2-astra-high`:
    > From my loom I could hear the cup, then only the horn that announced a walker on the stair, then only the other looms.
    The diminishing sound sequence turns an abstract carceral system into experienced distance. Its slow dread and workshop-bound perspective contrast sharply with GPT-6.2 Astra (high)’s later life-spanning domestic narrative.
  - Story 0228, `gpt-6.2-astra-high`:
    > For the next thirty summers we had rabbit every Sunday and something between us that we never named.
    GPT-6.2 Astra (high) expands from concentrated investigation into a decades-long emotional arrangement. Repetition and ellipsis, rather than a climactic proof or search, carry this story’s structure.
- **C036 — Emotional and comic elasticity versus a consistently grave elegiac band:** Evaluated on tonal and emotional range rather than POV or setting diction, Writer GPT-6.3 Astra (high) demonstrates a wider span between genuine comedy and raw grief. GPT-6.3 Astra (high) turns 0156 (the one prompt with no prescribed tone) into buoyant, affectionate regional comedy with a real comic punchline, yet delivers gut-punch marital bereavement modulated by ragged humor in 0348. Writer GPT-6.2 Astra (high) maintains a remarkably high artistic floor across all five stories, but stays within a narrow hushed, tender-elegiac emotional band even when invited into playfulness.
  - Story 0156, `gpt-6.3-astra-high`:
    > By Friday we'd had eleven calls about the lady in the caboose.  Ten were absolutely certain of her identity, and gave us ten different names.
    Establishes GPT-6.3 Astra (high)'s lively small-town comic momentum after opening the mural restoration up to public memory, setting up the final line ("That's my sister, and those are peas.").
  - Story 0348, `gpt-6.3-astra-high`:
    > The funeral director divided our daughter by weight, down to the last gram, because I stood there and made him.  Six months later, when Ellen called to ask if we might spend Lucy's birthday together, I told her she had her half.
    Marks the opposite pole of GPT-6.3 Astra (high)'s emotional range: stark, unsparing domestic cruelty born of grief, miles away from 0156's genial Americana.
  - Story 0348, `gpt-6.3-astra-high`:
    > She gets me laughing first, then starts in herself, a low rusty sound that scares a dipper off a rock.
    Shows GPT-6.3 Astra (high) integrating rueful, earned humor directly into bereavement ("Tone: loosened grief") without undercutting the story's emotional weight.
  - Story 0156, `gpt-6.2-astra-high`:
    > Every morning she advanced one paving stone, announced the name of a pigment, and waited to hear which flower bed would say it back.  She could bewitch a whole class of schoolchildren into dead silence by making the sleeper murmur burnt umber through reflected sound.
    Given "methodically playful" and no required tone in 0156, GPT-6.2 Astra (high) still renders play as hushed reverence ("dead silence"), keeping essentially the same quiet, contemplative emotional temperature as 0028, 0303, 0348, and 0359.
- **C056 — Checkable clue chains versus engineered callbacks:** GPT-6.2 Astra (high)'s turning points come from physical evidence that a reader can verify and that causes the next step. A noise in a jar matches a family habit and leads to the music box. A whistle reveals the father's misdirection. Rooted limbs overturn the planned rebuild. GPT-6.3 Astra (high) also plants and pays off, but its climaxes sometimes rely on magical spectacle whose rules are set by fiat.
  - Story 0039, `gpt-6.2-astra-high`:
    > "Dad does that with his cheek," Esther said, and made the noise exactly.
    An unexplained sound in the jars ("like a boot sucked out of mud") is identified by a living descendant's habit. That identification directly leads Ned to the music box.
  - Story 0120, `gpt-6.2-astra-high`:
    > He wasn't making a flute out of it; he was making you look at his hands so you wouldn't see his mouth.
    The failed thimble experiment is explained by a precise behavioral insight about misdirection. The insight re-scores the whole performance.
  - Story 0132, `gpt-6.2-astra-high`:
    > Little reddish roots came away twined around her fingers; the branch had been feeding itself long before the trunk went over.
    A botanical observation becomes the causal reason to abandon the steel-and-saplings plan.
  - Story 0120, `gpt-6.3-astra-high`:
    > Two grand pianos went galloping down the hill to the river, scattering whole flocks of violins.
    GPT-6.3 Astra (high)'s climax resolves through orchestral spectacle under invented audition rules. The emotional logic (crediting the daughter's companion) holds, but the mechanism is fiat.

## Story-level evidence appendix

| Story | Focus margin | Focus words | Comparison words | Evaluators | Order sensitivity |
|---:|---:|---:|---:|---:|---:|
| 0008 | +1.250 | 725 | 780 | 3 | 1.500 |
| 0016 | -1.800 | 736 | 781 | 3 | 0.400 |
| 0028 | -1.217 | 760 | 736 | 3 | 1.900 |
| 0039 | +0.117 | 756 | 757 | 3 | 3.233 |
| 0040 | +2.217 | 751 | 683 | 3 | 0.900 |
| 0054 | +0.667 | 712 | 702 | 3 | 1.333 |
| 0055 | -0.517 | 711 | 730 | 3 | 1.833 |
| 0065 | -0.167 | 753 | 694 | 3 | 1.533 |
| 0073 | +1.100 | 728 | 724 | 3 | 1.200 |
| 0078 | +1.217 | 730 | 748 | 3 | 1.233 |
| 0080 | -0.717 | 769 | 714 | 3 | 2.767 |
| 0084 | +0.550 | 761 | 680 | 3 | 2.100 |
| 0090 | +2.083 | 763 | 716 | 3 | 0.700 |
| 0102 | +0.200 | 777 | 777 | 3 | 1.600 |
| 0106 | +0.583 | 748 | 780 | 3 | 0.167 |
| 0108 | +0.000 | 772 | 782 | 3 | 1.333 |
| 0120 | -1.967 | 689 | 705 | 3 | 0.267 |
| 0123 | -0.500 | 766 | 783 | 3 | 1.667 |
| 0132 | +1.433 | 726 | 720 | 3 | 0.400 |
| 0135 | -0.483 | 760 | 749 | 3 | 0.900 |
| 0138 | +1.967 | 704 | 781 | 3 | 0.400 |
| 0141 | +0.417 | 749 | 743 | 3 | 2.167 |
| 0150 | +1.417 | 749 | 793 | 3 | 1.500 |
| 0156 | +1.133 | 752 | 701 | 3 | 0.933 |
| 0167 | +0.000 | 759 | 725 | 3 | 2.667 |
| 0170 | +1.050 | 729 | 776 | 3 | 1.900 |
| 0171 | +1.583 | 756 | 699 | 3 | 0.833 |
| 0179 | +0.633 | 731 | 727 | 3 | 2.267 |
| 0191 | -0.550 | 708 | 768 | 3 | 2.100 |
| 0195 | +1.550 | 738 | 742 | 3 | 0.567 |
| 0196 | +0.550 | 729 | 740 | 3 | 2.433 |
| 0203 | -0.550 | 720 | 696 | 3 | 1.967 |
| 0210 | +1.383 | 742 | 765 | 3 | 1.233 |
| 0226 | +1.083 | 779 | 726 | 3 | 1.367 |
| 0228 | -1.033 | 733 | 743 | 3 | 1.067 |
| 0242 | +0.133 | 734 | 716 | 3 | 3.600 |
| 0257 | -0.667 | 761 | 734 | 3 | 2.000 |
| 0282 | +0.000 | 706 | 725 | 3 | 1.000 |
| 0296 | -0.417 | 762 | 719 | 3 | 1.500 |
| 0303 | +1.800 | 744 | 766 | 3 | 0.600 |
| 0307 | +1.483 | 757 | 698 | 3 | 1.433 |
| 0317 | -1.367 | 759 | 726 | 3 | 1.600 |
| 0328 | +1.833 | 748 | 733 | 3 | 0.667 |
| 0330 | +2.033 | 748 | 725 | 3 | 0.333 |
| 0336 | -1.617 | 754 | 734 | 3 | 0.500 |
| 0348 | +0.467 | 746 | 689 | 3 | 2.400 |
| 0359 | -0.083 | 755 | 740 | 3 | 0.833 |
| 0369 | +1.000 | 719 | 729 | 3 | 0.333 |
| 0396 | +0.583 | 726 | 737 | 3 | 2.367 |
| 0397 | +0.167 | 726 | 735 | 3 | 1.667 |

## Method

All primary matched stories were read under anonymous Writer X/Y labels. Selected representative, disputed, and directional cases received a second independent reading. Existing evaluator explanations and scores were withheld from packet critics and introduced only during synthesis.

Panel: `claude-opus-5-5-high`, `kimi-k3.1-pro-high`, `gemini-4-carbon-high`.
Synthesis editor: `claude-opus-5-5-high`. Verified subjective claims: 72.
Statements that a model appears smarter describe reader-perceived control or inference in these stories, not general intelligence.
