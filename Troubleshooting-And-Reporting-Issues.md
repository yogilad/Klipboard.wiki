# Troubleshooting And Reporting Issues

## Reporting an Issue

### Before Opening a New Issue
* Check for available updates and install them.
* Consult the troubleshooting guide.
* If you do not find a solution for your problem, check [Klipboard's Issue Page](https://github.com/yogilad/Klipboard/issues) for similar issues. If you've find one, browse the issue for workarounds and solutions. You can join the conversation if needed.
* If you have not found an issue matching your problem, please open a new one.

### Opening a New Issue
* Please note the version of the app you are using. You can find the version in by opening the tray icon menu and choosing _Help -> About_.
* Please accurately describe your problem.
* If relevant and possible, please provide an example for the source data you ran into an issue with.
* If relevant, please provide screenshots of the issue.

## Troubleshooting

### Setup is failing with an error about the installation location

Setup is implemented using a Microsoft ClickOnce installer published to a local directory. It may fail if the setup is triggered from a location different then the one originally used to install the program.

If you run into an error message as shown below, the quickest solution to resolve this is to uninstall the application and reinstall it. The configuration file saving Klipboard settings will not be reset by this workaround.

![271695218-8d256af3-2dc7-4c9a-8600-26d5319e1370](https://github.com/yogilad/Klipboard/assets/59868016/30c9fb19-327f-4de0-80f6-3b57d3ba8103)

