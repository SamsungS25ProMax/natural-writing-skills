---
name: naturalprose
description: >-
  Write and revise human-grade non-dialogue prose for both project reports and
  academic assignments (alone or paired with humanizer) and fiction story
  narration (paired with naturalwriter and creative-writing). Grounded in
  empirical human burstiness, uneven paragraph geometry, finite-verb endings,
  exact noun stability, and concrete specifics, with zero homoglyphs, fake
  typos, or grammar degradation. Use when drafting or fixing stiff, uniform,
  or AI-sounding exposition, technical reports, essays, or narrative prose.
---

# NaturalProse

Produce clean, publication-grade human non-dialogue prose across project reports, academic assignments, and fiction narration using measurable structural habits from empirical human writing.

## Progressive Loading Map

Load only the reference module(s) needed for the current pass:

| Need | Load Module |
| :--- | :--- |
| Empirical 6-PDF human corpus benchmarks, burstiness targets, finite-verb syntax, noun stability, and connector mechanics | [references/empirical-mechanics.md](./references/empirical-mechanics.md) |
| Report Mode: FYPs, project reports, literature reviews, methodology, results, essays, citations, and calibrated hedging | [references/report-and-assignment-mode.md](./references/report-and-assignment-mode.md) |
| Story Narration Mode: non-dialogue beats around dialogue, POV grounding, killing atmospheric `-ing` tails and epithet cycling, hard scene stops | [references/story-narration-mode.md](./references/story-narration-mode.md) |
| Quantitative stylometric self-check, blind subagent judge templates (Report & Story), and skill compatibility/precedence matrix | [references/prose-audit-and-judges.md](./references/prose-audit-and-judges.md) |

## Core Empirical Rules

1. **Drive Sentence Burstiness and Paragraph Asymmetry.**
   - Target a mean adjacent sentence-length jump (`|Δ|`) of **8 to 12 words** across consecutive sentences. Pair short 5 to 9 word declarative anchors with fuller 22 to 32 word sentences carrying concrete detail, data, or reasoning; break up uniform 18 to 24 word monotone runs.
   - Vary paragraph geometry deliberately: mix 1 to 2 sentence anchor paragraphs with 5 to 8 sentence developed blocks. Never stack 4+ identical-sized paragraphs in a row.
2. **End Clauses on Finite Verbs.**
   - Keep trailing participial `-ing` riders (`highlighting`, `underscoring`, `ensuring`, `demonstrating`, `reflecting`, `fostering`, `casting`, `leaving`) at **<= 0.3 per 1,000 words** (near zero). Split tacked-on commentary into a second finite-verb sentence or cut it.
3. **Eliminate Structural AI Crutches.**
   - Keep **zero** em-dash prose crutches (`U+2014`), near-zero copula avoidance (`serves as`, `stands as`, `plays a key role`), zero `"not X, but Y"` narration contrasts (rare justified factual corrections in reports only), zero decorative abstract triads, and zero `"Overall, these findings..."` or bow-tie moral closers.
   - End paragraphs, sections, and scenes on the final data point, limitation, concrete physical action, or unresolved detail.
4. **Lock Exact Noun Stability and Plain Precision.**
   - Repeat exact technical terms, systems, metrics, and character names; drop synonym-cycling and epithet-cycling (`the taller man`, `the framework` -> `the solution`).
   - Favor plain copulas (`is`, `was`), direct connectors or mid-sentence pivots (`"This method, however,..."`), concrete specifics, and calibrated hedges (`may`, `often`, `usually`, `fairly`) ahead of inflated prestige lexicon (`delve`, `pivotal`, `testament`, `underscore`, `seamless`, `robust`).
5. **Strict Integrity Rule.**
   - Never use homoglyph character swaps, invisible Unicode characters, deliberate typos, broken grammar, or paraphraser word-spinning. Every revision must preserve factual accuracy and keep prose clean and publication-grade.
6. **Ask Before Guessing.**
   - When scope, target audience/register, citation style, length target, fixed technical terminology, or fiction POV/tense is unspecified and would materially change the draft, state a brief default assumption and ask only the essential clarifying questions in one compact turn before writing.

## Dual-Mode Execution Workflow

### Mode A: Reports, Assignments & Technical Writing
1. **Calibrate Scope:** Confirm section purpose, academic/technical register, citation format, and locked terminology (ask once if missing).
2. **Load Modules:** Read [references/empirical-mechanics.md](./references/empirical-mechanics.md) and [references/report-and-assignment-mode.md](./references/report-and-assignment-mode.md).
3. **Draft:** Write with concrete data/specifics, stable terms, 8 to 12 word adjacent sentence jumps, uneven paragraph geometry, finite-verb endings, and hard stops.
4. **Audit:** Run the Quantitative Self-Check in [references/prose-audit-and-judges.md](./references/prose-audit-and-judges.md). For full sections or revision requests, spawn a blind subagent using **Judge Template A** (cap at 2 revision rounds). Optionally finish with a light `humanizer` phrase sweep while protecting burstiness and exact terms.

### Mode B: Story Narration (Non-Dialogue Prose)
1. **Calibrate POV & Voice:** Confirm POV, tense, genre tone, and canonical character names alongside `naturalwriter`.
2. **Load Modules:** Read [references/empirical-mechanics.md](./references/empirical-mechanics.md) and [references/story-narration-mode.md](./references/story-narration-mode.md).
3. **Draft Narration:** Shape non-dialogue beats around dialogue with rhythmic jumps, finite verbs, stable names/pronouns, grounded sensory detail, zero essay connectors, and hard scene stops.
4. **Audit:** Run the Quantitative Self-Check in [references/prose-audit-and-judges.md](./references/prose-audit-and-judges.md). For full chapters or revisions, spawn a blind subagent using **Judge Template B** (cap at 2 total critique rounds across stacked skills). Protect every item on `naturalwriter`'s Keep List.

## Compatibility With Other Skills

- **Reports / Assignments (`naturalprose` alone OR `naturalprose` + `humanizer`):** `naturalprose` drives structure, burstiness, paragraph geometry, noun stability, and section-specific drafting; `humanizer` provides optional final surface-level AI-phrase cleanup. Never load `naturalwriter` or `creative-writing` for academic reports.
- **Stories (`naturalprose` + `naturalwriter` + `creative-writing`):** `creative-writing` owns workflow, outlining, KB/canon (`story-memory`), and editorial stages; `naturalwriter` owns dialogue, character psychology/aliveness, L2/cross-cultural voices, and genre/NSFW dynamics; `naturalprose` owns **non-dialogue narrative prose** (rhythm jumps, paragraph asymmetry, finite-verb endings, exact noun stability, concrete grounding, and hard scene stops). See [references/prose-audit-and-judges.md](./references/prose-audit-and-judges.md) for full conflict precedence.
