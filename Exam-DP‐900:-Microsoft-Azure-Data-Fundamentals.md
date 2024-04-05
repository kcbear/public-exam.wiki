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
Using Batch data
- batch data: quick. minimal change.
- ETL tool: Azure Data factory, on schedule, 
- Azure SQL DB/ Azure Synapse for Data warehouse
- Azure data factory in 4 steps: pipeline, query/combine/select columns/write output
- Power BI run against OLAP database over Office 365 license, build visualization

Using Streaming data
- Azure SQL DB (cannot output), (cannot pull from DB)Stream Analytics
- Website -> Azure event hub (Messaging)-> Stream Analytics, near real-time results
- Stream analytics, require customer data for lookup reference data, query Azure SQL DB on new record
- solution

<img src="https://github.com/kcbear/AZ-exam/assets/26342445/0e1a13fa-a7f9-40c3-9c73-26d48f6f1afd" width="500" height="300">

### Azure Data Factory/ cloud based, data integration service, orchestration
- Data Processing Challenges: require to combine/transform multiple data sources for an insight
- ETL/
- ELT/ Azure Synapse, as cheaper now

Data Factory on Azure Ecosystem
- Migration? 1 time DB migration: DMA, DMS, file migration: Databox, Azure file sync. ADF for periodic, batch
- STreaming? orchestrate/mobile event hubs, IoT hubs
- Transformations? data flow, Databricks for complex   

SQL server integration
- on prem MSSQL, mature, less cloud connector
- limited scalability
- ADF run SSIS package

*Data Factory consideration
- ADF v1 and V2
- v1: JSON configuration
- v2: GUI (recommend)
- build options: PowerShell, .NET, Python, REST, ARM
- DEVops, Key Vault
- many interaction with other service
- ADF is not a data storage solution and you write data to destination
- security HTTP/TLS enable

ADF 6 main components 
- activities
- pipeline: GUI or code
- Integration runtime: compute resource
- Trigger: scheduler
- linked service, connecting to source/output: *Azure SQL, blob, Cosmos DB*
- data set: file, SQL tables, etc
- up to 800 in same Azure subscription

say Activity to call a DB store proc, which requires u to define Activity and Linked service to target DB 

<img src="https://github.com/kcbear/AZ-exam/assets/26342445/14e6e07f-ef4d-4b3b-8beb-2d78d673ebdb)" width="500" height="300">


Integration runtime provision
- Azure IR: public end point
- self hosted IR: private, on prem
- Azure SSIS IR
- Auto Resolve Integration Runtime

Linked Service and Datasets
- Data store: Azure SQL, Cosmos DB, and 87 total
- External Compute service: Azure ML, Databricks, etc

Dataset = Data structure
- SQL DB -> Tables
- blob storage -> Files

Triggers
- when pipeline runs
- 3 types: schedule (on/at), tumbling window (every 2hours), Event based (file arrival)

Summary

<img src="https://github.com/kcbear/AZ-exam/assets/26342445/a9392e12-c0c5-49dd-8124-b90bc8a13696" width="400" height="200">


### Essentials Azure Databricks
Tool to process large amount of data
- cloud based Spark: Streaming, ML, Graph API, SQL/DataFrames
- integration with Azure AD, ADF, Azure Storage
- Security Compilances: PCIDSS, FedRAMP
- Cluster autoscale
- Workspace -> NOTEBOOK to read/write/query/visualize datasets

Capabilities: ETL, ML, Streaming
- ETL: ADF, plenty of connector options

<img src="https://github.com/kcbear/AZ-exam/assets/26342445/76f22507-3277-4d10-a312-2c828cb670ce" width="500" height="300">

- Machine learning
MLflow for E2E ML lifecycle, Azure ML and Azure Devops

<img src="https://github.com/kcbear/AZ-exam/assets/26342445/526023e7-c0b3-4a0a-b120-702878136f95" width="500" height="300">

- Streaming
Structure streaming/Spark SQL Engine/DataFrame API/Queriable via SQL/IoT, Sensors, social network 

e.g. finding the neighbourhood giving most tips:

<img src="https://github.com/kcbear/AZ-exam/assets/26342445/26d4a42e-cd1c-416d-9f3d-6e545c0baf9d" width="500" height="300">

### Azure Synapse Analytics,  Modern Data Warehouse architecture
single environment for multiple integrated Azure services

<img src="https://github.com/kcbear/AZ-exam/assets/26342445/42ab1135-f996-414f-a97a-3a1ec8297da7" width="600" height="400">

- Synapse workspace/Studio
- Storage/Compute/Ingestion.Orchestration/Monitoring/Connected services
- compute/serverless SQL pool/ pay for amount of data processed

<img src="https://github.com/kcbear/AZ-exam/assets/26342445/3333a8f4-5001-4375-90dc-29c52aa41fcb" width="600" height="400">

Synapse pipeline
- ingest/transform/orchestrate

Dedicated SQL Pool/Azure SQL Data Warehouse
- SQL server VS Massive Parallel Processing (MPP) architecture
- compute and storage separate
- map and reduce

<img src="https://github.com/kcbear/AZ-exam/assets/26342445/8cacaf7a-d09a-4aa3-9fc4-a15e29f34d33" width="600" height="400">

- polybase/ read.write T-SQL to external storage/file.csv.parquest.etc
- External Table not store data but define schema of the file

Spark on Synapse
- read data/dataframe/transform/filter/write







