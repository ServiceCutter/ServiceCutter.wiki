This page contains information on how to enhance the system as well as advanced deployment options.

# User Interface

The user interface is an Angular single page app and requests RESTful HTTP services provided by Spring MVC services. Some requests are handled by the Editor, others are redirected to the Engine (`EngineResource.class`). All user interface code can be found in the folder `/Editor/src/main/webapp/scripts`.

# Coupling Criteria Catalog

The catalog is defined in `data.sql`. All coupling criteria and characterizations are maintained in this file. 

* New characteristics only have to be added to the `data.sql`.
* Coupling criteria of type "Compatibility" also require and enhancement of the importer (see `Compatibilities.class`).
* All other coupling criteria also require an enhancement of the importer (see `UserRepresentationContainer`) and a scorer (`Scorer.class`) implementation.

# Deployment Configuration

The Service Cutter is based on Spring Boot and relies on the auto-configuration of Spring Boot for most things.

* see Sprint Boot Documentation on [Externalized Configuration](http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#boot-features-external-config)

A sample for a production ready configuration can be extracted from the Docker files.

* `/Engine/docker/Dockerfile`
* `/Editor/docker/Dockerfile`

## Common Options

* `spring.datasource.serverName`
* `spring.datasource.username`
* `spring.datasource.password`
* `spring.profiles.active`

## Editor specific

* `application.links.engine.port`
* `application.links.engine.host`
