# Models and Services

Core features shared between all modules. including base models and services

### Models

***

* User: interface of our user model
* Projects interface of our project model

### Services

***

* UserService: underlying service for managing login in user information, including information of the JWT
  * Endpoints: stuff
* ProjectService: service for retrieving, updating and viewing projects
* JwtIntercepter: Http Interceptors for attaching the JWT token on requests