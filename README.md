
# StreamForge | Real-Time Data Streaming & End-to-End Data Engineering

A scalable, end-to-end data engineering platform demonstrating real-time data ingestion, distributed stream processing, workflow orchestration, and reliable data storage using modern data engineering technologies.
 
## Table of Contents

- [Introduction](#introduction)
- [System Architecture](#system-architecture)
- [Key Features](#key-features)
- [What You'll Learn](#what-youll-learn)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Pipeline Workflow](#pipeline-workflow)
- [Learning Resources](#learning-resources)

## Introduction

**StreamForge** is an end-to-end data engineering project designed to demonstrate how modern data platforms ingest, process, transform, and store data at scale.

The project implements a real-time data streaming architecture using Apache Kafka, Apache Spark, and Apache Airflow, with Docker providing containerized deployment and service management.

The pipeline uses the Random User API ([randomuser.me](https://randomuser.me/)) as its data source to simulate continuously generated user records. Data is orchestrated, streamed through Kafka, processed using Spark, and persisted in Cassandra for downstream querying and analytics.

The objective is to demonstrate practical implementation of distributed data systems, event-driven architecture, workflow automation, and scalable ETL pipelines.

## System Architecture

![System Architecture](https://github.com/airscholar/e2e-data-engineering/blob/main/Data%20engineering%20architecture.png)

### Architecture Components

- **Data Source:** Random User API generates sample user records for ingestion.
- **Apache Airflow:** Orchestrates pipeline execution, API extraction, scheduling, and initial data storage in PostgreSQL.
- **PostgreSQL:** Stores ingested source records before streaming.
- **Apache Kafka:** Provides distributed event streaming and decouples data producers from consumers.
- **Apache Zookeeper:** Supports coordination in the Kafka architecture.
- **Schema Registry:** Manages schemas for compatible event serialization.
- **Control Center:** Provides visibility into Kafka infrastructure and streaming operations.
- **Apache Spark:** Processes streaming data through distributed computation using Spark master and worker nodes.
- **Apache Cassandra:** Stores processed records in a distributed NoSQL database.
- **Docker & Docker Compose:** Containerize services and simplify environment setup.

## Key Features

- End-to-end data ingestion from an external REST API.
- Automated workflow orchestration using Apache Airflow.
- Event-driven data streaming using Apache Kafka.
- Distributed data processing using Apache Spark.
- Scalable data persistence using Cassandra.
- Relational source data management using PostgreSQL.
- Containerized infrastructure for reproducible deployment.
- Modular architecture supporting independent pipeline components.

## What You'll Learn

1. Designing end-to-end ETL and data ingestion pipelines.
2. Building real-time streaming architectures with Apache Kafka.
3. Orchestrating workflows and scheduled jobs with Apache Airflow.
4. Implementing distributed processing with Apache Spark.
5. Understanding event-driven systems and producer-consumer architectures.
6. Working with relational and NoSQL databases.
7. Managing distributed services using Docker.
8. Designing scalable and fault-tolerant data processing workflows.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Workflow Orchestration | Apache Airflow |
| Streaming | Apache Kafka |
| Distributed Coordination | Apache Zookeeper |
| Stream Processing | Apache Spark |
| Relational Database | PostgreSQL |
| NoSQL Database | Apache Cassandra |
| Schema Management | Kafka Schema Registry |
| Infrastructure | Docker, Docker Compose |
| Data Source | Random User API |

## Getting Started

### Prerequisites

Ensure the following tools are installed:

- Python 3.x
- Docker
- Docker Compose
- Git

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/streamforge.git
```

**2. Navigate to the project directory**

```bash
cd streamforge
```

**3. Start the infrastructure**

```bash
docker-compose up -d
```

**4. Verify running containers**

```bash
docker-compose ps
```

**5. Access the services**

Refer to the Docker Compose configuration for the configured service ports and credentials.

## Pipeline Workflow

The overall data flow follows this sequence:

```text
Random User API
      |
      v
Apache Airflow
      |
      v
  PostgreSQL
      |
      v
 Apache Kafka
      |
      v
 Apache Spark
      |
      v
 Apache Cassandra
      |
      v
Processed Data
```

## Engineering Focus

StreamForge focuses on core data engineering principles:

- Scalability and distributed processing
- Reliable data ingestion and transformation
- Workflow orchestration and automation
- Event-driven streaming architecture
- Structured data storage and management
- Containerized deployment and service coordination

---

**StreamForge** — Building reliable, scalable, and real-time data pipelines.
