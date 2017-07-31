The following limitations exist when reading Excel files in low footprint mode (note: These limitations do not exist in normal reading mode):
* Old Excel format (.xls)
  *  Comments cannot be extracted
  *  No formula evaluation, but extraction
* New Excel format (.xlsx)
  * No support of templates
  * No linked workbooks 
  * No formula evaluation or extraction

Aside of these limitations all [other options](https://github.com/ZuInnoTe/hadoopoffice/wiki/Hadoop-File-Format), such as decryption, are supported.