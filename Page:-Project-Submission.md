This page, as the name implies, is used to submit projects into the **RPM** database.

## It is accessed by:
You can reach this component by activating the sidebar and clicking on "Submit a Project"

## It is comprised of:

![The Image](https://i.ibb.co/mvCzLSJ/Submit-Project.png)

## **Input Validators**

Within the project-submission-page.component.ts file, at the top of the class form controllers are instantiated along with their start value and their input validation requirements. adding and/or changing these validators can be done with syntax from this resource. https://angular.io/api/forms/Validators

## **openEditableDialog(e)**

This method opens the dialog defined in the edit-dialog component, which is decided by the field id of which the user accesses this method from, using If/Else statements. After the dialog is closed, the user’s updated data is checked by a replace method that will remove all commas, make all multiple spaces into single spaces, and using trim() before sending it to the groupMembers array.

In this method there is a loop that pulls out each valid value from the subscribed result, and places it into a new array before sending it on. This was added to avoid a bizarre bug. The bug being where if the new group member name is a single space, even if you do not path to ```this.projectToUpload.groupMembers``` and not change its value, the next time you run ```openEditableDialog(e)``` it will give you a ```this.projectToUpload.groupMembers``` that holds the singe space value regardless of exiting the method. But after the use of ```goodArray``` being the value sent to the ```this.projectToUpload.groupMembers``` that bug went away. 

## **onFileSelected(e, inputfield)**

When the file input is triggered, the event is passed to this method, which uses the properties of the event to retrieve the files chosen and places them in the array corresponding to the screenShots/dataModel array of the project to be submitted.

This method will validate:

* **Upload limits** - If the screenshots and data models uploaded exceed a certain quantity, this method opens a snackbar message to notify the user and will not add the file to the respective upload array.

* **File size limits** - If the file is too large, this method opens a snackbar message to notify the user and will not add the file to the respective upload array.

* **Variables**:
  * screenshotCap = 4
  * dataModelCap = 6
  * fileSizeCap = 1,000,000 (equivalent of 1 MB)

## **removeData(file: File, inputfield)**

This method finds the index of the file within projectToUpload that was previously uploaded to the form and removes it using a basic splice method. It also removes the picture from the screenshots array. It will similarly remove data model files from its own array.

Currently, if the user removes a file and sequentially try to add the same one back, it will not upload. However, if the user tries to add another file then retry adding the previously-deleted file, it will upload. In general, if the user attempts to upload the same file sequentially, it won’t upload, and the system doesn’t throw an error.

## **submitForm()**
This method is bound to the submission of the form. All the data from the form is placed as a key-value pairs into a FormData object. This FormData object is then sent to the project service or communication with the server.

Before the file is sent to the project service each of the input data in the form is checked to ensure if each of the users inputs are correct. Should a problem arise a string will be constructed that will be sent to the snackbar as an error notification. It will then path out of the method to not send wrong or dangerous data.

# edit-dialog.component.ts
This form is used to edit a project for the purposes of updating it. Accessed via the 
pencil icon from the ProjectGridPage.

## **addItem(e)**
This method stores the user input values in the list of items if they do not contain falsey values. This method is only called whenever the user presses Enter or clicks the (+) button in the user interface. Also, this method includes a regular expression that validates Github URL input, which should contain the domain, user name, and repository name.
