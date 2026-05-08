# Analyze Data with Apache Spark in Microsoft Fabric

This project demonstrates how raw CSV order data can be processed and analyzed using Apache Spark in Microsoft Fabric. 

The workflow includes:
- Loading raw CSV data into a Lakehouse
- Cleaning and structuring the data using PySpark
- Performing data exploration and aggregation
- Transforming and saving the data as parquet
- Querying the data using SQL
- Visualizing insights using Seaborn

## Technologies Used

Microsoft Fabric

Apache Spark

PySpark

Spark SQL

Parquet

Seaborn

## Project Structure

```
├── README.md
├── notebooks
│   └── spark_analysis.ipynb
└── images
    ├── lakehouse.png
    ├── raw_csv.png
    ├── dataframe_load.png
    ├── schema_definition.png
    ├── filtering_data.png
    ├── agregating_Data.png
    ├── yearly_sales.png
    ├── transformed_data.png
    ├── parquet_data.png
    ├── queried_transformed_data.png
    ├── partitioned_parquet_data.png
    ├── new_table.png
    ├──sql_revenue_output.png
    └── seaborn_chart.png
```

## Architecture

→ Raw CSV Files  
→ Lakehouse Storage  
→ Spark Notebook (PySpark Processing)  
→ Transformed Parquet Data  
→ SQL Analysis  
→ Visualization with Seaborn


## 1. Setting up the workspace
Creating a workspace, a lakehouse, and importing a folder containing raw CSV files.

![Fabric screenshot](Images/lakehouse.png)

## 2. Note
The CSV files contain raw order data without predefined column names or structure.

![Raw CSV preview](Images/raw_csv.png)

## 3. Creating a notebook
A Spark notebook was created to process the raw CSV files.  
The files were loaded into a DataFrame so they could be cleaned and structured.

![Structured dataframe 1](images/dataframe_load.png)

## 4. Renaming the columns 
A schema was defined using SQL types to assign names and data types to each column.  
The DataFrame was recreated using this schema, and a wildcard path was used to load all CSV files from the orders folder.

![Structured dataframe 2](images/schema_definition.png)

## 5. Exploring the data - filtering 

A new DataFrame was created to analyze customer and email columns.  
`count` and `distinct` were used to identify duplicate records and summarize the dataset.

![Customer filtering](images/filtering_data.png)

## 6. Exploring the data - Aggregating data

The results show the sum of order quantities grouped by product. The groupBy method groups the rows by Item, and the subsequent sum aggregate function is applied to the remaining numeric columns - in this case, Quantity.

![Sales aggregation](images/agregating_Data.png)

## 7. Exploring the data - Creating a new data frame to view yearly sales
A new DataFrame was created to calculate the number of sales per year.  
The `OrderDate` column is used to extract the year, after which the data is grouped and counted to determine how many sales occurred in each year.

![Yearly sales](images/yearly_sales.png)

## 8. Transforming the data with spark

A new DataFrame is created from the original order data with the following transformations:
Year and Month columns added, based on the OrderDate column.
FirstName and LastName columns added, based on the CustomerName column.
The columns are filtered and reordered, and the CustomerName column removed.

![Transformed data](images/transformed_data.png)

## 9. Saving transformed data

After transforming the data, I saved it as parquet in its own folder in the files folder.

![Data saved as parquet](images/parquet_data.png)

Then I created another data frame calling the transformed data to view and confirm everything is working.

![Queryied transformed data](images/queried_transformed_data.png)
## 10. Save data in partitioned files

In a new cell I partitioned the data and saved it in its own folder. Then created a new data frame referencing the partition data and viewed it to check everything is working.

![Partitioned parquet data](images/partitioned_parquet_data.png)


## 11. Work with tables and SQL

In this section I created and saved a new table.

Loaded it into a data frame and displayed it to check everything was working.

![New table output](images/new_table.png)

Using SQL magic, the data was grouped by year and aggregated to obtain the gross revenue.

![SQL revenue query](images/sql_revenue_output.png)

## 12. Analyzing the data using Seaborn library

While matplotlib enables many chart types, it can require more complex code to achieve good results.  
For this reason, Seaborn was used to simplify the visualization.

The chart shows the revenue distribution by year.

![Revenue visualization](images/seaborn_chart.png)

## Conclusion

This project demonstrates how Microsoft Fabric and Apache Spark can be used to process and analyze raw data. 

Key steps included:
- Structuring raw CSV files using PySpark
- Exploring and aggregating the dataset
- Transforming and saving the data in parquet format
- Partitioning the dataset for improved performance
- Querying the data using SQL
- Visualizing results using Python libraries

The full implementation can be explored in the notebook included in this repository.

