# Configuring Conseil

Conseil and Lorre need to be configured correctly or they won't run at all. 

## Basic Configuration

In the repository the file `src/main/resources/reference.conf` contains all application configuration items. Most of the default values should suffice for everyone. However, you will need to use a custom configuration file which will override `reference.conf` with the particular details of your deployment.

In most cases, you can create a config file of your own along this pattern:

```
conseil: {
  hostname: "0.0.0.0"
  port: 1337
}

platforms: {
  tezos: {
    #Replace this with the name of the Tezos network you want to use
    mainnet : { 
      node: {
        #Replace the below entries with the address of your Tezos node
        protocol: "http",
        hostname: "localhost",
        port: 8732
        pathPrefix: ""
      }
    }
  }
}

conseil: {
 db: {
  dataSourceClass = "org.postgresql.ds.PGSimpleDataSource"
  properties = {
    # Replace the below lines with details of your database configured with the Conseil database schema
    databaseName = "conseil"
    user = "myuser"
    password = "mypassword"
    url = "jdbc:postgresql://localhost:5432/conseil"
  }
  numThreads = 20
  maxConnections = 20
}
```

See the comments in the extract above for values which you will need to customize. This file will pull in defaults from `reference.conf` and only override the settings mentioned in it. 

Once you are satisfied with the file you can use it for [[Running Conseil]]. 

## Advanced Configuration

Coming soon..