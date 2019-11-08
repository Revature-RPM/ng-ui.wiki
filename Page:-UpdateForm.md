The page is used to update projects into the RPM database. It contains no components within it. It's called when the endpoint 'project-update' is hit.

## It is accessed by:
You can reach this component by clicking on a a specific project and go to the 'project-view' route. Once on the project view page, click on the tool tip in the top right corner of the page and this will take you to the edit project form.

## It is compromised of:

![Edit Form](https://i.ibb.co/jDjXmxQ/1-pic.png)

## Input Validators
Within the project-edit.component.ts file, the use of form controllers are instantiated along with their start value and their input validation requirements. The start value is the current projects values for each field specified. Adding and/or changing these validators can be done with syntax from this resource. https://angular.io/api/forms/Validators
![Form Controls](https://i.ibb.co/2PRK0v8/form-controls-2.png)

Currently the validators are specifying that the fields are required and that the input meets a specified length.

## validField(controlName: string, errorName: string)
This method checks the field for validation specification, and will return true if the specification is not met. We use the boolean return value from this method for a *ngIf statement in the view to decide if an error needs to display.

## submitForm()
This method gets called when the form submit button is clicked. This method utilizes the ProjectService dependency to make an edit request to the micro-services application. The response of this request will be subscribed to and the current project will be set to the updated project. If an error is sent back, then this method will utilize the SnackBar dependency and open a message detailing back to the user that their request failed.

## removeGroupMember(name: string)
This method gets called when an element of the group members gets clicked on. The method updates the groupMembers property on the project by removing the value of the element clicked on from the array of group members.

## addGroupMember()
This gets called when the add button within the form is called. When invoked, it takes the value of the add member input field and checks to see if it is blank. If it is not blank, then the method will push the value onto the groupMembers array property.