## Team Indiana Jones
---
**Josh Techentin**, **Caitlin Crowe**, **Anthony Dowling**, **Matt Schuch**
![](https://raw.githubusercontent.com/joshtechentin/Treasure-Hunters/Feasibility/class%20examples.png)

## Overview
For our project, we're seeking to create an interactive treasure-hunting game. The user (or users) will be placed into a randomly generated world with the objective to use whatever tool is provided to them (based on a character choice at the start) in order to craft other tools/structures in order to accumulate treasures and points. After a set amount of time, the game will end, tallying up everything the player found and created to tally up their score. For single player games, the goal will be to accumulate a certain score within the time limit. For multiplayer games, the goal will be to accumulate as many points as possible within the time limit with the objective of having more than the opponent by the end. For multiplayer games, two (maybe more?) users will connect wirelessly via a P2P network, and will be provided the same world to interact with, for the sake of fair gameplay.

## Languages
We'll be using Python 3.1 for our languages. This is due to the fact that the _pygame_ library is easily accessible and useful for making games like what we're looking at. We'll also be making heavy use of the _socket_ library, as this is an effective method of communicating between computers, which will be an integral part of the multiplayer functionality.

## Frameworks, Libraries and API's
We will be using the IDLE IDE for all of our Python coding, as that is the simplest one to use, and it links to the pygame library extremely easily.

The pygame library is the main graphics library we will be using for our project. This library gives us access to a variety of functions and classes that make it possible to implement graphics in our program.

The random, math, os, and socket libraries will also be needed for this project. The random library will be needed for our random map generation algorithm. The math library will be needed for any advanced mathematical operations we may need for our program. The os library is needed to perform a system call to exit the program when the user wants to quit. Finally, the socket library is needed to send data across computers for the wireless multiplayer option.

## Code Repository Organization
GitHub will be hosting our code repository. Our Master branch will contain the up-to-date working program; commits will only be pushed to this branch when the program is running as intended at any given point in time. A Feasibility branch contains evidence of what we created to demonstrate the feasibility of our project. We will have a third branch that will contain the most current version of the project, including code that needs any form of debugging or testing.

## Organization of the Game
At the game startup, the users will be at a main menu that allows them to select a single player game, a multiplayer game, or configure the game settings or controls in an options menu.

If the user selects single player game, they can choose a character they want to play as, and then are thrown into a randomly generated map filled with treasure. They have a set time limit to collect as much treasure as they can. Each character starts with at least one tool to find treasure, but they can find additional tools on the map. When time has run out, their treasure is counted up and compared to the current high scores. If they achieve a high score, their score will be added to the record and saved for future users to view.

A multiplayer game works in a similar way, but one user has to host while another has to join to establish the server/client relationship and data can be transferred. The gameplay is the same, but instead of competing for a high score, you're competing with the other player. The opposing player's key inputs are sent over the server and the program calculates their actions along with yours. In multiplayer, both players affect each others' maps, so you need to be faster and smarter than your opponent to win! Each player must select a different character to play as, so make sure you understand the benefits/disadvantages of each player before participating.

If a map is generated that a player likes, they can save it and play it again at a later date either in single player or multiplayer.

## Division of Labor
**Josh Techentin:** Josh will be in charge of making the main game logic and physics for the game. He will further be responsible for helping with the random map generator algorithm and the server/client used for the game.

**Matt Schuch:** Matt will be responsible for the game's graphics and art. He will also be helping to program character gameplay (both general and character specific) and interactions with the world.

**Caitlin Crowe:** Caitlin will focus on the server/client as well as the multiplayer functions, which will depend heavily on the functionality of the server/client. She will also help with general debugging.

**Anthony Dowling:** Anthony will serve as a human debugger when it comes to the code. He will also help with game logic and physics, as well as serving as a constant stream of great ideas to implement or ways to work around issues with the game. 

## Non-Trivial Requirements

The requirements for this project that simply cannot be done without is a working GUI for the game, moving characters, wireless P2P multiplayer for at least two players, a high-score board for singleplayer, a main menu, and an interactive game world. These are the are the bare minimum features of our game, so to release the game without any of these things would be releasing an incomplete project. 

## Test Plan

Standard Unit and System testing will work for the game application to make sure the basic functionality works. As for gameplay testing, the game will have to be played with each tool to confirm all interactions work as intended, both in terms of "this does what it's intended to in the game and gives the right items/points" and "all sprites work together in a cohesive and fluid manner." For balance of characters (if we wanted to go that far), the game could be passed around to friends to see how they thing each character stacks up compared to others. 

## Deliverables and Milestones
**Sprint 1**
- Working movement in game (character can move on screen)
- Random generation prototype working
- Basic spriting (up/down/left/right facing for characters, basic level objects)
- Main menu
- Integrated server and client

**Sprint 2**
- Spriting complete
- Single player complete
- Basic high score board working 
- Basic multiplayer functioning

## Anthony's "Hello World" ![](https://raw.githubusercontent.com/joshtechentin/Treasure-Hunters/Feasibility/Anthony%20Sprite%20mid.png)
![](https://raw.githubusercontent.com/joshtechentin/Treasure-Hunters/Feasibility/HelloWorldAnthony.png)
## Caitlin's "Hello World" ![](https://raw.githubusercontent.com/joshtechentin/Treasure-Hunters/Feasibility/Caitlin%20Spirte%20mid.png)
![](https://raw.githubusercontent.com/joshtechentin/Treasure-Hunters/Feasibility/helloworldpython.png)
## Matt's "Hello World" ![](https://raw.githubusercontent.com/joshtechentin/Treasure-Hunters/Feasibility/Matt%20Spirte%20mid.png)
![](https://raw.githubusercontent.com/joshtechentin/Treasure-Hunters/Feasibility/Matt's%20Hello%20World.png)
## Josh's "Hello World" ![](https://raw.githubusercontent.com/joshtechentin/Treasure-Hunters/Feasibility/Josh%20Spirte%20mid.png)
![](https://raw.githubusercontent.com/joshtechentin/Treasure-Hunters/Feasibility/josh%20hello%20world.png)

