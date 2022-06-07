# Splash Page
## GET "/"
* check for session cookies 
* if not logged in, display the login form
* if the user is logged-in display the feed

# User Profile
## GET "/users/username"
* check the database for a username that is unique

# User EDIT/VIEW Profile
## GET/POST "/users/username/edit"
* displays a form to edit user profile

# Viewing a Tweet
## GET "/tweet/:id"
* Will show a separate page with the tweet, user profile info, post info(date and time), and its likes and comments, retweets