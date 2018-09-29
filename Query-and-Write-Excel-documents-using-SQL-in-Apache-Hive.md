# Prerequisite

You have deployed the [[Hive Serde]].

Optionally you can put the file [testsimple.xlsx](https://github.com/ZuInnoTe/hadoopoffice/blob/master/hiveserde/src/test/resources/testdata/testsimple.xlsx?raw=true) on HDFS in the folder /user/office/files.
However, you can try it out with any of your files by adapting the commands below.

# Usage
You can create any database in Hive:
```
create database excel;
```
You can then create a table containing Excel data as follows:

```
use excel;
```

Afterwards you need to define a schema of your Excelfile (note only primitive datatypes, such as boolean, int, byte, string, decimal, float, date etc. are supported). See also [[Hive Serde]] to configure detection of date, times, decimal etc. formats. The schema describes the datatypes used in each cell of the Excel file. For instance, the create external table statement for [this file](https://github.com/ZuInnoTe/hadoopoffice/blob/master/hiveserde/src/test/resources/testdata/testsimple.xlsx?raw=true) would be the following if the file is stored in '/user/office/files':

```
create external table ExcelTable(decimalsc1 decimal(3,2), booleancolumn boolean, datecolumn date, stringcolumn string, decimalp8sc3 decimal(8,3), bytecolumn tinyint, shortcolumn smallint, intcolumn int, longcolumn bigint) ROW FORMAT SERDE 'org.zuinnote.hadoop.excel.hive.serde.ExcelSerde' STORED AS INPUTFORMAT 'org.zuinnote.hadoop.office.format.mapred.ExcelFileInputFormat' OUTPUTFORMAT 'org.zuinnote.hadoop.excel.hive.outputformat.HiveExcelRowFileOutputFormat' LOCATION '/user/office/files' TBLPROPERTIES("hadoopoffice.read.simple.decimalFormat"="DE","hadoopoffice.read.header.read"="true", "hadoopoffice.read.locale.bcp47"="DE","hadoopoffice.write.locale.bcp47"="DE");
```
As you can see options are defined in the TBLPROPERTIES

You can then execute some commands on the table:

Show the schema:
```
describe ExcelTable;
```

Get number of rows
```
select count(*) from ExcelTable;
```

Display the first 10 rows
```
select * from ExcelTable LIMIT 10;
```

You can create a new Excel file by using [CTAS](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+DDL#LanguageManualDDL-CreateTableAsSelect(CTAS)):
```
create  table ExcelOut ROW FORMAT SERDE 'org.zuinnote.hadoop.excel.hive.serde.ExcelSerde' STORED AS INPUTFORMAT 'org.zuinnote.hadoop.office.format.mapred.ExcelFileInputFormat' OUTPUTFORMAT 'org.zuinnote.hadoop.excel.hive.outputformat.HiveExcelRowFileOutputFormat' LOCATION '/user/office/output' TBLPROPERTIES("office.hive.write.defaultSheetName"="FirstSheet","hadoopoffice.read.header.read"="true","hadoopoffice.write.header.write"="true", "hadoopoffice.write.mimeType"="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", "hadoopoffice.read.simple.decimalFormat"="DE","hadoopoffice.write.simple.decimalFormat"="DE","hadoopoffice.read.locale.bcp47"="DE","hadoopoffice.write.locale.bcp47"="DE")
AS 
select * from ExcelTable;
```

In this example the source data is coming from ExcelTable (defined above) and the first row contains the header names in Hive. Note that we explicitly specify the decimalFormat to be German (DE), because this is the case for the source table.

You can find [more examples](https://github.com/ZuInnoTe/hadoopoffice/blob/master/examples/hive-excel/hive-excel.sql) in the example folder.