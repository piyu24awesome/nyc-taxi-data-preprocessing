# NYC Taxi Data Preprocessing- csv file
# demo processing of csv files
## Project Overview

This project demonstrates memory-efficient data ingestion and preprocessing of a large NYC taxi dataset using Python and Pandas.

The dataset is streamed directly from a remote cloud storage URL and processed in chunks of 100,000 records.

## Dataset

- Domain: NYC Taxi Trips
- Records processed so far: Approximately 1 million
- File format: GZIP-compressed, tab-separated data
- Data source: AWS S3

Dataset URL:
https://datasets-documentation.s3.eu-west-3.amazonaws.com/nyc-taxi/trips_0.gz

## Technologies Used

- Python
- Pandas
- Requests
- Gzip
- CSV

## Implemented Features

### 1. Data Ingestion

- Remote data retrieval using HTTP GET
- Streaming compressed data
- On-the-fly GZIP decompression
- Chunk-based processing of 100,000 records
- Handling malformed records

### 2. Data Cleansing

- Missing-value handling for selected numerical attributes
- Date and timestamp parsing
- Identification of invalid pickup coordinates
- Replacement of out-of-range pickup coordinates with missing values

### 3. Memory Optimisation

- Integer downcasting to int8
- Floating-point downcasting to float32
- Conversion of low-cardinality attributes to categorical data types

### 4. Basic Data Exploration

- Column inspection
- Data type inspection
- Data preview
- Processed record count

## Future Enhancements

- Memory usage comparison before and after optimisation
- Detailed exploratory data analysis
- Data visualisation
- Statistical analysis
- Outlier detection
- Storage of processed data in Parquet format

## Project Status

Work in progress.

This project is part of my practical learning journey in AI and Big Data.

## Author

Priya Pai
