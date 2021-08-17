| Options|Default|Reading|Writing|Description|
| ----------- | ----------- | ----------- | ----------- | ----------- |
|columnNameOfCorruptRecord|None|Support||Name for column of corrupted records|
|columnNameOfRowNumber|None|Support||Additional column for excel row number|
|dataAddress|A1|Support|Support|Data address, default to everything|
|dateFormat||Support||String dateFormat|
|enforceSchema|False|Support||Forcibly apply the specified or inferred schema to data files. If the option is enabled, headers of Excel files will be ignored.|
|excerptSize|None (all)|Support||excerptSize|
|fileExtension|xlsx|Support|Support|Output excel file extension, default to xlsx|
|header|Yes|Support|Support|Have header line when reading and writing|
|ignoreAfterHeader|None (0)|Support||Number of rows to ignore after header. Only in reading|
|ignoreLeadingWhiteSpace|False|Support||ignoreLeadingWhiteSpace|
|ignoreTrailingWhiteSpace|False|Support||ignoreTrailingWhiteSpace|
|inferSchema|False|Support||inferSchema|
|keepUndefinedRows|False|Support||If true, keep undefined Excel rows|
|locale|US|Support|Support|Locale = A language tag in IETF BCP 47 format|
|nanValue|NaN|Support||nanValue|
|negativeInf|Inf|Support||negativeInf|
|nullValue|(empty)|Support||nullValue|
|parseMode|permissive|Support||Parsing mode, how to handle corrupted record. Default to permissive|
|positiveInf|Inf|Support||positiveInf|
|samplingRatio|1.0 (all)|Support||Defines fraction of file used for schema inferring. For default and invalid values, 1.0 will be used|
|timestampFormat||Support||Format to parse timestamp from text cell|
|useNullForErrorCells|Yes|Support||Use null value for error cells|
|usePlainNumberFormat|False|Support||If true, format the cells without rounding and scientific notations|
|workbookPassword|(empty)|Support|Support|Workbook password, optional|
|zoneId|(empty)|Support|||