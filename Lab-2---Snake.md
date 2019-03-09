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





