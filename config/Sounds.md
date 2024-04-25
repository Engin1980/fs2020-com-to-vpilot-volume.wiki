# Sounds

The app is able to play sounds at the specific occasions:
* when the volume of the active COM radio is maxed,
* when the active COM radio is muted,
* when the active COM radio has changed,
* when the active frequency of the active COM radio has changed.

Every sound can be adjusted in the relevant section of the configuration file:

```
  "Sounds": {
    "MaxVolumeFile": ".\\sounds\\high.mp3",
    "MaxVolumeFileVolume": 0.5,
    "MinVolumeFile": ".\\sounds\\low.mp3",
    "MinVolumeFileVolume": 0.5,
    "FrequencyChangedFile": ".\\sounds\\freqSwitch.mp3",
    "FrequencyChangedFileVolume": 0.5,
    "ComChangedFile": ".\\sounds\\comSwitch.mp3",
    "ComChangedFileVolume": 0.5
  }
```

For every file holds:
* if the file is empty (value is set to the `null`), the sound will be skipped and not used
* you can adjust the volume of the sound using the `...Volume` key of the respective sound file. The supported values are 0..1.

----

Back to [Config-Home](ConfigFile.md) / [Wiki-Home](Home.md) / [Project-Home](https://github.com/Engin1980/fs2020-com-to-vpilot-volume).