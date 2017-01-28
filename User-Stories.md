Chase McWhirt
As a user, I want the computer to fire, so the game feels challenging.

Conversation:

	-It should fire following a grid. (Fire skip fire).

	-It should fire randomly.

	-Once it hits a ship, it should start trying to	find and destroy the ship.

	-If it destroys all player ships, the player should lose.

Confirmation:

	-If the ship fires 50 times, it will have nowhere else to fire if it hasn't hit a ship, thus firing in a grid will work.

	-If the ship fires in a different spot every time the game starts, we'll know it fires randomly.
	
	-If the AI starts hunting a ship it has hit, we'll know it can seek and destroy ships.

	-If the computer can win, we'll know the player can lose.

Author: Joshua Lioy

As a user, I want to place my ships on the board, so I can start a game of Battleship.

Conversation:

- The player will only be able to place their ships within the boundaries of the grid.
- Once the ships are placed on the board they will not change position.
- The ships can be placed horizontally or vertically but not diagonally.

Confirmation

- Check that the ship is not being placed outside of the grid boundaries.
- Ensure that the ship object is placed horizontally or vertically
- Ensure that the ship object has no hits before placement
- Check that the ship is not being placed on occupied grid location.

Tsewei Peng   
As a user, I want to be able to see the grid coordinates easily, so I can place my ships and fire shots accurately.   
Conversation:   
	>- There will be an extra row on the top   
	>- There will be an extra column on the left   
	>- There will be number labels on the extra rows and columns to display x, y coordinates   
	>- The extra row and column will have a different background color from the normal game grids.   
	>- The extra row and column will not be changed during the course of a game.   
Confirmation:   
	>- Open index.html   
	>- check if the coordinates are displayed in an extra row and column.    
	>- Run the game   
	>- Check if the coordinates are displayed the same as before the game started.   