* Description of the routes needed to navigate between various views.
* Explanation of structure and functionality app-routing.module.ts.
* Explanation of the structure and functionality of all module routing files.

URLs:
* [hostname]/account/:id        - View/Edit Account
  * AccountModule → ProfileComponent
* [hostname]/auth/login         - Login
  * AuthenticationModule → LoginComponent
* [hostname]/auth/logout        - Logout
  * AuthenticationModule → LogoutComponent
* [hostname]/auth/register      - Registration
  * AuthenticationModule → RegistrationComponent
* [hostname]/codebase           - View Codebase
  * ZipFileExplorerModule → ZipComponent
* [hostname]/home               - Home
  * ProjectModule → HomePageComponent
* [hostname]/:id/edit           - Edit Project
  * ProjectModule → EditProjectComponent
* [hostname]/project_submission - Submit Project
  * ProjectModule → ProjectSubmissionComponent