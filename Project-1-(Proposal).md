This is the proposal of my web-dev final project.

The API that I am interested in: OMDB API.
Description: The OMDb API is a restful web service to obtain movie information; all content and images on the site are contributed and maintained by our users.

Description for my project:

Problem statement: How can people find the information about the movies that they are interested in easily, such as the release time, comments and IMBD score?

Solution: I can design a website application that can allow people to access to the information of the movies that are on show. This website provides a filter that will only show the kind of movies that the users are interested in. It can also recommend movies that meet the desire of the users. The users can also see the comments and the score of those movies and then decide whether they will go to watch those movies or not. This website also provides the information about the theaters’ positions and the user can search for the theaters that are nearest to them. 

There are three domain objects: Movie, Theater, and Comments.

There are three potential human users: Users, who want to watch movies, directors, and website managers.

Goal for Users:
Users: These users can find out what movies they might want to watch easily. They can also see the comments of those movies and search for the theaters that will show the movies.
Directors: they can add description about their own movies in this website. They can discuss their ideas of their movies here.
Website managers: They can manage the website and edit the information shown in this website.

Relations with other users:
Users: They can see the idea of those directors and find out whether they are interested in those movies or not. They should follow some rules of this website. For example, they should slander those directors. The website manager can ban them from using this website if they don’t behave politely.
Directors: They can discuss their idea with people who watched their movies and improve their directing skills. They also should behave well in this website. The website manager can ban them from using this website if they don’t behave politely.
Website managers: They should maintain and edit the website. They can also be users. They should supervise the users and directors.

Relations with domain objects:
Users: They watch movies and can find out the nearest theaters.
Directors: They direct movies and see the comments about their movies.
Website managers: They can also watch movies. They can get information from theaters and post them on this website. 

Relations about domain objects:
Movies are shown in different movies. Its actors also decide whether this movie is popular or not.
Comments affect whether a user will watch the movie or not. The theater will provide the information about those comments. Their managers will arrange the schedule based on comments. Users are the customers of theaters.



Final version: My website allows the registered users to search movies and add comments to different movies. They can also add movies to their favorite movie list. They can create their own posting(This part is similar to the assignment). The users can also add other users as their friends. They can see their friends postings and movie lists, but only the owners can modify their own postings. 
The Admin users can do all the things listed above. Besides, they can also edit user information and promote other users to be admin user. 
The anonymous user can only search movies.
