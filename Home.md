### USER STORIES:
## 1. As a player I would like to select the game mode before I start my game of battleship. (Thomas Noelcke)
* The user will be asked to select a game mode before the game begins.
* The user will not be allowed to start game play with out selecting the version of the game mode they wish to choose.

## 2. As a user I would like the computer ships to be more challenging to hit in hard mode, to keep game play more interesting. (User Story by Thomas Noelcke)
* The computer will randomly place ships.
* Ships will not be allowed to overlap.
* Ships must be in bounds.

## 3. As a player, I would like the AI to have some logic when firing, to simulate a real player and make the game more challenging. (User Story by Daniel Schroeder).
* When the AI has a hit, search adjacent points for another hit
* AI will continue to fire in that direction until it misses.
* If it misses, but has not sunk the ship... it returns to the first hit and switches directions.
* If it runs of the board, but has not sunk the ship yet, it returns to first hit and switches directions.

## 4. As a player, I would like the AI to have an easy difficulty, so that I can have an easier game mode to play. (User Story by Samuel Bonner)
* The AI should fire in a predetermined pattern, such as at every other square.
* The AI should not be intelligent enough to try to hit the rest of my ship if it finds a hit, it will just continue its pattern.
* The AI should eventually be able to win with this predetermined pattern, if I don't win first.

## 5. As a new player, I would like there to be an easy mode where all ships are placed in the same location so that I can learn how to play without added difficulty to the game (User Story by Garrett Haley).
* Each computer ship should be placed in exactly the same place for every instance of the game.
* This easy place ship feature should be implemented when the user selects "easy" on the front-end.

**UML Diagram:**
![](https://github.com/GarrettHaley/group17_project4/blob/master/Capture.PNG)