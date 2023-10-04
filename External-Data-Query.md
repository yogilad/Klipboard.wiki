External Data Query, as its name suggests, uses the external data KQL operators to query the content of the clipboard.
It does so by uploading a clipboard table, text or file (single) to a blob on the Kusto cluster temporary storage, running a schema detection operation on it, and using the resulting schema to invoke a query on the uploaded blob.

External data has some functional differences compared to inline query.

The advantage of external data query is that it breaks the inherent size limit of inline query.

The disadvantage of external data query the data is not pre-processed before querying. This leads to the query being sensitive to Kusto column naming restrictions and column value format restrictions, e.g. numbers with comma separation (e.g. 1,001) would show as null.

> Note! 
> 
> Klipboard does process the result of schema detection operations, replacing disallowed column-name characters with underscores.

Much like with Inline Query, you can use external data query with a table copied from a Web page or Excel, tabular or JSON Text, or a file in any format supported by Kusto.



  
