# Joust Game Specification
This document contains the specifications of our Joust game.

### Characters and Objects
The player controls the knight on an ostrich. The controls are given in the next heading.
###
![Player Image](https://github.com/cps209-team3/joust/blob/master/Images/player.png)
###
The enemy of the player rides a buzzard. The buzzards move randomly around the map defaulting at a hover above the platforms.
###
![Player Image](https://github.com/cps209-team3/joust/blob/master/Images/buzzard.png)
###
When a buzzard is defeated, the enemy riding will turn into an egg and fall onto a platform. Eggs can be collected for points. After a while if an egg is never collected, an enemy will hatch from the egg and a buzzard will come and pick him up.
###
![Player Image](https://github.com/cps209-team3/joust/blob/master/Images/egg.png)
###
Pterodactyls spawn when the player has taken too long to defeat all the buzzards in a wave. They are able to thrust themselves at the player when close and are difficult to destroy.
###
![Player Image](https://github.com/cps209-team3/joust/blob/master/Images/pterodactyl.png)
###
Platforms are placed throughout the map in the sky. A default platform will always be present in the bottom center of the map. Some platforms have respawn points that will bring back the fallen player or bring new buzzards.
###
![Player Image](https://github.com/cps209-team3/joust/blob/master/Images/platform.png)

### Art Style
The art style is based off of the Joust arcade game from 1982. The 2D sprites were recreated based off of the sprites from the 1982 Joust game. Animations will be given to the player, buzzards, and pterodactyls.

### Story
Welcome to Joust. On earth in the year 2050, the evil dictator Mik Gnoj Nu of North Aerok carried out a mass nuclear-holocaust of the planet earth, leaving nature to crumble. With lava pits opening up everywhere and reanimated dinosaurs now ruling the planet with their radiation-enhanced intellect and power, you and your mutated flying ostrich Ralph travel the hellscape searching and saving the last vestiges of humanity.

However, the evil Un still has his evil lackeys (all named Mik) flying about on their evil mutated buzzards trying to subjugate all survivors with pterodactyls making their day even worse. As the hero of our story, it's your duty to end North Aerok's reign of terror by traversing danger-fraught levels, each with more enemies than the last all the while breaking the dropped eggs before they hatch into more trouble. Can you bring earth back from this radical nightmare?

### Gameplay
In Joust, you control an ostrich mounted by a knight holding a lance. The goal is to survive waves of enemies and earn as many points as possible by defeating all enemies. You defeat an enemy when your lance is higher than your opponent's lance when you collide with that enemy. However, if your lance is beneath your opponent's lance, you will be defeated.

### Player Lives
Players start with three lives. For every 10,000 points a player earns, that player will receive another life. When a player is defeated, that player will lose one life and re-spawn at a random spawn platform.

### Level Design
Each level will contain a base platform at the bottom of the screen. On either side of the base platform is a lava pit that consumes any bird or egg it touches. There will be several smaller platforms above the base platform. The base platform and about half of the other platforms will be spawn platforms. Birds can land on the platforms and walk on them.

### Buzzard Death
When a buzzard dies, it will drop an egg from its last location with its last speed and direction. If the egg hits a platform it will lose all momentum and remain stationary. If a player touches an egg, he will collect it for points. If the egg is not collected within ten seconds, it will hatch into a new rider. A new buzzard will spawn from a spawn platform and fly to the rider. The rider will mount the buzzard and the player will have to defeat it again.

### Single Player
In single player mode, the game will run on the local computer (Internet connectivity is not required for single player).

### Multiplayer
Multiplayer will require internet connectivity. Up to ten players can connect to a single server simultaneously and compete with each other for survival and points. After every wave of multiplayer mode, the highest three scores for the current game will be shown to all players.

### Heads Up Display
The HUD (Heads Up Display) will be shown on the base platform for each player. It will show the players current score and number of lives.

### Game Controls
Each ostrich can move left, right, and up. Due to gravity, the ostrich will have a downward force and will move down if not moving up by input. The max velocity of the ostrich up and down is 275 pixels per second. The wing flap lasts 0.1 seconds allowing the player to quickly change a downwards velocity to an upwards velocity. A single wing flap will increase the ostrich's upward acceleration by 1375 pixels per second squared for the duration of the wing flap.

* Left - Pressing the A or left arrow key
* Right - Pressing the D or right arrow key
* Up - Pressing the W or up arrow key
* Down - Gravity

### Scoring
The points are obtained by collecting eggs, killing a buzzard, killing a pterodactyl, killing another ostrich and surviving a stage. Every 10,000 points will result in the player receiving an extra life. The score will display at the bottom of the screen. When two eggs are collected within five seconds of each other, an egg point multiplier, which is initially set to one, is increased by one and applied to the last egg collected. This multiplier can increase multiple times, but will never surpass four. After five seconds pass without an egg being collected, the multiplier resets to one. 

* Eggs - 250 points * eggPointMultiplier
* Buzzard - 500 points
* Pterodactyl - 1000 points
* Ostrich - 2000 points
* Wave Completion - 200 points

A player's total points can be found with this formula:
wavesCompleted * 200 + ostrichesDefeated * 2000 + pterodactylsDefeated * 1000 + buzzardsDefeated * 500 + oneMultiplierEggs + twoMultiplierEggs * 2 + threeMultiplierEggs * 3 + fourMultiplierEggs * 4

### Level Progression
Joust progressively gets harder as the player completes more waves. A wave is made more difficult by changing the amount of buzzards that spawn in that wave. More pterodactyls will also spawn as the player progresses. The player starts at wave 0 (unless they select another difficulty) and progresses to wave 99. Upon completing wave 99, the player will be sent back to wave 0. Every fifth wave will be an egg wave. Egg waves have no enemies and only contain a large amount of eggs for players to collect. Pterodactyls will start to spawn after the first egg wave.

### Title Screen
The first screen seen by players when they load the game will be the title screen. The title screen will have four buttons. The first button will take the player to the single player screen. The second will lead to the multiplayer screen. The third will display the help screen. The last button will show the about screen. Every screen except the title screen will have a button in the bottom left corner that will take the player to the previous screen.

### Single Player Screen
The single player screen will have a button to show the load game screen, and another button to display the single player start game screen.

### Load Game Screen
The load game screen has a list of previously saved games. Once a saved game is selected, the player can click on the load button in the bottom right corner of the screen. This button takes the player to the single player start game screen.

### Single Player Start Game Screen
The single player start game screen has a start game button and a cheat mode toggle switch. The cheat switch turns cheat mode on and off. There will also be a difficulty text box for the user to enter the stage he wishes to start at. The difficulty is set to 0 by default. The start game button will take the player to the game itself. The game will either be a new game or a loaded game, depending on what the user selected. Loaded games will start after a three second countdown to allow the user to orient himself.

### Multiplayer Screen
The multiplayer screen will have a text box for the user to enter the IP address of the server he wishes to connect to. Once the IP has been entered, the player can click the connect button to connect to the server. If there is already a game in progress on the server or the server is offline, the user will not be able to join. Otherwise, the player will join the server and the multiplayer start game screen will be displayed. 

### Multiplayer Start Game Screen
The first player to join the server will be the host. The multiplayer start game screen will display a cheat mode toggle switch and a start game button to the host only. The host can also choose what difficulty to start the game at with a text box. Non-hosts can leave the server or wait for the host to start the game. The start game button will take each player on the server to the game itself.

### Help Screen
This screen will have a slideshow that shows helpful information to inform the player about how to play and win the game. There will be a button to show the previous slide and one to show the next slide.

### About Screen
This screen will credit the programmers who worked on the game.

### Cheat Mode
When cheat mode is on, no ostrich (player) can die. If an ostrich collides with another bird and its lance is lower than the other's lance, the will simply collide as if their lances had been at the same height. Ostriches will also bounce off the lava instead of dying.

### Artificial Intelligence
Buzzards and Pterodactyls will be given some artificial intelligence. They will hover by default, moving in the same direction. They may, randomly, change direction or fly up or down. Pterodactyls, when close to the player, will charge at him quickly.

### Technical Description
The game will be available to Windows machines. It is under discussion what cross-platform machines will also be able to run the game.