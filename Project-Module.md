This module contains the application's home page with the following complete and incomplete functionality:

- [x] A trainer can view a list of submitted projects.
- [x] A trainer can  view a particular project's metadata.
- [x] A trainer can filter projects by project name, trainer name, batch, stack, or status.
- [x] A trainer can submit and then view a new project.
- [x] A trainer can view the codebase for a particular project.
- [ ] A trainer can edit a project that the trainer has submitted.
- [ ] An administrator can approve or deny projects (no admin functionality has been implemented).
- [ ] A project can be deployed for live viewing by the client.

This page will give an overview of each component which implemented the completed functionality above.

# Home Page Component

The home-page component encapsulates the navbar-component from the Shared module and the view-projects component:
```html
<div id="home_page">
  <app-navbar></app-navbar>
  <app-view-projects></app-view-projects>
</div> 
```
This is what the user will first see when they login to this application. The navbar component contains options for navigating back to this home page as well as an account icon to view the logged-in user's profile or logout. The view-projects component contains options for adding a project, viewing all projects or just a the logged-in user's projects, and the table of projects.

# View Project Component
## Template
Leveraged several Angular Material classes in this component to display an attractive, consistent, functional web page for the user's dashboard page where he/she can view all of the submitted projects. The table can be sorted/filtered by any column that he/she desires. 

The table displays a list of projects that are rendered from the database. The columns of the table provide a basic information about each project. These columns are the following: 
* _Name_ = the project's name
* _Batch_ = the batch that built the project
* _Trainer_ = the trainer(s) who assigned the project
* _Tech Stack_ = the technology stack used on the project
* _Status_ = the status of the project whether the project is either 'Approved', 'Denied', or 'Pending' 

If the user clicks on a particular project listed in the table, the row of the selected project will expand to view more detail about that project. In the expanded row, the user can now view:
* _Screenshots_ = the project's screenshot(s), which can be viewed as a carousel
* _Group Members_ = the list of group members that worked on the project
* _Description_ = a description of the project
* _Codebase_ = a button that is linked to viewing the project's codebase  

A list of major Angular Material classes used in this component is the following: 
* **MatTable**: Display a pre-designed table where the rendered data is shown
* **MatSort**: Enable the rendered data in the table to be sorted by any column that the user selects
* **MatFormField**: Display a form for the user to input data
* **MatButton**: Display a button
* **MatToolTip**: Display a visual hint breifly describing the button's purpose
* **MatIcon**: Display a pre-designed icon

## TypeScript
Description of variables and functions of how each is utilized to create a dynamic template:
* `animations`
  * In the @Component declarator, `animations` is implemented to enable the animation of each row to be in a state of either `collapsed` or `expanded`.
* `dataSource`
  * a MatTableDataSource variable that holds the source of the rendered projects grabbed from the service 
* `displayedColumns`
  * an array that holds the columns of the table
* `expandedProject`
  * a variable that holds either a particular project that wants to be expanded or null that shows no expanded project
* `applyFilter`
  * a function that accepts an inputted string to filter the table
* `nextImage`
  * a function that increments `imagePage` which render the next index of the project's screenshot
* `previousImage`
  * a function that decrements `imagePage` which render the previous index of the project's screenshot 

# Project Submission Component
## Template
This form contains multiple matInput elements styled using Angular Material. The input elements are placed within mat-form-field tags and any input is bound to a Project object using Angular's two-way binding -- [(ngModel)]="projectToUpload.name". The format for all input elements is similar to the following:
```html
<mat-form-field class="example-full-width" appearance="outline">
  <mat-label>Project Name</mat-label>
  <mat-error *ngIf="!name.valid || name.pristine">Project name is required</mat-error>
  <input id="project_name" name="projectName" type="text" matInput placeholder="Project Name" 
         [(ngModel)]="projectToUpload.name" [ngModelOptions]="{standalone: true}" required #name="ngModel">
</mat-form-field>
```
* mat-form-field is a component meant to contain form input elements or form controls that are styled using Angular Material
* matInput allows for an html input or textarea element to be used within the mat-form-field
* [ngModelOptions]="{standalone:true}": this isn't necessary if the name of the form control element is set; if the name of the element is not set, then setting ngModelOptions standalone to true is necessary for two-way binding.
* all form controls are required for the form to be submitted
* #name="ngModel": this creates a template variable containing information concerning the validity of the form control.
* mat-error: an error message will appear if the form control is not valid or fails to conform to specified rules -- such as the repo link being invalid -- or if the control has not been modified at all.

The fields to enter group member names and Github repository links are readonly and trigger a dialog when clicked. Repo links must be of the format: https://github.com/github-username/github-repository-name for Project 2 links. The following button gives users the ability to enter multiple screenshots:
```html
<!-- This button triggers the file input to be clicked by referencing its template variable, uploadScreenshots -->
<button id="buttonScreenshotTrigger" mat-flat-button color="accent" (click)="uploadScreenshots.click()">Choose Project Screenshots: </button>
<span *ngFor="let screenshot of projectToUpload.screenShots"> 
      <span> {{ screenshot.name }} </span>
</span>
```
When this button is clicked, a hidden file input element is triggered by referencing its template variable, #uploadScreenshots, and invoking its click method.
```html
 <!-- Hidden file input used to retrieve project screenshots -->
<input id="screenShots" name="screenShotFiles" #uploadScreenshots hidden type="file" (change)="onFileSelected($event)" accept="image/*" multiple required/>
```
## TypeScript
This class is heavily documented in the code, so this will provide a high-level overview.
### Validation
In order for a project to be submitted, all input fields must be entered by the user and the Github repository link must match the following pattern: `^(https:\/\/github\.com\/[^/]+\/[^/]+)`. This means all repo links need to be Github links which contain a Github username and a Github repository name -- `https://github.com/Github-username/Github-repository-name`. When the user enters the repo link in the input dialog provided, the input string is searched looking for a match. If there is a match at all and if the length of the match is equal to the length of the input string then the Github link is a valid link. Note that this does not determine if the Github link actually refers to a valid URL; it simply determines if the link provided by the user matches format specified by the regular expression.

### Input Dialog
When the user clicks either the input to enter new group members or repository links, a dialog will appear which is meant to accept a single result at a time. That individual result will then be placed in the groupMembers or zipLinks array for a Project object.

### Project Submission
When a project is submitted, all the data entered by a user is appended to form-data using key/value pairs. This is simply for the convenience of sending file input as form-data and not as JSON. When all the data is appended to the form-data, it is sent as a post request to the endpoint specified by the server. 

# Input Dialog Component
## Template
```html
<h1 mat-dialog-title>{{ data.title }} </h1>
<div mat-dialog-content>
  <p>{{ data.questionType }}</p>
  <mat-form-field>
    <input id="userText" type="text" matInput [(ngModel)]="data.result">
  </mat-form-field>
</div>
<div mat-dialog-actions>
  <button mat-button (click)="onNoClick()">Cancel</button>
  <button mat-button [mat-dialog-close]="data.result" cdkFocusInitial>Submit</button>
</div>
```
The dialog provides the ability to add individual group members or repo links. The content of the dialog is injected by the project-submission component depending on whether a new group member or repo link is to be provided. User input is bound to an interface field called `result`. When the dialog is closed, `[mat-dialog-close]="data.result"` will place the user's input into data.result to be referenced by the project-submission component.

## TypeScript
```typescript
  constructor(public dialogRef: MatDialogRef<ProjectSubmissionComponent>,
              @Inject(MAT_DIALOG_DATA) public data: DialogData) { }
```
This code injects a reference to the dialog to be opened and closed in the project-submission component. By injecting `@Inject(MAT_DIALOG_DATA) public data: DialogData`, the user's input to the dialog can be returned and accessed.

# Edit Project Component
This functionality of this component currently is unable to work due to a CORS issue. The server is adding multiple headers to the response when only one is allowed. This will need to be addressed on the server to move forward. 

## Template
The template for the edit-project component follows the exact format as the project-submission component. The only difference is that there is no functionality to update the group members, screenshots, or github repo links.

## TypeScript
