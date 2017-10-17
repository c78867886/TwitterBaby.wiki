### Sign Up Component
**Input Field:** username, email, first name, last name, password

* **User name rule**: required, [\\w\\-\\s\\/+. It cannot contain charactors like ‘@’, ‘*’ etc.
* **Email:** required, must follow email format.
* **First name**: required, [\\w\\-\\s\\/+, It cannot contain charactors like ‘@’, ‘*’ etc.
* **Last name:** Optional
* **Password:** required, min length 6, max length 16.

Any rule is broken, a red error message will be displayed on the screen and [Sign Up] button will be invalid(became to gray color). When the user corrects the inputs for these forms, the error messages disappear.

If sign up is successful, the input data will be stored in the Mongo DB in the backend. Then the web page will navigate to the login web page after three seconds.


### Log in Component
**Input Field:** email, password
If log in failure, a red error message will be displayed on the screen.
If log in successfully, the user will be navigated to the user's homepage.
