# How Quick Actions Work
Quick actions allow querying data placed in the clipboard quickly and without leaving making any substantial or long lasting changes to the Kusto Cluster you are querying against. Quick Actions are designed to run fast and require minimal interaction to operate.

All quick actions end by invoking a query on the resulting data using the chosen query editor.
Further processing is done in the query editor.

Klipboard offers 4 quick actions to use:
1. Pasting clipboard data to an Inline Datatable Query
1. Pasting clipboard data to an Inline Free Text Query
1. Pasting clipboard data to a KQL External Table Query
1. Pasting clipboard data to a Temporary Table Query

> Before You Proceed!
>
> The below tutorial refers to sample data files. These files can be downloaded from the [SampleData]() folder in this Repository.

# Choosing the Quick Actions Target
The top menu line shows the current content type placed in the Clipboard, and the target Kusto cluster and database.
The content will show _Table_ for recognized tabular data, _Text_ for text data and _Files_ for files and folders.

![image](https://github.com/yogilad/Klipboard/assets/59868016/009c4198-877e-4b8a-8542-2ff9ffdeb05c)

Clicking on this menu item will present a selector for the quick action target. Use it to choose a cluster from the set of clusters configured in Settings, or to modify the target database. 

If you wish to add a new cluster, do so from _Settings_.

![image](https://github.com/yogilad/Klipboard/assets/59868016/494d32fa-7232-41c2-9985-f03fe39d7199)

# Paste to Inline Query
# Paste to Free Text Inline Query
# Paste to External Data Query
# Paste to Temporary Table

