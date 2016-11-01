## Meeting 1
* Establish who will be working on each aspect of project.
* Research into technologies we would like to use.
* Explore Pivotal Tracker

## Meeting 2
* Discuss technologies we would like to use.
* Decide on which seem the best so far.
* Begin User Stories and Use Cases.
* Image of Diagram from meeting


## Meeting 3
* Explore Mock up options for presenting UI ideas for android application
* Create Rough Sketch of what we want each page to look like on the application.
* Assign pages to group members to maintain even work division.

## Meeting 4
* Discuss and Reflect on First Sprint.
* Define what went well and what went not so well.
* Revisit Pivotal Tracker to define goals for next Sprint.
* Create [Slack](https://movie-me.slack.com/) channel to allow for better communication among group members.


## MovieMe API
Once the project is running locally, ie. `$ mvn spring-boot:run`, then the endpoints are as follows:

| Endpoint | Parameters | Required | Description |
| -------- | ---------- | -------- | ------ |
| [localhost:8080/movie/search]() | title | yes | Return a list of movies whose title matches a pattern. |
| [localhost:8080/user/search]() | name | yes | Return a list of users whose name matches a pattern. |
| [localhost:8080/user/view_likes]() | userid | yes | Return a list of movies like by a user. |
| [localhost:8080/user/likes]() | userid & imdbid | yes | Add a movie to the set of liked movies for a user. |