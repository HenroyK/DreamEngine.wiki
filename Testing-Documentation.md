# Overview
The purpose of this section is to outline the testing process for the design and mechanics both new and old, aiming to get continual feedback and improvement on these aspects.
## General testing
Weekly during the bunker session, after all major changes have been merged onto the main branch. A general test of the game is done to analyse the new mechanics and design changes of the previous week. The main outcomes of this test are:
* How does the game currently play / feel?
* Is there anything that needs to be added or removed?
* Is there anything that needs to be changed?
### [Testing Log](https://docs.google.com/document/d/1lGFIcns6kRf35X6E2yed9kAAiKiKCllQY0-VDXNNwlU/)
## Public game testing
During the session, its important to follow these guides.
* Let the player play on their own
* Only interrupt if there is a major bug hindering gameplay
* Note any and all comments / critique by the player
* Ask "What did you think / how did the game feel" right after finishing
* Ask "Did you understand the concept of the game was"
* Ask thoughts on specific mechanics or design choices. Especially those recently implemented / targeted for feedback
![image](https://user-images.githubusercontent.com/62001153/197436157-ff85879a-2ba8-4985-8f37-16f6435a3cf7.png)
Some analytics from our Itch.io page which was another place we had for public testing.
## Performance testing
Performance testing should be accomplished with reference to the following metrics. The game should be tested on both low end machines (like laptops) and desktop PCs. Performance testing may be done in editor, but ideally should be done in a build of the game where possible.
* FPS - Implement an FPS counter and manually track the FPS of the game. If needed, the game can write a message to a file or the debug log if the FPS drops below the desired target. Ideally FPS should stay above 60.
* Memory Usage - Use Task Manager to track memory usage of the game. Run through the game multiple times without closing it to monitor for memory leaks.
* Loading Time - Use a stopwatch or similar to track loading times of scenes. Loading times should not take more than a few seconds.