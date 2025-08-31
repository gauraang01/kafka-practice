### Kafka Streams Core Concept
Stream → An unbounded, continuously updating data set (like an infinite table).
Table → A snapshot view of a stream (key-value store), can be updated.
KStream → Represents a record stream (each event is processed once).
KTable → Represents changelog streams, storing the latest value for each key.
GlobalKTable → Broadcasted table copy across all application instances.

### Stateful Operations
Aggregations (count, sum, reduce, aggregate)
Joins (stream-stream, stream-table, table-table)
Windowing (tumbling, hopping, sliding, session windows)
State Stores (backed by RocksDB, persisted locally + changelog in Kafka)

### Monitoring & Metrics
Useful configs and metrics for production:
commit.interval.ms → Frequency of committing processed offsets (default: 30s).
num.stream.threads → Number of processing threads per instance.
JMX metrics → For monitoring throughput, latency, and state store performance.

# Kafka Streams - Exactly Once Semantics  

Kafka Streams is a client library for building applications and microservices, where the input and output data are stored in Kafka clusters. It provides powerful features like fault tolerance, scalability, and **exactly-once processing guarantees**.

---

## 🔹 Exactly Once Semantics (EOS)  

To achieve **exactly-once semantics**, you need to enable idempotence and transactions in both **Kafka Producers** and **Kafka Streams applications**.  

### Key Properties  

- **`enable.idempotence=true`**  
  Ensures that retries from producers do not introduce duplicate messages.  

- **`acks=all`**  
  Guarantees that records are acknowledged by all in-sync replicas before considered committed.  

- **`retries=Integer.MAX_VALUE`**  
  Enables infinite retries to prevent data loss.  

- **`transactional.id`**  
  Uniquely identifies a producer to enable transactions.  

- **`processing.guarantee=exactly_once_v2`** (preferred)  
  Ensures EOS in Kafka Streams with better performance than v1.  

---

## 🔹 Kafka Streams Config Example  

```java
Properties props = new Properties();
props.put(StreamsConfig.APPLICATION_ID_CONFIG, "bank-balance-app");
props.put(StreamsConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");

// Exactly Once
props.put(StreamsConfig.PROCESSING_GUARANTEE_CONFIG, StreamsConfig.EXACTLY_ONCE_V2);

// Producer configs
props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, "true");
props.put(ProducerConfig.ACKS_CONFIG, "all");
props.put(ProducerConfig.RETRIES_CONFIG, Integer.toString(Integer.MAX_VALUE));
props.put(ProducerConfig.MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION, "5");
```

## CLI COMMANDS
- Read from topic

kafka-console-consumer \
  --bootstrap-server localhost:9092 \
  --topic bank-balance-exactly-once \
  --from-beginning \
  --property print.key=true \
  --property value.deserializer=org.apache.kafka.common.serialization.StringDeserializer

- List Topics
kafka-topics.sh --list --bootstrap-server localhost:9092

- Describe Topic
kafka-topics.sh --describe --topic bank-balance-exactly-once --bootstrap-server localhost:9092
