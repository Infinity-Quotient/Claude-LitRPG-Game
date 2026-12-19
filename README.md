# LitRPG engine

A skill that turns Claude into the narrator and rules engine for a text LitRPG. It tracks your stats, your party, and your location, and it keeps the world honest: actions have consequences, and nothing gets quietly fixed in your favor.

## What you get

- **Grades F to S**, tied to your level, with no level cap
- **Nine stats** (Strength, Agility, Endurance, Vitality, Toughness, Wisdom, Intelligence, Perception, Willpower), with HP, mana, and stamina built from Vitality, Wisdom, and Endurance
- **Exponential XP**, where tougher enemies always pay more
- **Classes offered by what you actually do**, starting at level 25 and then every 100 levels, shown with full stats
- **A hidden bloodline** invented fresh for each game, revealed in pieces as the story earns it
- **Spells built from your actions**, titles with no cap, skill evolution, and an Identify skill that levels up
- **Tribulations** at each grade boundary, dungeons with phased bosses, loot with quirks, a familiar, and a leaderboard with rivals
- **No dice.** Outcomes follow your stats and the situation
- **Death with a cost**, Fate Points, and a hidden Luck stat
- **A consequence ledger** that logs lasting effects and applies delayed ones when they come due

## Install

1. Download `litrpg-engine.skill` from this repo.
2. Upload it as a skill in your Claude account's skill settings. Custom skills may depend on your plan, so check what your account supports.
3. Start a new chat and say something like "Let's play a LitRPG."

If you can't upload skills, the same files can be used another way: add the `litrpg-engine` folder's contents to a Project as knowledge, or paste `SKILL.md` and `references/rules.md` into the chat as instructions.

## Playing

On the first turn, Claude asks for a premise, a character name, and tone plus difficulty. Say "defaults" to skip. Then play by typing what your character does.

| Command | What it does |
|---|---|
| /status | Your character screen |
| /inventory | Items, credits, and gear |
| /map | Location, time, and known areas |
| /quests | Quests, the event log, or a recap |
| /ooc | Out-of-character notes and questions |

Anything else is a plain action.

## How it keeps track

The skill keeps a player guide and a hidden state sheet. If Claude can make a document with tabs, it creates one for your game. Otherwise it keeps the state in the chat and offers a `/save` block you can paste into a new chat to resume.

The state sheet includes the hidden parts, like your bloodline. It's meant for Claude, not for you. If you want to be surprised, don't open it.

## Files

- `litrpg-engine/SKILL.md`: how the engine runs a game
- `litrpg-engine/references/rules.md`: every mechanic and its default numbers
- `litrpg-engine/references/state-template.md`: the state sheet structure
- `litrpg-engine/references/player-guide.md`: the player-facing guide
- `litrpg-engine/references/bloodline-guide.md`: how to invent the sealed bloodline, with one example (spoiler: don't read it if you want your own game to surprise you)
- `litrpg-engine/references/writing.md`: prose rules so the narration doesn't sound like a chatbot

## Tuning

Every number is a default. Ask Claude to change the XP pace, regeneration, the death penalty, or anything else, and it will record the change.

## Credits

- The nine-stat system is borrowed from *The Primal Hunter* by Zogarth.
- The writing rules are based on Wikipedia's "Signs of AI writing" guide, maintained by WikiProject AI Cleanup.
- General conventions (grades, System notifications, classes, titles, tribulations) come from the wider LitRPG and progression fantasy genre.

## License

MIT. See `LICENSE`.
