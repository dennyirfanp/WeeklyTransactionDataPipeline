🛒 End-to-End Retail Data Engineering Pipeline

📖 Project Context
In modern retail, data often sits siloed in CSV exports. This project demonstrates a production-grade solution that automates the transition from raw flat files to cloud-hosted executive insights. By leveraging containerization and orchestration, the pipeline ensures data consistency, scalability, and zero manual intervention for weekly reporting.

🏗️ Architecture & Implementation Details
1. Extraction & Orchestration (Airflow & Docker)
Containerization: The entire Airflow stack (Webserver, Scheduler, Postgres Metadata) is managed via docker-compose, ensuring the pipeline runs identically on any machine.

DAG Workflow: A custom Directed Acyclic Graph (DAG) handles the sequence of tasks: Extract -> Transform -> Load.

2. Transformation (Python & Pandas)
Data Cleaning: Handled missing values and standardized column formats (e.g., date-time objects and currency).

Feature Engineering: Implemented Age Binning (e.g., 18-25, 26-35) directly in the transformation layer to optimize performance for the BI tool.

3. Cloud Storage (NeonDB PostgreSQL)
Cloud Integration: Unlike local DBs, the pipeline pushes data to a NeonDB instance, allowing the Power BI dashboard to be accessible and refreshable from any location.

4. Advanced Analytics (Power BI & DAX)
Dynamic KPIs: Developed DAX measures for Average Order Value (AOV) and Total Revenue.

Executive Dashboard: Created an interactive interface featuring:

Revenue Trends: Time-series analysis to identify seasonal peaks.

Demographic Breakdown: Transaction volume analysis by age and gender.

Product Performance: Visualized top-selling categories via donut charts and ranking tables.

🛠️ Technical Challenges & Solutions
Challenge: Handling dynamic data updates without duplicating records in the database.

Solution: Implemented a robust "Truncate and Load" or "Upsert" logic within the Python script using SQLAlchemy, ensuring the Power BI dashboard always reflects the most current state of the source CSV.

Challenge: Visualizing messy age data.

Solution: Created customized Age Groups using DAX and Power BI grouping features to turn scattered individual ages into meaningful demographic blocks (e.g., "Seniors," "Young Professionals").

🚀 How to Run
Clone the repo: git clone https://github.com/dennyirfanp/WeeklyTransactionDataPipeline.git

Env Variables: Create a .env file with your NeonDB credentials.

Start Pipeline: Run docker compose --profile airflow up -d

Monitor: Access Airflow at localhost:8080 to trigger the DAG.

Visualize: Open the .pbix file in Power BI Desktop and hit Refresh.

📊 Final Result
The pipeline was successfully verified by injecting test data, showing a 100% success rate in reflecting new revenue figures within seconds of the Airflow DAG completion.
