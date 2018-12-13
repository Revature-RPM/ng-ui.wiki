# Models and Services

Core features shared between all modules. including base models and services

### Models

***

* User: interface of our user model
* Projects interface of our project model

### Services

***

* UserService: underlying service for managing login in user information, including information of the JWT
  * Allows for the Registration, Login functionality, and updating functionality of users
* ProjectService: service for retrieving, updating and viewing projects
* JwtIntercepter: Http Interceptors for attaching the JWT token on requests to our protected api endpoints
   * Ignores request to none service endpoints used by other aspects of the angular client