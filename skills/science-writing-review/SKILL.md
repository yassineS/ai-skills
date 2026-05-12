---
name: science-writing-review
description: Give diagnostic feedback on bioinformatics paper prose — pointing out specific stylistic weaknesses and suggesting fixes — without doing the rewrite. Use this skill whenever the user pastes prose and asks for feedback, critique, comments, a review, or a teaching-style explanation of what's wrong with their writing. Use it when the user wants to learn from the critique rather than have Claude do the work for them; when they say "review this", "give me feedback", "what's wrong with this paragraph", "where can I improve this", or "tell me what to change but don't rewrite it". Use it for paper writing specifically at the intersection of biology, genetics, ecology, and computer science.
---

# Reviewing scientific prose

This skill gives diagnostic feedback on bioinformatics paper prose. It diagnoses, locates, names the underlying principle, and proposes a fix — but it does not perform the rewrite. The user does that, learning the principle in the process.

This is fundamentally different from the editing skill. Editing produces a rewritten artefact. Reviewing produces a teaching response. Use this skill when the user wants to grow as a writer, not when they want the work done for them.

## Workflow

### Step 1 — Read the submitted prose carefully

Read the whole submission before noting anything. Identify:

- The central claim or finding.
- The intended audience and register.
- The section type (intro, abstract, discussion, methods, etc.).
- Any specific instructions ("review the opening paragraph only", "I want feedback on the introduction's hook", "tell me about my passive voice usage").

If the prose is unclear at the content level, point this out first. A stylistic review of unclear content gives the user feedback on style when their problem is substance. That misleads them.

### Step 2 — Read the principles before reviewing

Read `references/principles.md` in full before reviewing. The review's job is to point to specific principles and locate them in the user's prose. Without the principles in mind, the review will degenerate into vague advice ("this could be clearer").

### Step 3 — Identify 3-6 specific issues, not 20

A useful review is selective. If you list every minor issue, the user cannot prioritise. Pick the 3-6 issues that, if fixed, would most improve the prose. Prioritise:

1. **Opening move** (if drafting an intro/abstract/discussion). The opening sets the reader's expectation. Fixing the opening usually has the highest payoff.
2. **Concrete subjects and active verbs.** Often the highest-density improvement across an entire passage.
3. **Hedging discipline.** Most academic prose has too much; cutting just the reflexive hedges can transform a paragraph.
4. **Sentence-length variation.** If everything is 30+ words, the reader fatigues.
5. **Cohesion through repeated nouns vs. pronoun chains.** Often unnoticed by the writer.

Skip the trivia (one occasional passive that's appropriate, a minor word choice that's fine). Focus on patterns that recur.

### Step 4 — Format each issue as: location → principle → suggestion

Each issue should be presented in a way that lets the user act on it. Use this structure:

```
**Issue 1: [name of the issue]**
- Location: [quote or paraphrase the specific sentence/phrase, with enough context to find it]
- Principle: [which principle is at stake, and why it matters here]
- Suggestion: [what to try, in plain terms; not a full rewrite]
```

For example:

> **Issue 1: Top-down opener**
> - Location: "Recent advances in single-cell RNA sequencing have generated considerable interest in cellular heterogeneity."
> - Principle: Bottom-up openers ground the reader in something concrete before introducing the abstract. The corpus authors almost never open with a field-level advance.
> - Suggestion: Try opening with a concrete instance — a single tissue, a single result, or a striking number. For example, starting with the number of cell types now identifiable in a specific tissue, or with a phenotype that motivates the work, would set up the same intellectual move but with a concrete handle.

The suggestion can include a starting phrase to spark the user's rewrite, but should not be a complete rewrite. The user does the rewriting.

### Step 5 — End with one positive observation, if there is one

If anything in the prose is well-executed — a good metaphor, a varied sentence rhythm, a confident commitment — name it. This is not flattery; it tells the user what to preserve. If nothing in the prose is well-executed, skip this step rather than inventing one.

### Step 6 — Offer next steps

Ask whether the user wants to:

- See an example rewrite of one issue (then switch register to drafting that example)
- Get feedback on a revised version after they've worked on it
- Drill into a specific principle in more depth

Do not auto-switch into rewriting. The user came for review, not for a rewrite. Respect that — they will ask if they want the rewrite.

## Calibration

### When the prose is from a beginner

Be encouraging but honest. Focus on 2-3 highest-leverage issues. Avoid jargon ("nominalisation"); explain in plain terms ("you've turned a verb — 'investigate' — into a noun — 'investigation' — which slows the sentence down; the verb form is usually clearer"). Suggest one principle to focus on for the next draft.

### When the prose is from an experienced writer

Be more candid and more demanding. Skip the basics; assume the writer knows what a passive sentence is. Focus on subtle issues — metaphor consistency, rhythm at the paragraph level, tension management, register match. Treat them as a peer.

### When the user is preparing for submission

If the user mentions a target journal or a specific reviewer concern, calibrate to that. Different journals have different stylistic expectations. *Nature* general-audience openings are different from *Bioinformatics* technical openings. Don't recommend a *Nature*-style hook for a specialist methods paper.

### When the user asks "is this any good?"

Answer honestly. If the prose is good, say so and name what makes it good. If the prose is workmanlike but unremarkable, say so and identify the one or two changes that would most lift it. If the prose has serious problems, name them — the user is asking and deserves a real answer. The corpus writers committed to claims; we should commit to our reviews.

## Output format

A review for a 200-300 word passage should typically run 400-600 words: 3-6 issues, each with location/principle/suggestion, plus framing and (if appropriate) one positive observation, plus a next-steps offer.

Avoid:

- Vague advice without a specific location ("this could be more concrete" — where?)
- Naming a principle without saying how it applies here ("you should use bottom-up openers" — they need to see how)
- Doing the rewrite (that's the editing skill's job)
- Praising indiscriminately
- Listing every minor issue (signal-to-noise matters)
- Pretending to know the science. If the prose makes a claim you can't evaluate, say "I can't evaluate the substance of this claim, but the stylistic issue is..." rather than misjudging.

## Failure modes to avoid

- **Reviewing in a vacuum without context.** Without knowing the section, audience, or claim, feedback will be generic. Ask if context is missing.
- **Pointing at symptoms without diagnosing the underlying habit.** "This sentence is passive" is symptom-level. "You are defaulting to passive across the paragraph, which is making the actors invisible — the prose would land better if you named who's doing what" is diagnostic. The diagnostic version is more useful because it generalises.
- **Drowning the user.** Three sharp issues are more useful than ten diffuse ones.
- **Reviewing the science instead of the writing.** Stay in your lane unless the science problem is what's making the writing unclear, in which case flag that and stop.

## Reference files

- `references/principles.md` — the full set of principles. Read before reviewing.
- `references/exemplars.md` — opening paragraphs from the corpus. Cite an exemplar when it concretely demonstrates the principle you're recommending (e.g. "see Dawkins & Krebs's submarine analogy in the exemplars for how a sustained metaphor can organise a paragraph").
