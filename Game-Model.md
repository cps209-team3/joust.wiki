### GameController
This class will be instantiated by the view. The view will use its instance of GameController to make changes to the Model.

### World
The World class acts as a container for all WorldObjects. World also stores game state information that is not specific to any WorldObject such as the current stage.

### WorldObject
WorldObject is the an abstract parent class for every object the player can see when in game.

### Entity
Entity is an abstract parent class for every movable object in the game.

### Ostrich
Instances of the Ostrich class are controlled by a player.

### Enemy
Enemy is an abstract parent class for every enemy type in the game.

### Buzzard
Buzzards are the basic enemy type.

### Pterodactyl
Pterodactyls are the more difficult enemy type.

### Egg
Eggs can be collected by Ostriches for points. Eventually, the hatch into a new rider that mounds another Buzzard.

### Platform
Entities can walk on platforms and collide with them.

### Respawn
Respawn is a child class for Platform. Respawns are platforms that birds can respawn/spawn from.

### HighScores
The HighScores class manages all the local high scores.

### Hitbox
Hitbox determines a simple rectangle that acts as the boundary for collision between WorldObjects.

### Point
Point defines a 2D position using Cartesian coordinates.