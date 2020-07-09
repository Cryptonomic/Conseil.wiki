# Configuring Conseil

Conseil and Lorre need to be configured correctly or they won't run at all. 

## Basic Configuration

In the repository the file [`conseil-common/src/main/resources/reference.conf`](https://github.com/Cryptonomic/Conseil/blob/master/conseil-common/src/main/resources/reference.conf) contains common configuration items. Configuration for specific applications can be found in relevant modules ([`conseil-api/src/main/resources/application.conf`](https://github.com/Cryptonomic/Conseil/blob/master/conseil-api/src/main/resources/application.conf) and [`conseil-lorre/src/main/resources/application.conf`](https://github.com/Cryptonomic/Conseil/blob/master/conseil-lorre/src/main/resources/application.conf)). Most of the default values should suffice for everyone. However, you will need to use a custom configuration file or environment variables which will override `reference.conf` and `application.conf` with the particular details of your own deployment.

In most cases, you can create a config file of your own along this pattern:

```yaml
include required(classpath("developer.conf"))

conseil {
  hostname: "0.0.0.0"
  port: 1337
}

platforms {
  tezos {
    #Replace this with the name of the Tezos network you want to use
    mainnet { 
      node {
        #Replace the below entries with the address of your Tezos node
        protocol: "http",
        hostname: "localhost",
        port: 8732
        pathPrefix: ""
      }
    }
  }
}

conseil {
 hostname: "0.0.0.0"
 port: 1337

 db {
  dataSourceClass = "org.postgresql.ds.PGSimpleDataSource"
  properties {
    # Replace the below lines with details of your database configured with the Conseil database schema
    databaseName = "conseil"
    user = "myuser"
    password = "mypassword"
    url = "jdbc:postgresql://localhost:5432/conseil"
  }
  numThreads = 20
  maxConnections = 20
}

lorre.db = ${conseil.db}
```

See the comments in the extract above for values which you will need to customize. This file will pull in defaults from `reference.conf` and `application.conf` and only override the settings mentioned in it.

Once you are satisfied with the file you can use it for [[Running Conseil]]. 

## Advanced Configuration

### Additional fine-grained configuration

You might want to override, _only after careful testing_, part of the following configuration entries

```yaml
# Runtime settings for Conseil server
conseil {
  hostname: "0.0.0.0"
  port: 1337
}

lorre {
  batchedFetches {
    # The following configs defines how many concurrent requests we'd like to run
    #   against a tezos node to speed up fetching of data

    #Used when getting accounts from tezos
    accountConcurrencyLevel: 5

    #Used when getting operation data for each new block just fetched
    blockOperationsConcurrencyLevel: 10

    #Used to paginate blocks read from tezos before each db storage
    blockPageSize: 500

  }
}

# Customization on the underlying actor system
akka {

  # custom host pool for akka-http client connections used for streaming request/responses
  # tune the configuration based on load-handling capability of blockchain nodes
  # refer to host-connection-pool section in
  # https://doc.akka.io/docs/akka-http/current/configuration.html
  # for available properties and their meaning
  #
  # The current configuration is based on local benchmarking against zeronet
  # On the streaming http client pool we expect a max of:
  #   30 connections x
  #    7 requests/conn ~=
  #  210 ongoing requests at each moment
  # The pipelining on each connection might slow down for slow responses, but they should be rare
  streaming-client {
    max-connections: 30
    # The 2048 limit is thus overestimated by a factor of roughly 10x, to allow room for
    # reuse of the same pool from different threads at the same time, up to that factor
    max-open-requests: 2048
    # essentially keep connections alive across lorre's cycles
    idle-timeout: 10 minutes
    pipelining-limit: 7
    # give more room for async response in head-of-line blocking on the same connection or other slow responses
    response-entity-subscription-timeout: 5 seconds
  }

  # akka-http-caching config described here:
  # https://doc.akka.io/docs/akka-http/current/common/caching.html#frequency-biased-lfu-cache
  http {
    # this is essentially available to enable composition of database operations
    # current configuration is based upon the default-blocking-io-dispatcher in akka
    dispatcher {
      type: "Dispatcher"
      executor: "thread-pool-executor"
      throughput: 1

      thread-pool-executor {
        fixed-pool-size: 16
      }
    }

    caching.lfu-cache {
      max-capacity: 500
      initial-capacity: 100
      time-to-live: 5 minutes
      time-to-idle: 3 minutes
    }
  }
}
```

In addition to that, both `lorre.db` and `conseil.db` allows finer configuration details for the database access, where the `properties` can be any of those described in the [java postgres driver documentation](https://jdbc.postgresql.org/documentation/publicapi/org/postgresql/ds/common/BaseDataSource.html)

An example of an SSL remote connection might look like

```yaml
lorre.db {
  dataSourceClass: "org.postgresql.ds.PGSimpleDataSource"
  properties {
    serverName: "my-remote-host"
    ssl: true
    sslMode: "require"
    databaseName: "conseil-dbname"
    user: "username"
    password: "password"
    portNumber: 26000
    reWriteBatchedInserts: true
  }
  numThreads: 10
  maxConnections: 10
}
```
### Smart-contracts support
#### Tezos Name Service

Conseil support a so called TNS contract to define alternative, more memorable names, to associate with any one traditional account address.

The support will automatically update the names defined by the TNS on-chain to expose them via the Rest API.

To enable such support an extra configuration entry is required on the custom conseil-lorre.conf used to run the indexer, as in the following illustrative example:

```yaml
tns {
  carthagenet {           # the tezos network where the contract is deployed
    name: "My TNS"        # a descriptive name
    contractType: "TNS"   # identifies the type of service
    accountId: "KT1A56kL3haAxDwg6XycsBejoHb5Ubb9XVCT" # the address for the TNS contract
  }
}
```

With proper configuration, the names will be eventually available as "Tezos Names" entities on the API.

Currently we only support such service for Tezos blockchain.

### Chain's "one-off" events handling

To support out-of-the ordinary processing on the data collected and exposed by Conseil, the Lorre configuration supports special handling for generally-named "Chain Events".

Such events might be identified by the Block Level when they need to be handled.
Currently we only support one type of event, namely

 * `AccountsRefresh`: upon reaching certain levels, Lorre plans a full or partial reload of accounts data
   from the rpc node. This is instrumental, for example, to take into account the Tezos airdrop after Babylon protocol switch, that impacted many delegated contracts.

The configuration entry specifies, for the running Lorre instance, after which levels such "refresh" is needed, and allows to define a regular expression pattern to select only part of the accounts' hashes.

It will look like the following excerpt
```yaml
lorre.chainEvents: [
  {
    type: accountsRefresh,
    levels: {
      "tz1.*": [655000],
      ".*"   : [655361]
    }
  }
]
```
Here there's a request for `tz1` accounts after level `655000`, and a global one at level `655361`.