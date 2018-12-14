Tests were done using the Jasmine testing framework and the test runner tool Karma.

## Jasmine 
Unit tests were implemented by testing various scenarios, following the behavior driven development process. Currently there exists a wide range of scenarios checking the functionality of the authorization and the profile components respectively. 

## Karma
The Karma test runner builds the application and runs the various test scenarios, defined within a components spec.ts file, and displays the results(pass/fail/errors) on the web browser at the URL localhost:9876.


## Test coverage 
Test coverage spans most of the application ranging from general to specific tests such as:
* Component Creation.
     * These scenarios check to see if the necessary modules are imported as well is if the necessary services are provided.
* Form Validation.
     * These scenarios test for valid as well as well as invalid forms.
* Form Events.
     * These scenarios simulate form event such as button click and form submissions.
* Calls utilizing Jasmine Spies.
     * Jasmine spies are used to track functions located in other parts of the code. Spies were used to test components that depend on a service, avoiding the need to actually calling the service’s methods to get a value. This helps keep our unit tests focused on testing the internals of the component itself instead of its dependencies.
* Proper function execution.
