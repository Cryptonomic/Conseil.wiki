# Building Conseil

## Prerequisites

The following need to be set up on your computer before your can build Conseil from source:
- [Java Development Kit](https://openjdk.java.net/) (> 8.x)
- [Scala](https://scala-lang.org/) (> 2.12.x)
- [SBT](https://www.scala-sbt.org/) (> 1.2.6)
- A database supported by [Typesafe Slick](https://scala-slick.org/), e.g. [Postgres](https://www.postgresql.org/)

For example, on Ubuntu, you can set up the above using the following commands:

```bash
sudo apt-get install -y openjdk-8-jdk-headless
echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823
sudo apt-get update
sudo apt-get install -y sbt
```

## Running the build

After cloning the Conseil git repo and switching to your desired tag or branch, run this command from the root directory of the repository:

```bash
sbt clean assembly -J-Xss32m
```

This will clean any existing local artefacts, compile the project, and create several [fat JARs](https://stackoverflow.com/questions/19150811/what-is-a-fat-jar) with the runnable application modules, including all needed dependencies.

You can now copy the outputted `conseil-api.jar`, `conseil-lorre.jar`, depending on which component you want to run, from the system `/tmp` folder to a location of your choice.

See [[Running Conseil]] for instructions on how to run Conseil and Lorre using this JAR file. 
