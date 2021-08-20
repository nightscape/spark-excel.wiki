**Purpose**: Setup spark-excel for given environments

# Dependencies

Spark Excel, as of August 2021, beside the bundled jars, need following dependencies
* spark-excel_2.12-0.13.7+63-744368f8-SNAPSHOT.jar (self build with `sbt assembly`, for example)
* [poi-ooxm](https://mvnrepository.com/artifact/org.apache.poi/poi-ooxml/4.1.2) (already bundled with spark-excel.jars)
* [poi-ooxml-schemas](https://mvnrepository.com/artifact/org.apache.poi/poi-ooxml-schemas/4.1.2)
* [xmlbeans](https://mvnrepository.com/artifact/org.apache.xmlbeans/xmlbeans/3.1.0)
* [commons-collections4](https://mvnrepository.com/artifact/org.apache.commons/commons-collections4/4.4)

# Method A: Put into $SPARK_HOME/jars
Put a copy of spark-excel and its dependencies jar files into $SPARK_HOME/jars folder. If this is a cluster setup, make sure spark driver and all executor nodes have their $SPARK_HOME/jars get updated as well.

Restart spark/spark-cluster to make these jars file available.

# Method B: Cannot put spark-excel into $SPARK_HOME/jars

For pyspark's bundled spark distribution or with existing SPARK_HOME that cannot add additional jar files. In this case, please make sure sparks-excel and its dependencies jar files are ready. Then pass these jars file to spark session builder as following:

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import input_file_name

SPARK_EXCEL_LIBS="/path/to/spark-excel/jars" # Update this please

DEPENDENCIES_JARS = [
    f"{SPARK_EXCEL_LIBS}/spark-excel_2.12-0.13.7+63-744368f8-SNAPSHOT.jar",
    f"{SPARK_EXCEL_LIBS}/poi-ooxml-schemas-4.1.2.jar",
    f"{SPARK_EXCEL_LIBS}/commons-collections4-4.4.jar",
    f"{SPARK_EXCEL_LIBS}/xmlbeans-3.1.0.jar"
]

spark = SparkSession \
    .builder \
    .appName("Python Spark SQL basic example") \
    .config("spark.jars", ",".join(jars)) \
    .getOrCreate()
```
Restart Jupyter python kernel and rerun SparkSession.builder paragraph to make sure spark session can access given jar files.

# References:
* [Spark Session Configurations](https://spark.apache.org/docs/latest/configuration.html)
* [poi-ooxm](https://mvnrepository.com/artifact/org.apache.poi/poi-ooxml/4.1.2) (already bundled with spark-excel.jars)
* [poi-ooxml-schemas](https://mvnrepository.com/artifact/org.apache.poi/poi-ooxml-schemas/4.1.2)
* [xmlbeans](https://mvnrepository.com/artifact/org.apache.xmlbeans/xmlbeans/3.1.0)
* [commons-collections4](https://mvnrepository.com/artifact/org.apache.commons/commons-collections4/4.4)
