# Natural Writing Skills (`naturalwriter` + `naturalprose`)

Two modular AI writing skills designed to stop LLMs from writing robotic, stiff, or AI-sounding fiction and reports — without degrading grammar or using evasion tricks.

## What's Inside

### 1. `naturalwriter` — Living Characters & Context-Adaptive Dialogue
Located at [`skills/naturalwriter/`](./skills/naturalwriter/SKILL.md) (single-file export: [`exports/naturalwriter-complete.md`](./exports/naturalwriter-complete.md)).

Eliminates both **Wall A** (classic AI slop: therapist-speak, `"not X, but Y"`, forced triads, stock physical tells, purple romance/erotica clichés) and **Wall B** (over-correction into clipped 2-word Hemingway-bot telegrams or stammer-bot filler spam).

- **`references/dialogue-engine.md`** — Dynamic 3-axis dialogue matrix (Character Temperament × Relationship Code-Switching × Scene Emotional Pressure), era/class/culture glue calibration, 3+ speaker group dynamics, and concrete anti-overcorrection ceilings.
- **`references/living-characters.md`** — Competing motives, emotional inertia/residue across scenes, private agendas, banning therapist-speak, replacing universal stock tells (`breath hitched`, `jaw clenched`, `eyes darkened`) with character-specific physical habits, and cumulative voice drift.
- **`references/narrative-humanity.md`** — Solving the anti-slop paradox, 5-level psychic distance, 1st/2nd/3rd POV anti-robot traps, rhythm contrast, and unresolved endings.
- **`references/genres-and-formats.md`** — Format and genre craft with Before/After rewrites across novels, short stories, fanfic/AU, serials, scripts/Visual Novels, romance, doomed romance, mature/NSFW romance and erotica, horror, comedy, sci-fi/fantasy, and slice-of-life.
- **`references/multilingual-and-cultural.md`** — Non-native English (L2) proficiency tiers (keeping adult intelligence sharp at every fluency level), grounded L1-to-L2 transfer patterns (zero phonetic caricature), anime/manga/game localization modes, author-blindness safety rules, and an ask-before-guessing clarification protocol.
- **`references/anti-robot-audit.md`** — Read-aloud tests, spatial/body choreography checks, standalone blind subagent judge templates, and skill precedence rules.

### 2. `naturalprose` — Empirical Human Non-Dialogue Prose (Reports & Story Narration)
Located at [`skills/naturalprose/`](./skills/naturalprose/SKILL.md) (single-file export: [`exports/naturalprose-complete.md`](./exports/naturalprose-complete.md)).

Grounded in a 6-document, 67,000+ word forensic stylometric audit of human theses and peer-reviewed publications. Targets publication-grade English with **zero** homoglyphs, **zero** fake typos, and **zero** paraphraser word-spinning.

- **`references/empirical-mechanics.md`** — The 7 empirical human-prose laws (adjacent sentence-length jumps `|Δ|` 8–12 words, uneven paragraph geometry, finite-verb endings killing trailing `-ing` riders, exact noun stability & direct copulas, linear forward chaining, mid-sentence connectors & hard stops, calibrated plain hedging, and immediate concrete grounding).
- **`references/report-and-assignment-mode.md`** — Section-by-section Before/After playbooks for introductions, asymmetric literature reviews, methodology/specs, results/tables, limitations/conclusions, clean SVO paraphrasing, and pairing with `humanizer`.
- **`references/story-narration-mode.md`** — Strictly non-dialogue fiction narration around dialogue beats, preventing Wall B1 Hemingway-bot clipping while removing atmospheric `-ing` tails, epithet cycling, sensory triads, essay connectors, and bow-tie endings.
- **`references/prose-audit-and-judges.md`** — Quantitative stylometric self-check table, optional script verification recipe, two standalone blind subagent judge templates (Report & Story Narration), and the compatibility/precedence matrix.

---

## Recommended Skill Stacks

| Task | Recommended Stack |
| :--- | :--- |
| **Project Reports, FYPs & Technical Assignments** | `naturalprose` alone, or `naturalprose` (structure & burstiness) + `humanizer` (final phrase sweep) |
| **Stories, Novels, Fanfic, Scripts & Visual Novels** | `creative-writing` (planning/canon) + `naturalwriter` (dialogue, living characters, L2/NSFW/genre) + `naturalprose` (non-dialogue narration) |

---

## Installation & Usage

### Antigravity / Claude Code / Cursor / Codex (Skill Folder Format)
Copy the folders inside `skills/` into your agent's global or project skills directory:

- **Antigravity (Global):** `~/.gemini/config/skills/`
- **Claude Code (Global):** `~/.claude/skills/`
- **Project-local (Antigravity / Cursor / Codex):** `.agents/skills/`

```bash
cp -r skills/naturalwriter ~/.gemini/config/skills/
cp -r skills/naturalprose ~/.gemini/config/skills/
```

### ChatGPT Projects, Claude Projects, Gemini Gems & Other AIs (Single-File Upload)
Upload the self-contained merged Markdown files directly from `exports/`:
- [`exports/naturalwriter-complete.md`](./exports/naturalwriter-complete.md)
- [`exports/naturalprose-complete.md`](./exports/naturalprose-complete.md)

## License

MIT License — see [LICENSE](./LICENSE).

## What's New in v2

- **In-Character Dark & Gallows Humor (`naturalwriter`):** Replaced the overbroad §B.3 serious-moment ban so winking authorial meta-snark stays banned while morbid, nervous, or coping humor thrives across Blunt, Formal, Quiet, and Irreverent temperaments—including jokes that misfire into awkward silence.
- **Bounded Unpredictability + `Never-Breaks` (`naturalwriter`):** Upgraded the §6 Scene-Entry Anchor to `[Voice | Stress/Residue | 1-2 Never-Breaks]` so characters can take non-optimal, in-character swerves without breaking canon.
- **Failed Conversational Bids & Altered-State Mechanics (`naturalwriter`):** Added failed-bid realism (zero per-scene quotas) and altered-state cognitive patterns (intoxication, severe fatigue, fever) to `dialogue-engine.md`.
- **Beat-Level AI Plot-Rail Check (`naturalwriter`):** Added an Asymmetric Exit check to Judge Pass A to catch predictable `friction -> neat confession -> mutual softening` rails.
- **Bundled Deterministic Auditor (`naturalprose/scripts/audit_prose.py`):** Zero-dependency Python script (`--mode report|story`, `--allow-low-burstiness`) with `±7w` context snippets for `-ing` riders and `A, B, and C` chains.
- **Unified 2-Pass Blind Judge Architecture (`>= 600w`) & Inline Hard Gates:** Collapsed stacked story audits from 3 passes to 2 parallel passes (`Keep_Union`), added 10-line Hard Gates + 5-line Handoff Blocks to both `SKILL.md` files, and fixed the 3-verb action chain in `story-narration-mode.md` Example 2.
