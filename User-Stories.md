Chase McWhirt
As a user, I want the computer to fire, so the game feels challenging.

Conversation:

	-It should fire following a grid. (Fire skip fire).

	-It should fire randomly.

	-Once it hits a ship, it should start trying to	find and destroy the ship.

	-If it destroys all player ships, the player should lose.

Confirmation:

	-If the ship fires 50 times, it will have no where else to fire if it hasn't hit a ship, thus firing in a grid will work.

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
