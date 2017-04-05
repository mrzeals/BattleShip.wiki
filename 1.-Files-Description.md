**DeploymentController.vb**
<p>The DeploymentController controls the players actions during the deployment phase.</p>

**DiscoveryController.vb**
<p>The battle phase is handles by the DiscoveryController.</p>

**EndingGameController.vb**
<p>The EndingGameController is responsible for managing the interactions at the end of the game.</p>

**GameController.vb**
<p>The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.</p>

**GameResources**
<p>Resources of Battleship such as images, sounds, fonts, animations, bundles and panels.</p>

**GameState**
<p>The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.</p>

**HighScoreController**
<p>Controls displaying and collecting high score data.</p>

**MenuController**
<p>The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.</p>

**UtilityFunctions**
<p>This includes a number of utility methods for drawing and interacting with the Mouse.</p>

**AIHardPlayer**
<p>AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.</p>

**AIMediumPlayer**
<p>The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship.</p>

**AIOption**
<p>The different AI levels.</p>

**AIPlayer**
<p>The AIPlayer is a type of player. It can readonly deploy ships, it also has the functionality to generate coordinates and shoot at tiles.</p>

**AttackResult**
<p>AttackResult gives the result after a shot has been made.</p>

**BattleShipsGame**
<p>The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.</p>

**Direction**
<p>The direction the ship can be oriented.</p>

**ISeaGrid**
<p>The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.</p>

**Player**
<p>Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.</p>

**ResultOfAttack**
<p>The result of an attack.</p>

**SeaGrid**
<p>The SeaGrid is the grid upon which the ships are deployed.</p>

**SeaGridAdapter**
<p>The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.</p>

**Ship**
<p>A Ship has all the details about itself. For example the ship name, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.</p>

**ShipName**
<p>The names of all of the ships in the game.</p>

**Tile**
<p>Tile knows its location on the grid, if it is a ship and if it has been shot before.</p>

**TileView**
<p>The values that are visable for a given tile.</p>

