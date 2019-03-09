# CSEE 5590
## Assignment: Lab 2
## Team Details:

### Name: Duy Hoang Ho Class ID: 7

### Name: Tonderai Kambarami Class ID: 8

### Name: Cameron Knight Class ID: 12

### Name: Evan Wike Class ID: 32
---------------------------------------------------------------------------------------
## Content Table:
### [Google Knowledge Graph Application Wiki](#google-knowledge-graph)

### [Snake Game Wiki](#snake-game-1)

***

## Demo Video:

----------------------------------------------------------------------------------------

## Languages/Frameworks
* HTML, CSS, JavaScript
* Node, NPM
* Angular2 (TypeScript)

----------------------------------------------------------------------------------------
# Google Knowledge Graph
## I. Introduction:
The Web Application is a simplified version of a Search Engine where the user will be able to type in a keyword, phrase, or any combination of these to get the respective relevant results. The results are carried out by and extracted from the Google Knowledge API which extensively searches its databases and runs its complicated deep learning algorithms to yield the most accurate results based on the entered queries. A maximum of 5 results are displayed on the screen. Alternatively, instead of typing, users are able to speak their keywords to the application which will be further transcribed to text and yield results accordingly.
## II. Objective:
The purpose of this lab assignment is a web application (Section b) that implements the Google Knowledge Graph API via Angular.
In regards to the requirements of this Lab assignment, our team is required to develop both of the applications via Angular to gain familiarity towards its unique components such as directives, modules, routes, services, and REST APIs
## III. Approach:
This application uses two main external components: Google Knowledge Graph API and the Web Speech API (compatible and tested with Google Chrome version >26). Google Knowledge API is used for retrieving results from user-entered queries in form of a JSON file. The extraction, processing, and displaying of results are executed merely on the client side. In other words, no server is involved in this web application, which will speed up the performance of results as the Google Knowledge API is a REST API which can be called right from the client side using Angular HTTP module.
Web Speech API is an additional speech recognition API that is used to transcribe the user’s spoken keywords to text. This API is recently developed and verified to be working functionally mainly on Google Chrome browsers with version 26 or higher, as long as permission to microphone access is granted. The original code for Web Speech API was retrieved from a public GitHub repository as a sample Angular project.
## IV. screenshots

app-routing.module.ts file that specifies the path to each component

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/Duy/Lab2/Documentation/Capture.JPG)

Component Import in app.module.ts

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/Duy/Lab2/Documentation/Capture1.JPG)

Component import in web-speech.module.ts

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/Duy/Lab2/Documentation/Capture2.JPG)

Variable declaration in google-kgsearch.component.ts

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/Duy/Lab2/Documentation/Capture3.JPG)

Main function for calling Google Knowledge Graph API and processing JSON results

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/Duy/Lab2/Documentation/Capture4.JPG)

Processing of JSON files and binding of values for front end display

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/Duy/Lab2/Documentation/Capture5.JPG)

Hide/show modal function that shows images of results

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/Duy/Lab2/Documentation/Capture6.JPG)

Start and Initialization Function for Speech Recognition feature

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/Duy/Lab2/Documentation/Capture7.JPG)

Functions that execute when words are transcribed, recognized, and processed.

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/Duy/Lab2/Documentation/Capture8.JPG)

Functions that execute when errors are detected, e.g, permission is denied

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/Duy/Lab2/Documentation/Capture9.JPG)

HTML code for speech recognition button and text input form

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/Duy/Lab2/Documentation/Capture10.JPG)

HTML code for result panel

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/Duy/Lab2/Documentation/Capture11.JPG)

We added some cool CSS features to our application. We created a slideshow in the background scrolling through multiple images. Below you can see snippets of the CSS code for that.

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/Duy/master/SlideShowCSS.PNG)

We also created a parallax effect for scrolling, allowing us to keep all the search results behind the same background picture, below you will find the CSS code as well as more CSS for the slideshow.

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/ParallaxCSS.PNG)

We needed to implement the CSS into the application, so we used the homepage to get that done.

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/ParallaxHTML.PNG)

## V. References:

[W3Schools](https://w3schools.com)

[Youtube Tutorials](https://youtube.com)

[JSFiddle](https://jsfiddle.net)

[Sample WebSpeech API Project](https://github.com/luixaviles/web-speech-angular)

----------------------------------------------------------------------------------------
# Snake Game
## I. Introduction:
For this lab, we were tasked with building the classic Snake game with Angular. On top of the basic game, we needed to include various different game modes and score tracking.  
  
The first part of our development process was learning the actual rules of the Snake game, as some of us hadn't played the game in a long time. This part was pretty fun, as we just had to play a bunch of Snake until we sort of "reverse engineered" the rules - the snake grows by 1 each time it encounters an apple and the game ends once the snake collides with either itself or the outside boundary. From there, it was as simple as extrapolating those set of rules into logic.  

One of the harder parts of the project was determining how the snake actually moved around. After observing several snake games, we were able to figure out that the actual head of the snake was the only part that ever actually had to move. This made things quite a bit easier. So, for the snake's body we devised something similar to a 'queue' structure - every time the snake moves, a new node (cell on the grid) is added to the front of the queue with coordinates corresponding to its new position, and the tail is removed. Once the snake was working correctly, it was as simple as building the rest of the logic around that.
## II. Objective:
The objective of this lab was to build a working version of the classic Snake game - complete with extra game modes (Classic, No Walls, Obstacles) - using the Angular framework.  

Building this game turned out to be a great use case for Angular and showed us how much easier certain types of applications can be when developed on a powerful framework like Angular. For example, Snake requires input from the user, which then needs to be processed and sent back to the UI - Angular makes this process simple. The app also required seamless communication between the various components, another thing Angular excels at. 
## III. Approach:
Once we had the logic we needed for the game to work like the original, we had to figure out how it all went together - so we created a flow chart. Through the use of a flow chart, we were able to figure out what components we would need and what functionality they should be responsible for.  

The first was the actual game board itself. For this, we decided to use a simple HTML table. With a table, we were able to create an interface that would represent the actual game board within the logic of the game dynamically. In the code, the board is represented as an array of arrays, with each position in the UI being bound to each position within the array.  

The snake's body is made up of an array of coordinates within the board. The fruit object also has corresponding coordinates. Each time the board updates, those coordinates are "drawn" onto the board, by selecting those positions within the board and changing their values to indicate that either a piece of the snake or a fruit is there. Before the board is actually changed, the new head position first needed to be validated. This was done by checking for collisions (making sure that the position isn't already occupied by another part of the snake or is out of bounds). If a collision is detected, the game is over, if not, the updated board is drawn.
## IV. Workflow
Since our group has 4 members, we decided to split the lab down the middle, with two of us working on each project. Within the Snake project, we decided that one of us would work on the UI while the other worked on the game logic. It ended up working out well, as we would comment our code and let each other know where we could hook into each other's code. We started by building a basic UI for testing and then developed the logic behind the game. Once we had a basic, working version, we started to add more features, testing after each. Once we were finished, we came back together and made tweaks on the project as a while until we were satisfied with it.
## V. Conclusion
Overall, this lab was fun and informative. On top of going more in-depth with Angular, we were able to experience what developing an application as a team was like. That was probably the biggest takeaway from this lab. We had to start by dividing the projects amongst our group and then come to a consensus about how we wanted to approach it. We also had to use git collaboratively, which was a new experience for some of us.
## IV. screenshots:

Game menu screen

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/OpeningMenu.jpg)

Game in normal mode

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/NormalMode.jpg)

Game in obstacle mode

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/ObstacleMode.jpg)

Game in wall mode

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/WallMode.jpg)

Game losing screen

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/LosingScreen.jpg)



