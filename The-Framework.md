Oxidize provides a couple of class handlers and tools that you can use to implement the core structure of an API Endpoint. Oxidize is built on top of [Rocket](https://rocket.rs).

The main structure of Oxidize is divided into two folders
**Framework:** Code related to structs and implementations of the framework.
**Modules:** Code related to the behaviour of the endpoint (Services, controllers).

## The framework folder contains

### App:
App is all the necessary code to define the structures and services of your application. Any service you need to deploy you do so here. All dependency injection is done here so that , once the rocket instance is built, it attaches the App to the State of rocket. This is where create_rocket_instance() comes into place, since  this is the function that the rocket launch function uses to grab a rocket instance with a managed app.

### Auth:
For Authentication, Oxidize relies on rsa public and private key pairs, and json webtokens signed with these keypairs for authentication. This crate includes a function that generates rsa key pairs that you can use for testing. It also generates the jwt token based on a user id and a private key to sign the token with.

### Config:
Config defines a structure to store environment variables and to parse them from a .env file. It provides with an OxidizeConfigEnvironment with some defaults that can be customized into the project's needs.

### Testing:
Provides code for testing purposes, such as a TestingRuntime that allows you to access the rocket instance and a client to test your endpoints.

### Translator:
A translator based in fluent rust package, that allows for multiple language translation.

## Modules
The modules folder contains functionalities for the endpoint. These are

Mail: A simple mail module that allows for email verification of users.
Mongo: A MongoDB connector that can be used to connect to MongoDB by other services
User: A simple lightweight user struct and implementation

Finally, two additional folders to mention are
i8n: For internationalisation
tests: For integration and e2e testing.