# Changelog

## 0.5.0
- Arly is now an ambush: he lies in wait in an unexplored part of his floor and springs out with his two Hunters when the party reaches it (`SpawnWhenSeen`, on by default).
- Fixed: guests could see parts of a floor nobody had reached yet, because the game treats his crew as scouts that clear fog in guests' games. The ambush keeps them out of play until the party arrives.

## 0.4.0
- One Corrupted Arly encounter a game, on floor 1 or floor 2, picked at random each game (`Floors`). He is placed near the top of that floor's monster deck so he actually appears. Replaces `DeckCount` and `FromFloor`.

## 0.3.1
- Fixed: his crew never appeared. The game draws his crew with the Hunter's model, and the model check looked for a model under the crew's own name, so it always said "no model" and Arly came alone.
- The crew now wears the Corruption glow whenever the crew's own `Corrupted` setting is on, even if Arly's look is turned off.

## 0.3.0
- New: his crew. Two Hunters step out beside him on his first turn and fight with him, wearing the same Corruption glow. Crew size, stats and look are in the new Crew settings.

## 0.2.0
- New: Arrow Snipe (the Elven Archer's aimed shot), Bandage (he heals himself) and Steal Gold (he robs a hero and runs off into the fog with the gold; kill him to get it back), each with its own cooldown.

## 0.1.2
- His looks: the Corruption glow all the time, and a healing-aura flash during each shot.

## 0.1.0
- First release: Corrupted Arly joins the monster deck from the first dungeon floor, with his crossbow shots, his own cooldowns and the Corruption glow.
