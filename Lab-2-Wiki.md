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

## II. Objective:

## III. Approach:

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



