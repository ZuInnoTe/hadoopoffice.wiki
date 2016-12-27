Basically this Hadoop file format is suitable for reading and writing row data from/to Office documents, such as MS Excel or ODF Spreadsheet, from files in HDFS. They can be used by any MapReduce/Tez/Spark application to process them. Currently the following formats are supported:
* MS Excel. This module is based on [Apache POI](https://poi.apache.org/) for parsing Excel documents. It  provides the following formats:
  * ExcelFileInputFormat: Deserializes rows containing cells into the [SpreadSheetCellDAO](https://github.com/ZuInnoTe/hadoopoffice/blob/master/fileformat/src/main/java/org/zuinnote/hadoop/office/format/common/dao/SpreadSheetCellDAO.java) object of MS Excel (.xls,.xlsx) . Null values for cell means that the cell does not have content. Each sheet will be processed one after the other. 


Please note that Office documents are generally not splitable due to their structure. Usually this is not problem, because Office documents are rather small (< HDFS blocksize). However, due to their size another problem arises if you have many small files: The namenode has to process a lot of requests. Hence, it is recommended to [[Improve performance for processing a lot of small Office files with Hadoop Archives (HAR)]].
# Build 

Execute:

git clone https://github.com/ZuInnoTe/hadoopoffice.git hadoopoffice

You can build the application by changing to the directory hadoopoffice/fileformat and using the following command:

gradle clean build publishToMavenLocal

# Use
* [[Convert the rows in an Excel document to CSV]]


# Configure
The following configuration options for reading exist:
* "io.file.buffer.size": Size of io Buffer. Defaults to 64K
* "hadoopoffice.read.mimeType" mime type of the office document. Default: "" (hadoopoffice tries to autodetect it). Alternatively:
  * "application/vnd.ms-excel" (.xls)
  * "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet" (.xlsx)
* "hadoopoffice.read.sheets". A ":" separated list of sheets to be processed. Default "", which means all sheets in a workbook are processed
* "hadoopoffice.read.locale.bcp47". Locale (in [BCP47](https://tools.ietf.org/html/bcp47) format) of the document to be used for evaluating fields (e.g. numeric or date fields). Default "", which means that the system locale is used.
* "hadoopoffice.read.linkedworkbooks". True if linked workbooks should be read. False if not. Note: linked workbooks must be in the same folder as the main document. Default: false
* "hadoopoffice.read.ignoremissinglinkedworkbooks". True if missing linked workbooks should be ignored. Values are read from the cache of the main document, if exists. False if missing linked workbooks should not be ignored. Default: false

The following configuration options for writing exist:
* hadoopoffice.write.mimeType: mime type of the document.
  * "application/vnd.ms-excel" (.xls)
  * Default: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet" (.xlsx). Note you cannot write spreadsheets with linked workbooks in this Excel format at the moment due to a bug in Apache POI. All other options work perfectly fine.
* "hadoopoffice.write.locale.bcp47": Locale (in [BCP47](https://tools.ietf.org/html/bcp47) format) of the document to be used for evaluating fields (e.g. numeric or date fields). Default "", which means that the system locale is used.
* "hadoopoffice.write.linkedworkbooks": a []: separated list of existing linked workbooks. Example: [hdfs:///home/user/excel/linkedworkbook1.xls]:[hdfs:///home/user/excel/linkedworkbook2.xls]. Note: these workbooks are loaded during writing the current workbook. This means you may need a lot of memory on the node writing the file. Furthermore, you can only specify files and NOT directories. 
* "hadoopoffice.write.ignoremissinglinkedworkbooks": if you have specified linked workbooks then they are not read during writing. This implies also that the written document does NOT have a cached value. Value is ignored if you did not specify linked workbooks. Default: false. 
* "hadoopoffice.write.comment.author": Default author for comments
* "hadoopoffice.write.comment.width": Default comment width (in columns)
* "hadoopoffice.write.comment.height": Default comment height (in rows)


Additionally, you may use Hadoop Compression during writing of office documents. 
* "mapreduce.output.fileoutputformat.compress": Enable compression. True if yes, False if not. Default depends on your Hadoop system configuration
* "mapreduce.output.fileoutputformat.compress.codec": Compression codec class. Default depends on your Hadoop system configuration. 
During reading it is automatically detected if files are compressed.