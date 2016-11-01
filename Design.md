#Use Cases

### Actor: User
* [Login (UC-0)](https://docs.google.com/a/csumb.edu/document/d/1TY97M2TnZrbgFv5rKjnBU7-hJ_EssvV-YcolMWglFeE/edit?usp=sharing): Keep track of movies they like and receive recommendations
* [Search (UC-1)](https://docs.google.com/a/csumb.edu/document/d/13f82lTfVp2cGnItWFFa8nL8m9AjlWPlO--y9JbtTjig/edit?usp=sharing): Find movies they like to personalize recommendations
* [Like (UC-2)](https://docs.google.com/a/csumb.edu/document/d/1drqhnBPvP80AeCDvUziWCOrUBHxRhMKvpBIPyrDxl1o/edit?usp=sharing): Consider this movie for how recommendations are decided
* Unlike (UC-3): Remove this movie from how recommendations are decided
* [Follow (UC-4)](https://docs.google.com/a/csumb.edu/document/d/1j4asJY-kDrPEN24VZY7rVEuIbDuBjtgkQS6KKG3SRBI/edit?usp=sharing): Add other users to set of friends to adjust recommendations
* Unfollow (UC-5): Remove other users from set of friends to readjust recommendations
* Direct Rec (UC-6): Directly recommend a movie to a friend  

### Actor: Administrator
* Delete User (UC-7): Delete unwanted account from system database
* Delete Movie (UC-8): Delete orphan movie nodes from system database

# Acceptance Tests

### Account Creation
* Given that I am on the login page and don't already have an account, when I create my account using my Google credentials I should be directed to the home page where there will be a list of popular movies and be prompted to like them to start getting movies recommended to me. 

### Search Movie
* Given that I am on the search page, when I enter Harry Potter in the search bar I should have all the Harry Potter movies returned to me.

### Like Movie
* Given that I am on a movie page, when I hit the like button the like button should change to unlike and I should get more movies like it recommended to me.

### Viewing Movie Details
* Given that I am on the home page, when I select a movie from my recommendations list I should be redirected to it's movie page and be able to see all of its details including the movie poster, title, rating, release date, actors, director, and summary. 

# UML Diagrams

### Class Diagrams
* [Database](https://drive.google.com/file/d/0Bzz24imkFp1MNnhGTHlCY2JGcWJZU0RQaTY5WktreEttd2t3/view?usp=sharing)
* [Data access object](https://drive.google.com/file/d/0Bzz24imkFp1MdlNYYkJEZ0hmNFk/view?usp=sharing)
* [Models](https://drive.google.com/file/d/0Bzz24imkFp1MMnZjTFhYWlQ4MzQ/view?usp=sharing)

### Sequence Diagrams
* [User likes movie](https://drive.google.com/file/d/0Bzz24imkFp1MZ3NWVDE3em5Gc0E/view?usp=sharing)
* [User recommends movie](https://drive.google.com/file/d/0Bzz24imkFp1MOTFQRjZteVJhdVU/view?usp=sharing)
* [User login](https://drive.google.com/file/d/0Bzz24imkFp1MUTBVZE5xLXM2c1U/view?usp=sharing)

### Mock Ups
<iframe src="https://mockingbot.com/app/0UQCm0GEF4eOJnEGNcPs2HMuLJk809p/embed" width="488" height="900" allowTransparency="true" frameborder="0"></iframe>