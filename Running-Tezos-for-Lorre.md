## Running a Tezos node for Lorre indexing

### Running Tezos testnets

To run testnets check out current latest testnet on https://tezos.gitlab.io/introduction/test_networks.html and use  prepared script mentioned there. 

### Running Tezos mainnet

You will need to run a Tezos node in archive mode so Lorre can pull data from it for its indexing. Here, we describe how to run Tezos in a Docker container. 

First, prepare a configuration file called `config.json` for the Tezos container along the lines of this example:

```json
{ 
"data-dir": "/var/run/tezos/node/data",
"rpc": { "listen-addrs": [ ":8732" ] },
"p2p": { "listen-addr": "[::]:9732" },
"shell": {"history_mode": "archive"}
}
```

Please note again that we want to run in archive mode so a full set of blockchain data is available for Lorre. 

Next we'll create a couple of directories to hold Tezos data:

```bash
$ sudo mkdir /data  && sudo mkdir /data/tezos
```

Ensure the settings are set up correctly:

```bash
$ sudo chown $USER /data/tezos
```

Now copy the config file from before to the newly-created directory:
```bash
$ cp config.json /data/tezos
```

We need to create a Docker compose file. Save this into a file called `docker-compose.yml` and replace the default values with any custom settings you are using:

```yaml
version: "3"
services:  
  mainnet:
    image: tezos/tezos:mainnet
    command: ["tezos-node"]
    hostname: node
    ports:
      - "8732:8732"
      - "9732:9732/udp"
    volumes: 
       - "/data/tezos:/var/run/tezos/node"
    deploy:   
      resources:
        limits:
          cpus: '1'
          memory: 4096M
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 10
```

To run the node for a testnet rather than the Tezos mainnet, you will have to replace `image: tezos/tezos:mainnet` with something like `image: tezos/tezos:carthagenet`.

Finally, run this comment to start up the Tezos node:

`docker-compose up`

Congratulations, if all went well, you have a running Tezos node!
