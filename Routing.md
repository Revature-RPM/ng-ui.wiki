### URLs
* [hostname]/account/:id - View/Edit Account
  * AccountModule → ProfileComponent
* [hostname]/auth/login - Login
  * AuthenticationModule → LoginComponent
* [hostname]/auth/logout - Logout
  * AuthenticationModule → LogoutComponent
* [hostname]/auth/register - Registration
  * AuthenticationModule → RegistrationComponent
* [hostname]/codebase - View Codebase
  * ZipFileExplorerModule → ZipComponent
* [hostname]/home - Home
  * ProjectModule → HomePageComponent
* [hostname]/:id/edit - Edit Project
  * ProjectModule → EditProjectComponent
* [hostname]/project_submission - Submit Project
  * ProjectModule → ProjectSubmissionComponent

***
### Lazy Loading Modules
* [Lazy loading modules](https://angular.io/guide/lazy-loading-ngmodules)