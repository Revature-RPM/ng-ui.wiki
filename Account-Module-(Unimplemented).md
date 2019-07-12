# User Account Information

In the **Profile** component, logged-in user is enabled to view and update his/her profile information. If the logged-in user wants to edit his/her profile information, he/she must fill out all of the input fields in the form, and each input field must satisfy its specific validation. The validations for each input field are the following:
* **First Name**:
  * _'required'_ = input field is required to be filled out 
  * _'minLength'_ = input string needs to be at least a certain length specified 
* **Last Name**:
  * _'required'_ = input field is required to be filled out 
  * _'minLength'_ = input string needs to be at least a certain length specified 
* **Email**:
  * _'required'_ = input field is required to be filled out
  * _'email'_ = input string needs to be in an email format (`xxx@xxx.xxx`)
  * _'RevatureEmail_ = a custom validation to ensure that the email contains a Revature email domain (`@revature.com`) 
* **Username**:
  * _'required'_ = input field is required to be filled out
  * _'minLength'_ = input string needs to be at least a certain length specified 
* **Password**:
  * _'required'_ = input field is required to be filled out
  * _'minLength'_ = input string needs to be at least a certain length specified 
* **Confirm Password**:
  * _'required'_ = input field is required to be filled out
  * _'MatchPassword'_ = a custom validation to ensure that the user will correctly retype his/her password

**Angular Material** is heavily used to design the profile page. A list of some Angular Material classes used in this component is the following: 
 - **MatGridList**: Display the template in a grid format 
 - **MatJumbotron**: Display an equivalent version of Bootstrap's Jumbotron
 - **MatButton**: Display a button
 - **MatToolTip**: Display a visual hint of what a button does
 - **MatIcon**: Display a pre-design icon  
 - **MatFormField**: Display a form
 - **MatInput**: Display an input field
 - **MatError**: Display a visual hint of what a particular input field expects


