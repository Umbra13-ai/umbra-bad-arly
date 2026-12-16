# Bad Arly

A BepInEx mod for Demeo: Arly, the crossbow sellsword, has turned. Once a game, **Corrupted Arly** and two corrupted Hunters lie in wait on an early dungeon floor and ambush the party. Arly fights with his own crossbow tricks, an elf's aimed shot and a bandit's light fingers, while his Hunters fight at his side.

Only the host needs the mod. Guests, including players on standalone Quest, join without installing anything.

> Problems and ideas are welcome as GitHub issues.

## Features

- **An ambush:** once a game, on the first or second dungeon floor (picked at random), Corrupted Arly and his Hunters lie in wait in a part of the floor nobody has reached. When the party gets there, all three spring out together.
- **His crew:** two corrupted Hunters, glowing like him, fight beside him with their arrows. Set `CrewSize` to 0 for Arly alone.
- **His shots:**
  - **Arbalestier Arrow:** his plain crossbow bolt, every turn.
  - **Arbalestier Barrage:** a volley of bolts (every 2 turns).
  - **Poisoned Tip:** a poisoning bolt (every 2 turns).
  - **Panic Powder Arrow:** a charged shot that panics its target (every 3 turns).
  - **Arrow Snipe:** the Elven Archer's long aimed shot (every 2 turns).
- **His tricks:**
  - **Bandage:** he patches his own wounds (every 3 turns).
  - **Steal Gold:** up close he robs a hero, like a bandit, then runs off into the fog with the gold. Kill him to get it back (every 3 turns).
  - A melee swing when every shot is waiting.
- **He never repeats himself:** no shot or trick is used twice in one turn, and the big ones wait their turns. Only his own use of them is limited; the abilities stay as they are for every other piece.
- **The look:** the red Corruption glow on Arly and his Hunters all the time, and a brief healing-aura flash each time he shoots. Both are visual only and change nothing in play.
- **Fair to a hired Arly:** a sellsword you hire is a separate piece and fights for you as normal.

## What guests see

Arly's model and his name, his crew (the Hunter's model and name), their glow and his flash, his shots and tricks (the game's own abilities, played on every machine), and his health through the game's own syncs.

## Requirements

- Demeo on PC with BepInEx 5. Tested with Demeo 1.42 (PC VR) and BepInEx 5.4.22.
- Works on its own, or alongside other mods such as HouseRules rulesets (including Demeo Revolutions, whose monster deck he joins).

## Installation

1. Install BepInEx 5 in your Demeo folder, as for other Demeo mods.
2. With Demeo closed, put `BadArly.dll` in `BepInEx\plugins`.

## Settings

Everything is in `BepInEx\config\umbra.badarly.cfg`, created on first launch:

- **General:** `Enabled`, the master switch.
- **Corrupted Arly:**
  - `Floors`: he comes once a game, on one of these floors picked at random each game (default `1, 2`; 1 is the first dungeon floor after the entrance)
  - `SpawnWhenSeen`: the ambush. He lies in wait in an unexplored part of his floor and springs out with his crew when the party reaches it (default on). Off: he goes into the monster deck instead (see `DrawnWithin`)
  - `DrawnWithin`: with `SpawnWhenSeen` off, he goes among the first this-many cards of that floor's monster deck, so the floor draws him (default 8)
  - `Health` 14, `Armor` 0, `Attack` 3, `CritDamage` 6, `Move` 5 (health at full strength; the game scales monsters by party size)
  - `Abilities`, `Behaviours`: his shots and tricks, and his AI, by the game's names
  - `Cooldowns`: his own cooldowns in his turns, `Ability: turns` (0 = none); anything not listed gets 1
- **Crew:**
  - `CrewSize`: Hunters at his side (default 2, 0 to 3)
  - `Health` 10, `Armor` 0, `Attack` 3, `CritDamage` 5, `Move` 4
  - `Abilities` (default `HunterArrow`, the Hunter's own arrow), `Behaviours`: by the game's names
  - `Corrupted`: the crew wears the Corruption glow too (default on)
- **Looks:**
  - `Corrupted`: the Corruption glow (default on)
  - `CastLook`: a look shown during each shot (default `BossHandHealState`, a healing-aura flash; not shown on the Mad Elven King's floor, where he reacts to it)
  - `ExtraLook`: a second always-on look (default none)

## How it works

When the game creates Arly on the monsters' team, the host gives him the corrupted setup: his shots and tricks, his stats and his AI. His piece already counts as a monster in every player's game, so the game's syncs read the same for guests. His cooldowns are kept on him alone, and his looks are status effects the game carries to guests. His crew are the game's Hunters, also a monster with an AI in every player's game, spawned beside him with the game's own "piece spawned" event, the way the game's summons reach every player.

## Logs

`BepInEx\LogOutput.log` in the Demeo folder records his setup, each floor he is added to, and each time he appears.

## Building

```powershell
dotnet build .\BadArly\BadArly.csproj -c Release -p:GameDir="<your Demeo folder>"
```

## Credits

- Made by Umbra (Umbra13-ai).
- Built on BepInEx and Harmony.
- Demeo is made by Resolution Games. This is an unofficial fan mod, not made or endorsed by Resolution Games.

## License

MIT License. See [LICENSE](LICENSE).
