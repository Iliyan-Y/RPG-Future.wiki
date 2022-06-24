## Single player 
The server need to know the position of the player in order to be in sync with other players

0. on login -> db position -> server state -> player  
1. Player start moving the postion start updating on the map 
2. Player send current position to the server 
3. Server save the current position to the state 
4. log out -> current position -> server -> db 


The server need a real time connection with the players 

## -- Multy Player --

player moves and receive live time update in X radios for other players 
1 player send current position 
2 server update current player position 
3 server send X radios positions of other players 
4 player engine update othe player positions and own position 

