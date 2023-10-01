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
|[Inline Query]()||||
|[Inline Free Text Query]()||||
|[External Data Query]()||||
|[Temporary Table Query]()||||

# Paste to Inline Query

### Before You Proceed!
The below tutorial refers to sample data files. These files can be downloaded from the [SampleData]() folder in this Repository.

Some samples were sources from publicly available stores including.
* [Kusto Help Cluster](https://help.kusto.windows.net)
* [LogApi/LogHub on Github](https://github.com/logpai/loghub)

The Inline Query quick action converts the clipboard input into a [KQL datatable](https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/datatableoperator?pivots=azuredataexplorer) and invokes a query on the resulting table.

The input is expected to be tabular in nature, e.g. a CSV file or text data, or a table copied from Excel.

> Note!
>
> Inline query size is limited to a few dozen KBs of data due to the limitations of the OS on URL size. If the size of the input data is too big or it does not compress well, the query may fail.
>
> External Data Query allows bypassing this size limitation in some cases.

> Note!
> 
> * Parsing tables copied from other office applications such as Word or Outlook may fail if the table cells contain tabs or newline characters (which is the case more often then not).
> * Web page tables can be represented in mutliple ways, so parsing may not always succeed.
> * Parsing may also fail if amount of columns in all rows is not the same.

### Querying a Table from HTML
Give the below sample a try! 

|Date|High|Low|
|---|---|---|
|12-may-2023|15.3|12.2|
|13-may-2023|14.9|12.5|
|14-may-2023|14.7|11.8|

* Select the table from the top left corner to the bottom right, then invoke _Paste to Inline Query_ operation. 
You should see a result such as this:
```KQL
let Klipboard = datatable(['Date']:datetime, ['High']:real, ['Low']:real)
[
datetime(2023-5-12 0:0:0.0),15.3,12.2,
datetime(2023-5-13 0:0:0.0),14.9,12.5,
datetime(2023-5-14 0:0:0.0),14.7,11.8,
];
Klipboard
| take 100
```

* Try selecting a handful of rows without the heading. Note how the column names changes.
```KQL
let Klipboard = datatable(['Column_0']:datetime, ['Column_1']:real, ['Column_2']:real)
[
datetime(2023-5-12 0:0:0.0),15.3,12.2,
datetime(2023-5-13 0:0:0.0),14.9,12.5,
];
Klipboard
| take 100
```

* Try selecting the last row partially. This will result in a failure notification.

### Querying a Table from CSV Text

* Use the copy button at the top right corner of the below text-box to copy the CSV data, then past it to an inline query.
* Try copying a few lines without the header row.
* Try copying a few lines with the last line partially copied (will result in a failure)

```CSV
"vendor_id","pickup_datetime","dropoff_datetime","passenger_count","trip_distance","pickup_longitude","pickup_latitude","rate_code","store_and_fwd_flag","dropoff_longitude","dropoff_latitude","payment_type","fare_amount","surcharge","mta_tax","tip_amount","tolls_amount","total_amount"
"CMT","2014-12-11T17:23:33Z","2014-12-11T17:30:22Z","1","1","-74.008819","40.718828","1","N","-74.00248","40.728986","CRD","6","1","0.5","2.25","0","9.75"
"CMT","2014-12-11T17:59:24Z","2014-12-11T18:24:16Z","2","1.7","-73.968658","40.764862","1","N","-73.983978","40.74333","CRD","15.5","1","0.5","3.4","0","20.4"
"CMT","2014-12-11T18:26:07Z","2014-12-11T18:30:41Z","1","0.7","-73.970819","40.788637","1","N","-73.970044","40.796689","CRD","5.5","1","0.5","1.4","0","8.4"
"CMT","2014-12-11T18:56:48Z","2014-12-11T19:17:30Z","1","3.1","-73.964467","40.756971","1","N","-73.968522","40.786306","CRD","15","1","0.5","3.3","0","19.8"
"CMT","2014-12-11T18:59:15Z","2014-12-11T19:42:00Z","1","11.3","-74.000477","40.729903","1","N","-73.861016","40.760519","CRD","39.5","1","0.5","8.2","0","49.2"
"CMT","2014-12-11T21:17:07Z","2014-12-11T21:36:55Z","2","5","-74.001024","40.747169","1","N","-73.967121","40.803486","CRD","19","0.5","0.5","4","0","24"
"CMT","2014-12-11T21:31:20Z","2014-12-11T21:37:10Z","1","0.8","-73.981156","40.744158","1","N","-73.991423","40.740808","CRD","5.5","0.5","0.5","1","0","7.5"
"CMT","2014-12-11T22:33:38Z","2014-12-11T22:43:12Z","1","1.3","-73.971654","40.750377","1","N","-73.975932","40.76454","CRD","8","0.5","0.5","1.8","0","10.8"
"CMT","2014-12-11T22:43:32Z","2014-12-11T23:05:33Z","1","3.9","-74.000039","40.729016","1","N","-73.967803","40.683722","CRD","17.5","0.5","0.5","4.62","0","23.12"
"CMT","2014-12-12T01:10:12Z","2014-12-12T01:10:45Z","1","0.1","-73.961684","40.714391","1","N","-73.961204","40.715559","CRD","2.5","0.5","0.5","1.05","0","4.55"
```

### Querying a table from a CSV file 
* Download the [nyc_taxi.csv]() file from samples data. 
* Copy the file, then paste it to an inline query. 

### Querying a table from Excel
* Download the [nyc_taxi.csv]() file from samples data. 
* Open the file using Excel
* Press CTRL+A to select the entire sheet, press CTRL+C to copy it, then paste it to an inline query.
* Try copying a few lines without the header row.
* Try copying a few lines with the last line partially copied (will result in a failure)

# Paste to Free Text Inline Query

TODO
1. Parse a free text sample in text box
1. Parse json lines text in text box
1. Show an example of KQL predefined parsing 

# Paste to External Data Query

TODO
1. Parse a free text log
1. Parse json lines text 
1. Show an example of KQL predefined parsing 

# Paste to Temporary Table
Parse a large set of files to a temporary table (Download storm events as a sample)