## MovieMe API
Once the project is running locally, ie. `$ mvn spring-boot:run`, then the endpoints are as follows:

| Endpoint | Parameters | Required | Description |
| -------- | ---------- | -------- | ------ |
| [localhost:8080/movie/search]() | title | yes | Return a list of movies whose title matches a pattern. |
| [localhost:8080/user/search]() | name | yes | Return a list of users whose name matches a pattern. |
| [localhost:8080/user/view_likes]() | userid | yes | Return a list of movies like by a user. |
| [localhost:8080/user/likes]() | userid & imdbid | yes | Add a movie to the set of liked movies for a user. |