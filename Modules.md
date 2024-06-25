# How Modules are planned
Modules are thought with the following structure in mind

**controller.rs:** Where All logic related to controller routes is placed. Each controller rs has a get_routes() function that returns a vector with all of the route functions that rocket uses.

**dto.rs:** Contains all models, dtos and schemas and information related to data structures and behaviours.

**guard.rs:** Contains the necessary implementations for guards.

**service.rs:** If your module requires a service, the code related to it goes here (Service or data provider). For example, a <T> service that performs crud operations on any T type.

**test.rs:** where tests go. Unit tests can be written inside of the same rust file, or in the test file of any module. These should be limited to unit tests, but many testing strategies can be performed to ensure and guarantee the code quality and prevent regressions.


Integration and end to end tests should be placed in the tests folder, as is practiced by most rustaceans.