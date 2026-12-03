# 👋 Hi, I'm **Pavan Kumar Gummadi**

### ☁️ **GCP Data Engineer | BigQuery | Python | SQL | Airflow | Terraform**

**4+ years of experience** building scalable **data pipelines, cloud data platforms, ETL/ELT workflows, and analytics solutions on Google Cloud Platform.**

I specialize in designing **reliable, automated, production-oriented data pipelines** using GCP services, with strong hands-on experience in **BigQuery, Cloud Storage, Cloud SQL, Cloud Functions, Cloud Run, Eventarc, Cloud Composer, Python, SQL, and Terraform.**

\<br>





\


---

## 🧑‍💻 About Me

\<table> \<tr> \<td width="50%">

### ☁️ Data Engineering

- 🚀 End-to-end GCP data pipelines
- 🏗️ BigQuery data warehouse architecture
- 🔄 ETL / ELT development
- ⚡ Batch & event-driven processing
- 🧩 Bronze → Silver → Gold architecture
- 📊 Data modeling & analytics

\</td>

\<td width="50%">

### ⚙️ Engineering Practices

- 🐍 Python & SQL
- 🔄 Apache Airflow / Cloud Composer
- 🏗️ Terraform infrastructure
- 🔐 IAM & Secret Manager
- 📈 Monitoring & observability
- 🚀 CI/CD automation

\</td> \</tr> \</table>

---

# ☁️ GCP Data Engineering Stack

### 🏗️ Data Platform


\


### 🔄 Processing & Orchestration



\


### 🧮 Data & Programming


\


### 🛠️ Infrastructure & Automation


\


---

# 🚀 Featured Project

## 🌦️ AtmosData — End-to-End GCP Data Engineering Platform

> **API → Cloud Function → GCS → Eventarc → BigQuery → Airflow → Gold Layer → Looker Studio**

AtmosData is an end-to-end **cloud data engineering platform** built on Google Cloud Platform for ingesting, processing, transforming, auditing, and analyzing weather data.

### 🔥 What I Built

| Area               | Implementation                       |
| ------------------ | ------------------------------------ |
| 📥 Ingestion       | OpenWeatherMap API + Cloud Functions |
| 🗄️ Storage        | Google Cloud Storage                 |
| ⚡ Event Processing | Eventarc                             |
| 🥉 Raw Data        | BigQuery Bronze                      |
| 🥈 Transformation  | BigQuery Silver                      |
| 🥇 Analytics       | BigQuery Gold                        |
| 🔄 Orchestration   | Cloud Composer / Apache Airflow      |
| 🛢️ Operations     | Cloud SQL                            |
| 🏗️ Infrastructure | Terraform                            |
| 🚀 CI/CD           | GitHub Actions                       |
| 📊 Visualization   | Looker Studio                        |
| 🔔 Notifications   | Automated Email Alerts               |

### 🧠 Data Engineering Concepts

`ETL` `ELT` `Incremental Processing` `UPSERT` `MERGE` `SCD Type 2` `Partitioning` `Clustering` `Data Quality` `Audit Logging`

---

# 🏗️ Architecture

\<p align="center">

\<img src="[https://raw.githubusercontent.com/cloudwithpavan/AtmosData/main/docs/outputs/architecture.png](https://raw.githubusercontent.com/cloudwithpavan/AtmosData/main/docs/outputs/architecture.png)" width="900">

\</p>

### 🔄 Pipeline Flow

```text
                    🌐 OpenWeatherMap API
                             │
                             ▼
                    ☁️ Cloud Function
                             │
                             ▼
                    🪣 Cloud Storage
                       Raw / Landing
                             │
                             ▼
                         ⚡ Eventarc
                             │
                             ▼
                    🥉 BigQuery Bronze
                             │
                             ▼
                    🥈 BigQuery Silver
                       Transformations
                             │
                             ▼
                     🥇 BigQuery Gold
                             │
                             ▼
                      📊 Looker Studio
```

---

# 🧱 Modern Data Warehouse Design

\<table>
\<tr>
\<td align="center" width="33%">

### 🥉 BRONZE

**Raw Data**

API data
Minimal transformation
Audit metadata
Ingestion timestamps

\</td>

\<td align="center" width="33%">

### 🥈 SILVER

**Clean Data**

Data cleansing
Deduplication
Standardization
Business transformations

\</td>

\<td align="center" width="33%">

### 🥇 GOLD

**Analytics Ready**

Aggregations
Dimensions
Historical data
Dashboard datasets

\</td>
\</tr>
\</table>

---

# 🔄 Data Engineering Expertise

### 📥 Data Ingestion

- REST API ingestion
- JSON processing
- Batch ingestion
- Event-driven ingestion
- Cloud Storage landing zones
- Incremental data loading

### 🧮 BigQuery

- Data warehouse design
- Partitioning
- Clustering
- MERGE / UPSERT
- Window functions
- Complex SQL transformations
- Query optimization
- Cost optimization

### 🧩 Data Modeling

- Fact & Dimension modeling
- Star schema
- SCD Type 1
- SCD Type 2
- Historical tracking
- Business aggregations

### 🔄 Pipeline Reliability

- Data quality validation
- Error handling
- Retry mechanisms
- Audit logging
- Pipeline monitoring
- Failure notifications

---

# 🐍 Python + SQL

### Python

```text
API Integration
      ↓
JSON Processing
      ↓
Data Validation
      ↓
Transformation
      ↓
Cloud Service Integration
      ↓
Logging & Error Handling
```

### SQL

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

---

# 🔄 Apache Airflow / Cloud Composer

I build DAG-based workflows for:

| Workflow          | Purpose                     |
| ----------------- | --------------------------- |
| 📥 Ingestion      | API / file ingestion        |
| 🧹 Validation     | Data quality checks         |
| 🔄 Transformation | BigQuery SQL processing     |
| 🥈 Silver         | Clean & standardize         |
| 🥇 Gold           | Business transformations    |
| 📋 Audit          | Pipeline execution tracking |
| 🔔 Notification   | Success / failure alerts    |

---

# 🏗️ Infrastructure as Code

## Terraform

I use Terraform to provision and manage GCP infrastructure including:

`BigQuery` `GCS` `Cloud Functions` `Cloud Run` `Cloud SQL` `Eventarc` `Cloud Composer` `Cloud Scheduler` `IAM` `Secret Manager`

### 🚀 CI/CD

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

🔐 IAM & Service Accounts
🔑 Secret Manager
🛡️ Least-Privilege Access
🪣 Uniform Bucket-Level Access
🚫 Public Access Prevention
📋 Audit Logging
🔒 Secure Credential Management
🌍 Environment-Specific Configuration

---

# 📊 Monitoring & Operations

**Cloud Monitoring**

**Cloud Logging**

**Pipeline Audit Logs**

**Error Logs**

**Data Quality Checks**

**Failure Notifications**

**Operational Dashboards**

---

# ⚙️ DevOps & Cloud

> My primary focus is **GCP Data Engineering**, with DevOps and cloud infrastructure automation as supporting skills.

### 🐳 Containers


\


### ☁️ Cloud

\


### 📈 Monitoring

\


### 🔒 Security



---

# 🚀 DevOps Project

## ☸️ End-to-End DevOps Platform on Azure AKS

Production-style DevOps platform demonstrating:

**Azure DevOps → Docker → Kubernetes → Helm → AKS**

with:

- Terraform infrastructure
- CI/CD pipelines
- Container vulnerability scanning
- Prometheus monitoring
- Grafana dashboards
- Horizontal Pod Autoscaling
- Dev / Prod environments

🔗 **Repository:**
[https://github.com/cloudwithpavan/aks-devops-project](https://github.com/cloudwithpavan/aks-devops-project)

---

# 📊 GitHub Activity

\<p align="center">

\<img src="[https://github-readme-stats.vercel.app/api?username=cloudwithpavan&show_icons=true&theme=transparent&hide_border=true&count_private=true](https://github-readme-stats.vercel.app/api?username=cloudwithpavan\&show_icons=true\&theme=transparent\&hide_border=true\&count_private=true)" height="165">

\<img src="[https://github-readme-stats.vercel.app/api/top-langs/?username=cloudwithpavan&layout=compact&theme=transparent&hide_border=true](https://github-readme-stats.vercel.app/api/top-langs/?username=cloudwithpavan\&layout=compact\&theme=transparent\&hide_border=true)" height="165">

\</p>

---

# 🎯 What I Work With

```text
┌─────────────────────────────────────────────────────┐
│                  GCP DATA ENGINEERING                │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ☁️ GCP        →  BigQuery • GCS • Cloud SQL       │
│                                                     │
│  🔄 Pipelines  →  ETL • ELT • Incremental Loads    │
│                                                     │
│  🧩 Modeling   →  Star Schema • SCD • Dimensions   │
│                                                     │
│  🐍 Python     →  APIs • Automation • Processing    │
│                                                     │
│  🧮 SQL        →  Analytics • MERGE • Optimization  │
│                                                     │
│  🔄 Airflow    →  DAGs • Orchestration • Scheduling │
│                                                     │
│  🏗️ Terraform  →  Infrastructure Automation        │
│                                                     │
│  🚀 CI/CD      →  GitHub Actions                    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

# 📫 Let's Connect

\<p align="center">

\<a href="mailto\:pavan7071\@gmail.com">
\<img src="[https://img.shields.io/badge/Email-pavan7071%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white](https://img.shields.io/badge/Email-pavan7071%40gmail.com-EA4335?style=for-the-badge\&logo=gmail\&logoColor=white)">
\</a>

\<a href="[https://www.linkedin.com/in/pavan-kumar-gummadi-3a63bb246/](https://www.linkedin.com/in/pavan-kumar-gummadi-3a63bb246/)">
\<img src="[https://img.shields.io/badge/LinkedIn-Pavan%20Kumar%20Gummadi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white](https://img.shields.io/badge/LinkedIn-Pavan%20Kumar%20Gummadi-0A66C2?style=for-the-badge\&logo=linkedin\&logoColor=white)">
\</a>

\</p>

---

\<p align="center">

### ☁️ Building Data Platforms on GCP

### 🚀 Automating Data Pipelines

### 📊 Turning Data into Analytics

**⭐ Explore my repositories to see my projects and implementations.**

\</p>
