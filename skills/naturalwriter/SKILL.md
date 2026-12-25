---
name: naturalwriter
description: >-
  Write and revise natural, human-sounding fiction with living characters and
  context-adaptive dialogue across every story format and genre, including
  novels, short stories, fanfiction, serials, scripts, visual novels, romance,
  doomed romance, horror, comedy, fantasy, sci-fi, slice-of-life, mature or
  NSFW romance and erotica, and foreign-origin or non-native English (L2)
  characters. Use when drafting, rewriting stiff dialogue, fixing prose that
  sounds robotic, or auditing any story to eliminate both classic AI slop and
  clipped, emotionless over-correction. Pairs cleanly with creative-writing
  skills.
---

# NaturalWriter

Eliminate robotic storytelling and flat characters across all fiction formats and genres while keeping emotional pulse and distinct voice intact.

## The Two-Wall Trap

AI fiction breaks against two opposite walls. Stay clear of both:

1. **Wall A (Classic AI Slop):** Therapist-speak dialogue, symmetrical ping-pong banter, `"not X, but Y"` narration contrasts, forced triads, tidy-summary scene closers, universal stock tells (`breath hitched`, `jaw clenched`, `eyes darkened`, `electricity shot down her spine`), purple romance/erotica euphemisms, and interchangeable voices.
2. **Wall B (Over-Correction):**
   - **Wall B1 (Hemingway-Bot / Clipped Telegrams):** Applying essay anti-slop rules blindly to fiction, creating choppy 2-word exchanges (`"Hurt?" / "Bad." / "Walk?" / "Can."`) and icy stoicism that drains feeling out of grief, comedy, or romance.
   - **Wall B2 (Stammer-Bot / Filler Spam):** Over-correcting Wall B1 by scattering ellipses (`...`), `"Hey,"` openers, and trailing `", okay?"` tags across routine lines.

Human fiction lives between the walls: concrete, emotionally audible, uneven in rhythm, and shaped by who is speaking, to whom, and under what pressure.

## Progressive Loading Map

Load only the reference module(s) relevant to the current pass:

| Need | Load Module |
| :--- | :--- |
| Dynamic context × character × relationship dialogue, era-matched glue, group dynamics, over-correction ceilings | [references/dialogue-engine.md](./references/dialogue-engine.md) |
| Making characters feel alive: contradictions, emotional residue, embodied habits, asymmetric agency, killing stock tells | [references/living-characters.md](./references/living-characters.md) |
| Solving the anti-slop paradox in narration, psychic distance, 1st/2nd/3rd POV interiority, rhythm contrast, unresolved endings | [references/narrative-humanity.md](./references/narrative-humanity.md) |
| Format & genre craft with Before/After examples (novels, short stories, fanfic/AU, serials, VN/scripts; Romance, NSFW/Erotica, Horror, Comedy, Sci-Fi/Fantasy, Slice-of-Life) | [references/genres-and-formats.md](./references/genres-and-formats.md) |
| Foreign-origin, anime/manga/game localization, and non-native English (L2) characters, author-blindness safety, and clarification prompts | [references/multilingual-and-cultural.md](./references/multilingual-and-cultural.md) |
| Read-aloud tests, spatial/body continuity checks, blind subagent judge templates, and skill precedence rules | [references/anti-robot-audit.md](./references/anti-robot-audit.md) |

## Non-Negotiable Core Principles

1. **Dialogue Is Dynamic, Never Static.** Calibrate every spoken line along three axes before drafting:
   - **Character:** temperament, verbal habits, class/education, humor, emotional openness.
   - **Relationship:** how this speaker code-switches for a lover vs. a stranger, boss, sibling, or rival.
   - **Context:** casual banter, panic, fatigue, simmering fight, grief, tenderness, or physical intimacy.
   - Keep conversational glue appropriate to the character's **era, class, and world** (modern `"I mean / you know / come on"` vs. historical/formal `"surely / for all that / still"`). Reserve clipped fragments for moments that earn them (shock, cold fury, emergencies, or a genuinely terse speaker).
2. **Characters Have Friction and Residue.** Real people hold competing wants, snap at people they love, apologize badly, misread cues, fixate on tiny details when overwhelmed, and carry emotional hangovers into the next scene. Drop neat therapy resolutions and symmetrical 1-to-1 banter volleys.
3. **Stay In-Character Under Heat or Stress (Including Intimate / NSFW Scenes).** Never melt distinct characters into generic romance-bot or action-hero templates when intensity spikes. A shy character stays flustered; a deflective character still cracks crooked half-jokes until overwhelmed. Track physical choreography, weight, clothes, and hands cleanly.
4. **Strip Narrator Slop, Keep Human Pulse.** Cut `"not X, but Y"` contrasts in narration (max 1 deliberate rhetorical rebuttal per chapter in dialogue), forced triads, bow-tie moral endings, em-dash crutches in prose (reserve em dashes strictly for spoken interruptions or abrupt intrusive thoughts), and universal somatic macros (`breath hitched`, `jaw clenched`). Keep warmth, honest vulnerability, and uneven rhythm in close-POV thoughts and speech.
5. **Respect Over-Correction Ceilings.** Never trade clipped speech for stammering. Per ~400 words of dialogue-heavy prose: max 1 to 2 ellipses (`...`), 0 pronoun stutters by default, max 1 to 2 vocative names, max 1 filler opener (`"Hey,"`, `"Look,"`, `"Wait,"`) per speaker per exchange, and max 1 trailing `", okay?"` filler tag per scene (standalone responsive check-ins like `"Okay?"` during intimacy or injury care do not count as filler).
6. **Ask Before Guessing When Unsure.** Just like `creative-writing` workflows, whenever an unanswered detail would noticeably change how a character speaks or acts (such as nationality or native language, English proficiency tier, anime/game localization style, bilingual code-switching, age, relationship dynamic, or mature content boundaries), state a brief default read and ask only the specific clarifying questions needed, all at once, before drafting. Never invent untranslated sentences in a language the author cannot read and verify.

## Execution Workflow

1. **Calibrate Before Drafting (and Clarify Gaps):** Pick format, genre, POV psychic distance, and each character's voice fingerprint. Load [references/dialogue-engine.md](./references/dialogue-engine.md), [references/genres-and-formats.md](./references/genres-and-formats.md), and [references/multilingual-and-cultural.md](./references/multilingual-and-cultural.md) (for foreign-origin, anime/game, or non-native English characters) as needed. If key character voice or proficiency details are missing, ask targeted clarifying questions in one compact turn before writing.
2. **Draft for Aliveness First:** Write the full scene around competing wants, unspoken stakes, and concrete sensory cues rather than sterile minimalism.
3. **Run the Two-Wall Audit:**
   - For short scenes (under ~600 words), run both passes yourself cleanly after drafting.
   - For full chapters, multi-scene drafts, or revision requests, spawn two independent blind judge subagents using the ready-made prompts in [references/anti-robot-audit.md](./references/anti-robot-audit.md):
     - **Judge Pass 1 (Voice & Aliveness):** Catch Wall A slop, Wall B1 clipped telegrams, Wall B2 filler spam, and OOC convergence under heat or stress. Build a 2 to 3 item **Keep List** of alive lines/beats that revision must preserve.
     - **Judge Pass 2 (Logic & Choreography):** Catch spatial/body impossibilities (hands, clothes, props, distances, timelines), emotional amnesia, and broken genre payoff.
4. **Revise Only What Failed:** Protect everything on the Keep List. Cap critique-and-revision cycles at 2 rounds per chapter so polishing never sands away human texture.

## Compatibility With Other Skills

- **With `creative-writing` and `creative-writing-skills`:** Use those skills for project setup, outlining, KB/canon memory (`story-memory`), prose modes, and editorial stages. When loaded alongside `creative-writing-craft`, `naturalwriter` governs living dialogue cadence, over-correction ceilings, character aliveness, and format/genre (including mature/NSFW) calibration. Count `naturalwriter` judge passes toward any active workflow's critique limit (such as `story-workflow`).
- **With `stop-slop` and `humanizer`:** Follow their bans on classic Wall A narrator tells (`"not X, but Y"`, forced triads, tidy closers, purple buzzwords, em-dash prose crutches). **Override** nonfiction rules that ban conversational softeners, hedges, imperfect spoken grammar, spoken or load-bearing narrative adverbs, and powerless/acted-upon passive voice.
