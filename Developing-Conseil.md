# Developing Conseil

This page describes how you can, as a developer, add features to Conseil or debug issues with it. 

## Branches

For development, it's best to start with the `master` branch as new pull requests are merged directly to it.

To debug an existing release, it's best to use the corresponding release tag from the [releases page](https://github.com/Cryptonomic/Conseil/releases).

## Development Process

You will need to set up a Postgres database and a Tezos node to run Conseil in order to make code changes or run a debugger. See [[Running Conseil]] for hints on how you can set them up.

Once you make code changes, you can use SBT to compile the code:

`sbt -J-Xss32m clean compile`

To start Lorre, run this command:

`env SBT_OPTS="-Dconfig.file={path to custom lorre config file}" && sbt "runLorre <network>"`

Replace `<network>` with the blockchain network you want to run for, e.g. `mainnet`, `carthagenet` or `babylonnet`.

To start Conseil, run this command:

`env SBT_OPTS="-Dconfig.file={path to custom conseil config file}" && sbt "runConseil"`

In IntelliJ IDEA, these can be set up easily as run configurations.

### Running tests

Of course, you might want to test the code from time to time ;). From the project directory, run:

`sbt test`

There's currently no need to have a database running to run the tests. An embedded Postgres database instance will automatically be downloaded and used during testing. Please make sure you have the libpq5 package installed, otherwise some of the unit tests using the embedded database may fail. For Ubuntu the command is:

`apt install libpq5`

### Changing the database schema

If you want to make any database schema changes, you will first have to make them manually in within your Postgres database. After that, you must regenerate the table definitions in the code using this SBT command:

`env SBT_OPTS="-Dconfig.file={path to custom config file}" && sbt "genSchema"`

Don't forget to save your schema changes in `sql/conseil.sql` before making any pull requests!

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


