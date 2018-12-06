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