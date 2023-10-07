External Data Query, as its name suggests, uses the external data KQL operators to query the content of the clipboard.
It does so by uploading a clipboard table, text or file (single) to a blob on the Kusto cluster temporary storage, running a schema detection operation on it, and using the resulting schema to invoke a query on the uploaded blob.

External data has some functional differences compared to inline query.

The advantage of external data query is that it breaks the inherent size limit of inline query.

The disadvantage of external data query the data is not pre-processed before querying. This leads to the query being sensitive to Kusto column naming restrictions and column value format restrictions, e.g. numbers with comma separation (e.g. 1,001) would show as null.

> Note! 
> 
> Klipboard does process the result of schema detection operations, replacing disallowed column-name characters with underscores.

Much like with Inline Query, you can use external data query with a table copied from a Web page or Excel, tabular or JSON Text, or a file in any format supported by Kusto.

## Using the External Data Query
Download the file [Hadoop_2k.log_structured.csv](https://github.com/yogilad/Klipboard/blob/main/SampleData/Hadoop_2k.log_structured.csv) from [SampleData](https://github.com/yogilad/Klipboard/tree/main/SampleData) folder in this Repository:

When using the external data query, a sub menu option is available to indicate whether the input data includes a header row or not.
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
 'https://vj2virtualengines.blob.core.windows.net/67cb6469-43e7-414f-9263-a92bd57ea559-temp-20231004/Klipboard_Text_20231005_001859_0594ddc7.txt.zip' h'******'
]
with(format = 'csv', ignoreFirstRecord = False);
Klipboard
| take 100
```

## Try More Examples
* Go back to the Free Text tutorial and try copying json content.
* Go back to the Free Text tutorial and try copying free text content.
* Download [Hepatitis B (HepB3) Immunization coverage estimates by country.csv](https://github.com/yogilad/Klipboard/blob/main/SampleData/Hepatitis%20B%20(HepB3)%20Immunization%20coverage%20estimates%20by%20country.csv) from [SampleData](https://github.com/yogilad/Klipboard/tree/main/SampleData) and try querying it.
* Download [Hepatitis B (HepB3) Immunization coverage estimates by country.zip[]() ](https://github.com/yogilad/Klipboard/blob/main/SampleData/Hepatitis%20B%20(HepB3)%20Immunization%20coverage%20estimates%20by%20country.zip)from [SampleData](https://github.com/yogilad/Klipboard/tree/main/SampleData) and try querying it **without unzipping it**.

## Related Topics
* [Inline Query](https://github.com/yogilad/Klipboard/wiki/Inline-Query)
* [Inline Free Text Query](https://github.com/yogilad/Klipboard/wiki/Inline-Free-Text-Query)
* [Temporary Table Query](https://github.com/yogilad/Klipboard/wiki/Temporary-Table-Query)
