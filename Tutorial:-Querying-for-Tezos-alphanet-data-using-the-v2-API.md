# Querying for Tezos alphanet data using the v2 API

In this walkthrough, we will use version two of the Conseil API to query for some Tezos alphanet blockchain data.

## Metadata Queries

Let us first use the metadata queries to ensure we can get the data we want. 

### Querying for platforms

First, let's confirm Tezos data is indeed available from the current Conseil instance:

Method: GET

URL: {{protocol}}://{{hostname}}:{{port}}/v2/metadata/platforms

Returned data:
```json
[
    {
        "name": "tezos",
        "displayName": "Tezos"
    }
]
```

Great, Tezos is indeed supported!

### Querying for networks

Now let's confirm which Tezos networks this Conseil instance offers data for:

Method: GET

URL: {{protocol}}://{{hostname}}:{{port}}/v2/metadata/tezos/networks

Returned data:
```json
[
    {
        "name": "alphanet",
        "displayName": "Alphanet",
        "platform": "tezos",
        "network": "alphanet"
    }
]
```

Alphanet is also supported by this instance! Some other Conseil instances might support multiple networks.

### Querying for available entities

Now we need to understand what kinds of data we can query from our Conseil instance. 

Method: GET

URL: {{protocol}}://{{hostname}}:{{port}}/v2/metadata/tezos/alphanet/entities

Returned data:
```json
[
    {
        "name": "blocks",
        "displayName": "Blocks",
        "count": 137532,
        "network": "alphanet"
    },
    {
        "name": "accounts",
        "displayName": "Accounts",
        "count": 5501,
        "network": "alphanet"
    },
    {
        "name": "operation_groups",
        "displayName": "Operation groups",
        "count": 966144,
        "network": "alphanet"
    },
    {
        "name": "operations",
        "displayName": "Operations",
        "count": 978238,
        "network": "alphanet"
    },
    {
        "name": "fees",
        "displayName": "Fees",
        "count": 259,
        "network": "alphanet"
    }
]
```

So this means we can query for information about blocks, accounts, operation groups, operations and fees. 