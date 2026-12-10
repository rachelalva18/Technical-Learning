# AWS, S3, Spark, Kafka and Elasticsearch: Study Notes

## 1. The Big Picture

These five technologies are commonly combined to build **data platforms**: collect data, store it, process it and make it searchable.

| Technology | Role in one line |
|---|---|
| **AWS** | The cloud platform that provides compute, storage, networking and managed services |
| **S3** | Durable, scalable object storage (the "data lake" foundation) |
| **Spark** | Distributed engine for large-scale data processing and analytics |
| **Kafka** | Distributed event streaming platform (real-time data backbone) |
| **Elasticsearch** | Distributed search and analytics engine (fast search, filtering, aggregations on logs and documents) |

### Typical Architecture

```
 Sources (apps, devices, CRM, logs, DB changes)
        │
        ▼
     Kafka  ──────────────►  Spark Streaming / Flink  ──►  Elasticsearch ──► Kibana / apps
   (ingest, buffer)              (transform, enrich)         (search, dashboards)
        │
        ▼
       S3  (raw + curated data lake, Parquet)
        │
        ▼
 Spark (batch ETL, ML)  ──►  Warehouse / Athena / dashboards
```

Ties back to your earlier notes: **machine logs and CRM/bug data** can be streamed through Kafka, stored in S3, processed with Spark and searched in Elasticsearch.

---

# PART 1: AWS (Amazon Web Services)

## 2. What Is AWS?

**AWS** is Amazon's cloud platform offering 200+ services on a **pay-as-you-go** model. Instead of buying servers, you rent compute, storage, databases, networking, AI and more over the internet.

**Benefits:** scalability, elasticity, global reach, no upfront hardware cost, managed services, strong security tooling, high availability.

## 3. Core Concepts

| Concept | Meaning |
|---|---|
| **Region** | A geographic area (e.g. `ap-south-1` Mumbai, `us-east-1` N. Virginia) |
| **Availability Zone (AZ)** | One or more isolated data centers inside a region; use multiple AZs for high availability |
| **Edge locations** | Used by CloudFront CDN to serve content close to users |
| **IAM** | Identity and Access Management: users, roles, policies |
| **VPC** | Your private virtual network (subnets, route tables, gateways, security groups) |
| **Shared Responsibility Model** | AWS secures the cloud itself; **you** secure what you put in it (data, access, configs) |
| **Tags** | Labels for cost tracking and organization |

## 4. Key Service Categories

| Category | Services | Purpose |
|---|---|---|
| **Compute** | EC2, Lambda, ECS, EKS, Fargate, Batch | Run applications and jobs |
| **Storage** | S3, EBS, EFS, Glacier | Object, block, file and archive storage |
| **Databases** | RDS, Aurora, DynamoDB, ElastiCache, Redshift, DocumentDB | Relational, NoSQL, cache, warehouse |
| **Networking** | VPC, Route 53, CloudFront, ELB, API Gateway, Direct Connect | Connectivity, DNS, CDN, load balancing |
| **Security** | IAM, KMS, Secrets Manager, Cognito, WAF, GuardDuty, Security Hub | Identity, encryption, threat protection |
| **Analytics and data** | Glue, Athena, EMR, Kinesis, MSK, OpenSearch Service, Lake Formation, QuickSight | ETL, query, big data, streaming, search, BI |
| **AI / ML** | SageMaker, Bedrock, Comprehend, Textract, Rekognition | ML platform, foundation models, AI APIs |
| **DevOps** | CodePipeline, CodeBuild, CodeDeploy, CloudFormation, CDK | CI/CD and infrastructure as code (see your CI/CD notes) |
| **Monitoring** | CloudWatch, CloudTrail, X-Ray | Metrics, logs, audit, tracing |
| **Integration** | SQS, SNS, EventBridge, Step Functions | Queues, notifications, events, workflows |

### Compute Basics
- **EC2:** virtual servers; you choose instance type, OS and storage. Pricing: on-demand, reserved/savings plans, spot (cheap but interruptible).
- **Lambda:** serverless functions; run code in response to events, pay per execution time.
- **ECS / EKS / Fargate:** run containers (Docker); EKS is managed Kubernetes; Fargate removes server management.

## 5. Data Services on AWS That Map to This Topic

| Need | Self-managed | AWS managed option |
|---|---|---|
| Object storage / data lake | n/a | **S3** |
| Kafka | Kafka on EC2 | **Amazon MSK** (Managed Streaming for Apache Kafka), MSK Serverless |
| Simpler streaming | n/a | **Kinesis Data Streams / Firehose** |
| Spark | Spark on EC2/Kubernetes | **EMR**, **AWS Glue** (serverless Spark ETL), EMR Serverless |
| Elasticsearch | Self-run cluster | **Amazon OpenSearch Service** (OpenSearch is the AWS-backed fork of Elasticsearch) |
| SQL on S3 | n/a | **Athena** (serverless SQL on S3), Redshift Spectrum |
| Data warehouse | n/a | **Redshift** |
| Orchestration | Airflow | **MWAA** (managed Airflow), Step Functions |
| Catalog and governance | Hive metastore | **Glue Data Catalog**, Lake Formation |

## 6. Security Essentials on AWS

- **Least privilege** IAM policies; use **roles** instead of long-lived access keys
- Enable **MFA**, avoid using the root account
- **Encrypt** data at rest (KMS) and in transit (TLS)
- Keep resources in **private subnets**; control traffic with security groups and NACLs
- Store secrets in **Secrets Manager** / Parameter Store, never in code
- Turn on **CloudTrail** (audit), **CloudWatch** (monitoring), **GuardDuty** (threat detection)
- Use **budgets and cost alerts** to avoid surprise bills

## 7. Cost Management Tips
- Right-size instances; shut down idle resources
- Use S3 lifecycle rules and storage classes
- Use spot instances for fault-tolerant batch jobs
- Use savings plans / reserved capacity for steady workloads
- Watch **data transfer (egress)** and cross-AZ costs
- Tag resources and review **Cost Explorer** regularly

---

# PART 2: Amazon S3 (Simple Storage Service)

## 8. What Is S3?

**S3** is AWS's **object storage** service: store any amount of data (files, images, logs, backups, Parquet datasets) with very high durability and availability, accessed via HTTP API.

- **Durability:** designed for 99.999999999% (11 nines)
- **Scalable** to virtually unlimited data
- **Pay for** storage, requests and data transfer out

## 9. Core Concepts

| Concept | Meaning |
|---|---|
| **Bucket** | Top-level container with a globally unique name, tied to a region |
| **Object** | A file plus metadata, identified by a **key** (e.g. `logs/2026/12/10/app.log`) |
| **Key / prefix** | S3 is flat; "folders" are just key prefixes shown with `/` |
| **Version ID** | Distinguishes versions when versioning is on |
| **Object size** | Up to 5 TB per object; use **multipart upload** for large files |

## 10. Storage Classes

| Class | Use |
|---|---|
| **S3 Standard** | Frequently accessed data |
| **S3 Intelligent-Tiering** | Unknown or changing access patterns; auto-moves between tiers |
| **S3 Standard-IA / One Zone-IA** | Infrequent access, lower storage cost, retrieval fee |
| **S3 Glacier Instant / Flexible / Deep Archive** | Archival, cheapest storage, slower or costlier retrieval |

**Lifecycle rules** automatically transition objects to cheaper classes or delete them after a set time.

## 11. Key Features

- **Versioning:** keep previous versions; protects against accidental deletes
- **Lifecycle management:** transitions and expiration
- **Replication:** cross-region (CRR) or same-region (SRR)
- **Encryption:** SSE-S3, SSE-KMS, client-side; encrypted by default
- **Access control:** IAM policies, bucket policies, ACLs (mostly legacy), **Block Public Access**, access points
- **Pre-signed URLs:** temporary access to a private object
- **Event notifications:** trigger Lambda, SQS, SNS, EventBridge on object create/delete
- **S3 Select / Athena:** query data in place
- **Object Lock:** write-once-read-many for compliance
- **Consistency:** strong read-after-write consistency for objects

## 12. S3 as a Data Lake

Common layout (medallion style):

```
s3://company-data-lake/
  raw/        ← data exactly as received (JSON, CSV, logs)   [bronze]
  cleaned/    ← validated, deduplicated, typed                 [silver]
  curated/    ← business-ready, aggregated, Parquet            [gold]
```

**Best practices:**
- Use **columnar formats** (Parquet, ORC) with compression (Snappy, ZSTD) for analytics
- **Partition** by date or other common filters (`dt=2026-12-10/`)
- Avoid millions of tiny files (the "small files problem"); compact them
- Table formats: **Apache Iceberg, Delta Lake, Apache Hudi** add ACID transactions, schema evolution, time travel
- Catalog with **Glue Data Catalog**; govern with Lake Formation
- Separate buckets or prefixes by environment and sensitivity

## 13. Example: Using S3 with Python (boto3)

```python
import boto3

s3 = boto3.client("s3")

# Upload
s3.upload_file("app.log", "my-data-bucket", "raw/logs/2026-12-10/app.log")

# Download
s3.download_file("my-data-bucket", "raw/logs/2026-12-10/app.log", "local.log")

# List objects under a prefix
resp = s3.list_objects_v2(Bucket="my-data-bucket", Prefix="raw/logs/2026-12-10/")
for obj in resp.get("Contents", []):
    print(obj["Key"], obj["Size"])

# Temporary download link (1 hour)
url = s3.generate_presigned_url(
    "get_object",
    Params={"Bucket": "my-data-bucket", "Key": "raw/logs/2026-12-10/app.log"},
    ExpiresIn=3600,
)
print(url)
```

CLI equivalents:
```bash
aws s3 cp app.log s3://my-data-bucket/raw/logs/
aws s3 ls s3://my-data-bucket/raw/ --recursive
aws s3 sync ./data s3://my-data-bucket/raw/data/
```

## 14. S3 Common Pitfalls
- Accidentally **public buckets** (keep Block Public Access on)
- Too many small files hurting query performance
- No lifecycle rules, so costs creep up
- Poor partitioning causing full scans
- Forgetting request and egress costs
- Overly broad IAM or bucket policies

---

# PART 3: Apache Spark

## 15. What Is Spark?

**Apache Spark** is an open-source **distributed data processing engine** for large-scale batch processing, streaming, SQL analytics and machine learning. It processes data **in memory** across a cluster, making it much faster than classic Hadoop MapReduce for many workloads.

- Languages: Python (**PySpark**), Scala, Java, SQL, R
- Runs on: YARN, Kubernetes, standalone, or managed services (**EMR, Glue, Databricks, Dataproc**)

## 16. Architecture

```
            Driver (your program, builds the plan)
                │
        Cluster Manager (YARN / Kubernetes / standalone)
                │
   ┌────────────┼────────────┐
 Executor     Executor     Executor      ← worker processes holding data partitions and running tasks
```

| Component | Role |
|---|---|
| **Driver** | Runs the main program, creates the execution plan, coordinates |
| **Executors** | Run tasks and cache data on worker nodes |
| **Cluster manager** | Allocates resources |
| **Partition** | A chunk of data processed by one task; the unit of parallelism |
| **Job → Stage → Task** | A job (triggered by an action) splits into stages (at shuffles) of parallel tasks |

## 17. Core Concepts

- **RDD (Resilient Distributed Dataset):** low-level immutable distributed collection.
- **DataFrame:** distributed table with named columns and schema (the main API today).
- **Dataset:** typed API (Scala/Java).
- **Transformations (lazy):** `select`, `filter`, `groupBy`, `join`, `withColumn`; they build a plan but run nothing.
- **Actions (trigger execution):** `count`, `show`, `collect`, `write`.
- **Lazy evaluation:** Spark optimizes the whole plan before running.
- **Catalyst optimizer** and **Tungsten engine:** optimize queries and memory.
- **Narrow vs wide transformations:** narrow (filter, map) stay within a partition; wide (groupBy, join) need a **shuffle**, moving data across the network, which is expensive.
- **Lineage:** Spark remembers how data was derived, so lost partitions can be recomputed (fault tolerance).
- **Caching / persist:** keep reused data in memory or disk.
- **Broadcast join:** send a small table to every executor to avoid a shuffle.

## 18. Spark Modules

| Module | Purpose |
|---|---|
| **Spark SQL / DataFrames** | Structured data processing and SQL queries |
| **Structured Streaming** | Streaming as incremental batches/continuous queries; reads from Kafka, files, etc. |
| **MLlib** | Distributed machine learning (see your Traditional ML notes) |
| **GraphX / GraphFrames** | Graph processing |
| **Pandas API on Spark** | Pandas-like syntax at scale |

## 19. Example: PySpark Batch ETL (S3 → Parquet)

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F

spark = SparkSession.builder.appName("log-etl").getOrCreate()

# Read raw JSON logs from S3
raw = spark.read.json("s3a://my-data-bucket/raw/logs/dt=2026-12-10/")

# Clean and transform
clean = (raw
    .filter(F.col("level").isin("WARN", "ERROR", "FATAL"))
    .withColumn("ts", F.to_timestamp("timestamp"))
    .withColumn("hour", F.date_trunc("hour", "ts"))
    .dropDuplicates(["device_id", "ts", "message"])
)

# Aggregate: errors per device per hour
summary = (clean
    .groupBy("device_id", "hour")
    .agg(F.count("*").alias("error_count"),
         F.countDistinct("error_code").alias("unique_codes"))
)

# Write curated Parquet, partitioned
(summary.write
    .mode("overwrite")
    .partitionBy("hour")
    .parquet("s3a://my-data-bucket/curated/error_summary/"))
```

## 20. Example: Structured Streaming from Kafka

```python
from pyspark.sql import SparkSession, functions as F
from pyspark.sql.types import StructType, StringType, TimestampType

spark = SparkSession.builder.appName("kafka-stream").getOrCreate()

schema = (StructType()
    .add("device_id", StringType())
    .add("level", StringType())
    .add("message", StringType())
    .add("ts", TimestampType()))

stream = (spark.readStream
    .format("kafka")
    .option("kafka.bootstrap.servers", "broker1:9092")
    .option("subscribe", "machine-logs")
    .option("startingOffsets", "latest")
    .load())

parsed = (stream
    .select(F.from_json(F.col("value").cast("string"), schema).alias("d"))
    .select("d.*"))

errors_per_min = (parsed
    .filter(F.col("level") == "ERROR")
    .withWatermark("ts", "5 minutes")
    .groupBy(F.window("ts", "1 minute"), "device_id")
    .count())

query = (errors_per_min.writeStream
    .outputMode("update")
    .format("parquet")
    .option("path", "s3a://my-data-bucket/curated/errors_per_min/")
    .option("checkpointLocation", "s3a://my-data-bucket/checkpoints/errors_per_min/")
    .start())

query.awaitTermination()
```

**Key streaming ideas:** checkpointing (fault tolerance), watermarks (handle late data), windows, exactly-once semantics with supported sinks.

## 21. Spark Performance Tips

- Prefer **DataFrames/SQL** over RDDs (optimizer helps)
- Use **Parquet** with partition pruning and column pruning
- **Avoid shuffles**; use broadcast joins for small tables
- Fix **data skew** (a few keys with huge data) using salting or adaptive query execution (AQE)
- Tune **partitions** (too few = underuse; too many = overhead)
- **Cache** only what you reuse
- Avoid `collect()` on big data; avoid Python UDFs when built-in functions exist (or use pandas UDFs)
- Right-size executors (memory, cores) and watch spills to disk
- Use the **Spark UI** to find slow stages and skew

## 22. Spark Pitfalls
- Small files problem on write
- Out-of-memory from `collect()` or big shuffles
- Skewed joins causing one slow task
- Misjudging lazy evaluation (code "ran" but nothing happened until an action)
- Over-partitioning or under-partitioning
- Streaming state growing without watermarks

---

# PART 4: Kafka (Quick Revision)

*(Full notes are in `kafka-notes.md`; this is the summary relevant to this stack.)*

## 23. Essentials

- **Distributed event log**: producers write to **topics**, split into **partitions**; **consumer groups** read in parallel; **offsets** track position.
- **Brokers** store data with **replication** (leader/followers, ISR).
- Retains events for a configured time, so consumers can **replay**.
- Ordering guaranteed **per partition**; use keys to keep related events together.
- Delivery: at-most-once, at-least-once, exactly-once (idempotent producers + transactions).

## 24. Kafka in This Stack

| Integration | How |
|---|---|
| **Kafka → S3** | Kafka Connect **S3 Sink** connector, or Spark/Flink jobs, write events to the data lake (Parquet) |
| **Kafka → Spark** | Structured Streaming reads topics for real-time ETL, aggregations, ML scoring |
| **Kafka → Elasticsearch/OpenSearch** | Kafka Connect **Elasticsearch Sink** connector indexes events for search and dashboards |
| **DB → Kafka** | **Debezium CDC** streams database changes (e.g. CRM updates) into topics |
| **AWS managed** | **Amazon MSK** (managed Kafka), **MSK Connect**; alternative **Kinesis** |

## 25. Operational Reminders
- Monitor **consumer lag**, under-replicated partitions, broker disk and network
- Choose partition count and keys carefully
- Use **Schema Registry** (Avro/Protobuf) for schema evolution
- Use **dead-letter topics** for bad records
- Secure with TLS, SASL/IAM auth and ACLs

---

# PART 5: Elasticsearch

## 26. What Is Elasticsearch?

**Elasticsearch** is a distributed **search and analytics engine** built on **Apache Lucene**. It stores JSON documents and makes them searchable in near real time, supporting full-text search, filtering, aggregations and analytics.

- Accessed through a **REST/JSON API**
- Part of the **Elastic Stack (ELK)**: **E**lasticsearch + **L**ogstash + **K**ibana (plus **Beats / Elastic Agent** for shipping data)
- On AWS the managed option is **Amazon OpenSearch Service** (OpenSearch is a fork of Elasticsearch 7.10; APIs are very similar but have diverged over time)

## 27. Why Use It?

- Very fast **full-text search** with relevance scoring
- **Log and event analytics** at scale (your machine logs)
- Powerful **filters and aggregations** (counts, histograms, percentiles, top terms)
- **Near real-time** indexing (documents become searchable in about a second)
- Horizontally scalable and fault tolerant
- Supports **vector search** for semantic/embedding-based retrieval (useful for RAG with LLMs)

## 28. Core Concepts

| Concept | Analogy / Meaning |
|---|---|
| **Document** | A JSON record (like a row) |
| **Index** | Collection of related documents (like a table/database) |
| **Field** | A key in the document |
| **Mapping** | Schema: field types (text, keyword, date, integer, geo_point, dense_vector...) |
| **Shard** | A slice of an index; primary shards split data, **replica shards** copy for HA and read throughput |
| **Node** | One Elasticsearch server instance |
| **Cluster** | Group of nodes working together |
| **Node roles** | Master (cluster state), data, ingest, coordinating, ML |
| **Segment** | Immutable Lucene file inside a shard; merged over time |
| **Alias** | A pointer name to one or more indices, handy for rollover and zero-downtime reindex |
| **Data stream** | Append-only time series abstraction made of backing indices (ideal for logs) |
| **ILM (Index Lifecycle Management)** | Policies to roll over, shrink, move to cheaper tiers (hot/warm/cold/frozen) and delete |

## 29. How Search Works

### Inverted Index
Elasticsearch maps **terms → documents** (like the index at the back of a book).

```
Doc 1: "disk failure on server"
Doc 2: "server restarted"

Term      → Docs
disk      → 1
failure   → 1
server    → 1, 2
restarted → 2
```

### Analysis
For `text` fields, an **analyzer** processes text at index and query time:
- **Character filters → tokenizer → token filters** (lowercase, stop words, stemming, synonyms)

### text vs keyword
| Type | Use |
|---|---|
| **text** | Full-text search; analyzed and tokenized |
| **keyword** | Exact values: IDs, status codes, tags, hostnames; used for filtering, sorting, aggregations |

### Relevance
Scored with **BM25** (a TF-IDF family algorithm); tune with boosts, function scores or rerankers.

## 30. Query DSL Examples

### Create an index with mapping
```json
PUT machine-logs
{
  "mappings": {
    "properties": {
      "ts":        { "type": "date" },
      "device_id": { "type": "keyword" },
      "level":     { "type": "keyword" },
      "component": { "type": "keyword" },
      "message":   { "type": "text" }
    }
  }
}
```

### Index a document
```json
POST machine-logs/_doc
{
  "ts": "2026-12-10T08:15:02Z",
  "device_id": "dev-1042",
  "level": "ERROR",
  "component": "disk",
  "message": "Write failed on /dev/sda1 code=0x1F"
}
```

### Search: errors in the last hour matching "write failed"
```json
GET machine-logs/_search
{
  "query": {
    "bool": {
      "must":   [ { "match": { "message": "write failed" } } ],
      "filter": [
        { "term":  { "level": "ERROR" } },
        { "range": { "ts": { "gte": "now-1h" } } }
      ]
    }
  }
}
```

### Aggregation: error counts per device
```json
GET machine-logs/_search
{
  "size": 0,
  "query": { "term": { "level": "ERROR" } },
  "aggs": {
    "by_device": { "terms": { "field": "device_id", "size": 10 } },
    "over_time": { "date_histogram": { "field": "ts", "fixed_interval": "1h" } }
  }
}
```

**`must` vs `filter`:** `must` affects the relevance score; `filter` doesn't and is cached, so use `filter` for exact conditions.

## 31. Example: Python Client

```python
from elasticsearch import Elasticsearch

es = Elasticsearch("https://localhost:9200", api_key="YOUR_API_KEY")

es.index(index="machine-logs", document={
    "ts": "2026-12-10T08:15:02Z",
    "device_id": "dev-1042",
    "level": "ERROR",
    "message": "Write failed on /dev/sda1"
})

resp = es.search(index="machine-logs", query={
    "bool": {
        "must": [{"match": {"message": "write failed"}}],
        "filter": [{"term": {"level": "ERROR"}}]
    }
})

for hit in resp["hits"]["hits"]:
    print(hit["_score"], hit["_source"])
```

## 32. Elastic Stack Components

| Component | Role |
|---|---|
| **Beats / Elastic Agent** | Lightweight shippers (Filebeat for logs, Metricbeat for metrics) |
| **Logstash** | Heavier pipeline: ingest, parse (grok), transform, route |
| **Elasticsearch** | Store, search, analyze |
| **Kibana** | Dashboards, Discover, alerting, visualizations |
| **Ingest pipelines** | Parse and enrich inside Elasticsearch |

## 33. Elasticsearch Best Practices

- **Define mappings explicitly** to avoid wrong dynamic types
- Use **keyword** for exact match and **text** for search; use multi-fields when you need both
- Use **data streams + ILM** for time-based logs (rollover, then warm/cold tiers, then delete)
- Keep **shard size** reasonable (commonly tens of GB per shard) and avoid too many tiny shards
- Use **bulk API** for ingestion
- Use **filters** rather than queries when scoring is not needed
- Avoid deep pagination; use **search_after** or point-in-time (PIT)
- Don't use Elasticsearch as the **only source of truth**; keep raw data in S3 or a database
- Secure the cluster: authentication, TLS, role-based access, network isolation
- Monitor heap usage, shard counts, indexing rate, search latency, disk watermarks
- Plan snapshots (backups), often to **S3**

## 34. Elasticsearch Pitfalls

- **Mapping explosion** from too many dynamic fields
- Too many shards (oversharding) or huge shards
- Heavy aggregations on `text` fields (use keyword)
- Treating it like a relational database (joins are limited; denormalize instead)
- Running out of disk (flood-stage watermark makes indices read-only)
- Data loss risk if replicas are 0 and a node fails
- Expensive wildcard / regex queries and deep pagination

---

# PART 6: Putting It All Together

## 35. Example End-to-End Pipeline: Machine Logs + CRM + Bugs

```
1. Devices and apps emit logs  ──►  Filebeat / Fluent Bit / producer clients
2. Logs published to Kafka topic "machine-logs" (MSK)
3. CRM changes captured by Debezium into topic "crm-cases"; bug tracker events into "bugs"
4. Kafka Connect S3 Sink writes raw events to s3://lake/raw/ (Parquet/JSON, partitioned by date)
5. Spark Structured Streaming (on EMR/Glue):
      - parse and clean logs, mine templates
      - join with device→customer mapping
      - compute rolling error counts, anomaly scores
      - write curated results to s3://lake/curated/ and to Elasticsearch/OpenSearch
6. Spark batch jobs nightly: build features, train/score ML failure-prediction models
7. Elasticsearch/OpenSearch indexes logs, cases, and bug text for fast search
8. Kibana / OpenSearch Dashboards for ops teams; Athena + QuickSight for analytics
9. Alerts (CloudWatch / Kibana) notify support; agent or LLM (RAG over OpenSearch) summarizes issues
10. CI/CD (Jenkins/GitHub Actions + Terraform/CloudFormation) deploys the whole stack
```

## 36. When to Use What

| Need | Choose |
|---|---|
| Cheap, durable storage for any data | **S3** |
| Real-time event ingestion and decoupling | **Kafka (MSK)** |
| Large-scale batch ETL, joins, ML | **Spark (EMR / Glue)** |
| Streaming transforms and aggregations | **Spark Structured Streaming** (or Flink) |
| Ad-hoc SQL on data in S3 | **Athena** |
| Full-text search, log exploration, dashboards | **Elasticsearch / OpenSearch** |
| Vector/semantic search for RAG | **Elasticsearch/OpenSearch** (or pgvector, others) |
| Structured analytics at scale | **Redshift** or lakehouse tables (Iceberg/Delta) |
| Simple managed streaming | **Kinesis** |

## 37. Comparison: Elasticsearch vs Spark vs Athena

| Aspect | Elasticsearch | Spark | Athena |
|---|---|---|---|
| Strength | Fast search and filters on indexed data | Heavy transformation, joins, ML | Serverless SQL on S3 |
| Latency | Milliseconds to seconds | Seconds to minutes+ (batch) | Seconds to minutes |
| Data location | Indexed in its own cluster | Reads from S3 / HDFS / Kafka | Reads from S3 |
| Best for | Search, log exploration, dashboards | ETL and large computations | Occasional queries without infrastructure |

---

## 38. Common Challenges Across the Stack

- **Cost control:** S3 request and egress charges, over-provisioned clusters, large Elasticsearch indices
- **Schema evolution:** log and event formats change; use schema registry, tolerant parsers, table formats
- **Data consistency across systems** (Kafka, S3, Elasticsearch may differ momentarily)
- **Late and out-of-order events** in streaming
- **Duplicates:** at-least-once delivery requires idempotent writes
- **Security and compliance:** PII in logs and CRM data (mask, encrypt, restrict access)
- **Operational complexity:** managed services (MSK, EMR/Glue, OpenSearch Service) reduce burden
- **Monitoring end to end:** lag, job failures, index health, data freshness

## 39. Best Practices Summary

1. Land **raw data in S3 first** (cheap, replayable), then build curated layers.
2. Use **Parquet + partitioning** and a table format (Iceberg/Delta) for reliable analytics.
3. Use **Kafka as the real-time backbone** and make consumers **idempotent**.
4. Use **Spark** for heavy transformation; avoid unnecessary shuffles and small files.
5. Use **Elasticsearch/OpenSearch** for search and dashboards, not as your system of record.
6. Apply **ILM / lifecycle rules** everywhere (S3, Elasticsearch, Kafka retention).
7. Secure everything with **IAM least privilege, encryption, private networking**.
8. Prefer **managed services** unless you need deep control.
9. **Orchestrate and test** pipelines (Airflow/MWAA, data quality checks) and deploy via **CI/CD + IaC**.
10. **Monitor** cost, lag, failures and data quality continuously.

---

## 40. How It Connects to Your Other Notes

- **CRM / bug / machine log data notes:** this stack is the infrastructure for ingesting, storing, processing and searching those datasets.
- **Kafka notes:** the streaming backbone covered in detail there.
- **CI/CD and SDLC notes:** deploy infrastructure and data jobs through pipelines with IaC (Terraform, CloudFormation).
- **Traditional ML and NLP notes:** Spark MLlib and SageMaker train models; embeddings and text analysis feed Elasticsearch/OpenSearch.
- **LLM and Agentic AI notes:** RAG uses OpenSearch/Elasticsearch (vector + keyword hybrid search) with S3-stored documents; agents can query these systems as tools.

---

## 41. One-Paragraph Summary

AWS provides the cloud foundation; S3 is its cheap, durable object store that serves as the data lake; Kafka (often as Amazon MSK) carries events in real time; Spark (on EMR or Glue) transforms and analyzes that data at scale in batch or streaming mode; and Elasticsearch (or Amazon OpenSearch Service) makes it searchable and explorable with fast queries and dashboards. Together they form a common pattern: ingest through Kafka, land raw data in S3, process with Spark, index into Elasticsearch, and secure, monitor and deploy everything through automated pipelines.

---

## 42. Revision Questions

**AWS**
1. What are Regions and Availability Zones, and why use multiple AZs?
2. What is the shared responsibility model?
3. Compare EC2, Lambda and Fargate.
4. Which AWS services correspond to managed Kafka, Spark and Elasticsearch?

**S3**
5. What is the difference between a bucket and an object? Is S3 truly folder-based?
6. Name four S3 storage classes and when to use each.
7. Why store analytics data as partitioned Parquet?
8. What are lifecycle rules and versioning used for?
9. How do you keep an S3 bucket from being exposed publicly?

**Spark**
10. What is the difference between transformations and actions?
11. What is a shuffle and why is it costly?
12. How do you handle data skew and the small files problem?
13. How does Structured Streaming read from Kafka, and what are checkpoints and watermarks for?
14. When would you use a broadcast join?

**Kafka**
15. How do partitions and consumer groups give parallelism?
16. How would you move Kafka data into S3 and Elasticsearch?

**Elasticsearch**
17. What is an inverted index?
18. Explain `text` vs `keyword` fields.
19. What do shards and replicas do?
20. What is the difference between `must` and `filter` in a bool query?
21. What are data streams and ILM used for?
22. Why shouldn't Elasticsearch be your only source of truth?

**Architecture**
23. Design a pipeline to detect device failures from logs and notify support. Which service handles each step?
24. When would you choose Athena instead of Spark or Elasticsearch?
