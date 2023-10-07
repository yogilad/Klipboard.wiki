Temporary Table Query works by uploading the content of the clipboard to an auto-generated temporary table and invoking a query on the table.
It does so in the following manner, 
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

Much like with Inline Query, you can use temporary table query with a table copied from a Web page or Excel, tabular or JSON Text, or a file in any format supported by Kusto.

## Using the Temporary Table Query
Download **and unzip** the file [StormEvents.zip](https://github.com/yogilad/Klipboard/blob/main/SampleData/StormEvents.zip) from [SampleData](https://github.com/yogilad/Klipboard/tree/main/SampleData) folder in this Repository. You should now have a folder named _StormEvents_ containing 5 _csv_ files.

Much like with external data query, when using the temporary table query, a sub menu option is available to indicate whether the input data includes a header row or not.
![image](https://github.com/yogilad/Klipboard/assets/59868016/47c582db-4647-41a4-bf3c-2f2cd1dd5990)

* Copy the folder, select _Paste to Temporary Table_, then choose "no Header Row"
* The following KQL Query will be invoked (Note the column names).
	* The first KQL is a the query
	* The second KQL command allows you to rename the table for better clarity
	* The third KQL command allows you to cancel the auto-delete policy
	* The fourth KQL command allows you to delete the table

```KQL
['KlipboardTempTable_20231005_004459_ff599262']
| count 

// Rename the table if needed
.rename table ['KlipboardTempTable_20231005_004459_ff599262'] to ['<new name>']

// Cancel auto deletion
.delete table ['KlipboardTempTable_20231005_004459_ff599262'] policy auto_delete

// Manually delete the table
.drop table ['KlipboardTempTable_20231005_004459_ff599262']
```

Download the file [Hepatitis B (HepB3) Immunization coverage estimates by country.csv](https://github.com/yogilad/Klipboard/blob/main/SampleData/Hepatitis%20B%20(HepB3)%20Immunization%20coverage%20estimates%20by%20country.csv) from [SampleData](https://github.com/yogilad/Klipboard/tree/main/SampleData) folder in this Repository.
* Ingest the data to a temporary table. This time choose _First Row is Header_. Note the column names in the query response.

## Try More Examples
* Go back to the Free Text tutorial and try copying json content.
* Go back to the Free Text tutorial and try copying free text content.

## Related Topics
* [Inline Query](https://github.com/yogilad/Klipboard/wiki/Inline-Query)
* [Inline Free Text Query](https://github.com/yogilad/Klipboard/wiki/Inline-Free-Text-Query)
* [External Data Query](https://github.com/yogilad/Klipboard/wiki/External-Data-Query)
