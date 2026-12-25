<!-- FILE: naturalprose/SKILL.md -->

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

---

<!-- FILE: naturalprose/references/empirical-mechanics.md -->

# Empirical Mechanics of Human Prose

Statistical prose rules derived from a 6-PDF, 67,000+ word forensic audit across student reports, pure-human baselines, and peer-reviewed publications. All seven core structural laws transfer across nonfiction reports and fiction narration; mode-specific numeric overrides (such as zero essay connectors and zero `"not X, but Y"` narration contrasts in fiction) are explicitly marked below.

---

## 1. Core Principle: Zero Shortcuts, 100% Real Prose Craft

Authentic human prose is structurally uneven, concrete, and grammatically clean.

### What the 6-Document Audit Established
- **Flagship #1 (`Best Report Oct - Ogos 2026.pdf`, 26,912 cleaned words, Turnitin <20% AI):** Chapters 2, 3, 5, and 6 read human because they are bursty and concrete (sentence-length SD 9.5 to 18.1 words, 0 em-dashes, near-zero buzzwords). Chapter 1 exposed classic AI smoothness (SD 6.6 words, `ing10` 0.78 per 1,000 words, `Overall` 75 times across the file) alongside bad evasion habits (34 homoglyphs and paraphraser scars).
- **Flagship #2 (`Sample Report I.pdf`, Jan 2020 pure-human baseline, 15,110 cleaned words):** Zero em-dashes, zero AI prestige verbs, zero `furthermore`, one `however`, `ing10` at 0.07 per 1,000 words, heavy exact noun stability (`game` 413 times, `mathematics` 199 times), asymmetric comparisons, screen-and-action grounding, and hard stops on the final fact.
- **Published Native & L2 Baselines (`Garris et al., 2002`, 6,282 words; `Cochran, 1977`, 9,123 words; `Nidhra, 2012`; `Bulut et al., 2022`):** Publication-grade native English reached the highest human burstiness (`|Δ|` 10.8 to 11.4 words) with spotless grammar and clear structure.

### Hard Bans (Never Use Artificial Evasion Tricks)
1. **Zero homoglyphs or invisible characters.** Never swap Latin letters for Cyrillic, Greek, or zero-width Unicode characters (such as the 34 homoglyphs caught in Flagship #1).
2. **Zero deliberate typos or broken grammar.** Never inject misspellings, dropped articles, or fake ESL errors to simulate human roughness. Crisp native prose already clears every statistical detector through syntax and concreteness.
3. **Zero thesaurus-spinner or paraphraser jank.** Never replace plain terms with awkward dictionary synonyms (`utilize` for `use`, `educational institution` for `school`, `monetary remuneration` for `pay`).

---

## 2. The 7 Empirical Human-Prose Laws

### Law 1: Adjacent Sentence-Length Jump (`|Δ|` 8 to 12w) & Asymmetric Paragraph Silhouettes
- **Corpus Benchmark:** Mean consecutive sentence-length jump `|Δ|` = **8.95 to 11.42 words** (publication-grade crisp native: **10.8 to 11.4 words**; operational target: **8 to 12 words**). Sentence-length SD = **8.9 to 10.8 words** (CV = **0.41 to 0.58**). Report paragraph sentence-count SD = **2.1 to 3.1 sentences**.
- **Why AI Violates It:** Token-level decoding settles into an attractor state of 14 to 22 word sentences (`|Δ|` sits flat at ~4 to 6 words) grouped into uniform 3 to 5 sentence paragraphs.
- **Operational Rule:** Pair short 4 to 9 word declarative hits directly next to 22 to 34 word load-bearing sentences. In reports and continuous narration, mix 1 to 2 sentence bridge paragraphs beside 5 to 8 sentence developed blocks (in dialogue-interleaved fiction, vary narration block sizes without forcing long prose walls).

**Report**
- *Before (flat 16w, 16w, 15w; `|Δ| = 0.5w`):* The survey collected responses from forty undergraduate students across two campus departments during the spring semester. Each participant completed a fifteen-minute digital questionnaire about weekly study habits and daily mobile phone usage. The research team then exported the anonymized records into a spreadsheet for descriptive statistical analysis.
- *After (6w -> 24w -> 10w; `|Δ| = 16.0w`):* Forty undergraduates completed the spring survey. Respondents came from two departments and spent about fifteen minutes on a digital questionnaire that tracked weekly study hours alongside daily mobile phone usage. We exported the anonymized sheet and ran basic descriptive counts.

**Story Narration**
- *Before (flat 14w, 14w, 15w; `|Δ| = 0.5w`):* Nadia walked down the empty hallway toward the stairwell near the back loading dock. She kept her badge clipped inside her coat pocket because the security camera blinked. The steel door groaned loudly when she leaned her shoulder against the rusted push bar.
- *After (26w -> 4w -> 13w; `|Δ| = 15.5w`):* Nadia walked the length of the empty hallway toward the back loading dock and kept her badge tucked inside her coat pocket under the blinking camera. The steel door groaned. She leaned her shoulder into the rusted push bar until the latch gave.

---

### Law 2: Finite-Verb Endings (Kill Trailing Participial `-ing` Riders)
- **Corpus Benchmark:** Top-10 AI trailing `-ing` riders (`highlighting`, `underscoring`, `ensuring`, `demonstrating`, `reflecting`, `allowing`, `providing`, `fostering`, `creating`, `suggesting`, tracked as `ing10`) sit at **0.00 to 0.32 per 1,000 words** in pure human texts (`Sample Report I` = 0.07/1k), vs. **0.78 per 1,000 words** in Flagship #1's AI-smooth chapters.
- **Why AI Violates It:** Autoregressive models bolt a comma plus a present participle onto the end of a main clause to tack on a consequence or significance summary in one breath.
- **Operational Rule:** End the main clause on a concrete period. Put the consequence in a new sentence with its own subject and finite verb, or join with `and` / `so` plus a finite verb.

**Report**
- *Before:* The caching layer reduced average query latency by 42%, highlighting the value of local storage and ensuring smoother performance for concurrent users.
- *After:* The caching layer cut average query latency by 42%. Local storage absorbed repeat reads, so concurrent sessions stayed responsive under peak load.

**Story Narration**
- *Before:* Tomas slid the brass key across the wet bar, watching her face carefully and hoping she would take it without asking questions.
- *After:* Tomas slid the brass key across the wet bar. He watched her face and waited to see if she would pick it up without asking questions.

---

### Law 3: Exact Noun Stability & Direct Copulas (Kill Synonym-Cycling & Verb Inflation)
- **Corpus Benchmark:** Copula avoidance (`serves as`, `stands as`, `plays a key role`, `acts as`) stays at **0.00 to 0.26 per 1,000 words**. In `Sample Report I`, the author repeated core nouns verbatim (`game` 413 times, `mathematics` 199 times) with zero prestige verb inflation.
- **Why AI Violates It:** Models penalize immediate lexical repetition and swap concrete nouns for hollow aliases (`the tool` -> `this clinical instrument` -> `the digital platform`). They also inflate plain `is` / `are` into `serves as` or `stands as`.
- **Operational Rule:** Keep the exact name of the main subject across paragraphs. Use plain `is`, `are`, `was`, `has`, or a direct action verb.

**Report**
- *Before:* The diagnostic tool serves as an entry point for first-year nurses. This clinical instrument stands as a reliable guide during triage, while the digital platform plays a key role in reducing intake delays.
- *After:* The diagnostic tool is the entry point for first-year nurses. During triage, the tool gives staff a reliable checklist and cuts intake delays.

**Story Narration**
- *Before:* The wooden ferry serves as the island's sole link to the mainland. Every Tuesday, this weathered vessel stands as a reminder of how slowly supplies arrive, and the creaking boat acts as a mobile post office for the harbor.
- *After:* The wooden ferry is the island's only link to the mainland. Every Tuesday the ferry brings supplies, mail sacks, and whatever spare parts the harbor mechanic ordered the week before.

---

### Law 4: Forward Linear Chaining (Kill `"Not X, but Y"`, Symmetrical Triads & Em-Dash Crutches)
- **Corpus Benchmark:** `"not X, but Y"` and `"not only X, but also Y"` contrasts sit at **0.00 to 0.40 per 1,000 words** in reports (operational Story Mode target: **0** in narration). Strict em-dashes (`—`) hit **0.00 per 1,000 words** in 4 of 6 audited documents (observed corpus ceiling 0.96/1k; operational prose target: **0**).
- **Why AI Violates It:** Models lean on rhetorical antithesis (`not X, but Y`), balanced three-item parallel lists, and em-dash parenthetical pivots (`—`) to manufacture fake cadence and dramatic emphasis.
- **Operational Rule:** State what happened directly in forward order. Prefer 2-item pairings or uneven lists where lengths differ. Replace prose em-dashes with commas, periods, or parentheses; reserve `—` strictly for cut-off spoken dialogue or abrupt close-POV intrusive thoughts under `naturalwriter`.

**Report**
- *Before:* The failure was not a hardware defect, but a timing flaw — a bug that slowed backups, corrupted session logs, and stalled user logins.
- *After:* A timing flaw in the write queue caused the failure. Backups stalled first, and session logs corrupted six minutes later.

**Story Narration**
- *Before:* It was not anger that stopped Mara at the porch — it was the sudden chill in the air, the dark upstairs windows, and the silence from the kennel.
- *After:* Mara stopped on the porch steps. The upstairs windows were dark, and the kennel behind the garage had gone quiet.

---

### Law 5: Non-Template Openings, Mid-Sentence Connectors & Hard Stops (Kill `"Overall, this demonstrates..."` & Bow-Tie Closers)
- **Corpus Benchmark:** Formal sentence-initial openers (`Furthermore,`, `Moreover,`, `Additionally,`, `However,`, `Overall,`) stay at **0.26 to 0.55 per 1,000 words** in published reports (`Sample Report I` had 0 `furthermore` and 1 `however` across 15,110 words; Flagship #1's AI-heavy stretches repeated `Overall` 75 times). Story Narration Mode target: **0** essay connectors.
- **Why AI Violates It:** AI stamps transition adverbs onto the first word of a sentence and ends paragraphs with bow-tie summary sentences (`Overall, this demonstrates that...`, `In the end, he realized...`).
- **Operational Rule:** Tuck logical connectors mid-sentence in postpositive position (`"It is clear, therefore, that..."`, `"This method, however, assumes..."`) or drop the signpost when the logic already carries over. End paragraphs on the last concrete fact, action, or measurement, then stop.

**Report**
- *Before:* Furthermore, the battery drained faster during cold-weather trials. Overall, this demonstrates that thermal insulation remains essential for future field deployments.
- *After:* Cold-weather trials, however, drained the battery 30% faster than bench tests predicted. Pack voltage dropped below the cutoff after four hours at 2 °C.

**Story Narration**
- *Before:* However, Eli still checked the padlock twice before stepping onto the gravel. In the end, he realized that some habits were simply too deep to break.
- *After:* Eli checked the padlock twice anyway. He pocketed the key and stepped out onto the gravel without looking back at the shed.

---

### Law 6: Calibrated Plain Hedging & Candid Flaw Reporting (Kill Faux-Certainty & Prestige Buzzwords)
- **Corpus Benchmark:** In reports, plain epistemic hedges (`may`, `can`, `often`, `usually`, `generally`, `sometimes`, `tend to`, `fairly`, `relatively`) occur **5 to 11 times per 1,000 words** in crisp human prose, alongside zero prestige buzzwords (`robust`, `seamless`, `pivotal`, `transformative`, `undeniably`). In Story Narration Mode, keep direct physical facts unhedged and apply plain perceptual hedges (`seemed`, `probably`, `almost`, `maybe`) strictly to POV inferences and guesses.
- **Why AI Violates It:** AI swings between promotional faux-certainty (`seamlessly transforms`, `undeniably proves`, `resonated with absolute certainty`) and robotic boilerplate disclaimers.
- **Operational Rule:** Use ordinary, low-drama hedges when evidence is partial, and state actual limitations or mixed results plainly with numbers or concrete exceptions. Delete prestige adjectives that add hype without facts.

**Report**
- *Before:* This robust framework seamlessly transforms patient scheduling and undeniably proves that automated reminders eliminate missed clinic visits.
- *After:* Automated SMS reminders reduced missed visits in two of the three clinics. Results may vary for older patients, since 14% of the sample lacked a listed mobile number.

**Story Narration**
- *Before:* His voice resonated with absolute certainty, radiating a magnetic, effortless authority that instantly silenced the entire committee room.
- *After:* He kept his voice flat and did not look up from his folder. Most of the room went quiet, though two people near the back kept whispering until the chair tapped the microphone.

---

### Law 7: Immediate Concrete Grounding After Every Abstraction
- **Corpus Benchmark:** Human reports (`Sample Report I`, Flagship #1 Ch 2/3/5/6) and crisp fiction tie any abstract claim immediately to a named screen, button, count, time, object, or physical behavior.
- **Why AI Violates It:** AI stacks two or three abstract noun phrases in a row (`usability friction`, `navigation pathways`, `early retention`; `quiet neglect`, `abandoned`, `uncared for`) without naming what someone actually saw, clicked, measured, or touched.
- **Operational Rule:** Allow at most one abstract claim before the very next clause or sentence delivers a specific mechanism, number, UI element, or sensory object.

**Report**
- *Before:* User onboarding suffered from significant usability friction and unclear navigation pathways, which lowered early retention across the cohort.
- *After:* Onboarding lost users at the third screen. The verification code field sat below the fold on 6-inch phones, so 38% of new sign-ups closed the app before finding the submit button.

**Story Narration**
- *Before:* Months of quiet neglect had finally left the old house feeling abandoned and deeply uncared for.
- *After:* Months of neglect showed everywhere on the porch. Pine needles packed the gutters solid, and three weeks of grocery flyers had bleached grey under the doormat.

---

## 3. Quick Quantitative Target Table

Use this lookup table during drafting and forensic audits. Report/corpus baselines apply directly to Report Mode; Story Narration Mode overrides are noted inline.

| Metric | Pure-Human / Operational Target | AI Warning Zone | Fast Fix |
| :--- | :--- | :--- | :--- |
| Consecutive sentence jump `\|Δ\|` | **8 to 12 w** (corpus: **8.95 to 11.42 w**; crisp native: **10.8 to 11.4 w**) | `< 6.5 w` (metronomic cadence) | Put a 5 to 8w hit beside a 22 to 32w sentence. |
| Sentence-length SD (CV) | **8.9 to 10.8 w** (CV **0.41 to 0.58**) | SD `< 7.0 w` or CV `< 0.35` | Split merged clauses or combine two flat mid-length lines. |
| Paragraph sentence-count SD | Reports: **2.1 to 3.1 sents** (1-2 vs. 5-8 blocks); Story: uneven beats around dialogue | `< 1.2 sentences` (4+ uniform blocks) | Mix 1 to 2 sentence bridges with 5 to 8 sentence developed blocks (skip long blocks where dialogue drives pace). |
| Trailing `-ing` riders (`ing10`) | **0.00 to 0.32 / 1k** (near zero) | `> 0.60 / 1k` | End on a period; start a new clause with a finite verb. |
| Copula avoidance (`serves as`, etc.) | **0.00 to 0.26 / 1k** | `> 0.50 / 1k` | Replace with `is`, `are`, `was`, or a direct verb. |
| `"not X, but Y"` / `"not only..."` | Reports: **0.00 to 0.40 / 1k**; Story narration: **0** | `> 0.70 / 1k` (any staging contrast in fiction) | Delete the negated setup; state the real point directly. |
| Prose em-dashes (`—`) | **0** operational target (corpus ceiling `0.96 / 1k`) | Any prose crutch (`> 1.50 / 1k` severe) | Use commas, periods, or parentheses; reserve `—` for cut-off speech or abrupt close-POV intrusive thoughts under `naturalwriter`. |
| Formal sentence-initial openers | Reports: **0.26 to 0.55 / 1k**; Story narration: **0** | Reports `> 1.50 / 1k`; Story `> 0` | Move connectors mid-sentence (`", however,"`, `", therefore,"`) in reports; replace with physical causality in fiction. |
| Plain epistemic / perceptual hedges | Reports: **5 to 11 / 1k**; Story: inferences only (unhedged physical facts) | Reports `< 2 / 1k` or hype adjectives | Swap certainty buzzwords for plain hedges in reports; keep physical facts crisp and hedge guesses in close POV. |
| Homoglyphs / fake typos / spinner jank | **0** (hard zero) | Any `> 0` | Remove immediately; fix prose structure instead. |

---

<!-- FILE: naturalprose/references/report-and-assignment-mode.md -->

# Report and Assignment Mode

Operational playbook for FYPs, technical reports, research papers, coursework, and academic prose. Grounded in structural patterns observed across clean student and published technical corpora (`Best Report Oct - Ogos 2026.pdf`, `Sample Report I.pdf` (2020), `Garris et al.` (2002), and `Cochran` (1977)).

Use this mode standalone for clean technical drafting, or pair it with `humanizer` for a two-stage structural and lexical pass.

---

## 1. Clean Grammar Without Artificial Perfection

Human technical writing earns credibility through concrete operational detail, uneven sentence geometry, stable domain terms, and candid limits. Polished AI prose fails by sounding templated and evasive. Degraded or over-spun drafts fail by introducing broken syntax and nonsensical synonym swaps.

Keep grammar clean and idiomatic at all times. **Never inject typos, drop articles, break subject-verb agreement, or write clumsy phrasing to chase lower AI-detector scores.** Published works such as `Cochran` (1977) and `Garris et al.` (2002) use spotless standard English while reading unmistakably human because every sentence carries real analytical load, forward linear syntax, and varied length.

### Separating Signal From Noise

| Dimension | AI Template Polish (Cut) | ESL / Paraphraser Scars (Fix) | Clean Human Directness (Target) |
| :--- | :--- | :--- | :--- |
| **Opening** | `"In today's rapidly evolving digital landscape, organizations increasingly leverage..."` | `"Now days the modern world is very fast changing for business..."` | `"Small retail shops still track daily stock in paper ledgers because POS subscriptions cost too much."` |
| **Terminology** | Cycles synonyms (`"the platform"`, `"the digital ecosystem"`, `"the innovative solution"`). | Thesaurus-spins standard nouns (`"dead questionnaire"`, `"love of career flexibility"`, `"radio-controlled discovery"`). | Keeps exact domain nouns stable across paragraphs (`"the expired survey"`, `"schedule flexibility"`, `"wireless detection"`). |
| **Syntax** | Uniform 24 to 30 word sentences stacked in three-sentence signpost chains. | Broken clause boundaries, missing articles, or tangled passive chains from word-by-word rewriting. | Forward linear SVO clauses with wide length contrast (e.g., a 30-word technical explanation beside a 9-word result). |
| **Tone on Limits** | Defensive spin (`"While minor constraints exist, the system still demonstrates transformative potential."`). | Unclear hedging or abrupt apology. | Candid operational honesty (`"The feedback is still fairly generic, and the prototype only covers one activity per dimension."`). |

---

## 2. Section-by-Section Playbook

Apply these structural rules per section during drafting and revision.

### 2.1 Introductions and Problem Statements

**Core Mechanics:**
- **Cut staged throat-clearing.** Delete `"In today's rapidly evolving..."`, `"Over the past decade, the rapid growth of..."`, and `"With the advent of modern technology..."`. Start directly on the concrete operational setting, user group, or failure mode.
- **Break uniform 28-word signpost chains.** AI introductions frequently lock into a three-sentence metronome: *Context sentence -> `Moreover, ...` -> `Empirical studies suggest ...` -> `Therefore, ..., highlighting ...`*. Break that rhythm immediately by targeting a mean adjacent jump (`|Δ|`) of **8 to 12 words** across the opening paragraph.
- **State the gap plainly in finite clauses.** Name what fails right now, who experiences it, and what the current study or system builds to address it. Drop trailing participial claims (`, highlighting the urgent need for...`, `, underscoring the importance of...`).

**Before (AI Signpost Chain):**
> In today's rapidly evolving educational landscape, digital learning platforms play an increasingly pivotal role in student engagement. Moreover, empirical studies suggest that conventional quiz applications frequently fail to sustain learner motivation over extended study sessions, highlighting the critical need for more interactive pedagogical designs. Therefore, this project proposes the development of an adaptive gamified learning system, aiming to bridge existing engagement gaps and foster deeper academic retention.

**After (Direct Operational Opening):**
> First-year programming students at the faculty often stop using self-paced quiz apps after the second week of the semester. Existing tools log right and wrong answers, yet they give the same generic score screen whether a student guessed or worked through the logic. Garris et al. (2002) argue that instructional games hold attention only when user judgment triggers concrete system feedback inside a repeatable loop. This project builds a lightweight web practice tool around that loop for introductory Java syntax.

*Why it works:* Opens on the actual user setting, states the concrete failure without `Moreover / Therefore` scaffolding, cites `Garris et al.` (2002) inside a clean claim, and ends on a short 15-word scope sentence.

---

### 2.2 Literature Reviews and Existing-System Comparisons

**Core Mechanics:**
- **Use asymmetric coverage.** Weight each paper or existing system by how directly it shapes your own design. Give a primary benchmark two full paragraphs and specific mechanic details; give a peripheral tool two sentences.
- **Drop identical entry templates.** Ban stamping the same *Overview -> Strengths -> Weaknesses -> Relevance to Proposed System* sequence onto every item in a review.
- **Compare incrementally against the previous item.** Anchor each new system or study to what came just before it (`"Unlike Kahoot, which relies on a live host screen, Quizizz lets students move at their own pace..."`) so the section reads as one connected argument.
- **Bury contrast transitions mid-clause.** Move `however`, `by contrast`, and `though` inside the sentence (`"This tool, however, relies on..."`, `"Cochran (1977), by contrast, treats..."`) to break sentence-initial discourse-marker monotony.

**Before (Cookie-Cutter Template):**
> **System A: Kahoot!** Kahoot! is a widely used game-based learning platform designed for classroom quizzes. Its main strength lies in its vibrant interface and real-time leaderboard, which effectively boost classroom excitement. However, its weakness is that it emphasizes speed over deep reflection. This makes it relevant to the proposed system because it demonstrates the value of instant feedback.
>
> **System B: Quizizz.** Quizizz is another prominent educational platform used for interactive assessments. Its main strength lies in its self-paced quiz mode and detailed teacher reports, which effectively support flexible learning. However, its weakness is that its free tier restricts question types and analytics. This makes it relevant to the proposed system because it shows the importance of accessible reporting.

**After (Asymmetric Incremental Comparison):**
> Kahoot! drives high participation in lecture halls through a shared host screen and countdown timers. The timer format, however, rewards fast clicking over careful code tracing, and students who fall behind early tend to stop answering. Quizizz removes the shared clock so learners can read each prompt at their own pace, while still logging question-level accuracy for instructors. Most of its branching review tools sit behind a paid school license, so free accounts receive only basic multiple-choice decks. Duolingo takes a different route by tying short daily drills to streak counters and immediate error hints, though its fixed curriculum leaves no way for lecturers to upload custom lab exercises.

*Why it works:* Uneven depth per tool, zero repeated template headings inside prose, each system compared directly against the previous one, and `"however"` buried mid-clause.

---

### 2.3 Methodology, Architecture, and Specifications

**Core Mechanics:**
- **Give direct, unglamorous inventory.** State exact hardware, software versions, parameters, time windows, and sample counts (`Intel i5`, `8 GB RAM`, `Windows 11`, `MySQL 8.0`, `15-minute test window`, `30 participants`).
- **Follow strict chronological or data-flow order.** Explain what goes in, what transforms it, and what comes out, step by step.
- **Strip salesmanship.** Delete `"robust ecosystem"`, `"seamless integration"`, `"cutting-edge architecture"`, and `"highly scalable solution"`. Justify tool choices with plain operational reasons (hardware limits, licensing cost, native database drivers, course requirements).
- **Stop on the last factual step.** Omit closing wrap-up sentences that praise your own architecture.

**Before (Sales Brochure Specs):**
> To ensure a robust and scalable development ecosystem, the system leverages modern web technologies that seamlessly integrate front-end responsiveness with reliable back-end processing. The development environment utilizes high-performance consumer hardware capable of supporting concurrent local testing and database management. Following requirement gathering, an iterative workflow is meticulously executed across design, implementation, and validation phases, ensuring that every architectural decision aligns with optimal software engineering standards.

**After (Direct Chronological Inventory):**
> Development and local testing ran on a single laptop with an Intel i5 processor, 8 GB RAM, and Windows 11. The web client uses React 18 and communicates over REST endpoints with a Node.js 20 server backed by MySQL 8.0. MySQL was chosen because the student attempt logs require strict foreign-key checks across user IDs, question banks, and session timestamps.
>
> Each testing session followed four fixed steps:
> 1. Participants registered with a mock student ID and completed a 5-minute baseline quiz.
> 2. The system logged answer accuracy and response time per question.
> 3. Users worked through three short debugging drills with instant hint prompts.
> 4. Each participant filled out a 12-item usability questionnaire right after closing the session.

*Why it works:* Concrete specs (`Intel i5`, `8 GB RAM`), clear operational reason for MySQL, clean numbered sequence, and a hard stop on step 4 with zero summary padding.

---

### 2.4 Results, Tables, and Discussion

**Core Mechanics:**
- **Pair every score with its observable concrete cause.** When reporting a table value, usability rating, or test outcome, immediately name the UI behavior, user action, or system event behind it (e.g., `"the interface pops up the success board right after submission"`, `"three testers ran into minor usability issues during navigation because the back icon blended into the header bar"`).
- **Kill the `"Overall, these findings suggest/demonstrate..."` reflex.** Delete boilerplate summary sentences appended after every table or chart.
- **Kill 4-item feature dumps.** Cut stacked lists such as `"including its intuitive layout, responsive navigation, clear typography, and cohesive color palette"` and trailing `-ing` summaries (`, confirming the platform's readiness for deployment`).
- **Report weak scores alongside strong ones.** Explain the lowest-scoring row with the same factual tone used for the highest-scoring row.

**Before (Boilerplate Recap and Feature Dump):**
> As illustrated in Table 4.2, the system achieved an impressive average usability score of 4.35 out of 5.00 across all evaluated criteria, including its intuitive layout, responsive navigation, clear feedback indicators, and visual appeal. Respondents expressed high satisfaction with the task completion flow, demonstrating strong user acceptance of the prototype. Only minor areas for refinement were observed in the menu structure. Overall, these findings clearly demonstrate that the proposed system successfully fulfills its usability objectives and delivers an effective user experience.

**After (Score Paired With Observable Cause):**
> Table 4.2 shows a mean usability score of 4.35 out of 5.00 across the 30 test sessions. Task completion feedback scored highest (4.70) because the screen immediately pops up the success board with the updated score and mistake count after every drill. Navigation clarity scored lowest at 3.80. Four participants reported minor usability issues during navigation when trying to return from the hint drawer to the main exercise list, because the close icon sat in the top-left corner where they expected a browser back button. Response latency stayed under 400 ms on all local runs, so no participant waited on page loads.

*Why it works:* Ties both the highest (4.70) and lowest (3.80) scores directly to concrete UI behavior (`pops up the success board`, top-left close icon), drops the 4-item feature dump, and stops on the latency fact without an `"Overall, these findings..."` recap.

---

### 2.5 Limitations, Conclusions, and Future Work

**Core Mechanics:**
- **State constraints and weakest metrics candidly.** Say plainly what the system or study could not do (`"the feedback is still fairly generic"`, `"the current build includes only one activity per dimension"`, `"testing ran only on desktop Chrome over localhost"`).
- **Drop defensive spin and visionary grandstanding.** Cut `"Despite these minor limitations, the study marks a major milestone..."` and `"paving the way for next-generation intelligent ecosystems..."`.
- **Map each future-work item to an actual limitation.** Keep recommendations concrete, modest, and directly tied to gaps already reported in the results.

**Before (Defensive Spin and Grandstanding):**
> Despite a few minor scope constraints inherent to an academic prototype, the system successfully establishes a strong foundation for interactive student learning. While the automated guidance module currently offers baseline explanations and the activity bank remains compact, these limitations do not detract from the significant pedagogical value achieved. Looking ahead, future enhancements will expand the platform into an AI-driven personalized ecosystem, paving the way for next-generation digital education across diverse institutional environments.

**After (Candid Limits and Concrete Next Steps):**
> Three practical limits remain in the current build. First, the feedback is still fairly generic: wrong answers trigger a fixed hint template regardless of which line of code the student misread. Second, the module contains only one activity per dimension, which limits repeat practice across a full 14-week semester. Third, all 30 test runs took place on desktop browsers in a supervised lab, so mobile layouts and slow campus Wi-Fi remain untested.
>
> Future work should focus on two concrete additions: expanding each dimension to at least four graded activities, and replacing static hint text with rule-based checks tied to specific syntax errors. Mobile viewport testing should follow before any live classroom trial.

*Why it works:* Names exact limitations plainly, skips defensive hedging, ties every future step directly to a named limitation, and stops cleanly.

---

## 3. Citation and Paraphrasing Integrity

Bad paraphrasing comes from two opposite mistakes: copying the source's sentence skeleton while swapping individual words (patchwriting / thesaurus spinning), or burying the source's concrete claim under vague academic fluff.

**Thesaurus-spinning creates unmistakable paraphraser scars:**
- `"wireless detection"` -> `"radio-controlled discovery"`
- `"expired questionnaire"` -> `"dead questionnaire"`
- `"preference for flexible work schedules"` -> `"love of career flexibility"`

### The Three-Step Linear Paraphrase Protocol

1. **Extract the claim first.** Read the source passage, look away, and state in one plain spoken thought *who did what, under what condition, and what happened*.
2. **Lock stable domain terms.** Keep standard technical, statistical, and field terms intact (`stratified random sampling`, `instructional game cycle`, `response latency`, `usability testing`). Exact terms belong to the field, while the phrasing and framing belong to you.
3. **Draft in forward linear SVO syntax.** Put the actor or mechanism up front, use a plain finite verb, and integrate the citation cleanly (`Garris et al. (2002) found that...` or parenthetical `(Cochran, 1977)`).

### Quick Comparison

- **Source concept (Cochran, 1977):** Stratified sampling improves precision when a heterogeneous population can be divided into internally homogeneous strata.
- **Thesaurus-Spun Scar (Fail):** *Layered selection betters exactness whenever a varied crowd gets split into inwardly matching layers (Cochran, 1977).*
- **Patchwritten Copy (Fail):** *Stratified sampling enhances precision when a diverse population can be separated into internally uniform strata (Cochran, 1977).*
- **Clean Linear Paraphrase (Pass):** *Splitting a mixed population into distinct, uniform subgroups before drawing samples lowers variance in the final estimate (Cochran, 1977).*

---

## 4. Pairing With `humanizer`

`naturalprose` and `humanizer` operate on two different layers of the text. Run them in sequence for clean results:

| Stage | Skill | What It Controls |
| :--- | :--- | :--- |
| **Pass 1 (Drafting & Structure)** | `naturalprose` (Report Mode) | Section geometry, asymmetric literature coverage, adjacent sentence length contrast (`|Δ|`), forward linear SVO syntax, mid-clause transitions, exact noun stability, concrete score-to-cause pairings, and hard stops. |
| **Pass 2 (Surface Lexical Audit)** | `humanizer` | Catching surviving surface AI tells: inflated claims, promotional verbs (`leverage`, `foster`, `delve`, `underscore`), residual filler openers, forced triads, and rhetorical crutches. |

### Guardrails During Pass 2 (`humanizer`)

When running `humanizer` over a `naturalprose` draft, preserve four structural elements so surface editing never flattens the text back into uniform prose:
1. **Protect exact specs and operational nouns** (`Intel i5`, `8 GB RAM`, `MySQL 8.0`, exact UI element names, exact citation terms).
2. **Protect adjacent sentence-length contrast.** Do not merge a crisp 8-word factual anchor into the preceding 28-word explanation just to smooth the flow.
3. **Protect candid limitations.** Keep plain admissions (`"only one activity per dimension"`, `"fairly generic"`) intact without softening them into diplomatic prose.
4. **Protect hard stops.** Never add concluding wrap-up sentences during a polish pass.

---

## 5. Pre-Submission Check

Run this five-point check before handing in any report or paper section:

1. **Opening check:** Does the first sentence land directly on the real context, system, or problem with zero throat-clearing?
2. **Template check:** Do any two consecutive literature or system subsections follow the exact same *Overview -> Strengths -> Weaknesses -> Relevance* skeleton?
3. **Number check:** Is every major score, percentage, or table metric paired immediately with the concrete cause or UI/system behavior behind it?
4. **Terminology check:** Are all technical terms clean and consistent, with zero synonym cycling and zero thesaurus-spun phrases?
5. **Exit check:** Does every subsection stop on its last concrete fact, step, or limitation without an `"Overall, these findings..."` or `"paving the way..."` closer?

---

<!-- FILE: naturalprose/references/story-narration-mode.md -->

# Story Narration Mode

Operational playbook for **non-dialogue fiction prose**: scene description, physical action, environment, time and place transitions, narrative exposition, and non-spoken interiority.

This mode governs the narrative paragraphs *around* the quotation marks. Spoken dialogue, character voice fingerprints, emotional contradictions, and genre/NSFW dynamics belong to `naturalwriter`; outlining, plotting, and canon tracking belong to `creative-writing` and `creative-writing-skills`.

---

## 1. Translating the Empirical Corpus Into Fiction Narration

Published human prose avoids both uniform 18-word AI smoothness and clipped, five-word-per-sentence minimalism (`naturalwriter` Wall B1, Hemingway-bot). Its texture comes from uneven beat geometry, finite verbs, stable nouns, physical causality, and close-POV restraint.

### 1.1 Adjacent Beat Swings (`|Δ|` 8 to 12w)

Human narration moves in wide sentence-length contrasts: an operational target mean absolute difference (`|Δ|`) of **8 to 12 words** (corpus benchmark: 8.95 to 11.42 words) between neighboring sentences.

- **Pair cumulative beats with blunt physical anchors.** Let a 24 to 38 word observational, spatial, or movement sentence accumulate concrete motion or perception, then land a 4 to 10 word physical anchor right behind it:
  - `"The latch gave on the second turn."`
  - `"Nobody looked up."`
  - `"Her shoe came off on the stair."`
- **Avoid mechanical seesaws.** Vary the rhythm across the paragraph (e.g., long -> short -> medium -> long -> short) so the prose feels organic.
- **Avoid Wall B1 clipping.** Stacking five blunt 6-word sentences in a row drains warmth and cadence. Reserve consecutive fragments strictly for acute shock, panic, or blackout fatigue.

### 1.2 Killing Atmospheric `-ing` Tails

AI narration chronically appends trailing participial phrases to main clauses to manufacture mood or explain visual weight:
- `, casting long shadows across the floorboards`
- `, leaving a heavy silence behind`
- `, emphasizing the distance between them`
- `, sending a cold shiver down her arms`

**Rule:** End narrative sentences on **finite verbs** or clean physical objects.
- If the trailing detail adds real motion or consequence, promote it to its own sentence or join two finite clauses (`The lamp flickered, and the shadows jumped across the wall.`).
- If the trailing phrase merely explains the mood (`, highlighting her isolation`), delete it completely.

### 1.3 Exact Noun Stability (Kill Epithet Cycling)

AI avoids repeating a noun by rotating descriptive epithets across consecutive sentences (`"the tall brunette"` -> `"the weary traveler"` -> `"the younger woman"`, or `"the worn denim jacket"` -> `"the faded garment"` -> `"the heavy coat"`). In close POV, nobody thinks of a friend as `"the older man"` or their own mug as `"the ceramic vessel"`.

**Rule:** Call a jacket a jacket and a character by their name or pronoun (`Maya`, `she`, `the jacket`).
- Introduce a descriptive label only when the POV character genuinely does not know the person's name yet (`"the clerk in the yellow vest"`).
- Shift an object's noun only when its physical state changes in the scene (`"the glass"` -> `"the wet shards"` after it breaks).

### 1.4 Hard Stops on Concrete Images (Kill Bow-Tie Closers)

AI instinctively seals paragraphs and scenes with a narrator explanation of what the moment *meant* (`"In that quiet kitchen, he finally realized how far apart they had drifted."`, `"Some promises, once cracked, could never be mended."`).

**Rule:** Stop the paragraph or scene on the last concrete physical image, sound, or unfinished action. Delete any closing line that interprets the emotion, states a theme, or pans the camera out for a moral.

**Quick test:** Cover the final sentence of your scene. If the concrete line right above it carries the weight on its own, cut the final sentence permanently.

### 1.5 Replacing Essay Connectors With Physical Causality

Expository transitions (`However,`, `Furthermore,`, `Meanwhile,`, `Ultimately,`, `Additionally,`, `Consequently,`) instantly shatter fictional immersion because they belong to essays and lab reports.

**Rule:** Zero essay connectors in fiction narration. Link beats through physical causality instead:
- **Gaze and attention:** What the POV character looks at next pulls the camera.
- **Sound or interruption:** A kettle clicking off, boots on gravel, or a phone buzzing breaks the previous beat.
- **Body mechanics:** Reaching for a handle, shifting weight, or stepping out of a doorway moves the scene forward.
- **Plain time/place anchors:** `"Twenty minutes later..."`, `"Downstairs, the porch light clicked on."`

### 1.6 Odd, Load-Bearing Concrete Specifics Over Sensory Triads

AI renders setting using balanced three-sense checklists drawn from a small cliché pool (`"the smell of rain, the hum of streetlights, and the chill in the air"`, `"the scent of stale coffee, the murmur of patrons, and the clatter of dishes"`).

**Rule:** Replace 3-item sensory checklists with **1 or 2 specific, slightly odd physical details** filtered through the POV character's current mood, discomfort, or goal.
- A tired commuter notices the torn foam poking out of the bus seat and the cold draft leaking through the door rubber.
- A nervous guest notices a chipped coaster and the loud tick of a wall clock above the sink.
- One specific, functional detail grounds a room far better than three generic atmospheric nouns.

### 1.7 Plain Perceptual Hedging in Close POV

Close-POV narration turns robotic when the narrator reports every distance, timing, and motive with omniscient precision (`"He stood ten feet away, concealing deep exhaustion beneath his calm exterior"`). Real characters guess, squint, misjudge time, and read faces imperfectly.

**Rule:** Use ordinary, unobtrusive perceptual hedges (`seemed`, `probably`, `almost`, `maybe`, `looked like`, `could have been`) whenever the POV character is inferring, estimating, or unsure.
- Keep direct physical facts clean and unhedged (`The rain soaked her cuff.`).
- Hedge inferences and partial perceptions (`He looked like he had slept in his shirt.`, `The hallway seemed narrower with the boxes stacked along the wall.`, `She had probably missed the last ferry by five minutes.`).

---

## 2. Concrete Before/After Story-Narration Rewrites

Each rewrite below isolates non-dialogue narration to show all seven mechanics working together without collapsing into choppy Wall B1 minimalism.

### Example 1: Scene Entry and Environment

**Before (Sensory Triad, `-ing` Tail, Epithet Cycling, Flat Cadence):**
> Elena stepped into the dim hallway, inhaling the smell of damp wool, the hum of the basement boiler, and the chill of the February air. A single yellow bulb flickered overhead, casting long shadows across the scuffed linoleum floor. The weary woman set her canvas bag down beside the radiator and unbuttoned her heavy coat. Furthermore, the narrow corridor felt strangely silent, emphasizing how long the apartment had sat empty.

**After (Cumulative + Blunt Anchor, Odd POV Specifics, Stable Nouns, Finite Verbs):**
> Elena pushed the hallway door open with her shoulder because the bottom hinge always caught on the swollen linoleum strip whenever it rained. The boiler thumped once beneath the floor. Above the coat rack, one yellow hall bulb had burned out, and the remaining bare filament hummed over a stack of wet grocery flyers nobody had bothered to bring inside. She dropped her canvas bag beside the radiator and peeled off her coat. Two doors down, a television murmured through the wall, low enough that she could almost mistake it for water running in the pipes.

*What changed:* Replaced the 3-sense checklist with concrete friction (swollen linoleum strip, wet grocery flyers, humming bulb). Swapped `"the weary woman"` and `"heavy coat"` back to `she` and `her coat`. Cut `Furthermore,` and `, emphasizing...`. Paired a 23-word opening with a 7-word anchor (`"The boiler thumped once beneath the floor."`) and a plain close-POV perceptual hedge (`almost mistake it`).

---

### Example 2: Physical Action and Tension

**Before (Essay Connectors, Participial Tails, Uniform Mid-Length Sentences):**
> Marcus crept down the narrow stairwell, keeping his weight close to the wall to avoid creaking boards. However, the wooden treads groaned beneath his boots, echoing sharply through the dark stairwell. Meanwhile, footsteps paused somewhere on the landing above him, sending a spike of adrenaline through his veins. He reached the cellar door and gripped the rusted handle, pulling desperately against the swollen frame. Ultimately, the stubborn lock finally surrendered, allowing him to slip into the darkness below.

**After (Physical Causality, Finite Verbs, Wide Beat Swings, Blunt Anchor):**
> Marcus turned sideways on the back stairs and slid the outside edge of each boot along the stringer where the nails still held the wood tight against the wall. The third tread popped anyway. Upstairs, the slow pacing stopped right beside the banister, and for three seconds the only sound in the house was the refrigerator rattling in the kitchen behind him. He took the last four steps two at a time, braced one heel against the doorframe, and twisted the iron cellar lever hard to the left with both hands. The latch gave on the second turn. He pulled the door wide enough for his ribs and slid through before the hinges could whine.

*What changed:* Eliminated `However,`, `Meanwhile,`, `Ultimately,`, and all four `-ing` tails. Connected every beat through physical cause and sound (wood pops -> upstairs pacing stops -> refrigerator rattles -> bracing heel -> latch gives). Swung sharply from a 29-word strain sentence straight into a 7-word finite anchor (`"The latch gave on the second turn."`).

---

### Example 3: Quiet Emotional Transition and Scene Ending

**Before (Omniscient Certainty, Explanatory Tail, Bow-Tie Closer):**
> Jonah stood at the kitchen sink for a long time, staring out at the empty driveway where her car had always parked. The late afternoon sun dipped below the cedar fence, bathing the counter in faded orange light and reminding him of quieter Sundays. He rinsed the two bowls and set them carefully in the drying rack, feeling the quiet weight of everything they had failed to say over the past year. In the stillness of the house, he finally understood that letting go would take far longer than he had imagined.

**After (Perceptual Hedging, Concrete Specifics, Hard Stop on Image):**
> Jonah stayed at the sink until the dishwater went lukewarm around his wrists while the oil stain on the empty driveway dried to a dull gray in the wind. Her car had probably hit the highway by now. Maybe she had already passed the exit with the broken neon motel sign where she always stopped for ice. He rinsed both bowls under the cold tap and wedged them into the drying rack beside the chipped soup ladle she had left on the counter. Water dripped off the rim of the smaller bowl and tapped once against the steel basin.

*What changed:* Cut narrator-diagnosed grief (`"feeling the quiet weight..."`) and deleted the bow-tie closing moral (`"he finally understood..."`). Added natural close-POV uncertainty (`probably`, `maybe`) grounded in specific shared memory (the broken neon motel sign, the chipped soup ladle). Ended on a concrete, unannotated sound and image.

---

## 3. Clean Boundary With `naturalwriter` and `creative-writing`

When drafting fiction with multiple skills active, keep responsibilities strictly separated so rules reinforce each other without fighting.

| Layer | Owning Skill | What It Governs |
| :--- | :--- | :--- |
| **Non-Dialogue Prose Geometry** | `naturalprose` (Story Narration Mode) | Adjacent sentence-length swings (`|Δ|` 8 to 12w), finite-verb endings (no `-ing` tails), exact noun stability, hard stops on concrete images, physical causality over essay connectors, 1 to 2 POV-filtered specifics over sensory triads, and plain perceptual hedging. |
| **Dialogue, Voice & Aliveness** | `naturalwriter` | Spoken lines (context x character x relationship engine), era-matched conversational glue, over-correction ceilings (ellipses, filler openers, stutters), character contradictions, emotional residue, intimate/NSFW voice continuity, psychic distance shifts, and two-wall blind judge audits. |
| **Story Architecture & Canon** | `creative-writing` / `creative-writing-skills` | Premise, outlining, arc pacing, worldbuilding, canon/KB memory (`story-memory`), scene briefs, and editorial review stages. |

### Avoiding the Wall B1 Trap Together

`naturalwriter` warns against **Wall B1 (Hemingway-bot)**: stripping narrative prose into monotonous, icy 5-word sentences. `naturalprose` directly prevents Wall B1 through its core `|Δ|` (8 to 12w) rule: short 4 to 10 word physical anchors work *only* because they sit beside fuller, textured 24 to 38 word observational or interior sentences.

- Inside quotation marks and close-POV free indirect thought: follow `naturalwriter` exclusively (including spoken interruptions, deliberate cut-off em dashes in abrupt intrusive thoughts, warmth, and character voice).
- Outside quotation marks: apply `naturalprose` to shape action beats, scene staging, sensory grounding, transitions, and paragraph exits, while honoring `naturalwriter` on POV voice warmth, character-specific physical habits, and strategic passive voice when a character is acted upon.

---

## 4. Quick Post-Draft Narration Check

Before handing a drafted scene to a `naturalwriter` judge pass or reader review, scan only the non-dialogue paragraphs:

1. **Swing check:** Do long observational or movement sentences sit next to short finite-verb anchors so the passage avoids both flat 18-word smoothness and choppy Wall B1 telegrams?
2. **Tail check:** Are there any trailing `, casting...`, `, leaving...`, `, emphasizing...`, or `, sending...` participial tails left on sentence endings?
3. **Noun check:** Are recurring characters and props named consistently without epithet cycling (`"the older man"`, `"the dark garment"`)?
4. **Connector check:** Are `However,`, `Furthermore,`, `Meanwhile,`, and `Ultimately,` completely gone from the narration?
5. **Exit check:** Does every scene and major beat stop cleanly on a concrete image, sound, or unfinished action without any narrator summary?

---

<!-- FILE: naturalprose/references/prose-audit-and-judges.md -->

# Prose Audit, Stylometric Self-Check & Blind Judges

Use this reference after drafting or revising non-dialogue prose in either Report Mode or Story Narration Mode. Every threshold below comes from our 6-PDF human corpus benchmark and targets publication-grade writing with zero artificial degradation.

---

## 1. Quantitative Stylometric Self-Check

Verify a draft manually on a 400 to 1,000 word sample, or run a quick word/regex script over the full non-dialogue text. Every metric has an explicit pass band and red flag.

| Metric | Target (Pass) | Red Flag (Fail / Revise) | How to Fix |
| :--- | :--- | :--- | :--- |
| **Adjacent sentence-length jump (`|Δ|`)** | Mean `|Δ|` around **8 to 12 words** across consecutive sentences (corpus: 8.95 to 11.42w); SD **8.9 to 10.8w** (CV **0.41 to 0.58**) | Flat runs of 4+ sentences stuck in an 18 to 24 word band (SD `< 7.0w`, CV `< 0.35`, or choppy 5 to 7 word metronome runs) | Pair a short 5 to 9 word declarative anchor with a longer 22 to 32 word sentence carrying concrete detail or reasoning. |
| **Paragraph geometry** | Reports: SD **2.1 to 3.1 sents** mixing 1 to 2 sentence anchors with 5 to 8 sentence developed blocks; Story: uneven beats around dialogue | 4+ consecutive paragraphs of nearly identical sentence count (SD `< 1.2` in reports) | Merge related claims into one fuller analytical block, or isolate a high-weight turn/finding as a crisp 1 to 2 sentence paragraph. |
| **Trailing participial `-ing` riders** | **<= 0.3 per 1,000 words** (near zero) | `..., highlighting / underscoring / ensuring / demonstrating / reflecting / allowing / providing / fostering / creating / suggesting / casting / leaving ...` tacked onto sentence ends | Split into a second finite-verb sentence, convert to a main clause, or cut the tacked-on commentary altogether. |
| **Prose em-dash crutches** | **0** in non-dialogue prose | Em dashes (`U+2014`) used for dramatic pivots, parenthetical padding, or breathless narration | Use periods, commas, colons, or parentheses. (In fiction, reserve em dashes strictly for spoken interruptions or abrupt close-POV intrusive thoughts under `naturalwriter`.) |
| **Copula avoidance** | **<= 0.26 per 1,000 words** (near zero; `is`, `was`, `has` carry normal load) | `serves as`, `stands as`, `acts as a testament to`, `plays a key/pivotal role in`, `represents a shift` | Replace with plain `is`, `was`, `does`, or a concrete action verb naming what actually happened. |
| **`"not X, but Y"` narration contrasts** | Reports: **<= 0.40 / 1k** (justified factual correction only); Story narration: **0** | `"It was not X, but Y"`, `"not just X, but Y"`, `"does not merely X; it Y"` used for emphasis | State what the thing actually is or does directly. |
| **Decorative abstract triads** | **0** | Rhythm-padded threesomes of abstract nouns or adjectives (`clarity, efficiency, and resilience`; `silent, watchful, and cold`) | Keep one exact detail or two asymmetric specifics. Use three items only when enumerating three distinct real components or steps. |
| **Bow-tie & `"Overall..."` closers** | **0** | Paragraphs or sections ending in `"Overall, these findings highlight..."`, `"In conclusion, this underscores..."`, or neat moral takeaways | Delete the wrap-up sentence. End on the final data point, limitation, concrete physical beat, or unresolved detail. |
| **Exact noun stability** | **100% stable** on technical terms, systems, variables, and character names | Synonym-cycling (`the model` -> `the architecture` -> `the framework` -> `the solution`) or epithet-cycling (`the taller man`, `the raven-haired detective`) | Repeat the exact technical term or character name/pronoun. Clarity beats faux variety. |
| **Connectors & calibrated hedges** | Reports: formal openers **<= 0.55 / 1k**, plain hedges **5 to 11 / 1k**; Story: **0** essay connectors, perceptual hedges on inferences only | Sentence-initial essay stackers (`Furthermore,`, `Moreover,`, `Additionally,`, `Consequently,`), report hedges `< 2 / 1k`, or inflated prestige lexicon (`delve`, `pivotal`, `testament`, `underscore`, `seamless`, `robust`, `tapestry`, `realm`, `leverage`) | Cut unnecessary transition adverbs, move `however` mid-sentence in reports, or use physical causality in fiction. Swap prestige lexicon for plain accurate wording. |
| **Integrity & grammar hygiene** | **Zero shortcuts**; clean, accurate grammar and punctuation | Homoglyph character swaps, invisible Unicode, deliberate typos, broken syntax, or synonym-spinner/paraphraser jank | Rewrite clean, natural sentences from first principles. Never degrade correctness to game detectors. |

### Quick Script Check Recipe (Optional Verification)

For long drafts (800+ words), compute stylometrics directly before running a judge pass:
1. Strip code blocks, tables, citations/headers (and quoted spoken dialogue in Story Mode) to isolate non-dialogue prose.
2. Split into sentences and compute mean adjacent `|len(s[i]) - len(s[i-1])|` (target 8 to 12 words) plus longest consecutive run within 18 to 24 words.
3. Count sentences per paragraph and flag any run of 4+ paragraphs differing by <= 1 sentence.
4. Regex-count trailing participial riders (`,\s+(highlighting|underscoring|ensuring|demonstrating|reflecting|allowing|providing|fostering|creating|suggesting|casting|leaving|signaling|showcasing|emphasizing|illustrating)\b`) normalized per 1,000 words (target <= 0.3).
5. Count em dashes (`U+2014`), copula dodges (`serves as`, `stands as`, `plays a .* role`), `"not .* but"` frames, sentence-initial `Furthermore|Moreover|Additionally|Consequently|Overall,`, and non-ASCII homoglyphs (Cyrillic/Greek lookalikes inside Latin words: must be **0**).

---

## 2. Blind Subagent Judge Templates

For short passages (under ~600 words), run the Quantitative Self-Check and judge criteria yourself. For full report sections, assignments, chapters, or revision passes, spawn a blind subagent (`invoke_subagent` with `TypeName` `self` or `critic`) using the matching template below.

### Blind Judge Protocol
1. **No priming:** Pass only the draft and minimal factual context. Omit drafting excuses, prompt history, and claims like *"I tried to make this sound more human."*
2. **Diagnose only:** Judges locate flaws and prescribe minimal fix directions. The main writer applies edits while protecting the Keep List.
3. **2-round cap:** Cap audit-and-revision cycles at **2 rounds** per section or chapter. Further passes flatten sentence contrast and reintroduce mechanical uniformity.

---

### Judge Template A: Report / Academic Prose Auditor

Use for project reports, FYPs, technical documentation, lab reports, literature reviews, and essays. Copy and fill bracketed fields:

```markdown
You are **Judge Template A: Report / Academic Prose Auditor**.
Audit strictly; do not rewrite the document. Your job is to detect both AI prose monotony/tells AND sloppy grammar or paraphraser jank so the output stays genuinely human and publication-grade.

### Inputs
- **Draft to Audit:** [Paste text or file path]
- **Document Type & Section:** [e.g., FYP Chapter 3 Methodology / Technical Report Results / Essay Argument]
- **Target Register & Citation Style:** [e.g., formal undergraduate engineering report, IEEE / plain technical memo / APA]
- **Core Technical Terms (must stay exact):** [List exact system, algorithm, dataset, or variable names]

### Audit Checks
1. **Burstiness & Paragraph Geometry:**
   - Estimate adjacent sentence-length jumps (`|Δ|` = mean absolute word-count difference between consecutive sentences; target **8 to 12 words**). Flag monotone runs of 4+ consecutive sentences sitting around 18 to 24 words.
   - Flag uniform paragraph shapes (4+ consecutive paragraphs of nearly identical length).
2. **Structural AI Tells:**
   - Trailing participial `-ing` riders (`highlighting`, `underscoring`, `ensuring`, `demonstrating`, `reflecting`, `allowing`, `providing`, `fostering`, `creating`, `suggesting`, `showcasing`). Target <= 0.3 per 1,000 words.
   - `"Overall, these findings..."`, `"In summary, this demonstrates..."`, or bow-tie summary sentences tacked onto paragraphs/sections.
   - Symmetrical comparison templates (`"While X offers A, Y provides B"` repeated across consecutive paragraphs; mechanical pro/con mirroring).
   - Em-dash prose crutches, copula avoidance (`serves as`, `stands as`, `plays a key role`), `"not X, but Y"` staging contrasts, and decorative abstract triads.
3. **Lexical & Terminological Precision:**
   - Buzzword inflation (`delve`, `pivotal`, `testament`, `underscore`, `seamless`, `robust`, `holistic`, `leverage`, `landscape`). Check whether hedges use plain calibrated words (`may`, `often`, `usually`, `fairly`).
   - Synonym cycling on core technical terms, systems, datasets, or metrics. Every core term must keep one stable name.
   - Stacked sentence-initial essay transitions (`Furthermore,`, `Moreover,`, `Additionally,`). Check for direct logic or mid-sentence pivots (`"This method, however,..."`).
4. **Publication-Grade Quality & Integrity Guard:**
   - Flag any sloppy grammar, subject-verb disagreement, awkward collocations, unnatural thesaurus swaps ("paraphraser jank"), or imprecise claims introduced while trying to sound casual.
   - Flag any integrity red flags (suspicious homoglyphs, unnatural spelling errors, or altered technical quotes/numbers).

### Output Format (Strict)
1. **Verdict:** `PASS` / `MINOR POLISH` / `REVISE` + 2-sentence diagnosis naming the dominant issue (AI monotony, structural tells, lexical drift, or grammar/paraphraser jank).
2. **Quantitative Snapshot:** Estimated mean `|Δ|`, longest uniform paragraph streak, trailing `-ing` count, em-dash count, and top repeated tell.
3. **Top 3 Highest-Leverage Fixes:** Ordered by impact on readability and naturalness.
4. **Located Findings Table:**
   | Severity (High/Med/Low) | Location / Exact Quote | Category (Burstiness / Paragraph Shape / Trailing -ing / Summary Reflex / Symmetrical Template / Structural Crutch / Transitions / Buzzword / Synonym Cycling / Grammar-Jank / Integrity) | Why It Fails | Minimal Fix Direction |
5. **Keep List (2 to 3 items):** Specific sentences or paragraphs whose cadence, clarity, and precision already read like strong human technical writing, so revision protects them.
```

---

### Judge Template B: Story Narration Prose Auditor (Non-Dialogue)

Use for fiction drafts alongside `naturalwriter`. Audits **non-dialogue narration paragraphs only** (leave spoken dialogue calibration, character voice exchanges, and physical choreography to `naturalwriter`'s judges). Copy and fill bracketed fields:

```markdown
You are **Judge Template B: Story Narration Prose Auditor (Non-Dialogue)**.
Audit strictly; do not rewrite the scene. Inspect ONLY the non-dialogue narrative prose surrounding spoken lines. Leave spoken dialogue lines to `naturalwriter`.

### Inputs
- **Draft to Audit:** [Paste scene/chapter or file path]
- **POV, Tense & Genre Tone:** [e.g., Close 3rd past, grounded contemporary drama / 1st present, noir thriller]
- **Canonical Character Names:** [Exact names to use instead of epithets]
- **`naturalwriter` Keep List (Protected Beats):** [Paste any Keep List items from `naturalwriter` Judge Pass 1, or write "None yet"]

### Audit Checks
1. **Beat Cadence & Paragraph Asymmetry:**
   - Check adjacent sentence-length variation (`|Δ|` = mean absolute word-count difference between consecutive narrative sentences; target **8 to 12 words**). Flag both flat 18 to 24 word essay-narration runs AND choppy 5 to 7 word robotic minimalism streaks.
   - Flag uniform narration block lengths between dialogue beats (e.g., identical 3-sentence action blocks after every spoken line).
2. **Narrative AI Tells:**
   - Atmospheric `-ing` riders tacked onto beats (`..., casting long shadows`, `..., leaving a heavy silence`, `..., sending a shiver`, `..., creating an eerie glow`). Target <= 0.3 per 1,000 words.
   - Epithet cycling (`the taller man`, `the younger woman`, `the raven-haired knight`, `the older detective`) instead of plain names and pronouns.
   - Sensory triads (`the smell of rain, rust, and old paper`; `cold, dark, and empty`), `"not X, but Y"` narration contrasts, copula avoidance, and em-dash narration crutches.
3. **Narrator Restraint & Hard Stops:**
   - Narrator editorializing (explaining the emotion or thematic meaning right after concrete action already showed it).
   - Bow-tie scene or section endings (neat moral, thematic pull-quote, or summary reflection instead of ending on a concrete action, detail, or line).
   - Essay connectors bleeding into fiction narration (`however`, `furthermore`, `moreover`, `meanwhile`, `consequently`, `additionally`, `ultimately`, `in contrast`, `overall`).
4. **Living-Voice Preservation (Respect `naturalwriter`):**
   - Do NOT flag items on the `naturalwriter` Keep List.
   - Do NOT penalize warm close-POV interiority, character-specific diction, natural informal syntax in free indirect thought, strategic passive voice when a character is acted upon, abrupt close-POV intrusive-thought em dashes, or deliberate spoken interruptions inside dialogue.
   - Flag only mechanical AI narration habits or stiff over-scrubbing that hurts immersion.

### Output Format (Strict)
1. **Verdict:** `PASS` / `MINOR POLISH` / `REVISE` + 2-sentence diagnosis.
2. **Quantitative Narration Snapshot (Non-Dialogue Only):** Estimated mean `|Δ|`, uniform paragraph streak, atmospheric `-ing` rider count, epithet-cycling hits, and em-dash narration count.
3. **Top 3 Highest-Leverage Fixes:** Ordered by narrative immersion impact.
4. **Located Findings Table:**
   | Severity (High/Med/Low) | Location / Exact Quote | Category (Beat Cadence / Paragraph Shape / Atmospheric -ing / Epithet Cycling / Sensory Triad / Narration Crutch / Editorializing / Bow-Tie Ending / Essay Connector / Over-Scrubbing) | Why It Breaks Immersion | Minimal Fix Direction |
5. **Narration Keep List (2 to 3 items):** Strong narrative beats and transitions to preserve alongside `naturalwriter`'s Keep List.
```

---

## 3. Compatibility & Precedence Matrix

Use this matrix whenever `naturalprose` runs alone or stacks with other writing skills.

### 3.1 Report & Assignment Stack (`naturalprose` alone OR `naturalprose` + `humanizer`)

| Scope | Primary Owner | Role & Boundary |
| :--- | :--- | :--- |
| Macro structure, section flow, burstiness (`|Δ|` 8 to 12 words), uneven paragraph shapes, finite-verb endings, exact noun stability, calibrated hedges, concrete data grounding, and quantitative/blind-judge auditing | **`naturalprose`** | Run first during drafting and structural revision. Governs all Report Mode decisions. |
| Final surface-level AI-phrase sweep (catching lingering staging phrases, buzzwords, or chat leftovers) | **`humanizer`** (optional) | Run second as a light surface pass only. Keep `naturalprose`'s sentence-length variance, uneven paragraph geometry, and exact terminology intact. |
| Fiction dialogue, character psychology, story workflow | **DO NOT LOAD** | Never load `naturalwriter` or `creative-writing` for academic reports, FYPs, or technical assignments. |

### 3.2 Story Stack (`naturalprose` + `naturalwriter` + `creative-writing`)

| Scope | Primary Owner | Role & Boundary |
| :--- | :--- | :--- |
| Project setup, outlining, pacing architecture, durable KB/canon (`story-memory`), prose-mode selection, and overall editorial workflow (`story-workflow`, `story-review`, `reader-sim`) | **`creative-writing` / `creative-writing-skills`** | Owns macro story management and canon tracking across chapters. |
| Spoken dialogue, context x character x relationship register, character psychology/aliveness, emotional residue, L2/cross-cultural voices, genre/NSFW dynamics, physical choreography, and over-correction ceilings | **`naturalwriter`** | Owns every spoken line, character voice fingerprint, and the protected **Keep List** of alive beats. |
| **Non-dialogue narrative prose:** beat rhythm jumps (`|Δ|` 8 to 12 words), paragraph asymmetry, finite-verb endings (killing atmospheric `-ing` tails), exact name/noun stability (killing epithet cycling), concrete sensory grounding, killing essay connectors/editorializing, and hard scene stops | **`naturalprose`** | Owns the prose fabric around dialogue. Defers to `naturalwriter` inside spoken lines, close-POV free indirect thought where character voice overrides prose rules, and every item on `naturalwriter`'s Keep List. |

### 3.3 Conflict & Loop Coordination Rules
- **No double-loop over-polishing:** Count `naturalprose` judge passes inside any active workflow's critique budget (maximum **2 total critique-and-revision rounds** per report section or fiction chapter).
- **Voice wins inside close-POV thought:** If a close-POV character thinks in colloquial fragments or uses a deliberate cut-off em dash in an intrusive thought, `naturalwriter` takes precedence for that beat. Everywhere else in narration, `naturalprose` governs.
- **Fact & term lock in reports:** When pairing `naturalprose` with `humanizer`, zero facts, numbers, citations, rankings, or exact technical terms may be dropped, invented, or swapped for synonyms during the final sweep.
