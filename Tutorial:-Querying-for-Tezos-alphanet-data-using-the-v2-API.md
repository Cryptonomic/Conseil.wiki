# Querying for Tezos alphanet data using the v2 API

In this walkthrough, we will use version two of the Conseil API to query for some Tezos alphanet blockchain data.

You will need to either run your own Conseil instance or ask Cryptonomic for access to their `dev` instance going against the Tezos alphanet.

URLs in this tutorial have these placeholders in them:
- {{protocol}} - HTTP or HTTPS
- {{hostname}} - Conseil hostname, e.g. `localhost`
- {{port}} - Conseil port, e.g. `443` or `1337`

All queries require an API key to work. You will either need to set an API key in your own Conseil instance or request one from Cryptonomic if you are using their server. In any case, an HTTP header called `apiKey` needs to be set with the value set to a valid API key. 

Finally, all POST queries in this tutorial expect the `Content-Type` header to be set to `application/json`. 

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

### Getting attributes for entities

The entities above effectively correspond to tables in the Conseil database. Let's now investigate what which columns from these tables are available. Here is the query for operations metadata:

Method: GET

URL: {{protocol}}://{{hostname}}:{{port}}/v2/metadata/tezos/alphanet/operations/attributes

Returned data:

```json
[
    {
        "name": "operation_id",
        "displayName": "Operation id",
        "dataType": "Int",
        "cardinality": 978326,
        "keyType": "UniqueKey",
        "entity": "operations"
    },
    {
        "name": "operation_group_hash",
        "displayName": "Operation group hash",
        "dataType": "String",
        "cardinality": 966232,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "kind",
        "displayName": "Kind",
        "dataType": "String",
        "cardinality": 8,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "level",
        "displayName": "Level",
        "dataType": "Int",
        "cardinality": 137398,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "delegate",
        "displayName": "Delegate",
        "dataType": "String",
        "cardinality": 66,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "slots",
        "displayName": "Slots",
        "dataType": "String",
        "cardinality": 355113,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "nonce",
        "displayName": "Nonce",
        "dataType": "String",
        "cardinality": 4268,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "pkh",
        "displayName": "Pkh",
        "dataType": "String",
        "cardinality": 674,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "secret",
        "displayName": "Secret",
        "dataType": "String",
        "cardinality": 674,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "source",
        "displayName": "Source",
        "dataType": "String",
        "cardinality": 1166,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "fee",
        "displayName": "Fee",
        "dataType": "Decimal",
        "cardinality": 430,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "counter",
        "displayName": "Counter",
        "dataType": "Decimal",
        "cardinality": 10921,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "gas_limit",
        "displayName": "Gas limit",
        "dataType": "Decimal",
        "cardinality": 384,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "storage_limit",
        "displayName": "Storage limit",
        "dataType": "Decimal",
        "cardinality": 103,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "public_key",
        "displayName": "Public key",
        "dataType": "String",
        "cardinality": 1097,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "amount",
        "displayName": "Amount",
        "dataType": "Decimal",
        "cardinality": 6574,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "destination",
        "displayName": "Destination",
        "dataType": "String",
        "cardinality": 4297,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "parameters",
        "displayName": "Parameters",
        "dataType": "String",
        "cardinality": 518,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "manager_pubkey",
        "displayName": "Manager pubkey",
        "dataType": "String",
        "cardinality": 202,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "balance",
        "displayName": "Balance",
        "dataType": "Decimal",
        "cardinality": 757,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "spendable",
        "displayName": "Spendable",
        "dataType": "Boolean",
        "cardinality": 1,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "delegatable",
        "displayName": "Delegatable",
        "dataType": "Boolean",
        "cardinality": 1,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "script",
        "displayName": "Script",
        "dataType": "String",
        "cardinality": 154,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "status",
        "displayName": "Status",
        "dataType": "String",
        "cardinality": 4,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "block_hash",
        "displayName": "Block hash",
        "dataType": "String",
        "cardinality": 137391,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "block_level",
        "displayName": "Block level",
        "dataType": "Int",
        "cardinality": 137392,
        "keyType": "NonKey",
        "entity": "operations"
    },
    {
        "name": "timestamp",
        "displayName": "Timestamp",
        "dataType": "DateTime",
        "cardinality": 137392,
        "keyType": "NonKey",
        "entity": "operations"
    }
]
```

Wow, that's a lot of attributes to explore! Observe that the returned data lists for each attribute things like its cardinality, i.e. how many unique values the attribute has, and data type. 

Querying for attributes for blocks and accounts is left as an exercise for the reader!

### Getting unique operation kinds

Let's now figure out how many different kinds of operations Conseil has in its database.

Method: GET

URL: {{protocol}}://{{hostname}}:{{port}}/v2/metadata/tezos/alphanet/operations/kind

Returned data:
```json
[
    "seed_nonce_revelation",
    "delegation",
    "transaction",
    "activate_account",
    "origination",
    "reveal",
    "double_baking_evidence",
    "endorsement"
]
```

Of course, Tezos supports more operation kinds but these are just the ones Conseil came across in alphanet at the point at which it was queried. 

Now that we know how to use metadata queries to understand the available data, we can move on to querying for data.

## Data Queries

Now that we are armed with all the metadata we need, we can actually start pulling the data we want.

The query bodies for data queries can be pretty complicated so make sure you read the [latest spec](https://github.com/Cryptonomic/Conseil/blob/master/doc/MetadataAndQuery.md) to ensure you understand the payloads shown here. 

### Fetching delegations in a block range

Let's try to find all delegations between blocks 10,000 and 12,000 and report both the delegators and the bakers they are delegating to.

Method: POST

URL: {{protocol}}://{{hostname}}:{{port}}/v2/data/tezos/alphanet/operations

Body:
```json
{
"fields": ["operation_group_hash", "block_level", "kind", "source", "delegate"],
"predicates": [
  {
    "field": "kind",
    "operation": "in",
    "set": [
      "delegation"
    ],
    "inverse": false
  },
  {
    "field": "block_level",
    "operation": "between",
    "set": [
      10000, 12000
    ],
    "inverse": false
  }
],
  "orderBy":[
    {
      "field":"balance", 
      "direction": "desc"
    }
  ],
  "limit": 1000
}
```

Returned data:

```json
[
    {
        "source": "tz1SsvTqeMmR9FW1D81dw9AaZPPwxSKFGuja",
        "block_level": 10232,
        "operation_group_hash": "onjnC72xRyE1Z2mydkGPRJkmiawFi9Y78JVKQQo4chd7oJLcFrz",
        "delegate": "tz1SsvTqeMmR9FW1D81dw9AaZPPwxSKFGuja",
        "kind": "delegation"
    },
    {
        "source": "tz1db53osfzRqqgQeLtBt4kcFcQoXJwPJJ5G",
        "block_level": 11143,
        "operation_group_hash": "op4GYeewLZt9kvv3PYDWJph9cAZTVirrp6uJXVbxBg7JWnULg34",
        "delegate": "tz1db53osfzRqqgQeLtBt4kcFcQoXJwPJJ5G",
        "kind": "delegation"
    },
    {
        "source": "KT1Bq7LEmYJyjghJAMMxt3V9FqXy9pfXAqrq",
        "block_level": 11826,
        "operation_group_hash": "opPs7KAVZHdieascPba2KwK5EkmHvX7ZyjGkrVWYepFLUQRg4qV",
        "delegate": "tz1LdZ6S8ScNMgaCLqrekDvbBWhLqtUebk23",
        "kind": "delegation"
    },
    {
        "source": "tz1Q9oZm21A3jhHjNUtrnVYEy8PbUeBf2wUV",
        "block_level": 11029,
        "operation_group_hash": "oodzAkkQyYeUHN9SpLf4dnGwcehxsY9UKGTXVoekc4ogX5R9a9Q",
        "delegate": "tz1Q9oZm21A3jhHjNUtrnVYEy8PbUeBf2wUV",
        "kind": "delegation"
    },
    {
        "source": "tz1bxe2zpe15B2TKajfT67Zp5oey6ptb5bsv",
        "block_level": 11236,
        "operation_group_hash": "onrpv2ana8A3X5T97hi2HGESd4frNfpuHuXL2mNAxwuhwZP25jH",
        "delegate": "tz1bxe2zpe15B2TKajfT67Zp5oey6ptb5bsv",
        "kind": "delegation"
    }
]
```

In the above query we
- asked for five specific columns
- applied two conditions
- set a specific sort order
- limited the returned results to 1,000 records.

As it turns out, there were five delegation operations between blocks 10,000 and 12,000.

### Fetching the top ten accounts delegating to a specific baker

Assuming, dear reader, you did your homework and had a look at the accounts metadata, we can now fetch some data about accounts. Let's find out who the top ten accounts are by balance delegating to tz3WXYtyDUNL91qfiCJtVUX746QpNv5i5ve5. 

Method: POST

URL: {{protocol}}://{{hostname}}:{{port}}/v2/data/tezos/alphanet/accounts

Body:

```json
{
"fields": ["account_id", "balance", "manager"],
"predicates": [
  {
    "field": "delegate_value",
    "operation": "eq",
    "set": [
      "tz3WXYtyDUNL91qfiCJtVUX746QpNv5i5ve5"
    ],
    "inverse": false
  }
],
  "orderBy":[
    {
      "field":"balance", 
      "direction": "desc"
    }
  ],
  "limit": 10
}
```

Returned results:

```json
[
    {
        "account_id": "tz3WXYtyDUNL91qfiCJtVUX746QpNv5i5ve5",
        "balance": 5039779731129,
        "manager": "tz3WXYtyDUNL91qfiCJtVUX746QpNv5i5ve5"
    },
    {
        "account_id": "KT1N82y6jxThaot6bQC71SjGLDAgrpbchhJm",
        "balance": 100097400,
        "manager": "tz1efSQdjbTut8NyqE6VEj6CcyRP5mL97SNi"
    },
    {
        "account_id": "KT1QTN1gQcriFXH66CbuGiSthTQMSn132Xea",
        "balance": 49997400,
        "manager": "tz1eTWXji7vyujRKgTWooxtNJ9v1vaZAcoZM"
    },
    {
        "account_id": "KT1KMULX2UzK5TEoYNdpG6yVadyAkSLAVQEQ",
        "balance": 30008700,
        "manager": "tz1efSQdjbTut8NyqE6VEj6CcyRP5mL97SNi"
    },
    {
        "account_id": "KT1HkQP7vjzz7pVUbfvpcXFRLwCaexAWZF1C",
        "balance": 9700000,
        "manager": "tz1avC8UZU9ac4D6vM2uvsMJrD1bCCs3H1bF"
    },
    {
        "account_id": "KT19RhkHK8ssqXX1VxSSpyuyMXHK6V9RHizs",
        "balance": 700000,
        "manager": "tz1gMB9okXn69i72trh5mRHPCXShzezEAooR"
    },
    {
        "account_id": "KT1DjgmUxRZt5evA99somusn96Sjdnj1mhkd",
        "balance": 239200,
        "manager": "tz1TMy2CNtiUViYp4LmkwaNAatMxYgvdKa5a"
    },
    {
        "account_id": "KT1S3aDfc5CJqSXDXnyJVarmywDBFg9SaH1M",
        "balance": 197400,
        "manager": "tz1eTWXji7vyujRKgTWooxtNJ9v1vaZAcoZM"
    },
    {
        "account_id": "KT1V3ri4nnNQTsG52ypMQhZsnZpJEDi6gB4J",
        "balance": 0,
        "manager": "tz1aCy8b6Ls4Gz7m5SbANjtMPiH6dZr9nnS2"
    },
    {
        "account_id": "KT1UAq7cAaaza2Kf48fF9zAPhkiVgVd86Neo",
        "balance": 0,
        "manager": "tz1efSQdjbTut8NyqE6VEj6CcyRP5mL97SNi"
    }
]
```

So there we have it..there are some zero balance accounts delegating to this rather well-endowed baker!

## Conclusion

Thanks for reading this tutorial so far. If you encountered any issues, feel free to join our Riot group for [developers](https://matrix.to/#/!rUwpbdwWhWgKINPyOD:cryptonomic.tech) and get help. As people read this tutorial and provide feedback, we will add more example queries so make sure to come back here to learn more. Happy querying!