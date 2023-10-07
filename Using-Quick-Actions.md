## What Are Quick Actions
Quick actions allow querying data placed in the clipboard quickly and without leaving making any substantial or long lasting changes to the Kusto Cluster you are querying against. Quick Actions are designed to run fast and require minimal interaction to operate.

All quick actions end by invoking a query on the resulting data using the chosen query editor.
Further processing is done in the query editor.

## Choosing the Quick Actions Target
The top menu line shows the current content type placed in the Clipboard, and the target Kusto cluster and database.
The content will show _Table_ for recognized tabular data, _Text_ for text data and _Files_ for files and folders.

![image](https://github.com/yogilad/Klipboard/assets/59868016/009c4198-877e-4b8a-8542-2ff9ffdeb05c)

Clicking on this menu item will present a selector for the quick action target. Use it to choose a cluster from the set of clusters configured in Settings, or to modify the target database. 

If you wish to add a new cluster, do so from _Settings_.

![image](https://github.com/yogilad/Klipboard/assets/59868016/494d32fa-7232-41c2-9985-f03fe39d7199)

## Invoking a Quick Action
Copy a file, table or text data then Open Klipboard's menu and chose one of 4 quick actions to invoke.

![image](https://github.com/yogilad/Klipboard/assets/59868016/52cfa018-7292-47ce-aa63-899125f7f143)

Klipboard offers 4 quick actions to use:
| **Name** | **Action** | **Pros** | **Limits** |
|---|---|---|---|
| [Inline Query](https://github.com/yogilad/Klipboard/wiki/Inline-Query) | Converts the input into a KQL datatable and invokes a query on it | Column name tolerant; Value Format tolerant | Data must be structured; Input Size is limited to around 60KB |
| [Inline Free Text Query](https://github.com/yogilad/Klipboard/wiki/Inline-Free-Text-Query) | Converts the input into a text lines KQL datatable and invokes a query on it | Convenient on small data sets; Allows in-query parsing using KQL | Input Size is limited to around 60KB; Resulting query is verbose |
| [External Data Query](https://github.com/yogilad/Klipboard/wiki/External-Data-Query) | Upload the input to a blob and invokes an external data query on it | No Size restriction in input text or table data | Multiple Files are not supported; Parsing is less tolerant of column names or cell format |
| [Temporary Table Query](https://github.com/yogilad/Klipboard/wiki/Temporary-Table-Query) | Upload input to a temporary table and invoke a query on it | Can handle larger volume of files; data persists for a limited time then auto-deletes | Up to 100 files; Parsing is less tolerant of column names or cell format |

## Next Steps
* [Inline Query](https://github.com/yogilad/Klipboard/wiki/Inline-Query)
* [Inline Free Text Query](https://github.com/yogilad/Klipboard/wiki/Inline-Free-Text-Query)
* [External Data Query](https://github.com/yogilad/Klipboard/wiki/External-Data-Query)
* [Temporary Table Query](https://github.com/yogilad/Klipboard/wiki/Temporary-Table-Query)
