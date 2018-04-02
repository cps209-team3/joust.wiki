Each save of the game will be in a separate { Save [yyyy]-[mm]-[dd]-[hh]-[ss].txt } file.
The user will be able to select a file to load from based on the time stamp. 

Sample save line:  
Player: [score, lives, stage, playerPos] 
WorldObjects: [platforms: (int)numOfPlats, (point)coords, (bool)respawn], [Entities: (int)numOfEnts, (string)type, (point)coords, (double)speed, (double)angle]

Source Code Links:
[Save/Load Methods and Unit tests]  
https://github.com/cps209-team3/joust/blob/master/JoustGame/JoustModel/GameController.cs

Unit Test Load File:  
https://github.com/cps209-team3/joust/blob/master/Save%202018-4-2-5-32-00.txt