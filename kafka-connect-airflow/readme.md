## Overview
Kafka Connect is a tool for scalably and reliably streaming data between **Apache Kafka** and other systems such as databases, key-value stores, search indexes, and file systems. It is part of the **Apache Kafka ecosystem** and allows users to define connectors that automate the data import/export process.

Key features:
- **Scalability:** Run in distributed mode for fault-tolerant and scalable deployment.
- **Source and Sink Connectors:** Source connectors pull data into Kafka; Sink connectors push data out of Kafka.
- **Schema Management:** Integrates with **Confluent Schema Registry** for consistent data formats.
- **REST Interface:** Configure and manage connectors programmatically.

---

## Key Concepts
- **Connector:** A reusable component that defines the interaction with an external system.
  - **Source Connector:** Moves data **from an external system into Kafka**.
  - **Sink Connector:** Moves data **from Kafka into an external system**.
- **Task:** A unit of work for a connector; can be parallelized for throughput.
- **Worker:** Processes that execute connectors and tasks.
  - **Standalone mode:** Single process for simple use cases.
  - **Distributed mode:** Multiple workers for production-grade fault-tolerant setup.

---

## Installation

### Prerequisites
- Java 11 or higher
- Apache Kafka cluster
- Optional: Confluent Platform if using Confluent connectors

### Configuration
- Standalone Mode
Edit the config/connect-standalone.properties file:

bootstrap.servers=localhost:9092
key.converter=org.apache.kafka.connect.json.JsonConverter
value.converter=org.apache.kafka.connect.json.JsonConverter
key.converter.schemas.enable=true
value.converter.schemas.enable=true
offset.storage.file.filename=/tmp/connect.offsets

bin/connect-standalone.sh config/connect-standalone.properties config/my-connector.properties

- Distributed Mode
Edit the config/connect-distributed.properties file:

bootstrap.servers=localhost:9092
group.id=connect-cluster
key.converter=org.apache.kafka.connect.json.JsonConverter
value.converter=org.apache.kafka.connect.json.JsonConverter
config.storage.topic=connect-configs
offset.storage.topic=connect-offsets
status.storage.topic=connect-status

bin/connect-distributed.sh config/connect-distributed.properties


The project is designed with the following components:

Data Source: We use randomuser.me API to generate random user data for our pipeline.
Apache Airflow: Responsible for orchestrating the pipeline and storing fetched data in a PostgreSQL database.
Apache Kafka and Zookeeper: Used for streaming data from PostgreSQL to the processing engine.
Control Center and Schema Registry: Helps in monitoring and schema management of our Kafka streams.
Apache Spark: For data processing with its master and worker nodes.
Cassandra: Where the processed data will be stored.

# Run Docker setup
docker compose up

# Create virtual env and install requirements
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt


              