This action can have a huge amount of arguments depending on amount of splits used - its content also changes on `Phase` where certain fields may removed if there is currently no active run.

## Not running
```json
{
  "Phase": "NotRunning",
  "AutosplitterPresent": false,
  "AttemptCount": 368,
  "Offset": "00:00:00",
  "Splits": [
    {
      "Name": "Earth",
      "PersonalBestSplitGameTime": "00:00:20.0688602",
      "PersonalBestSplitRealTime": "00:00:20.4786626",
      "BestSegmentGameTime": "00:00:20.0688602",
      "BestSegmentRealTime": "00:00:00.4859959"
    },
    {
      "Name": "(12451) Space Station + MedSci",
      "PersonalBestSplitGameTime": "00:02:02.0243168",
      "PersonalBestSplitRealTime": "00:02:06.1559773",
      "BestSegmentGameTime": "00:02:02.0243168",
      "BestSegmentRealTime": "00:01:42.1877097"
    },
    {
      "Name": "(34760) Enginnering",
      "PersonalBestSplitGameTime": "00:04:35.9377307",
      "PersonalBestSplitRealTime": "00:04:40.5323653",
      "BestSegmentGameTime": "00:04:35.9377307",
      "BestSegmentRealTime": "00:02:34.3763880"
    },
    {
      "Name": "Hydroponics",
      "PersonalBestSplitGameTime": "00:08:22.0621261",
      "PersonalBestSplitRealTime": "00:08:28.8510367",
      "BestSegmentGameTime": "00:08:22.0621261",
      "BestSegmentRealTime": "00:03:47.6537393"
    },
    {
      "Name": "Recreational",
      "PersonalBestSplitGameTime": "00:08:33.6185128",
      "PersonalBestSplitRealTime": "00:08:40.7885421",
      "BestSegmentGameTime": "00:08:33.6185128",
      "BestSegmentRealTime": "00:00:11.0787140"
    },
    {
      "Name": "Command",
      "PersonalBestSplitGameTime": "00:09:01.8323724",
      "PersonalBestSplitRealTime": "00:09:09.3646386",
      "BestSegmentGameTime": "00:09:01.8323724",
      "BestSegmentRealTime": "00:00:27.1045285"
    },
    {
      "Name": "Rickenbacker Pod 1",
      "PersonalBestSplitGameTime": "00:10:40.5861799",
      "PersonalBestSplitRealTime": "00:10:48.5560655",
      "BestSegmentGameTime": "00:10:40.5861799",
      "BestSegmentRealTime": "00:01:36.3133281"
    },
    {
      "Name": "Rickenbacker Pod 2",
      "PersonalBestSplitGameTime": "00:11:05.4470587",
      "PersonalBestSplitRealTime": "00:11:13.7193638",
      "BestSegmentGameTime": "00:11:05.4470587",
      "BestSegmentRealTime": "00:00:23.2688347"
    },
    {
      "Name": "Rickenbacker Bridge",
      "PersonalBestSplitGameTime": "00:11:25.0901301",
      "PersonalBestSplitRealTime": "00:11:33.7208890",
      "BestSegmentGameTime": "00:11:25.0901301",
      "BestSegmentRealTime": "00:00:20.0015252"
    },
    {
      "Name": "Body of The Many",
      "PersonalBestSplitGameTime": "00:12:15.5961901",
      "PersonalBestSplitRealTime": "00:12:26.7599141",
      "BestSegmentGameTime": "00:12:15.5961901",
      "BestSegmentRealTime": "00:00:32.7171428"
    },
    {
      "Name": "Where Am I?",
      "PersonalBestSplitGameTime": "00:12:52.3333952",
      "PersonalBestSplitRealTime": "00:13:04.2800582",
      "BestSegmentGameTime": "00:12:52.3333952",
      "BestSegmentRealTime": "00:00:31.4075272"
    }
  ],
  "SplitCount": 11,
  "TimingMethod": 1,
  "GameName": "System Shock 2",
  "Category": "Any%",
  "SubCategory": {},
  "Platform": "PC",
  "UsesEmulator": false,
  "Variables": {},
  "SplitPath": "F:\\OneDrive\\Dokumenty\\Stream\\splits\\systemshock2\\System Shock 2 - Any%.lss",
  "URL_Leaderboard": "https://www.speedrun.com/systemshock2?h=Any%25&x=jdrp5n26",
  "EventType": "OnSplitsRunUpdate"
}
```

## Running / Ended / Paused
```json
{
  "Phase": "Running",
  "AutosplitterPresent": false,
  "AttemptCount": 369,
  "Offset": "00:00:00",
  "CurrentRealTime": "00:00:16.5468464",
  "CurrentGameTime": "00:00:00",
  "LoadTimes": "00:00:00",
  "CurrentSplit": {
    "Name": "Earth",
    "PersonalBestSplitGameTime": "00:00:20.0688602",
    "PersonalBestSplitRealTime": "00:00:20.4786626",
    "BestSegmentGameTime": "00:00:20.0688602",
    "BestSegmentRealTime": "00:00:20.4786626"
  },
  "CurrentSplitIndex": 0,
  "Splits": [
    {
      "Name": "Earth",
      "PersonalBestSplitGameTime": "00:00:20.0688602",
      "PersonalBestSplitRealTime": "00:00:20.4786626",
      "BestSegmentGameTime": "00:00:20.0688602",
      "BestSegmentRealTime": "00:00:00.4859959"
    },
    {
      "Name": "(12451) Space Station + MedSci",
      "PersonalBestSplitGameTime": "00:02:02.0243168",
      "PersonalBestSplitRealTime": "00:02:06.1559773",
      "BestSegmentGameTime": "00:02:02.0243168",
      "BestSegmentRealTime": "00:01:42.1877097"
    },
    {
      "Name": "(34760) Enginnering",
      "PersonalBestSplitGameTime": "00:04:35.9377307",
      "PersonalBestSplitRealTime": "00:04:40.5323653",
      "BestSegmentGameTime": "00:04:35.9377307",
      "BestSegmentRealTime": "00:02:34.3763880"
    },
    {
      "Name": "Hydroponics",
      "PersonalBestSplitGameTime": "00:08:22.0621261",
      "PersonalBestSplitRealTime": "00:08:28.8510367",
      "BestSegmentGameTime": "00:08:22.0621261",
      "BestSegmentRealTime": "00:03:47.6537393"
    },
    {
      "Name": "Recreational",
      "PersonalBestSplitGameTime": "00:08:33.6185128",
      "PersonalBestSplitRealTime": "00:08:40.7885421",
      "BestSegmentGameTime": "00:08:33.6185128",
      "BestSegmentRealTime": "00:00:11.0787140"
    },
    {
      "Name": "Command",
      "PersonalBestSplitGameTime": "00:09:01.8323724",
      "PersonalBestSplitRealTime": "00:09:09.3646386",
      "BestSegmentGameTime": "00:09:01.8323724",
      "BestSegmentRealTime": "00:00:27.1045285"
    },
    {
      "Name": "Rickenbacker Pod 1",
      "PersonalBestSplitGameTime": "00:10:40.5861799",
      "PersonalBestSplitRealTime": "00:10:48.5560655",
      "BestSegmentGameTime": "00:10:40.5861799",
      "BestSegmentRealTime": "00:01:36.3133281"
    },
    {
      "Name": "Rickenbacker Pod 2",
      "PersonalBestSplitGameTime": "00:11:05.4470587",
      "PersonalBestSplitRealTime": "00:11:13.7193638",
      "BestSegmentGameTime": "00:11:05.4470587",
      "BestSegmentRealTime": "00:00:23.2688347"
    },
    {
      "Name": "Rickenbacker Bridge",
      "PersonalBestSplitGameTime": "00:11:25.0901301",
      "PersonalBestSplitRealTime": "00:11:33.7208890",
      "BestSegmentGameTime": "00:11:25.0901301",
      "BestSegmentRealTime": "00:00:20.0015252"
    },
    {
      "Name": "Body of The Many",
      "PersonalBestSplitGameTime": "00:12:15.5961901",
      "PersonalBestSplitRealTime": "00:12:26.7599141",
      "BestSegmentGameTime": "00:12:15.5961901",
      "BestSegmentRealTime": "00:00:32.7171428"
    },
    {
      "Name": "Where Am I?",
      "PersonalBestSplitGameTime": "00:12:52.3333952",
      "PersonalBestSplitRealTime": "00:13:04.2800582",
      "BestSegmentGameTime": "00:12:52.3333952",
      "BestSegmentRealTime": "00:00:31.4075272"
    }
  ],
  "SplitCount": 11,
  "TimingMethod": 1,
  "GameName": "System Shock 2",
  "Category": "Any%",
  "SubCategory": {},
  "Platform": "PC",
  "UsesEmulator": false,
  "Variables": {},
  "SplitPath": "F:\\OneDrive\\Dokumenty\\Stream\\splits\\systemshock2\\System Shock 2 - Any%.lss",
  "URL_Leaderboard": "https://www.speedrun.com/systemshock2?h=Any%25&x=jdrp5n26",
  "EventType": "OnSplitsRunUpdate"
}
```