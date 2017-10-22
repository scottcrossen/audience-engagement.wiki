Audience Engagement Test Plan


Objectives
The overall goal of the Audience Engagement project is to deliver a flawless experience to the end-user such that the overall application can be operated with ease. Though much of our effort in achieving this will be focused in user experience and app design, it is still important to ensure proper component functionality for every system and subsystem component included in the project. To do this, a multi-faceted test plan will be employed to guarantee correct application design. This document provides the description of the testing that will occur throughout the development cycle and a detailed analysis of that process.

This test plan will be geared toward building a robust system that allows for easy regression and system testing whenever new components are added. Additionally, a major standard that this test plan will be designed towards is the possibility of adapting the platform to continuous integration in the future as needed.

Three major emphases will be observed throughout the testing cycle: reliability, performance, and functionality. These are described in detail below. Additionally, testing will be divided into two major types: internal and external. Finally, this plan also outlines anticipated schedule, risks, and user-acceptance criteria.

Scope (explain that we are just testing web, on chrome and mobile browsers?)
This test plan will be broad in both user and component testing. The Audience Engagement application is completely designed as a web-based client and has hardly any backend code. Moreover, because of the ubiquitous nature of HTML and Javascript, our code will need to be tested on both mobile and desktop web browsers. Different major browsers will need to be tested including chrome, firefox, and edge. Individual React components will be tested on a unit framework. Type-safety in these components will be checked at precompile time. Overall, everything from base code lines to user experience on various devices will be tested.



Reliability
To ensure that our product can have to desired results and be used to connect audiences for any occasion it needs to be very reliable.  Reliability, in this case, means that our product must work every time for a variety of different devices.  If our product only works on a single device, then we are not meeting the standard of reliability because only a small fraction of people will be able to access it.  To ensure that our product is reliable, we will constantly be checking the functionality of the product on numerous devices.  A failed reliability check means that any feature on any of our “test devices” does not work.

Performance 
There are a few different parts of performance that we will need to test on both the student and instructor side. We need to ensure that our application is fast. If we take more than a second to respond to the user our application is too slow. Our application is mostly front-end work and thus should not lag. To test this, we will have tests that hit our service and record how long it takes to respond. Another way we will test this is through load testing to ensure that when many users use our application they will not cause the system to lag. Our application is designed for hundreds of users to user the website at a time. We need to ensure that when many users use our website it can handle the load. We will have tests that will run periodically and hit our service at a high rate. 


Functionality
As features are added, the code will need to have unit tests testing the functionality of the new feature.  Before any new features or code is added, it must pass all the current unit tests to make sure it has not broken any other features.  In code reviews, the function adding code should be reviewed as well as the unit tests, making sure they are present when needed and that they are properly tested.  These features also need to be checked to make sure they follow the specified features and functionality of the requirements document.

Internal Testing (Neil)
As we plan the features to be developed, the Project Manager and Chief Architect will collaborate on the definitions of a working feature. The QA Managers in the student and instructor sections of the app will determine the tests that determine the defined features work. The tests will be implemented by the developers during our development stages. These tests are a bare minimum requirement to be merged in with our master branch, so they will be run during development and before every release as regression tests.

External Testing
In addition to the regression tests to be ran at every iteration, we also need test the interactions between components (such as between the teacher-side component and the database) that can normally only be done on a live system due to a database needing to be actively running. These tests will normally be done by hand to see if data is flowing properly between components, such as by setting up a session and seeing if it is visible. 

Testing Schedule Plan (Rachel)
	We will begin by running User-Acceptance Tests on the invision mockups. This will allow us to code an app that the user will want to use. After that we will be in a continuous cycle of internal and external tests. Every new feature we develop we will run regression tests on the existing code. We will run new specific tests on each section. When we hit mid project and have a product to show, we will run user-acceptance tests again to verify that the product we are developing is still wanted. Then we will continue to go back and run internal unit tests and integration tests as we develop more. When we have a minimum viable product, we will run user acceptance tests on the product. 

Risks
As the size of our app grows, the complexity will grow exponentially. The effect of not testing properly will yield a fragile or broken app. As we build the project, we intend on minimizing the risk by planning tests during conception, implementing tests throughout development, and running the tests before merging code with the existing codebase. While conceptually creating and writing tests, we need to ensure that the tests accurately represent the state of the app. Many tests that pass, but don’t properly reflect the state are ineffective since they don’t give relevant information. Although numbers aren’t everything, we still need to make sure we have enough tests to verify we have proper coverage.


User-Acceptance Testing (Mitch)
The basic principles of a good user experience include when a product is usable, useful, efficient, effective, learnable, memorable, accessible, and desirable. Our internal and external testing mentioned above will determine if our product is efficient and effective. Our user testing will focus on the remaining principles.

For our project, we have two primary user groups: teachers, and students. We will conduct 15 minute usability tests with 5 participants from each group for our low-fidelity prototype, and our high fidelity prototype. The low fidelity prototype has been created through Sketch and InVision, and can be accessed here:

Teacher View: https://invis.io/6GDXSSRRJ
Student View: https://invis.io/8TDY6ITQF

The high fidelity prototype will be the current state of our coded project halfway through the project timeline.

A test script will be created along with specific tasks and interview questions. These tasks and questions will be based off the format from the Google Ventures Sprint process. Repeated patterns and insights from both testing sessions will be recorded, and synthesized, and then presented to the project manager. The project manager will then make key decisions regarding how to implement these insights while staying on our project schedule.
