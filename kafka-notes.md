# Apache Kafka: Study Notes

## 1. What Is Kafka?

**Apache Kafka** is an open-source **distributed event streaming platform**. It lets applications publish, store and process huge streams of events (records) in real time, reliably and at scale.

Think of it as a **durable, distributed, append-only log** that many systems can write to and read from independently.

- Created at **LinkedIn**, open-sourced in 2011, now an Apache project
- Written in Java and Scala
- Used for real-time pipelines, event-driven microservices, log aggregation, analytics and more

**Kafka does three main things:**
1. **Publish and subscribe** to streams of events (like a messaging system)
2. **Store** streams durably and in order, for as long as you configure
3. **Process** streams as they happen (with Kafka Streams, Flink, Spark and others)

---

## 2. The Problem It Solves

Without Kafka, systems connect point-to-point:

```
App A ──► App B
App A ──► App C
App B ──► App D     (tangled, brittle, hard to scale)
```

With Kafka, producers and consumers are decoupled through a central event backbone:

```
Producers ──► [ KAFKA ] ──► Consumers
```

**Benefits:**
- Producers don't need to know who consumes the data
- New consumers can be added without changing producers
- Data is buffered, so a slow consumer doesn't break the producer
- Events can be **replayed** later

---

## 3. Core Concepts

### 3.1 Event / Record / Message
The basic unit of data. It has:
- **Key** (optional): decides which partition it goes to
- **Value:** the payload (JSON, Avro, Protobuf, and so on)
- **Timestamp**
- **Headers** (optional metadata)

Example: `key = "user-42"`, `value = {"action": "login", "time": "..."}`

### 3.2 Topic
A named category or feed of events, such as `orders`, `payments`, `clicks`. Producers write to topics; consumers read from topics.

### 3.3 Partition
Each topic is split into one or more **partitions**.
- A partition is an **ordered, immutable log**.
- Each record gets a sequential number called an **offset**.
- Ordering is guaranteed **only within a partition**, not across the whole topic.
- Partitions are how Kafka achieves **parallelism and scalability**.

```
Topic: orders
  Partition 0: [0][1][2][3][4] ...
  Partition 1: [0][1][2][3] ...
  Partition 2: [0][1][2][3][4][5] ...
```

### 3.4 Offset
The position of a record within a partition. Consumers track their offset to know what they have read.

### 3.5 Producer
Client that publishes records to a topic.
- Chooses a partition by: explicit partition, hash of the key, or round-robin (if no key).
- Records with the **same key** always go to the same partition, which preserves per-key ordering.

### 3.6 Consumer and Consumer Group
- A **consumer** reads records from topics.
- A **consumer group** is a set of consumers sharing the work: each partition is assigned to **only one consumer in the group**.
- Different groups each get their own full copy of the stream.

```
Topic with 4 partitions, consumer group with 2 consumers:
  Consumer 1 ← P0, P1
  Consumer 2 ← P2, P3
```

If there are more consumers than partitions, the extra consumers sit idle.

### 3.7 Broker
A Kafka server. It stores partitions and serves producers and consumers.

### 3.8 Cluster
A group of brokers working together (usually 3 or more in production).

### 3.9 Replication
Each partition has copies on multiple brokers.
- **Leader:** handles all reads and writes for the partition.
- **Followers:** copy the leader.
- **ISR (In-Sync Replicas):** followers that are caught up with the leader.
- If a leader fails, an in-sync follower is elected as the new leader.
- **Replication factor** = number of copies (commonly 3).

### 3.10 Controller / KRaft
The cluster needs coordination for metadata and leader election.
- **Older versions** used **Apache ZooKeeper**.
- **Newer versions** use **KRaft** (Kafka Raft), where Kafka manages its own metadata. ZooKeeper support was removed in Kafka 4.0.

---

## 4. Architecture Diagram

```
 Producers                    Kafka Cluster                     Consumers
┌─────────┐          ┌────────────────────────────┐          ┌──────────────┐
│ App A   │──┐       │  Broker 1   Broker 2  Broker 3        │ Group X      │
│ App B   │──┼─────► │  [T1-P0 L]  [T1-P0 F] [T1-P1 F]  ───► │  consumer 1  │
│ Service │──┘       │  [T1-P1 L]  [T1-P2 L] [T1-P2 F]       │  consumer 2  │
└─────────┘          └────────────────────────────┘          ├──────────────┤
                       L = leader, F = follower              │ Group Y      │
                                                             │  consumer 1  │
                                                             └──────────────┘
```

---

## 5. How Data Flows

1. Producer sends a record to a topic.
2. Kafka picks a partition (key hash or round-robin).
3. The leader broker appends the record to the partition log on disk.
4. Followers replicate it.
5. Once enough replicas confirm (based on `acks`), the producer gets an acknowledgement.
6. Consumers **pull** records, in order, from their last committed offset.
7. Consumers **commit offsets** so they can resume after a restart.
8. Records stay until **retention** expires (by time or size), regardless of whether they were consumed.

---

## 6. Why Kafka Is Fast

- **Sequential disk writes** (append-only log)
- **OS page cache** for reads
- **Zero-copy** transfer from disk to network
- **Batching and compression** of records
- **Partitioning** for parallelism
- **Pull-based consumers** that read at their own pace

---

## 7. Delivery Guarantees

| Semantic | Meaning | How |
|---|---|---|
| **At most once** | May lose messages, never duplicates | Commit offset before processing |
| **At least once** | Never loses, may duplicate | Commit after processing (default pattern) |
| **Exactly once** | No loss, no duplicates | Idempotent producer and transactions |

**Producer `acks` setting:**
- `acks=0`: don't wait (fastest, can lose data)
- `acks=1`: wait for the leader only
- `acks=all`: wait for all in-sync replicas (safest)

Pair `acks=all` with `min.insync.replicas` (for example 2) for strong durability.

---

## 8. Ecosystem Components

| Component | Purpose |
|---|---|
| **Kafka Connect** | Move data in and out of Kafka using ready-made connectors (databases, S3, Elasticsearch) without writing code |
| **Kafka Streams** | Java library for stream processing (filter, join, aggregate) |
| **ksqlDB** | SQL-like queries over streams |
| **Schema Registry** | Stores and enforces schemas (Avro, Protobuf, JSON Schema) and manages schema evolution |
| **MirrorMaker** | Replicates topics between clusters |
| **Kafka CLI tools** | `kafka-topics`, `kafka-console-producer`, `kafka-console-consumer` |

---

## 9. Common Use Cases

1. **Real-time data pipelines:** move data between systems reliably.
2. **Event-driven microservices:** services communicate through events instead of direct calls.
3. **Log and metrics aggregation:** collect logs from many servers in one place.
4. **Stream processing / analytics:** fraud detection, live dashboards, real-time recommendations.
5. **Change Data Capture (CDC):** stream database changes (for example with Debezium).
6. **Activity tracking:** page views, clicks, user events.
7. **Event sourcing:** store every state change as an event.
8. **IoT and sensor data ingestion.**

**Examples:** ride-hailing location updates, payment events, order processing, notifications, inventory sync.

---

## 10. Kafka vs Traditional Message Queues

| Aspect | Kafka | Traditional queue (RabbitMQ, ActiveMQ) |
|---|---|---|
| Model | Distributed log; consumers pull | Broker pushes messages to consumers |
| Message retention | Kept after being read (configurable) | Usually removed once consumed |
| Replay | Yes, reset the offset | Generally no |
| Throughput | Very high (millions of events/sec) | Moderate |
| Ordering | Per partition | Per queue |
| Multiple independent consumers | Natural (consumer groups) | Needs extra setup |
| Best for | Streaming, big data, event backbone | Task queues, complex routing, low-latency request/reply |

---

## 11. Basic Commands

```bash
# Create a topic
kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic orders --partitions 3 --replication-factor 1

# List topics
kafka-topics.sh --bootstrap-server localhost:9092 --list

# Produce messages
kafka-console-producer.sh --bootstrap-server localhost:9092 --topic orders

# Consume from the beginning
kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic orders --from-beginning

# Describe a consumer group (check lag)
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group my-group
```

---

## 12. Example: Python Producer and Consumer

```python
# pip install confluent-kafka
from confluent_kafka import Producer, Consumer
import json

# Producer
producer = Producer({"bootstrap.servers": "localhost:9092", "acks": "all"})

def on_delivery(err, msg):
    if err:
        print("Failed:", err)
    else:
        print(f"Sent to {msg.topic()} [partition {msg.partition()}] offset {msg.offset()}")

event = {"order_id": 101, "amount": 499}
producer.produce("orders", key="user-42", value=json.dumps(event), callback=on_delivery)
producer.flush()

# Consumer
consumer = Consumer({
    "bootstrap.servers": "localhost:9092",
    "group.id": "order-processors",
    "auto.offset.reset": "earliest",
    "enable.auto.commit": False,
})
consumer.subscribe(["orders"])

try:
    while True:
        msg = consumer.poll(1.0)
        if msg is None:
            continue
        if msg.error():
            print("Error:", msg.error())
            continue
        print("Received:", msg.value().decode())
        consumer.commit(msg)   # commit after processing = at-least-once
finally:
    consumer.close()
```

---

## 13. Key Configurations

| Setting | Meaning |
|---|---|
| `retention.ms` / `retention.bytes` | How long or how much data to keep |
| `num.partitions` | Default partitions per topic |
| `replication.factor` | Copies of each partition |
| `min.insync.replicas` | Minimum replicas that must acknowledge a write |
| `acks` | Producer durability level |
| `enable.idempotence` | Prevent duplicates from producer retries |
| `group.id` | Consumer group identity |
| `auto.offset.reset` | `earliest` or `latest` when there is no committed offset |
| `cleanup.policy` | `delete` (time/size based) or `compact` (keep the latest value per key) |

**Log compaction** keeps only the latest record per key, which is useful for "current state" topics.

---

## 14. Best Practices

- Choose the **partition count** carefully (it is hard to reduce later); plan for future throughput.
- Use a **good key** to keep related events together and to spread load evenly.
- Use **replication factor 3** and `acks=all` for important data.
- Make consumers **idempotent**, since duplicates can happen.
- Use a **Schema Registry** and compatible schema evolution.
- **Monitor consumer lag** (how far behind consumers are).
- Avoid very large messages; store big payloads elsewhere and send a reference.
- Handle failures with **retries and dead-letter topics (DLQ)**.
- Secure the cluster: TLS encryption, SASL authentication, ACLs.
- Use a managed service if you do not want to operate it yourself (Confluent Cloud, Amazon MSK, Azure Event Hubs for Kafka, Aiven).

---

## 15. Common Pitfalls

- Too many or too few partitions
- Hot partitions caused by a skewed key
- Ignoring consumer lag until it becomes an incident
- Assuming global ordering across a topic
- Auto-committing offsets, which can lose or duplicate data on crashes
- Frequent consumer group rebalances causing pauses
- Treating Kafka as a database for ad-hoc queries
- Under-replicated partitions or too few brokers

---

## 16. Monitoring

Key metrics to watch:
- **Consumer lag**
- Under-replicated partitions
- Broker CPU, disk, network
- Request latency
- Messages in/out per second
- ISR shrink/expand events

Tools: Prometheus + Grafana, Confluent Control Center, Kafka UI, Datadog, Burrow (lag monitoring).

---

## 17. How It Connects to Your Other Notes

- **CI/CD:** Kafka-based services are built, tested and deployed through pipelines like any other app.
- **Traditional ML:** Kafka streams feed real-time features to models (fraud scoring, recommendations) and carry predictions back out.
- **Microservices / Agile teams:** events let teams ship and scale services independently.

---

## 18. One-Paragraph Summary

Kafka is a distributed, fault-tolerant event streaming platform built around an append-only log. Producers write events to topics split into partitions, brokers store and replicate them, and consumer groups read them in parallel at their own pace. Because events are retained and replayable, Kafka serves as a high-throughput backbone for decoupling systems, building real-time pipelines, powering event-driven microservices and running stream analytics.

---

## 19. Revision Questions

1. What is a topic, and how does it differ from a partition?
2. Why is ordering guaranteed only within a partition?
3. What is an offset, and why do consumers commit it?
4. Explain how a consumer group shares work.
5. What are leaders, followers and the ISR?
6. What do `acks=0`, `1` and `all` mean?
7. How does Kafka achieve at-least-once vs exactly-once delivery?
8. How does Kafka differ from RabbitMQ?
9. What is log compaction and when would you use it?
10. What is consumer lag and why monitor it?
11. What is KRaft and what did it replace?
12. Give three real-world use cases for Kafka.
