## Default Testing Tools 
Tests were done using the Jasmine testing framework and the Karma test runner which are the default testing tools in an Angular project. Meaning, they are already set up if Angular-CLI is used to create an Angular project. 


## Angular-CLI 
As a precondition to run a test on an angular project using Jasmine and Karma, the Angular-CLI should have already been installed. If you don’t have the Angular-CLI already installed, run the following command in your command line: 
`npm install -g @angular/CLI`


## How to Run Tests 
If the Angular-CLI is already installed, navigate to the project root folder and run the following command to activate the testing mode in the project: 
`ng test`


## Default Configuration 
The default test runner (Karma) runs on Google Chrome using port: 9876. If you need to change any default configuration, you can find all the configuration properties in the “karma.conf.js” of your project root folder. 


## Test Entry Files 
The Angular-CLI configuration of Karma uses the file “test.ts” as the entry point of the tests for the application. You might not need to change anything in this file. 


## Test Files 
Angular-CLI creates a template test file (with extension: spec.ts) for each component where you can add your actual test cases. If you have not used Angular-CLI to create the component, you need to create the test file (with extension: spec.ts) manually. 


## Test Coverage 
Coverage reports are provided by Karma. The reports will show you coverage across the entire application as well for an individual test suite.
1. run `ng test` in command line.
2. After tests run it should create a coverage folder.
3. `cd coverage`
4. In the coverage folder, open index.html in browser to see reports.

Test coverage spans most of the application ranging from general to specific tests such as:
* Component Creation.
     * These scenarios check to see if the necessary modules are imported as well as if the necessary services are provided.
* Form Validation.
     * These scenarios test for valid as well as invalid forms.
* Form Events.
     * These scenarios simulate form event such as button click and form submissions.
* Calls utilizing Jasmine Spies.
     * Jasmine spies are used to track functions located in other parts of the code. Spies were used to test components that depend on a service, avoiding the need to actually calling the service’s methods to get a value. This helps keep our unit tests focused on testing the internals of the component itself instead of its dependencies.
* Proper function execution.


## Resources
Following are the links to some great Angular unit testing tutorials:
1. https://angular.io/guide/testing
2. https://www.youtube.com/watch?v=o7N5JyhvKIY  
3. https://medium.com/frontend-fun/angular-unit-testing-jasmine-karma-step-by-step-e3376d110ab4
4. https://codecraft.tv/courses/angular/unit-testing/jasmine-and-karma/
