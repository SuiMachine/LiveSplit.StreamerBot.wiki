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