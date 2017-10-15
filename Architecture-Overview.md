### Purpose of Design
The purpose of this design document is to lay out the technologies being used within this app. It also outlines some of the challenges, designs, and architecture of the app. The main sections are the Stack, Design of UI and Web, Frontend and Backend. 

### Product Purpose
Sunday School, Ted Talks, Schools all suffer from the traditional lecture format with little interaction from students. Interactive lectures would increase attention and improve learning. Our engagement app, tentatively named InvolveMe, seeks to connect students to teachers. Teachers will be able to administer quizzes and get responses from the students.  Currently the best option for this issue  is iClickers.iClickers are inconvenient, under-featured, and archaic. They are forgotten at home, they only collect A-E answers, and you buy them for one class and never use them again .InvolveMe will solve these problems. It will be easy for both teachers and students to use. Teachers will be able to ask questions dynamically or prepare quizzes beforehand. Students will then join and submit their responses. Teachers can sort and display the results or save it for later to record grades. Eventually InvolveMe will have many features, such as theming, mass registration, and data analytic tools.InvolveMe will be a easy to use solution for teachers to increase their connection with their students. 

### UI Design
For our UI design, we are taking a mobile first approach. This means that the designs of every screen are simple, focus on the core tasks the user wants to accomplish, and are easy to convert using responsive design for both web and mobile.

For our primary color, the color blue has been chosen since blue is conveys the meaning of being trustworthy, and friendly.

Clickable prototypes through the UI can be discovered here: 
Teacher View: https://invis.io/6GDXSSRRJ
Student View: https://invis.io/8TDY6ITQF

# Web Design

### Teacher
When the teacher uses the webpage, they will first need to select the teacher option which will direct them to a login page. Once the teacher is logged in they will be able to create a course or create lesson. Once a lesson is created they can add questions. The questions can be multiple choice, true false or free response.

Once a lesson is creating the teacher can start a live session. When a question is presented the teacher, and end the poll when they want. Once the results are in they will be presented and show what percentage voted for each answer, as well as, the correct answer.  The teacher can all add a question in the spot.

### Student
A student at the homepage of the website will select the student option. Then they will input the session id, as given by the instructor, along with their name. They will receive a response back indicating they have successfully been added to the session. Then they will have a waiting page until the instructor opens up a question, at which time they will receive a push notification with the question and possible answers if it is multiple choice or true/false. After the student selects or types a response they will submit and their response will be recorded with the session id, the question id, and the student’s name. The student will then wait for another push notification and repeat the process.

# Frontend Design

