This Hive Serde is used to represent office documents, such as MS Excel, as rows in Hive Tables. These tables can then be joined with other tables containing other relevant information. It can be also used to convert Excel files in more memory and CPU efficient formats, such as Apache ORC or Apache Parquet. It is based on the [HadoopOffice library](https://github.com/ZuInnoTe/hadoopoffice/wiki) and thus supports all [its features](https://github.com/ZuInnoTe/hadoopoffice/wiki/Hadoop-File-Format), such as encryption, linked workbooks, digital signature, metadata, low footprint etc. It is available since version 1.1.0. The latest version of the Hive Serde is tested with Hive 2.x, but it should also work with Hive 1.x and Hive 3.x.

The following Hive Serde are available
* Excel
  * ExcelSerde: Represent old and new Excel files (.xls, .xlsx) as tables in Hive using Hive primitive datatypes (string, decimal, boolean, date, timestamp etc.). You can use it to read/write Excel data.
  * ExcelSpreadSheetCellDAOSerde: Represent cells of old and new Excel files (.xls, .xlsx) as tables. The table columns describe the attributes formattedValue, comment, formula, address, sheet name. Each row correspond to one cell in the Excel spreadsheet. You can easily filter by address, sheet name etc. 


# Build 
Note that the [[Hadoop File Format]] and Hive Serde [are available on Maven Central](http://search.maven.org/#search%7Cga%7C1%7Chadoopoffice) and you do not need to build and publish it to a local Maven anymore to use it. Furthermore, they are available from the [releases page](https://github.com/ZuInnoTe/hadoopoffice/releases).

Execute 
```
git clone https://github.com/ZuInnoTe/hadoopoffice.git hadoopoffice
```
You can build the application by changing to the directory hadoopoffice/hiveserde and using the following command:
```
../gradlew clean build
```
Optionally you can publish it locally if you modify it.
```
../gradlew publishToMavenLocal
````

# Deploy
After the build you will find the Serde in ./build/libs/hadoopoffice-hiveserde-1.2.1.jar
It is a so-called uber-jar containing most of the important dependencies, among others the hadoopoffice-fileformat. 
Alternatively you can download it from the [release page](https://github.com/ZuInnoTe/hadoopoffice/releases).

You need to put it into a local directory (e.g. /tmp/hadoopoffice-hiveserde-1.2.1.jar) together with the following dependencies described in this [file](https://github.com/ZuInnoTe/hadoopoffice/blob/master/hiveserde/src/main/resources/hive-deploy.sql).

Then you need to start Hive client or Beeline and use the command add jar to make them available to your users, see this [file](https://github.com/ZuInnoTe/hadoopoffice/blob/master/hiveserde/src/main/resources/hive-deploy.sql). Note the order in which you add them to Hive matters!

You can configure them alternatively using the [option hive.aux.jars.path](https://cwiki.apache.org/confluence/display/Hive/AdminManual+Configuration). In this way they are automatically added during startup.
# Options

You can define the following options for the HiveSerde:
* [All options](https://github.com/ZuInnoTe/hadoopoffice/wiki/Hadoop-File-Format) of the HadoopOffice library (particularly relevant for Hive users are also how dates, date/times and decimal are interpreted as well as the low footprint mode) 
* "office.hive.write.defaultSheetName". Default sheetname to which to write data. Default: "Sheet1".

See the following usage sections on how options are defined.

# Usage

* [[Query and Write Excel documents using SQL in Apache Hive]]
