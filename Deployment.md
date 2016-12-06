## MovieMe API
| Endpoint | Parameters | Required | Description |
| -------- | ---------- | -------- | ------ |
| [35.160.154.211:8080/movie/search?property=property&value=value]() | title | yes | Return a list of movies whose title matches a pattern. |
| [35.160.154.211:8080/user/search?name=name]() | name | yes | Return a list of users whose name matches a pattern. |
| [35.160.154.211:8080/user/view_likes?userid=userid]() | userid | yes | Return a list of movies like by a user. |
| [35.160.154.211:8080/user/likes?userid=userid&imdbid=imdbid]() | userid & imdbid | yes | Add a movie to the set of liked movies for a user. |
| [35.160.154.211:8080/movie/recommendations?userid=userid]() | userid | yes | Return a list of a user's recommendations. |