Basics of working data

###  Types of data
- Structured (tabular)
- unstructured (no notion of fields, labels, etc)/VIdeo, image, audio
- semi-structured (log files), some structure of a log line, import/export format (CSV, XML), no schema

###  Database types
- **Relational**: structure data, optimised, SQL
- MSSQL, AD integration


- **Non**-relational: stored in collections or containers
- document database/formatted as xml/json
- Cassandra: wide-column store/ row & col, without a schema
- KV store/ performant/ scale
- graph database/ model for specific problem, perform querying of relationship between entities

- Redies: IMDB, KV store
- Cassandra: wide-column store
- Azure CosmosDB: document store, graph DB, KV store = all in one

### CosmosDB
- json document, saved. Under "Items", Query

###  Data workloads
- **Transactional** / ACID / OLTP
- **analytical** / lower vol of read-only/ Data Warehouse/ OLAP
- different schema, no shared resources

### Batch data
- periodically transfer data for analytical querying, on schedule
- ETL tools
- combine data into single data warehouse over a large data set
- efficiency to build/traditional database structure

### Streaming data
- near real time
- only results
- queries are predefined
- difficult to combine dataset


### Answer business intelligence question
- batch data: quick. minimal change.
- ETL tool: Azure Data factory, on schedule, 
- Azure SQL DB/ Azure Synapse for Data warehouse
- Power BI run against OLAP database over Office 365 license
- Azure data factory: pipeline, query/combine/select columns/write output






