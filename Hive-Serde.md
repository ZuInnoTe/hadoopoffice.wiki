This Hive Serde will be used to represent office documents, such as MS Excel, as rows in Hive Tables. These tables can then be joined with other tables containing other relevant information. It can be also used to convert Excel files in more memory and CPU efficient formats, such as Apache ORC or Apache Parquet. It is based on the [HadoopOffice library](https://github.com/ZuInnoTe/hadoopoffice/wiki) and thus supports all [its features](https://github.com/ZuInnoTe/hadoopoffice/wiki/Hadoop-File-Format), such as encryption, linked workbooks, digital signature, metadata, low footprint etc. It is available since version 1.1.0.

The following Hive Serde is available
* Excel
  * ExcelSerde: Represent old and new Excel files (.xls, .xlsx) as tables in Hive. You can use it to read/write Excel data.


# Build 
Note that the [[Hadoop File Format]] and Hive Serde [are available on Maven Central](http://search.maven.org/#search%7Cga%7C1%7Chadoopoffice) and you do not need to build and publish it to a local Maven anymore to use it. Furthermore, they are available from the [releases page](https://github.com/ZuInnoTe/hadoopoffice/releases).

Execute 

git clone https://github.com/ZuInnoTe/hadoopoffice.git hadoopoffice

You can build the application by changing to the directory hadoopoffice/hiveserde and using the following command:

../gradlew clean build

Optionally you can publish it locally if you modify it.
../gradlew publishToMavenLocal

# Deploy
After the build you will find the Serde in ./build/libs/hadoopoffice-hiveserde-1.1.0.jar
It is assumed that you have build hadoopoffice-fileformat-1.1.0.jar 
Alternatively you can download both from the [release page](https://github.com/ZuInnoTe/hadoopoffice/releases).

You need to put it into a local directory (e.g. /tmp/hadoopoffice-hiveserde-1.1.0.jar) together with the following dependencies described in this [file](https://github.com/ZuInnoTe/hadoopoffice/blob/master/hiveserde/src/main/resources/hive-deploy.sql).

Then you need to start Hive and use the command add jar to make them available to your users, see this [file](https://github.com/ZuInnoTe/hadoopoffice/blob/master/hiveserde/src/main/resources/hive-deploy.sql)
# Options

You can define the following options for the HiveSerde:
* [All options](https://github.com/ZuInnoTe/hadoopoffice/wiki/Hadoop-File-Format) of the HadoopOffice library 
* "office.hive.dateFormat" describes the date format to interpret dates using the [BCP47 notation](https://tools.ietf.org/html/bcp47). Note that even in non-US Excel versions Excel stores them most of the times internally in US format. Leave it empty for using the systems locale. Default: "US".
* "office.hive.decimalFormat" describes the decimal format to interpret decimal numbers using the [BCP47 notation](https://tools.ietf.org/html/bcp47). Leave it empty for using the systems locale. Default: "".
* "office.hive.write.header". Writes the column names of the Hive table as the first row of an Excel. Default: false
* "office.hive.write.defaultSheetName". Default sheetname to which to write data. Default: "Sheet1".

See the following sections on how options are defined.

# Usage

You can create any database in Hive:
```
create database excel;
```
You can then create a table containing Excel data as follows:

```
use excel;
```

Afterwards you need to define a schema of your Excelfile (note only primitive datatypes, such as boolean, int, byte, string, decimal, float, date etc. are supported). The schema describes the datatypes used in each cell of the Excel file. For instance, the create external table statement for [this file](https://github.com/ZuInnoTe/hadoopoffice/blob/master/hiveserde/src/test/resources/testdata/testsimple.xlsx?raw=true) would be the following if the file is stored in '/user/office/files':

```
create external table ExcelTable ROW FORMAT SERDE 'org.zuinnote.hadoop.excel.hive.serde.ExcelSerde' STORED AS INPUTFORMAT 'org.zuinnote.hadoop.office.format.mapred.ExcelFileInputFormat' OUTPUTFORMAT 'org.zuinnote.hadoop.office.format.mapred.ExcelRowFileOutputFormat' LOCATION '/user/office/files' TBLPROPERTIES("office.hive.decimalFormat"="DE","skip.header.line.count"="1", "hadoopoffice.read.locale.bcp47"="DE","hadoopoffice.write.locale.bcp47"="DE");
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
create external table ExcelOut ROW FORMAT SERDE 'org.zuinnote.hadoop.excel.hive.serde.ExcelSerde' STORED AS INPUTFORMAT 'org.zuinnote.hadoop.office.format.mapred.ExcelFileInputFormat' OUTPUTFORMAT 'org.zuinnote.hadoop.office.format.mapred.ExcelRowFileOutputFormat' LOCATION '/user/office/files' TBLPROPERTIES("office.hive.write.defaultSheetName"="FirstSheet","office.hive.write.header"="true", "hadoopoffice.write.mimeType"="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", "hadoopoffice.read.locale.bcp47"="DE","hadoopoffice.write.locale.bcp47"="DE")
AS 
select * from sourcetable;
```

In this example the source data is coming from sourcetable and the first row contains the header names in Hive.

You can find [more examples](https://github.com/ZuInnoTe/hadoopoffice/blob/master/examples/hive-excel/hive-excel.sql) in the example folder.