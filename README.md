# 👋 Hi, I'm **Pavan Kumar Gummadi**

## ☁️ GCP Data Engineer | BigQuery | Python | SQL | Airflow | Terraform

**4+ years of experience** building scalable **data pipelines, cloud data platforms, ETL/ELT workflows, and analytics solutions on Google Cloud Platform.**

I specialize in designing **reliable, automated, production-oriented data pipelines** using GCP services, with hands-on experience across **BigQuery, Cloud Storage, Cloud SQL, Cloud Functions, Cloud Run, Eventarc, Cloud Composer, Python, SQL, Terraform, and GitHub Actions.**

\<p align="center">

\<img src="[https://img.shields.io/badge/GCP-Data%20Engineering-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white](https://img.shields.io/badge/GCP-Data%20Engineering-4285F4?style=for-the-badge\&logo=googlecloud\&logoColor=white)" />
\<img src="[https://img.shields.io/badge/BigQuery-Data%20Warehouse-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white](https://img.shields.io/badge/BigQuery-Data%20Warehouse-669DF6?style=for-the-badge\&logo=googlebigquery\&logoColor=white)" />
\<img src="[https://img.shields.io/badge/Python-Data%20Engineering-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-Data%20Engineering-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" />
\<img src="[https://img.shields.io/badge/SQL-Analytics-CC2927?style=for-the-badge&logo=postgresql&logoColor=white](https://img.shields.io/badge/SQL-Analytics-CC2927?style=for-the-badge\&logo=postgresql\&logoColor=white)" />

\</p>

\<p align="center">

\<img src="[https://img.shields.io/badge/Apache%20Airflow-Orchestration-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white](https://img.shields.io/badge/Apache%20Airflow-Orchestration-017CEE?style=for-the-badge\&logo=apacheairflow\&logoColor=white)" />
\<img src="[https://img.shields.io/badge/Terraform-Infrastructure-844FBA?style=for-the-badge&logo=terraform&logoColor=white](https://img.shields.io/badge/Terraform-Infrastructure-844FBA?style=for-the-badge\&logo=terraform\&logoColor=white)" />
\<img src="[https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=for-the-badge\&logo=githubactions\&logoColor=white)" />

\</p>

---

# 🧑‍💻 About Me

\<table>
\<tr>
\<td width="50%" valign="top">

### ☁️ GCP Data Engineering

- 🚀 End-to-end GCP data pipelines
- 🏗️ BigQuery data warehouse design
- 🔄 ETL / ELT development
- ⚡ Batch & event-driven processing
- 🧩 Bronze → Silver → Gold architecture
- 📊 Data modeling & analytics
- 🔁 Incremental data processing
- 🧠 SCD Type 2 & UPSERT logic

\</td>

\<td width="50%" valign="top">

### ⚙️ Engineering Practices

- 🐍 Python & SQL
- 🔄 Apache Airflow / Cloud Composer
- 🏗️ Terraform
- 🔐 IAM & Secret Manager
- 📈 Monitoring & observability
- 🚀 GitHub Actions CI/CD
- 🧪 Data quality & validation
- 📋 Audit & operational logging

\</td> \</tr> \</table>

---

# ☁️ GCP Data Engineering Stack

### 🏗️ Data Platform


\


### ⚡ Processing & Event-Driven Services



\


### 🔄 Orchestration

\


### 🧮 Programming & Data


\


### 🏗️ Infrastructure & CI/CD


\


---

# 🚀 Featured Project

## 🌦️ AtmosData — End-to-End GCP Data Engineering Platform

**API → Cloud Function → GCS → Eventarc → BigQuery → Airflow → Gold Layer → Looker Studio**

AtmosData is an end-to-end **GCP data engineering platform** designed to ingest, process, transform, audit, and analyze weather data using Google Cloud services.

### 🔥 Key Engineering Work

| Area                 | Implementation                       |
| -------------------- | ------------------------------------ |
| 📥 Data Ingestion    | OpenWeatherMap API + Cloud Functions |
| 🪣 Raw Storage       | Google Cloud Storage                 |
| ⚡ Event Processing   | Eventarc                             |
| 🥉 Bronze Layer      | Raw BigQuery data                    |
| 🥈 Silver Layer      | Cleaned & transformed data           |
| 🥇 Gold Layer        | Analytics-ready datasets             |
| 🔄 Orchestration     | Cloud Composer / Apache Airflow      |
| 🛢️ Operational Data | Cloud SQL                            |
| 🏗️ Infrastructure   | Terraform                            |
| 🚀 CI/CD             | GitHub Actions                       |
| 📊 Analytics         | Looker Studio                        |
| 🔔 Notifications     | Automated email alerts               |

### 🧠 Core Data Engineering Concepts

`ETL` `ELT` `Incremental Processing` `UPSERT` `MERGE` `SCD Type 2` `Partitioning` `Clustering` `Data Quality` `Audit Logging`

🔗 **Repository:**
[https://github.com/cloudwithpavan/AtmosData](https://github.com/cloudwithpavan/AtmosData)

---

# 🏗️ GCP Data Pipeline Architecture

```text
                    🌐 OpenWeatherMap API
                             │
                             ▼
                    ☁️ Cloud Function
                             │
                             ▼
                    🪣 Cloud Storage
                    Raw / Landing Layer
                             │
                             ▼
                         ⚡ Eventarc
                             │
                             ▼
                    🥉 BigQuery Bronze
                      Raw Data Layer
                             │
                             ▼
                    🥈 BigQuery Silver
                  Cleaned / Transformed
                             │
                             ▼
                     🥇 BigQuery Gold
                  Analytics / Business
                             │
                             ▼
                      📊 Looker Studio
```

### 🔄 Orchestration Layer

```text
                 🔄 Cloud Composer
                   Apache Airflow
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
      Ingestion      Validation     Transformation
          │              │              │
          └──────────────┼──────────────┘
                         ▼
                  BigQuery Gold
                         │
                         ▼
                  Notifications
```

---

# 🧱 Modern Data Warehouse Design

\<table> \<tr> \<td align="center" width="33%">

## 🥉 BRONZE

### Raw Data

📥 API data
🕒 Ingestion metadata
📋 Audit information
🗃️ Minimal transformation

\</td>

\<td align="center" width="33%">

## 🥈 SILVER

### Clean Data

🧹 Data cleansing
🔍 Deduplication
🔄 Standardization
🧠 Business transformations

\</td>

\<td align="center" width="33%">

## 🥇 GOLD

### Analytics Ready

📊 Aggregations
🧩 Dimensions
📈 Business datasets
📊 Dashboard-ready data

\</td>
\</tr>
\</table>

---

# 🔄 Data Engineering Expertise

## 📥 Data Ingestion

- REST API integration
- JSON processing
- Batch data ingestion
- Event-driven ingestion
- Cloud Storage landing zones
- Incremental data loading
- Data validation

## 🧮 BigQuery

- Data warehouse design
- Partitioned tables
- Clustered tables
- MERGE / UPSERT
- Window functions
- Complex SQL transformations
- Query optimization
- Cost optimization
- Analytical workloads

## 🧩 Data Modeling

- Fact & Dimension modeling
- Star schema
- Dimensional modeling
- SCD Type 1
- SCD Type 2
- Historical data tracking
- Business aggregations

## 🔄 Pipeline Reliability

- Data quality validation
- Error handling
- Retry mechanisms
- Audit logging
- Pipeline monitoring
- Failure notifications
- Operational metadata

---

# 🐍 Python & SQL

\<table> \<tr> \<td width="50%" valign="top">

## 🐍 Python

```text
API Integration
      ↓
JSON Processing
      ↓
Data Validation
      ↓
Transformation
      ↓
Cloud Integration
      ↓
Logging & Error Handling
```

**Used for:**

- API integrations
- Data processing
- Automation
- Validation
- Cloud service integration
- Exception handling
- Notifications

\</td>

\<td width="50%" valign="top">

## 🧮 SQL

```text
JOINs
CTEs
Window Functions
MERGE
UPSERT
Deduplication
Aggregations
Date / Timestamp Functions
Analytical Queries
SCD Type 2
```

**Used for:**

- Data transformation
- Data modeling
- Incremental processing
- Analytics
- Warehouse optimization

\</td> \</tr> \</table>

---

# 🔄 Apache Airflow / Cloud Composer

I design DAG-based workflows for production-style data pipelines.

| Workflow          | Purpose                     |
| ----------------- | --------------------------- |
| 📥 Ingestion      | API / file ingestion        |
| 🧹 Validation     | Data quality checks         |
| 🔄 Transformation | BigQuery SQL processing     |
| 🥈 Silver         | Clean & standardize data    |
| 🥇 Gold           | Business transformations    |
| 📋 Audit          | Pipeline execution tracking |
| 🔔 Notification   | Success / failure alerts    |

---

# 🏗️ Infrastructure as Code

## Terraform

Terraform is used to provision and manage GCP infrastructure including:

`BigQuery` `GCS` `Cloud Functions` `Cloud Run` `Cloud SQL` `Eventarc` `Cloud Composer` `Cloud Scheduler` `IAM` `Secret Manager`

### 🚀 CI/CD Pipeline

```text
                    GitHub
                       │
                       ▼
                GitHub Actions
                       │
                       ▼
             Terraform Validation
                       │
                       ▼
                Terraform Plan
                       │
                       ▼
                  Approval
                       │
                       ▼
                Terraform Apply
                       │
                       ▼
               GCP Infrastructure
```

---

# 🔐 Security & Production Practices

| Area            | Practices                              |
| --------------- | -------------------------------------- |
| 🔐 IAM          | Service Accounts, least privilege      |
| 🔑 Secrets      | Secret Manager                         |
| 🪣 Storage      | UBLA & Public Access Prevention        |
| 🛡️ Security    | Secure credential management           |
| 📋 Auditing     | Operational & pipeline logging         |
| 🌍 Environments | Environment-specific configuration     |
| 🚨 Reliability  | Error handling & failure notifications |

---

# 📊 Monitoring & Operations

\<p align="center">

| 📈 Cloud Monitoring | 📝 Cloud Logging | 📋 Pipeline Audits |
| ------------------- | ---------------- | ------------------ |
| Metrics & alerts    | Application logs | Execution tracking |

| 🧪 Data Quality   | 🚨 Error Handling | 🔔 Notifications |
| ----------------- | ----------------- | ---------------- |
| Validation checks | Failure logging   | Email alerts     |

\</p>

---

# ⚙️ DevOps & Cloud Skills

> **Primary focus: GCP Data Engineering.**
> DevOps and infrastructure automation are supporting skills that help me build and operate reliable data platforms.

### 🐳 Containers & Orchestration


\


### ☁️ Cloud

\


### 📈 Monitoring

\


### 🔒 Security



---

# 🚀 DevOps Project

## ☸️ End-to-End DevOps Platform on Azure AKS

A production-style DevOps platform demonstrating:

**Azure DevOps → Docker → Kubernetes → Helm → AKS**

### Includes

- 🏗️ Terraform infrastructure
- 🚀 CI/CD pipelines
- 🐳 Docker containerization
- ☸️ Kubernetes deployment
- 🔐 Trivy container security scanning
- 📈 Prometheus monitoring
- 📊 Grafana dashboards
- 📈 Horizontal Pod Autoscaling
- 🔄 Dev / Prod environments

🔗 **Repository:**
[https://github.com/cloudwithpavan/aks-devops-project](https://github.com/cloudwithpavan/aks-devops-project)

---

# 📊 GitHub Activity

\<p align="center">

\<img src="[https://github-readme-stats.vercel.app/api?username=cloudwithpavan&show_icons=true&theme=transparent&hide_border=true&count_private=true](https://github-readme-stats.vercel.app/api?username=cloudwithpavan\&show_icons=true\&theme=transparent\&hide_border=true\&count_private=true)" height="165" />

\<img src="[https://github-readme-stats.vercel.app/api/top-langs/?username=cloudwithpavan&layout=compact&theme=transparent&hide_border=true](https://github-readme-stats.vercel.app/api/top-langs/?username=cloudwithpavan\&layout=compact\&theme=transparent\&hide_border=true)" height="165" />

\</p>

---

# 🎯 My Core Engineering Stack

\<p align="center">

### ☁️ GCP

**BigQuery · GCS · Cloud SQL · Cloud Functions · Cloud Run · Eventarc**

### 🔄 Data Engineering

**ETL · ELT · Airflow · Data Modeling · SCD · Incremental Processing**

### 🐍 Development

**Python · SQL · REST APIs · JSON**

### 🏗️ Infrastructure

**Terraform · GitHub Actions · IAM · Secret Manager**

### 📊 Analytics

**BigQuery · Looker Studio · Data Warehousing**

\</p>

---

# 📫 Let's Connect

\<p align="center">

\<a href="mailto\:pavan7071\@gmail.com"> \<img src="[https://img.shields.io/badge/Email-pavan7071%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white](https://img.shields.io/badge/Email-pavan7071%40gmail.com-EA4335?style=for-the-badge\&logo=gmail\&logoColor=white)" /> \</a>

\<a href="[https://www.linkedin.com/in/pavan-kumar-gummadi-3a63bb246/](https://www.linkedin.com/in/pavan-kumar-gummadi-3a63bb246/)"> \<img src="[https://img.shields.io/badge/LinkedIn-Pavan%20Kumar%20Gummadi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white](https://img.shields.io/badge/LinkedIn-Pavan%20Kumar%20Gummadi-0A66C2?style=for-the-badge\&logo=linkedin\&logoColor=white)" /> \</a>

\</p>

---

\<p align="center">

## ☁️ Building Data Platforms on GCP

**🚀 Automating Data Pipelines • 📊 Engineering Analytics Platforms • 🏗️ Building Cloud Solutions**

### ⭐ Explore my repositories to see my projects and implementations.

\</p>
