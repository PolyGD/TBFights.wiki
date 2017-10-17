# Overview
> "My goal is to have an ongoing, persistent war with loads of battles." 
> -- valdisxp1

- The game consists of two parts: a realtime world map and a turnbased tactics battles on a 2d grid.
- It features persistent multiplayer: the world progresses even when the player is offline.
- Artstyle: 2D pixel art
- TODO the game needs a theme (medieval fantasy/high fantasy/sci-fi/post-apocalipse etc.)
- TODO the game needs a proper name

# Player bases

- When a player joins the server he is assigned a random location to be his base.
- TODO Can player control multiple bases?
- TODO Can player bases be attacked? Can they be captured? (Fortresses =?)
- At the base player can create multiple armies to send out and attack.

# Battles

- There can be multiple battles happening at the same time.
- Battles should be relatively fast.
- Only the units send out can be used, no new units can be created inside the battle.
- Player can choose to have the battle resolved by AI.
- Sending an army across the map takes times. In order of minutes, hours or days for very large distances.
- After the army has been sent out, at some point in time the battle is "certain". At this point nothing else can interfere with the battle and players can start taking actions. Note that this is **before** the battle actualy happens, i.e. takes effect.
- If the player takes too long, AI takes over.
- Player should be notified when a battle is available or when he gets attacked.
- If there is an option to retreat, it should have a penalty.
- TODO is there an option to retreat?
