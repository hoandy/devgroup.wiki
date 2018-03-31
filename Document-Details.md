# Battleships
Src:
* DeploymentController – allows the user to change the position of the ship on the grid
* DiscoveryController – battle phase (selecting location; if it hits or not)
* EndingGameController – responsible for managing the interactions at the end of the game
* GameController – managing user input, and displaying current state of the game
* GameLogic – allows the game to be opened and closed
* GameResources – has the sfx, images, music and the other various resources
* GameState – used to control the actions and view displayed to the player
* HighScoreController – controls displaying and collecting high score data
* MenuController – handles the drawing and user interactions from the menu of the game. (play, settings, highscore, quit)
* UtilityFunctions – handles the number of utility methods for drawing and interacting with the mouse

Model:
* AI Hard Player: AI Hard Player is a type of player. This AI will know directions of
* ships
* when it has found 2 ship tiles and will try to destroy that ship. If that ship
* is not destroyed it will shoot the other way. Ship still not destroyed, then
* the AI knows it has hit multiple ships. Then will try to destroy all around tiles
* that have been hit.
* AI Medium Player: The AI Medium Player is a type of AI Player where it will try and
* destroy a ship if it has found a ship.
* AI Options: It gives AI different levels.
* AI Player: It carries the type of player.
* Attack result: It gives the result after a shot has been made.
* The Battle Ships Game: controls a big part of the game. It will add the two
* players
* to the game and make sure that both players ships are all deployed before starting
* the game. It also allows players to shoot and swap turns between player. It will
* also check if players are destroyed.
* Direction ship: The direction the ship can be oriented
* The I Sea Grid: defines the read only interface of a Grid. This allows each
* player to see and attack their opponents grid.
* Player: has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if
* all ships are deployed and if all ships are detroyed. A Player can also attach.
* ResultofAttack: Result of the attack.
* The SeaGridAdapter: allows for the change in a sea grid view. Whenever a ship is
* presented it changes the view into a sea tile instead of a ship tile
* ShipName: The name of all ships in the game.
* Tile View: The values that are visable for a given tile

# Resources

Animations: 
* The animations folder contains the SwinGame splash screen on the startup

Fonts:
* The fonts folder contains the fonts that are being used in the battleships game for example the fonts of the texts that are shown on the main menu

Images:
* The images folder contains all the images that are being used in the battleships game for example the play button or the images of each battleship

Sounds:
* error: Error sound for when placing a battleship in an invalid place on the board
* hit: Hit sound to allow the player to know when they have hit an enemy ship
* horrordrone: Main Menu idle sounds (background music)
* lose: Lose sound to notify the player that all their battleships were destroyed and have lost the game
* sink: Sink sound effect to notify the players that a battleship has sunken
* SwinGameStart: Startup sound effect for SwinGame
* watershot: Sound effect to notify the attacking player that they have hit no ships 
* winner: Sound effect to notify the player that they have destroyed all the enemies battleships

