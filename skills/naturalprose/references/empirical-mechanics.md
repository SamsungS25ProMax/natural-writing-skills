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
