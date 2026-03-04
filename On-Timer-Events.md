There are multiple timer events available in the component that get sent to StreamerBot.
* `OnStart`
* `OnReset`
* `OnPause`
* `OnResume`
* `OnLostPBPace`
* `OnGameTimePaused` \*
* `OnGameTimeResumedume` \*

# OnStart
As the name implies this is run when you start a run. There is no useful data attached in a data node - it's just the event:

```json 
{
  "EventType": "OnStart"
}
```

# OnReset
This is run when on run reset. There is not useful data attached in a data node:

```json 
{
  "EventType": "OnReset"
}
```

# OnPause
This is run when the runner manually pauses the time. This does not include autosplitter pausing!

```json 
{
  "CurrentGameTime": "00:00:05.7731109",
  "CurrentRealTime": "00:00:06.5269164",
  "CurrentLoadTime": "00:00:00.7538055",
  "EventType": "OnPause"
}
```

|  `Argument`                     |  Data                                  |
|---------------------------------|----------------------------------------|
|  `%LS.CurrentGameTimeSeconds%`  |  5.7731109                             |
|  `%LS.CurrentGameTime%`         |  00:00:05.7731109                      |
|  `%LS.CurrentRealTimeSeconds%`  |  6.5269164                             |
|  `%LS.CurrentRealTime%`         |  00:00:06.5269164                      |
|  `%LS.CurrentLoadTimeSeconds%`  |  0.7538055                             |
|  `%LS.CurrentLoadTime%`         |  00:00:00.7538055                      |
|  `%LS.EventType%`               |  OnPause                               |

# OnResume
This is run when the runner manually resumes the time.

```json 
{
  "CurrentGameTime": "00:00:05.7745742",
  "CurrentRealTime": "00:00:06.5283802",
  "CurrentLoadTime": "00:00:00.7538055",
  "EventType": "OnResume"
}
```

|  `Action`                       |  Data                                  |
|---------------------------------|----------------------------------------|
|  `%LS.CurrentGameTimeSeconds%`  |  5.7745742                             |
|  `%LS.CurrentGameTime%`         |  00:00:05.7745742                      |
|  `%LS.CurrentRealTimeSeconds%`  |  6.5283802                             |
|  `%LS.CurrentRealTime%`         |  00:00:06.5283802                      |
|  `%LS.CurrentLoadTimeSeconds%`  |  0.7538055                             |
|  `%LS.CurrentLoadTime%`         |  00:00:00.7538055                      |
|  `%LS.EventType%`               |  OnResume                              |

# OnGameTimePaused
```json
{
  "CurrentSplitIndex": 0,
  "CurrentSplitName": "-Liberty Island",
  "WasLastSplitBehindPB": false,
  "GameName": "Deus Ex",
  "Category": "any%",
  "EventType": "OnLostPBPace"
}
```

| Argument                      | Data                                   |
|-------------------------------|----------------------------------------|
| `%LS.CurrentSplitIndex%`      | 0                                      |
| `%LS.CurrentSplitName%`       | -Liberty Island                        |
| `%LS.WasLastSplitBehindPB%`   | False                                  |
| `%LS.GameName%`               | Deus Ex                                |
| `%LS.Category%`               | any%                                   |
| `%LS.EventType%`              | OnLostPBPace                           |

# OnGameTimePaused
This is run when autosplitter pauses the game timer. Unlike aforementioned events in the current section, this comes with some additional information:
```json
{
  "CurrentGameTime": "00:00:04.3593157",
  "CurrentRealTime": "00:00:04.4663544",
  "CurrentLoadTime": "00:00:00.0920012",
  "EventType": "OnGameTimePaused"
}
```
|  `Argument`                     |  Data              |
|---------------------------------|--------------------|
|  `%LS.EventType%`               |  OnGameTimePaused  |
|  `%LS.CurrentGameTimeSeconds%`  |  4.3593157         |
|  `%LS.CurrentGameTime%`         |  00:00:04.3593157  |
|  `%LS.CurrentRealTimeSeconds%`  |  4.4663544         |
|  `%LS.CurrentRealTime%`         |  00:00:04.4663544  |
|  `%LS.CurrentLoadTimeSeconds%`  |  0.0920012         |
|  `%LS.CurrentLoadTime%`         |  00:00:00.0920012  |

# OnGameTimeResumed
This is run when autosplitter unpauses / resumes the game timer. 
```json
{
  "CurrentGameTime": "00:00:04.3906720",
  "CurrentRealTime": "00:00:05.1444779",
  "CurrentLoadTime": "00:00:00.7538055",
  "EventType": "OnGameTimeResumed"
}
```

|  `Argument`                     |  Data                                  |
|---------------------------------|----------------------------------------|
|  `%LS.CurrentGameTimeSeconds%`  |  4.390672                              |
|  `%LS.CurrentGameTime%`         |  00:00:04.3906720                      |
|  `%LS.CurrentRealTimeSeconds%`  |  5.1444779                             |
|  `%LS.CurrentRealTime%`         |  00:00:05.1444779                      |
|  `%LS.CurrentLoadTimeSeconds%`  |  0.7538055                             |
|  `%LS.CurrentLoadTime%`         |  00:00:00.7538055                      |
|  `%LS.EventType%`               |  OnGameTimeResumed                     |