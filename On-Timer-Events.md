There are multiple timer events available in the component that get sent to StreamerBot.
* `OnStart`
* `OnReset`
* `OnPause`
* `OnResume`
* `OnGameTimePaused` \*
* `OnGameTimeResumedume` \*
All the events have different structures being sent.

# OnStart
As the name implies this is run when you start a run. There is not useful data attached in a data node:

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
  "EventType": "OnPause"
}
```

# OnResume
This is run when the runner manually resumes the time.

```json 
{
  "EventType": "OnResume"
}
```

# OnGameTimePaused
This is run when autosplitter pauses the game timer. Unlike afforementioned events in the current section, this comes with some additional information:
```json
{
  "CurrentGameTime": "00:00:01.7882321",
  "CurrentRealTime": "00:00:02.5863479",
  "CurrentLoadTime": "00:00:00.7682794",
  "EventType": "OnGameTimePaused"
}
```

|  Argument                       |   Data                                 |
|---------------------------------|----------------------------------------|
|  `%LS.CurrentGameTimeSeconds%`  |  64.2598737                            |
|  `%LS.CurrentGameTime%`         |  00:01:04.2598737                      |
|  `%LS.CurrentRealTimeSeconds%`  |  65.726566                             |
|  `%LS.CurrentRealTime%`         |  00:01:05.7265660                      |
|  `%LS.CurrentLoadTime%`         |  00:00:01.4362966                      |
|  `%LS.EventType%`               |  OnGameTimePaused                      |

# OnGameTimeResumed
This is run when autosplitter unpauses / resumes the game timer. 
```json
{
  "CurrentGameTime": "00:00:01.8185681",
  "CurrentRealTime": "00:00:03.2636041",
  "CurrentLoadTime": "00:00:01.4450352",
  "EventType": "OnGameTimeResumed"
}
```

| Argument                        | Data                                   |
|---------------------------------|----------------------------------------|
|  `%LS.CurrentGameTimeSeconds%`  |  64.290879                             |
|  `%LS.CurrentGameTime%`         |  00:01:04.2908790                      |
|  `%LS.CurrentRealTimeSeconds%`  |  66.4325623                            |
|  `%LS.CurrentRealTime%`         |  00:01:06.4325623                      |
|  `%LS.CurrentLoadTime%`         |  00:00:02.1416824                      |
|  `%LS.EventType%`               |  OnGameTimeResumed                     |

* Bug CurrentLoadTime is missing conversion to seconds - this needs to be fixed.