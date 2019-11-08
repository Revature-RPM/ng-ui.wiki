# Guards

[Angular Guards](https://angular.io/guide/router#milestone-5-route-guards) are interfaces used to protect routes. Certain routes should only be accessed by admins or by registered users. Guards help to modularize the authentication of the user for accessing specific routes inside of the application.

## Current Guards

1. **AuthGuard**: Verifies if the user has a JWT in localstorage, therefore logged in. (Next batches should work on verifying if the token saved is actually valid, because right the guard only check if the token exist).
2. **AdminGuard**: Verifies if the user is logged in an if the user is and admin.
3. **ProjectViewGuard**: The route "project-view" must be loaded only if the ```CurrentProject$``` subject contains a project to be displayed, otherwise the user wouldn't be able to see anything in the page. Therefore, this guard checks if there is a project to be viewed, and if there is not, the guard redirects the user.