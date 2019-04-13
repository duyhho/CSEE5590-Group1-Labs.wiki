# CSEE 5590
## Assignment: Lab 3
## Team Details:

### Name: Duy Hoang Ho Class ID: 7

### Name: Tonderai Kambarami Class ID: 8

### Name: Cameron Knight Class ID: 12

### Name: Evan Wike Class ID: 32
---------------------------------------------------------------------------------------
## Projects:
### [User Management Application (Angular)](#user-management-application-angular)

### [User Management Appplication (Mobile)](#user-management-application-mobile)

***

## Demo Video:

----------------------------------------------------------------------------------------

## Languages/Frameworks
* HTML, CSS, SCSS, JavaScript
* MongoDB, Express.js, Angular2 (TypeScript), Node.js (MEAN Stack)
* Material2

----------------------------------------------------------------------------------------
# User Management Application (MEAN Stack)
## I. Introduction
The entry point to our web app is a login screen. This screen contains a simple form, containing fields for the user's username and password. Once the form is filled out with the user's account details, they can then hit the 'Login' button which will submit the form to the backend, where it is then authenticated. If the authentication is successful, the user will then be taken to their account page. If the authentication fails, the user will not be able to login. If the user hasn't registered an account yet, they can click the 'Register' button, where they will be taken to the user registration page.  

The user registration page contains another form, with fields for their username, email, first name, last name, password, an image URL for their profile picture, and a description of the user. All of the fields are subject to some form of validation. For example, the email field will check to make sure the specified email is a valid email address, and the username and password fields will ensure that the user's username and password are at least 5 characters in length. All of the fields are required. The last step in the validation process is to check to make sure that the specified email is not already registered to another user in the database. Invalid fields will display an error message below the field in question. Once all the fields are valid, the user may proceed to register their account. Once registered, their account details are hashed and stored in the database, and the user is sent to their account page.  

On the account page, users can see their account information and edit it if they wish by clicking the edit button. The edit button will take the user to an edit screen. The edit screen contains a pre-populated form with their account details. Here, users can change their account information and update the database, or cancel.  

Both the account and edit pages are exclusive to logged in users. All user information is stored securely in our MongoDB database. The backend portion of this project was implemented as a separate project, and handles all requests from the client.  

The final component in our app is the navigation bar. The navigation bar allows users to navigate to different pages and behaves differently depending on whether or not the user is currently logged in. For example, if the user is logged in, it will contain a 'Logout' button and a link to the user's profile page - neither of which will not render if the user is not logged in.

## II. Objective
We were tasked with developing a User Management Application with the following characteristics:
* Allow users to register
* Allow users to save their data
* Allow returning users to login and logout
* Keep a logged in user's session alive between page visits
* Create exclusive pages for logged in users
* A UI that responds differently depending on whether or not the user is logged in
* Use the MEAN stack 
## III. Approach
We separated this task into two separate projects, the client and the backend.  

For the client, we chose to use Material2, Angular's component infrastructure utilizing Google's Material Design standards. This made developing the front end significantly faster. Next, we decided on what components we would need for the client, and drew up a flowchart detailing how all of the components would interact with one another and the backend. We also decided to use Angular Router to allow for multiple pages. This, along with the form validation, was probably the hardest part of the project. This is because, with routing, you have to create a service to allow components to share data between one another.  

For the backend, we created an [Express](https://expressjs.com) app running on [NodeJS](https://nodejs.org) with [Mongoose](https://mongoosejs.com) used to interface with [MongoDB](https://www.mongodb.com). The backend uses [JSON Web Tokens (JWT)](https://jwt.io) to manage user sessions, and [Passport](http://www.passportjs.org) with the [passport-local](https://github.com/jaredhanson/passport-local) strategy for user authentication.

## IV. Screenshots
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/login-with-nav.png)  
_Login screen, showing navigation for users before they login._  
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/login-validation.png)  
_Login validation_  
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/login-html.png)  
_HTML for the Login component_  
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/login-ts.png)  
_TypeScript for the Login component_  
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/logged-in-navbar.png)  
_The navigation bar for logged in users_  
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/signup-validation.png)  
_The register component with validation. Displayed when the users click the register button on the login screen_ 
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/register-html.png)  
_HTML for the register component_  
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/register-ts.png)  
_TypeScript for the register component_  
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/profile-component.png)  
_The user profile component after login_  
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/edit-profile-component.png)  
_The edit profile component, populated with user's current account information_  
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/edit-profile-2.png)  
_Edited user profile_  
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/profile-changed.png)  
_Updated profile component_  
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/routing.png)  
_Routing_  
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/user-model.png)  
_User model_  
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/user-service.png)  
_User service_
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/user-service-2.png)  
_User service continued_  
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/api-service.png)  
_API service_  
***
![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Task1/auth-service.png)  
_Authentication service_
  

## V. References

----------------------------------------------------------------------------------------
# User Management Application (Mobile)
## I. Introduction

This is also a mobile user management application that replicates a university student account login application where students can sign up and sign in with their personal information. Moreover, they also have a choice of logging in with their current Google Login username. 

Afterwards, users are capable of editing their personal information (such as name, age, university, major, phone number) that they first signed up with, or the information that is missing from the Google Profile.
## II. Objective

The purpose of this application is to build a basic user authentication system on Android. All authentication should be accurate and straightforward and there should be a mechanism for checking whether the credentials such as the username/email address/Google account are valid or not (validation process). 

If conditions for a proper account registration are not satisfied, the validation process should affirmatively halt the signup process and thereby prevent the user from continuing with the inappropriate credentials.
Furthermore, user’s entered information is expected to be stored properly in a database in order to be retrieved and displayed whenever the user logs in at another point in time. Along the same line, all the edits of the information should be updated accordingly and accurately reflected once the user is redirected to the main page.

This application will contain two main features:
* Sign Up/Authenticate a new account via an email address.
* Sign Up/Authenticate an existing Google username.

## III. Approach
Both authentication mechanisms are implemented with Google Firebase authentication feature (Auth object) but with different options. The first feature needs activating the email/password feature of Firebase authentication while the latter needs the Google Social Login feature instead.

The email/password feature contains the signup and signin methods that will help authenticate and register users conveniently.

The Google Social Login will help expedite the sign up process because users are allowed to proceed with their existing/current Google account without having to go through the registration process again.
All the user’s entered information (such as name, age, university, major, and phone number) is stored in the Firestore database, the latest version of Google Firebase’s real-time databases. Before Firestore, our other applications tended towards the initial version of the Firebase database, which was called Realtime database. However, Firestore is more intuitive, object-oriented, and performance-oriented. Getting familiar with Firestore will help in the long run.
Records are stored in a document under the user account’s ID, which is uniquely created for every single user, regardless of which login mechanism (regular/social) is activated. 

For example, when user bobsmith@yahoo.com signs up successfully, his account will be given an ID “_f12saZsow0_”, which will then be used as an entry to the database document. Each document will contain JSON-formatted list of objects such as name, age, university, major, and phone number. This mechanism of storing information under user’s ID instead of user’s username will make sure records are indeed unique and generally avoid  any faulty behaviors from the false-positive authentication situations.
 
## VI. Screenshots

Separate Activity for Google Login (a separate pop-up screen with the default google login screen will ask user to sign in with the current credentials)

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Capture0.JPG)

Main function that’s in charge of signing the user in with Google login. If the authentication is successful, a callback function is then executed -> updateDB(user) where the user is the returned user object.

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Capture1.JPG)

updateDB function that either updates current user information to the document in Firestore, or create a new document in the Firestore if the user just signs in for the first time

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Capture2.JPG)

Profile image and User profile display

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Capture3.JPG)

LogOut() that is used in both authentication cases

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Capture4.JPG)

getUserInfo() function will take care of retrieving user object from the Firestore database. If successfully, it will pass the returned object to another function for display and presentation

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Capture5.JPG)

Main function that displays the forwarded user object onto a list view on the front end.

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Capture6.JPG)

Profile image. If an image is selected from the phone, this will save the URI and upload it to Firebase Storage.

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Capture7.JPG)

This will process the image, upload it to Firebase storage, and display it in the user’s main page.

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Capture8.JPG)

This function verifies user’s credentials

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Capture9.JPG)

This function listens to any state change (not signed in vs signed in) and redirects accordingly.

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Capture10.JPG)

This function (although having the same name as the applychanges for profile image function) is responsible for credential validation process such as username is not in form of an email address, or password is not long enough, there is a blank/unfilled textbox.

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Capture11.JPG)

This function ensures that the latest user-entered information is updated and reflected properly in the application

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Capture12.JPG)

Firebase Authentication Dashboard

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Capture13.JPG)

Firestore’s document database

![](https://github.com/benamreview/CSEE5590-Group1-Labs/blob/master/Lab3/Documentation/Capture14.JPG)


## V. References:

[Firestore Tutorials](https://firebase.google.com/docs/firestore/quickstart)

[Glide Library for Profile Image](https://github.com/bumptech/glide)


