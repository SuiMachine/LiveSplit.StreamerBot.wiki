This action can have a huge amount of arguments depending on amount of splits used.

```json
{
  "AutosplitterPresent": true,
  "AttemptCount": 178,
  "Offset": "00:00:00",
  "Splits": [
    {
      "Name": "Intro",
      "PersonalBestSplitGameTime": "00:01:04.1873694",
      "PersonalBestSplitRealTime": "00:01:05.3686613",
      "BestSegmentGameTime": "00:01:04.1873694",
      "BestSegmentRealTime": "00:01:03.7757069"
    },
    {
      "Name": "Medical",
      "PersonalBestSplitGameTime": "00:03:29.7151093",
      "PersonalBestSplitRealTime": "00:03:48.8576337",
      "BestSegmentGameTime": "00:03:29.7151093",
      "BestSegmentRealTime": "00:02:38.4687127"
    },
    {
      "Name": "Research",
      "PersonalBestSplitGameTime": "00:06:00.2451719",
      "PersonalBestSplitRealTime": "00:06:27.5075957",
      "BestSegmentGameTime": "00:06:00.2451719",
      "BestSegmentRealTime": "00:02:35.6178140"
    },
    {
      "Name": "199 - Reactor",
      "PersonalBestSplitGameTime": "00:07:09.5101116",
      "PersonalBestSplitRealTime": "00:07:42.2533515",
      "BestSegmentGameTime": "00:07:09.5101116",
      "BestSegmentRealTime": "00:01:08.8359206"
    },
    {
      "Name": "Research (2)",
      "PersonalBestSplitGameTime": "00:08:06.3409793",
      "PersonalBestSplitRealTime": "00:08:43.3849901",
      "BestSegmentGameTime": "00:08:06.3409793",
      "BestSegmentRealTime": "00:00:57.0759210"
    },
    {
      "Name": "Maintenance",
      "PersonalBestSplitGameTime": "00:09:03.9159782",
      "PersonalBestSplitRealTime": "00:09:45.1742123",
      "BestSegmentGameTime": "00:09:03.9159782",
      "BestSegmentRealTime": "00:00:58.1647414"
    },
    {
      "Name": "Flight Deck",
      "PersonalBestSplitGameTime": "00:09:59.0466605",
      "PersonalBestSplitRealTime": "00:10:47.3657657",
      "BestSegmentGameTime": "00:09:59.0466605",
      "BestSegmentRealTime": "00:00:59.1412595"
    },
    {
      "Name": "Maintenance (2)",
      "PersonalBestSplitGameTime": "00:11:20.4300717",
      "PersonalBestSplitRealTime": "00:12:24.8731461",
      "BestSegmentGameTime": "00:11:20.4300717",
      "BestSegmentRealTime": "00:01:24.8214536"
    },
    {
      "Name": "Alpha Grove",
      "PersonalBestSplitGameTime": "00:12:46.7417902",
      "PersonalBestSplitRealTime": "00:14:09.5984248",
      "BestSegmentGameTime": "00:12:46.7417902",
      "BestSegmentRealTime": "00:01:27.4635822"
    },
    {
      "Name": "Delta Grove",
      "PersonalBestSplitGameTime": "00:13:49.2231878",
      "PersonalBestSplitRealTime": "00:15:19.3784876",
      "BestSegmentGameTime": "00:13:49.2231878",
      "BestSegmentRealTime": "00:01:07.7269920"
    },
    {
      "Name": "Beta Grove",
      "PersonalBestSplitGameTime": "00:15:48.0787341",
      "PersonalBestSplitRealTime": "00:17:45.4262817",
      "BestSegmentGameTime": "00:15:48.0787341",
      "BestSegmentRealTime": "00:02:11.6690044"
    },
    {
      "Name": "Executive",
      "PersonalBestSplitGameTime": "00:16:35.5611148",
      "PersonalBestSplitRealTime": "00:18:51.5769353",
      "BestSegmentGameTime": "00:16:35.5611148",
      "BestSegmentRealTime": "00:01:04.4850700"
    },
    {
      "Name": "Engineering",
      "PersonalBestSplitGameTime": "00:17:41.5739024",
      "PersonalBestSplitRealTime": "00:20:08.0428874",
      "BestSegmentGameTime": "00:17:41.5739024",
      "BestSegmentRealTime": "00:01:12.0590290"
    },
    {
      "Name": "Security",
      "PersonalBestSplitGameTime": "00:19:34.2408353",
      "PersonalBestSplitRealTime": "00:22:18.7296784",
      "BestSegmentGameTime": "00:19:34.2408353",
      "BestSegmentRealTime": "00:02:02.4297257"
    },
    {
      "Name": "Bridge",
      "PersonalBestSplitGameTime": "00:21:04.6816499",
      "PersonalBestSplitRealTime": "00:23:58.9758819",
      "BestSegmentGameTime": "00:21:04.6816499",
      "BestSegmentRealTime": "00:01:40.2462035"
    },
    {
      "Name": "Boring Cyberspace",
      "PersonalBestSplitGameTime": "00:25:58.7730368",
      "PersonalBestSplitRealTime": "00:28:54.5116901",
      "BestSegmentGameTime": "00:25:58.7730368",
      "BestSegmentRealTime": "00:04:50.5607435"
    }
  ],
  "SplitCount": 16,
  "GameName": "System Shock (Remake)",
  "Category": "Any%",
  "Platform": "",
  "UsesEmulator": false,
  "SplitPath": "F:\\OneDrive\\Dokumenty\\Stream\\splits\\system_shock\\System Shock (Remake) - Any%.lss",
  "Variables": {
    "Version": "Pre 1.2"
  },
  "EventType": "OnSplitsUpdated"
}
```

Which then gets flattened to following arguments, so they can be processed using sub actions:
| Argument                                             | Data                                                                                |
|------------------------------------------------------|-------------------------------------------------------------------------------------|
| "`%LS.AutosplitterPresent%`"                         | "True"                                                                              |
| "`%LS.AttemptCount%`"                                | "178"                                                                               |
| "`%LS.OffsetSeconds%`"                               | "0"                                                                                 |
| "`%LS.Offset%`"                                      | "00:00:00"                                                                          |
| "`%LS.Splits[0].Name%`"                              | "Intro"                                                                             |
| "`%LS.Splits[0].PersonalBestSplitGameTimeSeconds%`"  | "64.1873694"                                                                        |
| "`%LS.Splits[0].PersonalBestSplitGameTime%`"         | "00:01:04.1873694"                                                                  |
| "`%LS.Splits[0].PersonalBestSplitRealTimeSeconds%`"  | "65.3686613"                                                                        |
| "`%LS.Splits[0].PersonalBestSplitRealTime%`"         | "00:01:05.3686613"                                                                  |
| "`%LS.Splits[0].BestSegmentGameTimeSeconds%`"        | "64.1873694"                                                                        |
| "`%LS.Splits[0].BestSegmentGameTime%`"               | "00:01:04.1873694"                                                                  |
| "`%LS.Splits[0].BestSegmentRealTimeSeconds%`"        | "63.7757069"                                                                        |
| "`%LS.Splits[0].BestSegmentRealTime%`"               | "00:01:03.7757069"                                                                  |
| "`%LS.Splits[1].Name%`"                              | "Medical"                                                                           |
| "`%LS.Splits[1].PersonalBestSplitGameTimeSeconds%`"  | "209.7151093"                                                                       |
| "`%LS.Splits[1].PersonalBestSplitGameTime%`"         | "00:03:29.7151093"                                                                  |
| "`%LS.Splits[1].PersonalBestSplitRealTimeSeconds%`"  | "228.8576337"                                                                       |
| "`%LS.Splits[1].PersonalBestSplitRealTime%`"         | "00:03:48.8576337"                                                                  |
| "`%LS.Splits[1].BestSegmentGameTimeSeconds%`"        | "209.7151093"                                                                       |
| "`%LS.Splits[1].BestSegmentGameTime%`"               | "00:03:29.7151093"                                                                  |
| "`%LS.Splits[1].BestSegmentRealTimeSeconds%`"        | "158.4687127"                                                                       |
| "`%LS.Splits[1].BestSegmentRealTime%`"               | "00:02:38.4687127"                                                                  |
| "`%LS.Splits[2].Name%`"                              | "Research"                                                                          |
| "`%LS.Splits[2].PersonalBestSplitGameTimeSeconds%`"  | "360.2451719"                                                                       |
| "`%LS.Splits[2].PersonalBestSplitGameTime%`"         | "00:06:00.2451719"                                                                  |
| "`%LS.Splits[2].PersonalBestSplitRealTimeSeconds%`"  | "387.5075957"                                                                       |
| "`%LS.Splits[2].PersonalBestSplitRealTime%`"         | "00:06:27.5075957"                                                                  |
| "`%LS.Splits[2].BestSegmentGameTimeSeconds%`"        | "360.2451719"                                                                       |
| "`%LS.Splits[2].BestSegmentGameTime%`"               | "00:06:00.2451719"                                                                  |
| "`%LS.Splits[2].BestSegmentRealTimeSeconds%`"        | "155.617814"                                                                        |
| "`%LS.Splits[2].BestSegmentRealTime%`"               | "00:02:35.6178140"                                                                  |
| "`%LS.Splits[3].Name%`"                              | "199 - Reactor"                                                                     |
| "`%LS.Splits[3].PersonalBestSplitGameTimeSeconds%`"  | "429.5101116"                                                                       |
| "`%LS.Splits[3].PersonalBestSplitGameTime%`"         | "00:07:09.5101116"                                                                  |
| "`%LS.Splits[3].PersonalBestSplitRealTimeSeconds%`"  | "462.2533515"                                                                       |
| "`%LS.Splits[3].PersonalBestSplitRealTime%`"         | "00:07:42.2533515"                                                                  |
| "`%LS.Splits[3].BestSegmentGameTimeSeconds%`"        | "429.5101116"                                                                       |
| "`%LS.Splits[3].BestSegmentGameTime%`"               | "00:07:09.5101116"                                                                  |
| "`%LS.Splits[3].BestSegmentRealTimeSeconds%`"        | "68.8359206"                                                                        |
| "`%LS.Splits[3].BestSegmentRealTime%`"               | "00:01:08.8359206"                                                                  |
| "`%LS.Splits[4].Name%`"                              | "Research (2)"                                                                      |
| "`%LS.Splits[4].PersonalBestSplitGameTimeSeconds%`"  | "486.3409793"                                                                       |
| "`%LS.Splits[4].PersonalBestSplitGameTime%`"         | "00:08:06.3409793"                                                                  |
| "`%LS.Splits[4].PersonalBestSplitRealTimeSeconds%`"  | "523.3849901"                                                                       |
| "`%LS.Splits[4].PersonalBestSplitRealTime%`"         | "00:08:43.3849901"                                                                  |
| "`%LS.Splits[4].BestSegmentGameTimeSeconds%`"        | "486.3409793"                                                                       |
| "`%LS.Splits[4].BestSegmentGameTime%`"               | "00:08:06.3409793"                                                                  |
| "`%LS.Splits[4].BestSegmentRealTimeSeconds%`"        | "57.075921"                                                                         |
| "`%LS.Splits[4].BestSegmentRealTime%`"               | "00:00:57.0759210"                                                                  |
| "`%LS.Splits[5].Name%`"                              | "Maintenance"                                                                       |
| "`%LS.Splits[5].PersonalBestSplitGameTimeSeconds%`"  | "543.9159782"                                                                       |
| "`%LS.Splits[5].PersonalBestSplitGameTime%`"         | "00:09:03.9159782"                                                                  |
| "`%LS.Splits[5].PersonalBestSplitRealTimeSeconds%`"  | "585.1742123"                                                                       |
| "`%LS.Splits[5].PersonalBestSplitRealTime%`"         | "00:09:45.1742123"                                                                  |
| "`%LS.Splits[5].BestSegmentGameTimeSeconds%`"        | "543.9159782"                                                                       |
| "`%LS.Splits[5].BestSegmentGameTime%`"               | "00:09:03.9159782"                                                                  |
| "`%LS.Splits[5].BestSegmentRealTimeSeconds%`"        | "58.1647414"                                                                        |
| "`%LS.Splits[5].BestSegmentRealTime%`"               | "00:00:58.1647414"                                                                  |
| "`%LS.Splits[6].Name%`"                              | "Flight Deck"                                                                       |
| "`%LS.Splits[6].PersonalBestSplitGameTimeSeconds%`"  | "599.0466605"                                                                       |
| "`%LS.Splits[6].PersonalBestSplitGameTime%`"         | "00:09:59.0466605"                                                                  |
| "`%LS.Splits[6].PersonalBestSplitRealTimeSeconds%`"  | "647.3657657"                                                                       |
| "`%LS.Splits[6].PersonalBestSplitRealTime%`"         | "00:10:47.3657657"                                                                  |
| "`%LS.Splits[6].BestSegmentGameTimeSeconds%`"        | "599.0466605"                                                                       |
| "`%LS.Splits[6].BestSegmentGameTime%`"               | "00:09:59.0466605"                                                                  |
| "`%LS.Splits[6].BestSegmentRealTimeSeconds%`"        | "59.1412595"                                                                        |
| "`%LS.Splits[6].BestSegmentRealTime%`"               | "00:00:59.1412595"                                                                  |
| "`%LS.Splits[7].Name%`"                              | "Maintenance (2)"                                                                   |
| "`%LS.Splits[7].PersonalBestSplitGameTimeSeconds%`"  | "680.4300717"                                                                       |
| "`%LS.Splits[7].PersonalBestSplitGameTime%`"         | "00:11:20.4300717"                                                                  |
| "`%LS.Splits[7].PersonalBestSplitRealTimeSeconds%`"  | "744.8731461"                                                                       |
| "`%LS.Splits[7].PersonalBestSplitRealTime%`"         | "00:12:24.8731461"                                                                  |
| "`%LS.Splits[7].BestSegmentGameTimeSeconds%`"        | "680.4300717"                                                                       |
| "`%LS.Splits[7].BestSegmentGameTime%`"               | "00:11:20.4300717"                                                                  |
| "`%LS.Splits[7].BestSegmentRealTimeSeconds%`"        | "84.8214536"                                                                        |
| "`%LS.Splits[7].BestSegmentRealTime%`"               | "00:01:24.8214536"                                                                  |
| "`%LS.Splits[8].Name%`"                              | "Alpha Grove"                                                                       |
| "`%LS.Splits[8].PersonalBestSplitGameTimeSeconds%`"  | "766.7417902"                                                                       |
| "`%LS.Splits[8].PersonalBestSplitGameTime%`"         | "00:12:46.7417902"                                                                  |
| "`%LS.Splits[8].PersonalBestSplitRealTimeSeconds%`"  | "849.5984248"                                                                       |
| "`%LS.Splits[8].PersonalBestSplitRealTime%`"         | "00:14:09.5984248"                                                                  |
| "`%LS.Splits[8].BestSegmentGameTimeSeconds%`"        | "766.7417902"                                                                       |
| "`%LS.Splits[8].BestSegmentGameTime%`"               | "00:12:46.7417902"                                                                  |
| "`%LS.Splits[8].BestSegmentRealTimeSeconds%`"        | "87.4635822"                                                                        |
| "`%LS.Splits[8].BestSegmentRealTime%`"               | "00:01:27.4635822"                                                                  |
| "`%LS.Splits[9].Name%`"                              | "Delta Grove"                                                                       |
| "`%LS.Splits[9].PersonalBestSplitGameTimeSeconds%`"  | "829.2231878"                                                                       |
| "`%LS.Splits[9].PersonalBestSplitGameTime%`"         | "00:13:49.2231878"                                                                  |
| "`%LS.Splits[9].PersonalBestSplitRealTimeSeconds%`"  | "919.3784876"                                                                       |
| "`%LS.Splits[9].PersonalBestSplitRealTime%`"         | "00:15:19.3784876"                                                                  |
| "`%LS.Splits[9].BestSegmentGameTimeSeconds%`"        | "829.2231878"                                                                       |
| "`%LS.Splits[9].BestSegmentGameTime%`"               | "00:13:49.2231878"                                                                  |
| "`%LS.Splits[9].BestSegmentRealTimeSeconds%`"        | "67.726992"                                                                         |
| "`%LS.Splits[9].BestSegmentRealTime%`"               | "00:01:07.7269920"                                                                  |
| "`%LS.Splits[10].Name%`"                             | "Beta Grove"                                                                        |
| "`%LS.Splits[10].PersonalBestSplitGameTimeSeconds%`" | "948.0787341"                                                                       |
| "`%LS.Splits[10].PersonalBestSplitGameTime%`"        | "00:15:48.0787341"                                                                  |
| "`%LS.Splits[10].PersonalBestSplitRealTimeSeconds%`" | "1065.4262817"                                                                      |
| "`%LS.Splits[10].PersonalBestSplitRealTime%`"        | "00:17:45.4262817"                                                                  |
| "`%LS.Splits[10].BestSegmentGameTimeSeconds%`"       | "948.0787341"                                                                       |
| "`%LS.Splits[10].BestSegmentGameTime%`"              | "00:15:48.0787341"                                                                  |
| "`%LS.Splits[10].BestSegmentRealTimeSeconds%`"       | "131.6690044"                                                                       |
| "`%LS.Splits[10].BestSegmentRealTime%`"              | "00:02:11.6690044"                                                                  |
| "`%LS.Splits[11].Name%`"                             | "Executive"                                                                         |
| "`%LS.Splits[11].PersonalBestSplitGameTimeSeconds%`" | "995.5611148"                                                                       |
| "`%LS.Splits[11].PersonalBestSplitGameTime%`"        | "00:16:35.5611148"                                                                  |
| "`%LS.Splits[11].PersonalBestSplitRealTimeSeconds%`" | "1131.5769353"                                                                      |
| "`%LS.Splits[11].PersonalBestSplitRealTime%`"        | "00:18:51.5769353"                                                                  |
| "`%LS.Splits[11].BestSegmentGameTimeSeconds%`"       | "995.5611148"                                                                       |
| "`%LS.Splits[11].BestSegmentGameTime%`"              | "00:16:35.5611148"                                                                  |
| "`%LS.Splits[11].BestSegmentRealTimeSeconds%`"       | "64.48507"                                                                          |
| "`%LS.Splits[11].BestSegmentRealTime%`"              | "00:01:04.4850700"                                                                  |
| "`%LS.Splits[12].Name%`"                             | "Engineering"                                                                       |
| "`%LS.Splits[12].PersonalBestSplitGameTimeSeconds%`" | "1061.5739024"                                                                      |
| "`%LS.Splits[12].PersonalBestSplitGameTime%`"        | "00:17:41.5739024"                                                                  |
| "`%LS.Splits[12].PersonalBestSplitRealTimeSeconds%`" | "1208.0428874"                                                                      |
| "`%LS.Splits[12].PersonalBestSplitRealTime%`"        | "00:20:08.0428874"                                                                  |
| "`%LS.Splits[12].BestSegmentGameTimeSeconds%`"       | "1061.5739024"                                                                      |
| "`%LS.Splits[12].BestSegmentGameTime%`"              | "00:17:41.5739024"                                                                  |
| "`%LS.Splits[12].BestSegmentRealTimeSeconds%`"       | "72.059029"                                                                         |
| "`%LS.Splits[12].BestSegmentRealTime%`"              | "00:01:12.0590290"                                                                  |
| "`%LS.Splits[13].Name%`"                             | "Security"                                                                          |
| "`%LS.Splits[13].PersonalBestSplitGameTimeSeconds%`" | "1174.2408353"                                                                      |
| "`%LS.Splits[13].PersonalBestSplitGameTime%`"        | "00:19:34.2408353"                                                                  |
| "`%LS.Splits[13].PersonalBestSplitRealTimeSeconds%`" | "1338.7296784"                                                                      |
| "`%LS.Splits[13].PersonalBestSplitRealTime%`"        | "00:22:18.7296784"                                                                  |
| "`%LS.Splits[13].BestSegmentGameTimeSeconds%`"       | "1174.2408353"                                                                      |
| "`%LS.Splits[13].BestSegmentGameTime%`"              | "00:19:34.2408353"                                                                  |
| "`%LS.Splits[13].BestSegmentRealTimeSeconds%`"       | "122.4297257"                                                                       |
| "`%LS.Splits[13].BestSegmentRealTime%`"              | "00:02:02.4297257"                                                                  |
| "`%LS.Splits[14].Name%`"                             | "Bridge"                                                                            |
| "`%LS.Splits[14].PersonalBestSplitGameTimeSeconds%`" | "1264.6816499"                                                                      |
| "`%LS.Splits[14].PersonalBestSplitGameTime%`"        | "00:21:04.6816499"                                                                  |
| "`%LS.Splits[14].PersonalBestSplitRealTimeSeconds%`" | "1438.9758819"                                                                      |
| "`%LS.Splits[14].PersonalBestSplitRealTime%`"        | "00:23:58.9758819"                                                                  |
| "`%LS.Splits[14].BestSegmentGameTimeSeconds%`"       | "1264.6816499"                                                                      |
| "`%LS.Splits[14].BestSegmentGameTime%`"              | "00:21:04.6816499"                                                                  |
| "`%LS.Splits[14].BestSegmentRealTimeSeconds%`"       | "100.2462035"                                                                       |
| "`%LS.Splits[14].BestSegmentRealTime%`"              | "00:01:40.2462035"                                                                  |
| "`%LS.Splits[15].Name%`"                             | "Boring Cyberspace"                                                                 |
| "`%LS.Splits[15].PersonalBestSplitGameTimeSeconds%`" | "1558.7730368"                                                                      |
| "`%LS.Splits[15].PersonalBestSplitGameTime%`"        | "00:25:58.7730368"                                                                  |
| "`%LS.Splits[15].PersonalBestSplitRealTimeSeconds%`" | "1734.5116901"                                                                      |
| "`%LS.Splits[15].PersonalBestSplitRealTime%`"        | "00:28:54.5116901"                                                                  |
| "`%LS.Splits[15].BestSegmentGameTimeSeconds%`"       | "1558.7730368"                                                                      |
| "`%LS.Splits[15].BestSegmentGameTime%`"              | "00:25:58.7730368"                                                                  |
| "`%LS.Splits[15].BestSegmentRealTimeSeconds%`"       | "290.5607435"                                                                       |
| "`%LS.Splits[15].BestSegmentRealTime%`"              | "00:04:50.5607435"                                                                  |
| "`%LS.SplitCount%`"                                  | "16"                                                                                |
| "`%LS.GameName%`"                                    | "System Shock (Remake)"                                                             |
| "`%LS.Category%`"                                    | "Any%"                                                                              |
| "`%LS.Platform%`"                                    | ""                                                                                  |
| "`%LS.UsesEmulator%`"                                | "False"                                                                             |
| "`%LS.SplitPath%`"                                   | "F:\OneDrive\Dokumenty\Stream\splits\system_shock\System Shock (Remake) - Any%.lss" |
| "`%LS.Variables.Version%`"                           | "Pre 1.2"                                                                           |
| "`%LS.EventType%`"                                   | "OnSplitsUpdated"                                                                   |

# Example use case
* Change channel game and title based on splits:
<img width="663" height="199" alt="obraz" src="https://github.com/user-attachments/assets/a25dd265-fd2a-4e5c-9d0e-247da46853ec" />