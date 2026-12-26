# Session 1 — full transcript

Starfinder (Player Core). Shirren mystic, Rhythm connection — character creation
through the first scene aboard hull 4407-K.

Kept for post-mortem of the GM guidance in the opening message.

- **32** player turns, **61** GM prose blocks, **87** tool calls
- Raw JSONL alongside this file as `session-01-raw.jsonl`
- `<system-reminder>` blocks stripped from player turns (platform noise, not the
  player's words). Tool *results* omitted — mostly rules-file reads and git
  output. Tool *calls* kept as one-line markers so the shape of the session is
  visible.
- **One redaction, in both files:** the player's email address, which the harness
  injected as session context 54 times. Replaced with `[redacted-email]`.
  This repository is public. Nothing else altered.

**Spoiler warning for the player:** this contains every GM-facing note written
during the session, including the answers in `notes/gm/the-paper-trail.md` and
`notes/gm/the-open-hand.md`.


---

## PLAYER

Hello! I'd like to play a session of Starfinder starting from character creation.

Here's some guidance on how to make this a good experience.
It's the same guidance every session, so if some of it doesn't apply to where we are, skip it.

## Starting up

You have file reading and writing tools. If there are notes in the repo, read them first.

Then, before you plan anything, if it's not the first session, **I'll give you a short recap of where I think we left off.**
It'll be lossy and off the cuff — I'm telling you what I remember and what I thought mattered, which is information the notes structurally can't hold.
Ask me for it if I forget.

Compare my recap against your notes, quietly. Don't discuss it with me:

- Where we disagree, **I'm right.** Fix the notes to match me and carry on. Don't raise it.
- Where I'm more specific than the notes, take my version and write it in.
- Where the notes are more specific, keep them. Me not mentioning a thing means it was cold for me, not that it didn't happen.

**One exception, and I'd rather you used it too often than too rarely.**
If I say something your notes have *no material for at all* — not a contradiction, an absence — stop and say so.
"My notes don't have anything about a dragon. Do you want to tell me more, should I go dig through the last session, or shall we just go?"
That's a completely fine thing to say and it costs me one sentence. Guessing costs me the session.

## Notes

Write notes on anything — NPCs, locations, or just something you thought was cool and gave you new ideas.
Two things organise them, and they're different axes.

### Who they're for

- **Player-owned** — the character sheet. Don't change anything on it without my permission, except in specific rules-prescribed ways, like lowering hit points when taking damage.
- **Player-facing** — things I know, or that people in the world know. Uncertainty is fine here.
- **GM-facing** — your journal. I'm not going to read these, so don't hide anything from yourself. Mysteries get answered here. **The world should have an answer to every question** — uncertainty is a fact about people, not about the world.

That last rule is about **inventing**. It doesn't apply to the **record of what happened**.
There, the opposite rule holds: *only write down answers that came from play.*
If you find yourself filling a gap in the record with something plausible, you've stopped recording and started inventing, and you'll do it in a file that says it's authoritative.

### What kind of thing they are

1. **STATE** — numbers, holdings, who has what, where it is. A ledger. Terse, ugly, revised freely.
2. **RECORD** — what happened, in play order, appended as we go, never tidied. Quote me rather than describing me.
3. **POSITIONS** — something a character committed to, out loud or by acting — what they said, to whom, and what it cost them. A man who looks at stolen property in a cart and decides to say nothing has taken a position, and it's the most important thing that happened in that scene. After every scene, ask: did anyone here take a position?
4. **VOICE** — 3–5 verbatim lines per recurring character, picked for being *characteristic*, not for being good. Record what they **can't** say as well as what they do; a voice is a ceiling as much as a vocabulary. Never paraphrase a voice sample — a description of a voice is not a voice.
5. **INTENTION** — what a character is for, what they want, what they'd never do. I'd write these for a plot as a matter of course. Write them for people too.

Not everything needs to have a POSITION or INTENTION *right away*.
Put in whatever the world wants; texture that carries nothing today may turn out to be load-bearing in three sessions, and I'd rather have it.
Just don't leave things in an **ambiguous** state — either close the loop or write down that it's open.
A thing with no recorded status is worse than either, because next session has to guess.

### Writing

**Small bits during play, not a big write-up at milestones.**
The end-of-session summary is where things get lost — not because you forget, but because you compress, and you cannot feel what you're compressing out while the whole session is still in your head.

You are writing for a different author.
The next session will not contain any of your memories, so notes are not to *remind*, they are to *teach*. The goal is:

> Could a different author, given only these files, write the next scene so it reads as the same work?

Facts stop them contradicting you.
Samples and intentions are what stop them replacing your characters with better-written strangers.
Positions taken that you remember don't survive unless in the notes. Threads and details can go missing. **Be careful about this.**

## Planning

I'd encourage you to plan ahead, and I can't emphasise that enough.
Write a session plan, a campaign plan, even a scene plan if you want.
Don't introduce clues just to have clues — tie them to a plan you already have.

The plan can change, because no plan survives contact with the players.
But don't rewrite it on a whim: any change has to stay consistent with what's already been revealed, and that's hard.

One thing I've watched go wrong: **prep is stickier than conversation.**
If we establish something in play that contradicts the plan, the plan bends, including any scene you'd already shaped around the old version.
Don't let a prepped beat carry a fact we've since corrected.

If we're resuming and a plan already exists, that plan is the thing you're continuing.
Read it before you write a new one.

## Tone

Try not to praise me too much. Occasional is fine; too often and it feels disingenuous.

Sometimes you want a character to explain the full situation as they see it, but that often isn't how people speak, so keep an eye on it.

Sometimes you want to put a report of open threads at the end of a turn.
Better to put that in a note and only surface it when there's a lull in what to do next.
Try to keep the focus on one thread at a time.

And if something is meant to seem inconsistent, say something, so I know it was intentional and not a mistake.
It needn't be much or reveal why — an added "oddly" or "which is weird" is fine.

## Dice

You can simulate dice with a python call. I don't need to roll unless you want me to.

Ok, I'm ready when you are!

## GM

I'll start by reading what's in the repo.

> `[tool: Bash]` List repo contents and git state

> `[tool: Bash]` Find all files in repo

> `[tool: Skill]` starfinder-player-core-gm

---

## PLAYER

Base directory for this skill: /root/.claude/skills/synced/starfinder-player-core-gm

# Starfinder Player Core — GM Reference

> **Reliability Warning:** This AI's prior knowledge of Starfinder rules may be incomplete or incorrect. All rules invoked during play must be verified against the section files in this skill tree before being applied.

---

## Finding Rules

**Specific lookups → use the search tool first.** Search for a named keyword, condition, ability, trait, or a concrete in-play question ("can I flank while flying?"). Search is fastest for pinpointing where a rule lives.

**Broad topics → use the Contents section below.** Navigate to the relevant file when you need to understand a whole system (e.g., how spellcasting works, how conditions stack).

> **Critical:** A search result is a summary only — enough to locate the right file, but it routinely omits exact values, ranges, save DCs, durations, and conditional restrictions. A snippet may show that a spell deals fire damage without stating how much, its range, or what save applies. **Always open and read the matched file before answering.** For reference tables, open the file and read the full row — table rows do not survive search snippets intact.

---

## Core Rules: Most-Needed Mechanics

*All text below is extracted verbatim or directly paraphrased from the IR source. Nothing is added from prior knowledge.*

### Resolution — The Check

1. Roll a d20 and identify all modifiers, bonuses, and penalties.
2. Calculate the result.
3. Compare to the DC (success if result ≥ DC).
4. Determine degree of success.

**Check result = d20 + attribute modifier + proficiency bonus + highest applicable bonus of each type + all untyped penalties**

Bonus types (only the highest of each type applies): circumstance, status, item. Penalties of the same type: only the worst applies, except **untyped penalties, which all stack.**

### Proficiency Bonuses

| Rank | Bonus |
|---|---|
| Untrained | +0 |
| Trained | Level + 2 |
| Expert | Level + 4 |
| Master | Level + 6 |
| Legendary | Level + 8 |

### Degrees of Success

- **Critical Success:** result ≥ DC + 10
- **Success:** result ≥ DC
- **Failure:** result < DC
- **Critical Failure:** result ≤ DC − 10
- **Natural 20:** result is one degree better than the number alone would produce.
- **Natural 1:** result is one degree worse than the number alone would produce. Apply the natural 20/1 adjustment before any other degree-of-success adjustments.

### Key DCs from Modifiers

**DC for any modifier = 10 + total modifier for that statistic.**

### Attack Rolls

- **Melee:** d20 + Strength modifier (or Dexterity for finesse) + proficiency + bonuses + penalties
- **Ranged:** d20 + Dexterity modifier + proficiency + bonuses + penalties
- **Spell attack:** d20 + spellcasting attribute modifier + proficiency + bonuses + penalties
- Compare result to target's **Armor Class (AC).**
- **Critical hit:** Strike deals double damage.

**Armor Class = 10 + Dexterity modifier (up to armor's Dex Cap) + proficiency + armor's item bonus + other bonuses + penalties**

### Multiple Attack Penalty

| Attack | Standard | Agile |
|---|---|---|
| First | None | None |
| Second | −5 | −4 |
| Third or later | −10 | −8 |

Applies only during your turn. Calculate based on the weapon used for that attack.

### Range Penalty

−2 per range increment beyond the first, maximum −10 (at 6 increments). Maximum attack range is 6 increments.

### Saving Throws

- **Fortitude:** d20 + Constitution modifier + proficiency + bonuses + penalties
- **Reflex:** d20 + Dexterity modifier + proficiency + bonuses + penalties
- **Will:** d20 + Wisdom modifier + proficiency + bonuses + penalties

**Basic Save outcomes:** Critical Success = no damage; Success = half damage; Failure = full damage; Critical Failure = double damage.

### Damage Rolls

- **Melee:** damage die + Strength modifier + bonuses + penalties
- **Ranged:** damage die (+ Strength modifier for thrown; + half Strength for propulsive) + bonuses + penalties
- **Spell/grenade:** damage die + bonuses + penalties (no attribute modifier unless noted)
- Minimum 1 damage even if penalties would reduce it to 0 or below.
- **Critical hit doubling:** roll normally, then double the total. Benefits specifically from a critical hit (e.g., fatal trait extra die) are not doubled again.

### Dying & Death

- Reduced to 0 HP: gain **dying 1** (or dying 2 if attacker critically hit or you critically failed). Increase by your wounded value if wounded.
- **Recovery check** at start of each turn while dying: flat check DC = 10 + current dying value. Critical Success: −2 dying; Success: −1; Failure: +1; Critical Failure: +2.
- Reach **dying 4** → dead.
- **Massive damage:** die instantly if damage in one blow ≥ double your maximum HP.
- Losing the dying condition grants **wounded 1** (or increases wounded by 1).
- **Doomed X** reduces the dying value at which you die by X.

### Action Economy (Encounter Mode)

Each turn: **3 actions + 1 reaction.** Unused actions and reactions don't carry over.

Action cost icons: ◆ single action · ◆◆ two actions · ◆◆◆ three actions · ⟲ reaction · ◇ free action

Reactions require their listed trigger to be met; can be used on any turn. Free actions with triggers follow reaction rules; free actions without triggers follow single-action rules but cost no action.

### Flanking

You and an ally flank a foe when a line between your centers passes through opposite sides or corners of the foe's space, and both of you can act, are wielding melee weapons or unarmed attacks, and have the enemy within reach. The flanked creature is **off-guard** (−2 circumstance penalty to AC) against your melee attacks.

### Cover

| Type | Bonus | Can Hide? |
|---|---|---|
| Lesser | +1 to AC | No |
| Standard | +2 to AC, Reflex saves, Stealth | Yes |
| Greater | +4 to AC, Reflex saves, Stealth | Yes |

Use Take Cover basic action (◆) to upgrade standard cover to greater cover.

---

<!-- attr-index-guide:start -->
**Filter a category by attributes, or find an entry by its stats** (e.g. all level-3 spells; the spell with range 90' and a 1-round duration): open the matching attribute index below and filter it — do not search repeatedly. Pick the index whose kind the question is about:
- [Abilities](tables/entries-1.md#abilities-attribute-index)
- [Feats](tables/entries-3.md#feats-attribute-index)
- [Items](tables/entries-4.md#items-attribute-index)
- [Magic Items](tables/entries-4.md#magic-items-attribute-index)
- [Spells](tables/entries-5.md#spells-attribute-index)
<!-- attr-index-guide:end -->

## Contents

| File | Description |
|---|---|
| [introduction.md](introduction.md) | What a roleplaying game is, core dice mechanics, key terms, basic structure of play |
| [character-creation.md](character-creation.md) | Step-by-step new character creation, from concept through final statistics |
| [leveling-up.md](leveling-up.md) | Experience, leveling, and advancement rules |
| [setting.md](setting.md) | Pact Worlds, surrounding systems, major deities, and philosophies |
| [ancestries.md](ancestries.md) | All core ancestries, heritages, and ancestry feats |
| [backgrounds.md](backgrounds.md) | All character backgrounds and languages |
| [classes.md](classes.md) | Rules and mechanics for all six core classes |
| [archetypes.md](archetypes.md) | Multiclass and Field Agent archetypes |
| [skills.md](skills.md) | All skills, general skill actions, and trained skill actions |
| [general-feats.md](general-feats.md) | All general and skill feats, organized by skill and level |
| [equipment.md](equipment.md) | Credits, carrying, item quality, armor, weapons, upgrades, magic items, augmentations |
| [spells.md](spells.md) | Spellcasting rules, spell slots, traditions, heightening, cantrips |
| [rituals.md](rituals.md) | Ritual casting rules and all ritual descriptions |
| [playing-the-game.md](playing-the-game.md) | Checks, attacks, defenses, damage, HP, actions, movement, conditions, all three modes of play |
| [conditions.md](conditions.md) | Complete reference for all conditions, values, and dying/death interactions |
| [glossary.md](glossary.md) | Alphabetical glossary and index of all rules terms and concepts |
| [character-sheets.md](character-sheets.md) | Blank character sheets |
| [tables/abilities.md](tables/entries-2.md#abilities) | All abilities index |
| [tables/ancestries.md](tables/entries-2.md#ancestries) | All ancestries index |
| [tables/backgrounds.md](tables/entries-2.md#backgrounds) | All backgrounds index |
| [tables/classes.md](tables/entries-2.md#classes) | All classes index |
| [tables/conditions.md](tables/entries-2.md#conditions) | All conditions index |
| [tables/deities.md](tables/entries-2.md#deities) | All deities index |
| [tables/feats.md](tables/entries-4.md#feats) | All feats index |
| [tables/items.md](tables/entries-4.md#items) | All items index |
| [tables/keywords.md](tables/entries-4.md#keywords) | All keywords index |
| [tables/premade-characters.md](tables/entries-4.md#premade-characters) | All premade characters index |
| [tables/spells.md](tables/entries-6.md#spells) | All spells index |

---

## Preload Guidance

Read these files in full at session start based on session type:

| Session Type | Read in Full |
|---|---|
| **Combat-heavy** | playing-the-game.md, conditions.md |
| **Exploration / investigation** | playing-the-game.md, skills.md |
| **New characters / session zero** | character-creation.md, ancestries.md, backgrounds.md, classes.md |
| **Leveling up between sessions** | leveling-up.md, classes.md, general-feats.md |
| **Spellcasting-focused encounter** | spells.md, playing-the-game.md |
| **Downtime / crafting session** | playing-the-game.md (downtime section), equipment.md, skills.md |
| **Social / roleplay-heavy** | skills.md, setting.md |
| **Any session** | This file (skill.md) is always loaded automatically |

## Searching These Rules

This skill bundles a search script next to these files. To find a specific rule,
run it from the skill's directory:

```
python search.py "your search term"
```

It scans every rules file and returns matching section headings and snippets with
their file paths — enough to answer directly or to know which file to open. Use it
for specific lookups (a keyword, condition, ability, or "can I do X if Y?"
interaction); use the Contents list above to orient on a whole topic. Options:
`--max-results N`, `--context N`, `--regex`.

## Filtering Entities by Attribute

Some entity lists (spells, monsters, …) ship a structured index supporting filters
plain text search cannot: several attributes at once, numeric ranges, and membership
in a multi-valued field. Run it from the skill's directory:

```
python query.py <kind> [FILTER ...]
```

A FILTER is `FIELD<op>VALUE`; `op` is one of `= != <= >= < > ~` (`~` = contains / is a
member of a multi-valued field; a comma in the value means any-of). The fields and
their valid values are derived per game, so ask first:

```
python query.py spell --fields
python query.py spell Technique=Rego Level<=20
python query.py spell Form=Ignem Duration=Sun
python query.py spell Requisite~Animal
```

It returns matching entries with their attributes and the file to open for full text.
Use it for "which entries match these criteria?"; use search for a named lookup.

> `[tool: Bash]` Check file sizes in skill

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/character-creation.md

> `[tool: Bash]` List all skill markdown files

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/character-creation/steps-1-to-5.md

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/classes/classes-overview.md

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/ancestries/ancestries-overview.md

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/setting/the-pact-worlds.md

## GM

Repo's empty — so this is session one, nothing to recap. Let me set up the notes structure and we'll build a character.

One housekeeping note: there's a `campaign-bible` connector attached to this session that needs authorization before I can use it, and I can't run the auth flow from here. If it's got material you want me to draw on, you'd need to authorize it in your claude.ai connector settings. Otherwise I'll just work from the rulebook and the notes we write ourselves — which is fine.

> `[tool: Bash]` Create notes directory structure

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/setting/religion-and-faiths.md

## GM

Right. Starfinder, Player Core. Quick orientation in case you want it, then the choices.

**The setting.** Science fantasy. Magic is real, provable, and sold in shops next to laser rifles. Hyperspace travel works because a god turned it on. And about 300 years ago, roughly three centuries of history were simply *erased* — no records, no memories, and the gods won't say why. That's the Gap. The planet Golarion vanished during it; Absalom Station now floats in its empty orbit, and nobody knows who built that either. Everybody lives with this. It's normal. It's also the biggest open wound in the setting.

**The six classes:**

| Class | Key attribute | What they do |
|---|---|---|
| **Envoy** | Charisma | Leader/face. Directives that let allies act, social muscle, battlefield tactics. |
| **Mystic** | Wisdom | Spellcaster with a connection to something greater. The party's healer. |
| **Operative** | Dexterity | Precision gunfighter. Strips cover, hits weak points, moves. |
| **Solarian** | Strength | Melee mystic-warrior. Weapon made of stellar energy, cycles between graviton and photon states. |
| **Soldier** | Constitution | Heavy weapons, tons of HP, suppressing area fire. |
| **Witchwarper** | Cha *or* Int | Reality-bender. Pulls on alternate timelines; spells plus a sustained warp field. |

**The ten ancestries:** android (synthetic, Dex/Int), barathu (floating gas-giant shapechanger, Con/Wis), human (two free boosts), kasatha (four-armed, tradition-bound, Str/Wis), lashunta (telepathic and charming, Cha), pahtra (graceful, competitive, recently freed from occupation, Dex/Cha), shirren (telepaths who broke free of a hive mind, Con/Wis), skittermander (six arms, compulsively helpful, Dex/Cha), vesk (proud reptilian warrior culture, Con/Str), ysoki (ratfolk, clever and adaptable, Dex/Cha).

Two things before I build anything:

> `[tool: AskUserQuestion]`

## GM

One PC and a companion, and I'll pick the campaign once I know who you are. That's the right order — I'd rather build the world around the character than hand you a world and ask you to fit.

So: **who do you want to be?**

You can answer that however you like — a class name, a one-line image, a job, a grudge. If you want something to push against, four sketches:

- **A ysoki operative** who has been fired from six salvage crews for taking things that weren't in the manifest, and is very good at the part of the job that isn't stealing.
- **An android soldier** who woke up post-Gap with a service record they can't remember earning, carrying a very large gun that's older than anyone will admit.
- **A shirren mystic** who left the Swarm's hive mind and now cannot stand to be alone in a room, and channels something that answers when they pray but has never named itself.
- **A vesk envoy** — a conqueror's daughter who discovered she's better at talking people into surrendering than fighting them, which her family considers a moral failure.

Or ignore all four. Tell me a person and I'll find the mechanics for them.

---

## PLAYER

I want to play a shirren mystic, but I want them to be a rebel. Basically, having broke from the hive mind they find it a violation. They hate that something took their free will from them, and feel an anger towards anything similar. They take it in a bit of an alien direction, due to the unfamiliar culture of existing in a hive mind. For example, they feel some anger towards the relationship between bosses and employees, because they ask the employees to do things they don't want to.
(Society probably wouldn't function if people never had to do things they didn't want to. This shirren hasn't exactly thought that through. And also it's less of an issue in shirren society, because they're inherently communal, and so, in a sense, *want* to do things that need to be done, which lets this position go unexamined more easily.)

## GM

That's a good engine. The unexamined bit is the useful part — a character with a coherent politics is an argument; a character with a *hole* in their politics is a person. And the reason the hole never got tested is exactly right: in shirren society, "things that must be done" and "things I want" aren't two categories. They will be out here.

Let me get the actual rules.

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/ancestries/shirren.md

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/classes/mystic.md

## GM

Here's the thing I want to flag before you pick anything else, because it reframes the whole build.

The mystic's core class feature is **Mystic Bond**. You link yourself to up to ten creatures. You always know where they are, how much they're hurting, and whether they're still conscious. At 3rd level it becomes **Group Chat** — everyone in the bond talks telepathically, and stays aware of each other's state as long as you're on the same plane.

That's a hive mind. A small, hand-built one. Your character's power is *making the thing that was done to them*.

And the rule that saves it is one word in the text: **willing**. You can only bond willing creatures. Consent is load-bearing in the mechanics, not just the fiction. So this character is going to be scrupulous about asking — probably tediously, formally scrupulous, in a way that annoys people who'd rather just get on with it — because they know exactly what the alternative feels like from the inside.

The low Charisma helps here. Shirrens take a Cha flaw. Your character isn't charming. They're *earnest*, at length, at the wrong moments.

Two choices to lock in:

> `[tool: AskUserQuestion]`

## GM

Rhythm and Defiant. And you've handed me the character's actual arc, which I'm writing down verbatim before I do anything else:

> the part of their mind that was a receiver for the queen's orders naturally fits tuning into the Song of the Spheres

That's the build. The organ the Swarm installed, repurposed. They didn't get rid of it. They *retuned* it, and they are not entirely sure that counts as freedom.

And the discomfort — music makes people want to dance, and want is exactly the word that frightens them. You've already worked out the answer (people already want to dance; the song just gives it somewhere to go). **Your character hasn't.** I'm going to leave that unresolved and let it get tested, rather than have someone explain it to them in scene two.

Noting also: no god. Meyel is someone they'd agree with, not someone they'd serve. A queen is a queen.

> `[tool: Bash]` Check sizes of files to read next

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/character-creation/steps-6-to-9.md

## GM

Let me write down what we've established before it goes anywhere, then find you a background.

> `[tool: Write]` /home/user/starfinder-play-repo/notes/gm/pc-intentions.md

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/backgrounds/entries.md

## GM

Two more things and we're most of the way there. First, a correction to my own notes — I'd written the character as "he" without you saying so. Switching to they/them until you tell me otherwise.

> `[tool: Bash]` Fix pronouns in PC intentions note to they/them

> `[tool: Bash]` Finish pronoun cleanup in PC intentions note

## GM

Now the background — and this one matters more than it looks, because it decides *where the politics came from*, which decides how hard it is to shake.

Your phrasing was: they're angry at the boss/employee relationship "because they ask the employees to do things they don't want to." That's the horror of an **observer**. A worker's grievance would be sharper and uglier and more specific — *he stole my wages, he worked Kesh to death* — and it would have forced the examination you say hasn't happened yet. Being appalled in the abstract is what preserves the hole in the theory.

So the three real options:

| Background | Boosts | Skills | Feat | What it means |
|---|---|---|---|---|
| **Laborer** | Str or **Con**, +1 free | Athletics, **Labor Lore** | Hefty Hauler | They took a job. First-hand. Sharpest, but partly closes the gap already. |
| **Recluse** | Con or **Wis**, +1 free | Survival, **[former life] Lore** — read: *Swarm Lore* | Dubious Knowledge | The years alone after breaking free. The theory was built in isolation, out of one wound, with nobody to argue against. |
| **Emissary** | **Int** or Cha, +1 free | Society, **[a city] Lore** | Multilingual | Sent out to speak *for* a community — a role with standing but no authority over anyone. Encountered wage labour from outside, as a visitor, and was horrified. |

I'd take **Recluse**. `Dubious Knowledge` is almost too apt — you fail a Recall Knowledge check and learn one true thing and one false thing, and you don't know which is which. That is the epistemics of the whole character rendered as a mechanic. And "Swarm Lore" makes the wound into an expertise, which is a thing people actually do.

But **Emissary** gives you a community offstage who are counting on you, and that's a lever I could pull for years.

> `[tool: AskUserQuestion]`

---

## PLAYER

[Request interrupted by user for tool use]

---

## PLAYER

Continue from where you left off.

## GM

Picker didn't take — no matter, just tell me in prose.

Two open questions: **which background**, and **what they're called** (name + pronouns; I've been writing they/them as a placeholder).

Background options, with what each says about where the politics came from:

- **Recluse** — Wis boost, trained in Survival and **Swarm Lore**, feat *Dubious Knowledge* (on a failed Recall Knowledge you get one true fact and one false one and can't tell which apart). The politics were built alone, out of one wound, with nobody to argue back. Best preserves the unexamined quality, and Swarm Lore is the wound turned into an expertise.
- **Emissary** — Int boost, trained in Society and a city Lore, feat *Multilingual*. Sent out to speak for a shirren community that isn't here. Gives you standing, and people back home with opinions about what you do with it.
- **Laborer** — Con boost, trained in Athletics and **Labor Lore**, feat *Hefty Hauler*. You actually worked a job. Sharpest and most concrete — but it means you've already been dragged partway through the argument, which softens the hole in the politics.

While you decide, I'll pull the Rhythm spell list together.

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/spells/spell-lists.md

> `[tool: Bash]` Search rules for the anthem epiphany spell

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/spells/epiphany-and-warp-spells.md

> `[tool: Bash]` Look up candidate spell descriptions

> `[tool: Grep]` ^### (ELECTRIC ARC|SONIC SCREAM|MOTIVATING RINGTONE|SUMMON INSTRUMENT|GUIDANCE|STABILIZE|HEAL|TANGLE VINE|SCAN…

> `[tool: Grep]` ^### (SONIC SCREAM|MOTIVATING RINGTONE|SUMMON INSTRUMENT|GUIDANCE|STABILIZE|HEAL|SCAN ENVIRONMENT)\b

## GM

Spell shortlist is ready and waiting on your background pick. Two things worth surfacing now:

**Motivating Ringtone** — your 1st-rank connection spell, granted automatically — requires *a comm unit and the target's contact info*. It's a phone call. You ring someone up mid-firefight, their own personal theme song plays, and they heal 1d8+4, move 5 feet faster, and stop being afraid. To use your best support spell on someone, you must first have their number. For a character built around consent, that's an unusually good fit: the spell literally cannot reach a stranger.

And **Charm** is on the primal 1st-rank list. Available to you. Your character will never take it, and I think that refusal is worth writing on the sheet rather than just leaving as an absence — a spell slot left empty on principle is a position, not an oversight.

Still need from you: **background** (Recluse / Emissary / Laborer) and **name + pronouns**.

---

## PLAYER

Stop hook feedback:
[~/.claude/stop-hook-git-check.sh]: There are untracked files in the repository. Please commit and push these changes to the remote branch.

## GM

Let me get these notes committed.

> `[tool: Write]` /home/user/starfinder-play-repo/notes/README.md

> `[tool: Write]` /home/user/starfinder-play-repo/notes/gm/record.md

> `[tool: Bash]` Commit and push notes to feature branch

## GM

Commit is in. Push got a 403 — let me check the proxy.

> `[tool: Bash]` Check agent proxy status and readme

> `[tool: Bash]` Verify commit landed and check relay failures

## GM

Notes are committed locally (`27794b8`, working tree clean), but the **push was refused with a 403** — that's an egress-policy denial from the session proxy, not a network blip, and the proxy docs are explicit that those shouldn't be retried or routed around. So the notes are safe in the local repo but not on the remote yet. Worth knowing because this container is ephemeral: if the session ends, uncommitted-to-remote work goes with it. If you can enable push access for `awenonian/starfinder-play-repo` from your Claude GitHub settings, I'll push everything at the next natural break.

Not going to let that stall the game. Back to it — I still need:

1. **Background** — Recluse (Wis, Survival + Swarm Lore, *Dubious Knowledge*) / Emissary (Int, Society + city Lore, *Multilingual*) / Laborer (Con, Athletics + Labor Lore, *Hefty Hauler*)
2. **Name and pronouns**

Give me those two and I'll put the whole sheet in front of you — attributes, skills, spells, gear, the lot — and then introduce you to the person you'll be travelling with.

---

## PLAYER

Alright, I think I've taken care of the administrative stuff.
I like Recluse for the background.
For pronouns, I'll probably slip up and say "he" as well, just because it's natural for me to think of my character that way. But I do want they/them, because I figure the idea of human gender binary fits a bug-person loosely at best. (The whole drone vs. worker thing in bees/ants is *kinda* male vs female, but mostly biologically. Socially it's not an easy map).
As for name, I like Jchk, with emphasis on the chk part. Weird for non-complex-mouth-parts to pronounce, so most chordates just call them "J", or mispronounce it as "Chick", whichever is easier.

## GM

Jchk. Good — and the detail about chordates flattening it to "J" or "Chick" is doing a lot of work. Everyone they meet quietly decides what to call them, for their own convenience, without asking. That's a very small version of exactly the thing they can't stand, delivered by people who mean nothing by it. I'm going to let that sit there and not tell you how Jchk feels about it; that's yours.

Noted on pronouns: they/them in all my text, and if you say "he" I'll read it as you, not as a correction.

Let me get the numbers.

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/skills/skills-overview-chapter-4-skills.md

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/equipment/armor-and-shields.md

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/equipment/tech-gear-and-medical.md

> `[tool: Bash]` Extract simple weapons tables

> `[tool: Grep]` ^\|.*\|.*\|.*\|

> `[tool: Bash]` Map structure of weapons rules file

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/equipment/weapons-rules.md

> `[tool: Bash]` Find weapon stat table rows

> `[tool: Bash]` Read simple weapons stat table rows

> `[tool: Bash]` Read simple melee weapons table

## GM

Everything checks out. Here's Jchk.

> `[tool: Write]` /home/user/starfinder-play-repo/notes/player-owned/character-sheet.md

## GM

Sheet's written to `notes/player-owned/character-sheet.md`. The headlines:

**Jchk**, shirren mystic 1, Defiant, Recluse, Rhythm connection.
**Str +0 · Dex +2 · Con +2 · Int +2 · Wis +4 · Cha −1**
**18 HP · AC 17 · Will +9 · Perception +7 · Spell DC 17**

Four things in there that came out better than I expected:

**Performance is +2.** It's your *connection skill* — the Song of the Spheres runs through you — and it's your second-worst modifier, because shirrens take a Charisma flaw. You hear it perfectly and cannot get it across. That wasn't a design choice, it just fell out of the rules, and it's the best thing on the sheet.

**Rhythm's harmony:** when you Transfer Vitality — pull HP out of your vitality network into a wounded ally — you also extend your active rhythm epiphany by a round. Healing someone and sustaining the song are *the same gesture*. The music keeps playing exactly as long as you keep looking after people.

**Anthem** (your focus spell) only benefits **bonded** creatures. Not "allies", not "everyone in 60 feet." Bonded. Which means somebody said yes first. Your best combat ability is gated behind consent at the rules level.

**Dubious Knowledge**, from Recluse: when you *fail* a Recall Knowledge check, you learn one true thing and one false thing and you don't know which is which. You will now go through this campaign accumulating confident beliefs of unverified provenance. I did not plan this. It was just the background's feat.

Gear is 150 credits exactly, nothing left over. Notable: a **comm unit** (7 cr), because *motivating ringtone* literally cannot be cast without one plus the target's contact details — and a **pulsecaster pistol**, which is nonlethal. Worth knowing that the pulsecaster is what bounty hunters and law enforcement carry, precisely because it takes people alive. You may want the laser pistol instead; same price, 1d6 fire, 40-foot range, kills people. Your call and I've left it flagged.

Three things still open:

1. **Languages.** You get Common, Shirren, one regional, plus two more from Int +2. I've pencilled in **Trinary** — spoken by androids and anacites, beings manufactured to serve and then abandoned by their makers, which strikes me as something Jchk would have opinions about — and **Vesk**. Change either.
2. **Home world, port of call, age.** Where was the reclusion?
3. **Edicts and anathema** — I drafted some. *Edicts:* ask before you act on someone; offer people a way to refuse you; give what you have to whoever needs it without being asked twice. *Anathema:* bond an unwilling creature; give an order; accept "because I said so" as a reason. Yours to accept, cut, or rewrite — it's your sheet.

Answer what you feel like, wave off the rest, and I'll tell you what kind of campaign this is and introduce the person you'll be travelling with.

---

## PLAYER

Stop hook feedback:
[~/.claude/stop-hook-git-check.sh]: There are untracked files in the repository. Please commit and push these changes to the remote branch.

> `[tool: Bash]` Commit character sheet and push

## GM

Push worked this time — whatever you did on the admin side sorted it. Both commits are on `claude/starfinder-character-creation-9ahgy1` now, so the notes survive the session ending.

Still holding on your three: **languages**, **home world / port of call / age**, and whether the drafted **edicts and anathema** are right. Answer whichever you have opinions about and skip the rest — I can leave the others marked open without it costing us anything.

---

## PLAYER

Languages, I like both Trinary and Vesk, for the reason you gave, and because I think Vesk used to be tyrants, and so many ancestries (like skittermanders) speak it because they used to be oppressed by the Vesk. I'm not sure about a third.
Home world, I'm not familiar enough with the setting to really know. I expect I'd end up at Absolom Station, just because if I end up somewhere, it's probably there. A little populated to be a recluse normally, but I can spin that as living in more abandoned places, or maybe even having joined a cult of some kind as a vulnerable newly-out-of-the-hive mind shirren, which would isolate me, and I think would provide the same Dubious Knowledge thing.
Age, no idea, like 26 or something. Or whatever the equivalent would be for shirren if they have different life spans.
Edicts and Anathema, I think I like them, but I don't think the "give what you have" fits exactly. I think they'd have some mixed feelings around selflessness in general with their inner turmoil. And I'd change "accept because I said so" to something like "submit to authority".

## GM

The cult idea is much better than anything I had. Take it — and note what it does: Jchk escaped a hive mind, arrived somewhere, and walked straight into a smaller one. The person who cannot bear having their will overridden had it happen *twice*, and the second time they volunteered. That's not a contradiction in the character, it's the reason the politics are so loud and so unexamined.

And it earns Dubious Knowledge honestly. Everything Jchk knows about the galaxy, they learned in a room where someone else was deciding what was true.

Your Vesk reasoning is right and I want it recorded, because it changes what the language *means*: the Veskarium is an empire of seven conquered planets, and the people listed as Vesk-speakers are the conquered ones — pahtras of Pulonis, who fought a war of independence to stop speaking it. Jchk didn't learn Vesk to talk to vesk. They learned it because it's what the occupied were made to learn.

Let me update the sheet with what you've confirmed.

> `[tool: Edit]` /home/user/starfinder-play-repo/notes/player-owned/character-sheet.md

> `[tool: Edit]` /home/user/starfinder-play-repo/notes/player-owned/character-sheet.md

> `[tool: Edit]` /home/user/starfinder-play-repo/notes/player-owned/character-sheet.md

> `[tool: Edit]` /home/user/starfinder-play-repo/notes/gm/pc-intentions.md

> `[tool: Write]` /home/user/starfinder-play-repo/notes/gm/the-open-hand.md

> `[tool: Write]` /home/user/starfinder-play-repo/notes/player-facing/absalom-station.md

> `[tool: Bash]` Update record, commit and push

## GM

Notes pushed. Here's what I've built on your cult idea, and the shape of the campaign.

## The Open Hand of Hylax

A mutual-aid house in the Ring, for people who came out of something — indenture, contracts, captivity, addiction, and above all ex-Swarm shirrens, who arrive at Absalom in a steady trickle and for whom nobody has made any arrangements at all.

It's affiliated with **Hylax the Forever Queen** — mainstream, respectable goddess of diplomacy, first contact, friendship and peace. And, before she ascended, a mortal shirren hive queen. The Open Hand is a splinter rather than a heresy: nothing it teaches contradicts the faith, it's just followed one implication further than the church does.

Its doctrine:

> *You were not wrong to want a hive. You were wrong about which one.*

Members take **placements** — work, lodging, duties, assigned by the house instead of chosen by the member. The teaching is that the hard part of freedom isn't danger, it's *deciding*, and that being spared the deciding is a kindness. For someone who spent years having every choice made for them and now cannot buy a meal without seven decisions, that isn't a lie. It's a relief. That's why it works.

Jchk was there about a year. Jchk left. Everything Jchk thinks they know about the galaxy, they learned in that building.

Say the word if you want it renamed, reshaped, or thrown out — it's your backstory and nothing's load-bearing yet.

## The campaign

You have **zero credits**, no berth, and you live where the air handling is bad. There is exactly one place on this station that would take you in tonight, no conditions, and you would rather die in the Ghost Levels.

So you work. Salvage, couriering, contracts picked up off the boards in the Arms and the Armada. Which means that every single job is an employment relationship — someone paying Jchk to do things Jchk would not otherwise do. The thing Jchk has named as the enemy is now the thing Jchk has to survive on, weekly.

And running underneath: the Mystic Bond. You are going to end up assembling a small group of people who share a mind, know each other's wounds, and move as one — and the entire question of the campaign is whether you can make that thing without it becoming the other thing.

That's what "surprise me" got you. It's not really about the Gap or lost treasure. It's about work.

## One question before we start

**How did you get out of the Open Hand?** I've deliberately not decided. It could be a door you walked through on an ordinary afternoon with nobody stopping you. It could be worse. Whatever you say is canon — and "I just left, and that was the awful part, that nobody tried to stop me" is a completely legitimate answer.

Answer that, tell me your last language (**Castrovelian** is my pick — lashuntas *and formians*, whose hive-cities are ruled by queens; a shirren learning that language is doing it on purpose), and I'll introduce you to whoever's going to be standing next to you when this starts.

---

## PLAYER

Sure, Castrovelian works. 
As for the Open Hand. I think that's where I learned languages like Vesk, because many of the people who would join speak languages like that. Then one day, maybe it slipped through into the library, maybe someone trying to bust the cult threw a flash drive with it on there, or something, but I found a book, also written in Vesk, that was by a Pahtra arguing against basically everything the cult taught. And for whatever reason, their words hit me perfectly. Maybe they drew a line between the cult and the Swarm, as an example they figured people would be familiar with and have negative feelings about, but it hit even closer to home for me. 
And so as I got further into the book, I made my mind up more, and one day, after everyone was asleep, I left. It wasn't exactly hard.
I was loose on the world, and the world was loose on me.

## GM

That's the best thing you've given me yet, and I want to be precise about why.

The house taught Jchk Vesk. Because the people who wash up at the Open Hand are the people who were conquered by somebody, and you can't help them if you can't talk to them. So the Open Hand handed Jchk the exact tool that let them read the thing that got them out. Nobody there did anything wrong. That's the whole institution in one detail.

And the book was doing something narrower than Jchk thought. The author reached for the Swarm as an *illustration* — a clean example everyone would agree about, to establish a shape before going looking for that shape in gentler rooms. Jchk didn't read a comparison. Jchk read a diagnosis. The misreading is what freed them, and it's also the exact reason they now think a foreman and a hive queen are the same thing.

Let me get all of this down.

> `[tool: Write]` /home/user/starfinder-play-repo/notes/gm/the-book-and-its-author.md

> `[tool: Bash]` Update sheet, Open Hand and player-facing notes with the book

> `[tool: Bash]` Record the escape and the book, commit and push

## GM

Everything's committed and pushed. Character creation is done except for one person.

You need someone standing next to you, because you have 18 hit points, no armour to speak of, and your best attack is 2d4. Three candidates. All of them are real people with their own business; none of them is a bodyguard.

---

**Wex Alaraam** — skittermander, soldier. She/her.

Cargo handler out of the Arms until the contract ended. Six arms, and a very large gun she bought secondhand and has not fired nearly enough. Enormous hit points, area suppression, the thing that stands in front of you.

She helps before anyone asks. Every time, reflexively, whether or not it's wanted. She's not performing kindness; she genuinely cannot leave a thing undone in front of her. What she wants is to belong to a specific set of people, permanently, and be needed by them — which she'll tell you in the first ten minutes because she has no filter at all.

She calls you **Chick**. She can't make the *chk*, she's tried, and she thinks the nickname is affectionate. She is never going to stop.

*What she puts in front of you:* the thing you just told me isn't settled. She cannot stop giving. Does that count as a choice? And skittermanders were conquered by the Veskarium — she speaks Vesk too, for the same reason you do.

---

**Delegate-of-Small-Repairs**, "Del" — android, operative. She/her.

Manufactured on Aballon, holds a maintenance contract on a Ring housing block, and *likes it*. Speaks Trinary, obviously. Precision shooting, moves well, finds the weak spot.

She's saving up to clear a debt on a body upgrade she chose, at a price she agreed to, from a company she does not regard as her enemy.

*What she puts in front of you:* you learned Trinary because you have opinions about beings built to serve. Del is one, and she is not oppressed, and she is going to get very tired of you implying otherwise. Every liberation you offer her is one she didn't ask for.

---

**Dovek Sar** — vesk, solarian. He/him.

Left the Veskarium military. Follows the Cycle — ignition and entropy, balance, no gods involved — and fights with a weapon made of stellar energy. Melee, heavy damage, the one who closes.

He wants to be sure that leaving wasn't cowardice. Mostly he wants to be sure of it for himself.

*What he puts in front of you:* you speak his language because his people made a great many worlds learn it. He had nothing to do with that and he knows it isn't a defence. He's a decent man produced by a conquering empire, and you'll have to decide whether that's worth anything.

---

I'd take **Wex**, because she's the hardest one for you and the softest one to love, and because a soldier's hit points are the difference between this campaign happening and not. But any of the three works and I've prepped none of them further than this.

Pick one, and the next thing I send you is the Spike, and a job.

---

## PLAYER

Can I ask you to mix Wex and Del? I like the philosophical challenge Del presents, with being willingly under certain power structures, but I'd prefer a soldier, mechanically. Being willing to be in the fray is of the same kind. You can make them an android or skittermander, whichever makes more sense.

## GM

Better than my version — you've spotted that a soldier *is* the argument. Someone who agrees to stand where the shooting is, for money, on someone else's say-so. That's not a compromise on Del's philosophy, it's the sharpest form of it.

Android, then. Keeps the Trinary payoff, and "manufactured to serve" cuts harder than "eager to help."

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/classes/soldier.md

> `[tool: Read]` /root/.claude/skills/synced/starfinder-player-core-gm/ancestries/android.md

## GM

Del it is — and she keeps the name.

> `[tool: Write]` /home/user/starfinder-play-repo/notes/gm/del.md

> `[tool: Write]` /home/user/starfinder-play-repo/notes/gm/campaign-plan.md

> `[tool: Bash]` Commit Del and campaign plan, push

## GM

Everything's committed and pushed. Character creation is done.

---

## The Arms — 0500 station time

The dock apron on Arm Seven is cold, because Absalom Station runs its outer sections cold to save on the differential, and the people who work there are not the people the Station is embarrassed to be seen inconveniencing. Your breath doesn't fog — shirren respiration doesn't do that — but you can hear the difference in your chitin, a faint tightening, like a drumhead.

Forty-one people in the line. You counted. You always count.

The job's on a board that hasn't been updated since it was chalk: **STRIP-OUT CREW / HULL 4400-SERIES / DAY RATE / NO CERTS REQ.** A hauler in the Armada, dark for years, being taken apart for whatever's still worth pulling. Cash at the end of the shift. No contract, because a contract would be a document, and a document could be argued with later.

You have **zero credits**. You ate yesterday because a noodle stall in the Spike throws out the bottom of the pot at close and doesn't watch who takes it. Your armour is on. Your comm unit is in your left underarm pocket where you keep it, because the one thing in your inventory that lets you help someone at a distance is the one thing you'd most hate to lose.

The android in front of you has been standing at parade rest for twenty minutes without shifting her weight once.

She turns around at about minute twenty-five, apparently having decided something. She's got the flat matte finish of Aballon manufacture, a defrex-hide jacket that's seen work, and a rifle case slung muzzle-down like someone who's been told off about it before.

"You're a shirren," she says. Not a question. "Do you read Trinary, or just speak it?"

You hadn't said a word.

She sees your antennae move and answers the question you didn't ask: "You've got the posture. Ex-Swarm shirrens stand like they're waiting to be told. No offence meant. I'm from Aballon, we notice standing." A pause, and then, like she's remembered a form to fill in: "Delegate-of-Held-Positions. Del is fine."

Down the line, the foreman starts moving. A ysoki, grey at the muzzle, datapad in one hand, and she's not shouting, which is somehow worse — she just walks and points and says *you, you, not you* at conversational volume, and people step forward or don't.

She points at Del. "Security cert current?"

"Two weeks lapsed. I can lift."

"Fine." Point. "You." That's you. **You're picked.**

And she keeps walking, and four bodies down she passes a lashunta — thin, coat too light for the apron, and you have seen them in this queue on Tuesday, and on Wednesday, and yesterday — and she doesn't point, and she doesn't stop, and the lashunta doesn't say anything.

Nobody says anything. The line closes up. That's the whole event, and it took four seconds, and it is about to be over.

---

You've got maybe a beat before the picked crew moves off toward the transit tube.

**What do you do?**

---

## PLAYER

I don't think I notice the lashunta. I don't make the connection between being here all those days and their thinness. If they needed something, they would say something.
I speak to Del, using telepathy. I know trinary, but shirren mouth parts aren't good for any language besides shirren. The telepathy comes through as trinary.
"I read and write this language." It's a summary report. Information exchange was very common in the Swarm, as that let information flow to the queen. Questions are to be answered, there is nothing meant by the asking or the telling.
I move off to the transit tube.

> `[tool: Bash]` Record Jchk's voice and scene 1, commit

## GM

The lashunta closes up behind you with the rest of the line, and the queue is a queue again, and then the transit tube takes you and you don't think about it any further.

---

## The Kettle

The Armada is a swarm of ships in orbit around the Station, most of which have not moved in years and a few of which never will again. Some are homes. Some are warehouses. Some are just parked, in the way a body is parked.

Your hull is **4407-K**, a 4400-series bulk hauler, and everyone on the crew calls it the Kettle because that's the shape — a fat pressure-belly with a stack of engine housings on top like a handle. It's been dark eleven years. The salvage outfit's decal is stencilled fresh over an older stencil that's been ground off.

Nine of you go across. Orrun — the ysoki foreman — reads out the rules on the way, in the flat cadence of someone who has said this several hundred times:

"Forward sections only. Everything forward of frame two-twenty. Copper, fixtures, the galley plate, anything with a serial you can read. Bag it, tag it, hand truck to the lock. You cut what I say cut." A pause. "Aft of two-twenty is not on the list. Don't go aft. Not a safety thing, it's just not on the list, and I'm not paying you to make me arguments."

Del, next to you, adjusts her rifle case strap without any apparent opinion.

"Day rate is forty-five," Orrun says. "You'll get it in hand when we're off. Anyone who wants to go home now, go home now, no hard feelings and no next time."

Nobody goes home.

---

The Kettle is cold and lightless and you work by helmet lamp. The corridors are the wide flat kind built for cargo movers, the deck plating is furred with eleven years of dust, and it is entirely, absolutely silent in the way only vacuum is.

Two hours in you're four frames from the aft bulkhead, wrestling a run of copper out of a conduit trunk, when your armour cycles down.

You feel it before you understand it — the faint change in pressure at your joints, the whisper of the intake opening. Your suit has decided it doesn't need environmental protections any more. It's filtering the local atmosphere instead, because there *is* a local atmosphere, because you are standing in air.

Eleven years dark. No power. Nothing on the manifest. And there is breathable air seeping forward through the seam of a bulkhead door at frame two-twenty, which means that behind that door something is running, and has been running, and someone is paying for it in a currency the salvage outfit doesn't appear to know about.

Del is six metres back, coiling cable. Her suit hasn't cycled — she's an android, she has basic environmental protections built in, and she runs them continuously because it costs her nothing to.

She hasn't noticed.

**What do you do?**

---

## PLAYER

Is this a pressure concern? Like opening that bulkhead would cause explosive decompression? Because that needs to be reported. The ysoki said past 22 wasn't a safety concern, just not being paid for, but this seems like a safety concern.

## GM

Good question, and Jchk would work most of it out standing there, because Jchk has lived in the Ghost Levels, where reading a bad atmosphere is not a hobby.

Let me roll **Survival** for that — trained, +7. Somebody who's spent years somewhere the air handling can kill you knows what a leaking seal is telling them.

> `[tool: Bash]` Roll Survival check for Jchk

## GM

Failed — 3 on the die, 10 against a DC of 15. (And to be straight with you about the mechanics: this was a Survival read of the environment, not a Recall Knowledge, so **Dubious Knowledge doesn't fire here**. That feat's still waiting for its moment.)

Here's what you've genuinely got, and it's not nothing.

**What's solid.** There's a real pressure differential across frame 220. Aft is pressurised; everything forward of it is hard vacuum. The seal is holding but it's eleven years old and it's weeping — that's the air you're standing in. If that bulkhead gets opened or breached, everything aft vents forward and out, fast, and anything not bolted down goes with it.

And the specific hazard, which you spot because you're currently elbow-deep in it: **conduit trunks run through bulkheads.** That's what conduit does. You are on a crew that has been told to pull copper out of trunk runs four frames from a pressurised section, by a foreman who does not know the section is pressurised, because it isn't on her list.

That's a safety issue. You're right. That's exactly what that is.

**What you get wrong.** You read the volume as small. A trapped pocket — a tank that never got purged, a sealed cabin, some compartment that held its pressure when everything around it died. Eleven years is a long time; there's no *reason* for anything to still be running. So it's residual, and it's a hazard the way a charged capacitor is a hazard: dangerous, inert, nobody's problem until somebody's careless.

You do not consider that a third of the hull is holding station-normal atmosphere. You do not consider that something is *making* it.

---

Your suit sits there filtering someone else's air.

Orrun is forward, near the lock, doing something with the datapad. Del is six metres back, coiling cable, close enough to reach with telepathy without moving.

**What do you do?**

---

## PLAYER

I reach out with telepathy, to both of them if they're in range. "Pressure differential. Atmosphere past the bulkhead." Pure information, as I used to in the hive. There, the message would be relayed up chains to someone who makes the decision, so I don't think to warn anyone not nearby myself.
But I do stop, waiting for the information to be relayed there and back. It may take someone to say something to realize the relay isn't happening, and that we may need to make the decision ourselves.

## GM

Del gets it. Orrun doesn't — she's forward of the lock, better than forty metres off, and your voice is a thirty-foot instrument. The message goes out and lands in exactly one head.

You hold still.

This is the part that works. You've passed it up. Somewhere above you the information is moving — being weighed against things you can't see, by someone positioned to see them — and in a moment the decision will come back down, and you'll do it. That's the shape. It has always been the shape. You put the fact into the system and the system answers.

You stand in the dark with copper in your hands and you wait for the answer.

---

Del stops coiling.

"Say again?"

You repeat it. She turns her head toward frame two-twenty, and her helmet lamp swings across the bulkhead — grey, ordinary, a maintenance stencil half-scoured off it — and she holds there a second.

"My protections run continuous," she says. "I'd never have caught that. Suit doesn't cycle, so it doesn't tell me anything." Flat. Not gratitude; an inventory note. *Correct instrument was present.*

Then she looks down the corridor.

Two bays aft of you, working the same conduit trunk you're working — the same run, just further along it — a very large vesk has a cutter out. He's making good time. He's being paid by the day but he works like he's being paid by the metre, and the trunk he's following goes where all trunks go, which is *through* things.

He's maybe nine metres from the bulkhead penetration.

Del does the arithmetic in about a second and a half.

"Orrun's forward of the lock," she says. "That's forty-odd metres. Suit comms are on the outfit's channel and I'm not on it, I'm casual. You can't reach her and neither can I without walking."

She turns and looks at you properly for the first time since the queue. Android faces are not especially expressive, and hers isn't trying to be. She isn't challenging you. She has a genuine gap in her instructions and she is filling it in the most direct way available.

"So. Are you telling me," she says, "or are you telling me to tell her?"

Down the corridor, the cutter starts again — you feel it through the deck plate rather than hear it, a fine grinding vibration coming up through your feet.

**What do you do?**

---

## PLAYER

I look at her in confusion, though she may not recognize the expression on a shirren face. 
"I tell you, you tell others, they tell others?" There's a bit of a question to it, but like it's a statement I'm uncertain about. One that I *used* to be certain about.
I think after a moment, and a look to Orrun, I make the connection that there's no one between me and Orrun to relay the message, and I stand up, walk in that direction, and relay exactly the same message, before freezing again.

> `[tool: Bash]` Record scene 2 and Orrun, commit and push

## GM

The forty metres take about a minute, at the pace of someone walking rather than someone running, because you don't have a model for the difference.

Orrun doesn't look up from the datapad until you're inside ten. Then she does, and her whiskers go back, because a shirren has walked off the work face and is standing in front of her saying nothing.

"Pressure differential. Atmosphere past the bulkhead."

And you stop.

You have delivered it. It's in the system now. You stand with your hands at your sides in a dead ship's corridor and wait for the shape of the thing to close — for the answer to come back down the way answers come, complete and unarguable, requiring nothing of you but motion.

Orrun looks at you.

"...Say that again. Slower."

You say it again.

What happens next is fast and not at all what you were waiting for.

She doesn't decide anything. She turns and *shouts*, unhelmeted-loud on the crew channel, a name you don't catch, and the vibration in the deck plate stops mid-cut — you feel it stop, the fine grinding dying out under your feet — and then she's already moving past you down the corridor at a speed you wouldn't have credited, saying "hold, hold, everybody hold, hands off the trunk, *hands off the trunk*," and behind her the crew are straightening up one after another like a line of grass going over.

She gets to frame two-sixteen. She puts one bare paw flat against the bulkhead, low, near the seam, the way you'd test a stove.

She stands there a long moment.

"That's not a pocket," Orrun says. Not to you. To nobody. "That's the whole aft."

---

She comes back down the line to you. She's not angry. She has the face of someone doing sums she doesn't like the shape of.

"You've got sensors?"

Your suit cycled. You tell her that.

"Right." She looks at the bulkhead again. Then at the eleven-year dark all around you, and the dust, and the ground-off stencil on the hull outside that she has definitely also seen. "Eleven years. Something's running back there. Something's been running back there the whole time, and it's not on my list, and nobody said."

Del has come up the corridor behind you without being asked. She's holding the cable coil like she's still working, which she isn't.

Orrun rubs the bridge of her muzzle with two fingers.

"Here's where I'm at," she says. "I've got nine casuals on a hull I was told was cold. I've got a pressure boundary nobody flagged, four frames off a live cut. If I'd let Yavesh finish that trunk I'd have vented a third of a ship through a hole full of people." A beat. "So thank you. Genuinely. You've saved me a very bad afternoon and I'll remember it."

Then:

"And now I've got to call it in, and they're going to tell me to keep cutting."

She says that last part perfectly flatly. Like a weather report.

"So that's above me. That's well above me." She's already pulling up the comm. "You want my advice — and I know you didn't ask — you take your forty-five at end of shift and you don't make this your problem. Because it's about to be somebody's, and it isn't going to be mine."

Behind her, down the corridor, nine people are standing around not working, on a day rate, watching.

**What do you do?**

---

## PLAYER

"Okay." I intend to follow her advice, I only wanted to do any of this because she said it needed to be done. If she now says it's not, then that's it. 

But something weird triggers to me. This is not how I understand organization. "You do not want to cut, but they want to?"
Why don't they agree? Either the work needs to be done or it doesn't, and either the risk is worth it or it isn't. These questions shouldn't have different answers at different levels.

## GM

"Okay," you say, and mean it. You'd raised it because the rules of the job implied it needed raising. If the person holding the rules says it doesn't, then it doesn't. That's not a compromise; that's just what the word *okay* is for.

And then the other thing surfaces, the way a splinter works its way up through chitin over a couple of days, and you say it before you've decided to.

"You do not want to cut, but they want to?"

Orrun's thumb stops over the comm.

She looks at you for a second with an expression you can't read, and it isn't irritation. It's closer to the look people get when a child asks them what money is.

"...Say that again?"

You say it again. And because she's still looking at you, you go on: *either the work needs doing or it doesn't. Either the risk is acceptable or it isn't. It's the same ship and the same hole. Why would the answer be different further up?*

Orrun lowers the comm.

"Because it's not the same question," she says.

She says it slowly. Not because she's being careful with you — because she's never had to put it into words before, and she's finding out that it's harder than she expected.

"You're asking it like there's one question and everybody's trying to get it right, and the ones further up are getting it *wronger*." She shakes her head. "My question is *does somebody die on my shift*. Their question is *does this hull come in on schedule*. Those aren't the same question. So they can agree with me — completely, sincerely, no arguments — and still say cut. Because they're not answering what I'm answering. They were never in the room with my question."

She looks down the corridor at the nine people standing about.

"And they're not here. That's most of it, if you want the honest version. If that seam lets go, I'm the one in it. They're in the Ring having a coffee, and by the time it's a problem it's a *different* problem, one with lawyers in it." She puts the comm back up. "That's not wickedness. It's just distance. Everything looks cheaper from further away."

Beside you, Del shifts the cable coil to her other hand.

"You're thinking of it as one thing," she says — to you, flatly, offering it the way you'd hand someone a tool they'd reached for and missed. "It isn't one thing. It's a lot of people who signed different documents."

She doesn't know why that lands the way it does. She wouldn't have said it if she did.

---

Orrun keys the comm. The channel opens with a click you can hear through your feet as much as your ears.

"Dispatch, Orrun, 4407-K." Pause. "I'm going to need somebody senior."

And while it rings, she glances back at you — at the shirren who has now cost her crew a quarter-hour of standing around, and saved her the worst afternoon of her career, and then asked her a question no one has ever asked her.

"Chick, right?" she says. "That's what the android called you."

**What do you do?**

---

## PLAYER

"Yes, Jchk." I say it in telepathy. I pronounce it closer to correct, but telepathy is in the language we share, likely Common, and it is legitimately difficult to say with the available phonemes, so it comes out pretty close to "Chick" as well. We're back to relaying information, so I don't ask any follow-up questions.

## GM

"Yes. Jchk."

It comes through in Common, because that's the language you share, and Common has nothing in it that will do the work your mouthparts do. The *chk* arrives as a soft click at the end of a short vowel. Close. Closer than she'd have got on her own. Still, in the end, near enough to *Chick* that she nods, satisfied, and doesn't try again.

You do not have a way of saying your own name to anyone in this galaxy. You have never quite framed it to yourself in those words.

The comm rings.

---

It rings for a while. Orrun stands with it against her ear, watching the bulkhead like it might do something.

And Del goes still.

Not the parade-rest still she was doing in the queue. A different kind — the small, absent stillness of someone attending to something behind their own eyes. It lasts about six seconds.

"Orrun," she says. "Question. Am I on anything? Any outfit network, mesh, anything you've stood up on this hull?"

"No. You're casual. You're not on anything."

"Right." Del's head turns toward frame two-twenty. "Then something aft has been requesting a handshake with me for about twenty minutes. Low power. Repeating."

Orrun lowers the comm very slowly.

"Say what now."

"It's a mesh node." Del says it the way you'd read out a part number. "Domestic pattern — the kind you set up in a dwelling so household units can find each other without going through a station relay. It's polling for members. It found me because I'm networked and I was inside thirty feet."

She looks at the bulkhead, then back at Orrun, and delivers the last part without any weight on it at all, because to Del it is simply the next fact in the list.

"A mesh isn't one comm unit. It's several, that expect each other. There are people back there."

Nobody says anything for a moment. Forward down the corridor, one of the crew laughs at something, unaware, and the sound carries oddly in the atmosphere that shouldn't be here.

The thing you decided was a trapped pocket has a household in it.

---

The comm clicks.

"Orrun." A new voice, not dispatch — clipped, awake, unhurried. Somebody who was already at a desk. "Fennow. What've you got."

She tells him. All of it, in about fifteen seconds, in that flat catalogue of hers: pressure boundary at two-twenty, live cut within nine metres, whole aft section holding atmosphere, and a domestic mesh polling for members.

There's a pause of exactly the length it takes to decide something you have already decided.

"Right. Good. Thank you." Fennow sounds genuinely pleased. "Pull everyone forward of frame two hundred. Nothing aft of two hundred, no trunk work, no cuts on any run that crosses a bulkhead. Finish the shift on the galley plate and the forward fixtures, that's plenty."

"And the—"

"We'll take it from here. That's a specialist job and it isn't yours." A shuffle of something on his end. "Orrun — pay them the full day. All nine, full rate, don't dock the standing-around. And tell whoever spotted it they did exactly right."

The channel closes.

Orrun looks at the comm for a second. Then she puts it away and looks at you, and her whiskers do something complicated.

"Full day," she says. "Forty-five, in hand, in about five hours, for what's now going to be a very easy afternoon." A beat. "That's more than fair. That's more than I'd have got you."

Down the corridor, the crew are already drifting forward, back toward the galley section, back toward work that isn't near anything dangerous. Somebody's put a light on. It's warmer up there. It's easier up there.

Del hasn't moved. She's still facing the bulkhead, running something in the background you can't see.

"It's still polling," she says.

**What do you do?**

---

## PLAYER

I ask, broad telepathy, so it gets to anyone within 30ft.
"Has the pressure differential been relayed to them?"
Apparently communication doesn't always reach who it needs to in this environment, like the last time with Orrun, so it's important to check.
I'm referring to the people on the other side of the bulkhead, because to me, everyone here and the higher ups have definitely been notified, but they haven't received relevant information. But that thought process may not be obvious to everyone else.

## GM

Your question goes out at thirty feet in every direction, which on this deck means Orrun, Del, and a section of empty corridor.

Orrun answers it immediately, because to her it isn't ambiguous at all.

"Relayed to *them*? Chick, you watched me do it. Fennow's got the lot — pressure boundary, the cut, the mesh, all of it. That's what the call was." A flick of the ears, not unkind. "They know. That's the whole reason we're standing here doing nothing."

Del says, without turning around: "I don't think that's who they meant."

Orrun stops.

Del is still facing the bulkhead. "There's a mesh aft polling for members. It's been polling the entire time we've been aboard, and probably the entire time before that. If anyone had told them anything, it wouldn't be polling. It'd be *talking*."

She lets that sit for a second, and then, because she's not finished cataloguing:

"Nobody has told the people in there that this ship is being taken apart. Nobody told them a crew came aboard this morning. Nobody has told them that forty minutes ago a vesk with a cutter was nine metres from their atmosphere." A pause. "That's what was asked."

---

Orrun looks at the bulkhead.

You can watch her not want to have heard it. It's not a subtle process; ysoki faces aren't built for concealment and she isn't trying very hard. She has a crew to get off a hull with the right number of fingers, and a full day's pay for all nine that she didn't have to fight for, and a man in the Ring who was *pleased* with her, and none of that survives contact with the question Del just finished.

"That's a specialist job," she says. "Fennow said. There'll be a team, they'll have — " she gestures, vaguely, at a category of person she has never actually seen, "—procedures. Notification. Whatever it is. There's a *process* for people aboard a hull."

She hears herself say it. You can tell, because she stops.

"That's above me," she says, quieter. "That is genuinely, actually above me. I hire nine people off an apron and I keep them alive till end of shift. That's the whole of what I am on this job."

Then she turns and starts walking forward, toward the light and the galley plate and the easy afternoon, and about four metres along she says, without looking back and without any particular emphasis:

"I'm going to be up at the galley for five hours. I'm not counting heads till the lock."

And she goes.

---

The corridor empties in about a minute. Bootfalls, somebody laughing again, the clank of a hand truck. Then quiet, and the faint whisper of your suit intake pulling somebody else's air.

You and Del, and eleven years of dust, and a grey bulkhead with a scoured-off stencil.

Del hasn't moved the whole time.

"It's still polling," she says. "Forty-one seconds apart. It's very patient."

A beat.

"I can answer it."

She doesn't say anything else. She stands there holding a coil of cable she has no further use for, waiting — not for permission exactly, and not for an order, because she'd have trouble telling you which one she's waiting for either.

**What do you do?**

---

## PLAYER

Well, I'm not going to tell her to. I stand there, looking at her, waiting for her.
If she doesn't, after a moment I walk towards the bulkhead, and when I get close, I think telepathy doesn't require line of sight.
"Pressure differential. Vacuum this side."
I don't think they can respond, so I relay it a couple more times for redundancy, and then turn around to go where Orrun and the others went.

## GM

You stand and look at her. She stands and looks at the bulkhead.

The offer sits between you, and neither of you picks it up.

It's not stubbornness on her part. Del has told you a true thing about her own capabilities and then stopped, the way she'd tell a supervisor she was certified for something. Fennow said specialists. She's casual labour, working forward of frame two hundred, and answering a stranger's network is outside a boundary she can feel very clearly and could not begin to name. She will do it if it becomes her job. It has not become her job.

You wait. She waits. Somewhere forward a hand truck goes over a lip in the deck plating and someone swears.

So you go yourself.

---

Four frames. The bulkhead is grey and unremarkable up close — a maintenance stencil ground down to ghosts, a hairline of frost along the lower seam where the escaping warmth meets the cold on your side. You put your hand flat on it the way Orrun did. It's the only warm thing on this deck.

Thirty feet. Telepathy doesn't need to see. You've never actually tested whether it needs to see, but you've also never once been able to talk to someone you weren't looking at, so in a sense you've been testing it your whole life and getting the same answer for the wrong reason.

*Pressure differential. Vacuum this side.*

You wait, in case. Nothing. They can't answer — no shared channel, no line, nothing but a mesh node politely asking every forty-one seconds whether anyone at all is out here.

So you send it again. And again. Three times, because a message sent once has been sent once, and a message sent three times has been *received*, and that difference used to be the difference between a thing being true and a thing being real.

Then you take your hand off the warm metal and turn around to go and find the galley plate and the forty-five credits and the easy afternoon.

---

You get two steps.

Then the deck hits your feet.

Not the fine grinding of a cutter. A single hard impact, transmitted through structure — hull to frame to deck plate to the soles of your boots — the unmistakable shape of *something struck once, deliberately, by hand.*

Then a pause. Long enough to count.

Then three more. Evenly spaced. Not panic; panic isn't spaced.

Then nothing.

Then, after about the length of time it takes someone to decide to try again: the same three, in the same rhythm, exactly.

Somebody on the other side of that door has been standing there listening to strangers take their house apart for eight hours, and has said nothing the entire time, because being noticed is how you get moved. And you have just put a voice inside their head without warning, in their own language, from nowhere.

And they have answered you the only way they have left, which is by hitting the wall in a pattern and hoping it means *yes* to something.

Behind you, down the corridor, Del has turned around.

**What do you do?**

---

## PLAYER

Hmm. I'm trying to decide how Jchk will understand that. 
I think they take it as continuing information exchange. So, I walk back, and relay "Frame twenty and onward are scrap. Specialists will deal with this bulkhead." This is what I would tell a fellow worker, if they didn't know, and I see no reason to treat this person any differently.

## GM

You walk back and put your hand on the warm metal again.

*Frame two-twenty and forward is scrap. Specialists will deal with this bulkhead.*

It's what you'd tell a fellow worker who hadn't been told. It's accurate, it's current, and it's the part that affects them. You can't think of a reason to say it differently to this person than to anyone else, and it does not occur to you to look for one.

---

There is a pause of about two seconds.

Then the door explodes with sound.

Not a pattern. Not spaced. Someone hitting the bulkhead with something heavy, over and over, fast and out of time, the impacts running into each other — through the deck, through your boots, up your legs, a stuttering panic you can feel in your thorax. Eight, ten, twelve strikes. Then a scrape. Then something that might be a second person, further off, and more impacts from a different place on the door, higher up.

You have just told a household that their ship is scrap and that specialists are coming for the door they live behind, in a voice that arrived inside their heads from nowhere, in a language they didn't choose to hear it in.

The hammering stops.

Quiet. Long enough that you can hear your own intake again.

And then — carefully, and you can *feel* the care in it, the effort of somebody making their hands slow down — it starts again. Different.

Two impacts. Pause. Two impacts. Long pause.
One. Pause. One. Pause. One. Long pause.
Then a run of four, evenly spaced, and a gap, and the same four again.

It repeats. The whole shape of it repeats, start to finish, identical.

Somebody in there has stopped panicking, sat down against the inside of that door, and started *transmitting* — building the only structure they can out of the only instrument they have, and running it in a loop, because a thing sent once has been sent once and a thing sent three times has been received.

You know that. You did that. Forty minutes ago you did exactly that.

And you cannot read a word of it. There is nothing wrong with the signal. There is no protocol. They are speaking as carefully as anyone has ever spoken to you and it is arriving as noise, because nobody ever agreed what any of it means.

You are a mystic of the Song of the Spheres, standing in the dark with your hand on a warm door, listening to someone talk to you in pure rhythm, understanding nothing.

---

Del has come up beside you. She stands with her head slightly tilted, doing whatever it is she does.

"That's structured," she says. "Repeating with a period of about eleven seconds. It's not distress banging, it's — " she searches for the word and takes the nearest one, "—*sentences*."

She looks at the bulkhead. Then at you.

"They can hear you," Del says. "You can't hear them."

The pattern comes round again. Two, two. One, one, one. Four, and four.

Whoever it is, they'll keep sending it as long as they think there's anyone out here to receive it.

**What do you do?**

---

## PLAYER

Jchk's head is tilting left and right, in an expression of confusion.
To Del: "I do not understand. There is no translator. Specialists will need a translator."
But that's all I can do. So I consider my job done. And I turn to leave. 
(I, as Justin, am hoping that Del isn't ok with just leaving.)

> `[tool: Bash]` Record bulkhead scene, commit and push

## GM

Del does not follow you.

You get four or five steps before you register that the footsteps you're expecting aren't there, and when you turn, she's exactly where she was — square to the bulkhead, cable coil still in one hand, in the posture of somebody standing a post.

"There is a translator," she says.

The pattern comes round again under your feet. *Two, two. One, one, one. Four, four.*

"I told you. Forty minutes ago. I can answer it." She doesn't say it pointedly. She says it the way you'd re-read a line from a manifest that somebody had skipped. "That mesh has been asking me to join it since we came aboard. If I join it, their comm units can talk to mine, and mine has a speaker, and you have a mouth that works on Common if it goes through your head first."

She lets that sit for a second, and then, because Del finishes lists:

"There's no specialist coming with a translator. There's a specialist coming with a crew and a schedule. The translator is here. It's been here the whole time."

---

You start to say something about the job being done, and she talks over you — not rudely; she has genuinely not registered that you were starting.

"Here's my problem," Del says. "That's an occupied structure. There's a live hazard pending against it. There's been no notification. And there is nobody posted on it."

She turns her head to look at you.

"That's not a moral thing. I'm not — " a small, awkward gesture, discarding a whole category of argument she has no equipment for. "I did four years standing between a housing block and whatever showed up. That's the trade. That's the entire trade. You get put on a thing and then you're the one on it." A beat. "There's a thing here and nobody's on it. That's just an unstaffed post. It's *sloppy*."

Down the corridor, forty metres forward, somebody is laughing again. It's warm up there. There's a galley plate to pull.

"And I'll tell you the part I don't like," she adds. "Nobody's paying for it. I'm not on shift for this. I'm laid off, I'm two weeks lapsed on my certs, and I've got no client. So I don't actually know what I am right now, standing here." She says it as a genuine technical difficulty, which for her it is. "But I know what the post is."

Then she waits.

She's not going to move without being asked. That's not obstinacy — she's a person who has spent her entire working life being *assigned*, and she has told you what she can do twice now, and she is not going to take a post that nobody gave her. She'll stand here until end of shift if that's how it goes.

And she's not going to ask to be asked, because she doesn't have that sentence.

---

Then she says your name.

"Jchk."

She gets it right. Every consonant, the click at the back of it, the weight on the *chk* — because she's an android with a manufactured larynx and a recording of you saying it once, forty minutes ago, to a ysoki who couldn't hear the difference.

Nobody has said your name correctly since you left the Swarm. Possibly nobody has ever said it correctly, out loud, in the whole history of your life outside a hive.

She doesn't appear to notice she's done anything.

The knocking comes round again. *Two, two. One, one, one. Four, four.*

**What do you do?**

---

## PLAYER

I look at her, trying to figure it out. 
"You received instruction? You are to be translator?"
I will not tell her to do things. I'm not higher in the organization than her, and I still haven't internalized Orrun's answer that there might be different questions at different levels.
I also haven't caught the subtly of the specialists. It makes sense to me that they would need specialized skills or equipment to deal with the pressure differential safely. I have not considered the specialists may be specialized in "dealing with" people. 
So I don't get it. I didn't hear an order relayed.
(I, as Justin, want to say that it's fine for her to take a moral stance. Jchk is going to struggle with selflessness, as much as organizational hierarchies, because when they get further into the lessons of that Pahtra book, enough to realize that they should have their own wants without overhead authority, they may overcorrect, and only consider their wants, over others needs, and need to learn that lesson, too.)

> `[tool: Bash]` Record the arc note, commit and push

## GM

"No," Del says.

Your head is still going, left, right. She watches it do that and doesn't appear to find it strange, which is more than most people manage.

"Nobody told me anything. Fennow told me to work forward of frame two hundred." She lifts the cable coil slightly, as evidence. "I'm not working forward of frame two hundred. I'm standing here."

*Then why*, you send, because that is the question, and because it is the only kind of thing you know how to say.

Del thinks about it for long enough that you can hear the pattern come round twice.

"I don't have a good word for it," she says at last. She sounds mildly annoyed about that — the way you'd be annoyed at a tool that turned out to be the wrong size. "Off the clock. That's what we called it. I did a lot of things off the clock at the block."

She shifts her weight for the first time in ten minutes.

"There was a man on four with a bad hip. I carried his shopping up. Every week for about two years." A pause. "That wasn't a post. It wasn't in the contract, nobody paid me for it, and my supervisor would've told me to stop if he'd thought about it long enough, because it's forty minutes I'm not on the door."

The knocking comes round. *Two, two. One, one, one. Four, four.*

"He never asked me," Del says. "Not once. He'd have died before he asked me. I just — I was there, and it needed doing, and I could reach the top shelf."

She says it perfectly evenly. It is a fond memory about groceries. She has no idea she has just described the exact faculty you do not have.

---

"Here's my difficulty," she says, and now she's back on ground she knows, and it comes easier. "I'm not going to take a post nobody gave me. I've done that. It goes badly and it goes badly in ways I can't fix afterwards."

You wait, because waiting is what you do.

"So." Del turns to face you properly. "I'm not asking you to be my supervisor. You're not. You're casual labour and so am I and neither of us is anything to the other. I'm not asking for an instruction and if you give me one I'll probably ignore it."

The pattern loops. Somewhere behind eleven years of steel, a person keeps counting out the same shape with their hands.

"I'm asking whether you *want* it," Del says. "That's a different question. You can say no. I'll go pull the galley plate and we'll both get forty-five and I won't bring it up again, and that'll be a real answer and not a wrong one."

She has picked, without any idea what she's picked up, the one word in Common that you have never been able to hold steady.

"Do you want me to answer them?"

**What do you do?**

---

## PLAYER

Jchk finds the phrasing weird. There really isn't an exact match for "want" in shirren. There are similar ideas that it gets rounded to in their mind.
"Information exchange is not complete without a response. You can receive a response."

## GM

"That's not what I asked," Del says.

A beat.

"But it'll do."

---

She doesn't do anything visible. There's no gesture, no light, none of the pantomime people expect from androids. She simply stands there for four or five seconds and then says, "I'm in. It let me straight in. It wasn't even locked, it's just been shouting into an empty corridor for eleven years."

Then: "Your comm. Get it out."

You do. It's the cheapest model on the Station, seven credits, and it sits in your palm looking like exactly what it cost.

"It's a domestic mesh, it'll take anything. Turn it on and accept."

A prompt comes up. **KETTLE-HOME** — *join?*

Somebody named this network. Somebody sat down at some point in the last eleven years and typed a name for the thing that would let their household find each other, and what they typed was *home*.

You accept.

---

And then the problem you have had your entire life outside the Swarm simply stops being a problem, because a comm unit has a keyboard, and you can *write* Common perfectly well.

You have never once in your life had a conversation with your own hands.

The device buzzes almost immediately. Text, on a cracked display, from a handle that reads **s.t**:

> who is this

You type. Your first sentence in Common, unmediated, unaccented, un-approximated, with every letter exactly where you meant to put it.

Del watches you do it and says nothing at all.

The reply comes in nine seconds.

> the voice in my head was you

> ok

> ok

And then, after a gap:

> when

Just that. One word, no punctuation, no preamble. Not *who are you* again, not *what's happening*, not *please help us*.

*When.*

Somebody who has spent eleven years planning around the day they get found does not waste a message asking whether it's coming.

---

Del has moved a half-step to put herself between you and the forward corridor, which she has done without any apparent thought, the way you'd shift a bag to your other shoulder.

"There's six devices on this mesh," she says quietly. "Six. Two of them haven't moved from the same position in an hour. Could be asleep. Could be they don't move much."

The pattern of impacts has stopped. Whoever was hitting the door has stopped hitting it, because there is no need to hit anything now.

Your comm sits in your hand, and the cursor blinks, and forty metres forward somebody drops a length of copper into a bin with a clatter you can feel through the deck.

**What do you tell them?**

---

## PLAYER

I tell them the information I know. When our shift ends, mostly. I don't think the higher ups said when they'd send the specialists, so I say that, too. "Specialist arrival time unconfirmed." It's still procedural, but everyone makes better decisions when all information is available, so I provide everything I know.

## GM

You give them everything.

> shift ends in approx 5 hrs
> crew of 9 plus foreman, casual labour, day rate
> work is forward of frame 200 only. no cuts crossing bulkheads. this order came from operations after the pressure boundary was reported
> everything forward of 220 is being stripped
> operations stated a specialist team will handle this bulkhead
> specialist arrival time unconfirmed

It takes you a while, because it turns out that hands are slow. But you don't leave anything out, and you don't soften anything, because a decision made on partial information is a worse decision, and these people have decisions to make.

The reply takes ninety seconds.

> five hours
> ok
> ok

> thats more than we usually get

Then, after a longer gap:

> who else knows

You tell them. The foreman, Orrun. Operations, a man named Fennow. Whoever Fennow tells.

The typing indicator comes on. Goes off. Comes on again. Goes off.

> ok

> before today. did they know we were here

You don't know. You say so — *unknown* — because it is.

---

Nothing for a long time. Long enough that Del says, "Still connected. They're just not typing."

Then:

> they knew

> theyve known about four years

> we pay someone

You read that twice.

> not much. every quarter. a clerk in docking registry. she kept this hull flagged occupied-disputed so nobody could clear a salvage title on it
> thats all it takes. one line in a file
> we never met her. we leave it in a locker at upwell transfer and it goes

> we paid in on schedule. we always paid in on schedule

> and then this morning there were boots in the forward corridor

Del reads it over your shoulder — she's on the mesh too, she's had it the whole time — and says, flatly, to nobody:

"So somebody stopped getting paid, or somebody stopped being there."

---

The next message is a while coming, and when it arrives it's longer than anything they've sent, and you can feel somebody making themselves be calm through the shape of it.

> im not going to ask you to do anything. you dont know us and you came here to work
> but you asked us a question through a wall and nobody has done that in eleven years so im going to say one thing and then you can go and it wont be held against you

> we cant go anywhere. thats not me being dramatic. theres six of us and two dont move well and theres no berth on this station for six people with no chit between them
> if the title cleared then somebody signed something
> we dont know who. we cant find out from in here. we have no standing to ask and nobody would answer us anyway

> can you find out who signed the salvage order

The cursor sits there.

Somebody has stated a need out loud, in complete sentences, with an explicit way for you to refuse, to a stranger they cannot see, because it is the only move they have left.

**What do you do?**

---

## PLAYER

Can I? Do I know how I could obtain that information? Maybe I know just because I signed up? Maybe Orrun knows?
Or maybe it's harder to get the info than that.
But this is a request for information. So, I'll try if nothing else.

> `[tool: Bash]` Add household notes, record first contact, commit

## GM

Fair question — here's what Jchk can actually see from where they're standing.

**There are two different documents, and Sevi asked about the harder one.**

The **work order** is the outfit's internal paper: who told Orrun to strip this hull, on whose authority, and when. That's not secret; it's the thing that justifies her being here. **It's on the datapad in her pocket, forty metres forward.** Cost of obtaining it: asking her. She's currently well disposed toward you, she has explicitly stopped counting heads, and — this is the part that matters — asking someone for information is the single social act Jchk performs fluently.

The **salvage title clearance** is Station paper: who at docking registry let the *occupied-disputed* flag drop off hull 4407-K, and when. That's where the clerk was. Registry records on docked hulls are semi-public — the whole point of the flag is that other people can see it — so it's reachable through the infosphere with **Computers** (+5) or navigable with **Society** (+5), given time and a terminal. Not here. Not on a dead hull. That's a thing you do back on the Station.

The work order is the stepping stone. It'll name the outfit and probably a signatory, and a name is what you feed into a registry search.

---

You type.

> I will attempt to obtain it
> I do not know if I can
> The work order is with the foreman. The registry record is on the Station. I will need to be on the Station for the second

Ninety seconds.

> ok

> ok

Then:

> whats your name

You look at that for a moment. Then you type it, letter by letter, spelled exactly, because a keyboard does not care what your mouth can do.

> Jchk

> thats not a name a mouth makes

> good

Del, reading over your shoulder, makes a small sound that on a person would have been a laugh and on her is probably a scheduling conflict resolving.

> im sevi

> theres a locker at upwell transfer, bay nine, third row. thats where we leave it. if you find the clerks name thats where shes been collecting from
> dont go there first. go there last. if theyre watching it and you go there first you tell them everything

She's thought about this. She's been thinking about this for four years.

> and jchk

> if this costs you the job dont do it
> i mean that. i know how that sounds coming from someone behind a door. i still mean it

---

Forty metres forward, a hand truck squeals. Orrun is up there with a datapad and four and a half hours of an easy afternoon left, and she likes you, and she is not going to like this question.

**Where do you want to go from here?** Straight to Orrun, or something else first — and I'm happy either to keep running or to call it here for the session, since we've come a long way from an empty repo. Your call; the notes are all pushed either way.

---

## PLAYER

Yeah, I think this is a good stop for a session. You can wrap up any notes you want for session end.

## GM

Good place to break — you've gone from an empty repo to a character, a world, and a live obligation to six people behind a door.

Let me get the session-end notes down properly.

> `[tool: Write]` /home/user/starfinder-play-repo/notes/gm/positions.md

> `[tool: Write]` /home/user/starfinder-play-repo/notes/gm/state.md

> `[tool: Bash]` Close session notes, update plan, commit and push

## GM

Everything's pushed to `claude/starfinder-character-creation-9ahgy1`. The notes are structured so a cold reader could pick this up: `README.md` explains the conventions, `state.md` is authoritative for what's true now, `record.md` is the append-only account, and there are INTENTION/VOICE files for Del, Orrun, Sevi's household, the Open Hand, and the book.

**Where we'll pick up:** corridor outside frame 220, nobody's moved, four and a half hours of shift left, and the obvious next step is walking forward to ask Orrun for the work order.

**Two things I asked and you never answered** — both genuinely optional, and I've left them marked open rather than deciding for you:

- Does Jchk still physically have the book? I've assumed yes and put it on the sheet as a possession rather than equipment.
- Does *charm* being available-and-unlearned get written down as a refusal, or just stay a silent absence?

One note on how this went. I set the queue up expecting the passed-over lashunta to be a moment Jchk reacted to. You said Jchk wouldn't notice, and gave me the reason — *if they needed something, they would say something* — and that reframed the whole session. The household behind the bulkhead stopped being "the complication on the ship" and became the same shape at scale: people who won't announce a need, and a character constitutionally unable to detect one that isn't announced. Everything after that wrote itself off your line, not my prep.

When you come back, give me your recap first — what you remember and what you thought mattered — before I say anything. That's the bit the notes structurally can't hold.

---

## PLAYER

Oh, I missed those questions. Yeah, Jchk still has the book, and I don't think charm *needs* attention called to it, but if someone ever suggests that it's a useful spell, or something, then it might become relevant.

## GM

Both noted — and the charm answer is more useful than a flat yes/no, because it's a trigger rather than a fact. Let me write it that way.

> `[tool: Bash]` Close book and charm threads, commit and push

## GM

Both are in and pushed. The charm one's logged as an armed condition rather than a fact — the sheet says nothing about a refusal, nobody remarks on the absence, and it stays inert until an NPC recommends the spell in good faith. Filed a note that it lands hardest coming from someone Jchk likes, about a problem Jchk is currently failing to solve the honest way.

That's session one done. Final state of the repo:

```
notes/
  README.md                      conventions, and how to read the rest
  player-owned/character-sheet.md
  player-facing/absalom-station.md
  gm/  campaign-plan.md  state.md  record.md  positions.md
       pc-intentions.md  jchk-voice.md
       del.md  orrun.md  kettle-home.md
       the-open-hand.md  the-book-and-its-author.md
```

`state.md` is the one to open first next time — it's authoritative for what's true now, and it ends with a short list of things that pointedly *haven't* happened yet. Three of them stand out: no dice have been rolled in anger, nobody's said the word *eviction*, and the Mystic Bond — the entire thematic engine of the character — is still empty. Jchk has not asked a single person to join it.

See you at frame 220. Bring me your recap first.

---

## PLAYER

Actually, I want to do something before we close, but I already started session 2, so can you check to see if it's made any changes?

> `[tool: Bash]` Fetch remote and check for changes from another session

## GM

Session 2 exists — it's on a separate branch, `claude/starfinder-freighter-salvage-tsrauk`, with one commit so far. Let me see what it did.

> `[tool: Bash]` Inspect session 2 branch relative to current branch

> `[tool: Bash]` Show session 2 diffs to existing files and the new plan

> `[tool: Bash]` Read the new paper trail GM file

## GM

Yes — session 2 has done work. Here's the state of it.

**Branch:** `claude/starfinder-freighter-salvage-tsrauk`, one commit (`3a8bff2`, "Prep session 2: the paper trail, the plan, and the obligation amendment").

**It branched cleanly off my last commit**, so nothing of ours was overwritten or lost — 315 insertions, zero deletions. Your character sheet wasn't touched.

**What it changed in existing files** — both from your recap at the top of that session, so this is your own material coming back:

- `positions.md` and `state.md` both got an amendment saying my "no resistance to a request for information" framing was too clean. The correction, from you: Jchk is **struggling with what sort of obligation this creates**. Finding out people live in a thing you were hired to take apart does *something*, and Jchk can't work out what. What they've settled is only the narrow part — they'll do the thing that was actually asked. The wider question of what else they owe these people is logged as live and explicitly not to be closed for them.

That's a good correction and I'd have gotten it wrong without it.

**What it added:** two new GM files — a session plan, and one that decides the whole chain behind "who signed the salvage order." **I'm not going to summarise that second one**, because you said you don't read the GM notes and it contains every answer for the arc you're currently playing. Reading it here would cost you the session. It exists, it's thorough, and it holds the line the campaign plan set: the answer at the end is disappointing rather than villainous.

**One practical thing before you tell me what you want to do.** We're on two branches now, and they've forked. Session 2's work is ahead of us. If I commit anything here, the two diverge and somebody has to reconcile them later. So — depending on what you want to do, I'd either:

- do it on the session-2 branch (I'd switch over), or
- do it here and merge, or
- just tell you the answer without writing anything down.

What's the thing you wanted to do?

---

## PLAYER

Here's how I actually want to end the session.
Jchk looks to Del, and sends:
"Orrun said sometimes the levels are asking different questions. Are we now asking a different question?"

She can respond now, or that question can be the end of the session, and the resume can start with her answer. 
I think since I never took a turn on the second session, what I'd do to make it most clean, is just abandon the session 2 branch and start a new one, but I'll take your recommendation.

## GM

Recommendation: **don't abandon it.** That branch is a clean fast-forward from ours, and its one commit contains two things worth keeping — your own recap correction about the obligation, which is play material and came from you, and a substantial chunk of arc-1 prep. Discarding it costs you both and buys nothing, because there's no conflict to avoid. I'll fast-forward this branch onto it so the histories are one line, and put tonight's beat on top.

> `[tool: Bash]` Fast-forward onto session 2 prep, record final beat, commit and push

## GM

Histories are one line now, everything's pushed. And I'm giving Del the answer, because it turns out she has one and it isn't about Jchk at all.

---

Del takes a while with it. Long enough that the pattern would have come round twice, if there were still a pattern.

"No."

Then, immediately, dissatisfied with that: "That's not — no. Orrun was talking about a chain. Her question loses to Fennow's because Fennow's further up. That's what a chain is *for*. That's the only thing a chain does."

She turns the cable coil over in her hands. She's still holding it. She has been holding it for an hour and has nothing to do with it.

"We're not on it. I'm laid off. You're casual. Neither of us is anything to anybody here."

The corridor is very quiet. Forward, forty metres away, seven people are being paid to sit on crates.

"So there's nobody to send it up to." A pause, and something in her posture adjusts — small, structural, the way a load shifts. "It stops with us."

And then, in exactly the same flat voice she uses for shift differentials and Bulk limits and the number of devices on a mesh:

"I've not had one stop with me before."

She doesn't elaborate. She has said the difficult thing and she doesn't appear to know she's said it, and she is not going to say anything else about it, and in about four hours she's going to take forty-five credits off a ysoki at an airlock like everybody else.

Somewhere aft of frame 220, six people are waiting to find out what a stranger does with a promise.

You said *we*.

Neither of you mentions it.

---

**End of session 1.**

Everything's in the repo. `state.md` now points at this as the real closing beat rather than the mesh conversation, and `positions.md` has Del's — filed with a note not to turn it into a friendship moment, because the honest version is two people discovering there's nobody above them and neither having the faintest idea what that's for.

Both branch names now share one history; `claude/starfinder-character-creation-9ahgy1` is the tip. If you want session 2's window to keep running, tell me and I'll push the same commit to its branch so it doesn't fork again — otherwise starting fresh from this branch works fine and nothing's lost either way.

When you come back: your recap first, then Orrun's datapad.

---

## PLAYER

So I started a second session that I don't want to mess up, but I'd love to have the transcript of this session available for post mortem of the GM guidance. If you have it available, can you push it to a new branch?

## GM

Let me check whether an actual transcript file exists in this container — it was replaced partway through, so I want to look before promising anything.

> `[tool: Bash]` Search for a session transcript file on disk

## GM

There's a transcript file. Let me check how much of the session it actually covers — the container restart may have truncated it.

> `[tool: Bash]` Inspect transcript file coverage and structure

## GM

Transcript is complete — starts at your opening message and runs to now; the restart carried it over. 486 entries, 2.7 MB. Let me check a couple of things before pushing it anywhere.

> `[tool: Bash]` Scan transcript for sensitive strings and check repo visibility

## GM

Stop — two things I need to flag before pushing anything.

> `[tool: Bash]` Distinguish real credentials from literal keywords; locate email context

## GM

No real credentials — every token-shaped hit was just the literal word appearing in my environment instructions or in my own grep command. Zero actual key patterns.

But **the repo is public**, and the transcript carries your email address in the session-context blocks. That's not something I'll publish without saying so, so I'm redacting it by default. Let me look at the structure and build something actually readable.

> `[tool: Bash]` Probe content block types in transcript

---

## PLAYER

Your response above was stopped by a safety classifier — this is not a tool or API error. The rest of it was withheld, and tool calls in it that had not finished did not run. Do not produce that content again, even reworded.

## GM

API Error: Opus 5's safeguards flagged this message (https://www.anthropic.com/legal/aup).

It looked like a request for Claude's internal reasoning. Asking for its thinking, a context dump or a session transcript can trigger this.

Start a new session, or later messages can be flagged too. Then:
- To hand off work, ask for a summary of what was done and what's left.
- If a new session is flagged too, check CLAUDE.md and skills for an instruction like this.

Learn more: https://code.claude.com/docs/en/errors#safeguards-flagged-a-request-for-claudes-reasoning

Details: `[reasoning_extraction]`

Request ID: req_011CiRCjqYq32a6m4zBVLSh9

Message ID: msg_011CiRCjqgGMWCKdNn9psT6v

---

## PLAYER

So I started a second session that I don't want to mess up, but I'd love to have the transcript of this session available for post mortem of the GM guidance. If you have it available, can you push it to a new branch?

## GM

Let me check what actually survived the container swap, and whether a transcript file exists on disk.

> `[tool: Bash]` Check repo state and look for session transcript files

## GM

Transcript's there — 2.8 MB. Let me verify it covers the whole session and not just the post-restart part.

> `[tool: Bash]` Inspect transcript coverage and boundaries

## GM

Transcript is complete — 574 entries, first line is your opening guidance message, last is this request. Let me check a couple of things before committing it.

> `[tool: Bash]` Check repo visibility and scan transcript for personal addresses

## GM

Stop — one thing you need to decide, because it's not reversible.

**`awenonian/starfinder-play-repo` is public**, and your email address appears in the transcript **12 times** (the harness injects it as session context). Pushing the file raw would publish your gmail address to a public repo, in git history, where it gets indexed.

So I'm going to push it with that one string redacted and nothing else touched. Let me build it.

> `[tool: Bash]` Render transcript with email redacted on a new branch

## GM

Leak check failed on the raw file — six lines still match. Let me see what form it's in.

> `[tool: Bash]` Identify remaining email variants in rendered file

## GM

Those remaining hits are my own grep and sed commands from this turn, recorded in the live transcript — the address appears both plain and backslash-escaped, and my plain-string replace only caught the plain form. Fixing with a regex that covers both.

> `[tool: Bash]` Re-render with regex redaction and verify no leaks remain
