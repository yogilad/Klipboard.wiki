# What Are Quick Actions
Quick actions allow querying data placed in the clipboard quickly and without leaving making any substantial or long lasting changes to the Kusto Cluster you are querying against. Quick Actions are designed to run fast and require minimal interaction to operate.

All quick actions end by invoking a query on the resulting data using the chosen query editor.
Further processing is done in the query editor.

# Choosing the Quick Actions Target
The top menu line shows the current content type placed in the Clipboard, and the target Kusto cluster and database.
The content will show _Table_ for recognized tabular data, _Text_ for text data and _Files_ for files and folders.

![image](https://github.com/yogilad/Klipboard/assets/59868016/009c4198-877e-4b8a-8542-2ff9ffdeb05c)

Clicking on this menu item will present a selector for the quick action target. Use it to choose a cluster from the set of clusters configured in Settings, or to modify the target database. 

If you wish to add a new cluster, do so from _Settings_.

![image](https://github.com/yogilad/Klipboard/assets/59868016/494d32fa-7232-41c2-9985-f03fe39d7199)

# Invoking a Quick Action
Copy a file, table or text data then Open Klipboard's menu and chose one of 4 quick actions to invoke.

![image](https://github.com/yogilad/Klipboard/assets/59868016/52cfa018-7292-47ce-aa63-899125f7f143)

Klipboard offers 4 quick actions to use:

|Name|Action|Pros|Cons|
|---|---|---|---|
|[Inline Query](https://github.com/yogilad/Klipboard/wiki/Inline-Query)|Invoke a datatable query on one small file or 60KB of clipboard data structured as a table|Column name tolerant; Value Format tolerant|Size limits; Verbose result|
|[Inline Free Text Query](https://github.com/yogilad/Klipboard/wiki/Inline-Free-Text-Query)|Invoke a query on one small file or 60KB of clipboard containing unstructured text|Convenient on small data sets; Allows in-query parsing using KQL|Size limits; Verbose result|
|[External Data Query](https://github.com/yogilad/Klipboard/wiki/External-Data-Query)|Upload clipboard tabular data , free text or a single file to a blob and invoke a an external data query on it|No Size restriction|Single File; Parsing is less tolerant of column names or cell format|
|[Temporary Table Query](https://github.com/yogilad/Klipboard/wiki/Temporary-Table-Query)|"Upload clipboard tabular data or up to 100 files to a temporary table and invoke a query on it|Can handle larger volume of files; data persists for a limited time then auto-deletes|Max of 100 files; Parsing is less tolerant of column names or cell format|