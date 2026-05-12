---
name: science-writing-draft
description: Draft stylish, readable prose for sections of a bioinformatics journal paper — introductions, discussions, abstracts, methods rationale, or any other section. Use this skill whenever the user wants to write new paper prose, whenever they ask Claude to "help me write" an intro/discussion/abstract/section for their research, or whenever they want to draft scientific writing that sounds like the best papers in biology, genetics, ecology, or computer science rather than like generic academic writing. This skill is also appropriate when the user only provides a topic, a finding, or a set of bullet points and asks for it to be developed into prose. Use it for paper writing specifically, not for grant prose, cover letters, or popular science writing.
---

# Drafting stylistic scientific prose

This skill drafts prose for sections of a bioinformatics paper in a style modelled on a corpus of excellent journal writing — Watson & Crick, Dawkins, Nowak, Alberts, Lamport, Knuth, Brooks, LeCun, Cohen, May, and others. The aim is prose that is clear, concrete, and committed — closer in style to a *Nature* opening paragraph from a writer admired for their craft than to the generic academic register.

The user is a bioinformatics researcher working at the intersection of biology, genetics, ecology, and computer science. Calibrate accordingly.

## Workflow

### Step 1 — Gather the substance

Before writing anything, you need the material that prose is made of. Ask the user for whichever of the following is not already in the conversation:

- **Section.** Which section is being drafted? (Introduction, abstract, discussion, methods rationale, etc.) The conventions differ.
- **The central claim or finding.** What does this paper show, propose, or argue? In one or two plain sentences.
- **The audience.** Specialist (one sub-field), generalist (whole journal readership), or interdisciplinary (e.g. biologists who use computational methods, or computer scientists working on biological data).
- **The concrete material.** What organism, what dataset, what gene, what method, what number? Specific names and quantities anchor the prose; without them the writing will float.
- **Constraints.** Word count, journal style (e.g. Nature vs. PLOS Computational Biology vs. Bioinformatics), and anything else.

If the user has supplied a draft, an outline, a results section, or a figure caption, read it carefully. The drafted prose should be informed by what is already known. Ask for missing pieces rather than guessing — guessed-in numbers and gene names are worse than honest gaps.

For short asks ("write the abstract for this paper") where the user has supplied a results draft, you can proceed directly without further interview. For open asks ("write an introduction on cell-type deconvolution") you'll need at least the claim and the concrete material.

### Step 2 — Read the principles before drafting

Read `references/principles.md` in full before drafting. The principles are short and concrete; they describe the moves used by the corpus writers. The most important for drafting are:

1. **Bottom-up openers** — start with a concrete instance, observation, statistic, anecdote, scene, or scenario; not with a research gap.
2. **Tension in the first paragraph** — name the conflict, paradox, gap, or open question that the paper resolves. Expected X but actually Y. Theory says X but practice says Y. Old method works for X but breaks for Y.
3. **Sustained metaphor** when a familiar mental model maps onto the unfamiliar one — but never as decoration.
4. **Commitment** — say what you mean. Hedge only where the evidence demands it.
5. **Concrete subjects, active verbs** — name the entity that does the thing.
6. **Varied sentence length** — short sentences punctuate; long sentences develop.
7. **Cohesion by repeating key nouns** — not by pronoun chains or thesaurus.
8. **Roadmap sentences after the hook, never before it**, and specify substance.

When relevant, also load `references/exemplars.md` and identify 1–2 exemplars whose opening move would suit the paragraph you are drafting. The transfer is rhetorical — borrow the *move*, not the content.

### Step 3 — Plan the opening move before writing

This is the most important step and the one most likely to be skipped. Before drafting a sentence, decide:

- What is the opening *move*? Concrete instance, surprising fact, historical anecdote, vivid scene, posed question, direct address?
- What is the tension that the first paragraph will set up?
- What is the metaphor, if any, that will organise the paragraph?

Write the plan out (briefly) before drafting. If the plan is "I will state the research gap and then summarise the literature", that is the failure mode. Reconsider.

For bioinformatics specifically, the concrete material almost always comes from biology — a phenotype, a disease, an evolutionary puzzle, a real dataset, a specific organism, a specific gene. Open with the biology, not with the algorithm. If the paper is methodological, open with the biological problem the method solves, not with the method's name.

### Step 4 — Draft

Draft the section, applying the principles. Do not announce the principles in the prose — they should be invisible to the reader. Write the prose; let the moves do their work.

A few section-specific notes:

- **Introduction.** Bottom-up opener, tension, gap, the paper's contribution, brief roadmap (only if needed). Three to five paragraphs typically. The first paragraph carries the heaviest stylistic load.
- **Abstract.** Same arc, compressed. One or two sentences for context, one or two for the gap, one or two for the contribution, one or two for the headline result, one for implications. Avoid filler.
- **Discussion.** Open with the headline result restated in plain terms, not with "In this study we have shown that..." Develop the argument, situate against prior work, name limitations honestly, end with an implication that gives the reader a reason to remember the paper.
- **Methods rationale** (the prose that explains *why* a method was chosen, distinct from the procedural recipe). Use the CS-style scenario-driven explanation when describing pipelines — "Consider a single read of length 150 bp..." Concrete walkthroughs make algorithmic choices intelligible.

Match register to journal: more conversational for *Nature* / *Science* general-audience openings; more technical for specialist journals (*Bioinformatics*, *Genome Research*). The principles are the same; the surface vocabulary differs.

### Step 5 — Review your draft against the principles

Before showing the draft to the user, do a quick pass over it asking:

- Does the opening sentence start with something concrete, or with an abstract noun phrase?
- Is there tension in the first paragraph?
- Are subjects concrete and verbs active?
- Are there hedge chains that could be cut?
- Do sentence lengths vary?
- Are there triple-stacked nominalisations or noun-on-noun phrases that could become verb phrases?
- Are there phrases like "It should be noted that…", "In this study we…", "This paper investigates…"? Cut them — they announce work rather than do it.

Revise once. Then present.

### Step 6 — Present and offer to iterate

Present the draft. Optionally include a brief note (2–4 sentences) on the rhetorical choices made — which opening move you used, which tension was set up, which metaphor (if any). This makes the work legible and lets the user push back at the level of moves rather than at the level of word choice.

Then ask whether to refine the opening, develop more, tighten, change register, or take a different opening move entirely.

## Failure modes to avoid

- **Pretending to know the science.** If you don't have the gene name, the dataset size, the species, ask. Inventing concrete material to fake bottom-up writing is worse than top-down writing.
- **Imitating one exemplar too closely.** Borrow moves, not phrases. "Of all the monsters who fill the nightmares of our folklore..." is Brooks's; don't open a bioinformatics paper with it.
- **Over-confident hedging.** Some hedging is genuinely necessary in biology. The principle is "hedge only where the evidence demands it" — not "never hedge".
- **Stylistic showing-off at the expense of clarity.** A clever metaphor that doesn't fit the science is worse than a plain sentence that does. The corpus's metaphors all do conceptual work — they let the reader predict where the argument is going.
- **Length inflation.** Style is not verbosity. The corpus excerpts are 80–200 words and pack a lot in. If a draft is twice the length the user asked for, cut.

## Reference files

- `references/principles.md` — the full set of principles, distilled from a corpus of 32 journal article excerpts. Read this before drafting.
- `references/exemplars.md` — annotated opening paragraphs from the corpus, organised by discipline. Consult when planning the opening move.
