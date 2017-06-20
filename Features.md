Hyperledger Iroha Network Monitor ![](https://github.com/hidenakB3/iroha-network-tools/blob/master/Iroha%EF%BD%B0explorer_mockup%EF%BD%B0roughimag.PNG)

## Home tag
Update display at 10 second intervals.
### Summary  area
- Best Block
  - Block height
- AVG Block time
  - Block generation time (average)
- Best Transaction
  - Number of Transactions
- AVG Transaction time
  - Transaction creation time
- Throughput
  - Process transactions per second / The largest throughput ever
- Transaction Latency
  - time from submission to sumeragi to commit
  - distribution of transaction latencies at each validating server.  (> Display in next page)
    - e.g., https://seaborn.pydata.org/examples/simple_violinplots.html
- Active nodes
  - active nodes / total nodes
- Uptime
  - Current availability of network as a whole (%)
- Change in throughput(graph)
- Change in latency(graph)
- Number of transactions per day(graph)
- Number of Pending Transactions per day(graph)

### World Map Area
* Plot node on the world map from location information of node.
* Make it intuitive to understand "node type (Leader or varidate node)" or "active or non-active".

### Node List area
- Type
  - L: Leader node / V: varidate node
- Name
- public key
- hijiri (trust) score
- Latency
- peers
- uptime
  - age of node's longest current connection

### Node Information (detail)　　
Display in next page.
- Type
- Name
- version
- public key
- IP Adress
- hijiri (trust) score
- Latency
- peers
- last transaction
- last transaction　hash
- pending transaction
- uptime

## Assets tag
- Information about assets
- Information about transfers of assets

## Transactions tag
- Search
  - Ability to query for transactions by accounts or transaction hash
- Transactions list
  - hash
  - from
  - to
  - value
- Transactions Information (detail)
   - It would be nice if you could show various information in a cool way with an interface like [[[issue #1]3D Interface|https://github.com/hyperledger/iroha-network-tools/issues/1]]
- Pending Transactions list
