# Quick Start Guide

## Install Klipboard on Your Windows PC
Download the application from [Klipboard's GitHub Release Page](https://github.com/yogilad/Klipboard/releases)
You can choose to install Klipboard in two ways: 
* As a ready-to-run EXE file
* As an installation

> Note!
>
> The application is currently not signed. When you install or run it for the first time you will see a notification about the publisher not being recognized. You can dismiss this message and continue.
>
> Klipborad is an open source utility. If you have concerns about the security of the application, feel free to compile the source code yourself.

### Ready-To-Run Installtion
1. Download `Klipboard.zip`
1. Unzip the directory and place it in your preferred location
1. Open the directory and launch `Klipboard.exe`

### Setup Installation
1. Download `Klipboard_Setup.zip`
1. Unzip the directory 
1. Open the directory and launch `setup.exe`
1. Wait for setup complete, then launch Klipboard from the windows Start menu

### Updating Klipboard
* If there's a new version, a notice will show up in Klipboard's tray icon menu
* Click the menu item to go to the download page 
* Follow the same instructions above matching your existing install mode

> Note! 
>
> Setup is implemented using Microsoft ClickOnce published to a local directory. It may fail if the setup is triggered from a location different then the one originally used to install the program.
> 
> If you run into an error message as shown below, the quickest solution to resolve this is to uninstall the application and reinstall it. 
> The configuration file saving Klipboard settings will not be reset by this workaround.
>
> ![image](https://github.com/yogilad/Klipboard/assets/59868016/8d256af3-2dc7-4c9a-8600-26d5319e1370)

## When Using For the First Time
### Setup the Kusto Cluster to Use
1. Lunch the application
1. Right click the application tray icon and choose the _Settings_ menu
1. Insert your Kusto Cluster Url in _Connection Str_
1. Insert the name of the database to work with in _Database_
1. Click the _Add_ button

### Setup the Default Query Editor
The default query editor is [Kusto Web Explorer](https://dataexplorer.azure.com/).

If you wish to use Kusto Explorer Desktop Application, choose the _Desktop_ option in _'Query Editor'_ drop down

### Auto Start
If you wish Klipboard to start automatically when Windows starts, check the _Start with Windows_ checkbox

![image](https://github.com/yogilad/Klipboard/assets/59868016/b48c7205-954d-4ef5-a18b-fe788abc4701)

## You Are Ready to Go
* Copy a file, a table from Excel or a web page, structured text data or free text data.
* Right click the application tray icon
* Paste the data you placed in the clipboard to any of the query or store options
* The app will process the data you placed in the clipboard, then launch the chosen Query Editor to view the result
* Any errors or notifications will appear in the Windows notification tray
