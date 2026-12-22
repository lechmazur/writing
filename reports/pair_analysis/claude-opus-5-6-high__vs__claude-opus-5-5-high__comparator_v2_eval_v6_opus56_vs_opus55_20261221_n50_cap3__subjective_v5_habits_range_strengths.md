# Claude Opus 5.6 (high) vs. Claude Opus 5.5 (high): comparative writing analysis

Focus model: `claude-opus-5-6-high`. Comparison model: `claude-opus-5-5-high`. Direct-comparison scope: `comparator_v2_eval_v6_opus56_vs_opus55_20261221_n50_cap3`.

## In one paragraph

Given the same short-fiction prompts, Claude Opus 5.6 (high) more often turns the requested details into discoveries that force characters to reconsider their own behavior. Claude Opus 5.5 (high) more often uses them to reveal that someone from the past was looking out for them. [C004] In one story about a flooded archive, both writers have the pumps fall silent. In 5.5’s version, the stillness brings back a sense of the investigator’s mother, whose records restore her daughter’s lost identity. In 5.6’s, the quiet lets the investigator think again about a suspicious stamp. She tests a different explanation and discovers that her own ancestor falsified the record. [C001][C002] Both women end up correcting the archive, but one gets to reclaim her name while the other must sign hers to an accusation against her family. [C003] That difference makes 5.6 the considerably stronger storyteller. Its surprises more often change what someone owes another person, and its endings can be moving without making everything all right.

## Quantitative context

The leaderboard also includes the 300 judgments on these 50 prompts. Ten primary packets covered all 50 prompts and two further packets revisited ten of them. Seven quotations in three readings were shortened to contiguous, source-verified passages. One more reading required joining three separately tagged paragraphs without changing their text. The editor saw all 73 claims and the strengths and shared features from one judge per prompt. The original responses remain archived.

Across 50 matched prompts, the focus model recorded 50 wins, 0 ties, and 0 losses at the ±0.5 tie threshold. Its mean signed margin was +2.060 ± 0.113 (95% normal half-width).

Observed evaluator judgments: 300.

Mean lengths were 738.9 and 766.6 words; the correlation between length difference and margin was +0.213.

## Comparative portrait

**Claude Opus 5.6 (high) is the stronger fiction writer in this comparison, by a substantial and unusually consistent margin.** Its most important advance over Claude Opus 5.5 (high) is in how stories work beneath the sentences. Both can write lucid, affecting speculative fables. Opus 5.6 more often makes the peculiar requirements of a brief depend on one another, makes a discovery revise the discoverer’s understanding of themselves, and gives someone else a consequential say in what happens next. Opus 5.5 more often draws its materials together through an elegant metaphor, an inherited message, or a newly generous interpretation of the past. [C002][C025][C049][C057]

Consider a labyrinth keeper trying to dismantle a sextant. In 5.6, moonlight makes the brass mend itself, so taking the instrument apart requires discovering the correct sequence; the pin heard falling in a silent corridor is the very part that releases the mechanism. In 5.5, a pin falls elsewhere at the instant a rusted clamp yields. Its coincidence is atmospheric; 5.6’s is an explanation. The emotional difference is equally pointed. In 5.5 a dead woman leaves reassurance that she felt no sorrow. In 5.6 a lovingly remembered light in a window was actually left on because the widow was annoyed with her husband. Both stories console, but only the latter makes room for the ordinary irritation inside the treasured memory. [C007][C008]

The quantitative judgment is exceptionally one-sided:

| Supplied comparison measure | Result |
|---|---:|
| Matched story pairs / evaluator judgments | 50 / 300 |
| Opus 5.6 wins / ties / Opus 5.5 wins, at ±0.5 | 50 / 0 / 0 |
| Mean 5.6 advantage | +2.060 |
| Story-level 95% normal CI half-width | 0.113 |
| Median advantage | +2.125 |
| Mean words, 5.6 / 5.5 | 738.9 / 766.6 |
| Correlation of word-count difference with margin | +0.213 |

The sweep is a finding about aggregate story judgments, not unanimity on every feature or by every reader. The qualitative contrast is independently supported across the three critics’ readings of different stories, and much of it is corroborated by the existing evaluator notes. It is not well described as a preference for more writing: 5.6 averaged 27.7 fewer words. Nor is this a transition from an inept stylist to an accomplished one. The earlier model’s command of atmosphere, image and cadence is frequently impressive enough to conceal the difference in dramatic construction on a first reading. [C030][C042][C066]

## Does either model seem smarter?

**Opus 5.6 more consistently gives that impression, especially through foresight, discrimination between explanations, and social perception.** This is an impression produced by the fiction, not a measurement of either model’s general intelligence. Several distinct accomplishments contribute to it.

- **Causal foresight and relevant-detail selection.** A warped harp still sounds wrong when its ghost has departed, but no wronger than the player’s original note. A young investigator forgets supper; much later, a civilization’s full granaries make sense because its inhabitants likewise stopped going home to eat. These are economical demonstrations that the writer has kept track of separate causes and planted information whose importance changes retrospectively. [C013][C050]
- **Reasoning that can be checked.** An archivist compares stamp impressions rather than simply trusting an attractive alternative to the official history. A woman working on her own memories recognizes that the treatment itself could make a false recollection convincing and consults the fractured glass instead. An appraiser finds professional authority in specifying exactly what he cannot certify. The reader gets some means of distinguishing a conclusion from a guess. [C002][C009]
- **Constraint synthesis.** A recursively generated maze is solved by working backward through paired differences; an unsigned sentence, “I let him go,” changes referents as it passes between readers, giving letterpress, grammatical ambiguity and emotional arithmetic a common function. In the corresponding 5.5 stories, leaving the labyrinth or announcing that grief resists quantification provides the conceptual release. The latter can be philosophically attractive without doing as much with the specified procedure. [C043]
- **Psychological inference.** The 5.6 caregiver who made a child quiet to protect himself also packed her lunches. The prophet continued walking because his followers were behind him. A reaper discovers that a dying person can invent the name for their own fear. These insights preserve contradictory motives or overturn assumptions about who is helping whom. [C056][C036][C049]
- **Restraint and reader trust.** In 5.6 a postal worker lays her mother’s marked slip over a newly deciphered grid and begins counting; the story does not supply the resulting message. Elsewhere a historian notices an undertone in someone’s speech and merely nods. Selection matters here more than brevity: enough has been established for the reader to understand the significance of an incomplete action. [C027][C055]

Opus 5.5 can be the more economical conceptual thinker. Its embroiderer checks a compromised civic clock against the Pleiades because she has stitched their position so often; its negotiator wants ideals attached to things that rust, then accepts responsibility for oiling actual gates. These are compact ideas with consequences, not decorative cleverness. One critic consequently declined to infer a dependable general advantage in speculative causality, even while preferring 5.6’s social perception. Both writers can make a beautifully arranged demonstration depend on an unexamined premise. [C032][C042][C035]

The most defensible distinction is that **5.6 more often makes its apparent cleverness answerable to evidence and to other people**. Technical terminology, confidence, complexity, a darker subject or a quotable paradox would be poor substitutes for those behaviors. [C013][C049][C052]

## Narrative reasoning and aesthetic judgment

### Making the premise indispensable

At its best, 5.6 chooses details that do several different jobs. Translucent envelopes, dots in their margins, white chalk and black wood become an optical decoding apparatus. A poet’s monthly loss of identity becomes protection against interrogation: each new self can truthfully deny knowing the preceding self’s secrets. In another story, a garden’s gradually lowering arches, initially a source of physical comedy, turn out to be evidence that the vines have accommodated their aging keeper. [C025][C037]

The advantage is not simply that 5.6 likes puzzles. It more often changes the meaning of an earlier observation at the climax. A bunker door’s safety pause becomes the opportunity for estranged sisters to intervene; a paint swatch and a child’s differently colored eyes recast an unlit memorial lamp as evidence that a mother understood who was still alive. The corresponding 5.5 resolutions depend more heavily on the timely availability of a natural socket for a pearl or usable paint after thirty-one years. Yet 5.6’s exact swatch match is itself conspicuously convenient. Retrospective coherence is an aesthetic achievement, not a guarantee of plausibility. [C020]

### When talent is part of the problem

One of 5.6’s most distinctive recurring moral ideas is that doing one’s work beautifully may be a way of failing another person. A novelist notices a frayed line, thinks it a fine detail and fails to warn anyone. A calligrapher slanders a watchman because the lettering looks good, then distrusts the perfectly phrased apology that comes to him. A poet capable of supplying lovely missing notes has to leave the gaps alone so that other people can sing them. [C067][C026][C014]

These stories question the authority of their own artistic devices. The calligrapher’s revised performance ends its account in plain lettering: “What happened next, we do not know.” The earlier model more readily trusts imaginative mediation as a healing act. That can be humane: its poet recognizes that a grandson is mistaking unfamiliar harbor vocabulary for his grandmother’s mental deterioration. But it can also allow a gifted interpreter to decide what an entire sleeping population fears on evidence that establishes fear, not its object. [C030][C014]

### Repair without erasure

The difference is not optimism versus pessimism. Both models frequently seek reconciliation. In matched stories, however, 5.5 makes a shard whole, fills an unfinished leaf, or illuminates formerly opaque walls. In 5.6 the shard cracks again while two people hold on, the matches are put away, and the sisters meet “not yet touching.” The gesture changes while the damaged condition persists. [C019]

At its most effective, this restraint protects another character’s independence. A wronged keeper does not forgive a village merely because its people finally confess. Some soldiers reject a reparative ritual and leave with their rifles. A patrol withdraws to await orders that the narrator expects will come. The knowledge gained has consequences without acquiring implausible power over institutions or other minds. Conversely, 5.5 sometimes preserves the harder limit: it can leave a reunion physically impossible or recognition painfully brief. [C026][C038][C035][C069]

## Recurring and repetitive writing habits

The strongest recurrences concern the machinery of discovery and closure, but both models also recycle surprisingly small pieces of prose. The fractions below refer **only to explicitly checked sets of stories**, identified by story ID or the cited audit. Overlapping readings are not additional occurrences. For other cross-story examples, frequency was not measured.

### Sentence construction, openings and rhythm

**Opus 5.5’s explanatory comparison.** The earlier model repeatedly attaches a familiarizing explanation to a trait supplied by the prompt: “confidently uncertain, the way a man says the road is long” in 0299, “uncertainly certain, the way she sometimes was” in 0002, and “deliberate ambiguity the way a pickpocket uses a jostle” in 0360. In the checked set 0002, 0121, 0133, 0360 and 0395, this explanatory simile frame occurred in 4/5 for 5.5 and 0/5 for 5.6; the 5.5 exception was 0121. Another checked set documents the related “the kind of” construction. The issue is not using the requested words but repeatedly pausing to interpret them for the reader. [C009][C046]

The device can work beautifully. A child holds still “the way you hold still when a deer steps into the yard” in 0117. And 5.6 sometimes uses the same shortcut: “steadily curious, the way water is steadily downhill” in 0258. More characteristically, it turns prudence into operating rules—“tell someone, tie on, keep the sky in view”—or lets an appraiser demonstrate the limits of his confidence in testimony. [C063][C009][C039]

**Both writers’ corrective sentences.** Negate the first account, repeat its principal noun or verb, supply the better one. In 5.5: “The drought had not uncovered the song; it was spending it.” In 5.6: “I had thought I wanted applause. I had only wanted to answer him.” Both also favor compact paradoxes delivered by wise characters or attached to significant objects. The syntax is flexible enough to reveal an economic relationship or reconsider a motive, but its regular arrival makes the moment of wisdom predictable. The stronger distinction is placement: 5.5 more often promotes the correction into the story’s definitive public explanation. [C052][C021][C040]

**Opening and paragraph habits.** In 5.5, “By the ninth” introduces a pattern-recognition beat in both the stopped-clock mystery and the archive mystery. Elsewhere it builds philosophical corrections into staircases of short assertions. It also stretches the isolated-sentence rhythm over the puppet story and uses stanza-like lineation in the letterpress story. In 5.6, short isolated paragraphs more often mark a change of action or knowledge: the tunnel gathers three laughs, then “It brought back four”; a bunker inspection ends with the separate verdict “Failed.” These are demonstrable rhythmic preferences, not evidence of a universal sentence-opening formula for either writer. [C063][C052][C030][C048][C017][C023]

### Reusable images and verbal inventory

- **Suspended breath and sympathetic landscapes in 5.5.** “Held breath” describes an eclipse, a suspended cup and even a round clearing. A mountain and paths on a floor each “seemed to lean” toward a significant event. The eclipse comparison captures a collective interval particularly well; the round clearing suggests an image available almost independently of what it describes. A brief that explicitly demanded held breath is not evidence of spontaneous repetition. [C033][C027][C011]
- **Damaged music and readable surfaces in 5.6.** “A lullaby limped out” in 0039 becomes “The note limped out” in 0200. In the first story the walking metaphor generates the holes the singers must negotiate; in the second it is principally ready-made description. A palm-polished surface identifies a tree in 0005 and a gate in 0162. The latter story varies the clue ingeniously: a new, deliberately sanded mark creates a place for an absent child. [C016][C034]
- **Hands and family sound in both.** A child’s hand rising to suppress laughter and later stopping halfway is characteristic 5.6 choreography. In 5.5 an empty palm closes around a recovered fossil, while a grandson finally lets his grandmother take his hand. Both give inherited tunes and whistles ordinary domestic histories beyond the sound requirements of the prompts. One writer’s daughter deliberately sings a lullaby wrong to escape it; the other’s ruthless collector reproduces his mother’s wrong note to remain faithful to her. The motif is shared, the dramatic purposes strikingly different. [C015][C051]

Names and numbers are less reliable signs of individuality. In one fully checked set, 5.5 gave a central woman a Ma-/Mar- name in 5/5 stories, while 5.6 reused Ansa and Ines; both used “eleven” in 4/5. Elsewhere 5.6 alternates Ines and Wren, or recycles Odile and Halcyon; 5.5 attaches “forty-one” to letters, telephone booths and bunkers. Wren is a lost sister, a cultivator and a librarian in another 5.5 audit. Even Tobias and Tobiah recur in parallel across two matched prompts. These are portable tokens of specificity, not proof that the characters themselves are interchangeable. [C010][C028][C022][C070][C016]

### Stock relationships, backstories and plot sequences

**Opus 5.5: the predecessor has already prepared the answer.** An absent mother leaves a ledger proving the protagonist’s origins, another preserves the word needed to reach a father, and a father’s list supplies both a record and a future vocation. Similar emotional authority comes from posthumous marks in the cartomancy, roadie and sextant stories. A related shortcut gives the clipboard and the speaking stick near-identical grandfather-heirloom introductions. The result is immediate continuity across generations, but very different investigations can feel like retrieving a message designed to vindicate the finder. [C004][C010][C027]

The solitary investigator, hidden repository and explanatory inscription form an especially recognizable sequence. In 0002 and 0395 there is no direct spoken dialogue, and a chart or index card supplies the lesson. In 0360 the investigator writes his own: “Some sums are carried, not solved.” This pattern becomes less interchangeable when the inscription has an indispensable recipient, as in 0030, where a man about to lose his memory needs advice from his former self. [C044][C045][C064]

**Opus 5.6: the investigator has a concealed stake.** The newer model has its own dependable emotional mechanism. In the checked set 0002, 0121, 0133, 0360 and 0395, none of the briefs specified family wounds or prior betrayals. Nevertheless, 5.6 gave 4/5 protagonists a wounded sibling or maternal bond and 4/5 a specific past failure requiring penance; the exceptions were 0133 and 0395 respectively. Opus 5.5 used protagonist guilt in 1/5, 0133. Another complete five-story audit found 5.6 drawing on kinship memory throughout, although the function ranged from affection to coercion and neglected responsibility. [C047][C057]

The recurrent sequence is a longstanding injury, discovery of an overlooked trace, reinterpretation of a personal failure, and some concrete attempt at repair. Forensic or textual decoding supplies the pivot in all five checked stories in 0096, 0151, 0174, 0239 and 0279, including the three briefs that did not request codes. This is a productive signature, but the discovery that an apparently disinterested expert is personally implicated can itself become foreseeable. [C028][C067]

### Emotional turns and endings

Opus 5.5 often finishes by stating what the central object really means: not a portable stone but a song to teach, or a world that is merely dog-eared rather than finished. Opus 5.6 more often leaves an object in use: a warrant becomes grafting material; a broom is put away rather than erasing evidence of participation. Yet its own partial-repair ending is recognizable: specify what remains lost or unforgiven, then perform one modest useful act. That pattern occurred in 4/5 of the checked stories 0002, 0030, 0117, 0133 and 0395, with 0030 the exception. Another audit found repeated invitations to sit close, stay or come help. [C005][C064][C010]

The lineage therefore shows **less dependence on explanatory closure, not an escape from templates**. Both still favor decoding an inherited object, correcting an understanding, and continuing a practice. In the fully examined set 0030, 0108, 0118, 0229 and 0382, both returned to a central practice, phrase or embodied motif in 5/5 endings. The newer model varies the mechanics and moral implications more readily than it varies this underlying appetite for completion. [C040][C057][C060]

## Range and adaptability

**Opus 5.6 demonstrates the wider range overall, most clearly in speaking position, social configuration and sustained register.** The difference is smaller in broad narrative form. Both models can vary pacing, distribute information differently and find genuinely contrasting emotional destinations without leaving the explanatory short fable. [C017][C041][C053]

### Voice, point of view and occasion of telling

Opus 5.6’s strongest changes of voice alter what the narrator can perceive or expects from the listener. A recently deaf rose grower narrates in the present through vibration and lip reading; even at the climax the narration respects what she cannot hear. A dead singer anticipates an audience’s objections—“Vanity, you may say”—whereas a reaper addresses one absent colleague whose shared history requires little explanation. A young historian’s pleasure in discovering a talent sounds different again. These are changes in the relationship between teller and audience, not simply changes of pronoun. [C072][C053]

Opus 5.5 more often retains an authoritative past-tense teller, but can change the distance from a character substantially. Its haunting is told from the dead musician’s side of the household, in an eternity that is always afterward; its reaper’s orderly folkloric exposition is interrupted by the ordinary last words of strangers speaking through him. It also sustains first-person occult narration in 0382. The predominantly close-third samples elsewhere should not be mistaken for inability to write in another person. [C017][C072][C059]

### Genre, occupational idiom and social perspective

In 5.6, parish magic takes the dry idiom of maintenance—brass heals “as some good brass does”—whereas a former roadie mourns with “Check. One, two.” A corporate investigator’s clipped first-person opening establishes procedural suspense; a philologist’s habit of reading reversed seals makes another fantastical brief into a largely historical investigation. Official announcement and inspection language can carry political defiance or bureaucratic irony. Occupation changes how the story discovers and expresses its meaning. [C011][C048][C059][C023]

Opus 5.5’s corresponding range is real but uneven. Its Pennsylvania appraiser uses clipped inventory fragments and trades unsentimental dialogue with a grieving daughter. A stunt double exploits a film crew’s sound equipment in a precise piece of action plotting. A novelist’s wilderness grows out of abandoned drafts and discarded voices, while an archive-resistance story distributes initiative among strangers. These are successful changes of technique, not just scenery. Its contemporary cartomancy story, however, moves from sharp observations of ruined traders toward an inheritance lesson that depends much less on that particular financial world. [C011][C012][C059][C023][C073]

### Pacing, structure and conflict

Both writers vary what the audience knows and how quickly events unfold. In 5.5’s palace conspiracy the reader watches a plan fail through rapid cuts between signal and conspirators; in its floating-maze story a countdown instead dilates the last approach of two people who never step toward each other. Its treaty negotiation proceeds through crisp tactical concessions, its orchard allegory through accumulating, incantatory clauses. [C035][C041]

Opus 5.6 ranges from repeated acoustic tests under pressure to the nearly motionless act of leaving a lamp beside a distressed reader. It can put the audience inside an operator’s ignorance during an attempted coup, dramatize a monthly identity change from the frightened friend’s point of view, or have a crowd confront armed authority. Its preference for live interlocutors makes more kinds of disagreement available: collaboration, hostile questioning, mutual confession and bargaining over who bears a loss. [C041][C035][C029][C012][C045]

The limit on both sides is that these variations frequently converge on a revelatory test followed by a resonant gesture. Opus 5.5’s lineation experiments alter the beat more than the narrative consciousness; 5.6’s fragments and closing paragraph breaks seldom disrupt the orderly retrospective account for long. The evidence does not establish a major advantage in formal experimentation. [C030][C035][C060]

### Comic and emotional range

Opus 5.6 sustains wryness particularly well when it must coexist with guilt. Its insomniac painter finds sleeplessness terrible for his health and excellent for his output, then attempts excavation with a palette knife and saucepan. The comedy survives the approach to a poisoned well. Opus 5.5’s treatment of the same requested register is largely devotional, finally appending “wryly and earnestly” where a change in the telling was needed. Similarly, its requested unease in the grotto subsides into communal ceremony, while 5.6 leaves the villagers awkwardly moving together without forgiveness. [C048][C065][C029]

There is a well-supported minority case for **greater comic latitude in 5.5** within some briefs. Its fraudulent crocodile wrestler admits he feared park ducks; the healer’s involuntary laugh initially wounds him, before he takes charge of the joke himself. A ghost’s persistent singing is momentarily as alarming as it is funny. Opus 5.6’s jokes more often prove useful or caring, although it also moves deftly between gallows humor, professional embarrassment, ensemble silliness and a prophet’s comically bad housekeeping. [C018][C036][C006]

Nor is 5.5 confined to reassuring moral outcomes. Its sentimental philanthropist remains capable of exploiting a whole valley, and a longed-for historical homecoming may look uncomfortably like the danger the opening warned against. Opus 5.6’s alternative range includes a seemingly peaceful solution whose bodily cost raises the question of whether another generation has merely been recruited into the same burden. These are variations in what a satisfying ending can mean, even within familiar structures. [C054]

Sustained farce, radical fragmentation, extended social realism, horror and sprawling multiple-viewpoint narratives are not adequately tested. The fair conclusion is greater demonstrated adaptability for 5.6 within this collection, not a general ceiling on either writer’s possible range. [C030][C041][C065]

## Floor versus ceiling

**Consistency.** Opus 5.6’s strongest comparative achievement is maintaining dramatic construction across both intimate and causally demanding briefs. It can handle the delicacy of an eclipse shared with a dementia patient without abandoning the specificity of musical accompaniment; it can also make a flood emergency depend on collaborative improvisation. The aggregate sweep is consistent with this higher floor, although the numerical results do not establish that every individual scene is superior. [C066][C031][C045]

**Failure-prone cases.** Opus 5.5’s prose remains composed when its story logic weakens. The underground river that surges at precisely 4:17 and the corporate mystery whose purportedly deliberate trail includes a launch date, user identifier and room number exemplify the problem. Pattern recognition starts doing the work of explanation. The earlier model is also vulnerable when the assignment needs prolonged friction rather than a private discovery. [C061][C045][C062]

Opus 5.6’s characteristic failures come from the opposite direction. Its acoustic design asks sixty villagers to produce the same six-syllable confession; its timeless library needs differently aged inscriptions to retain information about elapsed time; its cryptic weather record yields an exceptionally detailed account of an annual ritual. Elaborate convergence can make the story seem decided before its characters get there. [C025][C013][C035]

**Exceptional performances.** The newer model’s high points integrate several dimensions at once: the appraiser’s evidentiary limits become an ethical decision, the rose grower’s changed senses reorganize a confrontation, and the historian’s forgotten supper anticipates an extinction event. The earlier model’s genuine peaks include the child’s guarded recognition during the eclipse, the choice of recurring amnesia in the clockwork library, and the civic archive designed to survive confiscation. These are specific achievements, not evidence of a compensating overall ceiling above 5.6’s. [C009][C068][C050][C066][C058][C024]

## What each model still does better

**Opus 5.6**

- **Makes unusual requirements affect one another.** A physical rule changes what the protagonist can try, a failed attempt establishes a limit, and a previously incidental detail becomes useful under that limit. [C007][C025][C043]
- **Makes another person’s perspective consequential.** Someone receiving help can correct the helper, an apparent adversary can share the protagonist’s deepest aspiration, and an injured party can decline the offered resolution. [C049][C068][C026]
- **Carries insight into conduct.** A map leads to learning to graft; a recovered song becomes instruction in accompaniment; a historian’s recognition of another person’s privacy changes what he records. [C031][C056]

**Opus 5.5, in identifiable local comparisons**

- **Compresses an idea into a memorable governing figure.** The rusting ideals and oiling of gates, and a spatial rebellion resolved as “a mutiny granted terms instead of a hanging,” make practical compromise unusually legible. [C042]
- **Can sustain a richer atmosphere or a more freely playful image.** Dawn light that “could not sell her anything,” a liquefying ancestor on a disputed charter and the novelist’s manuscript wilderness each accomplish something more specific than generic lyrical prettiness. [C030][C018][C073]
- **Sometimes knows better when a problem should remain unsolved.** The inaccessible reunion, the librarian’s decision against permanent memory, and four minutes of recognition followed by renewed estrangement are strong alternatives to 5.6’s preference for finding a further useful action. [C035][C058][C069]

These local advantages qualify the overall preference; they do not reverse it.

## Findings beyond the existing judging

The existing notes already identify much of the central difference: causal integration, enacted prompt attributes, moral involvement and stronger callbacks in 5.6; sensory richness, conceptual elegance and occasional cleaner solutions in 5.5. The blinded comparisons corroborate those judgments in such stories as the stamp investigation, the postal code, the puppet show and the eclipse. [C002][C025][C026][C031]

The more distinctive additions come from reading **across** prompts rather than judging one pair at a time.

1. **The same artistic ethic recurs in different professions.** The original notes recognize individual failures of watchfulness or aesthetic vanity. Read alongside the music-box translator and the cartomancer, they suggest a broader 5.6 preoccupation with expertise as an alibi: the person best qualified to observe may have a particular reason not to intervene or disclose what they know. This is a new synthesis of corroborated local findings. [C014][C026][C067]
2. **The two writers share a more specific template than inherited mysteries alone.** In both the library and cartomancy stories, an older practitioner has made supplementary marks on flexible material; a successor must reconstruct how to read them, then reconsider the practice. Opus 5.6 more often makes the successor occupy the position just discovered. The resemblance of those two supposedly different investigations is difficult to see in isolated judging. [C071]
3. **A written message can either explain the story or change a relationship.** Opus 5.5’s charts, cards and ledgers frequently address the reader indirectly with a proposition. Opus 5.6’s printer instead writes to her estranged brother, “I wanted you to stay,” and signs it. The relevant distinction is not simply explicit versus implicit prose, but who needs the words and what risk the writer of them is taking. [C044][C064]
4. **Small signs of bespoke invention are exceptionally portable.** Both writers independently use “The light thinned to pewter” in the eclipse story, virtually the same stair-in-the-dark analogy elsewhere, and eleven wax cylinders in the reaper story. The repeated quantities and names documented across different prompts make single-story impressions of specificity less trustworthy. Their origin is unknown. [C033][C070][C016]
5. **The ethics of the ending can reside in who supplies the answer.** A dying baker names a monster “Unpaid Bills”; an apparent beneficiary suggests the valley might have offered its water voluntarily. The important change is not extra dialogue but giving the person on the receiving end information or authority that the expert lacked. That distinction helps connect 5.6’s social plotting to its handling of evidence. [C049][C068]

These are additions in emphasis and cross-story interpretation. The supplied evaluator extracts omit failure modes and additional insights, so it would be unwarranted to say that the original judges definitively missed them.

## Disagreements and limitations

**What is firmly supported.** The three critics converge across different primary readings on 5.6’s stronger tendency to turn abstractions into procedures, involve the protagonist in the problem, and leave more consequences for other people. Cross-readings reinforce the distinction in several of the same stories. That is panel-level support for a tendency, not three independent endorsements of every example. [C002][C026][C049][C062][C067]

**Where the interpretation changes.** There are meaningful reversals. One critic finds 5.5 more adventurous in the recurring-memory story; another finds its eclipse and memory endings especially strong while criticizing the latter’s physical scale. A separate reading prefers 5.5’s restraint in the reaper and library stories because 5.6’s answers come remarkably close to certifying the value of a whole life. In the political story, both writers exhibit unusually strong social reasoning. None of these findings requires denying the aggregate preference. [C058][C066][C069][C024]

The existing judging also gives 5.5’s wartime painter more continuing moral responsibility than the harshest blinded reading allows: carrying another woman’s name is a real obligation, even if the protagonist’s culpability is less direct than in 5.6. And the dialogue-free corporate mystery can be defended as a closer pursuit of the requested atmosphere of absence, despite its evidentiary weaknesses. [C044][C062][C045]

**Prompt dependence and surface cues.** The briefs repeatedly invite quiet, emotionally charged objects, hidden patterns, memory, restoration and unusual occupations. These are not by themselves evidence of either writer’s obsessions. The nearly identical song-and-growth solution in 0357 is a useful warning against claiming general originality for 5.6. Likewise, lyrical poise can disguise a leap in logic, but a formal test, traumatic backstory or conspicuously unresolved ending can confer an equally misleading prestige on 5.6. The stronger findings concern whether the test discriminates, the backstory changes conduct, or the unresolved issue has continuing force. [C006][C013][C047][C038]

Some attractive interpretations remain **speculative**. The historical homecoming in 5.5 may signify dangerous loss of discrimination, or simply reunion; 5.6’s generational labor relay may be quiet coercion, or entirely bearable cooperation. The texts support both readings without establishing deliberate ambiguity. Shared names and numbers establish neither a common fictional universe nor a reason for the convergence. [C054][C022][C070]

The study retains 20 scheduled prompts and adds 30 previously unused prompts. The readers assessed all 50 in one blinded study. The two cross-reading sets revisit existing material and help test interpretations; they do not increase the story count or establish independent replication. Packet-local audits cannot be converted into corpus-wide prevalence, and unmentioned features are not checked absences. The available summary statistics report mean evaluator disagreement of 0.314 and mean presentation-order sensitivity of 0.343; neither licenses a claim of universal reader agreement.

## Representative case studies

### 0081 — Two corrections to an archive

Both writers use the silence of stopped pumps and a family record. In 5.5 the mother’s ledger restores the investigator’s name and belonging; tomorrow she can file herself where she belongs. In 5.6 the quiet allows the investigator to revise her approach to the stamp. She tests whether an apparently trustworthy instrument was used dishonestly, discovers that her own ancestor altered the warning, and signs a public correction implicating her family. The two endings are unusually close in outward action. What changes is the direction of the correction: recovering an inheritance versus accepting responsibility for its consequences. [C001][C002][C003][C004]

### 0258 — What a measuring tape can measure

Opus 5.5’s cartomancer discovers “forty-one inches from panic to inheritance.” Opus 5.6’s tests whether the tape measured card layouts, then notices the distance between chairs at which people begin to confide. The discovery becomes personally dangerous when she admits investing her mother’s savings in the failed exchange; her listener helped build the machinery that lost them. His chair moves closer. The physical distance is improbable in its precision, and the concealed loss is a convenient late disclosure, but the listener’s movement turns a metaphor about confession into a change in the conduct of both participants. [C007][C067][C071]

### 0275 — A father, a knife and a competing idea of continuity

Opus 5.5 gives the father a real economic objection and his daughter a practical argument for saving the seeds. Its strongest reversal comes when her normally infallible perception falls silent and she must wait for his choice. Opus 5.6 removes the bounty’s institutional backing altogether. The daughter realizes that the warrant is her father’s last attachment to the world he knew, much as cultivation is hers. The roses can buy time, but the knife is still usable and the fugitive visible. The father himself folds the warrant into a graft tie. The changed use of his old obligation is a decision the daughter could not make for him. [C068][C003][C005]

### 0117 — What follows recognition

Opus 5.5 notices a nine-year-old beginning to find reasons to stay in the car rather than visit her grandmother. Its eclipse scene gives the child grounds to risk another visit, not a promise of recovery. Opus 5.6 chooses an adult daughter with a grievance: her mother corrected spelling rather than singing to her. The remembered science lesson and the unexpected downward fifth note complicate that account. By noon the mother has forgotten again, but the daughter can answer again, and the score is left without a fixed tempo so she must follow her mother’s breathing. One story protects a child’s hope; the other teaches an adult how to remain responsive. Both are unusually good. [C031][C036][C062][C066]

### 0197 — Two convincing ways to resist censorship

Opus 5.5 responds to an earlier arrest by dividing the archive so that no one carries the entire record. A stranger carefully replaces a page for the next reader. Opus 5.6 exploits a different weakness: prohibiting the names would acknowledge the existence of the very list the authorities deny. A civic announcement makes individual responses visible to other citizens without guaranteeing political victory. Here the earlier model’s explicit thesis about indifference is followed by sufficient practical ingenuity to earn it. The stories differ in method, not in whether resistance has been thought through. [C024][C021][C023]

### 0030 — When the earlier model finds the better ending

Opus 5.6 gives the stopped day wheel an elegant mechanical repair and lets its librarian return to a familiar task with renewed attention. Opus 5.5 makes the librarian’s own memory contingent on the moon and offers him the means to secure it permanently. He refuses: “If he locked his wheel, he would keep every morning, but he would never again meet one.” The inscription on his creel, ordinarily a familiar 5.5 explanatory device, becomes a practical means of trusting himself across forgetting. Despite a questionable discrepancy of physical scale, the refusal of repair is the more adventurous answer to preserving wonder in routine. It is also the clearest reminder that neither model owns the distinction between consolation and restoration. [C058][C061][C064][C066]

## Cited claim ledger

- **C002 — Discovery remains open to self-correction:** Claude Opus 5.6 (high) dramatizes intelligence as the ability to distrust a satisfying account, including one’s own memory. It introduces alternatives and then tests them against material evidence. Claude Opus 5.5 (high) more often asserts exceptional knowing or lets recovered experience reveal the benevolent truth, so its protagonist is confirmed where Claude Opus 5.6 (high)’s investigator is revised.
  - Story 0081, `claude-opus-5-6-high`:
    > The accepted hypothesis was that the stamp was honest and Vey was not.  She wrote an alternative hypothesis on a fresh card: the stamp was honest, and the man who held it was not.
    Ilse separates trust in an instrument from trust in her ancestor, then performs comparative stamp impressions rather than settling for the new hypothesis because it is interesting.
  - Story 0351, `claude-opus-5-6-high`:
    > But a softened memory will believe anything, so she climbed to the rim and asked the glass instead.
    Ione recognizes that her own memory-altering procedure can manufacture plausibility. The physical fracture pattern is allowed to correct the recollection.
  - Story 0275, `claude-opus-5-5-high`:
    > That was how her perception always worked, arriving senselessly and never wrong.
    The narration certifies Wren’s perception directly. Its reliability is a premise of the character rather than something the scene tests.
  - Story 0351, `claude-opus-5-5-high`:
    > She had been there all along, drowsing on the cot, and grief had paved over what she saw.
    The recovered scene supplies an authoritative, kinder truth about her father. The later list corroborates his project, but the emotional revelation itself is not opened to competing interpretations.
- **C025 — Load-bearing physical causality versus emblematic objects and expository shortcuts:** Writer Claude Opus 5.6 (high) integrates required objects, attributes, and concepts as physical mechanisms whose material constraints generate the plot's turning point—translucent paper laid over chalk on black wood, an acoustic ceiling notch deflecting breath into counted sand ridges, or monthly amnesia defeating prison interrogation. Writer Claude Opus 5.5 (high) treats the same required elements primarily as nostalgic emblems, convenient coincidences, or occasions for a guide figure or protagonist to state a thematic rule.
  - Story 0151, `claude-opus-5-6-high`:
    > copied the court, envelope-sized, onto the ebony, white lines sharp on black.  Then, to juxtapose chalk and pencil, she emptied the first envelope and laid it over the grid.  The chalk glowed through the onionskin, and each dot settled into a square.
    Claude Opus 5.6 (high) turns both the black ebony clipboard and the required verb "juxtapose" into a concrete optical-alignment tool that physically decodes the marginal dots on returned onionskin envelopes.
  - Story 0096, `claude-opus-5-6-high`:
    > Someone had to know where everything went, and anyone who knew could be made to tell.  Anyone but Wick.  Each month's man learned one batch of hiding places, wrote them into a poem, and then was gone.  The warden questioned him twice and found an honest stranger.
    Instead of leaving monthly personality molting as a whimsical character quirk, Claude Opus 5.6 (high) makes it the operational security backbone of an underground book-smuggling network.
  - Story 0279, `claude-opus-5-6-high`:
    > The baker stepped to the wall and whispered.  The notch caught his breath and threw it down, and the sand shivered into six ridges, the last one deepest.  The schoolteacher followed.  Six ridges, the last one deepest.
    The required fallen tile flake leaves a physical scar in the vault's acoustic curve, causing whispers to etch syllabic wave patterns directly into the mandala.
  - Story 0239, `claude-opus-5-5-high`:
    > Mira took the pencil stub from her pocket and, in the margin beside star, wrote a new definition: a light that is true however it is seen.  The two records, hearing it, had nothing left to argue about.
    After a robed keeper explains the temple's rules, Claude Opus 5.5 (high) resolves an ontological split between distant astrophysical furnaces and a cracking painted dome one mile high through a purely rhetorical truism.
  - Story 0151, `claude-opus-5-5-high`:
    > Under the chalk line, in a child's careful capitals, someone had written the key so younger players could learn it.  Sun was S.  Triangle was K.  Three dashes were Y.
    Where Claude Opus 5.6 (high) requires active physical deduction, Claude Opus 5.5 (high) places the exact four-symbol sequence Mrs. Varga unconsciously doodled right beside the fountain with a pre-written translation key underneath.
- **C049 — Who gets to answer for the beneficiary?:** Claude Opus 5.6 (high) repeatedly lets the recipient of care contribute knowledge that the unusually powerful protagonist lacks. This goes beyond adding dialogue or a sympathetic secondary character. It changes the procedure for deciding what counts as help. Claude Opus 5.5 (high)'s comparable acts of interpretation tend to take place inside the gifted or powerful figure, sometimes to very good critical effect.
  - Story 0311, `claude-opus-5-6-high`:
    > "Choose one, and we'll call it something."
    >
    > A baker named the tusked whale Unpaid Bills and died laughing.  I had reaped for centuries and never once thought to ask.
    What the ancient expert has failed to learn is how to elicit an answer. The baker gets to be funny on his own deathbed.
  - Story 0311, `claude-opus-5-5-high`:
    > She had sat at their bedsides and asked what frightened them, and when they could not say, she had given the shapeless thing a name, because a named thing has edges, and a thing with edges can be walked around.
    Marta asks too, but supplies the name when language fails. Claude Opus 5.5 (high) gives a persuasive theory of the service she performs; Claude Opus 5.6 (high) dramatizes a way to get the ostensibly helpless person to perform it.
  - Story 0311, `claude-opus-5-6-high`:
    > "How many boats came home by it?" I asked, because you had taught me to ask.
    >
    > She began to count, and somewhere past four hundred she smiled, and her hand came loose from the blanket.  I took it.
    The reaper learns a transferable practice. Tove can supply the evidence about her own life, and the hand changes from an instrument of resistance into one the reaper can take.
  - Story 0311, `claude-opus-5-5-high`:
    > At the page's empty edge, the light named his own fear: The Sky Still There.  The sun went down, and he found he could walk around it.
    The theory receives an elegant personal confirmation. The prospective beneficiaries in the valley do not get a corresponding scene of use.
  - Story 0172, `claude-opus-5-6-high`:
    > "My mother hauls water from your well," Teo said.  "She lights a candle for you."
    The foundation's apparent balancing of its account has produced a grotesquely misdirected act of gratitude. Teo knows something that the financial account cannot register.
  - Story 0172, `claude-opus-5-6-high`:
    > "You could have asked us.  We would have given you a summer."
    Now the ostensible charity cases could themselves have been benefactors. The possibility of consent, rather than discovery of the damage, precipitates Augusta's change of course.
  - Story 0172, `claude-opus-5-5-high`:
    > His director asked about the farmland, the valuation, the press.  Hollis told him to announce it as a gift.
    Claude Opus 5.5 (high) pointedly keeps other people's interests within the administrative categories available to Hollis. He can still dictate who gave what to whom.
- **C057 — Two repeatable story engines:** Examination covered all five stories for each writer. Claude Opus 5.5 (high)’s explicit conceptual redefinition at or near the climax occurs in 5/5: 0030, 0108, 0118, 0229, and 0382. Claude Opus 5.6 (high)’s use of the protagonist’s own kinship memory as an emotional engine also occurs in 5/5 across those IDs. There are no examined nonmatches, but no corpus-wide frequency can be inferred. Claude Opus 5.5 (high)’s habit gives conceptual clarity while risking predictable parable; Claude Opus 5.6 (high)’s gives objects emotional depth while risking repeated inherited-loss circuitry. Claude Opus 5.6 (high)’s family pattern nevertheless varies from continuity to coercive care, failed attention, sibling guilt, and historical witness.
  - Story 0030, `claude-opus-5-5-high`:
    > A girl could be impatient and patient.  A fisherman could be in his creel and in a child's song.  A librarian could forget and still be faithful.
    The balanced triad converts the central event into a general conceptual formulation. Because this brief explicitly requires accepting contradictions, this example establishes the habit only in conjunction with other stories.
  - Story 0108, `claude-opus-5-5-high`:
    > Her fear was not a flaw to be masked; it was the performance, and a performance with a face attached had a name.
    A different brief again reaches resolution by explicitly renaming the central attribute: fear becomes performance, and visibility becomes identity.
  - Story 0382, `claude-opus-5-5-high`:
    > We agreed on those lies so the truth would have somewhere to wait.
    The sugar deception is summarized as an elegant conceptual paradox. The formulation is memorable, but its recurrence across unlike briefs makes it a recognizable default.
  - Story 0030, `claude-opus-5-6-high`:
    > "My father rowed the same water for forty years," she said.  "Every morning he lifted that lid as if the sea had written to him."
    Oda’s motivation to preserve wonder is rooted in her father’s repeated physical practice, not merely in an abstract love of routine.
  - Story 0118, `claude-opus-5-6-high`:
    > My mother told me her last dream in our kitchen, and I was reading, and I said, 'Mm.'
    Ivo’s apparently eccentric vocation grows from a specific failure of attention toward his mother. The same kinship engine here produces guilt rather than continuity.
  - Story 0382, `claude-opus-5-6-high`:
    > My grandmother's house had been demolished while I was abroad translating Hittite.
    The narrator’s scholarly ambition again originates in belated kinship attention, although the story expands that private failure into communal historical witness.
- **C007 — Interlocking causal mechanisms versus associative metaphor assembly:** Writer Claude Opus 5.6 (high) engineers disparate prompt requirements into tight physical lock-and-key systems in which removing one constraint breaks the plot's causality, often incorporating falsified hypotheses and material workarounds. Writer Claude Opus 5.5 (high) connects the same constraints through mood, symbolic analogy, or convenient coincidence, periodically introducing physical contradictions under a polished lyrical surface.
  - Story 0090, `claude-opus-5-6-high`:
    > The lock was simple and cruel.  The fold fed on weight, so anything heavy that pushed the door only pressed it tighter shut.  Ansa had chosen it because she alone held the key.
    Claude Opus 5.6 (high) makes "gravitationally lighter when happy" the literal mechanical key required "to push open a locked dimension," explaining why forty years of unacknowledged guilt kept the door sealed.
  - Story 0369, `claude-opus-5-6-high`:
    > By day every joint was grown shut, and by night the brass softened just long enough to mend, so that one wrong screw undid all the right ones.  She had been guessing at the order for eleven years.
    Claude Opus 5.6 (high) turns "heals in moonlight" into a concrete obstacle to "deconstruct," explaining why Oda needs the reverse assembly order preserved in the yew-witnessed bench dreams.
  - Story 0369, `claude-opus-5-6-high`:
    > The last slip lay nearest the dead end, and it was only a boy's dream of a pin.  She pushed at the pivot with her thumbnail.
    >
    > The thunder paused, the wind paused, and in the silent corridor she heard a pin strike the stone.
    The timeframe requirement—hearing a pin in a silent corridor—is not background atmosphere; it is the literal pivot pin jamming the sextant arm, releasing the hidden note.
  - Story 0369, `claude-opus-5-5-high`:
    > In the silent corridor below, a pin slid from the bundle of dream slips he had left on the landing, and he heard it strike the stone, clear as a bell.  In that same instant the clamp, rusted fast for three years, gave under his thumb
    In Claude Opus 5.5 (high), the falling pin has no causal link to the rusted sextant clamp yielding; they merely happen in the same instant by coincidence, and Claude Opus 5.5 (high) never explains why a moonlight-healing sextant stayed broken on a night when the moon stood at forty-one degrees.
  - Story 0258, `claude-opus-5-6-high`:
    > At eighty centimeters, Ilka's ticks stood so thick they made a solid black band, and beside nearly all of them was a well.  The tape had never measured cards.  It measured how near a person had to come before they could confide.
    After testing and discarding a card-layout theory, Claude Opus 5.6 (high)'s protagonist discovers the measuring tape measures real physical distance between scraped chairs, whereas Claude Opus 5.5 (high)'s tape measures metaphorical inches from panic to inheritance.
  - Story 0299, `claude-opus-5-5-high`:
    > Behind it, on the baffle board, in black marker faded to gray, someone had written a list.  It was not a set list.  It was the load-out order, his order, the one he had shouted at every stagehand for a decade
    Claude Opus 5.5 (high) sacrifices physical plausibility for sentimental reveal: a practical load-out order for stagehands is written underneath forty-year-old glued and stapled speaker grille cloth where nobody loading gear could see it.
- **C008 — Implicated self-deception and mixed motives versus consoling innocence:** Writer Claude Opus 5.6 (high) gives protagonists—and deceased loved ones—real complicity, rationalized dishonesty, or unromantic domestic friction, so emotional resolution requires owning a costly truth. Writer Claude Opus 5.5 (high) keeps protagonists morally blameless or passively isolated and repeatedly resolves their grief by unveiling posthumous inscriptions that validate them and erase sorrow.
  - Story 0299, `claude-opus-5-6-high`:
    > Then a man from the third row walked up and read out the date stamped inside the cabinet: two years after her funeral.  Dell had seen the stamp himself.  He had called it a replacement panel, because he had wanted so badly to be standing near her again.
    Unlike Claude Opus 5.5 (high)'s appraiser, who merely misidentifies an unrelated mantel clock in haste, Claude Opus 5.6 (high)'s Dell knowingly rationalized a false attribution out of grief-hunger, directly testing his integrity when asked to authenticate Wren's grille cloth.
  - Story 0258, `claude-opus-5-6-high`:
    > "I put my mother's savings into your exchange," she said.  "That's how I knew the loft would be empty.  She thinks it's all still there."
    Instead of standing benignly outside the cryptocurrency crash mapping other people's grief (as Claude Opus 5.5 (high)'s Ines does), Claude Opus 5.6 (high)'s Ines secretly gambled and lost her mother's money in Tobias's exchange, while Tobias helped write the code that lost it.
  - Story 0090, `claude-opus-5-6-high`:
    > "Yes," Ansa said.  "I wanted to kill every one of them, and I hated Tomas for seeing it."
    Claude Opus 5.6 (high) complicates pacifism with personal resentment toward the brother who witnessed her rage and whom she locked inside the fold, making forty years of dry-eyed "peace" an active self-deception.
  - Story 0369, `claude-opus-5-6-high`:
    > Oda read it twice, once by each light.  She had left that window lit because she was annoyed with him for being late.  She laughed, and then for a while she did not.
    Even a tender revelation carries sharp human irony: Ilse failed to knock out of shame, and the lit window Tam gazed up at while dying was only on because Oda was irritated with him.
  - Story 0369, `claude-opus-5-5-high`:
    > She had written, "Moon at forty-one, Pell asleep, sorrow none."
    >
    > She had not gone out in despair.  She had gone out to take one last measurement, and the tree had watched her find the number she wanted.
    Claude Opus 5.5 (high) dissolves ambiguity into pure posthumous reassurance, allowing Pell to enter a zero in the sorrow ledger—a consoling pattern repeated in Maureen's hidden tribute to Dale in 0299 Claude Opus 5.5 (high).
- **C030 — Contrasting tonal textures—Claude Opus 5.5 (high)'s plush lyricism and lineated pacing versus Claude Opus 5.6 (high)'s dry economy—within a narrow prompt mix:** Comparing fine-grained stylistic and formal range reveals distinct secondary strengths rather than one-way dominance, alongside shared packet limitations. Writer Claude Opus 5.5 (high) demonstrates warmer comic spontaneity (0096), lusher atmospheric and social-mood metaphors (0151, 0279), and one overt formal pacing variation—casting all forty-eight paragraphs of 0174 as single-sentence or single-beat lines to evoke post-argument stillness. Writer Claude Opus 5.6 (high) counters with brisk epigrammatic wit (0151, 0239) and deliberate anti-lyrical plainness when ornament itself is ethically suspect (0174). Because all five prompts ask for twilight, nocturnal, or dawn quietude centered on archival or artistic figures, modes such as sustained comedy, high-velocity action, and non-literary vernacular remain untested for both writers.
  - Story 0096, `claude-opus-5-5-high`:
    > The first month, Ada shelved by color.  The second, she shelved by the first line of each book, alphabetically, and Marisol laughed so hard a guard came running.
    Claude Opus 5.5 (high) generates warm, concrete humor out of the premise's personality-shifting premise, lending lively human texture to the prison-library backstory.
  - Story 0151, `claude-opus-5-5-high`:
    > Wren Achebe liked it best at this hour, when the advertising holograms had not yet woken and the only light was the kind that could not sell her anything.
    Exemplifies Claude Opus 5.5 (high)'s ceiling in atmospheric worldbuilding—compressing "futuristic nostalgia" and social critique into a resonant sensory line.
  - Story 0279, `claude-opus-5-5-high`:
    > But one by one, the families quieted, not from obedience but from the peculiar contagion of a room noticing itself, and the silence spread outward like a ring in water until the whole grotto held it.
    Demonstrates genuine micro-social perceptiveness in Claude Opus 5.5 (high) when describing collective physical attention rather than abstract morals.
  - Story 0174, `claude-opus-5-5-high`:
    > The shouting had stopped, but the dome still held it, the way a bell holds its last note long after the hammer has gone quiet.
    Opens Claude Opus 5.5 (high)'s formal departure in 0174, where isolating every sentence as its own paragraph creates a slow, measured beat distinct from Claude Opus 5.5 (high)'s multi-sentence paragraphs in the other four stories.
  - Story 0151, `claude-opus-5-6-high`:
    > Ines created pseudonyms.  She was carefully inventive about it: every false name came with a birthplace, a bad knee, a favorite fruit.
    Illustrates Claude Opus 5.6 (high)'s contrasting brand of dry, specific wit—characterizing craft through crisp concrete particulars rather than extended lyricism.
  - Story 0174, `claude-opus-5-6-high`:
    > He reported the echo, and a row of braided caps, cut from copies of the inquiry, told him it was meteors.  Somebody near the taps swore softly.  Then the caption dropped, in plain letters without a single flourish: What happened next, we do not know.
    Shows Claude Opus 5.6 (high) adapting prose register downward into deliberately austere, unflourished realism to match the protagonist's ethical renunciation of ornament.
- **C042 — Aphorism with structural callback:** Claude Opus 5.5 (high)’s compression is sometimes a substantive advantage rather than surface polish. Its best formulations bind abstract motivation, material detail, and final conduct into one economical figure, making the story’s conceptual design unusually legible without requiring additional explanation.
  - Story 0171, `claude-opus-5-5-high`:
    > She wanted her ideals nailed to things that could rust, so that people would notice when they needed oiling.
    Rust and oil make ideals inspectable and maintainable. The image returns in Mira’s final recognition that she personally must oil the irrigation gates, completing the argument through action.
  - Story 0290, `claude-opus-5-5-high`:
    > she went out under the stars to watch the lanes stretch, a mutiny granted terms instead of a hanging.
    The closing phrase compresses spatial rebellion, Mara’s history of refusal, and the dawn-and-dusk compromise into a political outcome that is neither suppression nor unrestricted disorder.
- **C066 — High lyric ceiling in Writer Claude Opus 5.5 (high) versus higher floor consistency across modes in Writer Claude Opus 5.6 (high):** Writer Claude Opus 5.5 (high) achieves a genuinely moving ceiling when a prompt aligns with its home register of hushed tenderness and mythic acceptance (0117, 0030), but its floor drops sharply on causally demanding or suspense-driven prompts (0002, 0395); Writer Claude Opus 5.6 (high) matches Claude Opus 5.5 (high)'s delicacy in intimate modes while maintaining a uniformly high floor in physical action and procedural plotting.
  - Story 0117, `claude-opus-5-5-high`:
    > Posy did not shriek or cry.  She held very still, the way you hold still when a deer steps into the yard, and let herself be touched.  Dell kept playing, gently, the way you shelter a match.
    When the brief asks for "ordinary magic" and "cautious exuberance," Claude Opus 5.5 (high)'s quiet register fits naturally, capturing a nine-year-old's guarded awe with genuine emotional control.
  - Story 0030, `claude-opus-5-5-high`:
    > Orrin woke knowing only his hands and the smell of salt, and his hands were holding a bamboo creel.  He read the band.  He did not know the words, and he believed them anyway.
    Aside from the earlier forty-foot scale slip, Claude Opus 5.5 (high)'s ending in 0030 achieves real poetic serenity by framing wonder in routine as an act of faith across recurring memory loss.
  - Story 0117, `claude-opus-5-6-high`:
    > Ivo did not offer a fifth.  He thinned his playing to a single string and left the stair open.
    >
    > The fifth note, when it came, went down.  He almost laughed; in six months he had never thought to look below.
    In the same intimate realist territory where Claude Opus 5.5 (high) excels, Claude Opus 5.6 (high) delivers equal tenderness while grounding the breakthrough in specific musical craft—leaving harmonic space and discovering an unexpected downward interval.
  - Story 0002, `claude-opus-5-6-high`:
    > They wedged the iron between the brass points and pushed, four hands, three good legs, neither knowing whether rust or crutch would give first.  It was the rust.
    Where Claude Opus 5.5 (high)'s floor drops in 0002 and 0395 into passive note-reading and broken causal logic, Claude Opus 5.6 (high) sustains vivid physical stakes and collaborative improvisation without losing concision.
- **C013 — Giving the reader a comparison specimen:** Claude Opus 5.6 (high) builds unusually effective checks into invented systems. The reader gets to see what the phenomenon would look like without the disputed factor. Claude Opus 5.5 (high) also devises intelligible magical rules, but is more willing to let a striking difference in appearance stand for a difference in truth, or to declare the meaning of a composite sensation. This matters particularly in a story about proving a claim in public.
  - Story 0268, `claude-opus-5-6-high`:
    > Ineke wet the pellet on her tongue and, before anyone understood, wrote her own name beside Halvard's, equally pale.  "This line is as old as mine," she said, "and time will testify."
    The reader adds a known fresh inscription. The court need not know how quickly ink changes color in order to compare the disputed entry with something it has just seen written. Her apparently gratuitous signature becomes the crucial act of intelligence.
  - Story 0268, `claude-opus-5-5-high`:
    > Vane's charter was written in lampblack, soft soot bound with gum, and under the rune of drift, unanchored things wandered.  Letters loosened like tired moths.  A great-grandfather slid off the vellum and pooled in the fold.
    An exceptionally good visual invention. It disqualifies the document practically, but what it demonstrates is the behavior of lampblack. A truthful genealogy in that medium would apparently lose its ancestors too. The distinction matters when Mab subsequently equates durable writing with a true line.
  - Story 0200, `claude-opus-5-6-high`:
    > She plucked a string to be sure.  It came back exactly as wrong as she had played it, and no more.
    The warped harp and the ghost contribute separate increments of distortion. Claude Opus 5.6 (high) remembers to subtract only one. An economical piece of verification also makes the sudden solitude audible.
  - Story 0200, `claude-opus-5-5-high`:
    > Now the distorted notes carried both sounds, shame and laughter braided together, and the gorge returned them woven so tightly she could not tell which was which.  That, she thought, was the point.
    Claude Opus 5.5 (high) uses the loss of discriminability itself as the emotional discovery. That is a legitimate different purpose for the magic, though the last sentence does some interpretive work that Claude Opus 5.6 (high)'s acoustic test lets the reader do.
  - Story 0282, `claude-opus-5-5-high`:
    > The resin seal on C-19 had a hairline crack at its base, and the floor below sloped toward the sea.  A surge must have seeped in, lifted the fossil from his loosening fingers, and carried it out when the water drained.
    A good reversal: buoyancy, the damage and the incline jointly suggest where to search. Claude Opus 5.5 (high) can make the physical properties of a required object genuinely productive of the action.
  - Story 0268, `claude-opus-5-6-high`:
    > Iron gall ink goes down pale and blackens as it ages, but here nothing aged, so yesterday's lie lay as pale as every ancient truth.
    The very clarity of the setup exposes an unresolved issue: suspended aging must somehow retain a record of elapsed time for the later sorting to work. The trial's design is more convincing than the underlying metaphysics.
- **C050 — Small facts that become large proofs:** Claude Opus 5.6 (high) is especially good at introducing a fact at one scale of experience and making it explain an apparently unrelated problem at another. Claude Opus 5.5 (high) is capable of equally good retrospective design, particularly with institutions and symbols, but sometimes settles for a beautiful visualization of the outcome where Claude Opus 5.6 (high) has established a practical dependency.
  - Story 0259, `claude-opus-5-6-high`:
    > I stayed until my lamp died.  I went home so happy that I forgot to eat, and that frightened me more than any ghost could have.
    The young investigator conducts an inadvertent experiment on herself. The detail initially reads as an unusually discriminating account of what frightened her.
  - Story 0259, `claude-opus-5-6-high`:
    > They came each twilight to visit their dead, and stayed a little longer each time, and felt no hunger, and no alarm when the neighbor beside them stopped moving.  The granaries were full because nobody had gone home to supper.
    Her missed meal is a miniature of the extinction event and an explanation of the archaeological evidence. The last sentence earns its homeliness.
  - Story 0259, `claude-opus-5-5-high`:
    > An unveiled scholar who breathed them would weep for a mother she never had, ache for a harbor she never saw, and eventually forget which grief was hers.
    Claude Opus 5.5 (high) plants a different kind of evidence: an occupational hazard and a very specific example of the apparent falsity of the experience.
  - Story 0259, `claude-opus-5-5-high`:
    > We veiled our children in saffron so they would never breathe us back in.
    A superb reversal of the apparent direction of historical preservation. The scholars' equipment is a surviving instrument of the civilization's wish not to be recovered.
  - Story 0280, `claude-opus-5-6-high`:
    > The living saw only seven sickly trees that never blossomed together, and apples that bloom alone bear nothing.  No cider, no harvest fair, and finally no money.  My unfinished evening had ruined them slowly, for generations.
    The chronological fracture has an agricultural consequence, the agricultural consequence a commercial one. The ghost has a debt to the family beyond the unfinished performance.
  - Story 0280, `claude-opus-5-6-high`:
    > The dead cannot begin a sound; we can only return one.  Ninety years I had waited for the right note to give back.
    A second limitation makes the threatened proprietor's nervous humming an initiating act rather than accompaniment to a rescue.
  - Story 0280, `claude-opus-5-5-high`:
    > The apple trees still bloomed out of season there, and the quince fruited in winter, and Ada had never questioned it.
    Here the displaced seasons are an accepted local wonder. There is no comparably established connection between them and the sale.
  - Story 0280, `claude-opus-5-5-high`:
    > And the children at the far edge stopped running, turned, and came closer, curious, as if they had heard their names.
    Claude Opus 5.5 (high) gives possible descendants a lovely tentative bodily presence. The logic of keeping the property is an invitation to imagine that future rather than a change in its economic prospects.
- **C009 — Verbatim rubric labels cushioned by definitional glosses versus behavioral dramatization:** Checked across all 5/5 stories per writer, Writer Claude Opus 5.5 (high) exhibits a recurring prose habit of pasting abstract prompt labels verbatim into narration or dialogue and cushioning them with explanatory appositive constructions ("the kind/sort of..." or "the way [a man/you]...", present in 4/5 stories: 0090, 0214, 0299, 0369; nonmatch 0258, and specifically glossing prompt requirements in 3/5: 0214, 0299, 0369), alongside explicit concept-naming in 0090 and 0258 and a recurring "held breath" trope in 3/5 (0090, 0214, 0369; nonmatches 0258, 0299). Writer Claude Opus 5.6 (high) dramatizes abstract concepts through concrete behavior in 4/5 stories (0090, 0214, 0299, 0369), using a "the way..." gloss on a verbatim prompt attribute in only 1/5 (0258).
  - Story 0214, `claude-opus-5-5-high`:
    > Maren came to think of it as a flourishing stillness, the kind of peace that is not empty but full, like a held breath before a song.
    Claude Opus 5.5 (high) inserts the verbatim Core Concept ("flourishing stillness"), immediately defines it for the reader with "the kind of peace that...", and attaches Claude Opus 5.5 (high)'s recurring "held breath" simile (also found in 0090 Claude Opus 5.5 (high) and 0369 Claude Opus 5.5 (high)).
  - Story 0299, `claude-opus-5-5-high`:
    > "Honestly?" he said.  "I don't know what most of this is worth yet."  He said it plainly, confidently uncertain, the way a man says the road is long when he means to drive it anyway.
    Rather than letting Dale's statement convey the required attribute on its own, Claude Opus 5.5 (high) prints "confidently uncertain" verbatim and appends a folksy definitional gloss ("the way a man says...").
  - Story 0369, `claude-opus-5-5-high`:
    > The labyrinth always healed in moonlight.  Pell had stopped finding that strange years ago, the way you stop finding bread strange.
    Again Claude Opus 5.5 (high) states the prompt attribute directly and follows it in the next sentence with a domesticating "the way you..." explanatory comparison.
  - Story 0090, `claude-opus-5-5-high`:
    > The old therapists had called this shadow work, meeting the part of yourself you had exiled, though none of them had imagined it arriving through a hole in a warship.
    Claude Opus 5.5 (high) steps into essayistic exposition to name and define the prompt's Core Concept ("shadow work"), whereas 0090 Claude Opus 5.6 (high) dramatizes the shadow encounter without ever printing the rubric phrase.
  - Story 0299, `claude-opus-5-6-high`:
    > "Whether she sang, I can't tell you.  I wasn't there.  I'm certain of that much."  It was the first time in his life that not knowing had felt like solid ground.
    Claude Opus 5.6 (high) never writes the phrase "confidently uncertain"; instead, Claude Opus 5.6 (high) embodies it in precise epistemic speech—certainty about the boundary of one's own knowledge.
  - Story 0258, `claude-opus-5-6-high`:
    > Another person might have quit, but Ines was steadily curious, the way water is steadily downhill.
    This is Claude Opus 5.6 (high)'s single 1/5 match for Claude Opus 5.5 (high)'s habit—pasting the required attribute "steadily curious" and softening it with a "the way..." simile—confirming the contrast is strong (4/5 vs. 1/5) rather than absolute.
- **C043 — Operationalizing formal concepts versus treating them as decorative labels:** When a brief supplies a formal, mathematical, or methodological concept—planning under uncertainty (0002), procedural generation and retracing (0121), or deliberate ambiguity and emotional mathematics (0360)—Writer Claude Opus 5.6 (high) constructs a working rule-system whose logic drives the plot turn. Writer Claude Opus 5.5 (high) introduces the concept gracefully as atmosphere, then either labels it from outside or resolves the story by declaring the formal system inadequate ("You could not conquer a labyrinth by retracing it"; "It refused to be a number").
  - Story 0002, `claude-opus-5-6-high`:
    > Where other roses had needle points, this one had broad wedges, and around the rim ran an inscription: STEER FOR THE MIDDLE, PROVISION FOR THE EDGES.
    Claude Opus 5.6 (high) translates "befriend uncertainty in planning" into actual navigational and engineering practice—interval estimates, safety margins ("Six hours, perhaps... Let's behave as though it's two"), and backup provisions ("leaving noonish. Bring a boat").
  - Story 0121, `claude-opus-5-6-high`:
    > So Ilse turned around and began to retrace her steps.  Where two arches met, she named the one thing that divided them, and said aloud that it had not mattered.
    After stating explicit binary branching rules ("From each arch, make two. Carry everything across, and change one thing"), Claude Opus 5.6 (high) enacts "retrace" by pruning changed variables backward from sixteen bright spans down to the single invariant root memory.
  - Story 0121, `claude-opus-5-5-high`:
    > It had only been doing what it was built to do, taking whatever she fed it and generating more of her, forever, a maze whose walls grew exactly as fast as she could walk.  You could not conquer a labyrinth by retracing it.  You conquered it by leaving.
    Rather than making retracing solve the procedural structure, Claude Opus 5.5 (high) sidesteps the prompt's action ("retrace") via an aphoristic reversal and has Ilse scratch an unspecified "ending" rule onto the clay.
  - Story 0360, `claude-opus-5-6-high`:
    > Nothing had been subtracted.  The sum had only been transposed, like two letters in a word, and yet the word had changed.
    Claude Opus 5.6 (high) unifies letterpress printing, grammatical ambiguity, and emotional math: an unsigned four-word print ("I let him go") flips referents between mother and ferryman, testing a quantitative hypothesis (3.5 vs. conserved 7 and 7) before Odile reads the type backward on herself.
  - Story 0360, `claude-opus-5-5-high`:
    > It was not a number.
    > It refused to be a number.
    > It kept multiplying by itself, and he could not find where it started.
    Claude Opus 5.5 (high) defaults to the conventional humanities trope that emotion defies quantification, leaving the letterpress medium largely incidental to the halo fragment's touch-based magic.
- **C056 — Self-implication and morally mixed care:** Claude Opus 5.6 (high) repeatedly denies its protagonists clean moral exemption: they must stop collecting, stop needing to be right, or acknowledge that an abusive caregiver also provided care. Several Claude Opus 5.5 (high) resolutions instead consolidate the protagonist’s authority or convert an opponent. Claude Opus 5.6 (high)’s maturity comes from preserving relational contradiction, not simply from using darker events.
  - Story 0108, `claude-opus-5-6-high`:
    > "You made me quiet so you'd never be caught."  It hurt to say, because he had also packed my lunches.
    The sentence does not soften Dov’s coercion, but it prevents his care from becoming retrospectively unreal. Wren must hold love, harm, and grief together.
  - Story 0229, `claude-opus-5-6-high`:
    > Even if you never come back to me, live.
    Ines succeeds only when she relinquishes both vindication and possession. Her earlier desire to prove her theory remains part of the moral problem.
  - Story 0229, `claude-opus-5-5-high`:
    > "You win, girl," he whispered, and it was the loudest thing she had ever heard him say.
    The rescue confirms Wren’s longstanding belief and Tobias explicitly concedes. It is emotionally effective, but the moral transaction is cleaner and more externally validating.
  - Story 0118, `claude-opus-5-6-high`:
    > He closed the notebook.
    Ivo abandons the scholar’s privilege of owning the last dream. His subsequent personal confession, rather than publication, becomes the appropriate form of exchange.
  - Story 0118, `claude-opus-5-5-high`:
    > Then she took out her notebook and wrote it plainly, and underneath she drew the three dragons one step off their ancient center.
    Odile recognizes the danger of collection but records the dream almost immediately. The ethical complication is therefore less fully dramatized than Ivo’s refusal.
- **C036 — Range in who is allowed to be funny or fallible:** Claude Opus 5.6 (high) shows a somewhat wider social and emotional register inside the prevailing calm: sibling gallows humor, the embarrassed delight of a professional being wrong, and a religious leader's frightening admission followed by a domestic sight gag. Claude Opus 5.5 (high) can be wonderfully dry, especially when a heroine takes the last word away from a solemn or contemptuous man. Claude Opus 5.5 (high)'s experts more often keep command of the scene; Claude Opus 5.6 (high)'s changes of tone can redistribute authority within it.
  - Story 0005, `claude-opus-5-6-high`:
    > "I make paper that burns in a blink," she said.  "The impatient alchemists in my trade have no fingers."
    >
    > He laughed, and it cost him a minute's breath.  She listened to him pay it.
    The joke sounds like practiced sibling repartee. Its cost turns the requested stillness into a constraint on the pleasure these two can take in each other.
  - Story 0005, `claude-opus-5-5-high`:
    > She had trained her body for this the way other people trained for running.  Her knees pressed the frozen floor, her shoulders loosened, her own pulse sank until it barely stirred, so that only his would speak through her fingertips.
    Claude Opus 5.5 (high) finds a different, convincing register in athletic discipline and almost ceremonial professional attention. The relationship need not have a private comic history.
  - Story 0117, `claude-opus-5-6-high`:
    > The fifth note, when it came, went down.  He almost laughed; in six months he had never thought to look below.
    The patient's musical initiative makes the professional ridiculous to himself. The emotional release is partly intellectual embarrassment, an unusual shade of cautious exuberance.
  - Story 0117, `claude-opus-5-5-high`:
    > "You can be excited," Dell said.  "Just go slow with it."
    Claude Opus 5.5 (high)'s therapist speaks the requested emotional balance almost as a direction to the cast. His command is kindly, but the scene remains much more under his guidance.
  - Story 0152, `claude-opus-5-5-high`:
    > "Foolish woman," he whispered.  "Yes," she said, and the dome said it back to him until he ran.
    A very effective comic use of architecture. The supposed fool can afford literal agreement now that her adversary is powerless.
  - Story 0399, `claude-opus-5-5-high`:
    > The prophet wept, and asked what it was saying.
    > "Mostly that I was wrong about the canvas," Iset said, because it was true.
    Here Claude Opus 5.5 (high) turns the deadpan answer against the heroine's own expertise. The jump from a prophet's tears to a technical correction is genuinely funny and saves the parable from excessive reverence.
  - Story 0399, `claude-opus-5-6-high`:
    > "I have not heard the voice since spring," he said.  "I kept walking because you were behind me."
    Claude Opus 5.6 (high) lets an apparent authority describe the social pressure of being followed, in front of the very people exerting it. The line reverses the apparent direction of leadership.
  - Story 0399, `claude-opus-5-6-high`:
    > Teodor was sweeping the cedar floor, badly.
    >
    > "Which way do I look to hear her?" he asked.
    The man who proposed taking over the pavilion has become an incompetent novice in it. Badly makes his conversion both more comic and more credible than instant mastery would have been.
- **C027 — Recurring habit: Claude Opus 5.5 (high)'s stated aphoristic morals and heirloom shortcuts versus Claude Opus 5.6 (high)'s subtextual restraint:** Checked across all 5/5 stories in the packet, Writer Claude Opus 5.5 (high) exhibits a pervasive exegetical habit: in 5/5 stories (0096, 0151, 0174, 0239, 0279), Claude Opus 5.5 (high) pairs corrective contrast syntax ("not Claude Opus 5.6 (high), [but] Claude Opus 5.5 (high)") with an explicit aphorism or dialogue line that decodes the story's central metaphor for the reader. Claude Opus 5.5 (high) reinforces this instant emotional legibility in 3/5 stories (0151, 0174, 0239; nonmatches 0096, 0279) by explaining the required object as a gift or heirloom from a father or grandfather—twice repeating "had belonged to her/his grandfather"—and recurs to "held breath" similes in 2/5 stories (0239, 0279; nonmatches 0096, 0151, 0174). Writer Claude Opus 5.6 (high) avoids concluding thesis statements in 4/5 stories (0096, 0151, 0174, 0279; exception 0239), ending on unglossed physical gestures, and when Claude Opus 5.6 (high) links an object to a parent or child (2/5: 0151, 0239; nonmatches 0096, 0174, 0279), that family member is an active causal piece of the climax.
  - Story 0096, `claude-opus-5-5-high`:
    > On Thursday, sit down between the shelves and do not move, and when the machines come, sell the drivers a poem for a penny.  Beauty is only anarchy that someone decided to keep.
    Claude Opus 5.5 (high) converts the prompt's motivation ("to forge beauty from anarchy") into a polished, explicit aphorism written directly inside Ada's letter.
  - Story 0279, `claude-opus-5-5-high`:
    > "The sand isn't ruined," she said softly.  "It's a map of who was holding whose hand."  "If you sweep it, you won't just forget them.  You'll forget each other."
    Using corrective contrast ("isn't ruined... It's a map"), Pim spells out the exact thematic meaning and moral consequence of the sand threads aloud to the crowd.
  - Story 0239, `claude-opus-5-5-high`:
    > Her father had looked up and seen fire; her grandmother had looked up and seen the ceiling of heaven; both had seen light, and both had loved it.  The only false impression was the line drawn between them.
    Again Claude Opus 5.5 (high) summarizes the philosophical conflict in an explicit, neatly balanced moral sentence leaving zero interpretive work to the reader.
  - Story 0151, `claude-opus-5-5-high`:
    > The clipboard had belonged to her grandfather, a postal clerk, back when the city still had postal clerks.
    First instance of Claude Opus 5.5 (high)'s grandfather-heirloom backstory, supplying nostalgic patina without giving the grandfather any causal role in the plot.
  - Story 0174, `claude-opus-5-5-high`:
    > It had belonged to his grandfather, who had passed it around the strike fires of 1951, when the miners sat in a ring and no one could speak unless they held the stick.
    Nearly verbatim syntactic recurrence ("It had belonged to his grandfather") in a second brief; the next sentence reveals the grandfather literally burned the story's moral into the handle.
  - Story 0239, `claude-opus-5-5-high`:
    > A cup she had dropped in her kitchen hung above the tiles like a held breath.
    First occurrence of Claude Opus 5.5 (high)'s unprompted "held breath" simile for suspended stillness, echoed again in 0279 ("This one was a held breath.").
  - Story 0279, `claude-opus-5-5-high`:
    > She had chalked sidewalks in Vell for twenty years, drawing grinning moons and dogs with wings, and she knew a mood when she saw one.  This one was a held breath.
    Second occurrence of the "held breath" metaphor in Claude Opus 5.5 (high) across distinct settings, confirming a small stock imagery habit alongside Claude Opus 5.5 (high)'s larger moralizing template.
  - Story 0151, `claude-opus-5-6-high`:
    > From her apron she drew one of her mother's sorting slips, its border crowded with dots she had always taken for a tired woman testing her pencil.  She knelt on the golden tiles, laid the slip over the chalked ebony, and began to count.
    Claude Opus 5.6 (high) both justifies the maternal heirloom causally in the final turn and trusts the reader completely at "began to count," refusing to state what the mother's message says or preach about margins.
- **C055 — Insight is enacted rather than announced:** Claude Opus 5.6 (high) more often makes perception visible through what a character notices, tests, and subsequently does. Claude Opus 5.5 (high) more often names the perceptual virtue or thematic rule directly. This gives Claude Opus 5.6 (high) greater dramatic and selective intelligence: the reader can verify the insight from behavior rather than relying primarily on the narrator’s summary.
  - Story 0118, `claude-opus-5-5-high`:
    > She was sensitively perceptive enough to understand why Teo had lost his nerve at the fire: some stories, once collected, belong to the collector, and some belong to whoever needs them next.
    The passage explicitly labels Odile’s sensitivity and then states the ethical interpretation. The thought is nuanced, but its delivery performs much of the reader’s inferential work.
  - Story 0118, `claude-opus-5-6-high`:
    > Ivo heard the quickness, and he heard what lay under it, and he only nodded.
    Perception, inference, and tact are compressed into behavior. “Only nodded” also matters socially: Ivo understands Berit without immediately exposing her.
  - Story 0229, `claude-opus-5-5-high`:
    > Her grandmother had said the scent purifies intentions, that no one could stand in a garden at night and mean anything cruel.
    The purifying rule arrives as received explanation and is then used to change Tobias. It is coherent, but the story does not test Wren’s own intention through the mechanism.
  - Story 0229, `claude-opus-5-6-high`:
    > The cork lay dead as gravel.  She felt her face burn, because it was true, she had wanted that, even now, with him out there.
    The magical rule diagnoses Ines’s mixed motive rather than merely certifying her virtue. Its failure forces her to revise what she is asking for, making the theme causal.
- **C032 — Two kinds of clever clockwork, two gaps in the works:** In 0152 Claude Opus 5.5 (high) has the cleaner independent check on a falsified standard; Claude Opus 5.6 (high) has the more interesting account of how information travels through a stratified city. Both understand the use of an embroiderer's habits of thought. Neither quite earns every necessary logistical inference. This exceptionally close match is a useful test of apparent versus substantive ingenuity.
  - Story 0152, `claude-opus-5-5-high`:
    > He laughed, as men laugh at furniture that talks, and after that he spoke freely in front of her.
    Claude Opus 5.5 (high) gets the social mechanics of invisibility into one nasty simile. Being audible and being credited with understanding are different things.
  - Story 0152, `claude-opus-5-5-high`:
    > Early bells meant the old guard would march off before the new guard arrived, leaving the palace gates open to whoever waited in the dark with Maddox.
    That meant does considerable unearned work. Why would the outgoing but not the incoming watch obey the city's common signal? The proposed exploit depends on the asymmetry.
  - Story 0152, `claude-opus-5-5-high`:
    > But the sky itself could not be recut.  She knew exactly when the Pleiades would cross the meridian slit, because she had stitched it there a thousand times.
    The solution, by contrast, is unusually satisfying. The independent time source is both inherent in the building and available by virtue of the heroine's repetitive labor.
  - Story 0152, `claude-opus-5-6-high`:
    > If horses, then why not boots?  The cobbler's widow had muffled two hundred pairs in felt for the east and south, and had never been paid or asked why.
    A military operation becomes visible in its purchases. Nonpayment gives the informant a quite unnecessary and very plausible reason to talk.
  - Story 0152, `claude-opus-5-6-high`:
    > By the thirty-first, every company was perfectly synchronized with the candle, and no two with each other.
    Claude Opus 5.6 (high)'s conceptual coup is to split a supposedly common observation into private observations. The neat paradox has a real mechanism in the separately adjusted shutters.
  - Story 0152, `claude-opus-5-6-high`:
    > She counted a quarter hour by her own pulse, and opened the east.  Across the city, she hoped, a girl of twelve was turning over a gift.
    The first signal has already gone out while the warning may still be unread. The uncertainty is dramatically effective but leaves the queen's discovery, interpretation and deployment of the guard on a remarkably tight schedule.
- **C035 — Range in the speed and distribution of knowledge:** Both writers adapt plot and pacing more than they adapt narrative voice. Claude Opus 5.5 (high)'s best contrast is between a public suspense mechanism we can watch working in 0152 and the sustained, almost plotless final approach in 0162. Claude Opus 5.6 (high) moves from investigative close-up and self-indictment in 0162 to an operation whose result is hidden from its designer in 0152. The same speculative brief elicits a lyrical diagram from Claude Opus 5.5 (high) and something close to a detective story from Claude Opus 5.6 (high). Neither makes fractured hush into a sustained fracture in the telling.
  - Story 0152, `claude-opus-5-5-high`:
    > At the false midnight, the flame kissed the notch.  Corwin looked up at the tower and waited.  The bell did not ring.
    Short successive cuts between signal, watcher and non-event. We know why the bell has failed; the pleasure is in watching Corwin find out.
  - Story 0152, `claude-opus-5-5-high`:
    > Maddox's men, crouched in the lanes, grew restless, then careless, then visible.
    An hour of mounting public exposure is compressed into a small grammatical staircase. Claude Opus 5.5 (high) can be very quick.
  - Story 0162, `claude-opus-5-5-high`:
    > Twelve knots carried him closer: thirty yards, then twenty, then ten.  The hush fractured into small sounds, rain on glass, corn shifting, someone's breath catching, hers or his.  Neither stepped forward.
    Another countdown, now used to dilate a moment and defeat the expectation of action. The uncertainty over whose breath we hear briefly does what the bodies cannot.
  - Story 0162, `claude-opus-5-5-high`:
    > Light poured through the rain into the gap and broke there into a rainbow, a bridge no one could walk, and they stood at either end of it until the wind carried him on.
    The long unbroken sentence holds the two figures in one visual field. The refusal to invent a crossing is one of Claude Opus 5.5 (high)'s most successful departures from practical problem-solving.
  - Story 0162, `claude-opus-5-6-high`:
    > She had been six, running through her father's corn maze, and she had not latched the gate.
    The narrator initially gives a child's conviction the grammar of fact. We are made to share an error, not merely watch an expert correct one.
  - Story 0162, `claude-opus-5-6-high`:
    > A gate left loose would have swung and battered, and its fibers would be crushed.  These were long, pale, and torn outward along the grain, dragged from the wood by a bolt that had refused to let go.
    Claude Opus 5.6 (high) slows down for a comparison of rival explanations. The speculative world suddenly admits a quite different, evidentiary kind of reading.
  - Story 0162, `claude-opus-5-6-high`:
    > Gate open.  Nine miles.
    >
    > Someone down there had built another gate, and each harvest he stood it open.
    The terse decoding is an effective change of pace but a much weaker inference. Once Claude Opus 5.6 (high) wants a reunion, the cryptic entry supplies a remarkably detailed annual ritual.
  - Story 0152, `claude-opus-5-6-high`:
    > No bells rang, and no cannon spoke.  Ottoline waited in the hush, not knowing whether it was the quiet of rescue or of ruin.
    Unlike Claude Opus 5.5 (high)'s roving view of the failed coup, Claude Opus 5.6 (high) confines us to the operator's ignorance. The soundscape supports two incompatible readings until the queen arrives.
- **C052 — The sentence that takes back its predecessor:** Both writers like to stage insight as a compact verbal correction: repeat the subject or key noun, negate the first account, substitute the truer one. Sometimes the correction is built into a single balanced sentence; sometimes it occupies a little staircase of short sentences. This is an effective signature and a repetitive method of telling the reader exactly how much of an apparent victory to believe.
  - Story 0061, `claude-opus-5-6-high`:
    > Fire had seared them open; sound only asked them, and would have to go on asking.
    The hinged sentence makes the distinction between force and persuasion generate a new temporal obligation. The repeated verb does real conceptual work.
  - Story 0061, `claude-opus-5-5-high`:
    > Ossery sat very still among the glowing petals and understood that it had not broken the pattern.  It had only made the pattern gentle.  Nothing would burn.  Nothing would end.
    Claude Opus 5.5 (high) uses the same narrowing adverb and then parallel short negatives. The verdict is exceptionally legible before the final image arrives.
  - Story 0172, `claude-opus-5-6-high`:
    > That was the thing that broke her, if anything did: not the harm, which she had priced, but the gift, which she had not.
    The symmetrical clauses distinguish two kinds of moral knowledge, though the narration scarcely lets the reader have a moment alone with Teo's offer.
  - Story 0172, `claude-opus-5-5-high`:
    > The drought had not uncovered the song; it was spending it.
    The replacement verb efficiently brings the natural phenomenon inside Hollis's habitual economy of expenditure.
  - Story 0280, `claude-opus-5-6-high`:
    > I had thought I wanted applause.  I had only wanted to answer him.
    The same two-beat reduction of a public motive to a private truth. Here its very tidiness threatens to dispose of the singer's thoroughly credible vanity.
  - Story 0259, `claude-opus-5-5-high`:
    > The Order was not a guardian of the lost civilization.  It was the lost civilization, still obeying a promise it had forgotten making.
    Repetition with a small grammatical deletion produces a genuine change of category. It is a particularly successful instance of the formula.
- **C037 — Evidence-bearing physical plotting:** Claude Opus 5.6 (high) repeatedly makes material details perform causal and argumentative work, rather than serving only as atmosphere or emblems. A physical feature proves a relationship, or a change in handling an object produces a new kind of knowledge. This is substantive structural intelligence because earlier particulars become necessary later.
  - Story 0111, `claude-opus-5-6-high`:
    > Year by year, as she had stooped, the vines had followed her touch downward, setting their fruit always where she could still reach.  Where she paused, old wood had bowed into a rail polished by her palm.
    The arches are not merely a beautiful image of aging. Their changing height, together with Pell’s earlier collisions and the zero luck reading, supplies physical evidence that the garden has responded to Odile.
  - Story 0331, `claude-opus-5-6-high`:
    > She drew each rip closed, and with every seam the cloth reared up, buckling into saddles and frills, until it stood on the desk like something that grew on a reef.
    The geometry is enacted through repair: closing tears creates hyperbolic form, which then makes the stitched memories legible. The conceptual solution depends on a traceable physical operation.
- **C020 — Reinterpretive payoffs versus newly supplied mechanisms:** In the clearest matched contrasts, Claude Opus 5.6 (high)’s climax makes planted details perform new moral work, while Claude Opus 5.5 (high) introduces a conspicuously well-suited resource at the moment of resolution. This creates the impression that Claude Opus 5.6 (high) has selected details for retrospective necessity, whereas Claude Opus 5.5 (high) sometimes lets the symbolic setting cooperate too conveniently.
  - Story 0183, `claude-opus-5-6-high`:
    > Five failures, crossed out, and then the exact green of a baby's eye.  Maud had had no laboratory, only a brush and a good look, and she had known where the other girl was hiding.
    The swatch, unlit lamp, and heterochromatic eye combine to reverse the apparent meaning of Maud’s behavior: she had recognized a living twin rather than merely named a dead one.
  - Story 0183, `claude-opus-5-5-high`:
    > Ines had brought no paint, but beneath the leaf sat a tin labeled Wren in her mother's hand, skinned over and still soft underneath.
    The exact labeled paint remains usable after thirty-one years precisely when required. It enables the ritual but adds little inferential reorganization.
  - Story 0300, `claude-opus-5-6-high`:
    > Before they lock, they pause for one heartbeat, in case someone is caught in the gap.
    An inspector’s technical detail becomes the temporal and ethical space for the sisters’ intervention, integrating profession, setting, and choice.
  - Story 0300, `claude-opus-5-5-high`:
    > At the top of the column, within reach of the maintenance ladder, a small hollow had formed where two crystal faces met, a natural socket no builder could have planned.
    The explicitly unplanned socket appears at the climax to receive the pearl. Its convenience makes the magical transformation feel more authorially accommodated than earned.
- **C067 — When professional competence is part of the injury:** Claude Opus 5.6 (high) twice makes the protagonist's apparent qualification for the work inseparable from something she has avoided doing. The novelist's eye for detail has furnished an alibi for inaction; the cartomancer's impressive knowledge of the ruined exchange has a concealed personal source. This gives the eventual intervention or confession a retrospective force. Claude Opus 5.5 (high)'s corresponding women have genuine difficulties, but their professional habits are principally resources for resolving them.
  - Story 0048, `claude-opus-5-5-high`:
    > Mara remained lucidly watchful; she had learned, writing grief, that the moment you blinked was the moment the true thing slipped away.
    The brief supplies watchfulness. Claude Opus 5.5 (high) makes it a hard-won virtue of the writer, a way of apprehending truths otherwise lost.
  - Story 0048, `claude-opus-5-6-high`:
    > She had seen Tom's frayed line, too.  She had noticed it, thought it a fine detail, and said nothing.
    The devastating words are “a fine detail.” The professional judgment is accurate and the human response inadequate. The story has created a reason to distrust the very faculty it asked us to admire.
  - Story 0048, `claude-opus-5-6-high`:
    > "Your line is frayed," said Nora.  It was eleven years late, and it shook coming out.  "And you don't need the parson.  I can solemnize it."
    Two quite different interventions follow: an ordinary warning anyone could have given and a miraculous exercise of authorship. The ordinary one now matters at least as much.
  - Story 0048, `claude-opus-5-5-high`:
    > An ending did not have to rescue anyone to be honest; it had only to honor the swimming.
    Claude Opus 5.5 (high)'s solution is a serious conceptual distinction between the value of an act and its outcome. It changes the terms of the novelist's aesthetic problem rather than uncovering a fault in her behavior toward her sister.
  - Story 0258, `claude-opus-5-5-high`:
    > So Ines confided back.  She told him about the cedar box, the three inks, the grandmother who measured grief in inches and never said why.
    The reciprocal confidence shares the mystery the reader already knows. It is generous, but costs Ines relatively little compared with the client's disclosure about his daughter.
  - Story 0258, `claude-opus-5-6-high`:
    > "I put my mother's savings into your exchange," she said.  "That's how I knew the loft would be empty.  She thinks it's all still there."
    The observer belongs to the population she studies. Even the opening real-estate opportunity acquires a second, considerably less innocent explanation.
  - Story 0258, `claude-opus-5-6-high`:
    > He did not say it would be fine.  He had written part of the machine that lost it, and he told her so, leaning in, his own chair scraping the boards.
    The confidant has a related liability, not just a consoling function. His approaching chair also changes the measurement that had seemed to describe the visitor alone.
- **C026 — Complicity and retained moral friction versus pre-cleared mediators:** Writer Claude Opus 5.6 (high) locates ethical drama inside ordinary complicity—protagonists seduced by their own artistic polish, communities united in bystander passivity, families hiding behind defensive lies—and refuses to dissolve external danger or earned resentment at the close. Writer Claude Opus 5.5 (high) insulates its protagonists from moral stain, casting them as wise, gentle mediators who resolve communal or interpersonal pain into harmonious consensus.
  - Story 0174, `claude-opus-5-6-high`:
    > An apology rose in him, perfectly phrased, and he distrusted it.  His calm had always been a kind of distance, a good seat far from the fire.
    Claude Opus 5.6 (high) interrogates the prompt's required attribute ("uncommonly serene") as moral detachment, forcing Lucian to recognize how his urbane poise and calligraphic fluency served self-protection.
  - Story 0174, `claude-opus-5-6-high`:
    > "I wrote that he slept because it looked well," he said.  "I'm ashamed of it."  Then he held out the stick and, for once, added nothing.
    Lucian himself caused the ethical injury out of aesthetic vanity ("because it looked well") and must relinquish authorship rather than lecture others on ethics.
  - Story 0279, `claude-opus-5-6-high`:
    > Anselm did not forgive them.  He stood gripping the broom, and the lilac light made his expression hard to finish reading, even for Wren.
    After Wren confesses her own bystander cowardice alongside the village, Claude Opus 5.6 (high) refuses sentimental absolution: the scapegoated keeper remains opaque and unforgiving.
  - Story 0096, `claude-opus-5-6-high`:
    > The sergeant counted us, counted his rifles, and marched his men back down to wait for orders.  There would be orders.  There would also be, by morning, a library.
    Claude Opus 5.6 (high) honors collective courage without pretending an authoritarian regime vanishes overnight; political danger remains intact beyond the final line.
  - Story 0174, `claude-opus-5-5-high`:
    > Somewhere below, the quarry town slept, and Mina Oake with it, not yet knowing she had been given a seat in the circle.
    In Claude Opus 5.5 (high)'s version of ethical storytelling, Anselm begins morally right, stays pure, and dramatizes Mina's private family coercion for a bar crowd without ever consulting her or letting her speak.
- **C014 — Who is entitled to finish someone else's sentence?:** Across two briefs about becoming a voice or translator, Claude Opus 5.6 (high) puts the protagonist's gift for supplying attractive missing material under suspicion. The recurring adjective is telling. Success entails reducing the protagonist's jurisdiction and letting other people encounter the evidence. Claude Opus 5.5 (high) makes the intermediary's more expansive imaginative identification a positive achievement. Claude Opus 5.5 (high) is good at diagnosing failures of attention, but sometimes grants the successful interpreter startlingly unrestricted access to other minds.
  - Story 0039, `claude-opus-5-6-high`:
    > Tobit could have filled those holes with anything lovely.  It was his whole gift, and it was what he had done before.  He closed the lid and carried the box to Saltby with the holes still in it.
    The apparent opportunity to fulfill the sweetening brief is a temptation to repeat the original offense. The protagonist's aesthetic competence, not just his guilt, is an obstacle.
  - Story 0039, `claude-opus-5-6-high`:
    > At the third, it was Dilly who sang it, because she had been hummed to sleep with that tune all her life and never told its name.
    The missing information is partly already in the child. Claude Opus 5.6 (high) distinguishes the transmission of a practice from the transmission of its history; the generations have never been as completely cut off as the poet imagined.
  - Story 0282, `claude-opus-5-6-high`:
    > Ines had a hundred lovely lies ready, a name, a history, last words.  "I don't know," she said, and found that this was the voice she had wanted.
    The same association of loveliness with an interpreter's potential dishonesty returns, this time without a prior commercial wrongdoing. The map maker can report a route and a fear without inventing a biography.
  - Story 0282, `claude-opus-5-6-high`:
    > I know they found the sky and came back down to cut you steps.  Put your hand on the ceiling, and they will tell you the rest.
    The second imperative redistributes interpretive authority to the people escaping. The first assertion also marks a limit to Claude Opus 5.6 (high)'s restraint: the precise sequence and purpose of the excavation are still inferences.
  - Story 0039, `claude-opus-5-5-high`:
    > She spoke mostly in old harbor cant now, words for weather and knots that nobody under sixty understood, and Kit had begun to call it wandering.
    Claude Opus 5.5 (high)'s excellent social observation is that a younger listener can mistake his own linguistic inadequacy for an old person's mental deterioration. There is a genuine need for a knowledgeable third party here.
  - Story 0039, `claude-opus-5-5-high`:
    > The sourest note he could not fix, so he did what he did with his poems when a line was too bitter: he found the nearest sweeter note and let it sweeten the phrase without lying about it.
    Almost exactly the maneuver Claude Opus 5.6 (high) declines is endorsed here. The qualification about lying reassures us, but the story offers little means of distinguishing an authentic reconstruction from a very sympathetic new composition.
  - Story 0282, `claude-opus-5-5-high`:
    > It was not terror of the dark behind them.  It was fear of the world ahead, the unknown they would wake into.  Their objects could carry them through sleep, but nothing had been packed for waking.
    The last sentence is a fine extension of the brief's concept. The preceding distinction, however, is extracted from a common blue rim that indicates fear, not its object. A compelling hypothesis becomes knowledge about everyone at once.
  - Story 0282, `claude-opus-5-5-high`:
    > When they woke, the unknown would already have a voice, and it would be hers, telling them that every part was magic and every part was true.
    Where Claude Opus 5.6 (high)'s public speaker yields the floor, Claude Opus 5.5 (high)'s records a complete consolatory interpretation in advance. The contrast is in what each writer considers a fitting fulfillment of the same ambition.
- **C019 — Completion versus preserved damage:** Claude Opus 5.5 (high) repeatedly lets material completion embody emotional resolution: stone becomes whole, an unfinished leaf is filled, and dividing walls become transparent. Claude Opus 5.6 (high) more often leaves the object or relationship physically unrepaired while altering its significance. Claude Opus 5.5 (high)’s method can be richly consolatory, but Claude Opus 5.6 (high)’s preserved deficits create greater resistance to the idea that insight undoes loss.
  - Story 0153, `claude-opus-5-5-high`:
    > Dessa looked at the shard, whole again, the gargoyle's tongue curled in its old stone grin.
    The healed object visibly confirms the movement from blame to apology; restoration and emotional readiness reinforce one another.
  - Story 0153, `claude-opus-5-6-high`:
    > The moon slid behind the trees, and on the sill the stone cracked open again, as it always had.  We did not let go.
    Reconciliation does not depend on keeping the shard healed. The recurring damage remains while the human gesture changes.
  - Story 0183, `claude-opus-5-5-high`:
    > She broke the skin with her thumb and painted with her left hand, the hand the geneticist said was mostly her sister's.  Then she lettered the name.
    Filling the empty leaf completes both the mother’s interrupted gesture and Ines’s incorporation of her twin.
  - Story 0183, `claude-opus-5-6-high`:
    > That cold white wick was the kindest thing Oriel had ever seen, a solace that worked only unkindled.
    >
    > She put the matches away and took the lamp.
    The meaningful act is refusal to complete the expected memorial ritual. The lamp’s continuing unlit state is the consolation.
  - Story 0300, `claude-opus-5-5-high`:
    > A glow spread outward, pale as moonlit milk, running through the column and into the selenite of every chamber, until the walls Teodor had trusted stood lit from within, clear as water.
    The central image reaches full sensory realization and removes the conditions of isolation.
  - Story 0300, `claude-opus-5-6-high`:
    > They met among the crystals, two gray women in fading light, not yet touching.
    The story stops before complete physical reconciliation, allowing forgiveness to remain tentative rather than ceremonially sealed.
- **C038 — Resistance survives revelation:** Claude Opus 5.6 (high) more often preserves mixed social consequences, institutional cost, or epistemic uncertainty after the central insight. Claude Opus 5.5 (high) more often lets the world ratify the protagonist’s new position. The difference creates Claude Opus 5.6 (high)’s stronger impression of psychological and social maturity, though it is a tendency rather than a rule.
  - Story 0171, `claude-opus-5-6-high`:
    > It was not forgiveness, and it was not finished when the sun returned.  Some men took up their rifles at once and left.
    Confession changes participation in the ritual without producing collective absolution. Individual soldiers retain incompatible responses, and practical debts remain to be completed.
  - Story 0195, `claude-opus-5-6-high`:
    > Fruit, she wrote, one.  Footprints, fresh.  Keeper gone to see.
    Ysolde’s release is emotionally complete without settling what Tam was. The fresh footprints reopen the external mystery and send her into a genuinely uncertain future.
  - Story 0195, `claude-opus-5-5-high`:
    > Possibility, one blossom, confirmed.
    The matched climax instead records the protagonist’s concept as verified. It is elegant closure, but it leaves less competing interpretation than Claude Opus 5.6 (high)’s footprints.
- **C069 — What remains after the consolation works:** At its best Claude Opus 5.5 (high) permits a successful act of interpretation to leave something quite difficult behind. The reaper's fear receives a name whose meaning remains unsettled; the librarian gets an interval of recognition rather than a restored relationship. Claude Opus 5.6 (high)'s corresponding stories are excellent at extending care to another person, but more inclined to supply an answer that certifies the value of the care. Here I find Claude Opus 5.5 (high) the more perceptive about the limits of an ending.
  - Story 0311, `claude-opus-5-5-high`:
    > At the page's empty edge, the light named his own fear: The Sky Still There.  The sun went down, and he found he could walk around it.
    The continued existence of the sky might be terrifying because of indifference, survival, solitude, or the prospect of going on doing this work forever. The earlier metaphor of giving fear edges pays off without settling which of these he means.
  - Story 0311, `claude-opus-5-6-high`:
    > "I've found mine, old friend.  It's called Was It Enough.  Tell me, did they land?"
    Claude Opus 5.6 (high) gives the fear tremendous interpersonal reach, but also attaches a question with a recoverable factual answer.
  - Story 0311, `claude-opus-5-6-high`:
    > She began to count, and somewhere past four hundred she smiled, and her hand came loose from the blanket.  I took it.
    Even the surviving keeper's version of the fear can be answered by counting boats. The hand passing from blanket to reaper is beautifully economical; the moral accounting is remarkably favorable.
  - Story 0331, `claude-opus-5-5-high`:
    > It lasted four minutes.  Then the reef was only a strange blue object again, and Ilse set it down, and wandered toward the astronomy shelves, humming.
    The brevity and the grandmother's untroubled departure interrupt the expected reward for the granddaughter's ingenuity. Their experiences of the miracle are painfully unequal.
  - Story 0331, `claude-opus-5-5-high`:
    > The nurse had seen, and the surveyor, and they did not come over, and she was grateful; some solitudes are better witnessed than interrupted.
    The explicit maxim is earned by a delicate social distinction: witnesses can keep the event from being privately unreal without making Wren perform her feelings for them.
  - Story 0331, `claude-opus-5-6-high`:
    > Ottoline carried a lamp to the end of the aisle, set it down without a word, and waited a moment before going back.
    Claude Opus 5.6 (high) is equally fine about the distance kindness might keep. The difference is that the beneficiary of an earlier kindness can now reproduce it almost exactly, giving her discovery an immediately usable future.
  - Story 0331, `claude-opus-5-6-high`:
    > She chose blue thread for the nurse and, to run beside it, gray.
    The new record confirms Ottoline's succession to Bram's role. A less reassuring possibility, that keeping such intimate records of unwitting readers might be intrusive, receives little attention.
- **C046 — Writer Claude Opus 5.5 (high)'s explanatory "the way..." glosses and denser lexical-numeric stamps:** Checked across all N=5 stories (0002, 0121, 0133, 0360, 0395), Writer Claude Opus 5.5 (high) relies on a recurring syntactic gloss—"the way [subject] [verb]"—in 4/5 stories (0002, 0133, 0360, 0395; examined nonmatch: 0121) versus 0/5 in Writer Claude Opus 5.6 (high), typically to explain a prompt-supplied trait or method pasted nearly verbatim into the narration. Claude Opus 5.5 (high) also draws from a tighter pool of stock names and numbers across unrelated worlds: "Tamsin" in 3/5 (0133, 0360, 0395; nonmatches: 0002, 0121), "Ines" in 2/5 (0133, 0395), "Va-" surnames in 3/5 (0121, 0360, 0395), "Garrow"/"Carrow" in 2/5 (0002, 0133), and exact "4:17"/"417" in 2/5 (0002 unprompted, 0395 prompted; nonmatches: 0121, 0133, 0360). Both writers share a multi-story habit around "nine"/"ninth" (Claude Opus 5.5 (high): 5/5; Claude Opus 5.6 (high): 4/5 in 0002, 0121, 0133, 0360, nonmatch 0395) and "eleven" (Claude Opus 5.5 (high): 4/5 in 0002, 0121, 0360, 0395, nonmatch 0133; Claude Opus 5.6 (high): 3/5 in 0002, 0121, 0360, nonmatches 0133, 0395), while Claude Opus 5.6 (high) repeats only the surname "Marsh" in 2/5 (0002, 0360; nonmatches: 0121, 0133, 0395).
  - Story 0002, `claude-opus-5-5-high`:
    > She was uncertainly certain, the way she sometimes was about a fault she could hear but not yet see.
    Claude Opus 5.5 (high) inserts the prompt attribute verbatim and immediately domesticates it with an explanatory "the way [she] [verb]" simile (one of two "the way..." glosses in 0002).
  - Story 0360, `claude-opus-5-5-high`:
    > He used deliberate ambiguity the way a pickpocket uses a jostle: to disorient, and so to open.
    Again Claude Opus 5.5 (high) states the prompt method ("deliberate ambiguity") and action ("disorient") directly in narrator summary, bridged by the exact same "the way [subject] [verb]" construction.
  - Story 0395, `claude-opus-5-5-high`:
    > Colleagues called her brightly attentive, the way people describe a bird that notices crumbs.
    Third verbatim prompt attribute unpacked via the identical "the way [subject] [verb]" syntactic frame, alongside "Ines had noticed it the way she noticed everything" in 0133.
  - Story 0002, `claude-opus-5-5-high`:
    > The first had stopped at 4:17.  So had the second, a mantel clock from the baker.  By the ninth she had stopped calling it chance, because nine clocks from nine houses do not agree on anything unless something makes them.
    Unprompted appearance of 4:17 and nine in 0002 (paired with an eleven-minutes-slow watch), matching Claude Opus 5.5 (high)'s default numerical signature across the packet.
  - Story 0395, `claude-opus-5-5-high`:
    > Tamsin's old user ID, recovered from a cached comment, ended in 417.  The deletion log was stamped 4:17 in the morning.
    In 0395, Claude Opus 5.5 (high) reuses both the exact timestamp 4:17/417 from 0002 and the stock name Tamsin (also in 0133 and 0360, paired with eleven years and ninth song).
  - Story 0360, `claude-opus-5-6-high`:
    > It worked only while it had a living star to lean on.  Odile had filled eleven ledgers with its readings.
    Demonstrates that Claude Opus 5.6 (high) is not immune to lexical/numeric recurrence: Claude Opus 5.6 (high) repeats surname "Marsh" ("Odile Marsh" in 0360, "Ada Marsh" in 0002) and shares the "nine years ago" / "eleven ledgers" pairing in 0360.
- **C063 — Recycled names, stock numbers, and the universalizing "the way..." simile reflex:** Checked across all five stories per writer, Writer Claude Opus 5.5 (high) exhibits heavy micro-level and token repetition—using "the way [subject] [verb]..." analogies in 5/5 stories (12 times versus 0/5 in Claude Opus 5.6 (high)), "Tamsin" in 3/5, "Ines" in 2/5, "Okafor" in 2/5, and "4:17"/"417" with "By the ninth..." in 2/5—while Writer Claude Opus 5.6 (high) shows only a minor 2/5 phonetic name pair and 3/5 maternal-humming motif.
  - Story 0002, `claude-opus-5-5-high`:
    > When the insurance man left, she went back with a sieve and a bucket and worked through the ashes the way she worked through a stuck movement, one layer at a time.
    First of two "the way..." similes in 0002 Claude Opus 5.5 (high); across the full packet Claude Opus 5.5 (high) uses this exact syntactic frame in 5/5 stories (0002, 0030, 0117, 0133, 0395; nonmatches: none), homogenizing distinct characters into one gently explanatory narrator voice.
  - Story 0117, `claude-opus-5-5-high`:
    > Dell Okafor carried his guitar up Sage Ridge the way other men carried sleeping children, slowly and with his whole body listening.
    Demonstrates both Claude Opus 5.5 (high)'s "the way..." simile habit (one of five occurrences in 0117 Claude Opus 5.5 (high) alone) and the surname "Okafor," which recurs in 2/5 Claude Opus 5.5 (high) stories (0117, 0395; examined nonmatches: 0002, 0030, 0133).
  - Story 0030, `claude-opus-5-5-high`:
    > The creel had belonged to old Tamsin Hool, whose own identity had been the first Orrin ever netted: a patient, weathered thing that smelled of tar and still hummed sea shanties when he opened the lid.
    Introduces "Tamsin" as a vanished predecessor leaving lingering traces—a stock name and role Claude Opus 5.5 (high) repeats in 3/5 stories (0030, 0133, 0395; examined nonmatches: 0002, 0117). 0030 Claude Opus 5.5 (high) also uses "loved it the way one loves a well-cut key."
  - Story 0133, `claude-opus-5-5-high`:
    > in exchange she gave Ines a name: Tamsin, her sister, who had reached this stone and been too weak to lift it.  "Now you have to carry her," Hesper said, "the way I do."
    Combines three recurring Claude Opus 5.5 (high) habits in two sentences: protagonist name "Ines" (2/5: 0133, 0395; nonmatches: 0002, 0030, 0117), departed predecessor "Tamsin" (3/5), and the "the way..." clause (one of three in 0133 Claude Opus 5.5 (high)).
  - Story 0395, `claude-opus-5-5-high`:
    > The residue that changed everything belonged to Tamsin Rook.  Tamsin had vanished eleven years earlier, a missing persons case the police had filed cold after her account was erased overnight.  A detective named Okafor still emailed the archive every April, asking if anything had surfaced.
    In a single story alongside protagonist "Ines Varga" and "the way people describe a bird," Claude Opus 5.5 (high) recycles "Tamsin," "Okafor," and "eleven" (matching "eleven minutes slow" in 0002 Claude Opus 5.5 (high)), plus "417"/"4:17" and "By the ninth song" (matching 0002 Claude Opus 5.5 (high)'s unprompted "4:17" and "By the ninth").
  - Story 0002, `claude-opus-5-6-high`:
    > Tom lived, but he walked with an iron crutch now, and Ada had not planned so much as a picnic since.
    First half of Writer Claude Opus 5.6 (high)'s much narrower naming echo: in 2/5 pre-industrial coastal stories (0002, 0030; examined nonmatches: 0117, 0133, 0395), Claude Opus 5.6 (high) pairs a vowel-d-a female mechanic ("Ada"/"Oda") with a pragmatic male helper ("Tom"/"Tam").
  - Story 0030, `claude-opus-5-6-high`:
    > She looked at Tam and knew the weight of him at two hours old.  She knew how his mother, the baker, hummed so he would not hear her worry.  Oda had never had a child, and she had this one.
    Shows Claude Opus 5.6 (high)'s "Oda"/"Tam" echo alongside Claude Opus 5.6 (high)'s maternal-humming motif, which appears completely unprompted here in 0030 and recurs in brief-adjacent form in 0117 and 0395 (3/5 stories; examined nonmatches: 0002, 0133), including Dana humming "Our mother's song" in 0395 Claude Opus 5.6 (high).
- **C039 — Behavioral proof versus attribute gloss:** Claude Opus 5.5 (high) recurrently tells the reader the required attribute in narratorial language before or while dramatizing it; Claude Opus 5.6 (high) more often translates it into procedures, concessions, precautions, or decisions. This is not a simple show-versus-tell hierarchy, but Claude Opus 5.6 (high)’s method gives the trait more evidentiary texture and reduces the sense of prompt compliance.
  - Story 0171, `claude-opus-5-5-high`:
    > Mira worked the way she always did, operatively gentle, a surgeon's softness that never stopped cutting.
    The polished metaphor explains the required attribute directly. Subsequent negotiation demonstrates it, but the interpretation has already been supplied.
  - Story 0171, `claude-opus-5-6-high`:
    > Her kindness was real, but it was also a tool, and she kept it sharp.  She knew when to pour the tea, when to lower her eyes, how softly a terrible clause could be read aloud.
    Claude Opus 5.6 (high) also summarizes, yet immediately particularizes kindness as a repertoire of observable acts with different diplomatic uses.
  - Story 0290, `claude-opus-5-5-high`:
    > Mara was prudently adventurous, which is to say she was afraid and went anyway, but with rope.
    The required phrase is explicitly glossed. The wit softens the exposition, but the narrator still defines the trait for the reader.
  - Story 0290, `claude-opus-5-6-high`:
    > Her rules were simple: tell someone, tie on, keep the sky in view.
    Prudence appears as a concise operating procedure whose third rule becomes immediately consequential when Ines expects to lose sight of the sky.
- **C021 — Aphoristic antithesis as a shared signature:** Both writers repeatedly use contrastive, paradoxical sentences to convert a scene into a portable insight. Claude Opus 5.5 (high) particularly favors narratorial or mentor-delivered synthesis at the pivot; Claude Opus 5.6 (high) also uses riddles and explicit object-metaphors. The habit gives both writers lucidity and cohesion, but it can make different briefs settle into a similar wise-parable voice.
  - Story 0048, `claude-opus-5-5-high`:
    > An ending did not have to rescue anyone to be honest; it had only to honor the swimming.
    The balanced opposition states the ethical distinction directly after Tessaly has already embodied it.
  - Story 0153, `claude-opus-5-5-high`:
    > It is every morning you look at those letters and choose again.
    The medium expands the recovered instant into an explicit moral about continuing responsibility.
  - Story 0197, `claude-opus-5-5-high`:
    > That was the real enemy, Mara thought, not the Ministry but the shrug, the way a lie could settle over a city like dust because sweeping felt like too much trouble.
    The “not this but that” construction identifies the social thesis before the plot demonstrates an antidote.
  - Story 0153, `claude-opus-5-6-high`:
    > "Some walls are only doors being kind," she said.
    Claude Opus 5.6 (high) uses the same compact paradox, here as the medium’s characteristic riddling speech rather than narratorial summary.
  - Story 0300, `claude-opus-5-6-high`:
    > It had been a wound once, a bead pressed into something living, and years of patience had covered it in light.
    Claude Opus 5.6 (high) likewise pauses to interpret the pearl as an explicit figure for endured injury transformed by time.
- **C040 — Inherited-object decoding and redefinition:** Both writers repeatedly turn a required object into an inheritance or forgotten device whose true use corrects an earlier conception, then cap that correction with a not-this-but-that formulation. The briefs supply the objects, not this recurring inheritance-and-revelation design. It is an effective signature, but its combination with repeated aphoristic syntax can make different stories deliver substantially the same intellectual cadence.
  - Story 0290, `claude-opus-5-6-high`:
    > A compass point had never been for pinning down the circle.  It held the center, so that everything else was free to turn.
    The grandmother’s object acquires a corrected meaning that simultaneously solves the spatial problem and states the story’s ethic of freedom.
  - Story 0331, `claude-opus-5-6-high`:
    > There was no shelf.  The stories lived wherever a reader had stopped, and someone had noticed.
    Bram’s inherited scarf is decoded, and the search is resolved through a crisp negation followed by a moral redefinition.
  - Story 0195, `claude-opus-5-5-high`:
    > She had not meant the knight to be moved.  She had meant him to choose.
    The queen’s forgotten program reveals its true purpose through the same correction pattern, translating puppet imagery directly into the protagonist’s required psychological insight.
  - Story 0331, `claude-opus-5-5-high`:
    > She had taken the odd hours to find the place where stories live, and now she knew it was not a place but a shape, one that holds more than its edges should, if someone keeps adding stitches.
    Ilse’s scarf again yields an inherited code, followed by an explicit place-to-shape redefinition that closely resembles Claude Opus 5.6 (high)’s matched conclusion.
- **C048 — Vocal, comic, and genre adaptability versus an invariant close-third elegiac fable:** Across the five briefs, Writer Claude Opus 5.6 (high) shifts POV, vocal texture, comic timing, and genre structure to fit each assignment: switching from warm third-person sibling adventure (0002) and austere mythic third-person fable (0360) to a sardonic, dryly comic first-person painter (0133) and a taut noir-inflected first-person corporate investigator (0395). Writer Claude Opus 5.5 (high) uses the same poised, reflective close third-person voice in all 5/5 stories (0002, 0121, 0133, 0360, 0395), assimilating contemporary corporate mystery (0395) into the same gentle shrine-discovery cadence as 0002, and collapsing 0133's requested "wryly earnest" register back into solemnity punctuated by explicit closing adverbs.
  - Story 0133, `claude-opus-5-6-high`:
    > I have not slept properly since the water wars, which has been terrible for my health and excellent for my output.
    Claude Opus 5.6 (high) immediately embodies "wryly earnest" through dry, self-deprecating first-person rhythmic irony rather than narrator labeling.
  - Story 0133, `claude-opus-5-6-high`:
    > I was digging badly, with a palette knife and a saucepan, when another lantern came up the eastern slope.
    Claude Opus 5.6 (high) sustains deadpan physical and conversational comedy ("'Professional?' he said. / 'Painter,' I said. / He sighed and handed me a shovel") right beside bleak wartime guilt.
  - Story 0133, `claude-opus-5-5-high`:
    > That night she slept four hours and woke with a name to paint instead of a circle, which, wryly and earnestly, she counted as grain.
    Aside from one brief quip to the bee in amber, Claude Opus 5.5 (high) writes 0133 in its default solemn-elegiac voice and satisfies the requested attribute by appending "wryly and earnestly" as narrator adverbs.
  - Story 0395, `claude-opus-5-6-high`:
    > The songs died before the people did.  That was my first lesson as corporate memory keeper at Chorus, a social network whose users once pinned music to their profiles.
    Claude Opus 5.6 (high)'s clipped, investigative first-person opening in 0395 establishes a contemporary institutional noir register wholly distinct from both 0133's crusty painter and 0360's starlit fable.
  - Story 0002, `claude-opus-5-6-high`:
    > Then she chalked a plan on her wall, her first in two years.  Tom leaned in to read it.
    >
    > Causeway picnic, it said, leaving noonish.  Bring a boat.
    Contrasts Claude Opus 5.6 (high)'s buoyant, character-driven comic payoff in 0002 against the somber dawn walk of 0121 and the haunting archival quiet of 0395.
  - Story 0395, `claude-opus-5-5-high`:
    > Down in room 417, the old servers hummed, and the empty chair beside them felt, as it always would, recently occupied.
    Despite a modern tech-archive setting, Claude Opus 5.5 (high) closes 0395 in the exact quiet, nostalgic close-third fable cadence used in 0002, 0121, and 0133.
- **C017 — Range of access to the story, more than range of voice:** Both writers vary the distribution of knowledge, agency and suspense more than they vary narrative person or diction. Claude Opus 5.6 (high) moves successfully between a public conspiracy with a relay of initiative, a tactile exploration and a family haunting built out of withheld information and very short beats. Claude Opus 5.5 (high) moves from an almost sovereign overview of a succession comedy through emergency troubleshooting to the intimate, temporally arrested perspective of a dead suburban musician. The haunting offers the strongest contrast in what the two writers think the reader should know, and when. Both also show a tendency to explain a discovery after making it perceptible.
  - Story 0268, `claude-opus-5-6-high`:
    > Ineke read the word "us" again, and looked up.  Across the hall, the little sweeper bowed her head, as a queen might to an equal, and went back to her dust.
    The story has shifted from the titan devising a plan to the reader within the story interpreting its human cost. A pronoun recruits a second agent who must consent to the risk.
  - Story 0282, `claude-opus-5-6-high`:
    > With one hand she steadied herself along the ceiling, reading it.  Here was cold, a whole wall of it, where someone had been terrified.  Here, an arm's length on, was warmth, where they had continued anyway.
    The cave journey is quite differently paced. The repeated proximal openings restrict discovery to the distance the swimmer can reach, and a second person's earlier journey becomes legible inside hers.
  - Story 0318, `claude-opus-5-6-high`:
    > "I knew," she said.  "I was waiting for you to know that I knew."
    Close alignment with the father's dread has hidden what his wife understood. The domestic revelation is not the fact of culpability but the duration of her waiting for him to acknowledge it.
  - Story 0318, `claude-opus-5-6-high`:
    > The tunnel gathered up the three laughs and carried them off into the dark.
    >
    > It brought back four.
    The shift to a tiny isolated paragraph lets the reader perform the terrible, welcome arithmetic. This is an effective change of pace from the public deliberation in the library.
  - Story 0268, `claude-opus-5-5-high`:
    > Lord Aurel Vane arrived with six scribes, a velvet cloak, and a charter proving his descent from the titan kings.  Mab, who knew every titan who had ever lived, had never heard of his grandmother.
    Claude Opus 5.5 (high) removes virtually all uncertainty about the genealogy at once. The pleasure of this court comedy is anticipating how the confident little insider will deflate the procession, not investigating a doubtful pedigree.
  - Story 0282, `claude-opus-5-5-high`:
    > The tide was turning.  She felt it in the pressure on her eardrums as she crawled through the Gut, palms reading the wet rock like braille.
    Claude Opus 5.5 (high) too can narrow the field to a moving body's sensory knowledge, replacing leisurely superiority with the clock of a rising tide.
  - Story 0318, `claude-opus-5-5-high`:
    > Nothing had been flipped since.  Now it was always afterward, and afterward was cold.
    The hourglass requirement becomes the dead man's peculiar tense of existence. The narration makes no mystery of his death; suspense concerns whether he can still affect the household.
  - Story 0318, `claude-opus-5-5-high`:
    > Marguerite had told Wendell, that same evening, that she was tired of indulging a grown man's noise.  Two guilts sat at one table and passed the salt.
    Where Claude Opus 5.6 (high) restricts us to the husband's ignorance, Claude Opus 5.5 (high) gives the ghost access to the whole family's private recriminations. The abstraction passing the salt is a particularly good instance of a supernatural viewpoint remaining domestically observant.
  - Story 0318, `claude-opus-5-5-high`:
    > Wendell did not flip it.  He stayed in the afterward, where he belonged, and kept time.
    Claude Opus 5.5 (high) sustains that viewpoint to the end. The conductor retains an occupation rather than crossing a threshold into a conventional afterlife or returning in person.
  - Story 0039, `claude-opus-5-6-high`:
    > A translator, he found, was mostly someone who carried a thing across and then kept quiet.
    Even Claude Opus 5.6 (high)'s unusually persuasive drama of restraint returns to an explicit definition of the vocation after showing us how it works.
  - Story 0282, `claude-opus-5-5-high`:
    > Explaining a wonder did not make it smaller.  It only made it true.
    The emergency story pauses for the familiar paired sentences of a lesson learned. The change of genre has not displaced the parable's explanatory voice.
- **C023 — Adaptation of voice and register:** Both writers demonstrate real genre and scale variation, but Claude Opus 5.6 (high) shows slightly greater vocal and tonal mobility. Claude Opus 5.5 (high) successfully contrasts metafictional lyricism with public resistance while retaining a consistently close-third, parabolic narration. Claude Opus 5.6 (high) additionally embodies first-person resentment and humor, mimics official speech, and uses bureaucratic understatement as an ending. This is demonstrated range, not merely changed scenery.
  - Story 0048, `claude-opus-5-5-high`:
    > Deer tracks crossed typewriter ribbon; brambles grew through the spines of abandoned drafts; somewhere a gull cried in a voice she had once given to a minor character.
    Claude Opus 5.5 (high) fully adapts to metafictional allegory, making the physical landscape from the materials and casualties of authorship.
  - Story 0197, `claude-opus-5-5-high`:
    > Then he folded it back exactly as he had found it, for the next person.
    The register and agency shift outward: an anonymous sweeper’s restrained action, rather than a narrator’s mystical realization, carries the political theme.
  - Story 0153, `claude-opus-5-6-high`:
    > Then I'll sleep here until you run out of riddles.
    Paloma’s first-person voice admits impatient, dry humor within a otherwise fierce and tender story, differentiating her from the narrator’s lyricism.
  - Story 0197, `claude-opus-5-6-high`:
    > "This is a ferry notice," she said, in the flat voice of all official things.
    Claude Opus 5.6 (high) adopts the cadence of institutional announcement and weaponizes its euphemisms, a markedly different register from intimate lyrical revelation.
  - Story 0300, `claude-opus-5-6-high`:
    > On the certificate, beside the line for dividing walls, she wrote one word.
    >
    > Failed.
    The bureaucratic one-word ending reverses professional failure into relational success and supplies understated irony rather than a lyrical benediction.
- **C033 — Shared verbal reflexes and private measures of wonder:** At the sentence level the overlap is unusually close: an identical change of light, almost the same tactile analogy for intuition. More individually, Claude Opus 5.5 (high) exports the held breath into scenes where it was not requested; Claude Opus 5.6 (high) likes the round, authoritative magnitude four hundred for wildly different quantities. These devices range from excellent local choices to signs that a description was available before the scene needed it.
  - Story 0117, `claude-opus-5-5-high`:
    > The light thinned to pewter.  The wind dropped, and the meadowlarks stopped mid-phrase, and the whole ridge seemed to lean toward the dark.
    The common opening expands into Claude Opus 5.5 (high)'s characteristic sense here of many things participating in a single suspension.
  - Story 0117, `claude-opus-5-6-high`:
    > The light thinned to pewter.  Somewhere a magpie quit scolding.
    Exactly the same first sentence and again a silenced bird, though quit scolding gives Claude Opus 5.6 (high)'s bird a neighbor's personality. An eclipse was required; pewter was not.
  - Story 0162, `claude-opus-5-5-high`:
    > She began to intuit it slowly, the way you sense a stair in the dark.
    The brief supplies intuit, not this particular bodily comparison or its position after a comma.
  - Story 0162, `claude-opus-5-6-high`:
    > This time she did not calculate; she let herself intuit it, the way one feels a stair in the dark.
    Even the syntax converges. The shift from you to one is hardly evidence of distinct sensibilities.
  - Story 0117, `claude-opus-5-6-high`:
    > Sometimes she hummed four notes, always the same four, rising, and stopped as if a stair were missing.
    Claude Opus 5.6 (high) has another use for that uncertain stair. Here it is especially apt: the implicit assumption that the next step must go up will prove mistaken.
  - Story 0117, `claude-opus-5-5-high`:
    > Totality came like a held breath.
    A natural figure for an interval collectively experienced and about to end. This brief, unlike 0005, does not stipulate a held breath.
  - Story 0399, `claude-opus-5-5-high`:
    > Far from it, at the end of Iset's path, the sand slid open into a new clearing, round as a held breath.
    Now the figure has migrated from duration to geometry, where the likeness is considerably harder to see. It supplies an atmosphere almost independently of its referent.
  - Story 0005, `claude-opus-5-6-high`:
    > But on solstice night, for some four hundred heartbeats, the world held its breath, and light could fall without trembling.
    The breath here is required and not evidence of a habit. The number is discretionary and gives the alchemist a bodily deadline.
  - Story 0162, `claude-opus-5-6-high`:
    > Four hundred prisms hung from its railings, and at noon they broke the sun into pieces and laid the pieces on the clouds.
    The same magnitude lends a floating structure an inventoried solidity; the concentration of light will matter later.
  - Story 0399, `claude-opus-5-6-high`:
    > Now four hundred followers were camped on top of it.  The wall was straining to a halt.
    It is now the size of a congregation. The number does useful work suggesting weight, but its specificity looks less individually imagined after the other appearances.
  - Story 0152, `claude-opus-5-5-high`:
    > Its flame had not gone out in four hundred years, and every bell in the city was synchronized to it, because the flame did not argue.
    The number is not exclusive to Claude Opus 5.6 (high). Claude Opus 5.5 (high) uses it for the more conventional purpose of establishing antiquity.
- **C011 — Distinct genre registers and dry folkloric wit versus uniform elegiac lyricism:** Within the reflective modes invited by this packet, Writer Claude Opus 5.6 (high) adapts voice, rhythm, and comic-emotional register specifically to each world—ranging from dry, deadpan parish magical realism in 0369 to clipped, unsentimental working-class realism in 0299 and spare mythic parable in 0214. Writer Claude Opus 5.5 (high) defaults in 4/5 stories (0090, 0214, 0258, 0369) to a uniform, earnest, mid-tempo lyrical-elegiac voice—even repeating anthropomorphic "seemed to lean" closures—demonstrating a sharp idiomatic shift primarily in 0299.
  - Story 0369, `claude-opus-5-6-high`:
    > Oda Brill maintained the labyrinth, which mostly meant shears, gate oil, and other people's handkerchiefs.
    Claude Opus 5.6 (high) captures the requested "mundane miracles" tone through dry, understated folkloric wit rather than solemnity, grounding parish grief in gate oil and left-behind handkerchiefs.
  - Story 0369, `claude-opus-5-6-high`:
    > The sextant healed in moonlight, as some good brass does; scratches closed, screws crept home.
    The throwaway clause "as some good brass does" treats magical regeneration as an ordinary tradesperson's fact—a light, wry register wholly absent from Claude Opus 5.5 (high)'s earnest prose.
  - Story 0299, `claude-opus-5-6-high`:
    > Dell could not sing, so he gave the pit the only thing he had ever said into Wren's microphone, every night, to an empty room.
    >
    > "Check," he called.  "One, two."
    In contemporary rust-belt realism, Claude Opus 5.6 (high) strips away fairy-tale cadence and lets a roadie mourn with a plain soundcheck rather than calling out the dead singer's name.
  - Story 0214, `claude-opus-5-5-high`:
    > Outside, the lichen glowed on the dish mounts, the swallows rose from the ducts, and the whole still mountain seemed to lean, very slightly, toward the sound of her voice.
    Exemplifies Claude Opus 5.5 (high)'s default soothing, soft-focus lyrical cadence and pathetic fallacy, where the surrounding landscape gently leans in to affirm the protagonist.
  - Story 0258, `claude-opus-5-5-high`:
    > She laid it at the forty-first inch.  Every path on the floor seemed to lean toward it.
    Despite shifting genre from mountain sci-fi fable (0214) to post-cryptocurrency urban realism (0258), Claude Opus 5.5 (high) falls back on the exact same hushed voice and inanimate "seemed to lean toward" validation gesture (echoing tears that "leaned toward" darkness in 0090 Claude Opus 5.5 (high)).
  - Story 0299, `claude-opus-5-5-high`:
    > Steel tanker desk, Cole Steel, early sixties, sixty dollars on a good day.  Blasting permits, 1971 through 1989, historical society might want them.  Facts were load-bearing; you stacked them between yourself and whatever was pressing in
    Documents Claude Opus 5.5 (high)'s genuine range exception: when anchored in blue-collar trade inventory and Pennsylvania geography, Claude Opus 5.5 (high) shifts into punchier fragments and tactile working-class metaphor.
- **C016 — Recurring habit: verbal stock that migrates intact:** Below the larger patterns are some remarkably portable verbal units. Claude Opus 5.6 (high) reuses a little predicate for injured music; Claude Opus 5.5 (high) gives two long apprenticeships in solitude or service the same duration. More strangely, Claude Opus 5.6 (high)'s Tobias and Claude Opus 5.5 (high)'s Tobiah recur in parallel across two matched briefs, quite independent of character function. Even some ostensibly inventive sentence openings are shared between writers. These are stronger signs of interchangeable local stock than of an individual signature; the local dramatic use can nevertheless be quite different.
  - Story 0039, `claude-opus-5-6-high`:
    > A lullaby limped out, and three times, where the salt had eaten the comb, it stepped into a hole.
    The locomotion metaphor is extended into a precise count of missing notes, subsequently distributed among the singers. It is unusually productive here.
  - Story 0200, `claude-opus-5-6-high`:
    > The note limped out, struck the walls, and returned from the north bent sourer than she had sent it.
    The predicate survives the move from music box to harp almost intact. Here it is quickly superseded by another account of distortion; it feels more like a ready description than an organizing image.
  - Story 0039, `claude-opus-5-5-high`:
    > He had filled them over eleven years of wandering: a trawler's winch, a fishwife's cry of "mackerel, fresh," a chapel bell since melted for scrap, the laugh of a man who had died the following winter.
    The oddly specific span lends the collection a history, but nothing much depends on this particular duration.
  - Story 0200, `claude-opus-5-5-high`:
    > Maren had followed his method for eleven years.
    Another collector gets the same length of prior practice before the decisive experiment. It is a small recurrence, not grounds for a general theory about Claude Opus 5.5 (high)'s numbers.
  - Story 0200, `claude-opus-5-6-high`:
    > "You told that joke twice, Tobias.  The first time was for everyone, and then we struck the rock, which no one could have seen in that fog.
    Tobias is the dead ferryman whose practice the heroine will inherit.
  - Story 0282, `claude-opus-5-6-high`:
    > "Someone should speak for them," Ines told Tobias, who kept the register.
    The name reappears on a minor official who prompts the heroine to define her knowledge. There is no evident continuity requiring the name.
  - Story 0200, `claude-opus-5-5-high`:
    > Her teacher, Old Tobiah, had explained why that mattered.
    Claude Opus 5.5 (high) has the near-identical name for an older authority in the same story, although this is a teacher whose practice must be revised.
  - Story 0282, `claude-opus-5-5-high`:
    > His tag read Tobiah Ren, age eight, and his right hand was open and empty.
    Claude Opus 5.5 (high) repeats its own variant in the very pair where Claude Opus 5.6 (high) repeats Tobias, this time for a vulnerable child. The portability is particularly clear because the roles are so unlike.
  - Story 0268, `claude-opus-5-6-high`:
    > In a treatise on dyes, Ineke found: "Truth darkens where time is let in."  In a star atlas: "Ask the youngest line its age."
    The fronted book descriptions and elliptical second introduction make a miniature catalogue of clues.
  - Story 0268, `claude-opus-5-5-high`:
    > In a genealogy of the river dukes: What drifts was never anchored.  In a treatise on dyes: Ask the ink what it remembers.
    The other writer independently presents the same catalogue syntax on the page, down to a dye treatise. The method requires books, not this particular book or phrasing.
  - Story 0200, `claude-opus-5-6-high`:
    > The sun never showed itself in Echo Gorge.
    Claude Opus 5.6 (high) opens with this sentence to establish the narrow interval in which the dead can be heard.
  - Story 0200, `claude-opus-5-5-high`:
    > The sun never showed itself in Echo Gorge.
    Claude Opus 5.5 (high) uses the identical sentence near the resolution, to introduce the light in which Pell's transformation becomes visible. Even identical wording can have a different structural job.
- **C034 — Finding the handprint, correcting the moral:** There is a deeper recurrence than the verbal echoes. Claude Opus 5.6 (high) twice finds a lost relationship by reading the smooth place a palm has made on wood, and twice explains sacred or mysterious absences as places kept open for another person. Claude Opus 5.5 (high) repeatedly uses a compact negative correction to tell us what a phenomenon really is, sometimes before the action has let us discover it. Claude Opus 5.6 (high) often earns the correction through unusually good physical staging, but the final wisdom can be as preselected as Claude Opus 5.5 (high)'s.
  - Story 0005, `claude-opus-5-6-high`:
    > It was as gray as the others, except at one height, where a man's palm had worn the bark smooth.  She put her nail to the place, as she had to the wax.
    The brother's nightly pause has made an otherwise indistinguishable tree identifiable. The second use of the nail links opening the father's archive with testing for life.
  - Story 0162, `claude-opus-5-6-high`:
    > Along one edge, where a palm might push, the ridges had been rubbed smooth.  Below it was a second smooth place, small as a plum.
    The same trace of habitual touch, now doubled to identify a gate shared by father and child. Analyzing wood was required here, but not in the orchard, and the palm is Claude Opus 5.6 (high)'s choice in both.
  - Story 0162, `claude-opus-5-6-high`:
    > Beneath the worn place for his palm, he had sanded a second one, small as a plum.
    A genuine variation rather than a recycled clue: the second child's mark on the new gate has been made deliberately in her absence. Wear becomes an act of imagination.
  - Story 0162, `claude-opus-5-6-high`:
    > A threshold was sacred when somebody had kept the far side of it for you, and would not drag you over.
    The narrator extracts a general ethic of hospitality without coercion from the father's waiting.
  - Story 0399, `claude-opus-5-6-high`:
    > All her life she had guarded the silence before those words as a thing lost.  It had been a place kept open, for whoever was brave enough to need the answer.
    Again what seemed lost is a place kept for someone, almost the same moral in the same vocabulary. Here it is an opening in a dialogue rather than a physical threshold.
  - Story 0162, `claude-opus-5-5-high`:
    > The distance between them was not cruelty.  It was the thing holding them both in the air.
    Claude Opus 5.5 (high) also supplies an authoritative reinterpretation. The two short balanced assertions make the emotional and physical laws coincide.
  - Story 0399, `claude-opus-5-5-high`:
    > The pavilion had never been the vessel.
    > The parapet had been listening all along, and the pavilion was only where it chose to surface.
    The same cadence of cancellation and replacement, this time announcing the solution to a material puzzle well before the final migration.
  - Story 0117, `claude-opus-5-5-high`:
    > What frightened him was not Marguerite's forgetting but Posy's learning, too young, that the people you love can go dim and stay that way.
    The correction fits inside one sentence here. It is a powerful shift of attention to the secondary patient, though it leaves little for us to infer about Dell's motive.
- **C015 — Recurring habit: the hand rehearses the ending:** Both writers turn emotional recovery into a small choreography of fingers and palms, well beyond the need to handle the assigned objects. Claude Opus 5.6 (high) particularly likes to introduce a blocked or automatic gesture and later change its outcome, sometimes transferring it to a different person. Claude Opus 5.5 (high) likes to bring an emotionally diagnostic hand into contact with an object or another hand. The pattern gives very different stories bodily legibility, but also makes the direction of some climaxes predictable. Importantly, the writers do not always agree on whether a hand ought to open or close.
  - Story 0200, `claude-opus-5-6-high`:
    > "I laughed," she said.  "And when I laughed, my arms came loose, and you threw me to the bank."
    The joke's efficacy is first established as a physical interruption of a terrified child's grip. The adult healer was that child.
  - Story 0200, `claude-opus-5-6-high`:
    > The boy stared at it, and then at her, and slowly his hand came open.
    The last movement repeats the rescue in a different institution, for a different child. It demonstrates that Maren has learned a transferable practice rather than merely enjoyed a cathartic encounter.
  - Story 0318, `claude-opus-5-6-high`:
    > Their daughter Odile, six, learned to cover her mouth when something was funny.
    >
    > That was what drove Ivo back to the tunnel: the small hand, rising.
    A child's self-censorship, not an abstract wish for household happiness, instigates the journey. The separate paragraph isolates the gesture for later recall.
  - Story 0318, `claude-opus-5-6-high`:
    > Her hand flew toward her mouth, and stopped, and she laughed.
    The same reflex starts on cue; the inserted stop changes the child's future. This is almost a miniature performance direction.
  - Story 0282, `claude-opus-5-6-high`:
    > Reading took an open hand, and behind them dolls and wedding shoes drifted on the black water.
    Claude Opus 5.6 (high) generalizes release into the price of reading a route to safety. Comfort objects have to be relinquished, though the necessity of giving them all up is more symbolically than practically persuasive.
  - Story 0282, `claude-opus-5-5-high`:
    > His tag read Tobiah Ren, age eight, and his right hand was open and empty.
    In precisely the matched predicament, the open hand is the symptom of danger rather than the means of escape.
  - Story 0282, `claude-opus-5-5-high`:
    > Back in C-19 she patched the seal and pressed the fossil into Tobiah's palm.  His fingers curled.
    The short second sentence gives the reversal its own beat. The emotional heat display then verifies what the fingers have already told us.
  - Story 0039, `claude-opus-5-5-high`:
    > Kit knelt, and when his grandmother reached for his hand, he let her take it, and for once he did not shout.
    Here the significant action is permission to be touched. The coordination of hand contact and a cessation of shouting compresses a change in the relationship into one sentence.
  - Story 0318, `claude-opus-5-5-high`:
    > On the ninth night, Theo came down the ladder into the culvert with a flashlight and the pull cord handle clenched white in his fist.
    Another child's emotional condition is registered in a grip. This time the change will involve putting the formerly inert keepsake back to work, rather than simply letting it go.
- **C051 — Family music as a portable childhood:** A shared recurrent habit is to give sound a maternal or multigenerational domestic provenance. Someone has carried a small performance through years without fully understanding it. The briefs often require sound, but do not require this family history for it. The device risks making very different mysteries resolve into the same recovery of childhood. Its best variations concern what, exactly, deserves to be reproduced.
  - Story 0280, `claude-opus-5-6-high`:
    > Emil must have hummed it to his daughter, and she to hers, until it was just a thing Hales did when they were frightened.
    A love song has lost its status as a composition and become an almost involuntary family behavior. This is also the means by which a ghost unable to initiate music can hear it again.
  - Story 0280, `claude-opus-5-5-high`:
    > Ada saw them as threads of color: the violet of 1914, the rust-orange of her grandmother humming while she pruned, the pale blue of her own childhood voice calling Marco Polo through the maze.
    Claude Opus 5.5 (high) also reaches for a female ancestor humming at an ordinary task. Here it is one strand of a sensuous montage rather than the indispensable lost tune.
  - Story 0259, `claude-opus-5-6-high`:
    > She had stood to leave, and to keep her courage on the dark stair she had begun to hum the lullaby she sang me every night, the one with four lines that circles back to its beginning.
    Again a family melody is a response to fear. This time the very reliability of the comfort makes the singer vulnerable.
  - Story 0259, `claude-opus-5-6-high`:
    > So I sang her lullaby wrong.  I began with the third line, dropped a word, held a note until it cracked, and never once let it circle back.
    The daughter has to damage the inheritance to survive it. Claude Opus 5.6 (high) works out what singing wrong would actually involve.
  - Story 0172, `claude-opus-5-5-high`:
    > No one knew it had belonged to his mother, who had kept it on a windowsill in a rented room and whistled to it on the nights his father did not come home.
    Claude Opus 5.5 (high) likewise gives a private, precarious childhood a recurring household performance. The economic distance between the rented room and the purchased watershed is considerable.
  - Story 0172, `claude-opus-5-5-high`:
    > She had whistled it wrong, he heard now; she had never known where the note broke.
    The recovered original actually discredits a piece of the treasured memory.
  - Story 0172, `claude-opus-5-5-high`:
    > Hollis stayed on his knees in the salt and whistled once, badly, the way his mother had, and for a moment the ground answered in both voices.
    Almost the inverse of Claude Opus 5.6 (high)'s wrong lullaby: deliberately reproducing a mistake is the most faithful available act. This is more perceptive than a generic revelation that the ruthless man loved his mother.
- **C010 — Shared reliance on narrow name pools, numeric attractors, and signature plot closings:** Auditing all 5/5 stories per writer reveals that neither writer is free of unprompted generative templates across independent briefs. Writer Claude Opus 5.5 (high) puts a central Ma-/Mar- woman in 5/5 stories (0090, 0214, 0258, 0299, 0369—deceased in 4/5 and leaving a hidden posthumous inscription/mark in 3/5: 0258, 0299, 0369), reuses Ilse/Ines Varga in 2/5 (0090, 0258), repeats "eleven" in 4/5 (0090, 0214, 0299, 0369; nonmatch 0258), and repeats "forty-one" in 3/5 (0090, 0258, 0369; nonmatches 0214, 0299). Writer Claude Opus 5.6 (high) reuses protagonist Ansa in 2/5 (0090, 0214), Ines in 2/5 (0258, 0299), and deceased elders Ilka Varga/Ilse Varn in 2/5 (0258, 0369), repeats "eleven" (4/5; nonmatch 0214), "forty" (4/5; nonmatch 0299), and "nine/nineteen" (4/5; nonmatch 0258), and ends 4/5 stories (0090, 0214, 0258, 0299; nonmatch 0369) with an invitation to proximate company.
  - Story 0090, `claude-opus-5-5-high`:
    > The Magpie had been stitched together from eleven dead warships, and Ilse Varga still heard their guns in the walls at night.
    Introduces Claude Opus 5.5 (high)'s recurring numeric attractor "eleven" (4/5 stories) and surname/initial cluster "Ilse Varga" (paired with "Ines Varga" in 0258 Claude Opus 5.5 (high)), alongside deceased wife Marta later in the text.
  - Story 0258, `claude-opus-5-5-high`:
    > Magda's ledgers followed the same slope, crash after crash, forty-one inches from panic to inheritance.  The blank was not an absence.  It was the question every era arrived at and had to answer in its own hand.
    Combines Claude Opus 5.5 (high)'s Ma-/Mar- deceased-mentor slot (Magda, matching Marta, Maureen, and Marit), Claude Opus 5.5 (high)'s posthumous mark/message template (3/5 stories), and Claude Opus 5.5 (high)'s recurring cipher "forty-one" (matching forty-one years in 0090 Claude Opus 5.5 (high) and forty-one degrees in 0369 Claude Opus 5.5 (high)).
  - Story 0299, `claude-opus-5-5-high`:
    > Maureen had fronted the Slate Choir for eleven years, and Dale had hauled its amplifiers through every bar between here and Scranton.
    Pairs another deceased Ma-/Mar- woman (Maureen) with Claude Opus 5.5 (high)'s four-story "eleven" duration tic.
  - Story 0090, `claude-opus-5-6-high`:
    > Eleven days after the last human was born, Ansa carried a needle down to the door that had eaten her brother.  The ship groaned around her, nine dead warships welded into one living hull
    Displays Claude Opus 5.6 (high)'s own numeric attractors ("Eleven" and "nine", each in 4/5 Claude Opus 5.6 (high) stories, plus "forty years ago" later in 0090 Claude Opus 5.6 (high)) and uncommon protagonist name "Ansa".
  - Story 0214, `claude-opus-5-6-high`:
    > Ansa swept the sky from a hut of black stone at the top of the world.
    Reuses the exact protagonist name "Ansa" in a completely separate brief (2/5 Claude Opus 5.6 (high) stories), while also repeating "nine years" and "forty chattering radio masts" later in the story.
  - Story 0258, `claude-opus-5-6-high`:
    > Beside Ilka's tick she drew her own, and found she needed to add no initials.  They were already there.
    >
    > Then she picked up the phone and called her mother, to ask if she might come and sit close.
    Illustrates Claude Opus 5.6 (high)'s Ilka Varga/Ilse Varn naming pair (with 0369 Claude Opus 5.6 (high)) and Claude Opus 5.6 (high)'s signature closing gesture of inviting another person into close physical company (4/5 Claude Opus 5.6 (high) stories, alongside "Come and answer her" in 0090 Claude Opus 5.6 (high), lighting the "come, I need you" lantern in 0214 Claude Opus 5.6 (high), and staying on the steps in 0299 Claude Opus 5.6 (high)).
- **C028 — Recurring habit: Claude Opus 5.6 (high)'s stock names, default numbers, and forensic-clue pivots:** Checked across all 5/5 stories, Writer Claude Opus 5.6 (high) displays striking unprompted lexical and numerical defaults that appear far less often in Writer Claude Opus 5.5 (high): central female characters named Ines (2/5: 0096, 0151) or Wren (2/5: 0174, 0279) occur in 4/5 Claude Opus 5.6 (high) stories (examined nonmatch: 0239), and Claude Opus 5.6 (high) repeatedly defaults to the numbers "eleven" (3/5: 0096, 0151, 0279; nonmatches 0174, 0239), "thirty years" (3/5: 0151, 0174, 0239; nonmatches 0096, 0279), and nine-year-old girls (2/5: 0151, 0239; plus nine days in 0279), such that 5/5 Claude Opus 5.6 (high) stories contain either "eleven" or "thirty years." By comparison, Claude Opus 5.5 (high) uses five distinct protagonist names across 5/5 stories, repeating only Mira across protagonist and offstage victim roles (2/5: 0239, 0279; nonmatches 0096, 0151, 0174), "eleven years" in 2/5 (0096, 0151), and "bell" similes in 3/5 (0174, 0239, 0279). At the plot level, Claude Opus 5.6 (high) also turns all 5/5 stories—including all 3/3 briefs without prompted codes (0096, 0174, 0239)—on a forensic or textual artifact discovery. Because Claude Opus 5.6 (high)'s name/number tics are conspicuous across a packet while Claude Opus 5.6 (high)'s clue-pivot signature mostly strengthens story architecture, neither writer wins cleanly on habit hygiene here.
  - Story 0096, `claude-opus-5-6-high`:
    > He turned the tin in his hands.  "I'm a riot, Ines, a new mob every month.  I'd like to know that something beautiful can be made out of that."
    First use of the protagonist name Ines in Claude Opus 5.6 (high), paired in the same story with "eleven" ("I have met my best friend eleven times") and an unprompted crown-poem textual discovery.
  - Story 0151, `claude-opus-5-6-high`:
    > That was why people still brought surface mail to the Golden Arcade, where one brass slot survived between the memory clinic and the shuttered robot-repair shop.  It was also why they came to Ines Vale.
    Second protagonist named Ines in Claude Opus 5.6 (high); later in 0151 Claude Opus 5.6 (high) also reuses all three stock numbers ("thirty years," "missed eleven years," and nine-year-old Nell: "She'd be nine").
  - Story 0151, `claude-opus-5-6-high`:
    > It had been her mother's, back when her mother sorted letters by hand, and its black wood was worn smooth where a thumb had rested for thirty years.
    First occurrence of Claude Opus 5.6 (high)'s stock thirty-year duration, alongside 0174 and 0239.
  - Story 0174, `claude-opus-5-6-high`:
    > The argument ended when Wren Halloran threw the campfire story stick at the screen and walked out of the radar dome.  The dome, decommissioned for thirty years, kept her last words circling overhead until they thinned to nothing.
    Combines Claude Opus 5.6 (high)'s recurrent female name Wren with Claude Opus 5.6 (high)'s recurrent "for thirty years" span in the opening two sentences.
  - Story 0174, `claude-opus-5-6-high`:
    > He opened the logbook.  The handwriting was cramped, upright, and wide awake.  Echo northeast, 0214, it said.  Reported to command.  Told it was meteors.  Reported again.  Told to go home.
    Even in a brief about puppetry and ethical storytelling with no requested code, Claude Opus 5.6 (high) anchors its revelation in a forensic primary document inspection.
  - Story 0239, `claude-opus-5-6-high`:
    > Ilse would start at "moth," follow it to "lamp," then "oil," then "olive," and arrive at "peace," which was what she had wanted all along.  She had been wanderingly exact, and she had been nine.
    In Claude Opus 5.6 (high)'s sole story without Ines or Wren, Claude Opus 5.6 (high) still recurs to a thirty-year time gap ("suspected for thirty years"), a nine-year-old child, and an etymological text clue ("dose" from Greek for giving).
  - Story 0279, `claude-opus-5-6-high`:
    > A year ago, the ferry had struck the rocks below the village, and eleven people had drowned, including Wren's brother, Jory.
    Reuses both Wren (Wren Tolliver) and "eleven" in another unrelated village setting.
  - Story 0279, `claude-opus-5-5-high`:
    > In the stillness its whisper traveled the curve of the cave and fell, clear as a bell, over the mandala: Mira, Mira, come up.
    Shows Claude Opus 5.5 (high)'s lighter lexical repetition for comparison: Mira recurs from 0239 ("Mira Olend stepped into it"), and "clear as a bell" marks Claude Opus 5.5 (high)'s third bell-resonance simile alongside 0174 and 0239.
- **C022 — Recycled numbers and names:** Claude Opus 5.5 (high) has a conspicuous pet quantity, “forty-one,” attached to letters, booths, and bunkers. Claude Opus 5.6 (high) recycles lexical inventory across otherwise distinct stories, including Odile and Halcyon. These are genuine packet-local repetitions, but they are much less consequential than either writer’s closure habits and do not by themselves demonstrate narrative templating.
  - Story 0153, `claude-opus-5-5-high`:
    > Inside were forty-one letters, all addressed to Tobin, none of them stamped.
    The exact quantity is used to measure Dessa’s accumulated unsent apologies.
  - Story 0197, `claude-opus-5-5-high`:
    > in forty-one booths, as many as her hip allowed
    The same number now measures Mara’s physical capacity and the first stage of her distributed archive.
  - Story 0300, `claude-opus-5-5-high`:
    > Ines Varga had inspected forty-one doomsday bunkers, and every one of them had been quiet in the wrong way.
    A third unrelated brief repeats the quantity, making it a noticeable numerical reflex rather than a brief-required detail.
  - Story 0197, `claude-opus-5-6-high`:
    > Odile Marsh went on washing their cups.  She was sixty-one, had spent thirty years repairing lines for Halcyon Telephone, and was trusted mainly with tea.
    This passage supplies two names that recur elsewhere in Claude Opus 5.6 (high)’s packet.
  - Story 0300, `claude-opus-5-6-high`:
    > Two sisters had paid for it, Odile and Maren Voss, pearl farmers until the beds died.
    Odile returns with a different surname, role, and relationship; continuity is not established.
  - Story 0183, `claude-opus-5-6-high`:
    > The carnival ship Halcyon had snapped her mooring eleven years ago and never gotten away.
    Halcyon shifts from a ship’s name here to a telephone company in 0197, suggesting recycled inventory or loose world-building rather than a repeated plot.
- **C070 — Habit: portable tokens of specificity:** Some details that initially make a story feel individually furnished recur in markedly different jobs. I checked all five stories for each writer for the exact name Wren and the number words eleven and forty-one. Wren occurs in Claude Opus 5.5 (high) 3/5 (0048, 0275, 0331; nonmatches 0258, 0311) and Claude Opus 5.6 (high) 0/5 (nonmatches 0048, 0258, 0275, 0311, 0331). Eleven occurs in Claude Opus 5.6 (high) 4/5 (0048, 0258, 0275, 0311; nonmatch 0331) and Claude Opus 5.5 (high) 1/5 (0311; nonmatches 0048, 0258, 0275, 0331). Forty-one occurs in Claude Opus 5.5 (high) 2/5 (0258, 0311; nonmatches 0048, 0275, 0331) and Claude Opus 5.6 (high) 0/5 (nonmatches 0048, 0258, 0275, 0311, 0331). No stories were unchecked for these observations. The counts describe this packet only. The interest lies less in the frequency than in the ease with which the details migrate between unrelated functions.
  - Story 0048, `claude-opus-5-5-high`:
    > the broken whorl her sister Wren had pressed into her palm the summer before the sea took her.
    Wren is the lost sister, a figure from the novelist's past.
  - Story 0275, `claude-opus-5-5-high`:
    > Inside, Wren Vasko walked the rows of desert roses with a watering can and a stylus, speaking to each plant in turn.
    The same name goes to the young cultivator in a secondary-world disaster.
  - Story 0331, `claude-opus-5-5-high`:
    > because Wren Aldous had asked for the hours nobody else wanted.
    Now the librarian has the name, combined with a surname also used for the reaper's beloved.
  - Story 0258, `claude-opus-5-5-high`:
    > Magda's ledgers followed the same slope, crash after crash, forty-one inches from panic to inheritance.
    Forty-one supplies an arrestingly exact physical measure for a rather abstract passage.
  - Story 0311, `claude-opus-5-5-high`:
    > There were eleven wax cylinders in a hatbox beneath the star charts, each labeled in a hand he knew too well: M. Aldous, Catalogue of Unnamed Things.  He had collected Marta Aldous forty-one years ago, on a night of clear sky
    The measurement becomes a duration; Aldous reappears. The cylinders also constitute a particularly close unrequired match with Claude Opus 5.6 (high).
  - Story 0048, `claude-opus-5-6-high`:
    > Eleven years ago, Tom had gone into the water at the Knot six days before he was to marry her.
    Eleven establishes the age of a grief.
  - Story 0258, `claude-opus-5-6-high`:
    > Ines Varga rented it from a bankrupt exchange, which had left behind eleven desks, one neon rocket, and a skylight that leaked.
    Here it is a witty inventory's gratuitously precise office count.
  - Story 0275, `claude-opus-5-6-high`:
    > It broke one pane and eleven desert roses.
    The same small inventory rhythm measures damage instead of assets.
  - Story 0311, `claude-opus-5-6-high`:
    > They had lain under the floor for sixty-one years, eleven wax cylinders wrapped in a child's winter stockings.
    The prompt required old recordings, not eleven wax cylinders. Here the number does useful work in the subsequent elimination of all but the last recording.
- **C004 — Ancestral messages as answer keys:** A recurring Claude Opus 5.5 (high) plot stores both the practical solution and emotional warrant in an absent elder’s message. This is a useful signature of preservation and continuity, but it can make different briefs produce the same reassuring revelation. Claude Opus 5.6 (high) uses inherited material almost as persistently, yet more often makes the inheritance compromised, incomplete, or socially dangerous. Neither structure is inherently superior; Claude Opus 5.5 (high)’s risk is repetitive moral confirmation, Claude Opus 5.6 (high)’s risk is recurrently engineering family complication.
  - Story 0081, `claude-opus-5-5-high`:
    > If the water takes me, let whoever finds her know she was not nothing.
    The mother’s ledger simultaneously solves the origin mystery, proves love, and supplies Ines’s future name.
  - Story 0275, `claude-opus-5-5-high`:
    > The day I was born.  She said you would need it most.
    The mother has anticipated the father’s present need; her preserved word furnishes the means of his conversion.
  - Story 0351, `claude-opus-5-5-high`:
    > He had watched them all through his periscope for twenty years, recording what the canyon's people had abandoned, as if he knew the water was coming long before the engineers did.
    The father’s list is again both archive and commission, preserving everyone’s abandoned dreams and directing Wren’s final purpose.
  - Story 0357, `claude-opus-5-5-high`:
    > Follow the water when it forgets which way is down.
    Aurel’s final instruction supplies the navigation method, while her harvest song later supplies the remedy.
  - Story 0081, `claude-opus-5-6-high`:
    > Vey's warning had arrived nine days before the sea did.  Anselm had ignored it, or been told to, and afterward drawn one small line with a pen.
    Claude Opus 5.6 (high)’s inherited stamp exposes the ancestor rather than preserving his wisdom, turning the same broad family-archive structure into an ethical problem.
- **C044 — Situated speech acts and earned moral friction versus found answer-key maxims:** Writer Claude Opus 5.5 (high) resolves 4/5 stories (0002, 0121, 0360, 0395) with explicit balanced aphorisms ("never/not A; B")—often literally written on notes left inside unlocked containers (0002, 0395) or inscribed in a ledger at the end (0360)—that explain the story's philosophical moral and grant serene closure. Writer Claude Opus 5.6 (high) makes in-world texts do risky interpersonal work between characters and consistently refuses easy absolution, insisting on physical cost, incomplete recovery, and the limits of forgiveness.
  - Story 0002, `claude-opus-5-5-high`:
    > The papers were Hesketh's charts of the river, every route crossed out and redrawn, and on the last sheet he had written: Every course I set was wrong by morning.  The trick was never the plan; it was knowing where you started.
    In an unlocked chest behind the waterfall, Claude Opus 5.5 (high)'s protagonist discovers a pre-written maxim that directly delivers the prompt's philosophical lesson.
  - Story 0395, `claude-opus-5-5-high`:
    > The card read: To whoever keeps the memory next.  Deleted files go wherever someone refuses to let them vanish.
    Again inside an unlocked basement drawer, a vanished predecessor leaves an index card answering the prompt's thematic question in neat aphoristic prose.
  - Story 0360, `claude-opus-5-5-high`:
    > Before the next star vanished, he wrote one line beneath it in his own handwriting, which he barely recognized: Some sums are carried, not solved.
    Claude Opus 5.5 (high) closes by having the protagonist write an abstract moral proverb into a blank ledger.
  - Story 0360, `claude-opus-5-6-high`:
    > She took a clean sheet while she could still see, wrote her brother's name at the top, and under it, plainly, I wanted you to stay.  Then she signed it.
    In the exact parallel closing beat of 0360, Claude Opus 5.6 (high)'s printer writes not a philosophical proverb to herself, but a direct, vulnerable confession to the brother she drove away with a riddle.
  - Story 0133, `claude-opus-5-6-high`:
    > He did not laugh, and he did not forgive me, which was not his to do.  He held out his hand.  I gave him the brooch, and he gave me one of his empty cans.
    Unlike Claude Opus 5.5 (high)'s 0133—where confessing wartime complicity leads quickly to shared naming and restful sleep—Claude Opus 5.6 (high) distinguishes practical reconciliation from forgiveness that a living bystander lacks standing to grant.
  - Story 0121, `claude-opus-5-6-high`:
    > It was only ten feet to the pier, and it hurt.  The tablet broke beneath her, and the runes began softening to mud in the puddle.  Around her bruised hands, eleven years late, the ripple spread.
    Where Claude Opus 5.5 (high)'s Ilse drifts gently down "the right way at last," Claude Opus 5.6 (high) makes reclaiming gravity physically painful and ends with Ilse walking across the river at dawn to tell her mother the truth.
- **C045 — Forensic and interpersonal causal plotting versus solitary pilgrimage:** Writer Claude Opus 5.5 (high) structures most plots around a lone observer following clues to a static repository—completing 2/5 stories (0002, 0395; nonmatches: 0121, 0133, 0360) with zero lines of spoken dialogue—which occasionally leaves causal joints soft when social or institutional stakes are implied. Writer Claude Opus 5.6 (high) builds multi-party dramatic scenes and tight material causality, ensuring clues, obstacles, and required actions ("improvise," "lie") arise from urgent human or physical pressure.
  - Story 0395, `claude-opus-5-6-high`:
    > "The flight number was six," I said.  "And this thread isn't burned.  It was added after the crash."
    Claude Opus 5.6 (high) grounds the cold-case investigation in physical forensics during an active dialogue scene with the missing woman's brother, then links 4:19 silent tracks to scrubbed hatch-seal warnings.
  - Story 0395, `claude-opus-5-6-high`:
    > The detective had asked me for one hour.  I thought of Dana, typing her false certificate with steady hands.
    >
    > "No," I lied.  "It's blank, just as she certified."
    The required action ("lie") has immediate tactical causality: vault access logs bring corporate counsel Voss to the narrator's door, forcing a face-to-face bluff that buys police time to arrest him.
  - Story 0395, `claude-opus-5-5-high`:
    > Answering honestly would mean handing over the drive, and the company's lawyers would reach it before any family did.  It would mean dragging a woman back into a record she had spent her life keeping for others.  She typed the lie carefully: No new information has surfaced.
    Claude Opus 5.5 (high)'s mood is poignant, but the underlying causality is thin: Tamsin erased her life for eleven years merely to keep tribute backups in an unlocked company closet, and why notifying police would let corporate lawyers seize memorials goes unexplained.
  - Story 0002, `claude-opus-5-6-high`:
    > They wedged the iron between the brass points and pushed, four hands, three good legs, neither knowing whether rust or crutch would give first.  It was the rust.
    In 0002, Claude Opus 5.6 (high) makes the stopped clocks symptoms of an accelerating underground sluice failure, turning "improvise" into an urgent collaborative physical struggle where Tom's crutch—caused by Ada's past timing failure—becomes the saving lever.
- **C064 — Self-explaining thesis inscriptions versus Claude Opus 5.6 (high)'s partial-repair closing pivot:** Checked across all five stories, Writer Claude Opus 5.5 (high) resolves thematic conflict in 3/5 stories by having characters read a left-behind note or engraved line that states the story's moral verbatim, whereas Writer Claude Opus 5.6 (high) uses written lines as operational constraints or plot clues and shapes 4/5 endings around an explicit partial-repair admission paired with concrete action.
  - Story 0002, `claude-opus-5-5-high`:
    > The papers were Hesketh's charts of the river, every route crossed out and redrawn, and on the last sheet he had written: Every course I set was wrong by morning.  The trick was never the plan; it was knowing where you started.
    Rather than enacting improvisation to solve an active hazard, Nell climbs down, reads Hesketh's pre-digested moral on a page in a chest, and climbs back out. Claude Opus 5.5 (high) repeats this thesis-inscription template in 3/5 stories (0002, 0030, 0395; spoken kin in 0133; nonmatch: 0117).
  - Story 0030, `claude-opus-5-5-high`:
    > With Mira holding the lamp, he engraved one line along its curve: You have done this before, and it is new.  He fixed the band to the creel's handle, where his hand would find it no matter what his gears remembered.
    Orrin summarizes the story's contradiction-and-routine theme as an epigram engraved onto his tool so his future amnesiac self can read and believe the stated lesson directly.
  - Story 0395, `claude-opus-5-5-high`:
    > The card read: To whoever keeps the memory next.  Deleted files go wherever someone refuses to let them vanish.  The company purged my brother's crew from every feed to save storage, so I kept them here.  I am not missing.
    Tamsin's index card literally answers the prompt's philosophical question in declarative summary while dissolving the cold-case mystery altogether.
  - Story 0133, `claude-opus-5-6-high`:
    > My hand remembered the circle, though it shook, and I painted it on the stone above the spring, large enough to be read from either tunnel.  It absolved nobody.  But it was true, and after nine years that one grain weighed more than I could have guessed.
    Demonstrates Claude Opus 5.6 (high)'s signature structural closing habit, observed in 4/5 stories (0002, 0117, 0133, 0395; examined nonmatch: 0030, where the broken day wheel is fully restored): naming plainly what is not fixed or forgiven, then anchoring hope in a modest true act.
  - Story 0395, `claude-opus-5-6-high`:
    > I never found my own mother's page.  But that night I opened Anya's profile, put Dana's recording where the silence had been, and pressed play.  When it ended, the quiet that followed had someone's shape.
    Again Claude Opus 5.6 (high) refuses neat total closure—the narrator's original private quest fails and Dana is dead—before concluding on a concrete act of stewardship that echoes 0002 Claude Opus 5.6 (high)'s imperfect clocks ("Causeway picnic, it said, leaving noonish. Bring a boat") and 0117 Claude Opus 5.6 (high)'s noon forgetting.
- **C047 — Writer Claude Opus 5.6 (high)'s unprompted familial-wound and past-betrayal backstory template:** Checked across all N=5 stories—none of whose prompts mention family members or past personal betrayals—Writer Claude Opus 5.6 (high) repeatedly installs a wounded sibling or maternal bond at the protagonist's core in 4/5 stories (0002 brother Tom, 0121 sister Noor and mother, 0360 estranged brother, 0395 dead mother's deleted page; examined nonmatch: 0133), and drives 4/5 protagonists through penance for a specific past failure toward someone who trusted them (0002, 0121, 0133, 0360; examined nonmatch: 0395). Writer Claude Opus 5.5 (high) uses protagonist moral guilt in only 1/5 stories (0133; examined nonmatches: 0002, 0121, 0360, 0395), allowing protagonists to act from temperament or curiosity (though Claude Opus 5.5 (high) gives secondary characters lost siblings in 3/5: 0133, 0360, 0395). Claude Opus 5.6 (high)'s habit powerfully elevates dramatic stakes within any single story, but across a multi-story packet it reveals a predictable psychological formula.
  - Story 0002, `claude-opus-5-6-high`:
    > She had made one herself, two winters ago, when she timed her brother's walk across the tidal causeway to the minute.  The tide came nine minutes early.  Tom lived, but he walked with an iron crutch now, and Ada had not planned so much as a picnic since.
    Claude Opus 5.6 (high) converts an abstract planning motivation into personal guilt for crippling a sibling through over-precision.
  - Story 0121, `claude-opus-5-6-high`:
    > That was the night she had learned to defy gravity.  She had told everyone that Noor slipped, and told herself the gift came later, from grief.
    >
    > "I let go," Ilse said.  "I was seventeen, and I was frightened, and I let go."
    Again Claude Opus 5.6 (high) invents an unprompted sibling tragedy, making Ilse's gravity defiance the somatic aftermath of dropping her sister's hand in terror.
  - Story 0360, `claude-opus-5-6-high`:
    > In the quiet she read the type where it lay, backward, as only a printer can.  The sentence had a third reader.  Nine years ago her brother had asked whether she wanted him to stay, and she had given him a riddle.
    Claude Opus 5.6 (high) explains Odile's cryptic personality-borrowing and emotional math via guilt over driving away an unprompted brother nine years earlier.
  - Story 0395, `claude-opus-5-6-high`:
    > My mother's page had disappeared in a cleanup the month after her funeral, and nobody could tell me what "gone" meant.  So I took the job of the last person who might have known.
    While avoiding protagonist guilt in 0395, Claude Opus 5.6 (high) still anchors the archival quest in an unprompted maternal loss (echoed at the climax by Dana and Mateo's "Our mother's song").
  - Story 0002, `claude-opus-5-5-high`:
    > Nell did not believe in stories.  She believed in schedules, in parts lists, in the calm of knowing what came next, and the fire had taken every one of those things along with her tools.
    By contrast, Claude Opus 5.5 (high) grounds Nell's need for planning in artisanal temperament and an accidental workshop fire rather than interpersonal guilt.
- **C005 — Portable morals versus enacted endings:** Claude Opus 5.5 (high) recurrently closes by converting the story into a compact, teachable formulation, often through a not-this-but-that construction. This produces memorable endings but can duplicate the interpretation already supplied by the action. Claude Opus 5.6 (high) more often lets a final material gesture carry the meaning. Both habits are controlled signatures; both become limiting when the closing gesture feels interchangeable across briefs.
  - Story 0343, `claude-opus-5-5-high`:
    > The world is not finished.  It is only dog-eared, waiting for someone curious enough to open it where it was marked.
    The final sentence explicitly converts the phrasebook’s dog-ear into a thesis about curiosity and discovery, leaving little interpretive work after the successful illumination.
  - Story 0357, `claude-opus-5-5-high`:
    > She had found the source of resilience, and it was not a stone she could carry.  It was a song she would have to teach.
    The antithesis neatly summarizes the object’s transformation into a social practice, closely paralleling the explicit moral summaries in 0343 and 0351.
  - Story 0343, `claude-opus-5-6-high`:
    > Then she took the broom below, looked at the dust, scuffed now by four pairs of boots, and put the broom away.
    The altered dust records the crew’s new participation. Pell’s refusal to erase it ends the story through action rather than a stated lesson.
  - Story 0275, `claude-opus-5-6-high`:
    > My father folds the warrant into a narrow strip, wraps it around a fresh graft, and holds it closed.  I pull a thread from the scrap and tie the knot.
    The warrant, canvas, graft, and knot enact a changed continuity without a final sentence defining what the gesture means.
- **C060 — A shared loop-closing signature:** Both writers end by returning to a central practice, phrase, or embodied motif in all five stories: for Claude Opus 5.5 (high) and Claude Opus 5.6 (high) alike, the matching IDs are 0030, 0108, 0118, 0229, and 0382. This is a useful signature of completeness, not an interchangeable plot by itself. It supplies resonance and consistency, but also means that tonal and speculative variety usually sits atop a similarly closed arc. No examined nonmatches were found within the packet.
  - Story 0030, `claude-opus-5-5-high`:
    > Orrin waded in, as if for the first time, and dipped the creel.
    The ending repeats Orrin’s opening labor with transformed understanding. The action is closed as a composition but renewed as a practice.
  - Story 0382, `claude-opus-5-5-high`:
    > Next Thursday I will climb the stairs with an empty cup anyway, and he will fill it, and we will both pretend nothing has changed.
    The tea ritual returns after the succession, making continuity itself the final meaning. The loop is emotionally apt rather than merely decorative.
  - Story 0118, `claude-opus-5-6-high`:
    > Still, he lay down carefully on the far edge, and left room.
    The final gesture condenses the displaced axis, the small dragon, and Ivo’s newly learned attentiveness. Its restraint depends on the earlier structural setup.
  - Story 0382, `claude-opus-5-6-high`:
    > We have seen, says the wall, and if anyone asks, I saw it fall.
    The seal’s wording returns, but the narrator has now joined the communal fiction. The loop closes the plot while opening an ethical afterlife.
- **C041 — Substantial modal range within one narrative voice:** Both writers adapt conflict, pacing, and sentence music to the brief rather than merely replacing settings. Their contrasting successes include suspense versus quiet social observation, and procedural negotiation versus incantatory allegory. The shared third-person lyrical-fabulist frame nevertheless limits any claim of broad formal range.
  - Story 0290, `claude-opus-5-6-high`:
    > She played again, and the echo had moved west.  When it drifted east once more, she drove the compass point through the paper where the hidden room should be.
    This is paced as an acoustic investigation, with repeated tests, altered results, and consequential physical action.
  - Story 0331, `claude-opus-5-6-high`:
    > Ottoline carried a lamp to the end of the aisle, set it down without a word, and waited a moment before going back.
    The climax here is deliberately tiny and social. Its restraint contrasts sharply with the movement and jeopardy of 0290.
  - Story 0171, `claude-opus-5-5-high`:
    > She conceded the ferry, clarified the weights, let the Aunor general win an argument about fence posts that she had planted for him to win.
    The compact procedural sequence makes negotiation itself the action and characterizes gentleness through tactical choices.
  - Story 0195, `claude-opus-5-5-high`:
    > The murmured allegiance ran down the wire into the roots, and the sapling budded, and in its first blossom there was no single picture but a shimmer of all of them at once, open, unfinished, his.
    The accumulating clauses and polysyndeton create an incantatory register unlike Claude Opus 5.5 (high)’s clipped negotiation prose, while the conflict becomes inward and ontological.
- **C053 — Changing the person to whom the story is told:** Claude Opus 5.6 (high)'s strongest demonstrated range is in the implied occasion of narration. The ghost can hear an audience objecting; the reaper speaks across a lifetime to one person; the young historian is alternately a self-observer and a child pleased to have a talent. Claude Opus 5.6 (high) can also withdraw into dry third-person social comedy. Claude Opus 5.5 (high)'s narratorial position is more stable, but the distance from the character and the location of the humor change appreciably.
  - Story 0280, `claude-opus-5-6-high`:
    > Vanity, you may say.  I was a singer, and I died owing an encore.
    The little heckler anticipated in the second person gives the narration itself something of the character of a stage turn.
  - Story 0280, `claude-opus-5-6-high`:
    > They were brass, each bearing a tarot card in enamel no bigger than a thumbnail, and our custom was simple: throw one onstage, and Odile Marsh would sing again.
    The singer can still announce herself by her billing. The surname is also an unusually close unrequired match with Claude Opus 5.5 (high)'s singer.
  - Story 0311, `claude-opus-5-6-high`:
    > That was how we met, on opposite sides of other people's beds.  The harbor sent for you because you kept the stars and the lamp, and it supposed you understood distances.  Nobody sent for me.
    Here the person addressed already knows the shared history. The understated joke about an unsolicited professional visit is also an intimate account of their difference.
  - Story 0259, `claude-opus-5-6-high`:
    > Here, at last, was something I was good at.  As a child I never walked home the same way twice, and my mother, waiting at the gate, used to guess the direction and always lose.
    A much younger pleasure in competence interrupts the account of a research problem. The register is not simply the singer's patter with a different occupation.
  - Story 0172, `claude-opus-5-6-high`:
    > Augusta Rehn had bought the valley nine new wells, and she had also bought the reason it needed them.  She considered the account balanced.
    The external narrator can locate a whole political joke in the distance between two sentences.
  - Story 0280, `claude-opus-5-5-high`:
    > "I'm closed," Ada said, absurdly.
    >
    > "So was I, in 1914.  Heart gave out on the second verse of my closing number, right here, and the crowd went home without their encore.  Julian Marsh, tenor, at your service."
    Claude Opus 5.5 (high)'s very similar performer gets an excellent music-hall comeback. The distinct voice emerges most vividly in exchange with Ada, rather than governing the narration.
  - Story 0311, `claude-opus-5-5-high`:
    > Reapers are not built for grief.  They are built to carry, and what they carry are last words, the phrases people say at the edge and then forget they said.
    Claude Opus 5.5 (high) steps outward to give the rules of a species where Claude Opus 5.6 (high) steps inward to recall a relationship. The distance suits the fable, though it also makes the narrator a familiar explanatory authority.
  - Story 0172, `claude-opus-5-5-high`:
    > He had also bought their land, at a fair price, which was to say his price.
    Claude Opus 5.5 (high) can bring that narrator very close to the protagonist's idiom while maintaining an unmistakable satirical reservation. There is little to choose between the writers' command of this register.
- **C072 — Range: changing the conditions of narration:** Claude Opus 5.6 (high)'s most substantial formal variation is not simply switching pronouns. The rose grower narrates in a present made legible through vibration and lip reading; the reaper retrospectively addresses someone who cannot reply. Each imposes a different limit on what speech can accomplish. These are convincing departures from the third-person professional puzzle in the library. Claude Opus 5.5 (high)'s corresponding stories remain closer to a past-tense teller who can explain both a special faculty and its limits from outside, although the reaper story opens that voice to some striking interruptions.
  - Story 0275, `claude-opus-5-6-high`:
    > I read footsteps through the bench, wind through the glass, thirst through the slackness of a trunk beneath my thumb.
    A single sensory vocabulary joins the narrator's recent deafness to her older skill with plants. It also establishes how arrivals will be paced and identified.
  - Story 0275, `claude-opus-5-6-high`:
    > I cannot hear it, but I feel his weight settle through the floor, the bench, the waiting roots.
    Claude Opus 5.6 (high) honors that restriction at the climax, foregoing the obvious sound of the blade entering the sheath. The opening manner of knowing remains necessary.
  - Story 0311, `claude-opus-5-6-high`:
    > That was how we met, on opposite sides of other people's beds.  The harbor sent for you because you kept the stars and the lamp, and it supposed you understood distances.  Nobody sent for me.
    The intimacy is retrospective and faintly wry. The contrast between “you” and “me” organizes a relationship between two occupations and two kinds of welcome.
  - Story 0311, `claude-opus-5-6-high`:
    > Your question had waited long enough, so I answered it at last, aloud, to the empty dome.  They landed, Ilse.  All thirty-two.  One of them is here with me.
    The whole address comes to feel like preparation for these short spoken sentences. Naming the absent listener changes the force of a seemingly factual report.
  - Story 0331, `claude-opus-5-6-high`:
    > She had supposed he meant a shelf.  For nine years she had looked for it, the way other people look for a husband or a better apartment.
    A socially observant third-person narrator can stand back and smile at this protagonist in a way neither first-person testimony invites.
  - Story 0275, `claude-opus-5-5-high`:
    > That was how her perception always worked, arriving senselessly and never wrong.
    Claude Opus 5.5 (high) supplies a compact external rule for the faculty rather than making the reader learn a new sensory procedure. That rule sets up the later exception.
  - Story 0311, `claude-opus-5-5-high`:
    > Reapers are not built for grief.  They are built to carry, and what they carry are last words, the phrases people say at the edge and then forget they said.
    Again an authoritative teller explains the special being's operating conditions. Here the temporary shift into the general present gives the account a pleasing air of folklore.
  - Story 0311, `claude-opus-5-5-high`:
    > "Tell the baker I paid," he said now, to no one, in the voice of a man drowned in 1893.  "Is it morning yet," he said, in the voice of a girl.
    Claude Opus 5.5 (high)'s best departure from explanatory continuity: ordinary business and a child's question briefly commandeer the narrative, making the reaper sound inhabited rather than merely described.
- **C059 — Real range on both sides, with more register change in Claude Opus 5.6 (high):** Both writers adapt their approach to the brief, so the difference is one of degree. Claude Opus 5.5 (high) convincingly shifts between fable, procedural action, archival quiet, and first-person occult mystery. Claude Opus 5.6 (high) makes similar structural shifts while adding sustained self-deprecating humor, professionally grounded detection, and largely historical realism. Claude Opus 5.6 (high)’s changes therefore alter social register and reasoning method as well as setting; Claude Opus 5.5 (high) more often returns even active material to its characteristic conceptual lyricism.
  - Story 0108, `claude-opus-5-6-high`:
    > I am afraid of heights, moths, deep water, and being asked if I am all right.  For a living, I fall off buildings for actresses who are not.
    The voice is immediately wry, first-person, and self-implicating. Its humor also establishes the phobia, profession, and social discomfort that later become plot tools.
  - Story 0382, `claude-opus-5-6-high`:
    > Seals are cut backward, and I have spent my life reading things the wrong way round.
    Philological expertise determines the detective method. This is not the stunt narrator’s voice with different nouns, although both share an alertness to physical traces.
  - Story 0382, `claude-opus-5-6-high`:
    > Seven households swore to it, and each let him mark their door, so that nobody could forget what they had agreed to.
    The speculative “agreed upon lies” brief becomes a credible communal survival practice. The social mechanism is markedly different from Claude Opus 5.6 (high)’s magical rescue and fable plots.
  - Story 0108, `claude-opus-5-5-high`:
    > On the way she passed the sound cart and, without breaking stride, unclipped the seashell and taped it to the boom operator's spare lavalier, the one feeding the director's headphones.
    Claude Opus 5.5 (high) demonstrates genuine action plotting here: the outwitting depends on studio equipment and a precise physical intervention rather than only symbolic self-assertion.
  - Story 0382, `claude-opus-5-5-high`:
    > Beneath us, every meteor seemed to draw an answer from the building: a tick in the drainpipes, a sigh through the vents, a slow settling of stone.
    Claude Opus 5.5 (high) changes distance and setting while retaining its strength in sustained lyric correspondence. The same brief becomes occult communion rather than Claude Opus 5.6 (high)’s historical investigation.
- **C012 — Live interpersonal friction and community texture versus solitary chambers:** Across all 5/5 briefs, Writer Claude Opus 5.6 (high) situates protagonists inside populated social worlds—soldiers and frozen refugees, bakers and shepherds on a goat track, ruined Budapest and crypto speculators, a skeptical grieving daughter, dozing parishioners—where secondary characters exert live dramatic pressure through subtext-rich dialogue. Writer Claude Opus 5.5 (high) stages 3/5 stories (0090, 0214, 0369) in near-total present-time solitude without a single reciprocal conversation, uses a visitor mainly to announce the prompt action in 0258, and builds sustained interpersonal give-and-take only in 0299.
  - Story 0090, `claude-opus-5-6-high`:
    > "I can still cut it with a warhead," Captain Rusk said from the ladder.
    >
    > "You would cut them, too."
    >
    > "Then open it, pacifist."  He said it wearily, without malice, and left her the lamp.
    In four lines, Claude Opus 5.6 (high) establishes external time pressure, institutional exhaustion, and a lived forty-year relationship, whereas in 0090 Claude Opus 5.5 (high) everyone else on the ship sleeps through the entire story.
  - Story 0258, `claude-opus-5-6-high`:
    > The ruined came by dozens: a dentist, a bus driver, two brothers who had mortgaged their mother's bakery.
    Claude Opus 5.6 (high) populates the post-crash city with specific working lives and pairs Ines with Tobias as an active intellectual collaborator and co-confessor across multiple Thursday scenes.
  - Story 0258, `claude-opus-5-5-high`:
    > "I need to confide something," he said.  "I don't care about the money anymore."
    When Claude Opus 5.5 (high) does bring a secondary character onstage in 0258, Dario enters near the end primarily to declare the required verb ("confide") and prompt Ines's thematic realization about inheritance.
  - Story 0214, `claude-opus-5-5-high`:
    > There was no one to tell.  There had been no one, if she was honest, even before the astronomers left; she had made herself small and useful so that no one would see how frightened she was of being seen.
    Claude Opus 5.5 (high) conducts 0214 entirely inside Maren's solitary interiority until a two-line radio call at the close to a voice that never speaks back, whereas 0214 Claude Opus 5.6 (high) brings shepherds, bakers, and children up the mountain to act together.
  - Story 0299, `claude-opus-5-5-high`:
    > "Bank takes the quarry in June," she said.  "Whatever's in here, I need to know what it is before somebody else decides."  "You saw the video," he said.  "Maureen would have laughed at the video."
    Ellen Cask in 0299 Claude Opus 5.5 (high) is a strong counter-instance within Claude Opus 5.5 (high)'s work, offering crisp, unsentimental dialogue and real dramatic presence.
- **C073 — Range: how far the comedy and the contemporary world get to travel:** Both writers can establish an amusing social world and both can abandon ordinary probability for lyrical fable. Claude Opus 5.6 (high) more often lets a joke or worldly detail keep functioning after the serious plot takes over. Claude Opus 5.5 (high)'s lively topical openings tend to give way to solemn, transhistorical interpretation; its fullest imaginative freedom here is in the openly fantastic landscape of the novelist story. Claude Opus 5.6 (high)'s edge is modest: neither writer sustains an abrasive comic or satirical alternative to the prevailing tenderness, and the briefs scarcely invite one.
  - Story 0258, `claude-opus-5-5-high`:
    > They were no longer bored heiresses asking about lovers but former traders in hooded sweatshirts, their phones face-down on her table like dead birds.
    The costume change and the funereal phones give Claude Opus 5.5 (high) a sharp, slightly caricatural way into contemporary financial grief.
  - Story 0258, `claude-opus-5-5-high`:
    > "I think she wanted me to find it myself," she said.  "Maybe the finding is what gets handed down."
    The destination is a parable of inheritance that could survive considerable alteration to the kind of economic loss involved. The particular culture of the opening has receded.
  - Story 0258, `claude-opus-5-6-high`:
    > "One route won't solve it," Tobias said.  "When we couldn't trace a fault, we ran every path at once and watched where they crossed."
    The displaced exchange employee brings a professional analogy into the card reading. His old work is useful before it also becomes a source of responsibility for the loss.
  - Story 0331, `claude-opus-5-5-high`:
    > a night nurse who read Lucretius, a teenager copying Dickinson's star poems into a phone, a retired surveyor who only wanted verse about triangles.
    Claude Opus 5.5 (high)'s miniature social comedy is nicely selective, particularly the surveyor's very narrow aesthetic appetite.
  - Story 0331, `claude-opus-5-6-high`:
    > Ottoline shelved odes to ice in the draftiest aisle and kept the volcano poems by the boiler.  People thought this mad until they needed a book and found it by shivering.
    Claude Opus 5.6 (high) builds the joke into a practical cataloging system. The library's eccentricity has a use independent of the central mystery.
  - Story 0331, `claude-opus-5-6-high`:
    > The tide keeper had found an error and looked delighted.  In the draftiest aisle the nurse, still in her coat, stood before the ice odes, holding a book she was no longer reading.
    A minor reader gets his own comic payoff just as the protagonist notices distress elsewhere. The temperature joke has also furnished the physical location of the final act of care.
  - Story 0048, `claude-opus-5-5-high`:
    > Deer tracks crossed typewriter ribbon; brambles grew through the spines of abandoned drafts; somewhere a gull cried in a voice she had once given to a minor character.
    Claude Opus 5.5 (high)'s contrasting success is a genuinely strange ecology, especially the reassignment of a discarded fictional voice to an animal. The imagery does more than prettify the mist.
  - Story 0048, `claude-opus-5-6-high`:
    > "By whose authority?" asked Amos.
    >
    > Nora almost laughed.  "I'm the author," she said.
    Claude Opus 5.6 (high) lets a near-pun about jurisdiction solve a practical obstacle inside a bereavement fantasy. The tonal change briefly releases the scene from its solemnity without abandoning the wedding.
- **C029 — Range in POV, conflict scale, and tonal discomfort versus consolatory collapse:** Within a prompt set restricted to hushed, reflective situations, Writer Claude Opus 5.6 (high) adapts point of view, social scale, genre realism, and emotional temperature to the distinct demands of each brief—using external first-person narration to dramatize personality fracture as frightening estrangement (0096), pure non-speculative realism for civic journalism ethics (0174), cosmic two-hander surrealism (0239), and lingering social discomfort for "lilac unease" (0279). Writer Claude Opus 5.5 (high) changes worldbuilding surfaces effectively across sci-fi, fantasy, and realism, but writes all 5/5 stories in single-character close third-person limited and collapses requested tones of fracture (0096) and unease (0279) back into serene, affectionate continuity.
  - Story 0096, `claude-opus-5-6-high`:
    > This one was a bolter; he was already measuring the distance to the door.  I had speeches for this moment, but they took days to work, and we had minutes.
    By choosing first-person POV from the non-molting friend's perspective, Claude Opus 5.6 (high) makes the monthly personality change genuinely alarming and urgent right as the rebuilding signal must begin.
  - Story 0096, `claude-opus-5-5-high`:
    > Ada looked at the stars, the vines, the tin warm in her hands, and found she was already reaching for a pen.
    Staying inside Ada's close third-person POV before and after the molt ("felt herself loosen, like a knot someone patient was working out") erases any sense of fracture; the new self immediately acts like the old one.
  - Story 0279, `claude-opus-5-6-high`:
    > This time sixty people got up at once.  They jostled down the misty path together, uneasy, treading chalk onto everything, and no one supposed that anyone else would do it.
    Claude Opus 5.6 (high) sustains the brief's requested tone ("lilac unease") all the way through the final action rather than resolving it into tidy emotional relief.
  - Story 0279, `claude-opus-5-5-high`:
    > Then Aud knelt, took the stick of lavender chalk Pim offered without a word, and began to trace the blue thread onto the stone, where no broom was meant to reach.  Around them, the hush held, and in it, softly, other families began asking for chalk.
    Despite briefly naming "the unease of a choice not yet made" one paragraph earlier, Claude Opus 5.5 (high) immediately collapses the ending back into its default register of soft communal ceremony.
  - Story 0239, `claude-opus-5-6-high`:
    > The universe hiccuped, and between the catch and the release stood a library.  Oda Venn had been sent there to witness the end of history.  She was the last person living in it, so nobody had argued over the appointment.
    Contrasted with the realistic harbor bar of 0174 and the 400-person street crowd of 0096, Claude Opus 5.6 (high) shifts effortlessly into deadpan metaphysical fable when the prompt invites cosmic scale.
- **C065 — Enacted POV and register modulation versus collapse into an elegiac default:** Across the packet's briefs, Writer Claude Opus 5.6 (high) adapts point of view, sentence rhythm, comic timing, and genre tension—shifting from serene third-person myth (0030) to bitten first-person gallows wit (0133) and taut first-person noir (0395)—whereas Writer Claude Opus 5.5 (high) stays in close third-person elegy across all 5/5 stories, collapsing sharp or suspenseful prompts back into solemn lyricism.
  - Story 0133, `claude-opus-5-6-high`:
    > I have not slept properly since the water wars, which has been terrible for my health and excellent for my output.  In nine years on Skerrow, a tidal island nobody else wanted, I had painted four hundred pictures of rain.  Not falling rain; anyone can do that.
    Prompted for "wryly earnest" and "haggard awe," Claude Opus 5.6 (high) shifts into a clipped, self-mocking first-person voice without ever needing to print the words "wryly" or "earnest."
  - Story 0133, `claude-opus-5-6-high`:
    > He looked at my saucepan.
    >
    > "Professional?" he said.
    >
    > "Painter," I said.
    >
    > He sighed and handed me a shovel.
    Claude Opus 5.6 (high) sustains wryness through physical slapstick and deadpan two-word dialogue before pivoting smoothly into grave moral awe inside the sapper chamber.
  - Story 0030, `claude-opus-5-6-high`:
    > Then the smallest tooth on the day wheel had sheared off, and the date had stopped.  The sun still rose, low and pale as butter, but always on the same winter morning.  Only the moon, which had never been geared to anything, kept its own changing time.
    Contrasted against 0133 Claude Opus 5.6 (high)'s dry first-person irony and 0395 Claude Opus 5.6 (high)'s nocturnal procedural opening ("The songs died before the people did"), 0030 Claude Opus 5.6 (high) adopts a luminous, unhurried third-person cadence suited to "wintersun serenity."
  - Story 0133, `claude-opus-5-5-high`:
    > Ines had not slept a full night since the water wars ended, and she had stopped expecting to.  Instead she painted, because a brush held still is a kind of prayer and a brush moving is a kind of argument, and she needed both.
    Despite the brief requesting "wryly earnest," Claude Opus 5.5 (high) opens in its default devotional, balanced-aphorism third-person register, offering only one brief quip to a bee in amber mid-story.
  - Story 0133, `claude-opus-5-5-high`:
    > That night she slept four hours and woke with a name to paint instead of a circle, which, wryly and earnestly, she counted as grain.
    Because the narrative voice itself did not embody wryness, Claude Opus 5.5 (high) falls back on literally tagging the prompt's required attribute onto the protagonist in the closing line—a clear sign of register collapse.
- **C018 — Range of comedy: can the laugh initially be a mistake?:** Claude Opus 5.5 (high) has a modest edge in comic and tonal latitude. The joke can be a spectacle in its own right, a lapse in professional kindness, or an embarrassing bit of family nonsense that persists beyond death. Claude Opus 5.6 (high) is very good at dry understatement and at making a joke into an act of care, but its strongest jokes are more tightly fitted to a retrospective demonstration of virtue or usefulness. The distinction is clearest where both writers have been explicitly asked to make laughter heal, so the issue is how much resistance or independent life they give the comedy.
  - Story 0200, `claude-opus-5-5-high`:
    > "I've never touched a crocodile."  "I was afraid of the ducks in the park."
    The second admission is an unnecessary and very funny escalation of the first. It suggests a performer still capable of timing a revelation even as his professional persona disintegrates.
  - Story 0200, `claude-opus-5-5-high`:
    > Maren felt the laugh arrive before she could stop it, a bright, undignified snort that the gorge seized and flung back doubled.  Pell stared at her, wounded.
    The putative cure first looks like bad behavior, and the gorge amplifies the offense. Claude Opus 5.5 (high) allows an instant in which the teacher's insistence on solemnity seems entirely defensible.
  - Story 0200, `claude-opus-5-5-high`:
    > "Keep it," he called down.  "Tell the next one it's fake before they ask."
    The performer takes charge of his future billing. This is a better indication of altered shame than the narrator's explanation of the blending of sounds.
  - Story 0268, `claude-opus-5-5-high`:
    > A great-grandfather slid off the vellum and pooled in the fold.
    A different comic resource: the ancestor rather than his name appears to liquefy. The solemn dynastic dispute gets an almost cartoon physicality without losing its graceful motion.
  - Story 0318, `claude-opus-5-5-high`:
    > The first week, Marguerite locked the vents.  The second, Theo slept with the lights on.  Wendell kept singing.
    The brisk deadpan sequence makes devoted persistence look alarmingly like harassment. The ghost is briefly funny and frightening for exactly the same reason.
  - Story 0318, `claude-opus-5-5-high`:
    > "and the bough goes bonk, and the baby goes honk."
    The undignified private version of the lullaby is credible evidence of a particular parent. Claude Opus 5.5 (high) lets the register drop very far from the graveyard lyricism without treating that drop as a loss of feeling.
  - Story 0200, `claude-opus-5-6-high`:
    > "Down to soup," it said.  "That was never in the joke.  I must have made it up."
    Claude Opus 5.6 (high)'s excellent alternative is a belated discovery of improvisation. The ferryman learns that, under desperate pressure, he had found something specifically for a child rather than merely repeated a routine.
  - Story 0268, `claude-opus-5-6-high`:
    > Visitors took her for the sweeper.  She was the sweeper, so she never corrected them.
    Claude Opus 5.6 (high)'s characteristic comic economy here is to remove the supposed insult by taking the job literally. It also prepares the titan's final estimate of her life's work.
  - Story 0318, `claude-opus-5-6-high`:
    > The blower coughed, wheezed, and let out one long, rude, ridiculous note.
    Claude Opus 5.6 (high) can certainly use low physical comedy. Here the machine obligingly supplies exactly the stimulus whose suppression set the tragedy going; the comedy and the remedial design coincide almost perfectly.
- **C006 — Tone travels farther than plot architecture:** Both writers adapt diction and atmosphere successfully, but Claude Opus 5.6 (high) shows a modestly wider demonstrated range in point of view, social configuration, and ethical outcome. Claude Opus 5.5 (high)’s whimsical and elegiac modes are distinct, yet more of its stories retain solitary close-third discovery followed by inherited commission. The shared mechanism in 0357 prevents any broad claim that Claude Opus 5.6 (high) is simply the more original writer.
  - Story 0275, `claude-opus-5-6-high`:
    > Nine days after the tower falls, I am still binding roses.
    The immediate first-person present tense supports a compressed, tactile confrontation, unlike the more explanatory close-third narration dominating the packet.
  - Story 0343, `claude-opus-5-6-high`:
    > It took three languages and a ladle, and it was terrible, and they laughed until the glass fogged.
    This is successful ensemble comedy whose discovery depends on distributed linguistic knowledge, not a lone interpreter receiving an answer.
  - Story 0343, `claude-opus-5-5-high`:
    > The Marguerite had not flown properly in forty years, but she still floated, tethered above the salt marsh like an old aunt who refused to leave a party.
    Claude Opus 5.5 (high) demonstrably can sustain whimsy and social metaphor; its range should not be reduced to solemn ancestral fables.
  - Story 0351, `claude-opus-5-5-high`:
    > Memory was not a vault but a path worn by walking, and paths could be rerouted through synaptic plasticity, through repetition and cue and patience.
    Claude Opus 5.5 (high) also adapts to an elegiac psychological register and uses short surrounding paragraphs to slow and isolate Wren’s experience.
  - Story 0357, `claude-opus-5-6-high`:
    > But the stone only held what it was given, and gave it back as growth.
    Claude Opus 5.6 (high)’s resilience mechanism is acoustic return: communal sound becomes ecological growth.
  - Story 0357, `claude-opus-5-5-high`:
    > The chamber could only return what it was given.
    Claude Opus 5.5 (high) arrives at essentially the same principle and also resolves it through song, exposing a shared discover-reframe-repair template beneath different settings.
- **C054 — How much trouble a happy ending can retain:** The writers show different kinds of tonal adaptability beneath a similar discovery-and-release plot. Claude Opus 5.5 (high) can let intimate fulfillment coexist with unreformed public viciousness, or make the symptoms of a peril indistinguishable from homecoming. Claude Opus 5.6 (high) more often gives the character a way of acting on the distinction learned, but in the garden produces an exceptionally unsettling ambiguity about whether that action has freed anyone. Their relative strengths reverse with the brief.
  - Story 0172, `claude-opus-5-5-high`:
    > The orchards could die for it, and he would build another clinic.
    The brutal ease of the substitution survives the revelation of Hollis's sentimentality. His eventual release of the water preserves the echo and, through the publicity maneuver, his power. Claude Opus 5.5 (high) does not require tenderness to improve him.
  - Story 0172, `claude-opus-5-6-high`:
    > "Play it for the valley," she said.  "Let them hate me, but make them listen to the end."
    Claude Opus 5.6 (high) moves toward public exposure and a shared hearing. There is still a fine residue of command in Augusta's demand that even her accusers attend to her experience.
  - Story 0259, `claude-opus-5-5-high`:
    > Oradne wept for a mother nine hundred years dead and knew, at last, that she was hers.  It hurt more than anything she had ever felt, and she had never been so happy to be home.
    The apparent proof of belonging is almost exactly the symptom of an unprotected scholar's loss of discrimination established at the outset. The emotional crescendo works both as ecstasy and as possible diagnostic evidence against itself.
  - Story 0259, `claude-opus-5-6-high`:
    > Then I walked home by a road I had never tried, and at the gate, where nobody was guessing, I stopped to pick the burrs from my own hair.
    Claude Opus 5.6 (high)'s return home is a deliberately unenchanted acquisition of independence. The old guessing game is over; the daughter must now do the small work of care herself.
  - Story 0061, `claude-opus-5-6-high`:
    > It was very peaceful.  Years might have passed, or only an hour, before Ilven's arm began to tremble.
    The almost monstrous elasticity of time ends in a localized muscular symptom. This is an unusually effective way of making serenity troubling without changing the volume of the narration.
  - Story 0061, `claude-opus-5-6-high`:
    > "Rest," said Sio, smiling in the blue light.  "Someday I will show my daughter how."
    >
    > Ilven lay down in the bare place that was exactly her size, and listened to the gear, which never arrived, and never refused.
    Assistance, apprenticeship, and the recruitment of another generation become almost impossible to distinguish. Even the place prepared for the mother's death remains usable.
  - Story 0061, `claude-opus-5-5-high`:
    > Each ship would need its hour of pinging, and each hour would take a little from the teeth, and one day its hatchling would inherit a gear worn half smooth, and a grandchild a gear worn half again.
    Claude Opus 5.5 (high) instead returns to the opening mathematics of depletion. The formal rhyme is clear, but wear per hour need not obey successive halving, and the impossibility of replacing a brass gear is not established. The conceptual symmetry is stronger than the necessity of the forecast.
- **C031 — What the survivor goes home with:** In the two most directly comparable family stories, Claude Opus 5.5 (high) designs an affecting experience and secures evidence that it happened. Claude Opus 5.6 (high) goes on to transfer a skill or responsibility. This changes who is entitled to act, rather than simply adding a happier coda. Particularly good is Claude Opus 5.6 (high)'s sense that someone can have been a disappointing mother and an excellent teacher, and that the distinction might matter now.
  - Story 0005, `claude-opus-5-5-high`:
    > "Lina will come back someday," he said when Mirela knelt beside his cot.  "She will want to find the trees I loved, and I cannot draw anymore."
    The commission is tenderly precise. The alchemist supplies a dying man's lost ability; the beneficiary is absent and her return conjectural.
  - Story 0005, `claude-opus-5-5-high`:
    > She wrapped it in flannel and wrote Lina's name on the cloth.  Outside, the withered trees stood still in the returning dark, waiting, she thought, for someone to come home.
    The movement from proper name to indefinite someone beautifully preserves the uncertainty. The transaction ends on the sender's side.
  - Story 0005, `claude-opus-5-6-high`:
    > "Then you'll need my good knives," he said, "and someone to show you how to graft before the thaw."
    The map has located living wood. The sick brother can now offer something besides a record of himself; the delicacy of someone is that he is volunteering without quite promising to survive.
  - Story 0117, `claude-opus-5-5-high`:
    > Posy, who was nine, had started finding reasons to stay in the car.
    An excellent, economical diagnosis of what is at risk. The eventual gift is a reason to risk another visit, not a cure.
  - Story 0117, `claude-opus-5-5-high`:
    > "Will it happen again?"
    >
    > "I don't know," he said honestly.  "But now you know it can."
    The therapist's distinction between expectation and possibility is the story's carefully limited payoff.
  - Story 0117, `claude-opus-5-6-high`:
    > "She never sang to me.  She corrected my spelling."
    Carol's grievance has the concision of a verdict long since reached. Claude Opus 5.6 (high) gives the daughter an account of her childhood that the events can complicate.
  - Story 0117, `claude-opus-5-6-high`:
    > "She taught us that," she admitted.  "Every hole makes a little picture of the sun."
    The colander is already a transmission from mother to daughter before the forgotten song returns. The tiny social achievement is contained in admitted.
  - Story 0117, `claude-opus-5-6-high`:
    > Both times Carol told her, and both times Nell was delighted.  Ivo wrote the tune on the back of the envelope, leaving the tempo blank.
    >
    > "Follow her breathing," he told Carol.  "It'll change.  Let it."
    Forgetting becomes an occasion for repeated delight, and the professional leaves a deliberately incomplete score that requires Carol to attend to her mother herself.
- **C061 — Causal engineering and domain logic versus atmospheric coincidence:** Writer Claude Opus 5.6 (high) constructs premises as working physical, technical, and institutional systems whose clues and solutions hold up under scrutiny, whereas Writer Claude Opus 5.5 (high) frequently arranges atmospheric mystery beats whose causal and physical logic fractures when pressed.
  - Story 0002, `claude-opus-5-6-high`:
    > By Thursday afternoon five pendulums lay on her bench, none of them worn, all of them jolted still, and she chalked their last moments on the wall.  The gaps were shrinking: nearly a day, then twenty hours, then fifteen, then eleven.
    Claude Opus 5.6 (high) models a physical subterranean reservoir filling and spilling at accelerating intervals, then translates "befriend uncertainty in planning" into real operational navigation margins: range windows, conservative time buffers, and bringing a boat.
  - Story 0002, `claude-opus-5-6-high`:
    > around the rim ran an inscription: STEER FOR THE MIDDLE, PROVISION FOR THE EDGES.  She read it twice.  A man who had crossed oceans had never once known exactly where he was, and had planned for that.
    Instead of treating uncertainty as a vague feeling, Claude Opus 5.6 (high) grounds it in maritime engineering and redundancy, directly linking the broad-wedged sluice wheel to Ada's later two-hour safety buffer and causeway boat plan.
  - Story 0002, `claude-opus-5-5-high`:
    > The first had stopped at 4:17.  So had the second, a mantel clock from the baker.  By the ninth she had stopped calling it chance, because nine clocks from nine houses do not agree on anything unless something makes them.
    Claude Opus 5.5 (high) attributes nine clocks stopping at 4:17 to an upstream underground river surging every afternoon, without explaining why a river surges at exact clock time 4:17 daily, why Admiral Hesketh's lost rose was nailed under Nell's grandfather's floorboard, or why Nell leaves the surge untouched.
  - Story 0395, `claude-opus-5-6-high`:
    > Real songs come in every length.  These had been replaced, one by one, by someone marking each page where posts had been taken out.
    Every instance of 419 in Claude Opus 5.6 (high)'s cold case has a concrete human agent and institutional motive: Dana stitched 419 in unburned thread after the crash, substituted 4:19 silent tracks on purged whistleblower pages, and hid tape 419 exposing defective hatch seals.
  - Story 0395, `claude-opus-5-5-high`:
    > Tamsin's old user ID, recovered from a cached comment, ended in 417.  The deletion log was stamped 4:17 in the morning.  And one surviving thumbnail, blurred to a smear of blue and gold, showed an embroidered patch from the Heron mission, which had launched on April seventeenth
    Claude Opus 5.5 (high) later calls 417 "a trail meant for someone who would notice," yet Tamsin could not have engineered her user ID, an April 17 rocket launch, basement room 417, and nine 4:17 folk songs; purging six dead astronauts' feeds "to save storage" is similarly implausible.
  - Story 0030, `claude-opus-5-5-high`:
    > He was the titan-gear librarian of Saltmere, forty feet of salvaged turbine wheels and brass escapements, built to reach the highest stacks and never to hurry.
    Claude Opus 5.5 (high) makes Orrin forty feet tall, yet later has him hold an old fisherman's bamboo creel in his hands and read a thin band on its handle—a physical scale contradiction Claude Opus 5.6 (high) avoids by making Oda a human librarian tending chapel-high gears.
- **C062 — Live interpersonal friction and moral candor versus solitary custodianship:** Writer Claude Opus 5.6 (high) drives all 5/5 stories through active onscreen human partnerships or confrontations and refuses cheap moral absolution, whereas Writer Claude Opus 5.5 (high) isolates protagonists in solitary archival or meditative quests—writing zero direct dialogue in 2/5 stories—and softens personal culpability.
  - Story 0133, `claude-opus-5-6-high`:
    > He did not laugh, and he did not forgive me, which was not his to do.  He held out his hand.  I gave him the brooch, and he gave me one of his empty cans.  It was the only fair exchange I have ever made.
    Claude Opus 5.6 (high) makes its protagonist directly complicit in nodding a woman toward a poisoned well, then stages accountability face-to-face with Tobiah: forgiveness is withheld, and trust must be earned materially by drinking from the filled can first.
  - Story 0133, `claude-opus-5-5-high`:
    > During the wars she had been a surveyor, the one who walked the dry country with a divining map and marked every living well in red.  Later, other people had come with the poison.  She had told herself she only drew circles.
    Compared with Claude Opus 5.6 (high), Claude Opus 5.5 (high) cushions its protagonist's guilt by separating her pre-poisoning survey work from unnamed others who poisoned the wells, and keeps her solitary until a brief dawn exchange where she receives a lost sister's name to carry.
  - Story 0117, `claude-opus-5-6-high`:
    > By noon the sun was whole, and Nell had asked twice whose hair it was.  Both times Carol told her, and both times Nell was delighted.
    Claude Opus 5.6 (high) anchors the eclipse scene in strained adult caregiving ("She never sang to me. She corrected my spelling") and insists on realistic aftermath: Nell forgets again within hours, proving the real change is in her daughter Carol's gentle patience.
  - Story 0395, `claude-opus-5-6-high`:
    > "The log says you opened the vault," he said.  "Find anything?"
    >
    > The detective had asked me for one hour.  I thought of Dana, typing her false certificate with steady hands.
    >
    > "No," I lied.  "It's blank, just as she certified."
    Claude Opus 5.6 (high) turns the required action "lie" into a tense live confrontation with corporate counsel Martin Voss to buy police time, bracketed by scenes sharing the truth and recovered song with the victim's grieving brother Mateo.
  - Story 0395, `claude-opus-5-5-high`:
    > She typed the lie carefully: No new information has surfaced.  Then she sent it at 4:17, because somewhere, she suspected, someone was still watching the timestamps.
    In 0395 Claude Opus 5.5 (high) (as in 0002 Claude Opus 5.5 (high)), no character speaks a single quoted word aloud; Ines works entirely alone and emails a lie that leaves dead astronauts' family videos sitting on a basement drive away from both police and bereaved relatives.
- **C068 — The adversary gets a share of the protagonist's ideal:** The rose-farm pair isolates an important difference in the construction of conflict. Both invent a fugitive, a father with a drawn knife, and a daughter who tries to redirect him into cultivation. Claude Opus 5.6 (high) gives the father the same need for continuity that motivates the daughter, then makes the daughter's long experiment capable of buying time but incapable of deciding the dispute. Claude Opus 5.5 (high) gives the daughter much greater certainty about the facts and the right course. The difference in how much agency remains at the confrontation is considerable.
  - Story 0275, `claude-opus-5-5-high`:
    > Wren believed her, though belief was the wrong word; she simply knew.
    The pilot's distinction between theft and rescue is ratified by supernatural knowledge. There is little room left for the father to have a legitimate concern about her conduct.
  - Story 0275, `claude-opus-5-5-high`:
    > "Quiet doesn't pay."
    Claude Opus 5.5 (high) gives the father a succinct material objection. The daughter can counter it with a longer view of what the community needs to survive.
  - Story 0275, `claude-opus-5-6-high`:
    > The seal is the tower's.  The judge, the clerks, and the purse that would have paid him lie beneath its stones.
    Claude Opus 5.6 (high) deliberately removes the straightforward financial motive. The continuing force of a warrant from a vanished authority becomes a real question.
  - Story 0275, `claude-opus-5-6-high`:
    > "Something has to go on," he says, and I see that his hand is shaking.  I had taken him for a man hunting.  He is a man holding the last thread of the world he knew, and so am I.
    The daughter's perception has to undergo revision. Her defining aspiration is also a plausible explanation for behavior she abhors.
  - Story 0275, `claude-opus-5-6-high`:
    > The blade is still sharp without poison, and he has already seen the harness buckle glinting behind the trunks.  The roses cannot decide this for him.
    Claude Opus 5.6 (high) checks two attractive ways of letting the machinery of the plot solve the problem: disabling the weapon and successfully concealing the fugitive. Neither works completely.
  - Story 0275, `claude-opus-5-6-high`:
    > My father folds the warrant into a narrow strip, wraps it around a fresh graft, and holds it closed.  I pull a thread from the scrap and tie the knot.
    The father makes a small invention of his own. He preserves the material of his old obligation and changes its use; the daughter could not have performed quite this gesture for him.
  - Story 0275, `claude-opus-5-5-high`:
    > For the first time in her life, her strange knowing gave her nothing, and she understood that this silence was the gift.
    Claude Opus 5.5 (high), too, recognizes that the decision must be free. The withdrawal of foreknowledge is a good formal way of making a normally infallible daughter wait for her father.
- **C058 — Acceptance can be more daring than repair:** In the matched 0030 stories, Claude Opus 5.5 (high) supplies the more conceptually adventurous solution. Orrin declines to perfect his memory or restore the vanished tomorrow; he changes his relationship to recurrence. Claude Opus 5.6 (high)’s tooth replacement is causally satisfying but restores the expected order. Claude Opus 5.5 (high)’s choice directly fulfills the motivation to preserve wonder in routine rather than treating routine as a problem to escape.
  - Story 0030, `claude-opus-5-5-high`:
    > If he locked his wheel, he would keep every morning, but he would never again meet one.
    The distinction between keeping and meeting turns an engineering choice into a theory of attention. Wonder depends on encounter, not flawless retention.
  - Story 0030, `claude-opus-5-5-high`:
    > He did not know the words, and he believed them anyway.
    The solution survives the protagonist’s forgetting without eliminating it. Knowledge becomes a practice of trust embodied in the creel, rather than a permanent repair.
  - Story 0030, `claude-opus-5-6-high`:
    > When the tooth had cooled, they waded out together and pinned it to the day wheel, and the flood tide leaned its shoulder to the rim.
    Claude Opus 5.6 (high) makes acceptance of contradictory identities the means of repairing time. This is elegant causal plotting, but it resolves more of the original disruption than Claude Opus 5.5 (high) does.
- **C024 — Resistance translated into social machinery:** The matched political story is the strongest evidence against ranking either writer by lyric surface. Both exhibit substantive social and causal intelligence: Claude Opus 5.5 (high) designs resilient distribution and invites strangers to become curators, while Claude Opus 5.6 (high) exploits the censor’s need to deny a list and turns acknowledgment into a visible collective network.
  - Story 0197, `claude-opus-5-5-high`:
    > She did not try to carry the whole history home.  That was how Teo had been caught, with everything in one bag.
    Mara learns from a prior operational failure and changes the archive’s physical structure, not merely its message.
  - Story 0197, `claude-opus-5-5-high`:
    > Then he folded it back exactly as he had found it, for the next person.
    The sweeper’s choice shows how the distributed system changes behavior: preservation for an unknown successor replaces passive consumption.
  - Story 0197, `claude-opus-5-6-high`:
    > But it had never banned the names, because banning them meant admitting there was a list.
    Odile understands censorship as a self-incriminating administrative practice and locates a specific opening in its logic.
  - Story 0197, `claude-opus-5-6-high`:
    > The textbooks might still ship at dawn, but they would arrive in a town that had been asked and had answered.
    The achievement is not an implausibly total political victory but a new public relation among citizens who must now recognize one another’s acknowledgment.
- **C071 — Habit: the misread record and the corrective sentence:** In both writers' cartomancy and library stories, an older practitioner has left marks on a flexible material; a younger woman has to reconstruct the conditions under which they become legible. The payoff repeatedly takes the grammatical form of canceling one noun or proposition and replacing it with another. Claude Opus 5.5 (high) tends to promote the replacement into a portable maxim; Claude Opus 5.6 (high) tends to identify an overlooked human position or action. This is a productive signature but also a template: two quite different research questions come to resemble the same initiation into a predecessor's practice. The briefs supply a tape, a scarf, and interpretive tasks, not this whole sequence.
  - Story 0258, `claude-opus-5-5-high`:
    > Her grandmother, Magda, had kept ledgers too.  They sat in a cedar box with the old deck and a cloth measuring tape, yellowed, sixty inches long, its numbers overwritten with tiny notches in three different inks.
    An older woman's supplementary marks constitute a second recording system superimposed on an ordinary object.
  - Story 0331, `claude-opus-5-5-high`:
    > the fringe was knotted.  Not decoratively, but deliberately, in clusters of one, two, five, like the Inca quipu Ilse had once written a sonnet about.
    Another grandmother, another numerical annotation of textiles. Even the first recognition of significance takes the form of a short negative correction.
  - Story 0258, `claude-opus-5-5-high`:
    > The blank was not an absence.  It was the question every era arrived at and had to answer in its own hand.
    The clipped disavowal opens into a much longer affirmative sentence with a universal subject. It is an effective cadence for making a discovery sound definitive.
  - Story 0331, `claude-opus-5-5-high`:
    > now she knew it was not a place but a shape, one that holds more than its edges should, if someone keeps adding stitches.
    The same corrective pivot expands into an indefinitely applicable moral. The sentence tells us what the preceding recognition scene should be taken to establish.
  - Story 0048, `claude-opus-5-5-high`:
    > The truth was not whether Tessaly lived; the truth was that she swam, and that every hope she carried out into the water had been real, even the ones the sea refused.
    The cadence travels even where there is no inherited code to decipher. Repeating the subject on each side of the correction gives the novelist's insight the authority of a verdict.
  - Story 0258, `claude-opus-5-6-high`:
    > Ilka had never sewn a button.  Yet the tape was covered in hundreds of tiny ticks, drawn in the same onyx ink as the deck, each beside a card's symbol: key, well, ladder, goose.
    Claude Opus 5.6 (high) independently supplies a grandmother's anomalous writing on the tape. The insistence that she never sewed sets up a puzzle about the instrument's use.
  - Story 0331, `claude-opus-5-6-high`:
    > Every night he had stitched into its silk the path each patron wandered, one color to a person, because he distrusted the catalog's computer.  "It knows what they borrowed," he used to say.  "It has no idea where they stopped."
    Claude Opus 5.6 (high) varies the relationship to professional succession, but the predecessor is again keeping an alternative archive. The distinction between borrowing and stopping already contains much of the ending.
  - Story 0258, `claude-opus-5-6-high`:
    > The tape had never measured cards.  It measured how near a person had to come before they could confide.
    The consecutive sentences repeat the verb while correcting its object. Here the revelation can be tested, after a fashion, by moving actual chairs.
  - Story 0331, `claude-opus-5-6-high`:
    > There was no shelf.  The stories lived wherever a reader had stopped, and someone had noticed.
    Again a short deletion followed by the real answer, again locating meaning in a human interaction the original description failed to register.
  - Story 0258, `claude-opus-5-6-high`:
    > She set the Well on the table, walked around to the visitors' side, and drew the chair in until she could see the tea leaves in Tobias's cup.
    Claude Opus 5.6 (high)'s useful variation is to make the decoder occupy the position she has decoded, much as Ottoline takes over the lamp-bearing and stitching in the library.
- **C001 — Stillness as a working method:** In matched briefs about quiet, Claude Opus 5.6 (high) makes stillness change perception and therefore causally enable discovery. Claude Opus 5.5 (high) more often makes it a sign of maternal continuity or a moral word passed between people. Claude Opus 5.5 (high)’s treatment is lyrically coherent, but Claude Opus 5.6 (high) gives the abstraction work beyond mood.
  - Story 0081, `claude-opus-5-6-high`:
    > through the desk and through her teeth, and she had never once heard herself think.  Now the quiet settled, and something in her settled with it
    The blackout removes a cognitive interference. Stillness permits Ilse to stop pursuing her predetermined flaw and notice the stamp’s shadows.
  - Story 0275, `claude-opus-5-6-high`:
    > What it left is not emptiness but an engraved quiet, cut into me as cleanly as a name into brass, and I can read by it.
    Quiet becomes a sensory medium: the narrator subsequently reads footsteps, wind, and thirst through physical contact.
  - Story 0081, `claude-opus-5-5-high`:
    > Here, in the dark, the stillness felt less like absence than like something returned to her, a quiet her mother had held in this same room.
    Claude Opus 5.5 (high)’s stillness primarily restores an emotional and genealogical connection after the evidence has already established Ines’s identity.
  - Story 0275, `claude-opus-5-5-high`:
    > Carved into the clay in her mother's careful hand was a single word: QUIET.
    Quiet is literally an inherited inscription, later used to convert Dace rather than to alter the means by which Wren investigates.
- **C003 — Repair extends beyond personal absolution:** Claude Opus 5.6 (high) more often makes revelation costly and socially distributive. The discoverer must attach her name to an accusation, and even a protected fugitive retains obligations to strangers. Claude Opus 5.5 (high)’s resolutions more often center restored identity, released guilt, or reconciliation, although it can also argue persuasively for collective futures.
  - Story 0081, `claude-opus-5-6-high`:
    > Then Ilse turned the wheels to today's date, stamped a clean card, and wrote the entry: Vey, Tomas, warning of, received 9 March; altered by Anselm Marrow, registrar.  She signed it with her full name.
    The correction clears another family by formally incriminating Ilse’s own. Her signature makes repair an assumption of responsibility rather than merely private knowledge.
  - Story 0275, `claude-opus-5-6-high`:
    > He will have to answer for those the tower buried, and I tell him so; carrying roses to their families is where he will begin.
    Protecting the rigger does not erase his culpability. Mercy and accountability coexist, and the restorative work benefits people outside the central family conflict.
  - Story 0081, `claude-opus-5-5-high`:
    > Tomorrow she would correct the index: strike Refugee Lot, write Solenne, and file herself where she belonged.
    Ines also performs a concrete correction, but its principal stake is her own recovered name and belonging; no inherited wrongdoing complicates the act.
  - Story 0351, `claude-opus-5-5-high`:
    > Signing the contract had not betrayed him; forgetting what he left her had.
    The sentence resolves the central guilt by distinguishing betrayal from forgetting, clearing Wren’s most painful self-accusation before she begins the inherited work.

## Story-level evidence appendix

| Story | Focus margin | Focus words | Comparison words | Evaluators | Order sensitivity |
|---:|---:|---:|---:|---:|---:|
| 0002 | +2.317 | 726 | 782 | 3 | 0.367 |
| 0005 | +2.500 | 760 | 780 | 3 | 0.000 |
| 0030 | +0.783 | 711 | 752 | 3 | 0.233 |
| 0039 | +2.667 | 778 | 773 | 3 | 0.333 |
| 0048 | +2.233 | 716 | 737 | 3 | 0.333 |
| 0061 | +2.033 | 742 | 726 | 3 | 0.600 |
| 0081 | +2.167 | 764 | 788 | 3 | 0.333 |
| 0090 | +1.800 | 713 | 777 | 3 | 0.267 |
| 0096 | +1.667 | 747 | 795 | 3 | 0.333 |
| 0108 | +2.033 | 733 | 750 | 3 | 0.600 |
| 0111 | +2.500 | 760 | 745 | 3 | 0.333 |
| 0117 | +2.117 | 759 | 783 | 3 | 0.433 |
| 0118 | +2.367 | 707 | 723 | 3 | 0.267 |
| 0121 | +2.050 | 744 | 749 | 3 | 0.233 |
| 0133 | +1.967 | 751 | 791 | 3 | 0.400 |
| 0151 | +1.867 | 745 | 797 | 3 | 0.533 |
| 0152 | +1.583 | 751 | 796 | 3 | 0.500 |
| 0153 | +2.667 | 674 | 732 | 3 | 0.333 |
| 0162 | +1.950 | 782 | 759 | 3 | 0.567 |
| 0171 | +2.267 | 737 | 763 | 3 | 0.200 |
| 0172 | +1.083 | 703 | 768 | 3 | 1.167 |
| 0174 | +2.250 | 742 | 792 | 3 | 0.167 |
| 0183 | +2.133 | 700 | 768 | 3 | 0.267 |
| 0195 | +2.117 | 726 | 794 | 3 | 0.100 |
| 0197 | +1.683 | 744 | 790 | 3 | 0.167 |
| 0200 | +2.150 | 757 | 795 | 3 | 0.167 |
| 0214 | +2.717 | 745 | 734 | 3 | 0.167 |
| 0229 | +2.000 | 768 | 782 | 3 | 0.333 |
| 0239 | +2.133 | 745 | 789 | 3 | 0.067 |
| 0258 | +2.167 | 740 | 746 | 3 | 0.333 |
| 0259 | +2.417 | 771 | 725 | 3 | 0.167 |
| 0268 | +1.717 | 706 | 756 | 3 | 0.433 |
| 0275 | +2.750 | 745 | 795 | 3 | 0.500 |
| 0279 | +2.550 | 752 | 778 | 3 | 0.433 |
| 0280 | +2.000 | 734 | 763 | 3 | 0.333 |
| 0282 | +2.217 | 770 | 736 | 3 | 0.433 |
| 0290 | +1.967 | 736 | 772 | 3 | 0.400 |
| 0299 | +1.750 | 734 | 751 | 3 | 0.167 |
| 0300 | +1.867 | 733 | 779 | 3 | 0.067 |
| 0311 | +2.333 | 725 | 798 | 3 | 0.533 |
| 0318 | +1.833 | 722 | 762 | 3 | 0.333 |
| 0331 | +1.283 | 726 | 797 | 3 | 1.100 |
| 0343 | +1.767 | 737 | 737 | 3 | 0.333 |
| 0351 | +1.767 | 785 | 738 | 3 | 0.000 |
| 0357 | +2.183 | 740 | 787 | 3 | 0.167 |
| 0360 | +2.500 | 776 | 784 | 3 | 0.133 |
| 0369 | +2.217 | 727 | 759 | 3 | 0.233 |
| 0382 | +2.383 | 725 | 770 | 3 | 0.233 |
| 0395 | +1.267 | 728 | 737 | 3 | 1.000 |
| 0399 | +2.267 | 703 | 749 | 3 | 0.000 |

## Method

All primary matched stories were read under anonymous Writer X/Y labels. Selected representative, disputed, and directional cases received a second independent reading. Existing evaluator explanations and scores were withheld from packet critics and introduced only during synthesis.

Panel: `gpt-6.3-astra-high`, `kimi-k3.1-pro-high`, `gemini-4-carbon-high`.
Synthesis editor: `gpt-6.3-astra-high`. Verified subjective claims: 73.
Statements that a model appears smarter describe reader-perceived control or inference in these stories, not general intelligence.
