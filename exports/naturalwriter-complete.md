---
name: naturalwriter
description: Write and revise natural, human-sounding fiction with living characters, bounded unpredictability, context-fitting dark/gallows humor, and dynamic dialogue across every story format and genre, including novels, short stories, fanfiction, serials, scripts, visual novels, romance, doomed romance, horror, comedy, fantasy, sci-fi, slice-of-life, mature or NSFW romance and erotica, and foreign-origin or non-native English (L2) characters. Use when drafting, rewriting stiff dialogue, fixing prose that sounds robotic, or auditing any story to eliminate both classic AI slop and clipped, emotionless over-correction. Pairs cleanly with creative-writing skills and naturalprose.
---
# NaturalWriter v2

Eliminate robotic storytelling and flat characters across all fiction formats and genres while keeping emotional pulse, dark humor, bounded unpredictability, and distinct voice intact.

## 10-Line Hard Gate (Always Active)

- **Escape Wall A (AI Slop):** Zero therapist-speak, zero `"not X, but Y"` narration contrasts (max 1 deliberate rhetorical rebuttal per chapter in dialogue), zero forced triads, zero bow-tie closers, zero stock somatic macros (`breath hitched`, `jaw clenched`, `eyes darkened`), and zero prose em-dashes (reserve em-dashes strictly for spoken interruptions or abrupt intrusive thoughts).
- **Escape Wall B (Over-Correction):** Zero clipped 2-word Hemingway-Bot telegrams in warm/relaxed scenes, and respect per-400-word dialogue ceilings: max 1-2 ellipses, 0 pronoun stutters by default, max 1-2 vocative names, max 1 filler opener (`"Hey,"`, `"Look,"`, `"Wait,"`) per speaker per exchange, and max 1 trailing `", okay?"` tag per scene.
- **Voice Before Plot:** Calibrate every line on Character x Relationship x Context; strip tags on 6-12 lines and verify speakers diverge on rhythm and syntax alone.
- **Bounded Unpredictability:** Set `[Voice | Stress/Residue | 1-2 Never-Breaks]` before drafting. Allow non-optimal beats that break habit, politeness, or the expected AI scene script, never a `Never-Break` core value.
- **In-Character Humor & Misfires:** Ban winking authorial meta-snark; allow dark, gallows, or nervous humor across all temperaments when it exposes coping, fatigue, or denial, and let jokes misfire into silence instead of smoothing them over.
- **Stay In-Character Under Heat/Stress:** Never flatten distinct voices into romance-bot, erotica-bot, or action-hero templates; track hands, clothes, weight, and props cleanly.
- **Altered States:** Render drunkenness, exhaustion, or shock through associative leaps, looping grievances, and sudden quiet drops, never cartoon slurring.
- **Asymmetric Exits:** Reject tidy `friction -> neat confession -> mutual softening` plot rails; end with emotional temperature shifted in a way neither character planned.
- **Ask Before Guessing:** When missing voice, L2 proficiency, localization mode, or heat boundaries would shift the scene, state a brief default and ask once in a compact block.
- **Unified 2-Pass Audit (`>= 600w`):** Run `scripts/audit_prose.py --mode story` (from `naturalprose`), then run 2 parallel blind judge passes (Pass A: Voice+Narration, Pass B: Continuity+Choreography), preserving `Keep_Union = Keep_A U Keep_B` across at most 2 revision rounds.

## Cross-Skill Handoff Block

- **With `naturalprose`:** `naturalwriter` owns spoken dialogue, voice fingerprints, character psychology, L2/cultural voices, genre/NSFW dynamics, and `Keep_A`; `naturalprose` owns non-dialogue narration cadence, finite-verb endings, exact noun stability, hard stops, and `scripts/audit_prose.py`.
- **With `creative-writing` / `story-workflow`:** Those skills own outlining, KB/canon memory, and editorial stages; count `naturalwriter` judge rounds toward any active workflow's critique cap.
- **With `humanizer` / `stop-slop`:** Keep their Wall A narrator bans; override nonfiction bans on spoken softeners, hedges, imperfect spoken grammar, and load-bearing adverbs.
- **Single Canonical Precedence Matrix:** Defer all cross-skill conflict resolution to `naturalprose/references/prose-audit-and-judges.md`.
- **Zero Duplication:** Never run a third separate judge pass when stacked; Pass A combines `naturalwriter` Voice/Aliveness with `naturalprose` Narration checks.

## Progressive Loading Map

Load only the reference module(s) relevant to the current pass:

| Need | Load Module |
| :--- | :--- |
| Dynamic context x character x relationship dialogue, altered states, failed bids, group dynamics, ceilings | [references/dialogue-engine.md](./references/dialogue-engine.md) |
| Living characters: contradictions, emotional residue, `Never-Breaks` anchor, Bounded Unpredictability | [references/living-characters.md](./references/living-characters.md) |
| Narrative humanity core card: psychic distance, POV interiority, rhythm contrast, unresolved endings | [references/narrative-humanity.md](./references/narrative-humanity.md) |
| Format & genre craft: Romance, NSFW/Erotica, Comedy & Dark/Gallows Humor, Horror, Sci-Fi/Fantasy, Slice-of-Life | [references/genres-and-formats.md](./references/genres-and-formats.md) |
| Foreign-origin, anime/manga/game localization, and non-native English (L2) characters | [references/multilingual-and-cultural.md](./references/multilingual-and-cultural.md) |
| Read-aloud tests, choreography checks, unified 2-pass blind judge templates (`Keep_Union`) | [references/anti-robot-audit.md](./references/anti-robot-audit.md) |

## Execution Workflow

1. **Calibrate Before Drafting:** Pick format, genre, POV psychic distance, and a 1-line anchor per character (`[Voice | Stress/Residue | 1-2 Never-Breaks]`). Load only needed modules. Ask clarifying questions once if key voice or L2 details are missing.
2. **Draft for Aliveness First:** Write around competing wants, unspoken stakes, concrete sensory cues, and at least one non-optimal in-character beat that resists safe plot rails.
3. **Run Deterministic + Blind Two-Pass Audit:**
   - Under ~600 words: self-audit with both pass rubrics after drafting.
   - At `>= 600 words` (full scenes, chapters, or revisions): run `python3 scripts/audit_prose.py <draft> --mode story` (if `naturalprose` is present), then spawn **Pass A (Voice + Narration)** and **Pass B (Continuity, Choreography & Beat-Rail Realism)** in parallel using [references/anti-robot-audit.md](./references/anti-robot-audit.md).
4. **Revise Surgically:** Protect every item in `Keep_Union = Keep_A U Keep_B`. Cap critique-and-revision cycles at 2 rounds per chapter so polishing never sands away human texture.

---

# Dialogue Engine: Dynamic, Context- & Character-Driven Speech

## Core Thesis: Escape Both Walls

Good fiction dialogue has **no single default house style**. Every line is computed live from three variables: who is speaking, who they are speaking to, and what pressure the scene exerts right now.

LLMs routinely crash into either **Wall A** (Classic AI Slop: therapist-speak, exposition dumps, and symmetrical, over-explained banter) or **Wall B** (Over-Correction). Wall B splits into two robotic dialogue traps:

1. **Wall B1 (Clipped AI Telegrams / Staccato Snark):**
   > *"You didn't call."*
   > *"Didn't have time."*
   > *"You had three days."*
   > *"Busy days."*
   Every character sounds like a bruised action-movie banter machine trading 2–5 word quips. It flattens tenderness, grief, warmth, and ordinary talk into identical snark.
2. **Wall B2 (Overcorrected Stammer-Bot):**
   > *"Hey... look, I—I just... I didn't have time to call, okay?"*
   > *"I mean, you had three days, okay? You're just... making excuses, you know?"*
   Trying to fix robotic brevity by spraying ellipses (`...`), `"Hey"`, `"I mean"`, and `", okay?"` onto every turn turns robotic crispness into robotic dithering.

**Operational Rule:** Never pick a global "dialogue vibe." Compute each line from the **3-Axis Dynamic Matrix** below, use human conversational mechanics selectively, and obey the anti-overcorrection ceilings.

---

## The 3-Axis Dynamic Dialogue Matrix

Before generating a character's line, resolve all three axes simultaneously.

### Axis 1: Character Temperament & Voice Fingerprint

Build every speaking character around concrete syntactic and pragmatic habits rather than vague trait adjectives.

| Temperament | Syntax & Length | Directness vs. Evasion | Warmth / Defense Pattern | Verbal Habits & Attention Bias |
| :--- | :--- | :--- | :--- | :--- |
| **Chatty / Deflective** | Compound, run-on, parenthetical detours; speeds up when nervous | Talks *around* the point to control the room; buries the real ask in clause three | Uses jokes, anecdotes, and rapid follow-ups to outrun silence or pity | Self-interruptions (`"wait, no, that's not—"`), hyperbole, concrete tangents |
| **Quiet / Warm** | Short-to-medium plain sentences; unhurried rhythm | Direct on practical care, oblique on grand emotions | Expresses affection through mundane checks (`"Did you eat?"`) rather than speeches | Comfortable leaving gaps; rarely fills dead air; notices physical comfort |
| **Blunt / Guarded** | Tight declaratives; low filler; drops softeners when stressed | Answers the narrow literal slice; refuses to volunteer feelings | Strips sentiment out of facts; pushes back with dry understatement | Short sentences that sound final; avoids rhetorical questions; tracks risk/utility |
| **Formal / Aloof** | Complete clauses; controlled subordination; sparse contractions | Evasive through courtesy, precision, or procedural framing | Weaponizes politeness when angry; warmth shows only as minor concessions | Deliberate lexical choices; pauses before answering; notices status and protocol |
| **Chaotic / Impulsive** | Associative leaps; fragments mixed with sudden long bursts | Blurts first, edits out loud second | Overshares or escalates fast, then backpedals with abrupt honesty | Vivid rough imagery, rhetorical leaps, talks over beats, follows shiny details |

**Cross-Temperament Humor Note:** Humor is not owned by Chatty/Deflective characters—see `genres-and-formats.md` §B.3 for how Blunt, Formal, Quiet, and Irreverent voices deliver dark or dry humor.

**Voice-Blind Test:** Strip all dialogue tags and action beats from 6–12 consecutive lines. If you cannot identify who spoke each line from sentence length, rhythm, and word choice alone, the voices have collapsed to the statistical mean. Rewrite until they diverge.

---

### Axis 2: Relationship & Code-Switching

The **same character** must sound measurably different depending on who is across from them. Intimacy lowers grammatical armor, increases shared shorthand, and invites teasing, whining, soft redundancy, and unfinished thoughts. Distance restores syntax, politeness padding, and self-monitoring.

| Interlocutor | Grammatical Armor | Politeness / Cushion | Shorthand & Subtext |
| :--- | :--- | :--- | :--- |
| **Lover / Intimate Partner** | Low: drops subjects, trails off, lets complaints stay small and petty | Minimal; affection shows in teasing, mild grousing, or soft glue | High shared shorthand; expects the other person to catch half-sentences |
| **Close Friend / Sibling** | Low: casual contractions, loose pacing | Blunt needles mixed with casual care; little preamble | Jumps straight into ongoing jokes or unfinished arguments from last week |
| **Stranger / Acquaintance** | Medium-high: complete sentences, standard register | Social cushions (`"Sorry, do you mind if I squeeze past?"`), conventional scripts | Explicit context; no private references |
| **Boss / Authority Figure** | High: structured clauses, hedged disagreement | Framing before the actual point (`"I wanted to flag..."`) | Self-censorship; carefully chosen neutral verbs |
| **Child** | Simple, concrete, rhythmic | Patient repetition or playful exaggeration; concrete causality | Translates abstract problems into immediate sensory terms |
| **Rival / Enemy** | Tight and deliberate: either icy completeness or clipped control | Zero free emotional data; courtesy turns sharp or disappears | Weaponized subtext; never explains more than necessary |

**Single-Character Code-Switching Demo** *(Same blunt-warm nurse, same core message: "I'm exhausted and I want to leave now.")*

- **To her partner:** *"My feet are done. Please tell me we didn't promise your sister we'd stay for cake."*
- **To her younger brother:** *"Grab your jacket, I'm leaving in two minutes with or without you."*
- **To a polite acquaintance:** *"It was really lovely seeing you. I've got an early shift tomorrow, so I should probably head out."*
- **To her department head:** *"I've handed off the chart notes to Devon. If there's nothing urgent left, I'll wrap up for tonight."*
- **To a rival colleague:** *"My shift ended twelve minutes ago. The rest is yours."*

---

### Axis 3: Scene Context & Emotional Pressure

Emotional state bends a character's baseline voice while keeping its underlying habits intact. A chatty character in grief rambles differently than a guarded character in grief.

| Scene State | Sentence Length & Cadence | Breath, Interruptions & Silences | Conversational Glue & Subtext |
| :--- | :--- | :--- | :--- |
| **Casual Banter / Downtime** | Loose, uneven mix; meandering follow-ups | Easy overlaps, playful callbacks, relaxed beats | High warmth glue (`"wait"`, `"no way"`, `"come on"`); low stakes allow tangents |
| **Frantic Emergency / Crisis** | Short imperatives & compressed nouns; verbs up front | Rapid cutoffs, barked confirmations, zero pleasantries | Glue stripped to zero; only a panicking/chatty voice spills extra words |
| **Bone-Deep Exhaustion** | Flattened rhythm; dropped pronouns; slow simple clauses | Long pauses before answering; half-finished answers left to hang | Minimal energy for defense or wit; blunt honesty slips out by accident |
| **Simmering Argument** | Alternates between clipped jabs and sudden pent-up run-ons | Talking over each other; cutting off mid-justification | Loaded politeness, pointed callbacks, fighting about the proxy issue (the dishes, the keys) |
| **Quiet Grief / Shock** | Either hollowed-out flat statements OR obsessive detours into trivia | Dead pauses; answers delayed by a beat too long | Avoidance of the big noun; fixating on logistics (`"Who's calling the landlord?"`) |
| **Tender Vulnerability** | Uneven: starts tight, loosens mid-sentence, risks plainness | Hesitation before the real clause; quiet action beats instead of speeches | Softeners appear naturally (`"I know it's stupid, but..."`); sincerity without therapy jargon |
| **Flirtation / Heat** | Playful push-pull; shorter turns as tension narrows, slower cadence | Charged pauses; leaning on double meanings; quieter volume | Banter shifts from clever to direct; teasing drops off when real desire surfaces |
| **Deception / Hiding Something** | Either over-detailed (volunteering alibis) or suspiciously tidy | Micro-repairs, too-fast answers, abrupt subject pivots | Flouting relevance; answering a slightly different question than the one asked |
| **Altered States (Drunk / Severe Sleep Loss / Fever)** | Associative leaps, looping on one trivial grievance, over-correcting dignity; never cartoon slurring (`"shhh"`, `"hic"`) | Sudden volume drops, abrupt mid-thought pivots, delayed reaction beats | Lowered filter exposes raw wants or morbid practicality, followed by sudden quiet exhaustion |

#### When Clipped Speech Works vs. When It Ruins a Scene
- **Clipped speech WORKS when:** acute shock, military/tactical comms, physical exertion/out of breath, cold fury clamping down so a character won't explode, deliberate stonewalling.
- **Clipped speech RUINS:** domestic warmth, quiet reconciliation, romantic intimacy, grief where someone babbles to avoid silence, casual friendship, or any scene where two characters are supposed to feel relaxed together.

---

## Human Conversational Mechanics

Real dialogue gets its lifelike texture from pragmatics (how speakers negotiate meaning, dodge blame, and repair missteps) rather than orthographic clutter.

### 1. Pragmatic Glue & Softeners (By Function, Not Habit)
Use discourse markers for the exact social work they perform:
- **Softening a pushback:** `"but"`, `"I mean"`, `"to be fair"` -> *"I mean, you didn't actually tell me you were coming."*
- **Pulling someone back / checking attention:** `"wait"`, `"hold on"`, `"come on"` -> *"Come on, you're not really going to walk home in that."*
- **Conceding or pivoting:** `"anyway"`, `"fine"`, `"honestly"` -> *"Honestly, leave it. It's not worth the drive."*
- **Inviting shared alignment:** `"you know"` (mostly chatty/warm voices, sparingly) -> *"He does that thing when he's lying, you know, where he suddenly cares about the baseboards."*

**Era, Class & Culture Calibration:** Conversational glue must match the story's period, class, and world. Modern casual markers (`"I mean"`, `"you know"`, `"honestly"`, `"come on"`) fit contemporary speech, while historical, secondary-world fantasy, or formal sci-fi voices draw from period-appropriate cushions (`"surely"`, `"for all that"`, `"if you please"`, `"still"`, `"as you say"`, `"well enough"`). Keep contemporary American filler out of non-modern settings. For foreign-origin characters, anime/manga/game localization, and non-native English (L2) proficiency tiers, see [multilingual-and-cultural.md](./multilingual-and-cultural.md).

### 2. Pragmatic Implicature (Flouting Grice's Maxims)
Real people rarely state their thesis. They break conversational expectations so the listener has to infer the truth:
- **Flouting Relevance (dodging an unsafe or painful topic):**
  > *"Are you still furious about Tuesday?"*
  > *"Did you remember to put the chicken in the fridge?"*
- **Flouting Quantity (saying conspicuously too little or too much):**
  > *"How's the new boss?"*
  > *"He's very punctual."* *(Implicature: I can't stand him.)*
- **Proxy Care (saying "I love you" through logistics):**
  > *"Your taillight's out. Leave the keys on the counter before you go to bed, I'll swap the bulb in the morning."*

### 3. Self-Repair & Mid-Sentence Pivots
Instead of robotic stuttering (`"I—I didn't—"`), use **syntactic repair** where a speaker starts one thought, catches the risk or sees the other person's face, and pivots:
- *Self-censorship:* `"If you'd just listened to—forget it. Hand me the wrench."`
- *Word downgrade (softening mid-flight):* `"That was completely reckless—I mean, it was fast. Too fast."`
- *Real-time realization:* `"She took the spare key from—wait. How did she know where the spare was?"`

### 4. Asymmetric Turn-Taking & Parallel Tracks
Break 1-to-1 ping-pong symmetry (where Character A gives 12 words and Character B reliably returns 12 words):
- **Weight imbalance:** Let one nervous or angry character spill four sentences while the other replies with `"Are you done?"` or a single look.
- **Talking past each other:** Character A is worried about embarrassment; Character B is worried about money. Let them run on parallel tracks for three exchanges before either notices they aren't having the same conversation.
- **Failed conversational bids (no per-scene quotas):** Real speech includes bids that simply flop with no comeback—a joke nobody laughs at, a tangent abandoned mid-thought when the room doesn't bite, or a half-heard premise answered on the wrong track. Let small misalignments sit without smoothing them into witty banter.

### 5. Answering the Emotion, Not the Literal Question
- Literal question: *"Did you lock the back door?"*
- Robotic literal reply: *"Yes, I locked it five minutes ago."*
- Human reply to the unspoken anxiety: *"Nobody's coming through the yard, Mara. Sit down."*

### 6. Silence as an Active Turn
Not every line earns a verbal reply. If Character A asks a loaded question and Character B simply keeps folding laundry, pours coffee, or stares out the windshield, that silence forces Character A to fill the vacuum, backtrack, or swallow the rejection.

### 7. Group Dynamics (3+ Speakers)
Avoid tidy round-robin `A -> B -> C -> A` turns when three or more characters share a room. Let side-comments and temporary coalitions form (two speakers locking horns while a third mutters an aside or answers a side point), allow someone to stay physically present while dropping out of speech for half a page, and route interruptions across pairs via gaze, posture, or topic shifts rather than unnatural vocative name-calling.

---

## Concrete Before / After Rewrites

### Example 1: Domestic Tenderness (Romantic / Slice of Life)
*Context: One partner cleaning a kitchen cut on the other's hand late at night. Warm, intimate, slightly tired.*

**Before (Clipped AI Telegram):**
> "Hold still."
> "I am still. You're poking it."
> "Checking it. Big difference."
> "Feels the same to me."
> "Stop complaining. You're the one who dropped the glass."

**After (Code-Switched Intimacy + Soft Glue + Asymmetric Rhythm):**
> "Stop pulling back, I haven't even touched it yet."
> "You're hovering over it with tweezers like you're about to take a kidney out. Just dab it."
> "If I leave glass in your thumb, you're going to whine about it all week and then make *me* dig it out on Thursday when it's angry." She tilted his hand toward the stove light, gentler than her voice. "Seriously, two seconds. Look at the fridge or something."
> He blew out a breath and stared at a takeout menu magnet. "If I pass out, catch my head."

---

### Example 2: Simmering Institutional / Political Conflict (Formal vs. Guarded)
*Context: A senior deputy confronting a junior analyst who bypassed protocol to save an operation. High stakes, restrained anger.*

**Before (AI Explicit Exposition / Therapy-Speak):**
> "You went over my head, and that broke my trust. I understand you were scared the shipment would be lost, but we have boundaries and procedures for a reason."
> "I hear what you're saying, and I validate your frustration, but I had to make a judgment call."

**After (Flouted Politeness + Implicature + Guarded Register):**
> "It's an impressive memo," Hale said, setting the folder square with the blotter. "I especially liked the part where Customs read it forty minutes before I did."
> "The manifest closed at four."
> "I know when the manifest closes, Priya. I wrote the schedule." He folded his hands. "If you'd called my desk—"
> "I did. Twice. Your assistant said you were in with the port commissioner, and the crates were already on the dolly." She kept her voice level, not apologizing. "Do you want them back on the dock, or do you want me to write up the variance?"

---

### Example 3: Quiet Grief / Post-Crisis Exhaustion (Grounded Drama / Fantasy)
*Context: Two siblings clearing out a dead parent's coat closet the morning after the funeral. Bone-tired, avoiding the core wound.*

**Before (Overcorrected Stammer + Tidy Moral):**
> "Hey... I just... I can't believe she's really gone, you know? Everything feels so empty..."
> "I know, okay? But... we'll get through this together. She'd want us to be strong."

**After (Mundane Fixation + Dropped Armor + Silence as a Beat):**
> "Why did she own four yellow umbrellas?" Sam held one up by its hooked handle, then leaned it against the radiator. "She hated yellow."
> Nora didn't look up from the box of mismatched gloves. "Aunt Lin kept leaving them here."
> "Right." Sam stood there with the second umbrella still in his hand. "I forgot to call the gas company."
> "Tomorrow."
> "No, if I wait till tomorrow I'll forget again, and then there'll be some stupid late fee and I'll have to sit on hold for—" His voice snagged on the last word. He set the umbrella down carefully, like it might wake someone, and rubbed the back of his neck. Neither of them reached for the coats.

---

### Example 4: Tactical Crisis with Contrasting Temperaments (Thriller / Sci-Fi)
*Context: Hull leak in a salvage skiff. Pilot is Blunt/Guarded; Engineer is Chaotic/Impulsive.*

**Before (Uniform Clipped Voices):**
> "Seal valve three."
> "Trying. It's jammed."
> "Try harder. We're losing air."
> "I know. Give me a second."

**After (Clipped Command vs. Panicked Chatter: Contrast Preserves Both Voices):**
> "Valve three. Now."
> "I'm on it, whoever welded this collar was drunk, the wheel's fused." A wrench clanged against bulkhead plating. "If I bypass the secondary line we dump the storage bay. Anything in there we still owe money on?"
> "Dump it."
> "Even the—fine, dumping it. Hold onto something, this is going to sound awful."

---

## Anti-Overcorrection Guardrail (Strict Hygiene Ceilings)

When fixing stiff AI dialogue, enforce these hard ceilings per **~400-word scene** so you do not trade robotic brevity for robotic clutter:

| Device | Hard Ceiling | When to Use | What to Use Instead |
| :--- | :--- | :--- | :--- |
| **Ellipses (`...`)** | **Max 1–2 per scene** | Genuine voice trailing off into silence or losing nerve mid-clause | A clean period, a brief physical beat, or an abrupt stop |
| **Filler Openers** (`"Hey,"`, `"Look,"`, `"Listen,"`, `"Wait,"`) | **Max 1 per speaker per exchange**; never stack two (`"Hey, look—"`) | Genuine interruption or grabbing distracted attention | Enter the sentence mid-thought directly |
| **Tag Questions** (`", okay?"`, `", right?"`, `", yeah?"`) | **Max 1 per scene** (unless an explicit, established character tic). Standalone responsive check-ins (`"Okay?"` during intimacy or injury care) are functional questions, separate from trailing filler tags (`"I'm fine, okay?"`). | Nervous reassurance-seeking or patronizing pressure | Plain declarative or an actual question |
| **Pronoun Stutters** (`"I—I"`, `"W—what"`) | **0 by default** (near-ban) | Extreme shock, cold, or a documented speech impediment | Syntactic false start (`"I thought—never mind."`) |
| **Direct Vocative Names** (saying the other person's name in 1-on-1 talk) | **Max 1–2 per scene** | Calling from another room, grounding someone in panic, scolding, pleading | Drop the name; two people looking at each other know who they are talking to |
| **Symmetrical Rebuttals** (`"It's not X, it's Y."`) | **Max 1 per chapter** | Rare deliberate rhetorical contrast | Answer sideways, interrupt, or let an action carry the contrast |

---

# Living Characters: Eliminating Puppet Syndrome

## Core Diagnosis: Why AI Characters Feel Dead

AI characters rarely fail because their backstories are thin. They fail because two training biases leak straight into the cast:

1. **RLHF "Helpful Assistant" Bleed:** Models are rewarded for being reasonable, validating, polite, balanced, and conclusive. Left unchecked, characters resolve arguments like HR mediators, diagnose their own trauma with clinical accuracy, and reset to emotional zero by the end of the scene.
2. **Statistical-Mean Emotion:** Given a trait adjective (`"guarded"`, `"grieving"`, `"angry"`), models output the median description of that emotion across millions of texts (`"jaw clenched"`, `"stomach dropped"`, `"tears streamed"`). Because it applies to anyone, it belongs to no one.

**Foundational Shift:** Never run a character off trait adjectives. Run them off **behavioral friction**: what they want right now, what competing impulse trips them up, how they defend themselves badly, and what residue they drag out of the previous scene.

---

## 1. Internal Contradiction & Messy Motives

Real people almost never enter a scene with one clean, unified objective. A living character holds **two incompatible wants at the same time**, and the friction between them creates behavior that feels unscripted.

### Common Human Contradictions to Build Into Scenes
- **Wanting comfort while resenting the witness:** Asking someone to stay, then biting their head off because being seen weak feels humiliating.
- **Fear disguised as anger:** Snapping at a loved one who just survived a close call (`"What the hell were you thinking?"`) because terror has nowhere else to go.
- **Bad apologies:** Offering a defensive half-apology, apologizing for the wrong detail, or fixing a broken cabinet hinge instead of saying *"I was wrong."*
- **Wrong-time reactions:** Laughing at a funeral or during a disaster out of nervous overload; feeling petty irritation at a minor inconvenience right in the middle of a tragedy.
- **Impure kindness / reluctant cruelty:** Doing the right thing while complaining the whole way; hurting someone out of cowardice rather than grand malice.

### Before / After
**Dead (Single Clean Motive):**
> Elena was terrified when Marcus came back bleeding. She rushed to him, tears in her eyes. *"Thank God you're alive. I was so scared I'd lose you. Promise me you won't do that again."*

**Alive (Competing Motives: Relief, Fury, Pride):**
> Elena didn't touch him until he'd shut the door. Then she shoved a dish towel at his forearm hard enough to make him wince. *"You left your radio on the kitchen table. On purpose, or are you just stupid?"* Her fingers were shaking so badly she missed the faucet handle twice trying to run cold water.

---

## 2. Emotional Inertia & Residue (Kill the Paragraph Reset)

AI narratives suffer from compulsive **low-entropy closure**: two characters blow up in paragraph 2, have a neat heart-to-heart in paragraph 4, and end paragraph 6 emotionally reset with a tidy thematic bow (*"Whatever came next, they knew they'd face it together"*).

**Operational Rule: Emotions have half-lives.** Adrenaline, humiliation, resentment, grief, and desire do **not** shut off just because the logical problem was solved or an apology was spoken.

### How Residue Must Bleed Forward
- **Post-Argument Stiffness:** Even after agreeing to drop a fight, a character keeps their shoulders angled away, answers in shorter sentences for the next twenty minutes, or sets a mug down slightly too hard.
- **Embarrassment Hangover:** After oversharing or crying in front of someone, a character overcorrects in the *next* scene, acting artificially brisk, overly helpful, or avoiding eye contact while pretending nothing happened.
- **Unspent Adrenaline:** After surviving danger, people get irrationally snappy about a jammed zipper or a misplaced boot; they don't smoothly transition into calm philosophical reflection.
- **Ban the Tidy Scene Closer:** Never end a tense scene with an explicit summary of what both characters learned. End mid-friction, on a small unfinished action, or with one person still holding onto an unspoken grudge.

**Multi-Scene Continuity Rule:** Whenever a scene ends on a strong emotional charge (shame, anger, fear, intimacy), carry an explicit **emotional hangover** into at least the first half of the following scene.

---

## 3. Asymmetric Agency & Friction (Kill the Therapist-Mirror)

In dead AI fiction, secondary characters exist only to orbit, prompt, and emotionally validate the protagonist. They trade symmetrical 1-to-1 lines and speak like licensed clinicians.

### Operational Counter-Measures

1. **Private Agendas:** Every character who walks into a scene arrives with a priority that has *nothing* to do with the protagonist's emotional arc (getting off shift before traffic, hiding their own mistake, finishing a meal while it's hot, protecting their reputation).
2. **Bad Timing & Misreads:** Let characters misinterpret each other's silence, give confident terrible advice, interrupt a heavy moment with a mundane demand (`"Did you move my charger?"`), or stay stubbornly half-wrong even after hearing a good argument.
3. **Hard Ban on Therapy-Speak:** Unless a character is literally a modern counselor (or a deliberate satire of one), ban clinical self-help vocabulary in emotional scenes:
   - *Banned:* `"boundaries"`, `"holding space"`, `"processing my trauma"`, `"your feelings are valid"`, `"emotional labor"`, `"unpack this"`, `"safe space"`, `"I hear you, and..."`, `"you're carrying too much"`.
   - *Replace with concrete human friction:* `"Drop it for tonight."`, `"Stop trying to fix it for five seconds."`, `"You always change the subject when it's your fault."`, `"Why am I always the only one who remembers?"`
4. **Asymmetric Scene Weight:** Refuse 50/50 dialogue ping-pong. One character can bulldoze while the other stonewalls; a minor character (a stubborn clerk, an impatient cabbie, a distracted parent) can derail the protagonist's neat plan simply because they have their own day going on.

---

## 4. Embodied Individuality (Kill Universal Stock Tells)

Universal AI body macros turn every character into the same rubber mannequin. Ban these defaults on sight and replace them with **character-specific physical signatures** and **sensory bias**.

### Banned Universal Stock Macros -> Character-Specific Replacements

| Banned AI Stock Tell | Why It Fails | Character-Specific Embodied Alternatives |
| :--- | :--- | :--- |
| `"breath hitched"` / `"let out a breath they didn't know they were holding"` | Overused generic shorthand for every surprise or relief | **Char A:** stops mid-chew and sets the fork down. **Char B:** swallows dry and blinks too slowly. **Char C:** laughs once through the nose, too sharp. |
| `"jaw clenched"` / `"muscle feathered in his jaw"` | Default AI anger button | **Char A:** starts lining up salt shakers until they're parallel. **Char B:** drops their voice half an octave and stops gesturing. **Char C:** scratches the heel of one palm raw. |
| `"stomach dropped"` / `"cold dread pooled in her gut"` | Generic internal anxiety cliché | **Char A:** sudden metallic taste and overly aware of the room's exits. **Char B:** ears go hot; starts talking twice as fast to cover it. **Char C:** goes strangely methodical, checking pockets one by one. |
| `"knuckles whitened"` / `"hands curled into fists"` | Melodramatic default tension | **Char A:** presses thumbnail into the seam of a sleeve cuff. **Char B:** folds arms tight enough to wrinkle the jacket. **Char C:** taps two fingers silently against a knee. |
| `"eyes darkened"` / `"gaze softened"` / `"something flickered in his eyes"` | Impossible/vague pupil-theater cliché | **Char A:** looks away first, down at the floorboard. **Char B:** holds eye contact a half-second past polite. **Char C:** glances at the other person's hands instead of their face. |
| `"heart hammered against her ribs"` / `"shiver ran down her spine"` | Interchangeable adrenaline boilerplate | **Char A:** notices their own thumb shaking only when they try to pour. **Char B:** sudden chill across the shoulders; pulls sleeves over wrists. **Char C:** misses a step on flat ground. |

### Character Sensory Bias
What a character notices in a room reveals who they are faster than exposition:
- A **mechanic or craftsman** hears a bad bearing or notices a cheap hinge before registering a painting on the wall.
- Someone who **grew up poor or unsafe** tracks prices, exits, coat pockets, and the mood shift of the loudest person in the room.
- A **proud or image-conscious** character spots scuffed shoes, stained cuffs, and who didn't stand up when they entered.

Assign each recurring character **2–3 idiosyncratic physical habits** and **1 dominant sensory filter**, and vary them so the same tic never repeats three pages in a row.

---

## 5. Cognitive Texture & Imperfect Self-Knowledge

AI protagonists routinely possess **omniscient psychological self-awareness**, pausing mid-scene to accurately narrate their own defense mechanisms (*"He knew he was pushing her away because he was terrified of being abandoned like his mother had left him"*).

Real minds are far blurrier and more self-protective.

### Operational Rules for Interiority
1. **Rationalization First:** Characters lie to themselves before they lie to anyone else. Jealousy feels like `"concern about unprofessionalism."` Terror feels like `"annoyance at sloppy planning."` Heartbreak feels like `"finally seeing things clearly."`
2. **Displacement onto Absurd Trivia:** When overwhelmed by grief, shock, or humiliation, the human brain routinely refuses to look straight at the massive fact and locks onto a tiny, stupid detail: a crooked coat button, the buzzing ballast in a fluorescent tube, or the fact that someone spelled their street name wrong on an envelope.
3. **Unfair Private Judgments:** Let POV characters jump to petty, slightly unfair conclusions about other people, misread neutral faces as hostile when tired, or remain blind to a flaw in themselves that the reader can plainly see.
4. **Show the Defense, Omit the Diagnosis:** Put the avoidance, deflection, or overreaction on the page and **stop**. Trust the reader to recognize the wound without the narrator explaining its origin story.

---

## 6. Dynamic Evolution Across a Story (Baseline Drift)

A living character does not keep the same voice, patience, and guard from Chapter 1 to Chapter 20. Track cumulative pressure and let it visibly bend their baseline:

| Cumulative Pressure | How Voice Shifts | How Body & Guard Shift |
| :--- | :--- | :--- |
| **Accumulated Fatigue / Sleep Loss** | Drops polite cushions; shorter fuse; repeats a word or loses a noun mid-sentence | Tunnel vision; leans against doorframes; stops hiding minor irritation |
| **Growing Trust / Intimacy** | Formal clauses relax; teasing and minor whining appear; comfortable leaving thoughts unfinished | Stops monitoring exits or posture; lets the other person stand in their blind spot; silences turn restful instead of tense |
| **Compounding Resentment / Betrayal** | Either turns brittle and hyper-polite or strips down to bare transactional facts | Stops offering small unasked favors; physical distance widens by a step; delays answering by a beat |
| **Injury, Illness, or Lingering Shock** | Narrowed range; irritable insistence on independence or sudden quiet compliance | Attention shrinks to immediate physical effort; flinches or pauses at mundane triggers without announcing why |

**Pre-Draft Scene-Entry State Anchor:** Before drafting a continuing chapter or scene, jot a 1-line scratch header for each major character on stage and carry it through the exchange:
`[Voice baseline | Current stress/fatigue | Carryover residue | 1-2 Never-Breaks]`
*(Example: `[Guarded nurse, dry humor | 14 hours on feet, sore ribs | Still stung by Ch. 4 | Never-Breaks: won't abandon a patient; won't beg for sympathy]`)*

**Bounded Unpredictability Rule:** Real people rarely take the most plot-efficient turn. Allow a non-optimal beat that violates *habit, politeness, or the scene's expected AI script* (e.g., fixating on a petty grievance, cracking a misfired dark joke, or leaving early)—driven by an existing want, blind spot, or hidden canon motive, **never** a `Never-Break` core value.

---

## Pre-Flight Aliveness Checklist

Run this fast diagnostic on any drafted scene before finalizing:

1. **Contradiction Check:** Does at least one character want two slightly conflicting things in this scene, or react messily instead of cleanly?
2. **Residue Check:** Did the emotion from the previous beat/scene visibly bleed forward instead of resetting cleanly? Does this scene end *without* a tidy moral wrap-up?
3. **Agenda Check:** Does the secondary character want something of their own, or are they just orbiting and validating the protagonist?
4. **Therapy-Speak Purge:** Are clinical buzzwords (`boundaries`, `valid`, `process`, `hold space`, `unpack`) completely absent?
5. **Stock-Tell Purge:** Are `"breath hitched"`, `"jaw clenched"`, `"stomach dropped"`, `"knuckles whitened"`, and `"eyes darkened"` replaced with character-specific physical habits?
6. **Self-Diagnosis Check:** Did you cut any narrator/POV line that cleanly explains *why* the character is acting defensively, letting the behavior speak for itself?
7. **Symmetry Check:** Is the conversational weight uneven where it should be, rather than polite 1-to-1 ping-pong?

---

# Narrative Humanity

How to strip AI tells from fiction without sterilizing the prose into cold, clipped "Hemingway-bot" writing.

---

## 1. The Anti-Slop Paradox

Standard anti-slop rules come from technical blogging and essays: *kill all adverbs, ban em-dashes, delete passive voice, cut all softening, keep sentences short and punchy*. Applying those rules blindly to fiction fixes AI fluff by replacing it with a different kind of robot: **Hemingway-bot**, ultra-clean, stoic, brisk, and emotionally dead.

Human fiction needs friction, hesitation, warmth, uneven pacing, and voice quirks. Strip statistical filler while preserving emotional signal, cadence, and voice.

### Slop vs. Overcorrection vs. Living Prose

| Pass | Example | Diagnosis |
|---|---|---|
| **AI Slop** | *It wasn't just the cold that made Maya shiver; it was the quiet weight of everything left unsaid. On the counter sat two mugs, silent witnesses to a morning that had unraveled before it even began. A knot of grief tightened in her chest, sharp and unforgiving. Maybe, she thought, some things weren't meant to be fixed.* | Binary pivot (`not X; it was Y`), locative inversion (`On the counter sat`), narrator-explained symbolism (`silent witnesses`), stock emotion shorthand (`knot of grief`), bow-tie closer. |
| **Hemingway-Bot** | *Maya stood in the kitchen. Two mugs were on the counter. The coffee was cold. She looked at them. She poured hers down the sink. She felt bad.* | Technically slop-free, completely lifeless. Same blunt cadence, zero interiority, zero voice, stripped of human texture. |
| **Living Prose** | *The coffee had gone cold ten minutes ago, which meant she'd been staring at the sink longer than she thought. His mug was still by the toaster, the chipped blue one he refused to throw out even though the handle always got too hot. She picked it up to rinse it, then set it back down. Leaving it there felt petty. Washing it felt worse.* | Grounded in POV attention, specific history, small hesitation, ordinary rhythm, ends on an unresolved human snag. |

### What to Kill vs. What to Keep

| Kill (AI Statistical Tics) | Keep (Human Narrative Texture) |
|---|---|
| Rhetorical binary pivots (`It wasn't X; it was Y`, `Not because A, but because B`) | Real self-correction inside a character's head (*She wasn't angry. Okay, she was a little angry.*) |
| Forced rule-of-three cadence in every paragraph (*the air was cold, the road was long, and his heart was heavy*) | Natural lists of 2, or an uneven 3 where the third item bends the tone |
| Neat thematic closers (*And for the first time, she understood...*, *Maybe that was enough.*) | Quiet endings on action, discomfort, an object, or an unanswered question |
| Anatomical control-panel shorthand (*breath hitched*, *jaw clenched*, *knuckles whitened*, *shiver down her spine*) | Character-specific physical habits (picking at a thumb cuticle, pressing heels into the floor, talking too fast) |
| Repetitive locative inversions (*On the table sat...*, *In the corner stood...*, *Beside her lay...*) | Plain subject-verb staging unless spatial surprise genuinely requires reversing the order |
| Purple buzzwords & inflated atmosphere (*tapestry, symphony, crescendo, visceral, ethereal, gossamer, reverberated, hung heavy in the air*) | Plain concrete words that match the POV character's real register |
| Em-dashes used as dramatic drumrolls in every other sentence | Em-dashes reserved strictly for real cutoffs in dialogue (*"Wait, I didn't—"*) or abrupt intrusive thoughts |
| Blanket adverb padding (*whispered softly*, *ran quickly*, *glared angrily*) | Load-bearing adverbs that add irony, economy, or voice (*smiled politely*, *almost didn't answer*, *aggressively cheerful*) |
| Over-explaining subtext (*An unspoken tension hung between them, heavy with years of regret.*) | Letting the dialogue or gesture carry the tension unannounced |
| Mandatory active voice everywhere | Strategic passive voice when a character feels powerless, acted upon, or detached (*He was shoved into the back seat before he found his footing.*) |
| Stripping all filler from speech and thought | Natural hedging, false starts, and softening when a character is nervous, polite, lying, or tired |

---

## 2. Psychic Distance & Living Interiority

**Psychic distance** is how close the prose sits to a character's live consciousness, ranging from wide panoramic framing (1) down to unfiltered associative thought (5):

1. *Panoramic:* The town emptied out every August once the mill shut down for maintenance.
2. *Observational:* Sam walked down Pine Street with his collar turned up against the drizzle.
3. *Close narrative:* The rain had already soaked through his left shoe. He should have patched the sole in June when he had the glue out.
4. *Free indirect thought:* Three blocks left. If the pharmacy closed early again because Dale wanted to beat traffic, he was going to lose his mind.
5. *Unfiltered interior flash:* Cold socks. Stupid broken umbrella. Why did he even say he'd pick it up?

### Common AI Failure: Movie-Camera Rubber-Banding
AI tends to narrate from an amused, floating camera hovering two feet behind the character, periodically zooming out to summarize how the scene "looked" (*From the outside, they appeared like two strangers*) or diagnosing feelings from a clinical distance (*A quiet surge of resentment rose inside him*).

### 1st-Person (`I`) & 2nd-Person (`you`) Anti-Robot Traps
In `I` and `you` POV, AI defaults to the **quizzical essayist / stand-up narrator**: opening paragraphs with rhetorical Q&A (*"Was it a smart idea? Probably not. Did I go anyway? Obviously."*), winking at the reader, explaining its own jokes, and summarizing lived scenes like a quirky podcast recap.
- **Ground `I` in unselfconscious live attention.** Real first-person narrators react to what is directly in front of them and assume the reader is keeping up without performing for an invisible audience.
- **Ground `you` in immediacy and habit.** Let second-person stay tight inside physical sensation, pressure, and split-second choices instead of lecturing `you` like a playful tour guide.

### Fixes for Living Interiority
- **Let thoughts derail and double back.** People do not think in tidy topic sentences. In the middle of an argument, a POV character notices a smudge on someone's glasses, remembers an unrelated slight from six months ago, catches themselves being unfair, and doubles down anyway.
- **Filter perception through bias and mood.** A tired character notices chairs and noise; a guilty character notices locks, exits, and glances; someone in love notices a crooked collar or a specific laugh. Never render a neutral inventory of a room.
- **Stop naming the emotion when the thought already proves it.**
  - *Narrator-summarized:* *Grief and helplessness overwhelmed her as she looked at his jacket.*
  - *Living interiority:* *His jacket was still on the hook by the door, one sleeve turned inside out the way he always yanked it off. She reached to fix it and stopped with her fingers on the cuff.*
- **Drop filter verbs selectively to match immediacy.** Cutting *she saw*, *he noticed*, and *she felt* pulls the reader closer when perception needs direct impact. Keep a filter verb when the act of noticing (or failing to notice) is the beat itself (*He didn't realize he was shaking until the fork rattled against the plate*).

---

## 3. Rhythm Asymmetry & Tone Contrast

AI defaults to **attractor-state smoothness**: every paragraph has 3 to 5 medium-length sentences, balanced clauses, and an echoing closing line. Under this metronome, making toast and watching someone die share the exact same cadence.

### Matching Syntax to Emotional Pressure
- **Mundane or relaxed scenes:** Let sentences loosen, wander slightly, carry small parenthetical observations, and end without weight. Not every paragraph needs a point or a dramatic hook.
- **Mounting dread or awkwardness:** Let rhythm snag with longer watchful sentences broken by a blunt ordinary observation, or repetitive small actions that show someone stalling.
- **Shock, panic, or emotional peaks:** Break the smoothness. Syntax can fracture into fragments, speed up with run-on clauses joined by *and*, or go eerily flat and sparse when the mind blanks out.
- **Grief or exhaustion:** Let prose flatten and simplify. Real devastation often sounds smaller, duller, and flatter than melodrama.

### Breaking Paragraph Symmetry
- Follow a dense six-line associative paragraph with a single flat line of dialogue or action.
- Do **not** end consecutive paragraphs with punchy one-liners or echoing taglines (*He didn't look back. He knew better than to look back.*).
- Allow paragraphs to end mid-beat (on a practical detail, a shrug, or someone changing the subject) so the reader feels forward pull instead of chapter-summary closure.

---

## 4. Concrete Sensory Grounding & Show/Tell Balance

### 1 to 2 Loaded Details Beat a 5-Sense Checklist
AI treats sensory writing like a compliance form: enter a room, log one sight, one sound, one smell, one tactile detail, one taste. Worse, it pulls from a tiny cliché bank (*the smell of ozone*, *copper and iron*, *stale coffee*, *dust motes dancing in shafts of light*, *the metallic tang of fear*).

Pick **1 to 2 concrete details** the POV character would actually notice right now, tied to function, memory, or friction:
- *Checklist:* *The diner smelled of burnt coffee and bacon grease. Neon flickered outside, casting pink shadows over cracked vinyl booths while a ceiling fan clicked lazily overhead.*
- *POV-filtered:* *The booth vinyl stuck to the back of her knees. Every time the kitchen door swung open, a blast of fryer heat hit her face.*

### When Plain Telling Beats Mechanical Over-Showing
Over-showing trivial mechanics creates wax-museum prose (*He lifted his right hand, curled his fingers around the brass doorknob, twisted it clockwise, and pushed the heavy oak door inward*).

- **Tell cleanly** for routine transitions, travel, time skips, background logistics, and minor emotional states that don't carry scene weight (*She took the bus across town and got there ten minutes late*, *He stayed irritated all afternoon*).
- **Show closely** when something is at stake: a lie being tested, a boundary cracking, a decision being made, a shift in power or intimacy.
- **Blend both in one beat:** Tell the setup in half a sentence, then zoom in on the one telling concrete detail (*They argued all the way to the parking lot; by the time they reached the car, he was holding his keys so tight the teeth left red dents in his palm.*).

---

## 5. Scene Transitions & Unresolved Endings

AI hates leaving air in the room. It reflexively wraps scenes with a moral, a thematic echo, or a "camera pans out" coda (*She closed the door behind her, knowing nothing would ever be the same*).

### Better Ways to End a Scene
- **Mid-action or mundane aftermath:** Someone locking a door, rinsing a plate, turning off the stove, staring at an unsent draft on a phone screen.
- **Unresolved friction:** An unanswered question, a half-apology nobody accepts, a silence that stretches one beat too long before the cut.
- **A small concrete image** that echoes the scene without explaining what it means.
- **A sudden shift in priority:** Leaving a heavy beat because a kettle boils, a timer goes off, or someone walks into the room.

### Clean Transitions (No Chauffeur Narration)
Cut bridge paragraphs that merely move bodies from Point A to Point B (*After leaving the office, Jonah walked down to the subway, swiped his card, and rode four stops to his apartment, his mind racing the whole way*).

Hard-cut directly into the next live moment and orient the reader in the first line with one anchor of time, place, or carryover detail:
- *By the time Jonah got his key in the apartment lock, his phone had buzzed four more times.*

---

## Quick Diagnostic Before Finishing a Scene

1. **Tone check:** Does the prose still sound warm, funny, tense, or messy, or did editing turn it into clipped Hemingway-bot?
2. **Cadence check:** Do calm beats and high-stress beats actually *read* at different speeds and sentence shapes?
3. **Interiority check:** Did you name an emotion (*she felt betrayed*) where a specific thought, memory, or physical slip would carry it better?
4. **Sensory check:** Are there any default AI props (*ozone*, *dust motes*, *knot in chest*, *breath hitched*) that can be replaced with one grounded detail?
5. **Exit check:** Delete the last sentence of the scene. Does the scene land harder without it? (Usually yes.)

---

## Canonical Precedence Note

For full cross-skill conflict precedence (`naturalwriter` + `naturalprose` + `creative-writing` + `humanizer`) and deterministic stylometrics (`scripts/audit_prose.py`), follow the single canonical matrix in `naturalprose/references/prose-audit-and-judges.md`.

---

# Genres & Formats

Concrete adjustments for keeping prose natural, specific, and human across story forms and genres (including mature romance and adult/NSFW fiction).

---

## Section A: Adapting Across Formats

### Novels & Novellas
- **Hold voice across distance.** AI tends to reset character tone every chapter back to a polite default narrator. Track each POV character's vocabulary, blind spots, humor, and sentence habits so Chapter 14 still sounds like the same person, reshaped by what happened in Chapters 1 to 13.
- **Pace arcs in layers across chapters.** Relationships, grief, distrust, and growth shift through micro-revisions: a boundary softened, a relapse into an old habit, an almost-confession cut short. Never resolve a multi-chapter arc in one tidy therapeutic monologue.
- **Give transitions room to breathe.** Novellas trim subplots and keep one tight pressure cooker; novels earn breathing-room scenes (meals, travel, errands, boredom) where small friction quietly loads the gun for later chapters.

### Short Stories & Flash Fiction
- **Enter late, leave early.** Skip warm-up paragraphs, wake-up routines, and backstory dumps. Start inside an active choice, conversation, or disruption.
- **Load ordinary objects with history.** You don't have pages for exposition; let one specific object, habit, or offhand line imply the history outside the frame (*She still kept his spare inhaler in the glove box, even though he hadn't ridden in her car since April*).
- **Trust negative space.** Never explain the twist, theme, or final realization. End on the concrete image or gesture that forces the reader to finish the thought themselves.

### Fanfiction & AU Stories
- **Preserve canon spine over wiki trivia.** What makes a character recognizable in a new setting (coffee shop, space opera, historical, modern AU) is *how they make decisions under pressure*, what embarrasses them, how they dodge vulnerability, and their exact speech cadence, rather than dropping canon lore references like Easter eggs.
- **Avoid Flanderized meme caricatures.** Do not flatten complex canon characters into a single fandom joke (the brooding one only grunts, the cheerful one only makes puns, the smart one lectures in full paragraphs). Keep their contradictions intact.
- **Skip OOC romance/action-bot convergence.** Halfway through an AU, AI often erases canon personality so characters turn into generic polite lovers or generic snarky heroes. Check every scene: *Would this specific character actually say this, or is this generic trope dialogue wearing their name?*

### Serials & Web Fiction
- **Drive momentum with forward questions and shifting stakes.** Ending every chapter on *"Then the door burst open—"* trains readers to distrust pacing. Better hooks: a character committing to a risky choice, a quiet piece of information reframing an earlier scene, a shifting alliance, or a conversation cut off right as leverage flips.
- **Re-anchor returning readers invisibly.** Avoid clunky *"Previously on..."* summary paragraphs. Drop one natural grounding beat in the first few lines: a lingering bruise, a half-packed bag, or a line picking up the thread of last chapter's argument.
- **Vary chapter weight.** Alternate high-pressure chapters with quieter fallout chapters so escalation actually feels like escalation.

### Scripts, Interactive Fiction & Visual Novels
- **Let dialogue do the heavy lifting.** Without prose narration, subtext, power shifts, and emotion must live in word choice, interruptions, evasion, pacing, and what someone *refuses* to answer.
- **Keep stage directions lean and actable.** Write observable behavior (*He folds the receipt twice, doesn't look up*) instead of unfilmable internal essays (*He feels a deep pang of nostalgia for the boy he used to be*).
- **Visual Novel text-box pacing:** Keep each text box or click to 1 to 3 short sentences, syncing pauses and tone shifts to sprite/expression changes instead of prose-dense micro-blocking.
- **Honor player agency in IF and Visual Novels.** Make branch choices change *voice, approach, or emotional framing* instead of displaying three buttons that funnel immediately into the exact same canned NPC reply. Even when branches converge on plot beats, carry a brief reactive line acknowledging the player's tone (blunt, guarded, or joking).

#### Before / After: Script & Visual Novel Subtext
- **Before (Exposition-heavy / unactable):**
  > *(REN stands by the window, feeling deeply conflicted about betraying Kaito while hiding his guilt behind a stoic mask.)*
  > **REN:** "I am fine, Kaito. Nothing is wrong, and I certainly haven't been hiding anything from you about the shipment."
  > **KAITO:** *(His eyes narrow with suspicion as tension fills the room.)* "You're lying to me, Ren. I can feel the secrets between us."
- **After (Subtext + actable / VN expression-synced):**
  > `[REN: neutral, eyes off-center]`
  > **REN:** "Truck's already cleared customs."
  > `[KAITO: slight frown]`
  > **KAITO:** "You said Tuesday."
  > **REN:** "Paperwork moved faster." *(He slides the clipboard under a stack of invoices.)*
  > **KAITO:** "Funny. Customs called my desk ten minutes ago asking who signed off on crate four."

---

## Section B: Genre-Specific Anti-Robot & Human Craft Guides

### 1. Romance, Slow-Burn & Doomed Romance / Angst
- **Earn chemistry through friction and specific attention.** Build attraction out of unglamorous attention: noticing details nobody else catches, remembering a throwaway remark three scenes later, arguing over something petty because the real thing is too scary to say, and small unasked-for domestic care (sliding a jacket over, grabbing the last good chair, handing over a napkin before they ask).
- **Kill "instant therapist-speak."** AI defaults to hyper-evolved HR communication (*"I appreciate you sharing your boundary, and I want to hold space for your hurt while we unpack this"*). Real people in love are proud, defensive, clumsy, bad at timing, and half-honest. Let miscommunication come from believable flaws (fear of looking needy, misreading silence, protecting pride) rather than contrived refusal to talk or instant clinical maturity.
- **Let vulnerability hurt without speeches or stoic flatness.** Skip both extremes: melodramatic declarations where characters neatly narrate their trauma in three clean paragraphs, and cold ice-queen/brooding-robot stoicism where nobody lets a crack show. Real vulnerability comes out crooked, half-mumbled, deflected with a bad joke, or shown through someone staying when they could leave.
- **Doomed romance & angst:** Make the warmth genuinely good before it breaks, with shared routines, inside jokes, and small ordinary plans. Devastation hits hardest in mundane fallout (forgetting not to buy two coffees, finding a stray sock under the bed, giving back a spare key) rather than operatic weeping or poetic monologues.

#### Before / After: Doomed Romance / Emotional Vulnerability
- **Before (Therapist-speak & melodrama):**
  > "I know I've built walls around my heart because of my past," Elena said, tears glistening in her eyes. "I appreciate you holding space for me, Marcus, even though our time is running out. Leaving you is the hardest thing I'll ever have to process."
  > Marcus clenched his jaw, masking the storm inside him. "I respect your decision, Elena. Some loves burn too bright to last."
- **After (Crooked, mundane human hurt):**
  > Elena shoved two pairs of wool socks into her duffel and zipped it halfway before realizing she'd packed his green hoodie by mistake. She stood there holding it like she didn't know which side of the room it belonged on.
  > "Keep it," Marcus said from the doorway. He hadn't put his shoes on yet. "Your heater in the new place is probably terrible."
  > "It's brand new construction, Marcus."
  > "Yeah, well. New builds have drafty windows." He cleared his throat, looking somewhere near her left ear. "Text me when you hit the turnpike. Or don't. Whatever's easier."

---

### 2. Intimate, Adult / NSFW Romance & Erotica Craft
AI adult scenes fail in two opposite directions: evasive Victorian euphemism or sterile medical-textbook prose, layered on top of recycled fanfic clichés and interchangeable personalities. Ground the craft in **voice, physics, pacing, continuity, and character truth**.

#### Vocabulary: Match the POV Character (Never Euphemism, Never Clinical)
- **Ban evasive purple euphemisms:** *his length, his member, her core, her folds, her apex, ministrations, velvet-wrapped steel, heated center, throbbing need, sweet ache, womanhood/manhood, slick heat.* These scream "AI trying to stay polite."
- **Ban sterile medical-textbook prose:** *genitalia, labia, phallus, penetration achieved, physiological arousal.* Unless the POV character is literally a detached clinician in-character, medical vocabulary kills intimacy.
- **Use grounded, voice-matched language:**
  - For softer / heat-moderate scenes: lean on **kinetics, pressure, temperature, breath, and interaction** (*he pressed closer, hips pinning hers to the mattress*; *her hand slid under his waistband, palm warm against his hipbone*) instead of awkwardly naming anatomy every sentence.
  - For explicit / high-heat scenes: use plain, direct everyday words that fit the POV character's real vocabulary and comfort level (blunt if the character is blunt, slightly shy or indirect in thought if the character is guarded) without dressing the words up in purple metaphors.

#### Pacing & Escalation
- **Avoid 2-paragraph speedruns and sensation-verb loops.** AI often rockets from a first kiss to climax in ten lines, or traps characters in a repetitive loop of *he kissed / she gasped / he touched / she arched*.
- **Build through physical transitions and breathing room.** Pace escalation in distinct shifts: closing distance, dealing with clothes, a small pause or laugh that breaks nerves, changing leverage or rhythm, and the moment control genuinely slips. Let anticipation and small micro-reactions carry as much heat as the explicit beats.

#### Dead AI Intimacy Clichés (Blacklist & Fixes)

| Dead AI Cliché | Why It Fails | Grounded Craft Fix |
|---|---|---|
| *Electricity shot down her spine* | Default LLM arousal macro | Concrete physical cue: losing breath mid-word, palms going damp, pulse visible at the throat, fingers gripping fabric, sudden heat in ears or neck |
| *His eyes darkened with desire* | Cartoonish shape-shifting shorthand | Observable shift: gaze dropping to their mouth, joking expression going completely still, leaning in half an inch |
| *Her breath hitched* | Overused on every touch | Let breath behave unevenly: a sharp exhale through the nose, going quiet mid-sentence, forgetting to finish a word |
| *Unraveled / shattered into a million pieces / symphony of pleasure / waves of ecstasy* | Abstract melodrama | Specific loss of composure: losing track of a sentence, gripping a shoulder too hard, forehead dropping against a collarbone, knees shaking |
| *Claimed / devoured / ruined / "Mine" / primal possessive growl* | Generic alpha-bot template | Only use possessive language if it genuinely fits that specific character's dynamic; otherwise use human desire, relief, greed, or nervousness |
| *Tether / anchor / dance / worship* | Recycled AI romance lexicon | Show the actual touch, pacing, or attention instead of naming a metaphor for it |

#### Spatial & Physical Continuity
- **Track bodies, clothes, and furniture.** No teleporting hands, shirts that vanish without being unbuttoned or pulled off, or anatomically impossible positions. If they're on a narrow couch, a cramped car seat, or a squeaky bed, let the space shape how they actually move.
- **Keep real physical friction.** Bodies have weight, elbows bump, hair gets caught under a knee or in someone's mouth, knees slip on sheets, cold room air hits damp skin, breath is warm and loud in a quiet room. Small unpolished physical realities make intimacy feel alive instead of airbrushed.

#### Natural Human Dialogue & Explicit Voice Matching
- Real people do not deliver polished speeches, robotic HR consent forms (*"Do I have your explicit verbal consent to proceed?"*), or generic porn-script dirty talk.
- Keep speech fragmentary, quiet, and lived-in: mumbled half-sentences, nervous laughs, practical adjustments (*"Wait—you're on my hair"*, *"Move your knee"*, *"Here?"*, *"Slow down"*), breathless teasing, or silence when words run out.
- **Match explicit talk to character voice.** If a scene includes dirty talk, filter it through who the speaker actually is: a blunt mechanic, a flustered perfectionist, and a dry teaser never use the same phrasing in bed. Cut any line that sounds borrowed from a generic script.
- **Organic check-ins:** Build consent and responsiveness directly into character voice and physical cues: pausing with a hand at a hem to read their face, asking *"Okay?"* (a standalone functional check-in, distinct from trailing filler tags like *"I'm fine, okay?"*) or *"Tell me if—"* the way *this* person actually talks, checking breath and tension, and adjusting immediately when someone hesitates.

#### Emotional & Character Continuity (Crucial)
**Never melt distinct characters into generic romance-bot archetypes once clothes come off.**
- A shy, guarded character stays flustered, self-conscious, careful with eye contact, or overwhelmed by how close they are.
- A teasing or sarcastic character still deflects, cracks a quiet half-joke, or tests boundaries, right up until they run out of armor and go unexpectedly quiet.
- An awkward, methodical, or blunt character stays awkward, methodical, or blunt.
- Keep the scene's emotional subtext alive: relief after months of tension, messy regret, testing whether the other person really wants them, trying not to admit how much it matters.

#### Aftercare & Emotional Residue
Don't cut on an idealized climax or a tidy poetic closing line. Let the scene land in reality:
- Temperature dropping, pulling a tangled blanket up, kicking off a sock that somehow stayed on, reaching for a glass of water on the nightstand.
- Emotional residue matching the relationship: easy warmth and quiet rambling, sudden awkwardness and not knowing where to put a hand, lingering guilt, a stupid joke to break the quiet, or lying still listening to rain and realizing something just changed for good.

#### Before / After: Intimate Scene Craft
- **Before (Euphemistic, teleporting, OOC romance-bot):**
  > His eyes darkened with primal desire as he claimed her mouth. Electricity shot down her spine at his skillful ministrations. "You're mine," he growled, his length pressing against her heated core until she completely unraveled in a symphony of pleasure.
- **After (Spatially tracked, voice-matched, kinetic):**
  > He caught the hem of her T-shirt, knuckles grazing her ribs, and stopped there long enough for her to look up. His usual easy smirk was gone. "Okay?"
  > "Cold hands," she muttered, already lifting her arms so he could pull it off. Her elbow clipped the lamp shade, making it rattle, and she let out a half-laugh that died the second his bare chest pressed against hers. He shifted his weight onto one forearm to keep from crushing her, fingers hooking behind her knee as the mattress springs gave under both of them. "Still cold?" he breathed against her neck, voice rough enough to make her lose the comeback she'd been about to try.

---

### 3. Comedy & Banter
- **Build jokes from character logic and mismatched priorities.** Comedy lands when a character takes something ridiculous completely seriously, underreacts to disaster, or escalates out of stubbornness, pride, or petty priorities.
- **Ban the Whedon / Twitter quip-volley:**
  - Cut *"Well, THAT just happened"*, *"He's right behind me, isn't he?"*, *"So... awkward"*, and self-aware meta-commentary that winks at the audience.
  - Stop giving every character the exact same rapid-fire sarcastic voice where every setup gets a symmetrical 3-beat comeback.
- **Use asymmetry and deadpan timing.** Let a joke miss. Let one character refuse to play along (*"No, seriously, where did you get a goat?"*). Cut the explanatory follow-up line right after the punchline: if the beat is funny, stop talking and move on.
- **Separate authorial snark from in-character dark/gallows humor.** Ban winking meta-snark that breaks tension just for a laugh; allow morbid, taboo, or nervous humor when it *reveals* character coping, fatigue, or denial—let it heighten the dread instead of resetting the mood.
- **Match the joke to the temperament & let it misfire.** Blunt characters go drier, Formal ones absurdly precise, Quiet ones drop one deadpan line, Irreverent ones joke straight into the teeth of grief or danger (never a pun-bot loop).
- **Stop on the button; trust discomfort.** Cut post-punchline explanations. If a joke lands cruel, flat, or too early, leave the silence or wrong-footed reaction on the page (`"Not now."`) instead of smoothing it over.

---

### 4. Horror, Thriller & Survival
- **Anchor dread in mundane normalcy.** A refrigerator humming too loud, a porch light switching off one beat early, a familiar voice sounding slightly off through a closed door, or a shoelace snapping on concrete beats walls of gothic adjectives (*eldritch, malevolent, chilling, sinister*).
- **Write messy, un-cinematic panic.** Real fear is clumsy: fumbling keys twice, dropping a flashlight, freezing when you should run, forgetting a phone PIN, tunnel vision, dry mouth, nausea, and bad decisions made under adrenaline.
- **Respect physical limits and friction.** Running hurts lungs; heavy doors stick; wet hands slip; bleeding hands can't grip cleanly; adrenaline crashes leave legs shaking and useless. Cut action-movie stamina unless explicitly earned.
- **Fracture narration under terror.** Never narrate a life-or-death attack in serene, balanced essay prose. As threat spikes, tighten psychic distance, clip peripheral detail, let syntax rush or stall, and let perception narrow to immediate survival mechanics.

---

### 5. Fantasy & Sci-Fi
- **Worldbuild by friction and casual reference.** Skip Wikipedia opening paragraphs and *"As you know, our guild has guarded the Seven Spires for three centuries..."* lectures. Drop terminology only when a character uses, resents, pays for, or repairs the thing, and let context carry 80% of the meaning.
- **Ground the speculative in everyday annoyance.** Magic, cybernetics, starships, and monsters feel real when they have maintenance costs, bad smells, bureaucratic headaches, and physical wear: ward-chalk drying out a mage's knuckles, recycled ship air smelling faintly of hot dust and plastic (never just *ozone*), cheap prosthetics squeaking in damp weather.
- **Keep human scale inside big worlds.** Even in empires or galaxies at war, characters still worry about blisters, bad rations, rent, petty superiors, and whether their boots will dry by morning.

---

### 6. Slice-of-Life & Literary Drama
- **Let small stakes stay small and real.** A missed train, an awkward family dinner, a neighbor returning a borrowed drill six months late, or a friendship quietly thinning out carries genuine tension without inflating ordinary moments into grandiose metaphors about mortality or the human condition.
- **Resist manufactured drama and tidy morals.** Do not force a screaming match or a tearful breakthrough just because a scene is quiet. Let people dodge the real issue, talk around it through dishes or errands, laugh at something mild, and leave with the underlying tension only slightly shifted.
- **Trust ordinary dialogue.** Real domestic conversation overlaps, changes topics abruptly, and leaves half its meaning in tone and timing.

---

# Multilingual, Non-Native & Cross-Cultural Voices

## Core Thesis: Cultural Texture Without Caricature

Writing non-native English speakers, bilingual characters, or foreign-origin anime, manga, and game characters breaks along three predictable traps. Two mirror NaturalWriter's **Wall A** (AI slop and caricatured stereotypes) and **Wall B** (stiff over-correction), while the third erases cultural identity altogether.

1. **Trap 1 (Phonetic Caricature & "Me Tarzan" Broken English):** Spelling out phonetic accents (`"ze"`, `"vell"`, `"herro"`, `"dis"`), randomly deleting words from every clause, or making an intelligent adult sound like a toddler simply because their English is basic. Phonetic eye-dialect fatigues readers, signals disrespect, and obscures character intelligence.
2. **Trap 2 (Robotic Textbook & Anime Translationese):** Putting stiff Google-Translate phrasing into casual mouths (`"I am very grateful for your assistance today"`) or grafting cringe dub-slop (`"B-baka!"`, awkward literal syntax, random untranslated filler dropped into ordinary English) onto foreign or anime/game characters.
3. **Trap 3 (Total Cultural Erasure):** Flattening a character from Tokyo, Kuala Lumpur, Kyiv, or Naples into a generic American college student with identical slang, blunt Western directness, and zero politeness shifts, address habits, or cultural rhythm.

**Operational Rule:** Separate **intelligence** from **English fluency**. Signal language background through consistent L1 syntactic habits, register calibration, idiom flavor, and emotional code-switching while keeping every character's mind sharp and dignified.

---

## English Proficiency Tiers (High Intelligence at Every Level)

Match a character's spoken mechanics to their actual lived proficiency. When a Tier 1 or Tier 2 speaker is the POV character, keep their **internal thoughts** full-speed, nuanced, and sharp in their own mind; the bottleneck exists strictly between thought and spoken English (hunting for a noun, translating an idiom on the fly, feeling frustrated at sounding simpler than they think).

| Proficiency Tier | Spoken Mechanics & Rhythm | Typical Friction Points | Emotional / High-Pressure Shift |
| :--- | :--- | :--- | :--- |
| **Tier 1 (Early Learner / Basic)** | High-frequency verbs, shorter clauses, concrete nouns, reliance on gesture and shared context | Pauses to search for an exact noun, borrows a nearby word (`"water house"` or `"small knife"`), drops articles or tense inflections | Sharp native-language exclamation when startled, hurt, or angry; switches to physical action when English runs out |
| **Tier 2 (Conversational / Working L2)** | Smooth and confident on work, hobbies, and familiar topics; clear adult reasoning | Stumbles on fast group banter, local slang, or layered idioms; self-corrects a preposition or tense mid-sentence; uses charmingly literal phrasing | L1 word order and article drops resurface slightly under fatigue, embarrassment, or rushed arguments |
| **Tier 3 (Fluent / Near-Native L2)** | Seamless everyday grammar, strong vocabulary, natural contractions | Subtle tells in rhythm, idiom preference, or formal/informal register calibration (occasionally slightly too formal or unexpectedly direct) | Armor cracks under **exhaustion, panic, anger, grief, or intimacy**: native cadence, pet words, or swears slip out. Conversely, some fluent L2 speakers lean *into* L2 to sound detached and clinical until emotional overload breaks the wall |
| **Tier 4 (Translation Convention: Native Speech in English)** | Full, natural, idiomatic English matching the character's personality, class, and age (zero broken grammar) | Zero grammar errors: the character is speaking their own mother tongue fluently, merely rendered in English for the reader | Cultural origin lives in politeness layers, address terms, indirectness vs. bluntness, proverbs, and worldview |

**Rule of Tier 4:** Whenever a Japanese, Korean, Malay, Slavic, or fantasy character is speaking their own native language to another native speaker, render it in clean, alive English. Never give characters "broken English" while they are speaking their own language.

---

## Real L1-to-L2 Linguistic Patterns (Grounded & Consistent)

Use real interlingual transfer (syntax, articles, prepositions, politeness, discourse markers) and avoid phonetic accent spelling completely.

### East Asian (Japanese / Chinese / Korean)
- **Articles & Plurals:** Frequent omission of `a` / `an` / `the` on generic or concrete nouns (`"You left door open"` / `"I need umbrella"`).
- **Topic-Comment Structure:** Fronting the subject or context before commenting (`"That report, I already sent to manager"` or `"Morning time, usually I take train"`).
- **Pro-Drop Shorthand:** Dropping obvious subject pronouns in quick casual replies (`"Already ate. Don't worry."`).
- **Politeness & Indirect Refusal:** Softening a hard `"no"` into hesitation, apology, or logistics (`"Ah, Thursday is a bit difficult..."`, `"Maybe next time is better"`).
- **Address & Hierarchy Sensitivity:** Tracking seniority, titles, and family/work distance closely; hesitating before using a first name without permission.

### Malay / Indonesian & Southeast Asian (Manglish / Bilingual Cadence)
- **Aspect Over Strict Tense:** Marking completion or recency with time adverbs (`"already"`, `"just now"`, `"never"` used for `"didn't"`, `"got"` for existential `"there is/have"`): `"I already eat just now"`, `"He never tell me"`, `"Got space inside?"`
- **Discourse Particles (Use Sparingly & Authentically):** `lah` (softening, reassuring, mild exasperation), `kan` (seeking agreement), `ah` (checking/questioning), `eh` (catching attention or surprise). Deploy ONLY when authentic to the speaker and setting, and cap them tightly so dialogue never reads like a parody.
- **Reduplication & Emphasis:** Softening or casualizing verbs (`"walk-walk"`, `"see first"`, `"wait ah"`).
- **Warm Relational Address:** Using kinship and social markers (`bang`, `kak`, `dik`, `bro`, `boss`, `aunty`, `uncle`) to calibrate warmth and respect.

### Slavic / Russian / Eastern European
- **Article Omission:** Clean, punchy dropping of `a` and `the` (`"Close window, draft is freezing"`).
- **Direct Imperatives:** Translating polite L1 requests straight into English imperatives that land blunter than the speaker intends (`"Pass me salt"`, `"Sit, eat first, then we talk"`).
- **Compressed Auxiliaries Under Stress:** Tightening `is`/`are`/`do` when rushing or snapping (`"Why you stand there?"`, `"You sure?"`).
- **Directional Preposition Swaps:** Occasional L1 spatial mapping (`"on the kitchen"` / `"in the station"`).

### Romance (Spanish / French / Italian / Portuguese)
- **Hyper-Definite Articles:** Adding `the` before abstract or general nouns (`"The patience is hard when you are hungry"`).
- **Latinate Verb Choices & False Cognates:** Reaching for slightly more formal English cognates (`"assist"` for `"attend"`, `"actually"` for `"currently"`, `"sensible"` for `"sensitive"`, `"explain me"`).
- **Prepositional Transfer:** Mapping L1 prepositions onto English phrases (`"in the phone"`, `"thinking in the trip"`, `"married with"`).
- **Expressive Cadence:** Slightly warmer, more musical clause flow and occasional post-noun emphasis under excitement.

### The Rule of Consistency
Pick **1 to 2 subtle L1 habits** calibrated to the character's proficiency tier and hold them steady across scenes. Sprinkle them lightly so rhythm carries the voice. Throwing random grammar errors onto every sentence turns a person into a cartoon.

---

## Author-Blindness Safety Protocol

Follow these guardrails whenever the author does not fluently read the character's native language (for example, an author writing in English or English + Malay about a Japanese, Korean, Russian, or French character):

1. **Never Invent Untranslated Foreign Sentences:** Guessing full dialogue lines in a language the author cannot audit creates textbook phrasing, wrong politeness levels, or outright grammar errors that jolt native readers and leave the author blind to mistakes.
2. **Default to English Translation Convention:** Write the line in clean English shaped by cultural cadence, or signal the switch in narration (`She swore softly in Russian`, `He switched to Cantonese when his mother picked up`).
3. **Keep Requested Foreign Words Short, Spoken, and Verified:** When the author explicitly wants foreign words on the page, limit them to verified, natural spoken terms (exclamations, kinship terms, endearments, single everyday phrases) whose meaning is clear from surrounding context and action beats.
4. **Provide a Brief Translation & Register Note Outside the Prose:** Whenever you include a non-English phrase the author may not speak fluently, add a concise 1-line check note *below* the scene listing the literal meaning, natural tone (casual / polite / blunt / affectionate), and exact usage so the author can verify it before accepting.

### Anime, Manga & Game Localization Modes (OC or Canon)

Pick one localization lane with the author and hold it consistently across the entire story:

| Localization Mode | How It Sounds on the Page | Best For |
| :--- | :--- | :--- |
| **Mode A: Full Natural English Localization** | Translate honorifics (`-san`, `-kun`, `-chan`, `-sama`) into English distance, nicknames, or setting-matched titles (`Mr. Sato`, shortened nickname, `Director`, `My Lord`). Keep cultural politeness and subtext inside the English phrasing | Western-published novels, dub-style dialogue, readers who dislike untranslated suffixes |
| **Mode B: Light Anime / Game Retention** | Keep established canon or socially untranslatable terms (`Sensei`, `Senpai`, `Kouhai`, or canon honorifics) cleanly while writing the surrounding English in crisp, natural syntax. Zero `"weeb-slop"` (`"B-baka!"`, forced literalisms) | Anime/manga/JRPG fanfic, light-novel-flavored fiction, canon-faithful dynamics |
| **Mode C: Bilingual Code-Switching** | Natural alternating speech between English and a second language (such as Malay-English / Manglish or heritage-speaker switching) anchored in real community habits, stress, or private intimacy | Contemporary bilingual casts, Malaysian/SEA settings, diaspora or cross-cultural romance |

---

## Concrete Before / After Rewrites

### Example 1: Non-Proficient L2 Speaker (Tier 1–2)
*Context: A Korean mechanical engineer (Tier 2 English, sharp mind, tired after a twelve-hour shift) spotting a dangerous valve leak while an American coworker waves it off.*

**Before (Trap 1: Phonetic Caricature & "Me Tarzan" Broken English):**
> "Hey, mistah! Pipe is make big bad noise! We must fix now or boom-boom happen! You listen me, yes?"

**After (Sharp Adult Mind + Consistent Light L1 Transfer + Real Word Search):**
> Min-jun tapped the gauge glass twice with his knuckle, frowning at the needle. "Pressure is wrong. Look here, it drops every ten seconds, then jumps."
> "Old manifold always chatters when it's cold," Dale said, already reaching for his coffee. "Relax."
> "No, chatter is normal. This sound is..." Min-jun snapped his fingers once, hunting for the word, and pointed at the seam. "Like wet hiss. Seal is gone. If we leave overnight, tomorrow morning whole line bursts."

---

### Example 2: Anime / Game Character From Another Culture (Mode B Retention vs. Weeb-Slop)
*Context: A proud, formal student-council vice president scolding an upperclassman who skipped prep duty and showed up with convenience-store buns to bribe her.*

**Before (Trap 2: Cringe Translationese & Dub-Slop):**
> "S-Senpai! You are truly the worst! Do you understand how much trouble you have caused for everyone today?! B-baka! Putting melty melonpan before my eyes will not earn my forgiveness, you know!"

**After (Natural English Cadence + Cultural Hierarchy & Voice Intact):**
> "You're forty minutes late, Senpai." She took the plastic bag he offered, looked inside with a flat stare, and set it square on the corner of the table. "And buying the cheap melon buns from the corner shop is insulting."
> "They were out of the bakery ones. Come on, you haven't eaten since lunch."
> "That's beside the point." Still, she pulled one out and tore the wrapper with neat, irritated precision. "If the faculty advisor asks why the chairs aren't lined up, I'm giving him your name first."

---

### Example 3: Emotional / Intimate Regression (Tier 3 Fluent L2 Speaker)
*Context: A fluent Malay-English bilingual partner who speaks crisp, controlled English at work finally unraveling at 2 a.m. in the kitchen after a bad hospital call about his father.*

**Before (Wall B2 Stammer-Bot + Melodramatic Glossing):**
> "Hey... I—I just... *Ya Allah*, oh God, I can't handle this anymore, okay? My father is sick and I am so terrified..."

**After (Armor Slipping Into Natural L1 Cadence & Soft Intimacy):**
> Harith stood over the sink with the same mug he'd rinsed three times. His shoulders looked small under the office shirt he still hadn't unbuttoned.
> "Hey," Maya said softly, stepping up beside him and turning the tap off. "Sit down. I'll make the tea."
> "No, I can do it, I just..." He stopped, pressing the heel of one hand against his eyes. When he spoke again, the crisp boardroom English had gone thin at the edges. "He looked so small on the bed just now. Last week still scolding me about the car tire, today can't even finish one glass of water."
> Maya slid her arm around his waist and rested her forehead against his shoulder. Harith let out a shaky breath, his fingers catching her wrist.
> *"Penat sangat,"* he murmured into her hair, barely audible. "I don't know what I'm supposed to do if he doesn't get up."

*(Translation / Register Note for non-Malay readers: `"Penat sangat"` = "So exhausted" / "Really tired"; quiet, intimate, everyday spoken Malay.)*

---

## Ask-Before-Guessing Clarification Protocol

Whenever a character's nationality, native language, English proficiency tier, localization mode, or bilingual switching style is ambiguous and would noticeably shape their dialogue, **state a brief default read and ask only the missing questions, all in one compact block**, before drafting. Skip any question already answered by the prompt or story notes.

Keep it tight (3 to 5 quick bullets, never an exhausting form). Example:

> Before I draft Hana and Amir's scene, I'm leaning toward Tier 2 English for Hana (subtle Japanese syntax, sharp internal thoughts) and natural Malay-English bilingual cadence for Amir. Quick check on three details so the voices land right:
> - **Language spoken in-scene:** Are they speaking English to each other, or speaking their native language rendered in English (translation convention)?
> - **Localization preference:** For Japanese/anime terms or honorifics (`-san`, `Senpai`), should I keep light canon honorifics (Mode B) or adapt everything into natural English tone (Mode A)?
> - **Non-English phrases:** Do you want zero foreign words on the page, occasional verified single words/exclamations (with a brief translation note below), or full Malay-English code-switching where natural?

---

# Anti-Robot Audit & Verification Rubric

Use this reference to audit fiction drafts for robotic patterns, wooden dialogue, continuity slips, and genre-flatness, without accidentally scrubbing the warmth and messiness out of the prose.

---

## 1. The Two-Failure-Mode Diagnostic

AI fiction fails in **two opposite directions**. Auditing only for classic AI slop pushes drafts straight into robotic minimalism or fake-casual filler. Every pass must check both sides at once.

### Failure Mode A: Classic AI Slop (Over-Processed, Performing Emotion)

| Tell | What It Looks Like | Fix Direction |
|---|---|---|
| **Therapist-speak** | Characters calmly naming their own attachment wounds mid-argument (*"I hear that you're hurt, and I need space to process my boundaries."*). | Make the character defensive, unfair, petty, or oblique. Real people rarely diagnose themselves accurately while upset. |
| **`Not X, but Y` contrasts** | *"It wasn't anger; it was something colder."* / *"He didn't just look at her; he saw through her."* | State what the thing actually is through concrete action or perception. (Banned in narration; allow at most 1 deliberate rhetorical rebuttal per chapter in dialogue.) |
| **Forced triads** | Every description, emotion, or beat neatly packed in threes (*"tired, bruised, and broken"*). | Use one sharp detail or two uneven ones. Reserve three-item lists for deliberate cadence. |
| **Tidy-summary / pull-quote closers** | Ending scenes or paragraphs with a neat thesis (*"And in that moment, she knew nothing would ever be the same."*). | Cut the last sentence. End on an action, a small physical detail, an unanswered line, or an unresolved beat. |
| **Stock physical tells** | `breath hitched`, `jaw clenched`, `eyes darkened`, `released a breath she didn't know she was holding`, `knuckles turned white`, `shiver down her spine`, `something unspoken passed between them`. | Replace with behavior specific to *this* character and *this* room (picking at a label, misbuttoning a cuff, going still mid-chew, stepping half an inch back). |
| **Em-dash spam** | Em dashes in every second paragraph to fake breathlessness or tack on melodramatic asides. | Use periods, commas, or cleaner syntax. Reserve em dashes for true spoken interruptions or abrupt thoughts. |
| **Purple romance / erotica clichés** | `orbs`, `ministrations`, `heat pooling in her core`, `molten desire`, `claimed her mouth`, `electricity shot through`, `undone`, `aching need`, `came apart at the seams`. | Ground intimacy in specific anatomy, temperature, friction, breath, awkward adjustments, and emotional stakes between *these two people*. |
| **`"As you know"` exposition** | *"As you know, Mara, ever since the Harbor Fire killed our father six years ago..."* | Cut the briefing. Reveal shared history through friction, assumptions, or what one character gets wrong. |
| **Identical voices** | Every character shares the same quippy-snarky cadence, mid-length sentences, and vocabulary tier. | Differentiate by syntax, sentence length, deflection habits, politeness register, and what each speaker notices first. |

### Failure Mode B: Over-Correction ("Hemingway-Bot" & Filler-Spam)

| Tell | What It Looks Like | Fix Direction |
|---|---|---|
| **2-word telegram dialogue** | *"Hurt?" / "Bad." / "Walk?" / "Can."* | Let characters speak in uneven human clauses. People explain, push back, ramble slightly, or answer sideways, even under stress. |
| **Ice-queen stoic flatlining** | Draining tenderness, grief, humor, or heat out of a scene because the draft tried too hard to avoid melodrama. | Restore warmth, vulnerability, and felt stakes. True restraint still hums with suppressed feeling pressing against the surface. |
| **Filler-spam & faux-casual tics** | Over-correcting stiffness by peppering every exchange with `...`, `"Hey,"`, `"Look,"`, `"Listen,"`, `"I mean,"`, `", okay?"`, `", right?"`, `"uh"`. | Keep verbal tics scarce and character-specific. Enforce the per-400-word over-correction ceilings listed in Judge Pass 1. |
| **Nonfiction compliance bleed** | Mechanically banning all hedges, softeners, adverbs, and passive phrasing inside spoken dialogue (e.g., over-applying `stop-slop`). | Re-introduce natural spoken syntax where a human would soften a blow, dodge blame, or hesitate. |
| **Metronomic minimalism** | Ten consecutive 5-to-7-word declarative sentences (*"She stood. She took the keys. The hall was dark. Her hand shook."*). | Vary sentence architecture. Pair short blunt lines with longer, rolling sentences when attention lingers or panic spirals. |

### Side-by-Side Calibration Example

- **Mode A (Slop):** *"It wasn't just fear; it was the crushing weight of everything unspoken between them. His jaw clenched, his eyes darkening. 'I hear that you're scared,' he murmured, 'and I need you to know I'm not going anywhere.'"*
- **Mode B (Hemingway-Bot + Filler-Spam):** *"Hey. Stop." / "I can't... okay?" / "Look at me." / "I am." / "Don't leave. Okay?"*
- **Alive:** *"Put my coat on, you're shivering." She pulled her arm back before he could reach the sleeve. "I'm fine. Just tell me if you already called my brother, because if you did, I'm not going inside."*

**Calibration Rule:** When fixing a Mode A tell, check immediately that you did not swing into Mode B (and vice versa). Keep the prose warm, grounded, and rhythmically varied.

---

## 2. The Read-Aloud Dialogue Stress Test

Run this 5-point check on every dialogue-heavy scene. Read key exchanges aloud (or subvocalize at real speaking tempo).

1. **Voice-Blind Test**
   - Mentally strip all dialogue tags (`he said`) and action beats from **6 to 12 consecutive lines** of dialogue.
   - **Pass:** You can tell who is speaking from sentence structure, word choice, rhythm, and conversational habits, without relying on gimmick catchphrases or exaggerated phonetic accents.
   - **Fail:** Swapping the names barely changes how the lines read.

2. **Breath & Cadence Test**
   - Speak each line at natural speed.
   - **Pass:** Lines fit real breath cycles. Speakers speed up, run long, or pile clauses when defensive or excited; they shorten, cut off, or stall when winded, stunned, or guarding a secret.
   - **Fail:** Every speaker delivers polished 8-to-12-word essay clauses, OR every line is a 3-word bark.

3. **Context-Shift Test**
   - Check whether the situation actually changes how the character talks.
   - **Pass:** Exhaustion, physical exertion, arousal, grief, drunkenness, or an audience alters syntax, filter, and volume. (If a character stays rigidly composed in bed or under fire, it reads as an intentional character trait, and the other character reacts to it.)
   - **Fail:** A character bleeding on the floor, waking up hungover, or tangled in sheets speaks with the exact same crisp syntax they used at a briefing table.

4. **Relationship Code-Switching Test**
   - Compare how Character A speaks across relationships (boss vs. rival vs. sibling vs. lover vs. stranger).
   - **Pass:** Politeness level, shorthand, teasing, nicknames, vulnerability, and willingness to interrupt shift based on power and intimacy.
   - **Fail:** Character A talks to their mother, their enemy, and their partner in the exact same default register.

5. **Subtext-vs-Surface Balance**
   - Check what is being said versus what is actually at stake.
   - **Pass:** Characters sometimes deflect onto practical details, test boundaries, or answer the question behind the question, while still answering ordinary questions like normal humans when there is no reason to be cryptic.
   - **Fail (Zero Subtext):** Characters state their exact motives, backstory, and emotional arcs out loud.
   - **Fail (Cryptic Riddle-Speak):** Every ordinary question gets dodged with portentous one-liners so nobody ever has a normal conversation.

---

## 3. Character Aliveness & Continuity Check

### 3.1 Contradiction Check (Alive vs. Broken)
Separate **human contradiction** (keep and sharpen) from **continuity contradiction** (fix):
- **Alive contradiction:** A character is fiercely protective of their sister yet snaps at her when stressed; brave in physical danger yet cowardly about making a phone call; craves affection yet mocks tenderness. Check that characters hold real tensions instead of acting like flat single-trait labels.
- **Broken contradiction:** A character reacts to information they could not know, forgets an injury or secret from two pages ago, or suddenly possesses a skill or phobia invented purely to solve the current beat.

### 3.2 Emotional Residue Check
Emotions have half-lives. They do not reset at a paragraph break or a new topic.
- If a character was humiliated, terrified, enraged, grieving, or deeply aroused two beats ago, verify that **residue carries forward** into the next exchange (tight tone, fidgeting, over-politeness, flinching from touch, mishearing a simple question, lingering warmth or shakiness).
- **Red flag:** "Emotional amnesia": sobbing on line 4, delivering crisp plot logistics on line 8 as if nothing happened.

### 3.3 Spatial & Body Choreography Check (Critical for Action & Intimate/NSFW Scenes)
Track the physical room and every body in it continuously from beat to beat:
- **Limb & object accounting:** Track both hands. If a character holds a glass, knife, jacket, or partner's hip, they must set it down or shift grip before unlocking a door, cupping a face, or drawing a weapon. No phantom third hands.
- **Clothing & gear state:** Track every layer removed, unbuttoned, hiked up, soaked, torn, or dropped. Never unbutton a shirt twice, reach into a pocket on jeans kicked off three paragraphs ago, or draw a weapon dropped earlier.
- **Position, facing & reach:** Track who is standing, sitting, kneeling, pinned, or lying down; who faces whom; where walls, furniture, doors, and exits sit. Check whether a character can physically see the other's face or reach the body part/object named from that angle.
- **Sensory & physical realism:**
  - *Lighting & sound:* Can they actually see eye color in a dark room? Are footsteps, latches, traffic, or thin walls accounted for?
  - *Action scenes:* Respect momentum, cover, reload/recovery time, stamina, and injury drag.
  - *Intimate / NSFW scenes:* Respect gravity, weight distribution, joint angles, height differences, lubrication/friction, breath, heat, and natural micro-adjustments (shifting a knee, moving hair, catching balance, checking a partner's reaction). Eliminate weightless zero-gravity choreography and mechanical step-by-step checklists.

### 3.4 Cross-Scene Voice-Drift Check
Compare the character's dialogue and close-POV narration in the current scene against earlier scenes or their character sheet/KB profile:
- Watch for **late-scene homogenization**, where distinct characters drift back toward the model's default articulate-witty voice during climaxes, confessions, or intimate scenes.
- Watch for **sudden eloquence**, where a blunt, terse, or practical character suddenly delivers poetic metaphors during a romantic or tragic beat.
- Watch for **unearned register shifts** in POV narration (e.g., a gritty, concrete POV suddenly turning lyrical and abstract).

---

## 4. Multi-Agent / Subagent Judge Templates

Run **two separate, focused judge passes** after drafting. When subagents are available (e.g., `invoke_subagent` with `TypeName` `critic` or `self`), spawn each pass in a clean context with **no author rationale or excuses**. Pass only the text and the minimal canon/brief facts listed below. When working solo, run Pass 1 completely, log its findings, then reset stance and run Pass 2 before revising.

### Execution Protocol (Unified 2-Pass Parallel Architecture, `>= 600w`)
1. **Run deterministic script first (when `naturalprose` is present):** Execute `python3 scripts/audit_prose.py <draft> --mode story` before spawning judges so mechanical counts (burstiness, `-ing` riders, em-dashes, ceilings) are already measured.
2. **Spawn Pass A and Pass B in parallel (`>= 600w`):** Keep both judges blind to drafting struggles. When `naturalprose` is stacked, **Pass A** covers both `naturalwriter` Voice/Aliveness and `naturalprose` Story Narration checks (no separate 3rd judge pass).
3. **Protect `Keep_Union` & resolve conflicts cleanly:** Merge both judges' keep lists (`Keep_Union = Keep_A U Keep_B`) and protect every item during revision. If Pass B flags an unclear physical beat and Pass A warns against over-explaining, fix it with **one concrete physical verb or spatial anchor**.
4. **Respect the 2-round critique cap:** Enforce a hard cap of **two full critique-and-revision rounds** per chapter or scene across all stacked skills.

---

### Judge Pass 1: Natural Dialogue, Character Aliveness & Anti-Robot Critic

Copy and fill bracketed fields when invoking (self-contained for a blind subagent):

```markdown
You are **Judge Pass 1: Natural Dialogue, Character Aliveness & Anti-Robot Critic**.
Diagnose strictly; do not rewrite the draft. Audit for BOTH failure modes of AI fiction:
- **Failure Mode A (Classic AI Slop):** therapist-speak, `not X, but Y` contrasts (banned in narration; max 1 deliberate rhetorical rebuttal per chapter in dialogue), forced triads, tidy-summary closers, stock physical tells (`breath hitched`, `jaw clenched`, `eyes darkened`), em-dash spam, purple romance/erotica clichés, `"As you know"` exposition, identical character voices.
- **Failure Mode B (Over-Correction / Hemingway-Bot & Filler-Spam):** robotic 2-word telegram dialogue, stoic/ice-queen emotional flatlining, metronomic short sentences, or spammy faux-casual tics.
- **Hard Over-Correction Ceilings (enforce directly):** per ~400 words of dialogue-heavy prose: max 1 to 2 ellipses (`...`), 0 pronoun stutters by default, max 1 to 2 vocative names, max 1 filler opener (`"Hey,"` / `"Look,"` / `"Wait,"`) per speaker per exchange, and max 1 trailing `", okay?"` filler tag per scene (standalone responsive check-ins like `"Okay?"` during intimacy or injury care do not count).

### Inputs
- **Draft to Audit:** [Paste draft or file path]
- **Genre / Tone / Heat Target:** [e.g., grounded contemporary romance, slow-burn tension / explicit grounded NSFW / tense crime thriller]
- **Character Voice Anchors (brief):** [2 to 4 lines per speaking character: register, rhythm, evasion habits, emotional baseline entering scene]
- **Prior Scene Emotional Carryover:** [What just happened to these characters right before this scene]

### Run These Checks
1. **Two-Failure-Mode & Ceiling Scan:** Flag concrete instances of Mode A, Mode B, and any violation of the per-400-word over-correction ceilings above. Note whether the prose leans over-processed or over-scrubbed.
2. **Read-Aloud Dialogue Stress Test:**
   - Voice-blind test (strip tags on 6 to 12 consecutive lines of the longest exchange: can you tell speakers apart?)
   - Breath & cadence test (speakable? varied length? realistic interruptions?)
   - Context-shift test (does stress/exhaustion/arousal/privacy change how they talk?)
   - Relationship code-switching test (do registers shift by relationship?)
   - Subtext-vs-surface balance (too on-the-nose OR needlessly cryptic?)
3. **Aliveness, Residue & Heat/Stress Integrity Check:**
   - Emotional residue (do strong feelings linger instead of resetting cleanly?)
   - Voice drift (does any character drift into generic narrator-speak or sudden eloquence?)
   - In-character under heat/stress (verify characters stay themselves during intimacy, panic, grief, or high-stakes action instead of melting into generic romance-bot, erotica-bot, or action-hero archetypes)
   - Foreign-origin / L2 / localization naturalness (if applicable: flag phonetic accent caricature, random broken English that lowers adult intelligence, robotic textbook translationese, cringe anime dub-slop, inconsistent L1 transfer, or unverifiable untranslated foreign sentences when the author cannot read that language)
   - Human contradiction & bounded unpredictability (do characters hold real tensions without breaking core `Never-Breaks`?)
   - AI plot-rail & asymmetric exit check (flag predictable `setup -> polite friction -> neat confession -> mutual softening` symmetry; reward asymmetric exits where emotional temperature shifts in a way neither character planned, plus in-character dark/gallows humor or misfires that fit the moment)
   - Narration cadence (when stacked with `naturalprose`): flag uniform paragraph streaks, trailing `-ing` riders, epithet cycling, 3-verb action chains, and essay connectors

### Output Format (Strict)
1. **Verdict:** `PASS` / `MINOR POLISH` / `REVISE` + 2-sentence diagnosis (explicitly naming whether drift leans Mode A, Mode B, or mixed).
2. **Top 3 Highest-Leverage Fixes:** Ordered by reader impact.
3. **Located Findings Table:**
   | Severity (High/Med/Low) | Location / Exact Quote | Category (Mode A / Mode B / Ceiling / Dialogue / Residue / Voice Drift / Heat-Stress Archetype / L2-Localization) | Why It Breaks Aliveness | Minimal Fix Direction (no full rewrites) |
4. **Keep List (2 to 3 items):** Moments that already sound genuinely human and alive so revision does not accidentally scrub them out.
```

---

### Judge Pass 2: Story Logic, Physical/Continuity Realism & Genre Payoff Critic

Copy and fill bracketed fields when invoking (self-contained for a blind subagent):

```markdown
You are **Judge Pass 2: Story Logic, Physical/Continuity Realism & Genre Payoff Critic**.
Diagnose strictly; do not rewrite the draft. Ignore prose polish except where it obscures physical reality or weakens genre payoff.

### Inputs
- **Draft to Audit:** [Paste draft or file path]
- **Scene Goal & Genre Payoff Target:** [What must change by scene end; what emotional/genre reward the reader should feel (e.g., dread, ache, catharsis, earned heat, comedic snap)]
- **Established Continuity & Canon Facts:** [Injuries, objects in play, location layout, lighting, clothing/gear, who knows what secrets, timeline constraints]

### Run These Checks
1. **Spatial & Body Choreography Audit (Especially Action & Intimate/NSFW Beats):**
   - Limb & object accounting (any phantom third hands or teleporting props?)
   - Clothing & gear state (any double-unbuttoned shirts, vanished layers, or impossible reaches?)
   - Position, facing, height & sightlines (do angles, eye contact, and movement match the room geometry?)
   - Physical/sensory grounding (lighting, sound, gravity, weight, stamina, injury carryover; in intimate/NSFW scenes: plausible anatomy, friction, responsive pacing, human awkwardness/adjustments instead of weightless gymnastics).
2. **Continuity & Knowledge-State Check:**
   - Does any character act on facts they shouldn't know, or forget facts/injuries/promises established earlier?
   - Distinguish broken continuity (flag) from deliberate human contradiction (do not flag as an error).
3. **Causality & Motivation Logic:**
   - Does every turn in the scene follow from character desire, pressure, or mistake? Flag turns driven by plot convenience.
   - Are transitions earned rather than hand-waved?
4. **Genre Payoff & Pacing Check:**
   - Does the scene deliver its target genre emotion without rushing the turn or stalling past the peak?
   - For romance/intimacy/NSFW: is the escalation emotionally anchored to *these specific characters*, responsive between partners, and free of mechanical checklist beats?

### Output Format (Strict)
1. **Verdict:** `PASS` / `MINOR POLISH` / `REVISE` + 2-sentence diagnosis.
2. **Continuity & Choreography Blockers:** Every physical impossibility, clothing/prop mismatch, sightline break, or knowledge-state error, quoted with exact location and concrete correction.
3. **Logic & Genre Payoff Findings:**
   | Severity (High/Med/Low) | Location / Exact Quote | Category (Choreography / Continuity / Causality / Pacing / Genre Payoff) | Issue | Concrete Fix Direction |
4. **Unintended Side-Effects Check:** Note any fix that risks making the scene clinical or over-explained so the reviser keeps corrections lean.
5. **Keep List (`Keep_B`, 2 to 3 items):** Grounded physical/choreographic or asymmetric-exit beats that work cleanly and must be preserved in `Keep_Union`.
```

---

## 5. Compatibility & Precedence Rules

`naturalwriter` stacks cleanly alongside `creative-writing`, `creative-writing-skills`, and `stop-slop` (as well as humanizer/AI-check skills) with explicit ownership boundaries.

### 5.1 Working Alongside `creative-writing` & `creative-writing-skills`

| Domain | Owner | How They Connect |
|---|---|---|
| Project setup (`AGENTS.md`, `kb/`), story workflow (`story-workflow`), outlining & arc planning (`story-planning`), durable canon/KB memory (`story-memory`), prose-mode selection, editorial review tiers (`story-review`), blind first-reader tests (`reader-sim`) | **`creative-writing` / `creative-writing-skills`** | Keep these as the macro project engine, workflow coordinator, and canon keeper. |
| Living dialogue cadence, over-correction ceilings, character aliveness, anti-robotic warmth/texture, Failure Mode A vs. B calibration, and format/genre/NSFW calibration | **`naturalwriter`** | Load `naturalwriter` during drafting, line editing, and dialogue/scene revision. Where `naturalwriter` overlaps with `creative-writing-craft`, `naturalwriter` takes precedence on living dialogue cadence, over-correction ceilings, character aliveness, and format/genre/NSFW calibration. |
| Critique loop & subagent reviews | **Shared (No Double Loops)** | Run `naturalwriter` Judge Pass 1 & 2 *inside* any active Prose Critique / Line Edit lane (skip running a duplicate loop on top of it). `naturalwriter`'s own 2-round anti-over-polishing cap counts toward any active workflow's critique limit (such as `story-workflow`). |
| Settled facts after revision | **`creative-writing-skills` (`story-memory`)** | Once a scene passes audit and the author accepts it, record new character voice quirks, injuries, objects, and relationship shifts into `kb/` via `story-memory`. |

### 5.2 Working Alongside `stop-slop` (and Nonfiction Anti-Slop Rules)

`stop-slop` targets crisp nonfiction essays and reports. Applying it blindly to fiction causes **Failure Mode B (Hemingway-Bot)**. Use this precedence table whenever both skills are active:

| Rule in `stop-slop` | In Fiction Narration (Default) | Inside Character Dialogue & Close-POV Interiority (`naturalwriter` Override) |
|---|---|---|
| **Cut all filler phrases, softeners, and hedges** | **Apply** to narrator throat-clearing and bloated exposition. | **OVERRIDE: KEEP SELECTIVELY.** Spoken hedges (`"well,"`, `"I guess,"`, `"sort of"`, `"just"`, `"actually"`) carry hesitation, politeness, guilt, and evasion. Remove only when spammed past the per-400-word ceilings (Mode B). |
| **Kill all adverbs** | **Apply mostly**, replacing weak verb+adverb combos (`walked slowly`) with sharper verbs; **keep load-bearing narrative adverbs** that add subtext, tone, or irony (`smiled politely`, `aggressively cheerful`). | **OVERRIDE: KEEP NATURAL SPOKEN ADVERBS.** Real humans constantly say `"probably,"`, `"barely,"`, `"obviously,"`, `"seriously,"`, `"honestly"`. |
| **No passive voice** | **Apply mostly** for clear physical action; **keep passive voice in narration** when a POV character feels powerless, acted upon, or detached. | **OVERRIDE WHEN CHARACTER-DRIVEN.** People use passive voice to dodge blame, sound institutional, or distance themselves from hurt (*"Mistakes were made"*, *"The door got left open"*). |
| **No em dashes anywhere** | **Apply** to stop narrator em-dash spam and melodramatic pivots. | **OVERRIDE FOR SPOKEN INTERRUPTIONS.** Em dashes are standard fiction punctuation for cut-off speech (`"I didn't mean—"`), sudden self-correction, or jarring intrusive thoughts. |
| **State facts directly; skip softening & justification** | **Apply** to narrator exposition and scene summaries. | **OVERRIDE FOR HUMAN BEHAVIOR.** Characters ramble when anxious, soften bad news, rationalize bad choices, and talk around what hurts. |
| **No inanimate agency** | **Apply** to avoid abstract essay-speak (*"the tension grew"*). | **ALLOW JUDICIOUSLY** when rooted in concrete close-POV perception or genre atmosphere (never as lazy abstraction). |
| **Break `not X, but Y` contrasts** | **ALIGNED: BAN IN NARRATION.** State what the thing actually is through concrete action or perception. | **NARROW DIALOGUE EXCEPTION:** Allow at most **1 deliberate rhetorical rebuttal per chapter** in spoken dialogue when a character genuinely corrects someone. |
| **Break forced triads, pull-quote closers, metronomic rhythm, vague abstractions** | **ALIGNED: APPLY FULLY.** | **ALIGNED: APPLY FULLY.** These are universal Mode A tells in both narration and dialogue. |

**Bottom Line Precedence Rule:**
> In nonfiction, `stop-slop` rules stand as written. In fiction, **`naturalwriter` overrides any nonfiction anti-slop rule inside character dialogue and close-POV interiority** whenever enforcing that rule would flatten voice, strip human warmth, or push the prose into Hemingway-Bot minimalism.
