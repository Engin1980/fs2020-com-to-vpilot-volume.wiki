# Connection interval to FS2020 and vPilot

For both tasks - connection to the FS2020 and checking if vPilot is running - apply
the same rules. The app tries to connect repeatedly in the preset interval.
Once connected, if something fails (FS2020 is exited or vPilot is exited), the app
returns to the unconnected state and starts the connection process again.

The interval (in milliseconds) for both can be adjusted via:

* `AppSimCon.ConnectionTimerInterval` for FS2020 connection, or
* `AppVPilot.ConnectionTimerInterval` for vPilot.

Values must be equal to or greater than 1000 ms (1 second).

# Number of handled COM radios

FS2020 supports up to 3 COM radios (COM1/2/3). vPilot supports 2 COM radios (COM1/2).
The app can by default handle any number of radios, but the default value is 3.
The number of handled radios can be set via `AppSimCon.NumberOfComs`.

----

Back to [Config-Home](ConfigFile.md) / [Wiki-Home](Home.md) / [Project-Home](https://github.com/Engin1980/fs2020-com-to-vpilot-volume).