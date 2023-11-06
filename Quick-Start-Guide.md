## Before You Start

> **IMPORTANT !**
>
> The application and its installer are currently not signed.

Klipboard is a free-to-use open-source utility, and certificates signed by trusted Certificate Authorities are costly.

When you install Klipboard or run it for the first time, you will see a notification urging caution. You can [dismiss the warning](https://github.com/yogilad/Klipboard/wiki/Troubleshooting#a-warning-shows-when-installing-or-running-klipboard-for-the-first-time) and proceed to install or run the app.

If you have concerns about the security of the application, feel free to review the source code and then [compile and run Klipboard](https://github.com/yogilad/Klipboard/blob/main/Src/README.md) by yourself.

## Get Kusto
### Free Kusto
* [Try Kusto for Free ](https://dataexplorer.azure.com/freecluster)
* [Run a local copy of Kusto](https://learn.microsoft.com/en-us/azure/data-explorer/kusto-emulator-overview)

### Paid Kusto
* Azure Data Explorer (requires Azure subscription)
* Fabric Realtime Analytics (requires Fabric account)

## Install Klipboard on Your Windows PC
Download the application from [Klipboard's GitHub Release Page](https://github.com/yogilad/Klipboard/releases)
You can choose to install Klipboard in two ways: 
* As a ready-to-run executable
* As an installation 

### Ready-To-Run Executable
1. Download `Klipboard.zip`
1. Unzip the directory and place it in your preferred location
1. Open the directory and launch `Klipboard.exe`

### Installation
1. Download and unpack `KlipboardSetup.zip`
1. You will find 2 installers there, `setup.exe` and `KlipboardSetup.msi`
1. Click on `setup.exe`
1. If prompted to install _.net runtime_, confirm and wait for the .net setup to complete
1. When prompted to install _Klipboard_ confirm and wait for the setup to complete
1. Click the desktop or start-menu shortcut to run the application

### Updating Klipboard
* If there's a new version, a notice will show up in Klipboard's tray icon menu
* Click the menu item to go to the download page, and download the new version
* Close Klipboard if it is running
* Follow the same instructions above matching your existing install mode

## When Using Klipboard for the First Time

### Set a Kusto Cluster to Use
1. Lunch the application
1. Right click the application tray icon and choose the _Settings_ menu
1. Insert your Kusto Cluster Url in _Connection Str_
1. Insert the name of the database to work with in _Database_
1. Click the _Add_ button

_Klipboard Settings Screen_

![image](https://github.com/yogilad/Klipboard/assets/59868016/9ae1b367-82e8-4b7e-ba3f-6f1c33a1df75)

### Change the Default Query Target
The default query target is [Kusto Web Explorer](https://dataexplorer.azure.com/).
In the app _Settings_ screen, 
* Choose the _Desktop_ option in the _'Query Target'_ drop down to use Kusto Explorer Desktop Application instead.
* Choose the _Clipboard_ option in the _'Query Target'_ drop down to copy the resulting query back to the clipboard.

### Enable Auto Start
In the app _Settings_ screen, check the _Start with Windows_ checkbox to start Klipboard automatically.

### Windows User Experience Customization
1. Keep the app icon visible in the Quick Lunch tray, by dragging the app icon from the quick-lunch overflow pane to the quick-lunch task bar.
1. Add the app as a priority app to see notifications when _Do Not Disturb_ is on (see instructions [here](https://github.com/yogilad/Klipboard/wiki/Troubleshooting#quick-action-seem-not-to-run)).


## You Are Ready to Go
* Copy a file, a table from Excel or a web page, structured text data or free text data.
* Right click the application tray icon
* Paste the data you placed in the clipboard to any of the query or store options
* The app will process the data you placed in the clipboard, then launch the chosen Query Editor to view the result
* Any errors or notifications will appear in the Windows notification tray

## Next Steps
* [Using-Quick Actions](https://github.com/yogilad/Klipboard/wiki/Using-Quick-Actions)
* [Mass Ingestion](https://github.com/yogilad/Klipboard/wiki/Mass-Ingestion)

