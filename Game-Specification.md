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
Joust is played by moving a knight on an ostrich left, right, and up. The player is to attack buzzards with enemies on them by having his lance higher than the enemies when in contact. If the player's lance is lower than the enemies, the player will lose a life. By destroying all enemies in the wave, the player progresses to the next wave.

### Player Lives
If the player's lance is lower than the enemies, the player will lose a life. Upon losing a life, the player will respawn on the many respawn platforms if he still has a life left. The player starts with five lives. Losing all his lives, the player will lose the game.

### Singleplayer
In singleplayer mode, the game will run on the local computer (Internet connectivity is not required for singleplayer). The user controls one player trying to collect the most points and completing waves.


### Multiplayer
Multiplayer will also be an option. It is still in discussion about how many players will be allowed. In multiplayer mode, all players will be able to see all other players as they move across the map. It is also in discussion whether or not the points and lives are shared or separate in regards to all the players.

### Game Controls
The user controls a knight riding on an ostrich. The ostrich, by input, can move left, right, and up. Due to gravity, the ostrich will have a downward force and will move down if not moving up by input. The max velocity of the ostrich up and down is 275 pixels per second. The wing flap lasts 0.1 seconds allowing the player to quickly change a downwards velocity to an upwards velocity. The acceleration while changing the velocity is 1375 pixels per second squared.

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

### Level Progression
Joust progressively gets harder as the player completes more waves. The difficulty setting will start the player at a particular wave that represents the difficulty selected. A wave is made more difficult by changing the amount of buzzards that spawn in that wave. More pterodactyls will also spawn as the player progresses. The player starts at wave 0 and progresses to wave 99. Upon completing wave 99, the player will be sent back to wave 0 the goal being to collect the most points.

### Cheat Mode
For those willing to cheat to beat our game, there will be a cheat mode to make the game easier. Cheat mode can be turned on with a toggle switch that will appear on the screens used to start a multiplayer and single player game. When cheat mode is on, no ostrich (player) can die. If an ostrich collides with another bird and its lance is lower than the other's lance, the will simply collide as if their lances had been at the same height. Ostriches will also bounce off the lava instead of dying.

### Artificial Intelligence
Buzzards and Pterodactyls will be given some artificial intelligence. They will hover by default moving in the same direction. They may, randomly, change direction or fly up or down. Pterodactyls, when close to the player, will charge at him quickly. The buzzards that have fled when defeated must be aware of eggs that have hatched into enemies and go pick them up.

### Technical Description
The game will be available to Windows machines. It is under discussion what cross-platform machines will also be able to run the game.