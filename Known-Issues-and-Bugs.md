# Bugs
**1.** When registering a new user, the password and confirm password fields are visible to the person registering.

Current Solution: Change input field of password to be of type password.

**2.** Codebase viewer removes fields from localStorage.
When the viewer processes .zip files, localStorage is modified. Before processing, the `localStorage` is used to store user, project, jwt, etc. Modification is not called for by any function of the `codebase.component.ts` file. After processing, many of the fields of `localStorge` have been removed. 

Current Solution: Fields of `localStorage` are backed-up as an array before processing the .zip file, and after processing the fields are restored to localStorage. Functions `saveLocalStorage()` and `restoreLocalStorage(lsStore: any[])` are used to save and restore `localStorage`.




