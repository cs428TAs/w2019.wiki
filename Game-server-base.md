The idea is to create a scaffolding for anyone wanting to make games to run in a browser. The base would include a server to handle all interaction between clients, and classes handling common tasks found in games (loading all game assets, displaying to a screen, handling events, keeping track of players, keeping score, starting and ending a game, etc). Ideally, all anyone would have to do to create a game would be to download this base, inherit the parent game classes in their custom game, and away they go.

Hypothetically, this would be extendable so if someone created multiple games, the client could select a game listed in the server and play.

Proposed software to use:
- Node.js for the server
- socket.io for the client/server interaction
- React.js for client UI
- MySQL database
- Chai/Mocha for testing
- Pixi.js for HTML game engine

## Interested Individuals
1. Connor Grimm
2. Kylie Wolfe
3. Emmett Turley