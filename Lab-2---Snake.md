# Lab 2 Snake Wiki
## Languages/Frameworks
* HTML, CSS, JavaScript
* Node, NPM
* Angular2 (TypeScript)
## I. Introduction
For this lab, we were tasked with building the classic Snake game with Angular. On top of the basic game, we needed to include various different game modes and score tracking.  
  
The first part of our development process was learning the actual rules of the Snake game, as some of us hadn't played the game in a long time. This part was pretty fun, as we just had to play a bunch of Snake until we sort of "reverse engineered" the rules - the snake grows by 1 each time it encounters an apple and the game ends once the snake collides with either itself or the outside boundary. From there, it was as simple as extrapolating those set of rules into logic.  

One of the harder parts of the project was determining how the snake actually moved around. After observing several snake games, we were able to figure out that the actual head of the snake was the only part that ever actually had to move. This made things quite a bit easier. So, for the snake's body we devised something similar to a 'queue' structure - every time the snake moves, a new node (cell on the grid) is added to the front of the queue with coordinates corresponding to its new position, and the tail is removed. Once the snake was working correctly, it was as simple as building the rest of the logic around that.
## II. Objectives
The objective of this lab was to build a working version of the classic Snake game - complete with extra game modes (Classic, No Walls, Obstacles) - using the Angular framework.  

Building this game turned out to be a great use case for Angular and showed us how much easier certain types of applications can be when developed on a powerful framework like Angular. For example, Snake requires input from the user, which then needs to be processed and sent back to the UI - Angular makes this process simple. The app also required seamless communication between the various components, another thing Angular excels at.  
## III. Approach
Once we had the logic we needed for the game to work like the original, we had to figure out how it all went together - so we created a flow chart. Through the use of a flow chart, we were able to figure out what components we would need and what functionality they should be responsible for.  

The first was the actual game board itself. For this, we decided to use a simple HTML table. With a table, we were able to create an interface that would represent the actual game board within the logic of the game dynamically. In the code, the board is represented as an array of arrays, with each position in the UI being bound to each position within the array.  

The snake's body is made up of an array of coordinates within the board. The fruit object also has corresponding coordinates. Each time the board updates, those coordinates are "drawn" onto the board, by selecting those positions within the board and changing their values to indicate that either a piece of the snake or a fruit is there. Before the board is actually changed, the new head position first needed to be validated. This was done by checking for collisions (making sure that the position isn't already occupied by another part of the snake or is out of bounds). If a collision is detected, the game is over, if not, the updated board is drawn.
## IV. Workflow
Since our group has 4 members, we decided to split the lab down the middle, with two of us working on each project. Within the Snake project, we decided that one of us would work on the UI while the other worked on the game logic. It ended up working out well, as we would comment our code and let each other know where we could hook into each other's code. We started by building a basic UI for testing and then developed the logic behind the game. Once we had a basic, working version, we started to add more features, testing after each. Once we were finished, we came back together and made tweaks on the project as a while until we were satisfied with it.
## V. Evaluation and Discussion 

## VI. Conclusion
Overall, this lab was fun and informative. On top of going more in-depth with Angular, we were able to experience what developing an application as a team was like. That was probably the biggest takeaway from this lab. We had to start by dividing the projects amongst our group and then come to a consensus about how we wanted to approach it. We also had to use git collaboratively, which was a new experience for some of us.