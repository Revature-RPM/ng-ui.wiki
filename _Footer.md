# Authentication Module

Authentication Module contains the components for general authentication including *login, logout, and registration.*

## Login Component

### Features
* All fields must be entered to press *Login* button
* Will send an observable containing Username and Password
* Stores retrieved user in local storage

### Screenshots

## Logout Component

### Features
* Removes user from local storage and returns to login page


## Registration Component

### Features
* Implemented stepper for registration functionality
* Included validation:
  * Username must be 8 characters, cannot contain special characters except underscores. Cannot contain underscores at beginning or end of username
  * Must be a @revature.com email
  * First name and last name must be at least 2 characters
  * Passwords are validated to match each other for verification they spelled it correctly.
  * Passwords must be at least 8 characters
* Information is sent in an observable
* After successful registration user is redirected to the Login page

### Screenshots
