# FilmScope

![FilmScope](documentation/README_images/logo.PNG)

## Project Description

**FilmScope** is a case study for a start-up focused on recommending movies to users and analyzing factors that contribute to a movie's success.

The project performs **Extract, Transform, Load (ETL)** on movie data to answer business questions such as:

* What is the highest-rated movie of all time?
* Which genres are most popular with users?
* Trends in box office earnings — does releasing a movie in a certain quarter/month lead to higher revenue?
* Which genres are the highest-earning of all time, normalized against the Consumer Price Index (CPI)?

The dataset comes from [Movielens](https://www.kaggle.com/rounakbanik/the-movies-dataset), containing 26 million ratings from over 270,000 users on more than 45,000 movies.

Additionally, CPI data for movie admissions in U.S. cities was obtained from [St. Louis Fed](https://fred.stlouisfed.org/series/CUSR0000SS62031) to normalize box office earnings against inflation.

---

## Architecture

The technical architecture is shown below:

![Architecture](documentation/README_images/architecture.PNG)

### Steps:

1. **Data Extraction:**

   * Movies dataset via Kaggle API:

     ```bash
     kaggle datasets download -d "rounakbanik/the-movies-dataset"
     ```
   * CPI dataset via GET request:

     ```bash
     wget "https://fred.stlouisfed.org/graph/fredgraph.csv?...&id=CUSR0000SS62031"
     ```

2. **Data Transfer to S3:**
   Copy files from EC2 to S3 using AWS CLI:

   ```bash
   aws s3 cp {FILE} s3://{S3_BUCKET}/{S3_FOLDER}/
   ```

3. **ETL Pipeline:**

   * Orchestrated using **Airflow**
   * Data processing with **Spark**
   * Final data ingested into **Redshift**

---

## Choice of Technologies

* **Spark:** For parallel data processing and scalability.
* **Airflow:** For modular, scheduled, and monitored data pipelines with DAG visualization.
* **Redshift:** Scalable cloud Data Warehouse for large data volumes.
* **Docker:** Ensures reproducible environments across machines.

---

## Data Model

The data model is normalized for efficient **updates** and **deletes**:

![Data Model](documentation/README_images/data_model.png)

---

## ETL Pipeline

The ETL DAG executes the following steps:

![DAG](documentation/README_images/dag.PNG)

1. Create tables and staging tables if not existing.
2. Perform **updates** and **inserts** for new data.
3. Run **data quality checks** (ensure tables have >1 row and no null IDs).

---

## Potential Improvements

1. **Handling 100x data increase:**

   * Scale Spark cluster with more worker nodes.
   * Use Airflow to pull subsets of data to reduce processing load.

2. **Daily 7 AM pipeline execution:**

   * Schedule Airflow DAG to run daily.
   * Use `CeleryExecutor` for distributed processing.
   * Implement Airflow SLAs to alert if tasks fail before a certain time.

3. **High concurrency database access (100+ users):**

   * Scale Redshift nodes as needed.
   * Pre-aggregate tables for common queries.
   * Use appropriate sort keys to optimize query performance.

---

## Development

### Setup

1. Build Docker image:

   ```bash
   docker build -t {IMAGE_NAME} .
   ```

   Or pull from Dockerhub:

   ```bash
   docker pull alanchn31/alanchn31-capstone-udacity-de-nd:1
   ```

2. Update `docker-compose-LocalExecutor.yml` to use your image:

   ```yml
   webserver:
     image: alanchn31/alanchn31-capstone-udacity-de-nd:1
   ```

3. Run Docker Compose:

   ```bash
   docker-compose -f docker-compose-LocalExecutor.yml up -d
   ```

   Access Airflow UI at `https://{EC2_IP}:8080`

### Airflow Configuration

Define the following **Variables** in Airflow UI:

* `movie_s3_config` (JSON format with AWS credentials and S3 bucket/folder)
* `db_user` (Redshift username)
* `db_pass` (Redshift password)
* `redshift_conn_string` (JDBC connection string)

**Connection for Redshift:**

* Conn Id: `redshift`
* Conn Type: `Postgres`
* Host: Redshift endpoint
* Schema: Target database
* Login: Redshift username
* Password: Redshift password
* Port: `5439`

Enable the DAG in Airflow to start the pipeline.

---

## Acknowledgements

* **Udacity** - Project template and guidance :clap:
* **Rounak Banik** - Kaggle dataset :clap:
* **St. Louis Fed** - CPI data :clap:
