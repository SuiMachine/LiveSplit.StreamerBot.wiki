This action can have a huge amount of arguments depending on amount of splits used. On C# side it relies on `Event_SplitData` data type. It can work in 2 different modes - one where it provides fields that changed, other when all data is sent. Here is an example data that can be received:

```json
{
  "GameName": "SiN Episodes: Emergence",
  "Category": "Any%",
  "AutosplitterPresent": true,
  "AttemptCount": 351,
  "Offset": "00:00:00",
  "Splits": [
    {
      "Name": "Get inside",
      "PersonalBestSplitGameTime": "00:04:34.3650000",
      "PersonalBestSplitRealTime": "00:05:05.6508313",
      "BestSegmentGameTime": "00:04:34.3650000",
      "BestSegmentRealTime": "00:04:38.5724272"
    },
    {
      "Name": "Piss break",
      "PersonalBestSplitGameTime": "00:12:44.1750000",
      "PersonalBestSplitRealTime": "00:13:23.6174236",
      "BestSegmentGameTime": "00:12:44.1750000",
      "BestSegmentRealTime": "00:07:26.4278923"
    },
    {
      "Name": "Rollin' with ayaya",
      "PersonalBestSplitGameTime": "00:16:37.4850000",
      "PersonalBestSplitRealTime": "00:17:19.3008934",
      "BestSegmentGameTime": "00:16:37.4850000",
      "BestSegmentRealTime": "00:03:37.5847005"
    },
    {
      "Name": "Elevator",
      "PersonalBestSplitGameTime": "00:23:04.8450000",
      "PersonalBestSplitRealTime": "00:23:49.4539322",
      "BestSegmentGameTime": "00:23:04.8450000",
      "BestSegmentRealTime": "00:06:16.7780604"
    },
    {
      "Name": "On the way up",
      "PersonalBestSplitGameTime": "00:25:15.6900000",
      "PersonalBestSplitRealTime": "00:26:01.1951490",
      "BestSegmentGameTime": "00:25:15.6900000",
      "BestSegmentRealTime": "00:02:11.7412168"
    },
    {
      "Name": "The End",
      "PersonalBestSplitGameTime": "00:28:05.9550000",
      "PersonalBestSplitRealTime": "00:28:52.6761706",
      "BestSegmentGameTime": "00:28:05.9550000",
      "BestSegmentRealTime": "00:02:51.4810216"
    }
  ],
  "SplitCount": 6,
  "EventType": "OnSplitsUpdated"
}
```

Which then gets flattened to following arguments, so they can be processed using sub actions:
|  Argument                                           |  Data                                  |
|-----------------------------------------------------|----------------------------------------|
|  `%LS.EventType%`                                   |  OnSplitsUpdated                       |
|  `%LS.GameName%`                                    |  SiN Episodes: Emergence               |
|  `%LS.Category%`                                    |  Any%                                  |
|  `%LS.AutosplitterPresent%`                         |  True                                  |
|  `%LS.AttemptCount%`                                |  351                                   |
|  `%LS.OffsetSeconds%`                               |  0                                     |
|  `%LS.Offset%`                                      |  00:00:00                              |
|  `%LS.Splits[0].Name%`                              |  Get inside                            |
|  `%LS.Splits[0].PersonalBestSplitGameTimeSeconds%`  |  274,365                               |
|  `%LS.Splits[0].PersonalBestSplitGameTime%`         |  00:04:34.3650000                      |
|  `%LS.Splits[0].PersonalBestSplitRealTimeSeconds%`  |  305,6508313                           |
|  `%LS.Splits[0].PersonalBestSplitRealTime%`         |  00:05:05.6508313                      |
|  `%LS.Splits[0].BestSegmentGameTimeSeconds%`        |  274,365                               |
|  `%LS.Splits[0].BestSegmentGameTime%`               |  00:04:34.3650000                      |
|  `%LS.Splits[0].BestSegmentRealTimeSeconds%`        |  278,5724272                           |
|  `%LS.Splits[0].BestSegmentRealTime%`               |  00:04:38.5724272                      |
|  `%LS.Splits[1].Name%`                              |  Piss break                            |
|  `%LS.Splits[1].PersonalBestSplitGameTimeSeconds%`  |  764,175                               |
|  `%LS.Splits[1].PersonalBestSplitGameTime%`         |  00:12:44.1750000                      |
|  `%LS.Splits[1].PersonalBestSplitRealTimeSeconds%`  |  803,6174236                           |
|  `%LS.Splits[1].PersonalBestSplitRealTime%`         |  00:13:23.6174236                      |
|  `%LS.Splits[1].BestSegmentGameTimeSeconds%`        |  764,175                               |
|  `%LS.Splits[1].BestSegmentGameTime%`               |  00:12:44.1750000                      |
|  `%LS.Splits[1].BestSegmentRealTimeSeconds%`        |  446,4278923                           |
|  `%LS.Splits[1].BestSegmentRealTime%`               |  00:07:26.4278923                      |
|  `%LS.Splits[2].Name%`                              |  Rollin' with ayaya                    |
|  `%LS.Splits[2].PersonalBestSplitGameTimeSeconds%`  |  997,485                               |
|  `%LS.Splits[2].PersonalBestSplitGameTime%`         |  00:16:37.4850000                      |
|  `%LS.Splits[2].PersonalBestSplitRealTimeSeconds%`  |  1039,3008934                          |
|  `%LS.Splits[2].PersonalBestSplitRealTime%`         |  00:17:19.3008934                      |
|  `%LS.Splits[2].BestSegmentGameTimeSeconds%`        |  997,485                               |
|  `%LS.Splits[2].BestSegmentGameTime%`               |  00:16:37.4850000                      |
|  `%LS.Splits[2].BestSegmentRealTimeSeconds%`        |  217,5847005                           |
|  `%LS.Splits[2].BestSegmentRealTime%`               |  00:03:37.5847005                      |
|  `%LS.Splits[3].Name%`                              |  Elevator                              |
|  `%LS.Splits[3].PersonalBestSplitGameTimeSeconds%`  |  1384,845                              |
|  `%LS.Splits[3].PersonalBestSplitGameTime%`         |  00:23:04.8450000                      |
|  `%LS.Splits[3].PersonalBestSplitRealTimeSeconds%`  |  1429,4539322                          |
|  `%LS.Splits[3].PersonalBestSplitRealTime%`         |  00:23:49.4539322                      |
|  `%LS.Splits[3].BestSegmentGameTimeSeconds%`        |  1384,845                              |
|  `%LS.Splits[3].BestSegmentGameTime%`               |  00:23:04.8450000                      |
|  `%LS.Splits[3].BestSegmentRealTimeSeconds%`        |  376,7780604                           |
|  `%LS.Splits[3].BestSegmentRealTime%`               |  00:06:16.7780604                      |
|  `%LS.Splits[4].Name%`                              |  On the way up                         |
|  `%LS.Splits[4].PersonalBestSplitGameTimeSeconds%`  |  1515,69                               |
|  `%LS.Splits[4].PersonalBestSplitGameTime%`         |  00:25:15.6900000                      |
|  `%LS.Splits[4].PersonalBestSplitRealTimeSeconds%`  |  1561,195149                           |
|  `%LS.Splits[4].PersonalBestSplitRealTime%`         |  00:26:01.1951490                      |
|  `%LS.Splits[4].BestSegmentGameTimeSeconds%`        |  1515,69                               |
|  `%LS.Splits[4].BestSegmentGameTime%`               |  00:25:15.6900000                      |
|  `%LS.Splits[4].BestSegmentRealTimeSeconds%`        |  131,7412168                           |
|  `%LS.Splits[4].BestSegmentRealTime%`               |  00:02:11.7412168                      |
|  `%LS.Splits[5].Name%`                              |  The End                               |
|  `%LS.Splits[5].PersonalBestSplitGameTimeSeconds%`  |  1685,955                              |
|  `%LS.Splits[5].PersonalBestSplitGameTime%`         |  00:28:05.9550000                      |
|  `%LS.Splits[5].PersonalBestSplitRealTimeSeconds%`  |  1732,6761706                          |
|  `%LS.Splits[5].PersonalBestSplitRealTime%`         |  00:28:52.6761706                      |
|  `%LS.Splits[5].BestSegmentGameTimeSeconds%`        |  1685,955                              |
|  `%LS.Splits[5].BestSegmentGameTime%`               |  00:28:05.9550000                      |
|  `%LS.Splits[5].BestSegmentRealTimeSeconds%`        |  171,4810216                           |
|  `%LS.Splits[5].BestSegmentRealTime%`               |  00:02:51.4810216                      |
|  `%LS.SplitCount%`                                  |  6                                     |

Caution: As stated earlier, this action may receive also only fields that changed. Keep that in mind. **"Changes only" is subject to change** as even though it reduces the amount of data that needs to be processed it adds a lot code complexity that is especially bad with sub-actions.

# Example use case
* Change channel game and title based on splits:
<img width="663" height="199" alt="obraz" src="https://github.com/user-attachments/assets/a25dd265-fd2a-4e5c-9d0e-247da46853ec" />