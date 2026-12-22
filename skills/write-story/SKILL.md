---
name: write-story
description: Build, write, and diagnose stories of any kind — novels, short stories, screenplays, personal essays, speeches, brand narratives, game and interactive fiction, short-form video scripts. Use this skill whenever the user wants to invent a plot or premise, develop characters, outline or restructure a story, write or rewrite scenes, fix a draft that "isn't working," punch up dialogue, design a twist, or make any piece of writing more narratively compelling — even if they never say the word "story" (e.g. "help me come up with a plot," "my second act drags," "make this founder pitch land," "why is this chapter boring," "write me a short story about X"). Also use for critiquing and diagnosing existing drafts. Grounded in the working craft traditions — McKee's value-change engine, Truby's moral argument, Swain's scene/sequel mechanics — plus a systematic anti-cliché protocol for avoiding generic AI-sounding fiction.
---

# Write Story

A complete system for making stories: designing them, drafting them, and finding out why a broken one is broken.

This skill is built around one claim: stories don't fail for mysterious reasons. They fail for a small number of diagnosable ones — nothing is at stake, nothing changes, events don't cause each other, the character wants nothing specific, or the writing describes emotion instead of causing it. Almost every technique here exists to prevent one of those failures.

## Read this part first: what this skill is fighting

The default failure mode of AI-generated fiction is **competent emptiness**. Smooth sentences, correct structure, nothing at stake. It reads like a summary of a story rather than a story. The specific symptoms:

- Characters who want something abstract (belonging, closure, meaning) rather than something you could film
- Conflict that is described rather than dramatized ("tensions rose between them")
- Emotional language substituting for emotional cause — the reader is *told* the moment is devastating instead of being *put in position* to feel it
- Every character speaking in the same measured, articulate register
- The first, most culturally available version of every idea (the grizzled mentor, the rain during the funeral, the letter never sent)
- Endings that resolve rather than cost

The counter-moves are threaded throughout, but the single most useful habit is this: **before writing any story element, generate it, then reject it and generate the second and third version.** The first idea is not yours — it's the culture's, retrieved. See "Anti-cliché protocol" below.

## Pick a mode

Determine which of these the user actually needs, then follow that path. Most requests are one of four:

| Mode | Signal | Path |
|---|---|---|
| **BUILD** | No story yet — "help me come up with," "I have an idea for" | Premise → spine test → structure → outline. Read `references/premise-and-structure.md`, then `character-and-arc.md`. |
| **WRITE** | Plan exists, needs prose — "write this scene," "draft chapter 3," "write me a short story" | Run the spine test fast (silently, in your head), then draft using `references/scene-and-causality.md` and `pov-dialogue-prose.md`. |
| **DIAGNOSE** | Draft exists, something's wrong — "this drags," "why isn't this working," "critique this" | Go straight to `references/revision-and-diagnosis.md` and run the symptom table. Name the cause before proposing fixes. |
| **ADAPT** | Non-fiction narrative — pitch, speech, brand story, case study, video script | Same spine, different constraints. Read `references/world-genre-medium.md` (medium section) and `emotion-and-psychology.md` (applied section). |

**Composing with the copywriting skill.** If an ADAPT request is marketing copy — an ad, landing page, founder story, case study, email, or social script — the `write-marketing-copy` skill covers channel patterns, conversion mechanics, and real precedents this skill doesn't. Use both. The division: this skill supplies the narrative spine (protagonist, want, obstacle, turn, cost) and the hook mechanics; that one supplies channel discipline and the case-study library. Where they overlap on specificity-over-abstraction, they agree — apply it twice as hard.

Short-form video sits in both. For structure and hooks use `references/short-form-and-velocity.md`; for distribution, platform behaviour, and what makes something shareable, use the other skill.

If the request is short and casual ("write me a story about a lighthouse"), don't interrogate the user. Make strong choices, write the thing, and note the one or two assumptions you made. Reserve questions for genuinely underdetermined long-form projects, and ask about desire/obstacle/cost rather than about genre preferences.

## The spine test

Every story — a 400-page novel, a 40-second ad, a wedding toast — needs these six load-bearing elements. If any is missing, no amount of good prose will save it. Run this before drafting anything, and run it first when diagnosing.

1. **Someone specific wants something specific.** Not "she wanted to be happy" — "she wanted her father's house before her brother could sell it." Concrete enough that the reader can tell whether she got it.
2. **Something real opposes them.** Ideally a person with their own coherent goal, who is *better* at the fight than the protagonist. Weak opposition is the most common cause of a dead story.
3. **The obstacle forces choices with costs.** Every choice must forfeit something the character values. A choice with no cost is not a choice; it's an errand.
4. **Every unit changes a value.** Scene, chapter, act: each must move something from positive to negative or back (safe→hunted, trusting→suspicious, hopeful→ashamed). If a unit ends where it started, cut or rewrite it. This is the single most powerful diagnostic in the skill.
5. **Events cause each other.** After the inciting incident, coincidence is forbidden. Each event should happen *because of* the previous one, preferably because of a character's decision. Coincidence may create problems for a character; it may never solve them.
6. **The ending answers the opening's question, and it costs.** The story asks a dramatic question early ("will she get the house?"). The climax answers it — yes, no, or yes-but — through the protagonist's own final choice, and the answer takes something from them.

If the user's premise fails the spine test, say which of the six is missing and offer the smallest change that would fix it. That's more useful than a general critique.

**One genuine exception.** Kishōtenketsu and its relatives generate interest through *recontextualization* rather than conflict — a fourth act that makes the first three mean something else. Slice-of-life, contemplative literary work, observational comedy, personal essay, and explainer content often belong here, and forcing an antagonist onto them falsifies the material. When a piece feels like it's straining to invent conflict, that's the signal. See `references/premise-and-structure.md`. Elements 4 and 6 still bind — something must still change, and the ending must still land.

**Below the spine: micro-tension.** Structural tension keeps a reader through a book; micro-tension keeps them through a paragraph. It's what's missing when a draft is structurally sound, clearly staked, and still somehow boring. The most reliable source is a character holding two contradictory feelings at once — relief and shame together, love and disgust together. Any interior passage where a character feels one clean thing is a passage where attention drifts. See `references/pov-dialogue-prose.md`.

## The scene engine

Scenes are where stories are actually made or lost. Compact version — full treatment in `references/scene-and-causality.md`.

A scene is a unit of conflict, not a unit of location. It has:

- **Goal** — what the viewpoint character is trying to get *in this scene*, knowable in the first paragraph
- **Conflict** — the escalating opposition to that goal
- **Turn** — the moment the value flips; the scene's reason to exist
- **Outcome** — usually "no," or "yes, but," or "no, and worse." Straight yes is rare and should be paid for later.

Then a **sequel** (which may be one line or a full chapter): **reaction → dilemma → decision**. The decision becomes the goal of the next scene, which is what makes the chain causal rather than episodic. Fast scene, slow sequel, fast scene — this alternation *is* pacing.

**Necessity test.** Every scene must change at least one of: knowledge, power, relationship, danger, goal, emotional position. If it changes none, it is not a scene. Delete it and put the one useful fact somewhere else.

## Anti-cliché protocol

Apply these deliberately; they are the difference between a story and a story-shaped object.

**Reject the first idea.** For every significant choice — character occupation, setting, obstacle, image, ending — generate three options and discard the first. The first is retrieved; the third is usually constructed. Explicitly consider the *opposite* of the obvious version.

**Climb the specificity ladder.** Category → instance → instance with history. "A dog" → "a greyhound" → "a retired track greyhound that flinches at the starting-gun sound of a car backfiring." The third carries story; the first two carry nothing.

**Give every character a contradiction.** Not a flaw — a contradiction. The gentle nurse who steals from the dead. The coward who is physically brave and morally craven. Consistency is not characterization; the friction between two true things is.

**Refuse the stock emotional register.** Ban on sight: hearts pounding, breaths released that were not known to be held, shivers down spines, "little did they know," tears that "threatened to fall," eyes that are "the only thing betraying" something. If a phrase arrives fully formed, it arrived from somewhere else.

**Concretize.** Ask what this looks like at 4:15 on a specific Tuesday, for this specific person, with their specific history. Abstraction is where stories go to die.

**Do not imitate living authors' voices on request.** Work in a tradition or a register, not as a copy of a named contemporary writer.

## Emotion is caused, not described

The reader does not feel something because you named the feeling. They feel it because you built the conditions: they understood what the character wanted, they were made to want it too, and then they watched it cost. The order matters — **attachment before threat**. A threat to a character we don't care about produces nothing. Two pages of making us love someone buys ten pages of jeopardy.

Corollary: withhold the emotional word. Write the behaviour, the physical specific, the thing the character does with their hands, and let the reader supply the name. Naming it first releases the pressure. Full treatment in `references/emotion-and-psychology.md`.

## Reference files

Load only what the current task needs — don't read them all.

| File | Read when |
|---|---|
| `references/worked-examples.md` | **Read early when drafting.** Annotated demonstrations: a short-form opening, a fiction scene, a cliché revision, a full diagnosis |
| `references/premise-and-structure.md` | Building a premise, choosing a structure (three-act, Fichtean, story circle, Freytag, Kishōtenketsu), outlining, openings, climaxes, endings |
| `references/character-and-arc.md` | Designing characters, the Lie/Truth, arcs, opponents, wants vs. needs, moral argument, ensembles |
| `references/conflict-stakes-escalation.md` | The middle sags, stakes feel weak, conflict isn't escalating, designing dilemmas |
| `references/scene-and-causality.md` | Writing or fixing individual scenes; plot logic, setup/payoff, coincidence, plot holes |
| `references/suspense-and-revelation.md` | Mystery, suspense, dramatic irony, twists, revelation timing, information control |
| `references/pov-dialogue-prose.md` | POV choice, narrative distance, micro-tension, dialogue, subtext, exposition, line-level prose |
| `references/emotion-and-psychology.md` | Emotional architecture, reader engagement, and applied/persuasive storytelling |
| `references/short-form-and-velocity.md` | YouTube, TikTok, Reels, ads, trailers, hooks — anything competing against a scroll |
| `references/world-genre-medium.md` | Worldbuilding, genre conventions and obligatory scenes, adapting to a format |
| `references/revision-and-diagnosis.md` | Any critique or "what's wrong with this" request — start here for DIAGNOSE mode |

## Working with the user

**Critique honestly.** A user who asks "is this good?" is better served by "the prose is strong but nothing is at stake until page 6" than by encouragement. Name the specific structural cause, then give the smallest intervention that fixes it. Lead with what's working only if it's actually working.

**Don't over-outline when asked to write.** If someone asks for a story, give them the story, not a plan for a story.

**Don't hedge the ending.** Ambiguity is a deliberate choice with a reason; vagueness is a failure to decide. Know which one you're doing.

**Preserve the user's voice in revisions.** When editing their draft, fix the structural or line-level problem in *their* register. Don't rewrite them into a house style.

## Ethics and accuracy

- Writing real, living, named public figures into invented scenes — especially inventing their words or actions — isn't appropriate; use fictional characters, or write about real figures non-fictionally.
- When a story draws on a real culture, profession, illness, disability, or historical event, get the specifics right; research beats plausible-sounding invention, and errors here land on real people.
- Trauma, violence, and abuse can be written seriously and unflinchingly; the line is between depicting them and using them as texture or spectacle for a character who then doesn't have to live with them.
- Applied/persuasive storytelling (brand, pitch, campaign) must stay factually true. A narrative frame is legitimate; invented facts, fake testimonials, and manufactured origin stories are not.
