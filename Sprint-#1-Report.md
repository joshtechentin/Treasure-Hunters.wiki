## Sprint #1 Report:
Caitlin Crowe,
Anthony Dowling,
Matt Schuch, 
Josh Techentin

Intended Progress: By Sprint #1 we expected to have the spine of our game completed, including the following features: a random map generation algorithm, collision detection between the player and terrain objects, a way to connect players so that our multiplayer functionality would be playable, a main menu, and basic spriting done as well. 

Progress Reflection: The progress we made mostly reflects the progress that we intended to have at this point. We have created the map generation algorithm and collision detection, we have a framework for connecting players for multiplayer functionality, and we also having a main menu and spriting done. 

Problems Encountered: So far, the main problems we have encountered have dealt with the map generation algorithm and the server/client multiplayer function. The first working version of our map generation algorithm was written recursively, which we found out would crash our program if the user wanted to have a very large map, so that had to be rewritten. Secondly, we discovered that we need the client to specify the server IP address in order for it to work. We found a way to have the server display its IP for the client user to input in a user friendly manner. Now our current issue is that GVSU's network will not allow a file to communicate with itself across separate computers. We're not sure why this is and we maybe several different attempts to fix this, but the only successful attempt we had was connecting the computers with an ethernet cable to avoid using GVSU's wireless network. We still hope to find a way to get the server and client to work wirelessly across GVSU's network. Another problem that we encountered was with collision detection. The collision detection originally, when updated, was causing the player to jump around the map and for the map that was generated to disappear, only to reappear after moving again.

Projected Progress: Sprint 2 will now include “Integrated server and client,” as we failed to get this completely functional by Sprint 1. Also for sprint 2 we will have a seamless collision detection method that will work as intended.

Conclusion: So far, although we have hit some bumps in the road, the project is mostly on track with what we expected, with the exception on the server/client issue. We intend to get this working as soon as possible, and from there, look forward to staying on track to accomplish everything we intended to have done for the next sprint report and presentation. 
