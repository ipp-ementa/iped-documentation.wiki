## Produced API

Being the core component, IPED has the responsibility to produce functionalities for accessing all information available, being it school canteen's, menus and dishes. Functionalities could be produced in two forms: 
- **Restful** (REST) API
- **GraphQL** API 

Even though IPED only produces information accessors, it was opted to produce the functionalities in the form of a **REST** API, as it's a clean way to understand and retrieve entities information.

## Architectural Pattern

MVC architectural pattern was opted to use as it separates produced functionalities responsibilities in three different components defined above:

- **Model**, which aggregates data and business logic
- **View**, which consumes models data and transforms them in well-defined data structures with defined responsibilities
- **Controller**, which handles clients requests, consumes models functionalities and finally replies to requests with views

## Architectural Styles

IPED architecture is defined by the following styles

### Client / Server

By producing a REST API, IPED allows clients to consume it's functionalities through HTTP

### Component-Based

Even in application granularity, IPED separates set of responsibilities in components, which improves readability, developing and testing

MVC style was opted to use as it separates produced functionalities responsibilities in three different components defined above:

- **Model**, which aggregates data and business logic
- **View**, which consumes models data and transforms them in well-defined data structures with defined responsibilities
- **Controller**, which handles clients requests, consumes models functionalities and finally replies to requests with views

### OO (Object-Oriented)

Object-Oriented paradigm eases the aggregation of business entities data and functionalities in objects, preserving the defined responsibilities

### SOA (Service Oriented Architecture)

By separating and defining responsibilities in components, each component functionality can now be consumed as a service

## Cross-Cutting Concerns

After analyzing possible cross-cutting concerns, it was concluded that most of the concerns are responsibility of the framework. Yet the following concerns were also considered responsibility of IPED.

### Caching

The use of caching mechanisms could be beneficial as most collections and resources don't change often (e.g. schools and canteens), resulting in faster responses to consumers.

### Exception Management

Custom exceptions thrown in `models` and catched in `controllers` helps alerting the consumers of certain errors that occurred, as the message to inform the consumer is responsibility of the controller. Uncaught exceptions in controllers should be handled by the framework, which results in a `500 - Internal Server Error` to the consumer.

### Logging and Instrumentation

Crashes, exceptions and errors should be logged for continuous analysis in order to provide bug-free software.


## Component structure

IPED structure can easily be viewed in UML using a components diagram with application granularity

![APPLICATION_COMPONENTS_DIAGRAM](https://raw.githubusercontent.com/ipp-ementa/iped-documentation/master/documentation/application_architecture/APPLICATION_COMPONENTS_DIAGRAM.jpg)

## Models Structure

The UML class diagram below illustrates how IPED models are structured and behave between themselves

![MODELS_CLASS_DIAGRAM](https://raw.githubusercontent.com/ipp-ementa/iped-documentation/master/documentation/application_architecture/MODELS_CLASS_DIAGRAM.jpg)

## Process View

The following UML sequence diagrams represent a generic flow of a GET and POST functionality respectively

![GENERIC_GET_PROCESS_VIEW_SEQUENCE_DIAGRAM](https://raw.githubusercontent.com/ipp-ementa/iped-documentation/master/documentation/application_architecture/GENERIC_GET_PROCESS_VIEW_SEQUENCE_DIAGRAM.jpg)


![GENERIC_POST_PROCESS_VIEW_SEQUENCE_DIAGRAM](https://raw.githubusercontent.com/ipp-ementa/iped-documentation/master/documentation/application_architecture/GENERIC_POST_PROCESS_VIEW_SEQUENCE_DIAGRAM.jpg)