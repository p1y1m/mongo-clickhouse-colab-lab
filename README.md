Author: Pedro Yáñez Meléndez

# Project with MongoDB style database and ClickHouse Playground

## General description

This project uses Google Colab to work with an in memory MongoDB style database and to run data analysis with pandas.  
It also connects to ClickHouse Playground to run example queries on public tables.

## Goals

- Understand the difference between a non relational MongoDB style database and a relational analytical database such as ClickHouse.  
- Generate sample data in an orders collection and analyze it with pandas.  
- Practice analytical SQL queries in ClickHouse Playground using public data.  
- Make clear the idea that operational data can be duplicated in an analytical engine for heavier queries.

## Technologies used

- Python in Google Colab.  
- mongomock to simulate MongoDB in memory.  
- pandas for data analysis.  
- matplotlib for charts.  
- clickhouse connect to access ClickHouse Playground.

## Code contents

- Creation of an in memory MongoDB style client.  
- Creation of the demo_events database and the orders collection.  
- Generation of around five thousand fake purchase orders with the fields user_id country amount ts.  
- Load of the documents into a pandas DataFrame.  
- Grouping by country and day to obtain total amount and number of orders.  
- Calculation of a seven day moving average by country.  
- Plot of the daily time series and the moving average for a selected country.  
- Connection to ClickHouse Playground and execution of example queries on public tables.

## How to run in Colab

- Open the file in Google Colab.  
- Run the cell that installs the dependencies with pip install mongomock clickhouse connect pandas matplotlib.  
- Run the remaining cells in order from the creation of the MongoDB style database to the charts and the ClickHouse Playground queries.

## Key concepts

- MongoDB stores data as JSON style documents with flexible structure.  
- ClickHouse stores data in columnar tables and is optimized for analytical queries on large data volumes.  
- Data can be copied from an operational MongoDB database into ClickHouse with a transformation and load process.  
- This duplication keeps the operational database light and uses ClickHouse for reports and intensive analysis.

## Possible future work

- Replace mongomock with a real MongoDB Atlas cluster.  
- Connect to a real ClickHouse cloud service.  
- Implement a simple ETL flow in Colab that reads from MongoDB transforms the data with pandas and loads it into ClickHouse.  
- Explore more advanced queries in ClickHouse such as window functions and outlier analysis.
