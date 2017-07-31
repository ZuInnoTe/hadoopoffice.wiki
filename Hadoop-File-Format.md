Basically this Hadoop file format is suitable for reading and writing row data from/to Office documents, such as MS Excel or ODF Spreadsheet, from files in HDFS. They can be used by any MapReduce/Tez/Spark application to process them. Currently the following formats are supported:
* MS Excel. This module is based on [Apache POI](https://poi.apache.org/) for parsing Excel documents. It  provides the following formats:
  * ExcelFileInputFormat: Deserializes rows containing cells into the [SpreadSheetCellDAO](https://github.com/ZuInnoTe/hadoopoffice/blob/master/fileformat/src/main/java/org/zuinnote/hadoop/office/format/common/dao/SpreadSheetCellDAO.java) object of MS Excel (.xls,.xlsx) . Null values for cell means that the cell does not have content. Each sheet will be processed one after the other.
  * ExcelFileOutputFormat: Serializes [SpreadSheetCellDAO](https://github.com/ZuInnoTe/hadoopoffice/blob/master/fileformat/src/main/java/org/zuinnote/hadoop/office/format/common/dao/SpreadSheetCellDAO.java) objects into Excel files (.xls,.xlsx). 


Please note that Office documents are generally not splitable due to their structure. Usually this is not problem, because Office documents are rather small (< HDFS blocksize). However, due to their size another problem arises if you have many small files: The namenode has to process a lot of requests. Hence, it is recommended to [[Improve performance for processing a lot of small Office files with Hadoop Archives (HAR)]].
# Build 

Execute:

git clone https://github.com/ZuInnoTe/hadoopoffice.git hadoopoffice

You can build the application by changing to the directory hadoopoffice/fileformat and using the following command:

../gradlew clean build publishToMavenLocal

# Use
* [[Convert the rows in an Excel document to CSV]]
* [[Convert rows in CSV to an Excel document]]


# Configure
## Reading
The following configuration options for reading exist.
### General
* "io.file.buffer.size": Size of io Buffer. Defaults to 64K
* "hadoopoffice.read.mimeType" mime type of the office document. Default: "" (hadoopoffice tries to autodetect it). Alternatively:
  * "application/vnd.ms-excel" (.xls)
  * "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet" (.xlsx)
* "hadoopoffice.read.sheets". A ":" separated list of sheets to be processed. Default "", which means all sheets in a workbook are processed
* "hadoopoffice.read.locale.bcp47". Locale (in [BCP47](https://tools.ietf.org/html/bcp47) format) of the document to be used for evaluating fields (e.g. numeric or date fields). Default "", which means that the system locale is used.
* "hadoopoffice.read.linkedworkbooks". True if linked workbooks should be read. False if not. Note: linked workbooks must be in the same folder as the main document. Default: false
* "hadoopoffice.read.ignoremissinglinkedworkbooks". True if missing linked workbooks should be ignored. Values are read from the cache of the main document, if exists. False if missing linked workbooks should not be ignored. Default: false

### Low footprint mode
Spreadsheet files consume a lot of memory and CPU when reading them. Hence, we introduced in version 1.0.4 the low footprint mode that allows reading of spreadsheet files with a low CPU and memory footprint. For Excel this is based on the Apache POI event API (see also [[Limitations of reading Excel files in low footprint mode]]. The following configuration options exist:
* "hadoopoffice.read.lowFootprint". True if low footprint reading should be used. False, if not. Default false

### Metadata Filter
You can filter documents by metadata. if they do not match then the content of the document is ignored. For each metadata attribute it is supported to filter by a [regular expression](https://en.wikipedia.org/wiki/Regular_expression) if you use the Excel format (see [[Excel Metadata Filter]]).
*  "hadoopoffice.read.filter.metadata": filters documents according to metadata. For example, hadoopoffice.read.filter.metadata.author will filter by author and the filter defined as value. Filtering is done by the parser and it is recommended that it supports regular expression for filtering, but this is up to the parser!

### Security
Please also think about hard disk encryption to avoid leakage of decrypted temporary files.

You can read decrypt encrypted documents with the following options:
* hadoopoffice.read.security.crypt.password: if set then hadoopoffice will try to decrypt the file
* hadoopoffice.read.security.crypt.linkedworkbooks.*: if set then hadoopoffice will try to decrypt all the linked workbooks where a password has been specified. If no password is specified then it is assumed that the linked workbook is not encrypted. Example: Property key for file "linkedworkbook1.xlsx" is  "hadoopoffice.read.security.crypt.linkedworkbooks.linkedworkbook1.xslx". Value is the password. You must not include path or protocol information in the filename 

## Writing
The following configuration options for writing exist.
### General 
* hadoopoffice.write.mimeType: mime type of the document.
  * "application/vnd.ms-excel" (.xls)
  * Default: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet" (.xlsx). Note you cannot write spreadsheets with linked workbooks in this Excel format at the moment due to a bug in Apache POI. All other options work perfectly fine.
* "hadoopoffice.write.locale.bcp47": Locale (in [BCP47](https://tools.ietf.org/html/bcp47) format) of the document to be used for evaluating fields (e.g. numeric or date fields). Default "", which means that the system locale is used.
* "hadoopoffice.write.linkedworkbooks": a []: separated list of existing linked workbooks. Example: [hdfs:///home/user/excel/linkedworkbook1.xls]:[hdfs:///home/user/excel/linkedworkbook2.xls]. Note: these workbooks are loaded during writing the current workbook. This means you may need a lot of memory on the node writing the file. Furthermore, you can only specify files and NOT directories. 
* "hadoopoffice.write.ignoremissinglinkedworkbooks": if you have specified linked workbooks then they are not read during writing. This implies also that the written document does NOT have a cached value. Value is ignored if you did not specify linked workbooks. Default: false. 
* "hadoopoffice.write.comment.author": Default author for comments
* "hadoopoffice.write.comment.width": Default comment width (in columns)
* "hadoopoffice.write.comment.height": Default comment height (in rows)


### Low footprint mode
Spreadsheet files consume a lot of memory and CPU when writing them. Hence, we introduced in version 1.0.4 the low footprint mode that allows writing of spreadsheet files with a low CPU and memory footprint. For Excel this is based on the Apache POI SXSSF api. Only new Excel files (.xlsx) are supported in this mode. Formulas can be inserted, but will not be evaluated during writing. The following options exist:
* "hadoopoffice.write.lowFootprint": True if Excel (.xlsx) files should be written in low footprint mode, false if not. Default false
* "hadoopoffice.write.lowFootprint.cacherows": Number of rows to cache in-memory before flushing them to disk. Default: 1000

### Metadata
You can write metadata of the document using the following options. Keep in mind that you need to check for each parser what metadata is supported.
* hadoopoffice.write.metadata.*: Write metadata properties of the document. All properties belonging to the base (e.g. hadoopoffice.write.metadata.author for author of the .xls fileformat) will be handed over to the corresponding writer. See writer documentation which properties are supported. See [[Supported Excel Metadata Attributes]].

### Templates
You can use templates (ie normal office documents) as input that are only updated when writing the office document. For example, you can create a diagram in an office spreadsheet and use this as template. During writing you update the data fields to which the diagram is referring and voila the spreadsheet has diagrams filled with data from your Big Data processing platform. Only available since version 1.0.4
Options:
* hadoopoffice.write.template.file: location of the template. Example: hdfs:///home/user/excel/template.xlsx
* hadoopoffice.write.template.password: Optional, if template is encrypted the password of the template. 

### Security
Note that certain JDKs require optional extensions for best security (e.g. for Oracle JDK the [Java Cryptography Extension](https://en.wikipedia.org/wiki/Java_Cryptography_Extension)). Please also think about hard disk encryption to avoid leakage of decrypted temporary files. Find here:
* [[Cryptography algorithms for MS Excel]]

You can use the following options to encrypt a document. The support depends on the corresponding Writer.
* hadoopoffice.write.security.crypt.password: use password to encrypt the document. Note: There is no security check of strongness of password. This is up to the application developer. See [Wikipedia](https://en.wikipedia.org/wiki/Password#Choosing_a_secure_and_memorable_password) and other sources for strong passwords.
* hadoopoffice.write.security.crypt.encrypt.algorithm: use the following algorithm to encrypt. Note that some writers do not support all algorithms and an exception will be thrown if the algorithm is not supported. See corresponding writer documentation for supported algorithms.
* hadoopoffice.write.security.crypt.hash.algorithm: use the following algorithm to hash. Note that some writers do not support all algorithms and an exception will be thrown if the algorithm is not supported. See corresponding writer documentation for supported algorithms.
* hadoopoffice.write.security.crypt.encrypt.mode: use the following mode to encrypt. Note that some writers do not support all modes and an exception will be thrown if the mode is not supported. See corresponding writer documentation for supported algorithms.
* hadoopoffice.write.security.crypt.chain.mode: use the following mode to chain. Note that some writers do not support all modes and an exception will be thrown if the mode is not supported. See corresponding writer documentation for supported algorithms.
* hadoopoffice.write.security.crypt.linkedworkbooks.*: if set then hadoopoffice will try to decrypt all the linked workbooks where a password has been specified. If no password is specified then it is assumed that the linked workbook is not encrypted. Example: Property key for file "linkedworkbook1.xlsx" is  "hadoopoffice.read.security.crypt.linkedworkbooks.linkedworkbook1.xslx". Value is the password. You must not include path or protocol information in the filename 


## Compressed documents
Additionally, you may use Hadoop Compression during writing of office documents. 
* "mapreduce.output.fileoutputformat.compress": Enable compression. True if yes, False if not. Default depends on your Hadoop system configuration
* "mapreduce.output.fileoutputformat.compress.codec": Compression codec class. Default depends on your Hadoop system configuration. 

During reading it is automatically detected if files are compressed.