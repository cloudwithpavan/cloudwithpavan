# 👋 Hi, I'm Pavan Kumar Gummadi

## ☁️ GCP Data Engineer | Google Cloud | BigQuery | Python | SQL | Airflow | Terraform

GCP Data Engineer with **4+ years of experience** designing, developing, and supporting **scalable data engineering solutions on Google Cloud Platform**.

Experienced in building **end-to-end batch and event-driven data pipelines**, developing data warehouse solutions using **BigQuery**, implementing ETL/ELT processes, and orchestrating production workflows using **Apache Airflow / Cloud Composer**.

Hands-on experience across **Google Cloud Storage, BigQuery, Cloud SQL, Cloud Functions, Cloud Run, Eventarc, Cloud Composer, Cloud Scheduler, IAM, Secret Manager, and Terraform**, with a strong focus on reliability, scalability, data quality, and automation.

---

# 🚀 GCP Data Engineering

### ☁️ Google Cloud Platform

* BigQuery
* Google Cloud Storage (GCS)
* Cloud SQL
* Cloud Functions
* Cloud Run
* Eventarc
* Cloud Composer
* Cloud Scheduler
* Secret Manager
* IAM
* Cloud Logging
* Cloud Monitoring

### 🔄 Data Engineering & ETL

* ETL / ELT Pipeline Development
* Batch Data Processing
* Event-Driven Data Pipelines
* API Data Ingestion
* Incremental Data Processing
* Data Transformation
* Data Validation
* Data Quality Checks
* Error Handling & Retry Mechanisms
* Audit & Operational Logging

### 🏢 Data Warehousing

* BigQuery Data Warehouse
* Star Schema
* Dimensional Modeling
* Fact & Dimension Tables
* Slowly Changing Dimensions (SCD Type 1 / Type 2)
* UPSERT / MERGE Operations
* Partitioning
* Clustering
* Query Optimization
* Cost Optimization

### 🔧 Data Pipeline Development

* Python
* SQL
* Apache Airflow
* Cloud Composer
* BigQuery SQL
* REST APIs
* JSON
* Git

### ⚡ BigQuery

* External & Native Tables
* Partitioned Tables
* Clustered Tables
* MERGE Statements
* Window Functions
* CTEs
* Analytical SQL
* Query Optimization
* Data Retention
* Cost Optimization

### 🐍 Programming

* Python
* SQL
* Bash

---

# 🏗️ Data Engineering Architecture

I design data platforms using a **layered architecture** to separate raw ingestion, transformation, curated datasets, and analytics.

```text
                 External Data Sources
                         │
                         ▼
              APIs / Applications / Files
                         │
                         ▼
                GCP Data Ingestion
             Cloud Functions / Cloud Run
                         │
                         ▼
                  Cloud Storage
                  Raw / Landing Layer
                         │
                         ▼
                    Eventarc
                         │
                         ▼
                 BigQuery Bronze
                  Raw Data Layer
                         │
                         ▼
                 BigQuery Silver
              Cleaned / Transformed
                         │
                         ▼
                  BigQuery Gold
             Curated Business Layer
                         │
                         ▼
                Analytics / BI
                  Looker Studio
```

For production workflows, orchestration can be handled through:

```text
Cloud Composer / Apache Airflow
              │
              ├── Ingestion
              ├── Data Validation
              ├── Transformation
              ├── Data Quality
              ├── Audit Logging
              └── Notifications
```

---

# 🚀 Featured Project

## AtmosData – End-to-End GCP Data Engineering Platform

**AtmosData** is an end-to-end cloud data engineering platform built on Google Cloud Platform.

The project demonstrates how real-world data can be ingested from external APIs, stored in a raw layer, processed through multiple warehouse layers, transformed using SQL, and consumed through an analytics dashboard.

### 🔹 Key Responsibilities

* Designed the overall GCP data pipeline architecture
* Developed Python-based API ingestion pipelines
* Implemented automated data ingestion using Cloud Functions
* Stored raw data in Google Cloud Storage
* Implemented event-driven processing using Eventarc
* Designed Bronze, Silver, and Gold BigQuery layers
* Developed complex SQL transformations
* Implemented UPSERT / MERGE processing
* Implemented SCD Type 2 logic
* Designed partitioned and clustered BigQuery tables
* Implemented Cloud SQL operational and audit tables
* Developed Apache Airflow DAGs using Cloud Composer
* Implemented pipeline monitoring and audit logging
* Added automated email notifications
* Provisioned infrastructure using Terraform
* Automated deployments using GitHub Actions
* Built Looker Studio dashboards on curated Gold datasets

### 🔹 GCP Services

`BigQuery` `Cloud Storage` `Cloud Functions` `Cloud Run` `Eventarc` `Cloud SQL` `Cloud Composer` `Cloud Scheduler` `Secret Manager` `IAM`

Repository:

https://github.com/cloudwithpavan/AtmosData

---

# 📊 Data Warehouse Design

The project follows a **Bronze → Silver → Gold** architecture.

### 🥉 Bronze Layer

Stores ingested data with minimal transformation.

* Raw API data
* Audit metadata
* Ingestion timestamps
* Source information

### 🥈 Silver Layer

Responsible for cleaning and standardizing the data.

* Data cleansing
* Type conversion
* Deduplication
* Data validation
* Business transformations

### 🥇 Gold Layer

Contains analytics-ready datasets.

* Business-level aggregations
* Dimension tables
* Fact-style analytical tables
* Historical records
* Dashboard-ready datasets

---

# 🔄 Data Engineering Concepts

### Data Processing

* Full Load
* Incremental Load
* CDC Concepts
* UPSERT
* MERGE
* Deduplication
* SCD Type 1
* SCD Type 2

### BigQuery Optimization

* Partitioning
* Clustering
* Predicate Filtering
* Query Optimization
* Reducing Data Scanned
* Cost Optimization

### Pipeline Reliability

* Retry Mechanisms
* Error Handling
* Audit Logging
* Data Validation
* Pipeline Monitoring
* Failure Notifications
* Operational Metadata

---

# ⚙️ Workflow Orchestration

### Apache Airflow / Cloud Composer

Experienced in designing DAG-based workflows for:

* Data ingestion
* Dependency management
* SQL transformations
* Data quality validation
* BigQuery processing
* Pipeline monitoring
* Failure handling
* Notifications
* Scheduled execution

Example workflow:

```text
        Start
          │
          ▼
   API Data Ingestion
          │
          ▼
   Raw Data → GCS
          │
          ▼
    Data Validation
          │
          ▼
   BigQuery Bronze
          │
          ▼
   Silver Transformation
          │
          ▼
     Gold Layer
          │
          ▼
   Data Quality Check
          │
          ▼
     Notification
```

---

# 🧮 SQL & BigQuery Expertise

Strong SQL experience with:

* Complex JOINs
* CTEs
* Window Functions
* CASE Expressions
* Aggregations
* Subqueries
* MERGE Statements
* Deduplication
* Ranking Functions
* Date & Timestamp Functions
* Analytical Queries
* Slowly Changing Dimensions
* Incremental Processing

---

# 🐍 Python for Data Engineering

Python is used for building and automating data engineering workflows.

### Areas of Experience

* API integration
* JSON processing
* Data validation
* File processing
* Cloud service integration
* Pipeline automation
* Exception handling
* Logging
* Email notifications
* Database connectivity

---

# 🛠️ Infrastructure & Automation

### Terraform

* GCP Infrastructure Provisioning
* BigQuery Resources
* Cloud Storage
* Cloud Functions
* Cloud Run
* Cloud SQL
* IAM
* Secret Manager
* Cloud Scheduler
* Eventarc
* Cloud Composer

### CI/CD

* GitHub Actions
* Automated Terraform deployment
* Infrastructure validation
* Deployment workflows
* Environment management

---

# 🔐 Security & Production Practices

* IAM-based access control
* Service Accounts
* Secret Manager
* Least-privilege access
* Uniform Bucket-Level Access
* Public Access Prevention
* Secure API credentials
* Audit Logging
* Environment-specific configuration

---

# 📈 Monitoring & Operations

* Cloud Logging
* Cloud Monitoring
* Pipeline Audit Logs
* Error Logs
* Data Quality Monitoring
* Failure Notifications
* Operational Dashboards

---

# ⚙️ DevOps & Cloud Skills

While my primary focus is **Data Engineering**, I also have hands-on experience with cloud infrastructure automation and DevOps practices.

### Containerization & Orchestration

* Docker
* Kubernetes
* AKS
* Helm

### CI/CD

* Azure DevOps
* GitHub Actions

### Infrastructure as Code

* Terraform

### Monitoring

* Prometheus
* Grafana

### Security

* Trivy
* Azure Key Vault

### Performance Testing

* k6

---

# 🚀 DevOps Project

## End-to-End DevOps Platform on Azure AKS

Production-style DevOps platform demonstrating:

* Azure DevOps CI/CD
* Docker containerization
* Kubernetes deployment
* Helm
* Terraform
* Trivy security scanning
* Prometheus
* Grafana
* Horizontal Pod Autoscaling
* Dev / Prod environments

Repository:

https://github.com/cloudwithpavan/aks-devops-project

---

# 🎯 Current Technical Focus

```text
GCP Data Engineering
        │
        ├── BigQuery
        ├── Python
        ├── SQL
        ├── Apache Airflow
        ├── Cloud Composer
        ├── Cloud Storage
        ├── Cloud SQL
        ├── Cloud Functions
        ├── Cloud Run
        ├── Eventarc
        ├── Terraform
        └── GitHub Actions
```

---

# 📫 Connect With Me

**Pavan Kumar Gummadi**

📧 **Email:**  
pavan7071@gmail.com

🔗 **LinkedIn:**  
https://www.linkedin.com/in/pavan-kumar-gummadi-3a63bb246/

📱 **Phone:**  
+91 8328439275

---

⭐ **Interested in GCP Data Engineering, BigQuery, Cloud Data Platforms, and scalable data pipelines? Feel free to explore my repositories.**
