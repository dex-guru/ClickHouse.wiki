## This branch includes 2 engines:
1. Web3Block
2. Web3Transaction

Both this engines only fetch data from a node and push to an attached MV

### Web3Block
```sql
CREATE TABLE {database}.{table_name}
( 
    `baseFeePerGas` UInt64,
    `difficulty` UInt64,
    `extraData` String,
    `gasLimit` UInt64,
    `gasUsed` UInt64,
    `hash` String,
    `logsBloom` String,
    `miner` String,
    `mixHash` String,
    `nonce` UInt64,
    `number` UInt64,
    `parentHash` String,
    `receiptsRoot` String,
    `sha3Uncles` String,
    `size`  UInt64,
    `stateRoot` String,
    `timestamp` UInt64,
    `totalDifficulty` String,
    `transactions` Array(String)
)
    ENGINE = Web3Block SETTINGS
        node_host_port = 'http://localhost:8000',
        message_format = 'JSONEachRow',
        polling_delay = 2;
```

Settings:
- node_host_port - node's url. only http
- message_format - only JSON
- polling_delay - interval between new block's checking


### Web3Transaction Poller


### How to build:
[Clickhouse doc](https://clickhouse.com/docs/en/development/build)
