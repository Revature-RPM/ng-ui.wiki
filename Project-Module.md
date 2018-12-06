provides the functionality to view and filter submitted projects as well as submit a new project

This module should be heavily documented; quite a few of us worked on this so will will have to coordinate who needs to write what. The home-page component encapsulates the navbar-component from the Shared module, the user-actions-component, and the view-projects component:
```html
<div id="home_page">
  <app-navbar></app-navbar>
  <app-user-actions></app-user-actions>
  <app-view-projects></app-view-projects>
</div> 
```
This is the approach I think we should take when documenting this module:
* user-actions component and navbar component from the Shared module: Shawn
* view-projects component and project-card component: Andrew and Yuki
* project-submission component: Andrew and Shawn

View Projects - list view to display projects from the project service 
   Project-Card subcomponent project card and optional component to display projects as an easy to view card. current 
   design does not use this component. takes in a project as a input. as such can be rapidly created in 
    <card ngFor-"project of projects"  :project> 

User Actions - sub navbar component to display a users current actions available based on if they are manager or normal user

Project Submissions form component for submitting new projects. verifies inputs and accepts file uploads.

Home Page component - template component to combine various components for display with future desgin to swap out components for different display types