This Hive Serde is used to represent office documents, such as MS Excel, as rows in Hive Tables. These tables can then be joined with other tables containing other relevant information. It can be also used to convert Excel files in more memory and CPU efficient formats, such as Apache ORC or Apache Parquet. It is based on the [HadoopOffice library](https://github.com/ZuInnoTe/hadoopoffice/wiki) and thus supports all [its features](https://github.com/ZuInnoTe/hadoopoffice/wiki/Hadoop-File-Format), such as encryption, linked workbooks, digital signature, metadata, low footprint etc. It is available since version 1.1.0.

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
After the build you will find the Serde in ./build/libs/hadoopoffice-hiveserde-1.1.1.jar
It is assumed that you have build hadoopoffice-fileformat-1.1.1.jar 
Alternatively you can download both from the [release page](https://github.com/ZuInnoTe/hadoopoffice/releases).

You need to put it into a local directory (e.g. /tmp/hadoopoffice-hiveserde-1.1.1.jar) together with the following dependencies described in this [file](https://github.com/ZuInnoTe/hadoopoffice/blob/master/hiveserde/src/main/resources/hive-deploy.sql).

Then you need to start Hive and use the command add jar to make them available to your users, see this [file](https://github.com/ZuInnoTe/hadoopoffice/blob/master/hiveserde/src/main/resources/hive-deploy.sql). Note the order in which you add them to Hive matters!

You can configure them alternatively using the [option hive.aux.jars.path](https://cwiki.apache.org/confluence/display/Hive/AdminManual+Configuration). In this way they are automatically added during startup.
# Options

You can define the following options for the HiveSerde:
* [All options](https://github.com/ZuInnoTe/hadoopoffice/wiki/Hadoop-File-Format) of the HadoopOffice library 
* "office.hive.dateFormat" describes the date format to interpret dates using the [BCP47 notation](https://tools.ietf.org/html/bcp47). Note that even in non-US Excel versions Excel stores them most of the times internally in US format. Leave it empty for using the systems locale. Default: "US".
* "office.hive.datePattern" (as of 1.2.0) - overrides "office.hive.dateFormat" - describes a date pattern according to the pattern in [SimpleDateFormat](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html) - you can define any pattern that dates have
* "office.hive.dateTimeLocale" (as of 1.2.0) describes the date/time format to interpret dates using the [BCP47 notation](https://tools.ietf.org/html/bcp47). Leave it empty for using the systems locale. Default: "US".
* "office.hive.dateTimePattern" (as of 1.2.0) - overrides "office.hive.dateTimeFormat" - describes a date/time pattern according to the pattern in [SimpleDateFormat](https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html) - you can define any pattern that date/time have. Defaults to [java.sql.Timestamp](https://docs.oracle.com/javase/8/docs/api/java/sql/Timestamp.html), if not specified
* "office.hive.decimalFormat" describes the decimal format to interpret decimal numbers using the [BCP47 notation](https://tools.ietf.org/html/bcp47). Leave it empty for using the systems locale. Default: "".
* "office.hive.write.header". Writes the column names of the Hive table as the first row of an Excel. Default: false
* "office.hive.write.defaultSheetName". Default sheetname to which to write data. Default: "Sheet1".

See the following usage sections on how options are defined.

# Usage

* [[Query and Write Excel documents using SQL in Apache Hive]]
