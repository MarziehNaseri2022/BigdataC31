# Big Data Analytics & Apache Spark Assignments

This repository contains practical implementations and data processing assignments utilizing **Apache Spark (PySpark)**. The projects demonstrate core distributed computing concepts, RDD operations, Spark SQL queries, complex data joining techniques, aggregations, and large-scale text indexing.

---

## 📋 Assignments Overview

### 1. High-Traffic Airports Identification (Spark Core)
- **Objective:** Process airport datasets using Spark Core to filter and identify airports with more than 5 million annual passengers.
- **Key Concepts:** RDD filtering, transformations, and distributed data analysis.

### 2. User Ratings & Books Join (Spark Core)
- **Objective:** Implement distributed joins between user ratings and book datasets using low-level Spark Core APIs.
- **Key Concepts:** Pair RDD operations, shuffle management, and distributed dataset joining.

### 3. User Ratings & Books Join (Spark SQL & Python Functions)
- **Objective:** Perform dataset joins using Spark SQL DataFrames combined with native Python functions and API methods.
- **Key Concepts:** DataFrame transformations, programmatic API usage, and optimized execution plans.

### 4. User Ratings & Books Join (Pure SQL Queries)
- **Objective:** Execute standard SQL queries on temporary views to join user ratings and book data.
- **Key Concepts:** Spark SQL, temporary table registration, and ANSI SQL syntax in distributed environments.

### 5. User Ratings Aggregation & Un-nesting (Flattening)
- **Objective:** 
  - Transform records with common `userId` into a single record containing an aggregated list of rates.
  - Process the aggregated output to explode the rate lists back into individual single-rate records per `userId`.
- **Key Concepts:** Grouping, array/collection transformations, and flattening (`explode`).

### 6. Inverted Index Implementation on Hamshahri Dataset
- **Objective:** Build a distributed Inverted Index data structure over the large-scale Hamshahri text corpus for information retrieval and search indexing.
- **Key Concepts:** Text tokenization, parsing, mapping terms to document IDs, and distributed indexing.

---

## 🛠 Tech Stack & Tools
- **Framework:** Apache Spark (PySpark Core & Spark SQL)
- **Language:** Python
- **Environment:** Distributed Data Processing
