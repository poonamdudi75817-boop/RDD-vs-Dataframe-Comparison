# RDD and DataFrame Transformation Benchmarking Using Apache Spark

## 1. Project Overview

This project is based on data processing using Apache Spark and PySpark. The main purpose is to understand how large datasets can be processed using RDD and DataFrame.

In this project, I used the Online Retail Dataset to perform different data transformation operations. I also compared the performance of RDD and DataFrame and studied how caching and partitioning help improve processing speed.

I used Spark UI to monitor the execution of jobs, stages, tasks, storage and executors.

## 2. Objectives

The main objectives of this project are:

- To understand Apache Spark and PySpark.
- To load a dataset into Spark.
- To create RDD and DataFrame.
- To perform different data transformation operations.
- To compare RDD and DataFrame performance.
- To apply caching and partitioning.
- To measure execution time.
- To monitor Spark jobs using Spark UI.
- To understand how Spark processes large datasets.

## 3. Dataset Used

**Dataset Name:** Online Retail Dataset

**Source:** UCI Machine Learning Repository

**Dataset Link:** https://archive.ics.uci.edu/dataset/352/online+retail

The dataset contains online shopping transaction information.

It includes the following columns:

- InvoiceNo
- StockCode
- Description
- Quantity
- InvoiceDate
- UnitPrice
- CustomerID
- Country

## 4. Technologies Used

- Python
- Apache Spark
- PySpark
- Google Colab
- Pandas
- Matplotlib
- GitHub

## 5. Tasks Performed

### Task 1: Dataset Setup and Spark Preparation

- Installed PySpark.
- Created a Spark Session.
- Loaded the Online Retail dataset.
- Checked dataset rows and columns.
- Checked the schema and data types.
- Converted DataFrame into RDD.

### Task 2: RDD and DataFrame Transformations

Performed the following operations:

- Filtering
- Mapping
- Grouping
- Joining
- Aggregation

These operations were performed using both RDD and DataFrame.

### Task 3: Performance Tuning

Applied different performance improvement techniques:

- **Caching:** Stored data in memory for reuse.
- **Partitioning:** Divided data into smaller parts.
- **Persistence:** Studied how Spark stores data for reuse.

Measured execution time to understand the effect of caching and partitioning.

### Task 4: Spark UI Monitoring

Used Spark UI to monitor Spark execution.

Checked the following details:

- Jobs
- Stages
- Tasks
- Shuffle operations
- Storage
- Executors

Also recorded execution information and saved logs.

### Task 5: Performance Comparison and Report

- Compared RDD and DataFrame execution time.
- Created performance comparison tables.
- Created graphs using Matplotlib.
- Prepared the written report.
- Organized project files for GitHub submission.

## 6. RDD vs DataFrame

| RDD | DataFrame |
|---|---|
| Stores data as records. | Stores data in rows and columns. |
| Requires more coding. | Easier to use. |
| Provides more control. | Provides automatic optimization. |
| Useful for custom processing. | Useful for structured data processing. |

## 7. Performance Results

Execution time was measured for RDD, DataFrame, caching and partitioning.

The actual execution times are recorded in the performance comparison CSV file and notebook. The results depend on the system resources and Spark configuration.

## 8. Project Folder Structure

```text
RDD_DataFrame_Benchmarking/
├── assignment.ipynb
├── screenshots/
│   ├── spark_jobs.png
│   ├── spark_stages.png
│   ├── spark_storage.png
│   └── spark_executors.png
├── graphs/
│   ├── rdd_dataframe_comparison.png
│   └── caching_comparison.png
├── performance_comparison.csv
├── country_sales_summary.csv
├── spark_execution_log.txt
├── report.docx
└── README.md
```

## 9. How to Run This Project

1. Open Google Colab.
2. Upload or open the project notebook.
3. Install PySpark.
4. Download the Online Retail dataset.
5. Run the notebook cells one by one.
6. Perform RDD and DataFrame transformations.
7. Apply caching and partitioning.
8. Check Spark UI and execution time.
9. Generate graphs and save the results.

## 10. Conclusion

This project helped me understand how Apache Spark processes large datasets using RDD and DataFrame.

I learned different transformation operations such as filtering, mapping, grouping, joining and aggregation. I also learned how caching and partitioning can help improve performance.

By using Spark UI, I understood how Spark executes jobs and uses system resources.

Overall, this project improved my practical knowledge of big data processing and Apache Spark.


# RDD-vs-Dataframe-Comparison
