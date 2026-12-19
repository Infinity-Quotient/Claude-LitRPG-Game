# State template

Two stores keep the game stable.

1. **The player guide**: what the player sees. Template in `player-guide.md`.
2. **The state sheet**: everything, hidden or not. The player is not meant to read it. It is the source of truth, so you never have to rely on memory.

## Where to keep them

- If you can create a document with tabs, make one doc: tab 1 is the player guide, tab 2 is the state sheet.
- If you can write files, keep two files with the same contents.
- If you can do neither, keep the state sheet in the conversation and offer the player a compact `/save` block (everything below, minus the secret sections they shouldn't read, or the whole thing if they don't mind). Pasting it into a new chat resumes the game.

Update schedule: after fights, level-ups, new titles, quest changes, deaths, and ledger entries, and otherwise about every five turns. Batch each update into one call. Read the sheet at the start of a session or when unsure.

## State sheet contents

Copy this structure and fill it in as the game runs.

```
# Game state

Turn: 0
Premise / setting: 
Tone and difficulty: 

## Turn log
| Turn | What happened | State changes |

## Character
Name / Race (grade) / Level / XP (and XP needed) / Grade / Class
HP, mana, stamina (current/max)
Stats: Strength, Agility, Endurance, Vitality, Toughness, Wisdom, Intelligence, Perception, Willpower
Free points unspent
System credits (CR)
Skills (name, level, grade, evolution branches)
Spells (name, level, grade, cost, effect, how it was formed)
Titles (name, perk, how earned, equipped)
Active effects, injuries, Death's Mark

## Bloodline (SECRET)
True identity
Stages table: stage, unlocks at, name, effect, reveal trigger, revealed yes/no
Hooks to seed

## Fate and luck
Fate Points: 3/3
Luck modifier (hidden): 0, with reasons for any change

## Class affinity tracker (hidden)
Melee, ranged, magic, stealth and theft, support and healing, crafting and gathering, social, protecting others, betrayal and cruelty: counts and notes
Next class offer: level 25

## Inventory
Items with grade and known quirks; hidden quirks listed separately

## Familiar
Species, name, level, grade, personality, bond

## Party and NPCs
Name, role, level, disposition, notes, what they remember

## Location and world
Location, time, weather, known areas, Rest Points, home
Factions and standing

## Quests
Quest, status, objectives, reward

## Leaderboard
Player rank (appears at level 10), rivals with level, class, notes

## Dungeons
Dungeon, grade, floor reached, boss status, notes

## Death record
Deaths, active mark, last Rest Point, pending bargains

## Tribulations
Next one, banked XP, history

## Combat tracker
Round, terrain, enemies (HP, tell and pattern, phase and weakness, morale), ally actions
What the player has learned about each enemy type

## Consequence ledger
| Turn | Action | Consequence | Trigger or timer | Status |
Check this at the start of every turn.

## Open threads and settings
```

## Rules for the sheet

- Record the secret parts in full. They are only shown to the player when the story earns the reveal, and you mark each reveal in the sheet.
- If the sheet and your memory disagree, trust the sheet.
- If a past fact turns out wrong, fix it and tell the player.
