# Hive
## Create table from .csv-file to be used in Impala.

Our csv file had the format: `int,int,int,"string with possible commas","string with possible commas","string"`.

To parse this to a table we used hive and the following query:
`CREATE TABLE temp (....) ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.OpenCSVSerde' LOCATION '...';`
Impala does not support this serde so we need to reformat it.
`CREATE TABLE name STORED AS PARQUET AS SELECT * FROM temp; DROP TABLE temp;`

In the file we had some ints, but hive creates string of every column, we need to have some columns as ints so we recast them using this command:
`CREATE TABLE name_2 AS SELECT cast(name.id AS int) AS id, ........ FROM name;
DROP TABLE name;`