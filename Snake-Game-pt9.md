Welcome to the SnakeGame-pt9 wiki!
# Introduction to game
The player controls the snake object on a plane. The snake has a fixed length, the body follows the head when the player moves the snake. The snake gains length when it eats food. The game ends when the snake runs into the obstacle.

# Instructions
1. Move the snake using arrow keys.
2. Avoid colliding with the obstacle "="
3. Eat the food "@" using the snake's head ">" to gain the snake length "*"

# Game Interface
![img1](https://github.com/Alvin101210282/Pass-Task-4.1-Snakegame/blob/master/Capture.PNG)
Interface during the gameplay

![img2](https://github.com/Alvin101210282/Pass-Task-4.1-Snakegame/blob/master/Capture2.PNG)
Interface when player loses

# Functional issues discovered
* The program shuts down before displaying the Game Over text along with high score on certain computers. To fix this, a simple readline() was added, so that the program will wait for user input before closing.
* When the snake approaches the bottom right corner, everything on the screen will start scrolling.

# Changelog
All important changes done to the source code will be documented here.

## 27 May 2020
### Changed
* Added text art to improve the main menu interface.
* Added timer to record the time where the player stays alive for each game.

## 20 May 2020
### Added
* Love "♥♥" symbol to the food.
* Added 1 more food object next to previous food object on spawn.

### Changed
* Replace previous obstacle "=" symbol with "▒" symbol.
* Allow the program to accept input from arrow key only.
* Obstacles will never spawn inside one another during initialization.

## 1 May 2020
### Added
* Added main menu.
* Added difficulty system.
* Added instructions to main menu.

### Changed
* Food now spawns randomly using different symbols and gives different values respectively when eaten.

## 28 April 2020
### Added
* Prompts for player's name at the start of the game.
* Read and update the score history.
### Changed
* Fix bugs on the scoreboard.

## 23 April 2020
### Added
* Scoreboard at the top of the program, when the program starts running
* Winning requirement of the game; to achieve a snake length of 15
* Records the score of the user in a plain text file
* Background music with a .wav file.

### Changed
* Food relocation rate had been slowed down to 12000 milliseconds.
* The end game text display in-game was relocated to the middle.
* Pause the screen and only exit after the player presses the Enter key.
* Initial obstacles to spawn randomly.
* Length of the snake to 3 "*".


## 22 April 2020
### Changed
* Fixed the codes so they follow Borlands Inspired Coding style.
* Grouped the codes that draw the symbols into a function.

## 15 April 2020
### Added
* Added more comments to explain each line of code clearer.