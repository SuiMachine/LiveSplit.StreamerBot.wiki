On Split events can have many different variants and generally contain a fixed amount of arguments\*. These events are split into:
*   Split (pair):
    * `OnGreenSplit`
    * `OnRedSplit`
*   Run finished (pair):
    * `OnRunFinishedWithPB`
    * `OnRunFinishedWithoutPB`
*   Split corrections:
    * `OnSkipSplit`
    * `OnUndoSplit`

_\* - Undo can have certain arguments missing._

Below is a simple request that StreamerBot receives - this request will be identical for all cases with the exception of event type.
```json
{
  "LastSplitTime": "00:00:07.2677735",
  "LastSplitGameTime": "00:00:07.2677735",
  "LastSplitRealTime": "00:00:08.0215790",
  "SplitTimeDifference": "-00:00:46.3235984",
  "PreviousSplitName": "-Liberty Island",
  "CurrentSplitName": "-Unatco HQ",
  "CurrentSplitIndex": 1,
  "SegmentResult": "BestSegment",
  "EventType": "OnGreenSplit"
}
```

|  `Argument`                         |  Data          |
|-------------------------------------|----------------------------------------|
|  `%LS.LastSplitTime%`               |  00:00:07.2677735                      |
|  `%LS.LastSplitGameTimeSeconds%`    |  7.2677735                             |
|  `%LS.LastSplitGameTime%`           |  00:00:07.2677735                      |
|  `%LS.LastSplitRealTimeSeconds%`    |  8.021579                              |
|  `%LS.LastSplitRealTime%`           |  00:00:08.0215790                      |
|  `%LS.SplitTimeDifferenceSeconds%`  |  -46.3235984                           |
|  `%LS.SplitTimeDifference%`         |  -00:00:46.3235984                     |
|  `%LS.PreviousSplitName%`           |  -Liberty Island                       |
|  `%LS.CurrentSplitName%`            |  -Unatco HQ                            |
|  `%LS.CurrentSplitIndex%`           |  1                                     |
|  `%LS.SegmentResult%`               |  BestSegment                           |
|  `%LS.EventType%`                   |  OnGreenSplit                          |

To explain:

<img width="286" height="519" alt="obraz" src="https://github.com/user-attachments/assets/08f4f4d3-ab7f-422f-a7e9-317948da84d8" />

We'll receive results like this splitting on Liberty Island. Thus `%LS.PreviousSplitName%` contains the name of the split we have just finished, while `%LS.CurrentSplitName%` the name of the split we have just started. Note that `%LS.LastSplitTime%` uses a current comparison timer set in LiveSplit under `Compare Against ->` context menu.

Furthermore - worth of note might be `%LS.SegmentResult%` variable which indicates how we completed the segment with 3 options possible:
* `BestSegment` - also known as gold, where you've just managed to set a new best segment
* `SavedTime` - where you've managed to save time on the split comparing to PB, but didn't beat best segment time
* `LostTime` - where you've managed to loose time on the split comparing to PB

# OnGreenSplit
This is run when you complete the split ahead of _**Personal Best**_ pace - worth of note, we use _**Personal Best**_ loosely in here, as what we compare against is defined under `Compare Against ->` context menu.

As mentioned before there can be additional differentiation made based using `%LS.SegmentResult%` variable to differentiate between Gold, saturated green (saved time) and desaturated green (lost time).

# OnRedSplit
This is executed when you complete the split behind the _**Personal Best**_ pace. Like mentioned before _**Personal Best**_ is used loosely in here.

`%LS.SegmentResult%` variable can be used as well to figure out whatever between setting a new gold split, saving time (despite being PB pace) or loosing time.

# OnRunFinishedWithPB
This event is identical to [OnGreenSplit](#OnGreenSplit), but used when completing the run.

# OnRunFinishedWithoutPB
This event is identical to [OnRedSplit](#OnRedSplit), but used when completing the run.

# OnSkipSplit
This event is used when the player skips a split. `%LS.SegmentResult%` is not available in here.

# OnUndoSplit
This event is used when the player undoes a split. `%LS.SegmentResult%` is not available in here.