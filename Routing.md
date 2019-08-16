# Routing

* **[[auth/login | Page:-Auth-Login]]**    --->   *LoginRegisterPageComponent*
* **[[projects  --  projects/1 | Page: ProjectGridPage]]**       --->   *ProjectGridPageComponent*
* **[[projects  --  projects/1 | Page: ProjectGridPage]]**       --->   *ProjectGridPageComponent*
* **[[submitform | Page:-Project-Submission]]**  --->  *ProjectSubmissionPageComponent*
* **[[updateform | Page: UpdateForm]]**  --->  *ProjectEditComponent* 
* **[[profile | Page: Profile]]**          --->  *ProfileComponent*


{path: '', redirectTo: 'projects', pathMatch: 'full'},
  {path: 'auth/login', component: LoginRegisterPageComponent},
  {path: 'projects', component: ProjectGridPageComponent},
  {path: 'projects/:userId', component: ProjectGridPageComponent},
  {path: 'submitform', component: ProjectSubmissionPageComponent},
  {path: 'updateform', component: ProjectEditComponent},
  {path: 'profile', component: ProfileComponent},
  {path: 'codebase', component: CodebaseComponent},
  {path: 'adminchangeroles', component: AdminChangeRolesComponent},
  {path: 'projects/pending', component: ProjectsPendingApprovalPageComponent},