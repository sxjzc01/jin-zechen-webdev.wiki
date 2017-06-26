This is the testing page. It introduces how to user my project.

Log in this url first: https://zechen-webdev.herokuapp.com/.
Then click the database project page.(This is for now, I will move my project to the project link before the due of this project)

The second thing is log in by using an existing user information or register a new one. Then you will go to profile page.
![](https://github.com/sxjzc01/jin-zechen-webdev/blob/master/profile.png)

From the profile page, the users can go to the search page. They can search movies by its name. On the right part, the user can click the comment page, which direct the users to a page where they can add their comments to the chosen movie.
![](https://github.com/sxjzc01/jin-zechen-webdev/blob/master/searchmovie.png)
![](https://github.com/sxjzc01/jin-zechen-webdev/blob/master/addcomments.png)

From the profile page, the users can also go to the friend list page, they can add a user as their friend by using that user's id. The user can find that user's id from the movie comment page. In this way, they can add those people who have the same interests as their friend
![](https://github.com/sxjzc01/jin-zechen-webdev/blob/master/follow.png)

From the profile page, the administrator can go to the admin page, from where they can edit other users or delete them.
![](https://github.com/sxjzc01/jin-zechen-webdev/blob/master/admin.png)





The final version:

Go to zechen-webdev.herokuapp.com and click project.

The anonymous users can stay at the home page or click the anonymous button to go to the search page, unless they login. In the search page, they can search movies by movies' name, but they can't see any detailed information.

The users can login or register a new users to enter the profile page. From here they update their own information or unregister this user(be careful about this button).

They can also go to different pages:

1. Postings and favorite movies. They can create and modify their own website and postings here(This part is similar to the assignmetn). They can also see the detailed information about the movie they add to their favorite movies list.(You need to go to search movie page to add movies to your favorite movie list)

2. Search movies. Users can search movies information in this page by using the movies' name. Then the users can add comments to the movies they search or add the movies to their favorite movies list.

3. Friends: After viewing the comments that other users made to movies, the users may find other users who share the same interests. Therefore, they can follow those users by using their userId. After following a friend, the users can view their friends' postings and favorite movie lists, but they cannot modify this information. (After following friends, you need to refresh the page manually. That is a bug that I didn't fix.)

4. log out: log out and go back to the home page.

5. update: Update the information.

6. Unregister: delete this user(be careful about this button).

7. admin: Only the users with admin roles can see this button. They can click this button and modify the registered users' information or promote them to be admin.