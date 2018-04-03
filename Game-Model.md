Class Diagram:
https://github.com/cps209-team3/joust/blob/master/JoustGame/JoustModel/ClassDiagram.cd

Image:
![Class Diagram](https://github.com/cps209-team3/joust/blob/master/Images/ClassDiagram.png)

### GameController
This class will be instantiated by the view. The view will use its instance of GameController to make changes to the Model.

* WorldObj - Instance of the World Singleton
* GameController() - Constructor
* Load() - Returns a designated saved game
* Save() - Writes the current game state to a file

### World
The World class acts as a container for all WorldObjects. World also stores game state information that is not specific to any WorldObject such as the current stage.

* objects - List of WorldObjects
* World() - Constructor
* instance - Private instance variable for Singleton setup
* Instance - Property for Singleton setup

### WorldObject
WorldObject is the an abstract parent class for every object the player can see when in game.

* coords - Point to hold the current location
* hitbox - Object's hitbox
* image - String that identifies the correct image name
* Serialize() - Abstract method to implement ISerializable
* Deserialize() - Abstract method to implement ISerializable

### Entity
Entity is an abstract parent class for every movable object in the game.

* speed - Current speed
* angle - Current direction
* Value - Number of points this Entity is worth
* Die() - Abstract method to allow all Entities to die
* Update() - Abstract method to allow all Entities to update themselves

### Ostrich
Instances of the Ostrich class are controlled by a player.

* lives - Number of lives this Ostrich has left
* stage - Current stage number
* score - Current score
* Value - Points this class is worth
* Ostrich() - Constructor
* Serialize() - Implementation of ISerializable
* Deserialize() - Implementation of ISerializable

### Enemy
Enemy is an abstract parent class for every enemy type in the game.

### Buzzard
Buzzards are the basic enemy type.

* Value - Points this class is worth
* Buzzard() - Constructor
* Serialize() - Implementation of ISerializable
* Deserialize() - Implementation of ISerializable

### Pterodactyl
Pterodactyls are the more difficult enemy type.

* Value - Points this class is worth
* Pterodactyl() - Constructor
* Serialize() - Implementation of ISerializable
* Deserialize() - Implementation of ISerializable

### Egg
Eggs can be collected by Ostriches for points. Eventually, the hatch into a new rider that mounds another Buzzard.

* Value - Points this class is worth
* Serialize() - Implementation of ISerializable
* Deserialize() - Implementation of ISerializable

### Platform
Entities can walk on platforms and collide with them.

* Serialize() - Implementation of ISerializable
* Deserialize() - Implementation of ISerializable

### Respawn
Respawn is a child class for Platform. Respawns are platforms that birds can respawn/spawn from.

* Serialize() - Implementation of ISerializable
* Deserialize() - Implementation of ISerializable

### HighScoreManager
The HighScores class manages all the local high scores.

* AllScores - List of all high scores
* instance - Instance variable for Singleton setup
* Instance - Property for Singleton setup
* AddScore() - Add a score to the high scores file if it should be added
* GetScores() - Load all scores from the file holding them

### Score
Links a username to a numeric score

* username - Username of player who earned the score
* score - Score the player earned
* Score() - Constructor

### Hitbox
Hitbox determines a simple rectangle that acts as the boundary for collision between WorldObjects.

* width - Width of Hitbox
* height - Height of Hitbox
* Hitbox() - Constructor
* CheckCollisions() - Check for collisions with other Hitboxes

### Point
Point defines a 2D position using Cartesian coordinates.

* x - x-coordinate
* y - y-coordinate
* Point() - Constructor