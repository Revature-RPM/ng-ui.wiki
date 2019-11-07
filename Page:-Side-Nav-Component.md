This icon gives you access to quick navigation from anywhere in the website. 

## It is accessed by:
You can reach this by clicking the hamburger icon in the upper left hand corner of the screen. This icon is part of the HUD and is therefore reachable anywhere on the website.

## It is composed of:
The sidenav component is implemented using [Angular Material Sidenav](https://material.angular.io/components/sidenav/overview) component. This component consists in a container that encapsulates the content inside of the sidebar and the content in the main area of the page. The menu in the sidebar is encapsulated inside of the **nav-menu** component. The main content of the page is formed by the toolbar and the router-outlet tag.

### The nav-menu component
The nav-menu component contains the logic for displaying the menu options according with the type of user that is currently using the application. There are three types of users, the logged out user, the regular logged in user and the admin. Each of these users have a different menu associated with them, and those menus can be found at the ```src/app/utils/menus.ts```. As the application grows and new features are implemented, those menus should be updated in order to create new options for those users. PLEASE, DO NOT ADD *ngIf in the templates for new options. Whenever new options are required, add those to the menu variables in ```src/app/utils/menus.ts```. Following those rules, the template of this component will remain static and no further changes will be necessary.


