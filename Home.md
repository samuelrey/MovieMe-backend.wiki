Welcome to the MovieMe wiki!
# MovieMe
## Summary
Users receive recommendations based on the movies liked by other users with similar tastes.
## Team
Each member has a unique set of responsibilities in the development of this project, but will nevertheless contribute to the codebase.

Project Manager (Clarissa Vazquez-Ramos) : Maintain the velocity of the project by setting quantifiable goals.

Quality Assurance (Samuel Villavicencio) : Explore the risks at each stage of development including the integration of modules into the system.

Android Developer (Christian Martinez) : Build the client-facing application both in terms of logic and user experience.

Backend Developer (Hugo Argueta) : Focus on the development of the recommendation algorithm as well as the API.
## User Features
* Users can create accounts
* Upon account creation, users will be prompted to like at least 5 movies and answer a few questions based on their movie taste. Based on their answers, a few movies will be recommended to start off with.
* Users can search for movies
* Can search by keyword in movie title. Ex. “Harry Potter”. This should return a list of all Harry Potter movies.
* Can search by movie title. Ex. “Harry Potter and the Sorcerer’s Stone”. This should return that specific movie.
* Movies are recommended to users
* Movie recommendations are made to User A based on User B’s other likes given that they both like the same movie.
* Movie recommendations are made to User A based on movies that are similar to the ones they like (same director, same genre, same actors, etc.).

## Technology
* AWS Elastic Beanstalk
  * Application will be hosted on AWS and deployed with Elastic Beanstalk.
* AWS Elastic Compute Cloud
  * Application will be implemented in Java and ran within the AWS Cloud on an EC2 instance.
* Database
  * On search, movies will be retrieved with the Open Movie Database API (OMDb API).
  * Will use AWS DynamoDb (Titan Graph Database) to map users’ similar likes.
  * Will use AWS DynamoDb to keep track of users created and their encrypted passwords.
* Mobile Client
  * Will use Android Studio to develop the front end of the Android application.

## Midpoint Goals (27 OCT)
* Complete use case stories
* Complete Android application mockup
* Complete Android application user interface
* Design and implement API
* Design database schema
* Define unit tests

## Final Goals (1 DEC)
* Implement backend logic
* Implement database
* Implement Android application
* Define integration tests

## Risk Assessment
* Behind schedule
* Redesign recommendation algorithm to disregard other users.
* Switch to another database management system.
* Ahead of schedule
* Add filters for search results (year, director, actor, genre, etc.).
* Transition to a social media platform where users can follow each other and make direct recommendations. 
