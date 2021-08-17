**Purpose**: Load multiple excel files into single data frame

### Dataset
Spark Excel supports loading multiple excel files with glob pattern as well as Key=Value structured folder. For example, in test's resource folder, we have and example ca_dataset:
```bash
src/test/resources/spreadsheets/ca_dataset/
└── 2019
    ├── Quarter=1
    │   └── ca_03.xlsx
    ├── Quarter=2
    │   ├── ca_04.xlsx
    │   ├── ca_05.xlsx
    │   └── ca_06.xlsx
    ├── Quarter=3
    │   ├── ca_07.xlsx
    │   ├── ca_08.xlsx
    │   └── ca_09.xlsx
    └── Quarter=4
        ├── ca_10.xlsx
        ├── ca_11.xlsx
        └── ca_12.xlsx

5 directories, 10 files
```

### With Glob Pattern
This dataset can be loaded with glob pattern
```python
df = spark.read.format("excel") \
   .option("header", True) \
   .option("inferSchema", True) \
   .load("src/test/resources/spreadsheets/ca_dataset/2019/*/*.xlsx")
```

With glob pattern, we can load subset of data by using a matching pattern
```python
df = spark.read.format("excel") \
   .option("header", True) \
   .option("inferSchema", True) \
   .load("src/test/resources/spreadsheets/ca_dataset/2019/Quarter=4/*.xlsx")
```

### Key=Value Folder Structure
Or, relies on known structure of Key=Value
```python
df = spark.read.format("excel") \
   .option("header", True) \
   .option("inferSchema", True) \
   .load("src/test/resources/spreadsheets/ca_dataset/2019")
```