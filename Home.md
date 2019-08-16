# Revature Project Manager
This is the Angular application that will serve as the client for a MSA back-end.

# Objective
The purpose of this project is to enable Revature trainers to submit project 2 information for review by an administrator. Once approved, the project can be viewed by other users and edited as necessary. In a future sprint, an administrator will be able to add new administrators as well as deploy a project to production.

# Complete and Incomplete Functionality
- [x] A trainer can view a list of submitted projects.
- [x] A trainer can  view a particular project's metadata.
- [x] A trainer can filter projects by project name, trainer name, batch, stack, or status.
- [x] A trainer can submit and then view a new project.
- [x] A trainer can view the codebase for a particular project.
- [x] A trainer can view all the projects that trainer has submitted.
- [x] A trainer can edit a project that trainer has submitted.
- [x] A non-administrator can only view approved projects.
- [x] An administrator can approve or deny projects (no admin functionality has been implemented).
- [x] An administrator can filter by pending edit requests.
- [x] An administrator can approve edit requests.
- [x] An administrator can register other admins.
- [ ] A project can be deployed for live viewing by the client.

# Modules and Functionality
* [[Account Module]] -- provides a component related to the user's profile
* [[Authentication Module]] -- provides login, logout, and registration logic and functionality
* [[Core Module]] -- contains the application's models and services as well as the endpoints necessary to connect the client to the server
* [[Project Module]] -- provides the functionality to view and filter submitted projects as well as submit a new project
* [[Shared Module]] -- provides modules and functionality used across the application as well as the application navbar and logo
* [[Auth Login|Page: Auth Login]]
* [[Codebase Viewer]] -- details the dependencies and setup of the codebase-viewer.
* [[Project Grid Page|Page: ProjectGridPage]]
* [[Project Submission|Page: Project Submission]]
* [[Routing]] -- an explanation of navigation within this Angular application.
* [[Sass and Custom Theme]] -- information related to styling and the creation of RPM's custom color theme
* [[Side Nav Component|Page: Side Nav Component]]
* [[Testing]] -- information related to testing with the Jasmine testing framework and the test runner Karma
* [[Update Form|Page: UpdateForm]]

# Completed Application Workflow
![revature project manager](https://user-images.githubusercontent.com/20098667/50040543-76432000-0013-11e9-86da-e63ba07c27f9.png)

# Current Branch to Clone
The most up-to-date changes to this Angular application can be found in the **dev** branch.










