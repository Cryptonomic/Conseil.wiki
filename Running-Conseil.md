## Running Conseil


### Docker

To build this project git clone it and run:

```
docker build -t conseil .
```

The Container can be configured using the following environment variables:

Database Config:


* DB_Host - default: db
* DB_User - default: user
* DB_Password - default: password
* DB_Database: default: conseil



Tezos Node Config:


* XTZ_Scheme - http or https, default : http
* XTZ_Host - default: node
* XTZ_Prefix - prefix for api calls, default: ""
* XTZ_Port - default 8732
* XTZ_Network - default mainnet


Conseil Config:


* API_PORT - Conseil API port, default: 80
* API_KEY - Conseil API key, default: conseil

Or, you can use your own config file, in which case specify the environment variable `CONFIG` with the path to your file

To run Lorre ( the indexer ) run:

```
docker run conseil lorre
```

and Conseil ( the API ):

```
docker run conseil conseil
```


## Running Conseil - classic


Conseil has two entry points:
- `src/main/tech/cryptonomic/Conseil/Conseil.scala` runs a server exposing a RESTful API over blockchain data, stored in its own database.
- `src/main/tech/cryptonomic/Conseil/Lorre.scala` is a background process that loops and synchronizes (Tezos) blockchain data to database.

### Warning

The Conseil server should be run behind a proxy such as Nginx with TLS enabled through something like LetsEncrypt. Futhermore, [HTTP Strict Transport Security](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security) and [Certification Authority Authorization](https://en.wikipedia.org/wiki/DNS_Certification_Authority_Authorization) are highly recommended!

### Prerequisites

Development
- JDK (> 8.x)
- Scala (> 2.12.x)
- SBT (> 1.2.6)
- A database supported by Typesafe Slick, e.g. Postgres

Deployment
- JRE (> 8.x)
- A database supported by Typesafe Slick, e.g. Postgres