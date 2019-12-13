# Revature Project Manager
This is the Angular application that will serve as the client for a MSA back-end.

# Objective
The purpose of this project is to enable Revature trainers to submit project 2 information for review by an administrator. Once approved, the project can be viewed by other users and edited as necessary. In a future sprint, an administrator will be able to add new administrators as well as deploy a project to production.

# Complete and Incomplete Functionality
- [x] An administrator can register other admins.
- [x] As a user, I can register, log into, and log out of an account. 
- [x] As a user, I can view an approved project's metadata.
- [x] As a user, I can view all approved projects.
- [x] As a user, I can receive and view notifications as well as set its read status.
- [x] As an authenticated user, I can view and edit my profile details.
- [x] As an authenticated user, I can submit edit requests to a project that I submitted.
- [x] As an authenticated user, I can view the codebase(s) of an approved project.
- [x] As an authenticated user, I can submit a project. 
- [x] As an authenticated user, I can view projects that I submitted.
- [x] As an authenticated user, I can send edit requests to projects I submitted.
- [x] As an admin, I can view all pending project submission and edit requests.
- [x] An administrator can approve or deny projects.
- [x] As an admin, I can change the roles of other existing users.
- [x] As an admin, I can edit any project.
- [ ] A project can be deployed for live viewing by the client (proof of concept only).
- [ ] A trainer can filter projects by project name, trainer name, batch, stack, or status (no view implemented).

# Modules and Functionality
* [[Account Module]] -- provides a component related to the user's profile
* [[Authentication Module]] -- provides login, logout, and registration logic and functionality
* [[Core Module]] -- contains the application's models and services as well as the endpoints necessary to connect the client to the server
* [[Project Module]] -- provides the functionality to view and filter submitted projects as well as submit a new project
* [[Shared Module]] -- provides modules and functionality used across the application as well as the application navbar and logo
* [[Auth Login|Page: Auth Login]] -- responsible for allowing end users to garner new JWTs and RPMrefresh tokens
* [[Codebase Viewer]] -- details the dependencies and setup of the codebase-viewer
* [[Project Grid Page|Page: ProjectGridPage]] -- the project display view
* [[Project Submission|Page: Project Submission]] -- used to submit projects into the RPM database
* [[Routing]] -- an explanation of navigation within this Angular application.
* [[Sass and Custom Theme]] -- information related to styling and the creation of RPM's custom color theme
* [[Side Nav Component|Page: Side Nav Component]] -- quick navigation from anywhere in the website
* [[Testing]] -- information related to testing with the Jasmine testing framework and the test runner Karma
* [[Update Form|Page: UpdateForm]] -- for editing previously-submitted projects
* [[Notifications|Page: Notifications]] -- for information regarding notification related features

# Current Branch to Clone
Current version of this application can be found in the **dev** branch.
