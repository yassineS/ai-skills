# Principles of stylistic scientific writing

These principles are distilled from a corpus of 32 journal article excerpts curated by Jeremiah Hendren (hendrenwriting.com/showcase), drawn from biology, computer science, and ecology — the disciplines that meet in bioinformatics. The corpus includes Watson & Crick, Dawkins, Nowak, Alberts, Lamport, Knuth, Brooks, Minsky, Cohen, May, and other writers whose papers are admired both for their science and their prose.

The principles are descriptive, not prescriptive. They name what these writers do — and use that as a benchmark for what is achievable.

---

## 1. Open bottom-up, not top-down

The strongest cross-cutting pattern in the corpus. Almost no excerpt opens by announcing a research gap. Instead, the opening grounds the reader in something concrete before introducing the abstract:

- A concrete instance — "Foxes and rabbits race against each other in two senses." (Dawkins & Krebs)
- An everyday observation — "People who are stressed over long periods tend to look haggard..." (Epel et al.)
- A surprising fact or statistic — "the human body is home to far more than human cells: we harbor at least 100 trillion (10¹⁴) microbial cells..." (Clemente et al.)
- A historical anecdote — "Several hundred years ago logarithm tables were protected by fingerprinting them." (Boneh & Shaw)
- A vivid scene — "Of all the monsters who fill the nightmares of our folklore, none terrify more than werewolves..." (Brooks)
- A direct address — "Imagine that we want to build a system that can classify images as containing, say, a house, a car, a person or a pet." (LeCun et al.)

The pattern: start with what the reader can already picture or already cares about. Lift them from concrete to abstract over the first paragraph.

What this is NOT: "Recent advances in X have generated significant interest. However, several gaps remain in our understanding of Y." That is top-down framing — abstract noun first, no person or thing for the reader to hold onto.

## 2. Set up a tension within the first paragraph

Once the reader is grounded, name the tension that the paper resolves. Common templates from the corpus:

- *Expected X, but actually Y.* "Evolution is based on a fierce competition between individuals and should therefore only reward selfish behavior. ... Yet we observe cooperation on many levels of biological organization." (Nowak)
- *Known Y, unknown how.* "Numerous studies demonstrate links between chronic stress and indices of poor health... Nevertheless, the exact mechanisms ... are not well known." (Epel et al.)
- *Old approach works for X, but breaks for Y.* "This approach has worked well for simple computations. ... But can this classical framework scale up...?" (Richards et al.)
- *Theory says X, practice says Y.* "Cryptographic theory has provided a potentially invaluable notion... Unfortunately, theoretical work often seems to gain provable security only at the cost of efficiency." (Bellare & Rogaway)

Tension is what makes a reader want to keep reading. Without it, the paper is a report. With it, the paper is an argument.

## 3. Use sustained metaphor as conceptual scaffolding

The strongest metaphors in the corpus carry across multiple sentences and shape the paragraph's logic:

- Cohen on food webs: "road-maps through Darwin's entangled bank" → "Like maps of unfamiliar ground" → "Just as any map omits details, most published webs omit..." Three references to the map metaphor across three sentences. The metaphor structures the argument.
- Dawkins & Krebs: submarine designers → fox lineage. The submarine-ship arms race is the conceptual anchor for evolutionary co-adaptation.
- Lamport's Byzantine Generals: an entire military scenario narrated to ground a distributed-systems failure model.
- Knuth's "literate programming": the literature metaphor reframes the whole enterprise.

Metaphor is not decoration. A good metaphor is an inference engine — it lets the reader predict where the argument is going. Use it when there's a familiar mental model the reader already has that maps onto your unfamiliar one. Don't use it when the surface similarity is just decorative.

## 4. Commit to claims; reserve hedging for genuine uncertainty

In the corpus, hedging words ("may", "might", "suggests", "indicates", "possibly") appear at roughly 0.3 per 100 words in biology, 0.6 in CS, 1.5 in ecology — modest by any measure. The corpus authors commit:

- Watson & Crick: "We wish to put forward a radically different structure..." Not "We tentatively propose that there may be a possible alternative structure that could potentially be..."
- Knuth: "I believe that the time is ripe for significantly better documentation of programs..."
- Minsky: "My answer is that those efforts failed because meaning is not a single thing."
- Bennett: "We describe a related but simpler EPR scheme and, without invoking Bell's theorem, prove it secure..."

Hedge only where the claim genuinely calls for it (preliminary evidence, contested terrain, limited sample). Pile-up hedging ("may possibly suggest that perhaps...") reads as evasion, not modesty.

## 5. Build sentences around concrete subjects and active verbs

The default is: a named entity does something. Not: an abstract process is undergone.

- "Foxes and rabbits race." — not "Inter-species coevolutionary dynamics constitute a process whereby..."
- "Cells cooperate in multi-cellular organisms." — not "Cellular cooperation is observed in multi-cellular organisation."
- "Bob authenticates himself to the PKG..." — not "Authentication is performed against the PKG..."
- "The recombination machinery also repairs damage..." — animated process, not "Damage is repaired by recombinational mechanisms."

Nominalisations (turning verbs into nouns: "investigation", "characterisation", "regulation") slow the sentence and obscure who does what. Biology naturally has many noun-form domain terms ("transcription", "replication") — those are fine because they are the things being discussed. The problem is stacking abstract nominalisations where the verb form would be clearer.

## 6. Vary sentence length deliberately

Within a single excerpt, sentence lengths typically range from 6-8 words to 35+ words. Standard deviation within an excerpt is often 8-15 words. The variance creates rhythm:

Nowak (on cooperation): "Genes cooperate in genomes. Chromosomes cooperate in eukaryotic cells. Cells cooperate in multi-cellular organisms." — three short hammer-blow sentences in a row. Then he extends with a longer contrast sentence.

Dawkins & Krebs hammer a short sentence between two longer ones: "But there is another kind of race, on a different time scale." (12 words, surrounded by 30+ word sentences.)

Short sentences punctuate. Long sentences develop. The error is uniformity — either uniformly short (clipped, robotic) or uniformly long (suffocating).

## 7. Match voice to topic, not to a "no passive" rule

Passive voice rates in the corpus are low (around 1% of words) but non-zero. Where passive appears, it's appropriate:

- Methods passages where the agent is irrelevant: "Gels were cast between glass plates... The plates were separated by Perspex side pieces 3 mm thick..." (Southern, on the Southern blot procedure.) Any competent technician would do the same — the agent doesn't matter, the procedure does.
- Where the receiver of the action is the topic: "Several hundred years ago logarithm tables were protected by fingerprinting them." (Boneh & Shaw.) The topic is "logarithm tables", so they go in subject position even though they're acted upon.

The principle is: put the topic in subject position. If the topic is the actor, use active voice. If the topic is the thing acted upon, passive is correct. The "always active" rule mis-states the actual reason active voice is usually better — which is that the topic is usually the actor.

## 8. Create cohesion by repeating key nouns

Pronoun chains and thesaurus substitutions are common mistakes. The corpus authors repeat their key terms — sometimes in every sentence:

- Nowak: "cooperation" appears in 6 of 7 sentences of the excerpt.
- Cohen: "food webs" / "webs" / "maps" repeat constantly.
- Knuth: "program(s)" recurs throughout.

Repetition signals to the reader: this is the topic, hold it in mind. Substitutes ("the aforementioned phenomenon", "such organisms", "these results") force the reader to resolve a reference where a plain noun would have been clearer.

Use pronouns only when the antecedent is unambiguous and adjacent. Use synonyms only when the variation is genuinely needed.

## 9. Use posed questions to signal direction

Used sparingly, a direct question drives the reader forward:

- Minsky: "...how can computers accomplish such things when philosophers struggle endlessly to understand what 'meaning' means?"
- Lloyd: "The question is, When?" (a one-fragment question for emphasis)
- May: "what happens when a population feeds at more than one trophic level (omnivory)?"

Questions work because they make the reader briefly hold an unanswered thought. Don't over-use them — one per opening paragraph is usually enough.

## 10. Roadmap sentences come after the hook, and they specify substance

When the corpus authors do tell the reader what's coming, they do it concretely:

- Bennett: "We describe a related but simpler EPR scheme and, without invoking Bell's theorem, prove it secure against more general attacks, including substitution of a fake EPR source. Finally we show our scheme is equivalent to the original 1984 key distribution scheme of Bennett and Brassard..."
- Jablonka & Lamb: "In what follows we will first look at how the definitions of epigenetics have changed during the past half century... We will then consider the practical importance of epigenetics in medicine, agriculture, and ecology and, finally, look at the implications..."

These roadmaps name the substance — what scheme, what claim, what implications. They do not say "this paper will be organised as follows: Section 2 reviews the literature, Section 3 presents methods..." (That's a table of contents, not a roadmap.)

Roadmaps come after the hook, not before it.

---

## Bioinformatics-specific adaptations

The user's domain — bioinformatics — sits at biology, genetics, ecology, and computer science. Each contributes a slightly different stylistic disposition:

- **Biology** prefers concrete biological subjects acting on biological objects, with sustained metaphors carrying conceptual load.
- **CS** leans more personal ("I believe", "My answer is", "we describe") and uses concrete scenarios (Alice and Bob, generals around a city).
- **Ecology** favours visual metaphors (food webs as maps) and grounded examples before generalising.

For bioinformatics specifically:

- Open with the biological phenomenon — a phenotype, a disease, an evolutionary puzzle, a real dataset, a specific organism. Not with the computational method.
- Use the CS habit of concrete scenarios when explaining algorithms or pipelines (e.g. "Consider a single read of length 150 bp...").
- Use the biology habit of animated process descriptions when explaining biological processes (e.g. "the polymerase walks along the template, occasionally stalling...").
- Hold computational vocabulary close to its biological referent — name the gene, the species, the tissue, the cell type. Don't let the prose float at the level of "the data" when "the 1,247 single-cell transcriptomes from human cerebellum" is available.
- Be honest about uncertainty in biology while being precise about claims in the computational pipeline. Hedging is appropriate for biological inference (because biology is noisy) and inappropriate for computational claims (because the pipeline either does the thing or doesn't).

---

## Anti-patterns to avoid

These show up in journeyman scientific writing and are absent from the corpus:

- Generic "research gap" openers: "There has been much research on X but little is known about Y..."
- Verbose self-reference: "The aim of the present study is to investigate the effects of..."
- Triple-stacked nominalisations: "the determination of the characterisation of the regulation of..."
- Pronoun chains where a repeated noun would be clearer
- Hedging chains: "may possibly suggest that perhaps..."
- Stock transition pile-ups: "However, furthermore, moreover, in addition..."
- Throat-clearing first paragraphs that delay the actual content
- Passive voice used as default rather than for topic-control
- Long noun phrases as sentence subjects ("The implementation of the proposed methodology...")
- Phrases that announce work rather than do it ("It should be noted that...", "It is important to recognise that...")
