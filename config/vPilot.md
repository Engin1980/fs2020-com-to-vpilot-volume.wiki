# vPilot volume read-out

The app shows the current volume set for vPilot in Volume Mixer. Unfortunately, there is
no API automatically informing that the vPilot's volume has changed in Volume Mixer, so
this value is read out automatically in the predefined interval. You can adjust the interval
via `AppVPilot.ReadVolumeTimerInterval`. The default value is 250ms, but you can
significantly increase the value to decrease CPU usage but increase the delay of value
update in the app. This does not affect how volume change is propagated to vPilot.
