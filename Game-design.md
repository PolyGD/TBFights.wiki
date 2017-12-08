# Overview
> "My goal is to have an ongoing, persistent war with loads of battles." 
> -- valdisxp1

- The game consists of two parts: a realtime world map and a turnbased tactics battles on a 2D grid.
- It features persistent multiplayer: the world progresses even when the player is offline.
- Artstyle: 2D pixel art
- Science fiction/fantasy, distant future
- TODO the game needs a proper name ... this can wait

# Planets
- There are contested planets where you can build bases and attack them.
- Procedural generated map
- The base map is static
- It should look nice
- It should support interesting events: i.e. storms
- It should have regions like resources.
- Vision: 3 levels: black, explored, visible.
- Regions visible to all, because it is broadcasted.
- Intel can be traded.
## Safe haven
- There is a neutral (haven) planet where you can build one base and not get attacked by players (NoN-PvP).
- There are neutral mobs, that can be attacked
- Neutral cities - markets, taverns

# Maps
- Battle map
- Planetary map
- Starmap

# Races and factions
- Races = Factions
- Can recruit mercenaries from other races.
- All factions are descended of humans in some why.
  - Humans who lost humanity - bandits/pirates
  - Bio
  - Cyborgs
- Start with 3 factions.

# NPCs
- NPC armies can attack any bases even on neutral planet

# Player bases
- Bases exist within planets
- When a player joins the server he is assigned a random location to be his base.
- Player can control multiple bases, but only one on safe haven.
- Player bases can be attacked (raided). I.e. troupes destroyed, resources taken, industry undamaged.
- Bases on contested planets can be captured when all the opponent's army is destroyed.
- At the base player can create multiple armies to send out and attack.
- A single entity that has slots where you choose a building on 
- On a contested planet you can place outposts within base's the sphere of influence. Outpost can contain less building than an base.
## Moving base
- Any player can move base
- This takes time and reseurces
- Some buildings are immovable. They can be salvaged or left behind.
- If someone build a base with stuff left behind, then they gain access to it.
- Abandoned structures can be also salvaged
- Abandoned structures may decay and collapse if left unmaintained
- There will be events concerning abandoned buildings: like bandits taking them over, computers going haywire, mutant structures acting on their own.

# Research upgrades
- Tech trees are per base
- Tech tree lost when base is captured

# Battles

- There can be multiple battles happening at the same time.
- Battles should be relatively fast.
- Only the units send out can be used, no new units can be created inside the battle.
- Player can choose to have the battle resolved by AI.
- Sending an army across the map takes times. In order of minutes, hours or days for very large distances.
- TODO decide the when the battle starts.
- If the player takes too long, AI takes over.
- Player should be notified when a battle is available or when he gets attacked.
- If there is an option to retreat, it should have a penalty.
- There should be a reward for winning a battle
- There an option to retreat. Have to order to retreat first. Troupes leave the battle when they reach the side of the battlefield. TODO Details to be determined.
- Commander - a unit that gives bonuses to the army, but if it is lost, army retreats.
- TODO Terrain types. Features like high ground, cover, etc.

# Ideas/balance tools (Not to be implemented yet)
- Insurance for bases
- You have the ability to warp into another army after a delay, if it is in range. The opponent is notified when you try it, and has the ability to retreat.