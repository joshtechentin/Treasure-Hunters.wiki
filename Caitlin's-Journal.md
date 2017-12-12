**8/31/17 (1 hour):**
Meet with team to discuss what we wanted to do with the project. Made Journal.

**9/5/17 (30 min):**
Added my technical strengths and growth areas to the Prospectus. Also proof-read and fixed spelling errors and grammar errors within the Prospectus.

**9/7/17 (5 hours):** Downloaded, installed, and tried to troubleshoot the Git bootcamp. While waiting for downloads and installations processes to complete, I read the introductory pages, tutorials, and exercises in the bootcamp's Wiki. 

**9/8/17 (2 hours):** Tried to troubleshoot the Git bootcamp further with little success.

**9/10/17 (10 min):** Uninstalled previous version of Python and old Python IDE. Downloaded and installed a version of Python and Pygame that Josh asked us to use for this project.

**9/11/17 (2 hours):** Completely deleted and reinstalled VMware and Ubuntu. Git bootcamp appears to be working now. I'm not really sure what caused the problems I was having. Then my group met to ensure everyone had Python and Pygame working on our computers. We worked together to improve upon a server/client program Josh had created to allow communication between two separate computers on GVSU's network.

**9/14/17 (1.5 hours):** Played around with Python and Pygame in order to become more familiar with it and to create my "Hello World" program. I worked on the Git bootcamp a little more but after all my previous struggles with it, I've honestly lost the motivation to work on it much more.

**9/15/17 (1.5 hours):** Met with group to make sure everyone was able to create their own "Hello World" program. Also discussed our Feasibility report in more detail.

**9/18/17 (2 hours):** Caught up with journal entries, cleaned up and organized the GitHub branches, and worked on the Feasibility report.

**9/25/17 (1 hour):** Delegated portions of the project. I took the server/client. 

**9/27/17 (3 hours):** Researched ways to avoid needing the server's IP. Created a simple echoing UDP server/client to replace the TCP server/client, hoping that it will not require the server's IP.

**9/29/17 (2 hours):** Tested the UDP server/client on GVSU's network. It did not work. Brainstormed more ideas and asked group how they would like to proceed. They decided to try to use an ethernet to avoid needing the server's IP.

**10/2/17 (45 min):** Met with group and discussed our progress. Spoke with the professor to get help with using an ethernet cable, and found out that we could not avoid that. Started to brainstorm possible solutions.

**10/3/17 (1 hour):** Created a wireframe and showed the group my idea on how to handle inputting the server's IP in a user friendly manner.

**10/4/17 (4 hours):** Implemented my idea on how to handle inputting the server's IP in a user friendly manner. Got it working perfectly on my home network.

**10/6/17 (2 hours):** Met with group and tested the server/client. The server and client weren't communicating, so Matt and I made several different attempts to get it working. I determined that GVSU's network seems to be blocking the file because it has the same name and is trying to communicate across different computers.

**10/8/17 (30 min):** Bought an ethernet cable and tested the server/client across two of my laptops. It worked.

**10/9/17 (2 hours):** Tested the laptops with the ethernet cable at GVSU, just to be sure it would work and it did. Met with group to prep for the Sprint 1 presentation and discuss Sprint 2.

**10/11/17 (30 min):** Met with Josh for a few minutes to decide how we wanted to handle the workload for Sprint 2. Worked a little bit on trying to get the server/client to run on the GVSU network.

**10/16/17 (2 hours 20 min):** Met with Josh and Matt for a brief meeting on the project's current progress. Then updated the server so that it will timeout by itself and close its socket if the client fails to connect in a reasonable amount of time (currently, this is mostly for debugging purposes). The next step will be to try to connect on the GVSU network again.
**
**10/23/17 (1 hour):** Met with Josh and Matt to test the server and client. It was still not working on GVSU's network or through ethernet, so we discussed how we should move forward from here. We decided to meet with Professor Kalafut and if he cannot help us, we plan to scrap the server/client and create an AI a player can play against.

**10/24/17 (15 min):** Ran the server and client at home and confirmed that the server and client were completely functional through the wifi and through the ethernet. For some reason it is just not working at GVSU or with Josh's or Matt's laptops.

**10/25/17 (3 hours):** Met with Josh and Matt again to go see Professor Kalafut. Kalafut was able to identify why the wifi wasn't working (we were using the wrong IP address). He also suggested a couple reasons why the ethernet cable may not be working with some of our laptops. Afterwards, I fixed the server and client so that they used the correct IP address.

**10/26/17 (5 hours):** Completed my final tests with the basic echo server/client before integrating the server and client into the game. Created the menu options to handle hosting and server and the client. Tested and debugged as I went to make sure it functioned properly.

**10/28/17 (2 hours):** Drastically cleaned up my portion of the code and made the multiplier portion of the main menu look significantly cleaner.

**10/29/17 (30 min):** Read over the sprint 2 report and made my edits to it. Also did peer evaluations.

**10/30/17 (2 hours and 30 min):** Met with Josh and Matt to prepare for the sprint 2 presentation and discuss what we would like to accomplish for sprint 3. I began working on handling character selection and map generation for multiplayer.

**11/3/17 (2 hours):** Finished character selection for multiplayer and started to setup the map sending.

**11/4/17 (1 hour):** Worked on sending the grid from server to client, but didn't get very far.

**11/5/17 (9 hours):** Tried multiple attempts to get the grid to send from server to client. I didn't get much success. I discussed different sending ideas with the group and decided to try sending the map piece by piece.

**11/8/17 (3 hours and 30 min):** Met with the group and worked on sending the grid. Josh and I got the grid to start sending the grid as long as it is 33x33. Then merged my code with everyone else's.

**11/10/17 (1 hour 30 min):** Fixed the printTextToScreen errors from my code and also fixed an error that caused the multiplayer to jump straight to host.

**11/18/17 (2 hours):** Helped Josh work through the last few bits of multiplayer that he was trying to finish up.

**11/13/17 (1 hour 30 min):** Caught up on my journal and met with group to discuss the sprint 3 presentation.

**11/15/17 (1 hour 30 min):** Got the server and client to send ints to each other and went on to work on fixing the multiplayer movement issues.

**11/17/17 (2 hours):** Spent some more time on the multiplayer movement problems. Got it to now send the players' orientation to each other. Also spent a lot of time debugging.

**11/21/17 (1 hour):** Changed it so the games always sends the players' actual location to each other and it seems to handle it well. This has eliminated the lag from before.

**11/27/17 (1 hour):** Met with group to put together poster and to run the final tests to multiplayer to determine if anything should be changed.

**11/29/17 (2 hours):** Proofread and edited the poster to remove typos.

**12/8/17 (30 min):** Met with group to discuss the final report and work on the video.

**12/11/17 (1 hour):** Added my reflections to the final report and the powerpoint.


**Total: 74 hours and 30 minutes**