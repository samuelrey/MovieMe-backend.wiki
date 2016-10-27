#Use Cases

## Actor: User
* [Login (UC-0)](https://docs.google.com/a/csumb.edu/document/d/1TY97M2TnZrbgFv5rKjnBU7-hJ_EssvV-YcolMWglFeE/edit?usp=sharing): Keep track of movies they like and receive recommendations
* [Search (UC-1)](https://docs.google.com/a/csumb.edu/document/d/13f82lTfVp2cGnItWFFa8nL8m9AjlWPlO--y9JbtTjig/edit?usp=sharing): Find movies they like to personalize recommendations
* [Like (UC-2)](https://docs.google.com/a/csumb.edu/document/d/1drqhnBPvP80AeCDvUziWCOrUBHxRhMKvpBIPyrDxl1o/edit?usp=sharing): Consider this movie for how recommendations are decided
* [Unlike (UC-3)](): Remove this movie from how recommendations are decided
* [Follow (UC-4)](https://docs.google.com/a/csumb.edu/document/d/1j4asJY-kDrPEN24VZY7rVEuIbDuBjtgkQS6KKG3SRBI/edit?usp=sharing): Add other users to set of friends to adjust recommendations
* [Unfollow (UC-5)](): Remove other users from set of friends to readjust recommendations
* [Direct Rec (UC-6)](): Directly recommend a movie to a friend  

## Actor: Administrator
* [Delete User (UC-7)](): Delete unwanted account from system database
* [Delete Movie (UC-8)](): Delete orphan movie nodes from system database

## MovieMe API
Once the project is running locally, ie. `$ mvn spring-boot:run`, then the endpoints are as follows:

| Endpoint | Parameters | Required | Description |
| -------- | ---------- | -------- | ------ |
| [localhost:8080/movie/search]() | title | yes | Return a list of movies whose title matches a pattern. |
| [localhost:8080/user/search]() | name | yes | Return a list of users whose name matches a pattern. |
| [localhost:8080/user/view_likes]() | userid | yes | Return a list of movies like by a user. |
| [localhost:8080/user/likes]() | userid & imdbid | yes | Add a movie to the set of liked movies for a user. |