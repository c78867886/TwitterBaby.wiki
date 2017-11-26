### Function: Show/Edit Comment  for tweets <dilog, show in real time>
This function allows users to show and post comments for tweets.
- One [show comments] icon button at the bottom of the tweet card can be triggered to open a dialog. 
- The dialog will show the tweet in the top, the text area in the middle, the comment list in the bottom.
- The text area in the middle is used for adding a comment.
- If a comment is added, the new comment will show in comment list immediately.

***
### Function: User profile
- Navigate to the user profile webpage by clicking the right-up corner button [user profile].
- In the user profile webpage, user info will be displayed.
- [Edit Profile] button which is on the right side of the webpage allows users to edit their profiles.
- A pop-up dialog will be triggered after clicking the [Edit profile] button.
- First Name, Last Name, Email, Bio are allowed to change/update.

***
### Function: Sign Up
**Input Field:** username, email, first name, last name, password

* **User name rule**: required, [\\w\\-\\s\\/+. It cannot contain charactors like ‘@’, ‘*’ etc.
* **Email:** required, must follow email format.
* **First name**: required, [\\w\\-\\s\\/+, It cannot contain charactors like ‘@’, ‘*’ etc.
* **Last name:** Optional
* **Password:** required, min length 6, max length 16.

Any rule is broken, a red error message will be displayed on the screen and [Sign Up] button will be invalid(became to gray color). When the user corrects the inputs for these forms, the error messages disappear.

If sign up is successful, the input data will be stored in the Mongo DB in the backend. Then the web page will navigate to the login web page after three seconds.


***
### Function Log in Function
**Input Field:** email, password
If log in failure, a red error message will be displayed on the screen.
If log in successfully, the user will be navigated to the user's homepage.

***
### Function: Search Friend
**Input Field:** friend's username
If friend searched is in the database, the page will show the user's home page.
If friend searched is not in the database, the page will be a 404 not found page.