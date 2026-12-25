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
