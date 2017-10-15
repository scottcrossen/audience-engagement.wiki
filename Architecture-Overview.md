Audience Engagement 
Architecture and Design
Purpose of Design
The purpose of this design document is to lay out the technologies being used within this app. It also outlines some of the challenges, designs, and architecture of the app. The main sections are the Stack, Design of UI and Web, Frontend and Backend. 
Product Purpose
Sunday School, Ted Talks, Schools all suffer from the traditional lecture format with little interaction from students. Interactive lectures would increase attention and improve learning. Our engagement app, tentatively named InvolveMe, seeks to connect students to teachers. Teachers will be able to administer quizzes and get responses from the students.  Currently the best option for this issue  is iClickers.iClickers are inconvenient, under-featured, and archaic. They are forgotten at home, they only collect A-E answers, and you buy them for one class and never use them again .InvolveMe will solve these problems. It will be easy for both teachers and students to use. Teachers will be able to ask questions dynamically or prepare quizzes beforehand. Students will then join and submit their responses. Teachers can sort and display the results or save it for later to record grades. Eventually InvolveMe will have many features, such as theming, mass registration, and data analytic tools.InvolveMe will be a easy to use solution for teachers to increase their connection with their students. 
Stack
(Adam)



UI Design
For our UI design, we are taking a mobile first approach. This means that the designs of every screen are simple, focus on the core tasks the user wants to accomplish, and are easy to convert using responsive design for both web and mobile.

For our primary color, the color blue has been chosen since blue is conveys the meaning of being trustworthy, and friendly.

Clickable prototypes through the UI can be discovered here: 
Teacher View: https://invis.io/6GDXSSRRJ
Student View: https://invis.io/8TDY6ITQF
Web Design
Teacher (Kathryn)
When the teacher uses the webpage, they will first need to select the teacher option which will direct them to a login page. Once the teacher is logged in they will be able to create a course or create lesson. Once a lesson is created they can add questions. The questions can be multiple choice, true false or free response.

 Once a lesson is creating the teacher can start a live session. When a question is presented the teacher, and end the poll when they want. Once the results are in they will be presented and show what percentage voted for each answer, as well as, the correct answer.  The teacher can all add a question in the spot.




Student (Alise)


A student at the homepage of the website will select the student option. Then they will input the session id, as given by the instructor, along with their name. They will receive a response back indicating they have successfully been added to the session. Then they will have a waiting page until the instructor opens up a question, at which time they will receive a push notification with the question and possible answers if it is multiple choice or true/false. After the student selects or types a response they will submit and their response will be recorded with the session id, the question id, and the student’s name. The student will then wait for another push notification and repeat the process.
 


Frontend Design
React
Our views will be handled by React, which uses a component based system. Therefore our app will be modular which will decrease code duplication. It will also have better performance since it will update only the components affected by a state change.
Redux
As opposed to the typical MVC architecture, we’ll be using flux concepts implemented through Redux. This design enforces a unidirectional data flow in which a user’s actions trigger a response which is sent to a reducer. The reducer updates the store containing the application state. The new state defines what is seen in the user interface and this cycle continues as the user interacts with our app. An instructor’s action will also trigger a response that will update the view and store of the students who are signed into the course, and the student’s response to questions will be likewise update the the instructor’s view and store.
Routing
To handle the routing in our app, we’ll be using React Router. React Router performs client-side routing. This means that instead of making a get request on each view change, React will essentially swap out the the components to be rendered. This buys us faster load times, slicker UI animations, and eliminate re-downloading content. A typical issue is that all the loading for the app is front-loaded. We will combat this by using code splitting (incremental downloading) to avoid the upfront costs. Consequently, we will be able to gain the benefits of client-side routing while mitigating its cons.
Flow Integration
We’ll be integrating Flow into our project to help manage our coding. Simply put, Flow is a static type checker that performs error checking throughout the building. It can be integrated into editors to catch errors as they’re typed but was created mainly to run as a server to catch errors incrementally after saves using the command line. By using Flow we should be able to save time and improve the long-term readability of our growing codebase.
Backend Design
Overview
Our app uses a google service called Firebase. Firebase is a consolidated set of web development tools whose flagship product is a real-time database. This service is self-contained and supersedes the need for custom APIs and backend services. Though it is possible to make API calls to a firebase endpoint associated with our product, the majority of client communication will be made through a javascript interface pre-configured to manage port communication to the central data store in real-time. The first iteration of the app will not include authentication. However, subsequent generations will make use of the Firebase centralized token and authentication system which guarantees unique identification across multiple providers (Facebook, Google, etc.)
Details
Database
In accordance with Firebase practices, the database will be non-relational and be modelled as a set of rules governing correct relations and object forms found within. There will be two main root objects called “sessions” and “lessons”. Lessons will include questions and valid responses. Sessions will include a pointer to a lesson and submitted responses. The following UML depicts this relation:
Rules will be structured using Firebase’s ‘.validate’ syntax and read/write permissions will have top-level, global permissions set to ‘true’.
Connecting
The correct method of connecting to our database can be found in Firebase’s documentation. Note that this project will not use the traditional form of HTTP responses/requests. Instead, this project will follow the linked-to tutorial in an essentially verbatim manner. Note that this form of database access will still return values in the form of JSON. Complexity will be added upon integration with Redux. https://firebase.google.com/docs/database/web/start 
Authentication
Additionally, future versions of this application will allow for permissions to be attached to certain database objects. This will make it possible for responses to be paired with users and also for certain database paths to be kept private if users do not have an invitation. To make this happen, Firebase’s authentication APIs will be used so that users can validate their identity using any number of providers including Facebook, GitHub, and of course Google. This project will not need a custom user database and will instead use this service coupled with an admin API where necessary to check for valid tokens. Because of this, authentication will be localized to the client-size app only - no backend service will be needed.
