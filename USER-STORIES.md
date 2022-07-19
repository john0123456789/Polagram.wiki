# 1. Sign up
> **As a User, I want to create an account so I can use the website.**
* A link/button appears in the navigation for Sign Up (only when not already logged in)
* When clicking the link/button the user is redirected to a sign up form.
* After filling out the form and clicking a Submit button an account is created. 
* A message is displayed to the user indicating that the account has been created. (optional)
* The user is redirected to an appropriate page (determined by the developer)
* The user has some indication that the user is now logged in. 

# 2. Log in
> **As a User, I want to login with my previously created account so I can use the website.**
* A link/button appears in the navigation for Log In (only when not already logged in)
* When clicking the link/button the user is redirected to a login form. 
* After filling out the form with username and password and clicking a Login button the user is logged in.  
* A message is displayed to the user indicating that the user has successfully logged in (optional) 
* The user is redirected to an appropriate page (determined by the developer)
* The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 

# 3. Demo User
> **As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.**  
* A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
* When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
* The user is redirected as if they successfully completed the Log In form.

# 4. Log Out
> **As a logged in user I should be able to log out so that others won't be able to use my account without my permission.**
* A "Log out" button will appear when logged in that user can click to log out.
* There will be some type of visual indication showing successful log out.
* Once logged out, user will be redirected to home page.

# 5. Images
> **CREATE: As a logged in user I want to create new image posts so the world can see how awesome my life is.**
* When logged in there should be a button somewhere on the navigation bar for me to click to create new image posts.
* The button should take me to some type of form to create my post.
> **READ: As a logged in user I want to be able to view all my posts on my page with some type of organization i.e. organized from most recent.**
* There should be some type of home button on the navigation bar for me to click that will take me to my own profile page where I can see all the posts I have made.
> **UPDATE: As a logged in user I want to be able to edit any post that I made whether old or new.**
* There should be some type of edit button attached to the image post that I can click on that allows me to edit the description(text) associated with said image post.
> **DELETE: As as a logged in user I want to be able to delete any of my posts easily.**
* There should be some type of delete button attached to the image post that I can click on that allows me to delete the post with ease, but it should ask me if I want to proceed with the deleting of the post in case pressing the delete button was an accident.

# 6. Likes
> **CREATE: As a logged in user I should be able to show that I like a post with some type of indicator like a like button.**
* There should be some type of `Like` button associated with each created post that I can click on if I deem the post worthy of my liking.
> **READ: As a logged in user I should be able to see how popular a post is with some type of indicator like a like counter that goes up with every like.**
* There should be some type of like counter attached to the image post that shows me how many people have liked said post and what users liked said post.
> **UPDATE: As a logged in user I should be able to change my mind and "unlike" a post that I previously liked.**
* The `Like` button should have some kind of indication that tells me I have liked the post, and when I want to unlike the post for whatever reasons I may have I can click on the `Like` button again and there should be another indication that shows me that the post has been unliked.

# 7. Comments
> **CREATE: As a logged in user I should be able to post comments on any image post to further express my opinion or to just say hello.**
* There should be some type of `Comment` button attached to the image post that I can click on that will bring up some type of text area field and a `Submit` button for when I am done inputting my comment.
> **READ: As a logged in user I should be able to clearly see comments on image posts.**
* There should be comments attached to image posts that are displayed clearly for me to see.
> **UPDATE: As a logged in user I should be able to edit my comment in case I made some type of typo or want to change what I said.**
* There should be some type of `Edit` comment button attached to comments that I made so that I can edit my comment whenever I want.
> **DELETE: As a logged in user I should be able to completely delete my comment on an image post quickly and easily.**
* There should be some type of `Delete` comment button attached to comments that I made and a confirmation of whether or not I truly want to delete said comment.

# 8. Following/Photo feed
> **READ: As a logged in user I should be able to see who is following me as well as some type of photo feed from people that I follow.**
* There should be some type of `Followers` button in the navbar that takes me to a page that shows all my current followers.
* There should also be some type of `Home` button in the navbar that takes me to my home page where I can view all the recent/trending posts from people that I chose to follow.