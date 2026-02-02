🚕 Data Engineering Zoomcamp 2026
Module 2 – Workflow Orchestration (Kestra)

This repository contains my solution for Module 2 Homework of the Data Engineering Zoomcamp 2026 by DataTalksClub.

The goal of this homework was to extend an existing Kestra ETL workflow to process NYC Taxi data for Yellow and Green taxis, including backfilling historical data for 2021, and to answer analytical questions using SQL.

📌 Technologies Used

Kestra – workflow orchestration

PostgreSQL – data warehouse

Docker & Docker Compose – local environment

NYC TLC Taxi Dataset – Yellow & Green taxis

SQL – analytics and validation

📂 Project Structure
.
├── docker-compose.yml
├── taxi_scheduled.yaml
├── .env              # ignored (contains secrets)
├── .gitignore
└── README.md

📊 Dataset

Data source:
👉 https://github.com/DataTalksClub/nyc-tlc-data/releases

We use the wget-able download format:

https://github.com/DataTalksClub/nyc-tlc-data/releases/download/{taxi}/{file}.csv.gz


Where:

taxi ∈ yellow, green

file = {taxi}_tripdata_YYYY-MM.csv

🔁 Workflow Overview

The Kestra flow performs the following steps:

Downloads monthly taxi CSV files

Loads data into Postgres staging tables

Generates a deterministic unique_row_id

Merges data into final tables:

public.yellow_tripdata

public.green_tripdata

Supports scheduled runs and backfills

Backfill was executed for:

📅 2021-01 → 2021-07

🚕 Yellow & Green taxis

🗄️ Tables Created
Final Tables

public.yellow_tripdata

public.green_tripdata

Each table contains:

unique_row_id (MD5 hash)

filename

All original trip fields

🧪 Homework – SQL Queries 

Below are the exact SQL queries used to answer the homework quiz questions.


Q3: Total rows for Yellow Taxi – Year 2020
SELECT COUNT(*) AS total_rows
FROM public.yellow_tripdata
WHERE filename LIKE 'yellow_tripdata_2020-%';


Q4: Total rows for Green Taxi – Year 2020
SELECT COUNT(*) AS total_rows
FROM public.green_tripdata
WHERE filename LIKE 'green_tripdata_2020-%';


Q5: Total rows for Yellow Taxi – March 2021
SELECT COUNT(*) AS total_rows
FROM public.yellow_tripdata
WHERE filename = 'yellow_tripdata_2021-03.csv';

▶️ How to Run
docker compose up -d


Access Kestra UI:

http://localhost:8080


Trigger backfill:

Open the scheduled flow

Select Backfill

Set date range: 2021-01-01 → 2021-07-31

Run for yellow and green

🔐 Environment Variables

Create a .env file locally (not committed):

POSTGRES_DB=ny_taxi
POSTGRES_USER=root
POSTGRES_PASSWORD=root

✅ Homework Status

 ETL workflow implemented

 Backfill for 2021 completed

 SQL queries validated

 Results verified

 Ready for submission 🚀