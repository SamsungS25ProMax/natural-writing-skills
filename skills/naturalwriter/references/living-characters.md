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
`[Voice baseline | Current stress/fatigue | Carryover residue from prior scene]`
*(Example: `[Guarded nurse, dry humor | 14 hours on feet, sore ribs | Still stung by her brother's accusation in Ch. 4]`)*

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
