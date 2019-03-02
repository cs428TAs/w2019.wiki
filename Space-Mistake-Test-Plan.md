# Test Plan

## Acceptance Testing
Since "Space Mistake" is a simple javascript platform game, only simple manual tests will be needed. The tests will determine if the functionality of the game is up to specification. As such, the best way to test the game is to play it. 

## Regression Testing
Additionally, when new features are added to the code base, features that previously passed tests should be re-tested to ensure that the code updates did not remove features from the game.

## Test Cases (based on specifications)
### March Demo Testing:

**PLAYER/AI:**

* Verify that the player can move left and right by pressing the left and right arrow keys.
* Verify that the player can jump by pressing the up arrow key, and that gravity causes the player to fall.
* Verify that the player can fire bullets by pressing the space bar.
* Verify that the player has multiple hit points
* Verify that the collisions of a player's bullets with an AI are detected, and that the AI is damaged as a result.
* Verify that the AI enemies have hit points
* Verify that at least one type of AI can autonomously fire projectiles towards the player.
* Verify that the collisions of an AI's projectiles with the player are detected, and that the player is damaged as a result.
* Verify that 3 types of AI enemies can cause damage to the player (their attack methods may vary)
* Verify that when a projectile is fired, and when it collides with a player or AI enemy, it makes a sound.

**LEVEL:**
* Verify that if the map is wider than the view port, the view port scrolls to reveal more of the level if the player is at the edge of the view port.
* Verify that platforms are visible and that the player can land on them by jumping.
* Verify that level objects are visible, including the level key and the level exit door
* Verify that the level ends when the player sequentially visits the location of the key, followed by the location of the exit door


### April Demo Testing

**MENU**
* Verify that a game menu screen pops up before a game level is started
* Verify that one of at least two difficulty levels can be chosen at the game menu screen
* Verify that after choosing a game difficulty, the game begins at the first level
* Verify that after the last game level is ended, the game returns to the menu loop

**OTHER**
* Verify that music plays when the game level begins, and continues to play throughout gameplay
* Verify that at least one extra level can be played through and beaten after the first
* Verify that at least one additional AI enemy exists, that can harm the player and be harmed by the player
* Verify that the difficulty level chosen either raises or lowers the AI's damage and hit points
* Verify that the player has sprites that display the character at rest, and in motion in response to pressing a motion key.
* Verify that power-up objects are visible on the map, and that after colliding with a power-up, one of the player's attributes is modified (speed, hit points, attack damage, etc.)