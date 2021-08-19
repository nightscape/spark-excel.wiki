**Purpose**: Have extra column with original file path (or part of it) for each row

### Extra column with original file path
```python
from pyspark.sql.functions import input_file_name

df = spark.read.format("excel") \
   .option("header", True) \
   .option("inferSchema", True) \
   .load("src/test/resources/spreadsheets/ca_dataset/2019/*/*.xlsx") \
   .withColumn("file_name", input_file_name)
```

### Extract part of original file path with regular expression
```python
from pyspark.sql.functions import regexp_extract

df.select(regexp_extract('file_name', '.*/(.*)\.xlsx$', 1)) \
   .show()
```

### References
* [input_file_name](http://spark.apache.org/docs/latest/api/python/reference/api/pyspark.sql.functions.input_file_name.html)
* [regexp_extract](https://spark.apache.org/docs/latest/api/python/reference/api/pyspark.sql.functions.regexp_extract.html)
* Code/Unit-Test: TBD