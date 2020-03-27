# Developing Conseil (WIP)

This page describes how you can, as a developer, add features to Conseil or debug issues with it. 

## Technology Stack

You will need to be familiar with the Scala language and functional programming techniques in general in order to work with Conseil code. This are the main libraries used throughout the project are:

* [Cats](https://typelevel.org/cats)
  * fundamental support for functional programming development, providing all the basic blocks
* [Typelevel Cats-Effect](https://typelevel.org/cats-effect)
  * functional handling of "effects" based on type classes and the included `IO` type
* [Akka-Http](https://doc.akka.io/docs/akka-http/current)
  * used to provide client and server implementations for connecting to blockchain Rest APIs and to expose Conseil's own API
* [Fs2 (functional streaming for scala)](https://fs2.io)
  * used to collect concurrently multiple data elements and progressively process them inside
* [Circe](https://circe.github.io/circe) and [Jackson](https://github.com/FasterXML/jackson-module-scala)
  * we mostly employ Circe for the encoding/decoding of json, but some older parts still rely on Jackson
* [Endpoints](http://julienrf.github.io/endpoints)
  * used to describe our Rest Api and implement the OpenApi spec and Akka-http server from the same blueprint
* [Lightbend Slick](https://scala-slick.org)
  * we use this to define the database model, create and compose database queries, compose the asynchronous calls as needed
* [Pureconfig](https://pureconfig.github.io)
  * read configuration with early detection of expectations and type-safe modeling of the configured values
* [Scopt](https://github.com/scopt/scopt)
  * command line parsing of options/arguments
* [Scalatest](http://www.scalatest.org) and [Scalamock](http://scalamock.org)
  * unit testing and mock/stub/dummies

## Branches

For development, it's best to start with the `master` branch as new pull requests are merged directly to it.

To debug an existing release, it's best to use the corresponding release tag from the [releases page](https://github.com/Cryptonomic/Conseil/releases).

## Database set-up

The application expects to read and write from a database compatible with [Typesafe Slick](http://slick.lightbend.com/). One can either run against a database installed on the local system or, as described below, against a containerized database instance. In any case, the instructions in the 'Custom configurations' section below should be used to provide the correct database parameters to Conseil.

### Using a database instance

Cryptonomic uses Postgres for all its Conseil deployments. Once a Postgres database is set up, `sql/conseil.sql` can be used to set up the latest schema.

If you are not using Postgres, the schema file might have to be updated to reflect the idiosyncrasies of the particular SQL dialect being used. Additionally you will probably need to generate the proper scala classes and update the codebase to use a different db-profile with Slick. To generate the code from a running up-to-date database you can run the sbt task from the project root:
```bash
env SBT_OPTS="-Dconfig.file={path to custom config file}" && sbt "genSchema"
```
Look at the task output to know where the file has been generated.