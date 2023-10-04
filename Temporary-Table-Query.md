Temporary Table Data Query works by uploading the content of the clipboard to an auto generated temporary table and invoking a query on the table.
It does so by, 
* Uploading a clipboard table, text or the first file to a blob on the Kusto cluster temporary storage
* Running a schema detection operation on the uploaded data
* Using the resulting schema to create a table **with a 3 day auto delete policy** (hence the "temporary") 
* Directly ingesting up to 100 files to the new table

> Note!
>
> All files uploaded in a single run need to have the same scheme as the first file being uploaded. Files with different schema may fail uploading to the table.

Temporary Table has some functional differences compared to inline query and external data query.

The advantages of temporary table query are:
* It breaks the inherent size limit of inline query 
* It breaks the single file limit of external data query and allows uploading up to 100 individual files
* The temporary table persists beyond the scope of query tab 

The disadvantage of temporary table query are similar to those of external data query. The data is not pre-processed before querying. This leads to the query being sensitive to Kusto column naming restrictions and column value format restrictions, e.g. numbers with comma separation (e.g. 1,001) would show as null.


> Note! 
> 
> Klipboard does process the result of schema detection operations, replacing disallowed column-name characters with underscores.

Much like with Inline Query, you can use external data query with a table copied from a Web page or Excel, tabular or JSON Text, or a file in any format supported by Kusto.

## Using the Temporary Table Query
Download the file [Hadoop_2k.log_structured.csv]() from [SampleData]() folder in this Repository:

When using the External table query, a sub menu option is available to indicate whether the input data includes a header row or not.
![image](https://github.com/yogilad/Klipboard/assets/59868016/baf3fbf6-4294-4718-a672-b7ad17516db3)

* Copy _Hadoop_2k.log_structured.csv_, click on _Paste to External Query_ and choose _First Row is Header_.
* The following KQL Query will be invoked (Note the column names).

```KQL
let Klipboard =
externaldata(['LineId']:long, ['Date']:datetime, ['Time']:string, ['Level']:string, ['Process']:string, ['Component']:string, ['Content']:string, ['EventId']:string, ['EventTemplate']:string)
[
 'https://vj2virtualengines.blob.core.windows.net/67cb6469-43e7-414f-9263-a92bd57ea559-temp-20231004/Klipboard_Hadoop_2k.log_structured_20231005_001427_4800176d.csv.zip' h'*****'
]
with(format = 'csv', ignoreFirstRecord = true);
Klipboard
| take 100
```

* Open the file in Notepad or a text editor, copy the data and paste it to to External Query.
* Open the file in Excel, copy the data and paste it to to External Query.

* Copy a few data lines **without the header row**, paste it to to External Query and choose _No Header Row_ this time.
* The following KQL Query will be invoked (Note the column names).

```KQL
let Klipboard =
externaldata(['Column1']:long, ['Column2']:datetime, ['Column3']:string, ['Column4']:string, ['Column5']:string, ['Column6']:string, ['Column7']:string, ['Column8']:string, ['Column9']:string)
[
 'https://vj2virtualengines.blob.core.windows.net/67cb6469-43e7-414f-9263-a92bd57ea559-temp-20231004/Klipboard_Text_20231005_001859_0594ddc7.txt.zip' h'?sv=2021-08-06&st=2023-10-04T21%3A14%3A00Z&se=2023-10-05T21%3A19%3A00Z&sr=c&sp=rwdl&sig=y%2F%2BqghUA%2Ff16XsgYySTdclsS17aWQ%2BUP2CsRK1LZw2c%3D'
]
with(format = 'csv', ignoreFirstRecord = False);
Klipboard
| take 100
```

## Try More Examples
* Go back to the Free Text tutorial and try copying json content.
* Go back to the Free Text tutorial and try copying free text content.
* Download [Hepatitis B (HepB3) Immunization coverage estimates by country.csv]() from [SampleData] and try querying it.
* Download [Hepatitis B (HepB3) Immunization coverage estimates by country.zip]() from [SampleData] and try querying it **without unzipping it**.