
source: https://github.com/cloudnative-pg/cloudnative-pg

in our case we set the namespace to 'postgres-ha', you may want to change that:

`export Namespace=postgres-ha`

## installation

### _kubectl_ plugin

### CloudNativePG cluster manager

### local persistent storage

The nodes will provide some local storage to the PostgreSQL instances.

## access PostgreSQL

### through services

search for services:

```sh
kubectl get services -n $Namespace

```

## monitoring

### get status overview over cluster

you need to install the [kubectl plugin](#kubectl-plugin) first.


command `kubectl cnpg status cluster-01 -n $Namespace`

outputs:
```sh
Cluster Summary
Name                 postgres-ha/cluster-01
System ID:           7470193243771822102
PostgreSQL Image:    ghcr.io/cloudnative-pg/postgresql:16.4
Primary instance:    cluster-01-1
Primary start time:  2025-02-11 16:05:08 +0000 UTC (uptime 20h14m31s)
Status:              Cluster in healthy state 
Instances:           3
Ready instances:     3
Size:                1.2G
Current Write LSN:   0/6D000000 (Timeline: 1 - WAL File: 00000001000000000000006C)

Continuous Backup status
Not configured

Streaming Replication status
Replication Slots Enabled
Name          Sent LSN    Write LSN   Flush LSN   Replay LSN  Write Lag  Flush Lag  Replay Lag  State      Sync State  Sync Priority  Replication Slot
----          --------    ---------   ---------   ----------  ---------  ---------  ----------  -----      ----------  -------------  ----------------
cluster-01-2  0/6D000000  0/6D000000  0/6D000000  0/6D000000  00:00:00   00:00:00   00:00:00    streaming  async       0              active
cluster-01-3  0/6D000000  0/6D000000  0/6D000000  0/6D000000  00:00:00   00:00:00   00:00:00    streaming  async       0              active

Instances status
Name          Current LSN  Replication role  Status  QoS         Manager Version  Node
----          -----------  ----------------  ------  ---         ---------------  ----
cluster-01-1  0/6D000000   Primary           OK      BestEffort  1.25.0           kubian31
cluster-01-2  0/6D000000   Standby (async)   OK      BestEffort  1.25.0           kubian10
cluster-01-3  0/6D000000   Standby (async)   OK      BestEffort  1.25.0           kubian20
```
