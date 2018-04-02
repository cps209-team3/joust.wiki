The Game Save file will be a text file organized by usernames. 
Players will be able to save multiple files under one username. 

Sample save line:  
USERNAME
(int)saveNum Player: [score, lives, stage, playerPos] WorldObjects: [platforms: (int)numOfPlats, (point)coords, (bool)respawn], [Entities: (int)numOfEnts, (string)type, (point)coords, (double)speed, (double)angle]

Source Code Links:
https://github.com/cps209-team3/joust/blob/GameController/JoustGame/JoustModel/GameController.cs  
[link to unit test SC here]