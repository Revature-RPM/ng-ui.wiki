The ProjectGridPageComponent is the project display view. The components are all organized in the page using CSS Grid.

### It is accessed by:
* This page is returned after logging in to the Revature Project Manager
* Alternatively assuming you have a valid session you can reach this page by hitting the **projects** endpoint.

### It is comprised of the following elements:

![The Image](https://i.ibb.co/JpPC3vJ/Project-Viewer.png)

1.  **ProjectListComponent**
    1. This updates the currently shown projects on the left of the Project Page (src/app/components/pages/project). If you provide a user's userId, you get that users submitted projects. 

2.  **ProjectInfoComponent**
    1. This component is responsible for displaying project metatdata. 
    2. It subscribes to the ProjectService.currentProject taking its initial value and updating as needed via an observable.  
*The actual displaying of the project screenshots is currently non-functional. Instead working off of an array of screenshots randomly pulled on load from an external API.*
3.  **NgxCarouselComponent**
    1. This component is responsible for showing the associated screenshots for the current project.
    2. It receives its payload from an array of URL Strings called "avatars" which, when loaded, will be cycled through every few seconds based upon the timeout you set at the top.
>This component is not fully functional. Not loading the associated screenshot URLs into the avatars array and instead >randomly selecting a series of images on load of the component from an external API.
 
4.  **ProjectDescriptionComponent**
    1. This component is responsible for showing the description of the project as plain text.