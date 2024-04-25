# Testing buttons

The app can show buttons to set the volume to vPilot directly. They are for testing
purposes. To adjust the visibility of those buttons, set `MainWindow.ShowSimpleAdjustButtons`
to `true` or `false`.

# Logging

For run-time evaluation, logging is introduced into the application. Probably, you should be interested in this section only if you are trying to resolve some issue.

`MainWindowOut` section defines logging written in the Main App Window. You can adjust the level of the logging w.r.t. log rules defined below.

To adjust logging into the file:
* `Logging:LogFile:Name` defines the file-name, in which the log will be written. If no path specified, the working directory is used. If this value is empty or invalid, default value `_log.txt` will be used.
* `Logging:LogFile:Reset` defines the the log file is erased at every app startup. If invalid, `true` value is used. Note - `false` value may lead to **huge** log file size!
* `Logging:LogFile:Level` defines the lowest logged level into the file. If invalid, `debug` value is used.

To define required log levels, you may use following strings: `debug`/`info`/`warning`/`error`/`critical`.

----

Back to [Config-Home](ConfigFile.md) / [Wiki-Home](Home.md) / [Project-Home](https://github.com/Engin1980/fs2020-com-to-vpilot-volume).