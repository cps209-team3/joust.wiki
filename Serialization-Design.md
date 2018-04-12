Each save of the game will be in a separate text file named by the current time in the format:  
"hh-mm-ss". Example: 17-3-00.txt  
The user will be able to select a file to load from based on the time stamp(name of the file).   

The save file will contain only one line. Each WorldObject will be serialized on that one line. Each object will be separated by a colon. Each property of the object will be separated by a comma.   
Basic format: { Object Type,property,property,property: }  
Sample save line:  
Ostrich,0,3,10,1.5,5,9:Egg,100,0,10,10:Pterodactyl,100,0,10,10:Buzzard,100,0,10,10:

Source Code Links:  
[Save/Load Methods]  
https://github.com/cps209-team3/joust/blob/master/JoustGame/JoustModel/GameController.cs

[Unit Tests]  
https://github.com/cps209-team3/joust/blob/master/JoustGame/JoustModel/GameControllerTest.cs

Unit Test Load File:  
https://github.com/cps209-team3/joust/blob/master/17-42-49.txt