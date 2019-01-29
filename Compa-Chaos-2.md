Two years ago for a gamejam, a friend and I made a 2D top-down game called [Compa Chaos](https://greenstack.itch.io/compa-chaos). In it, you play as a missionary whose companion despises you, so you have to move around to keep an eye on him while also getting in your contacts. Since we weren't able to implement everything in the 48 hours we had to work on it, Compa Chaos 2 will implement those new features, such as a time limit to get in your contacts, a thief that shows up under certain circumstances, more than one level, and others. Since we were able to get so much done for the original in 48 hours, I'm confident we'll be able to get a lot of this done, if not all of this, by the end of the semester.

Of course, we'd want to restart from scratch, since the original code is very messy and we haven't touched it for two years.

## Org Chart
![](https://drive.google.com/open?id=12skQScAvUODPR9foK0L5NkwFUFhpUNGD)


## Technology
[Löve2D](https://love2d.org/) - a Lua game framework (use version 11.2)  
[Tiled Map Editor](https://www.mapeditor.org) - A very useful program that will help us design, implement, and export levels to be used in-game.

## [Repository](https://github.com/greenstack/cc2)

## Key Features
Fog of War (hiding what can't be seen)

Companion 
 - Periodically runs to a location out of the player's line of sight
 - Can be "bribed" with ice cream (his favorite treat) to reset/lengthen his "escape timer"
 - Potentially afflicted with some kind of condition to modify behavior.

People on the street
 - Spawn at defined locations, despawn at the same places
 - Need a minimal amount of AI to control their movement from place to place
 - Need to be able to be contacted (should prioritize those who haven't been contacted)

Levels and varying conditions for those levels
 - Weather conditions (could affect both companion's and NPCs' behaviors/spawn rates/lifetime)
 - Amount of contacts required for the day
 - Amount of time available to complete the level
 - Loaded from some kind of encoding (probably another Lua file with a table containing the level data)
 - Info for collision detection (primarily for buildings and walls in the world)
 - Location(s) of the shop(s) in the level where the player can purchase ice cream for the companion

Game/Player Data
 - A stat that keeps track of how well you're keeping an eye on your companion (if it drops to zero, it's game over)
 - Which level the player is on
 - How much money the player has
 - A small inventory (primarily to check if the player has ice cream to give to the companion; could be extended to include missionary materials)

## Team Members
- Joseph Newman
- Derik Jensen
- Emmett Turley
- Jason McAllister
- David Owen
- Derek Mines
