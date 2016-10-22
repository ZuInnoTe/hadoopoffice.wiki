Basically this Hadoop file format is suitable for reading and writing row data from/to Office documents, such as MS Excel or ODF Spreadsheet, from files in HDFS. They can be used by any MapReduce/Tez/Spark application to process them. Currently the following formats are supported:
* MS Excel. This module is based on [Apache POI](https://poi.apache.org/) for parsing Excel documents. It  provides the following formats:
  * ExcelFileInputFormat: Deserializes rows containing cells into the [SpreadSheetCellDAO](https://github.com/ZuInnoTe/hadoopoffice/blob/master/fileformat/src/main/java/org/zuinnote/hadoop/office/format/dao/SpreadSheetCellDAO.java) object of MS Excel (*.xls,*.xlsx) . Null values for cell means that the cell does not have content. Each sheet will be processed one after the other. 


Please note that Office documents are generally not splitable due to their structure. Usually this is not problem, because Office documents are rather small (< HDFS blocksize). However, due to their size another problem arises if you have many small files: The namenode has to process a lot of requests. Hence, it is recommended to [[Improve performance for processing a lot of small Office files with Hadoop Archives (HAR)]].
# Build 

Execute:

git clone https://github.com/ZuInnoTe/hadoopoffice.git hadoopoffice

You can build the application by changing to the directory hadoopoffice/fileformat and using the following command:

gradle clean build publishToMavenLocal

# Use
* [[Convert the rows in an Excel document to CSV]]


# Configure
The following configuration options exist:
* "io.file.buffer.size": Size of io Buffer. Defaults to 64K
* "hadoopoffice.sheets". A ":" separated list of sheets to be processed. Default "", which means all sheets in a workbook are processed
* "hadoopoffice.locale.bcp47". Locale (in [BCP47](https://tools.ietf.org/html/bcp47) format) of the document to be used for evaluating fields (e.g. numeric or date fields). Default "", which means that the system locale is used.
