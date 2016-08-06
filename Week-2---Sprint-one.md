# Stage II - Setup basic application

## Basic requirements
To finish application entry with psychological assessment, this includes designing of the landing page (Menu), sign-in and sign-up, psychological assessment with results display, and application theme.

## Backend

* Create routes for existing functions
* Create request handler to handle routes and transfer requests to controllers
* DRY out and refactor existing code in controllers/index.js
* Write unit tests to make sure functionality works
* Use travis for integration testing
* Use lint to control styling
* Use gulp to test and check code before deployment


* Write a function that will take assessment answers and produce metrics results based on these answers
* Find a way to take these answers and attach them to user
* Write a way that will track the user progress if the assessment was taken on multiple occassions.
* Write a function that transforms input password into hash that can be stored on the user schema and a token based authentication.

* Write tests with at least 50% coverage

## Backend - Database

* Update schemas to reflect assessment answers


## Frontend
* Choose a theme (ready made or created) with UX design to choose from. Including colors, layout, fonts, navigation.
* Finish assessment questions with final page that redirects to results and/or signup page
* Design a results page that grasps results for a specific user and displays them on the screen
* Design signin/signup forms with image upload
* Write tests with at least 50% coverage

## Bonus
* Add feature to create assessment/ edit assessment (?)
* Allow users to use facebook/gmail/twitter/linkedin sign up
* Create a user profile page that displays user basic information with assessment results graphical presentation
* Create a one stage matching game

## Advanced
* Incorporate measuring metrics in game, store in user profile, and allow tracking of progress
* Make game multi stage
* Create center profile page/ and teacher profile page