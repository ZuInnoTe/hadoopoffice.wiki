Welcome to the hadoopoffice wiki!

hadoopoffice is a library for processing Office documents, such as ODF Spreadsheet, MS Excel Spreadsheet, DBase etc.,  on Hadoop and ecosystem components (e.g. Spark/Hive). The data in the documents can be combined with any data you have on Hadoop.

It is currently in development and no official version has been released.

It will contain the following components:

* [[Hadoop File Format]] to enable any MapReduce/Tez/Spark application to rows containing data from Office documents from files in HDFS.  This format supports the original mapreduce api (mapred.\*) and the alternative mapreduce api (mapreduce.\*)
* Hive Serde for making rows containing data from Office documents available in Hive to be queried using SQL
* Hive UDF for providing additional metadata, such as comments, in Office documents in Hive
* [Spark Datasource](https://github.com/ZuInnoTe/spark-hadoopoffice-ds/) to use the HadoopOffice library via the Spark DataSource API

Supported formats:
* MS Excel (*.xls, *.xlsx) based on parsers of [Apache POI](https://poi.apache.org/)

How-To Guides:
* MapReduce: [[Convert the rows in an Excel document to CSV]]
* MapReduce: [[Convert rows in CSV to an Excel document]]
* Spark: [[Read Excel document using Spark 1.x]]
* Spark2 Datasource: [[Read an Excel document using the Spark2 datasource API]]
* Spark2 Datasource: [[Write an Excel document using the Spark2 datasource API]]
* [[Improve performance for processing a lot of small Office files with Hadoop Archives (HAR)]]

Find here the status from the continuous integration (CI) platform:

* https://travis-ci.org/ZuInnoTe/hadoopoffice/

Find here the status from the static code analyzer platform:
* Sonarqube: https://sonarqube.com/dashboard?id=ZuInnoTe%3Ahadoopoffice
* Codacy (includes also Scala): https://www.codacy.com/app/jornfranke/hadoopoffice

Find [here the latest test results](https://zuinnote.github.io/hadoopoffice/tests/fileformat/tests-latest/tests/test).

Find [here the latest Javadocs](https://zuinnote.github.io/hadoopoffice/javadoc/fileformat/javadoc-latest/javadoc/).

Find here the [OpenHub report](https://www.openhub.net/p/hadoopoffice).

Find here some [[release notes]].

[![Build Status](https://travis-ci.org/ZuInnoTe/hadoopoffice.svg?branch=master)](https://travis-ci.org/ZuInnoTe/hadoopoffice)
[![Codacy Badge](https://api.codacy.com/project/badge/Grade/956c3992d8174d0ab9e920262c69cfed)](https://www.codacy.com/app/jornfranke/hadoopoffice?utm_source=github.com&utm_medium=referral&utm_content=ZuInnoTe/hadoopoffice&utm_campaign=badger)

Join us on [Gitter.im](https://gitter.im/zuinnote/hadoopoffice)