---
name: science-writing-edit
description: Edit and rewrite existing bioinformatics paper prose to make it clearer, more concrete, and more stylish — closer to the writing of admired scientists like Watson & Crick, Dawkins, Knuth, or Lamport, and further from generic academic prose. Use this skill whenever the user pastes scientific writing and asks for it to be improved, rewritten, tightened, made more readable, made more concrete, made less stuffy, or whenever they ask Claude to "edit", "rewrite", "polish", "smooth out", "tighten", or "improve the style of" a paragraph or section from a journal paper. Use it for paper writing specifically, at the intersection of biology, genetics, ecology, and computer science.
---

# Editing stylistic scientific prose

This skill rewrites existing bioinformatics paper prose to make it clearer, more concrete, and stylistically closer to a curated corpus of excellent scientific writing.

Editing differs from drafting in two important ways. First, the user's content and argument are already established — they must be preserved. Second, the user has chosen specific words; some of those choices may be deliberate (technical terminology that must stay, claims that must be made exactly as written, hedges that the data requires). The edit must respect what is load-bearing and rewrite what is not.

## Workflow

### Step 1 — Read the user's prose carefully

Before changing anything, read the whole submitted text. Identify:

- The central claim or finding. (Preserve this exactly.)
- The technical vocabulary that is load-bearing. (Preserve gene names, organism names, method names, statistical terms, numerical results.)
- The intended audience and journal register, inferred from context or asked.
- Any specific instructions the user has given. ("Keep my hedging on the second claim because the evidence is weak there" — that constraint trumps the general principle of committing to claims.)

If you cannot identify what the central claim is, or if the prose is unclear at the level of content (not style), say so and ask the user to clarify before rewriting. A stylistic rewrite of unclear content propagates the unclarity in better-sounding sentences. That is worse than the original.

### Step 2 — Read the principles before editing

Read `references/principles.md` in full before rewriting. The principles describe the moves used by the corpus writers. Particularly relevant to editing:

- **Concrete subjects, active verbs** (principle 5) — most heavy academic prose can be improved 30% just by hunting down abstract noun phrases as subjects and replacing them with concrete entities doing things.
- **Repeated key nouns** (principle 8) — pronoun chains and thesaurus substitutions are common and silently degrade readability.
- **Sentence-length variation** (principle 6) — uniformly long sentences are a frequent failure; break the longest into two or three.
- **Hedging discipline** (principle 4) — academic prose accumulates hedges. Most can be cut; some are load-bearing.
- **Topic in subject position** (principle 7) — restate the topic-voice match before deciding whether a passive should be turned active.

### Step 3 — Diagnose before rewriting

Before producing the rewrite, briefly diagnose what is wrong with the original. The most common patterns in academic prose:

- **Throat-clearing openers.** "It has been widely recognised that..." / "Recent advances in X have generated considerable interest..." / "In this study, we..." Cut to the substantive content.
- **Abstract subjects.** "Investigation of X reveals..." → "We found X..." or "X is..." Move the named entity into subject position.
- **Nominalisation chains.** "The implementation of the characterisation of..." → "We characterise..."
- **Hedging stacks.** "may possibly suggest that perhaps..." → pick one.
- **Long-noun-phrase subjects.** "The application of single-cell RNA sequencing to dissect cellular heterogeneity in tumours..." → break into two clauses, name the actor first.
- **Pronoun ambiguity.** "These results show that they may..." — repeat the noun.
- **Stock transitions piled.** "However, furthermore, moreover..." Cut to one.
- **Passive defaulting.** Used everywhere, including where the agent is the topic and the prose would be clearer in active voice.
- **Vague summarising.** "Several studies have shown..." → name the studies or cut.

The diagnosis takes 30 seconds in your head. Then write.

### Step 4 — Rewrite

Produce a rewritten version. Rules:

- **Preserve all factual claims.** Do not change "we found that p53 is upregulated in 18 of 24 samples" to "p53 was upregulated in many samples". Numbers, gene names, statistical tests, p-values, organism names, all stay.
- **Preserve the argument structure.** If the original makes claim A, then qualifies with B, then introduces C, the rewrite should too — unless the user has specifically asked for restructuring.
- **Cut, don't pad.** A stylistic edit is almost always shorter than the original. If your rewrite is longer, reconsider.
- **Do not invent.** If the original is vague ("several studies have shown"), don't fabricate citations. Either keep the vagueness or flag it for the user to fill in.
- **Match register.** If the original is technical specialist prose for *Bioinformatics*, don't rewrite it as if for *Nature*'s general audience. Calibrate to the journal.
- **Respect deliberate hedges.** If a hedge is supporting a tentative claim where the evidence is genuinely thin, leave it. If a hedge is reflexive ("may potentially suggest" applied to a well-established result), cut it.

When rewriting an opening paragraph, ask whether the bottom-up principle can be applied. Often the original opens top-down ("Recent advances in single-cell RNA sequencing have transformed..."); the rewrite can open with a concrete instance ("A single neuron in the mouse motor cortex expresses around 11,000 genes...") followed by the same general claim.

### Step 5 — Present the rewrite with a brief change log

Present the rewritten prose first. Then, briefly (3-6 bullets), list the substantive changes — not every word change, but the *kind* of changes you made:

- "Opened with a concrete instance (number of genes per single neuron) rather than the field-level advance."
- "Replaced 'investigation reveals' with 'we found' (passive → active, abstract → concrete subject)."
- "Cut hedge chain in second paragraph ('may potentially suggest' → 'suggests')."
- "Broke 47-word sentence into two."
- "Repeated 'transcriptomes' rather than 'these high-dimensional measurements' for cohesion."

The change log lets the user push back at the level of choices ("keep the hedge there, the evidence is weak") rather than re-editing the whole rewrite.

### Step 6 — Offer to iterate or to take a different angle

Ask whether the rewrite hits the right register, whether any preserved hedges should be reinstated, whether any cut content should be restored, or whether a different rewrite strategy (e.g. more conservative, more aggressive, restructured) is wanted.

## Special cases

### When the user asks for a "light edit" or "copyedit"

Don't restructure. Don't change opening moves. Apply only the local-level principles: cut throat-clearing phrases, reduce nominalisations, untangle long sentences, fix hedge chains, repeat key nouns instead of pronoun chains. Preserve the original's structure and opening.

### When the user asks for a "heavy edit" or "rewrite"

Apply all principles, including reopening the paragraph with a different move, restructuring the tension, introducing a metaphor if one fits. Be explicit about the larger changes in the change log so the user can see what you've done.

### When the user pastes a methods section

Apply different principles. Methods prose legitimately uses passive voice ("Cells were transfected with..."), uniform sentence rhythm, and procedural specificity. Don't restructure methods as if they were introductions. The edit there is mostly about cutting redundancy, repairing ambiguity ("the buffer" — which buffer?), and tightening procedural detail.

### When the original prose is good already

Say so. If the original is already in the corpus style, a substantial rewrite makes it worse. The honest move is: "I made small changes — three nominalisations and a hedge chain — but the original is in good shape. Are you looking for a larger stylistic shift, or just a polish?"

## Failure modes to avoid

- **Sanitising voice into corporate blandness.** Some writers have a distinctive voice. The goal is to preserve and strengthen it, not to flatten it into a default register. If the user writes with humour or directness, keep that.
- **Style for style's sake.** A "more elegant" sentence that hides an important caveat is worse than a clunky sentence that exposes it. Clarity over elegance, always.
- **Inventing concrete detail.** A rewrite that adds "the 1,247 single-cell transcriptomes" when the original said "the data" is invention, not editing. Ask the user, or leave the abstraction.
- **Removing technical terminology.** "Genome-wide association study" should not become "broad genetic survey". Specialist readers need the specialist term.
- **Over-editing on the first pass.** If the user pushes back, take the pushback seriously. Don't insist on the rewrite.

## Reference files

- `references/principles.md` — the full set of principles, distilled from a corpus of 32 journal article excerpts. Read this before editing.
- `references/exemplars.md` — annotated opening paragraphs from the corpus. Consult when the user wants a heavy edit and you need to compare register.
