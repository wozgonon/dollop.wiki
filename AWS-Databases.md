AWS provides a large choice of databases which makes choosing a database a challenge.
To help understand why there are so many database types I found this podcast very helpful https://se-radio.net/2013/12/episode-199-michael-stonebraker


## Database and caches


- Own instance - can run an instance of a database
- RDS - 99.95\% availablity
- Redshift - column based
- ElastiCache
- DynamoDB 99.99\% availablity



## AWS Relational Database Service (RDS)

Sends metrics to Cloudwatch, provides detailed (1 minute metrics) monitoring of every active database instance by default



- MySQL
- MariaDB
- Postgres
- Aurora - 9 read replicas can simulate MySQL or Postgres



- Microsoft SQL Server
- Oracle - BYOL


Check:
Proportion of a read replica to a primary DB
no effect on other read replicas
existing replication stops
read replica becomes a stand alone DB instance

### Deployments



Read replicas

-
Multi-AZ deployments (Aurora)
Aurora: asynchronous replication
Aurora: all instances are active
purpose HA,
Span at least 2 AZ
Automatic failover to read replica (Aurora) when a problem is detected.

Can create an Aurora Replica of a source PostgreSQL DB instance.

- Multi-AZ deployments (Non-Aurora)
- synchronous stand by,
Non-Aurora: synchronous replication;
Non-Aurora: only the primary instance is active; 
purpose HA,
Span at least 2 AZ
Automatic failover to standby (non-Aurora) when a problem is detected
- Multi-Region deployments, purpose DR,
Asynchronous replication
All regions are accessible and can be used for reads
Each region can have a Multi-AZ deployment
- Read replicas - asynchronous
purpose Scalability,
Asynchronous replication


### Subnet groups

Changing the DB subnet group of a DB instance

An existing DB Subnet group can be updated to add more subnets for existing Availability Zones.

Removing subnets from an existing DB subnet group can cause unavailability.

Updating an existing DB subnet group of a deployed DB instance is not currently allowed.
Explicitly changing the DB Subnet group of a deployed DB instance is not currently allowed.



### Manual backups/snapshots

DB instance must be in the AVAILABLE

- Automated backups and automated snapshots don't occur while a copy is executing in the same region for the same DB instance.
- up to 100 manual snapshots per region
- Creating DB snapshot on a Single-AZ DB instance results in a brief I/O suspension. seconds to minutes, depending on the size and class of your DB instance. 
- Multi-AZ DB instances are not affected by this I/O suspension since the backup is taken on the standby.



```
aws rds create-db-snapshot \
    --db-instance-identifier mydbinstance \
    --db-snapshot-identifier mydbsnapshot 
```

### Automated snapshots

A full snapshot of your database instance is taken every day during the specified backup window

 and incremental snapshots are taken every 5 minutes??? Is this true


These backups include entire database instance not the individual databases.

 The automated backups can be taken when the database instance is in ACTIVE state only.

Long Term Retention
RDS automated backups only provide a 35-day retention period, create manual snapshots if you want to keep the database backups longer.

Cross-Region Backup
Automated backup allows you to recover a database in the same AWS region as the database. 

DR
to automatically recover your database in another AWS region, you need to use manual snapshots. 
copied to the other region, where it can then be restored.


Surviving Database Deletion

terminate a database, the RDS console prompts you to take a snapshot. 
In case of human error or breach, a snapshot might not be generated. 

If an RDS database instance is accidentally terminated and a manual snapshot wasn’t taken prior, the entire database and backup will be deleted because the automated backup data is part of the database transaction logs. 


RDS Automatic Backup Settings: take automated backups, daily backup window, weekly mainentence window

### Sharing snapshots

Add IDs for the AWS accounts that are authorized to restore the manual snapshot.

```
aws rds modify-db-snapshot-attribute \ 
--db-snapshot-identifier manual-snapshot1 \ 
--attribute-name restore \ 
--values-to-add '["111122223333","444455556666"]'  

aws rds modify-db-snapshot-attribute \ 
--db-snapshot-identifier manual-snapshot1 \ 
--attribute-name restore \ 
--values-to-remove '["444455556666 "]' 
```

share DB snapshots that have been encrypted "at rest" 
Share the AWS Key Management Service (AWS KMS) encryption key that was used to encrypt the snapshot with any accounts that you want to be able to access the snapshot.


can copy automated or manual DB snapshots. After you copy a snapshot, the copy is a manual snapshot.


You can have up to five snapshot copy requests in progress to a single destination region per account.

A cross-region snapshot copy can take hours to complete.

```
aws rds copy-db-snapshot \
    --source-db-snapshot-identifier mysql-instance1-snapshot-20130805 \
    --target-db-snapshot-identifier mydbsnapshotcopy \
    --copy-tags
```


### Encryption at rest

To enable encryption at rest for an existing unencrypted DB instance:

create a snapshot of your DB instance
create an encrypted copy of that snapshot. 

restore a DB instance from the encrypted snapshot so you have an encrypted copy of your original DB instance.

### DB Instance class


- Standard - not EBS optimized, top out at 10,000 Mbps disk throughput
- Memory optimized - EBS optimized, dedicated bandwidth for EBS storage
- Burstable - Burst capable for dev, test, non-production


### RDS Backtrack for Amazon Aurora with MySQL compatibility

Enable Backtrack feature 

Backtrack "rewind" clusters to a specific point in time (POT), without using backups. 

Currently supported only by Aurora MySQL 5.6 database engine.

Target backtrack window - say 24 hours in order to backtrack to any point in last 24 hours.  Up to 72 hours.  DOes not work for cross region replication.

Actual backtrack window might be smaller, depends on change records (database changes).



### InnoDB storage engine

Auto backup



Aria is a storage engine for the MariaDB and MySQ

### MySQL and MariaDB


- Page size 16 KB (8KB for others)
- Storage engine: InnoDB - MySQL can use MyISAM and MariaDB can use XtraDB


### Postgres


- Page size 8 KB 
- Storage engine: PostgresSQL (not InnoDB)


### Aurora


- Up to 9 read replicas
-  can simulate MySQL or Postgres
- virtualized storage layer
- Own storage engine (not InnoDB)


Aurora cluster volume - shared by all replicas in an AZ (so they don't need their own storage)

### Aurora serverless

MySQL/Aurora

automatically start up, shut down, scale

## Redshift

Based on Postgres SQL
Column store

ODBC/JDBC

Compression encoder - optionally per column

Node types:

- Leader Node - just one at a time, coordinates compute nodes
- Dense compute node - <= 326 TB  SSD
- Dense storage node - <= 2 PB Magnetic
- Node Slice -
Compute nodes are partitioned into Slices,
each with a share of memory and disk and workload


Sort key - Table data stored on disk in sorted order 

Distribution style/strategy:

- ALL - compute nodes have all data
- EVEN - data distributed evenly across compute nodes (default)
- KEY - data distributed across compute nodes by key


COPY command loads data in parallel from S3 and other data sources

```
COPY <file> -> Redshift
```

WLM - workload management - queues prioritize queries

snapshots - restore to new cluster

### Security

KMS - encryption at rest and in transit - require\_ssl parameter

Cluster management
Cluster connectivity
Database access

### Amazon Redshift Spectrum

SQL against exabytes of unstructured data without loading

## ElastiCache

### Memcached

Does not support HA configuration

In memory 

key value store

auto node replacement and node discovery

### Redis

Support HA configuration

Sophisticated

fast 200-600 micro second access

replication and persistence

ElastiCache Redis Cluster managed as stateful entity with failover.

## DynamoDB

table is collection of items, items are collections of attributes.
max item size is 400 KB

Burst Capacity 300 seconds of unused read and write capcity (peak load of 5 minutes over normal expected load)

Adaptive capacity - peak demand on a single partition - r/w hot partitions without being throttled provied total provisioned capacity for table is not exceeded..   Additional RCUs allocated to hot partitions. (will be throttled 5-30 minutes before adaptice capacity kicks in).  enabled by default


### Provisioned capacity

- One write capacity unit (WCU) provides up to one write per second 1K in size, enough for 2.5 million writes per month \$0.47 per WCU
- One read capacity unit (RCU) provides up to two reads persecond, enough for 5.2 million reads per month \$0.09 per RCU

```
For items up to 4 KB in size, one RCU can perform two eventually consistent read requests per second
For items up to 4 KB in size, one RCU can perform one strongly consistent read requests per second

For 25 strongly consistent reads of 15KB each
15 KB is 4 chunks of 4KB
25*4= 100 RCU

For 25 eventually consistent reads of 15KB each
15 KB is 4 chunks of 4KB
25*4*2= 50 RCU

For 100 writes of 512bytes each
Each 512kb write uses up 1KB
So 1*100= 100 WCU
```

- Replicated write capacity units (rWCU) for Global Tables
- Pay per use
- Indexed data storage DynamoDB charges an hourly rate per GB of disk space that your table consumes. \$0.25 per GB.  SSD backed



- Table
- Partition
- Primary key
- Partition key
- Sort key
- Secondary Global index - different partition key and sort key, created at any time
- Secondary local index - same partition key, different sort key, created when table is created
- Global  Secondary index
-  streams - CRUD stream record before and after
-  ??
- Does not encrypt data at rest - Does not provide SSE, for encryption of data at rest use client side encryption


### DynamoDB Accelerator (DAX)}

DynamoDB Accelerator (DAX)  - managed, highly available, in-memory cache for DynamoDB , to 10x performance improvement from milliseconds to microseconds.

### DynamoDB Local

### Query request

Query operation finds items based on primary key values. 

query any table or secondary index that has a composite primary key (a partition key and a sort key).

```
aws dynamodb query \
    --table-name MusicCollection \
    --projection-expression "SongTitle" \
    --key-condition-expression "Artist = :v1" \
    --expression-attribute-values file://expression-attributes.json

\# Contents of expression-attributes.json:

{
    ":v1": {"S": "No One You Know"}
}
```

#### Scan request

By default, the scan operation processes data sequentially. 

DynamoDB returns data to the application in 1MB  increments
and an application performs additional scan operations to retrieve the next 1MB of data.


```
aws dynamodb scan \
    --table-name MusicCollection \
    --filter-expression "Artist = :a" \
    --projection-expression "#ST, #AT" \
    --expression-attribute-names file://expression-attribute-names.json \
    --expression-attribute-values file://expression-attribute-values.json


# Contents of expression-attribute-names.json:
{
    "#ST": "SongTitle",
    "#AT":"AlbumTitle"
}

\# Contents of expression-attribute-values.json:

{
    ":a": {"S": "No One You Know"}
}
```


### Item level access control

Fine Grained Access Control (FGAC) gives a DynamoDB table owner a high degree of control over data in the table. Specifically, the table owner can indicate who (caller) can access which items or attributes of the table and perform what actions.

- FGAC provides item level access control.
- With FGAC, an application requests a security token that authorizes it to access only specific items in a specific DynamoDB table. With this token, the end user application agent can make requests to DynamoDB directly. Upon receiving request, DynamoDB uses IAM to authenticate request and determine the capabilities allowed for the user (incl. API-level permissions through IAM service integration).

- Per-Client Embedded Token, provides level access control.
- No charge for  FGAC. Only pay for the provisioned throughput and storage associated with the DynamoDB table.


- Amazon API Gateway as a proxy for DynamoDB -By using proxy, providess item level access control.



### Local secondary index

- A local secondary index lets you query over a single partition, as specified by the hash key value in the query. 
- A global secondary index lets you query over the entire table, across all partitions.

The key of a local secondary index consists of a hash key and a range key.
For each hash key, the total size of all indexed items must be 10 GB or less.

When you query a local secondary index, you can choose either eventual consistency or strong consistency.


## Amazon Neptune

Graph DB

edges vertitices each with attributes

read replicas

POT

S3 backeup continuous

AZ replication



## Amazon DocumentDB}

 (with MongoDB compatibility) 

## Migration

### AWS Database Migration Service (DMS)}


-Migrate databases to AWS 
- Source database remains fully operational during migration
- homogeneous migrations such as Oracle to Oracle
- heterogeneous migrations between different database platforms, such as Oracle or Microsoft SQL Server to Amazon Aurora. 
- you can continuously replicate data with high availability and consolidate databases into a petabyte-scale data warehouse by streaming data to Amazon Redshift and Amazon S3



### AWS Schema Conversion Tool (SCT)}






## AWS Global Databases

### DynamoDB Global Tables


- identical tables in multiple regions.
- Replicated write capacity units (rWCU) for Global Tables
- strongly consistent reads in regions only 

```
global table = collection of one or more DynamoDB tables
replica table = single DynamoDB table that is part of a global table - a global table can have one replica table per region
```


### Amazon Aurora Global Database

- Primary region writing
- Secondary region reading
