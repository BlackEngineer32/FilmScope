# 🎬 FilmScope


**FilmScope** is a **data engineering case study** focused on building a scalable data pipeline to analyze movie performance and user preferences.

The project implements a complete **ETL pipeline** that processes large-scale movie datasets to generate insights about **movie ratings, genre popularity, box office trends, and inflation-adjusted revenue**.

The system is built using **Apache Spark, Apache Airflow, Amazon S3, and Amazon Redshift** to demonstrate a modern **cloud-based data engineering workflow**.

---

# 📊 Project Overview

FilmScope answers key business questions such as:

* 🎬 What is the **highest-rated movie of all time**?
* 📈 Which **genres are most popular** among users?
* 💰 How do **box office earnings change across release periods**?
* 📊 Which genres generate the **highest revenue when adjusted for inflation**?

The project processes **26 million ratings from over 270,000 users across 45,000+ movies**, sourced from the MovieLens dataset.

---

# 📂 Data Sources

### Movie Dataset

Source: Kaggle MovieLens dataset

Contains:

* Movie metadata
* User ratings
* Production information
* Revenue and popularity metrics

Dataset link:
[https://www.kaggle.com/rounakbanik/the-movies-dataset](https://www.kaggle.com/rounakbanik/the-movies-dataset)

---

### Consumer Price Index (CPI)

Used to **normalize box office revenue against inflation**.

Source: St. Louis Federal Reserve

Dataset link:
[https://fred.stlouisfed.org/series/CUSR0000SS62031](https://fred.stlouisfed.org/series/CUSR0000SS62031)

---

# 🏗 System Architecture

![Architecture](documentation/README_images/architecture.PNG)

### Pipeline Workflow

1️⃣ **Data Extraction**

Movie dataset downloaded using Kaggle API:

```bash
kaggle datasets download -d rounakbanik/the-movies-dataset
```

CPI dataset downloaded using HTTP request:

```bash
wget "https://fred.stlouisfed.org/graph/fredgraph.csv?id=CUSR0000SS62031"
```

---

2️⃣ **Data Storage**

Raw data is uploaded to **Amazon S3** from EC2:

```bash
aws s3 cp {FILE} s3://{S3_BUCKET}/{S3_FOLDER}/
```

S3 serves as the **data lake layer** for raw datasets.

---

3️⃣ **ETL Processing**

The ETL pipeline is orchestrated using **Apache Airflow**.

Processing is performed with **Apache Spark**, enabling distributed computation across large datasets.

Transformed data is then loaded into **Amazon Redshift** for analytics.

---

# ⚙️ Technology Stack

| Layer                  | Technology      |
| ---------------------- | --------------- |
| Data Processing        | Apache Spark    |
| Workflow Orchestration | Apache Airflow  |
| Data Warehouse         | Amazon Redshift |
| Data Storage           | Amazon S3       |
| Containerization       | Docker          |

---

# 🧩 Data Model

The data model is designed with **normalized tables** to support efficient queries and updates.

![Data Model](documentation/README_images/data_model.png)

Key entities include:

* Movies
* Ratings
* Genres
* CPI Data
* Revenue metrics

This structure enables **flexible analysis and scalable data management**.

---

# 🔄 ETL Pipeline

The Airflow DAG automates the ETL workflow.

![DAG](documentation/README_images/dag.PNG)

### Pipeline Steps

1. Create staging and destination tables if they do not exist.
2. Load raw data from S3.
3. Perform transformations using Spark.
4. Insert new records and update existing records.
5. Run **data quality checks**:

   * Tables contain at least one row
   * No NULL values in primary key columns

---

# 🚀 Running the Project

## Build Docker Image

```bash
docker build -t {IMAGE_NAME} .
```

Or pull the existing image:

```bash
docker pull alanchn31/alanchn31-capstone-udacity-de-nd:1
```

---

## Configure Docker Compose

Update the image in `docker-compose-LocalExecutor.yml`:

```yaml
webserver:
  image: alanchn31/alanchn31-capstone-udacity-de-nd:1
```

---

## Start the Environment

```bash
docker-compose -f docker-compose-LocalExecutor.yml up -d
```

Access the Airflow UI:

```
http://{EC2_IP}:8080
```

---

# ⚙️ Airflow Configuration

Configure the following **Airflow Variables**:

### S3 Configuration

`movie_s3_config`

```json
{
 "aws_access_key": "...",
 "aws_secret_key": "...",
 "bucket": "...",
 "folder": "..."
}
```

---

### Database Credentials

| Variable             | Description            |
| -------------------- | ---------------------- |
| db_user              | Redshift username      |
| db_pass              | Redshift password      |
| redshift_conn_string | JDBC connection string |

---

### Redshift Connection

| Setting   | Value             |
| --------- | ----------------- |
| Conn Id   | redshift          |
| Conn Type | Postgres          |
| Host      | Redshift endpoint |
| Port      | 5439              |
| Schema    | Target database   |
| Login     | Redshift username |
| Password  | Redshift password |

After configuration, enable the **Airflow DAG** to start the pipeline.

---

# 📈 Scalability Considerations

### Handling 100× Data Growth

Possible improvements:

* Scale Spark cluster with additional worker nodes
* Partition data in S3
* Optimize Spark jobs using distributed processing

---

### Scheduled Daily Pipelines

Run the ETL pipeline daily at **7:00 AM** using Airflow scheduling.

Enhancements include:

* `CeleryExecutor` for distributed task execution
* Airflow SLAs to monitor pipeline deadlines
* Alerting mechanisms for pipeline failures

---

### Supporting High Query Concurrency

If **100+ users** query the warehouse:

* Scale Redshift cluster nodes
* Pre-aggregate frequently queried datasets
* Use sort keys and distribution keys for optimization

---

# 🧪 Data Quality Checks

Automated validation ensures:

* Tables contain data after ingestion
* Primary keys are never null
* Staging tables match source schema

This ensures **reliable analytics and consistent reporting**.

---

# 🙏 Acknowledgements

* **Udacity** – Project template and guidance
* **Rounak Banik** – MovieLens dataset on Kaggle
* **St. Louis Federal Reserve** – CPI dataset