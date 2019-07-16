This page is responsible for allowing end users to Garner new JWTs and RPMrefresh tokens and thereby initiate a new session.

### It is comprised of the following elements:

![The Image](https://i.ibb.co/b282sH4/Login-Page.png)

* Login
  * Login component takes in a username and password and checks to see if user exists. If  
user exists, user is successfully logged in. Validation includes not letting user hit  
login until form is entirely filled out

* Register
  * This component was built to allow registration and validation for registering users. The validation that is performed is to ensure there are no characters in the username, no underscores at the beginning or end of the username, names are at least 2 characters long, and passwords are validated by typing twice and ensuring they match. Usernames and passwords must be at least 8 characters long. No next buttons can be hit unless the forms are valid.