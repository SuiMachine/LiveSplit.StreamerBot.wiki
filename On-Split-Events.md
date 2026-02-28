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
  "EventType": "OnGreenSplit"
  "LastSplitTime": "00:00:00.9489494",
  "LastSplitGameTime": "00:00:00.9489494",
  "LastSplitRealTime": "00:00:00.9489494",
  "SplitTimeDifference": "00:00:52.6424225",
  "PreviousSplitName": "-Liberty Island",
  "CurrentSplitName": "-Unatco HQ",
  "CurrentSplitIndex": 1,
  "WasLastSplitGold": true,
}
```

This gets converted in StreamerBot to following arguments:
| Argument                            |  Data                                  |
|-------------------------------------|----------------------------------------|
|  `%LS.EventType%`                   |  OnGreenSplit                          |
|  `%LS.LastSplitTime%`               |  00:00:00.9489494                      |
|  `%LS.LastSplitGameTimeSeconds%`    |  0.9489494                             |
|  `%LS.LastSplitGameTime%`           |  00:00:00.9489494                      |
|  `%LS.LastSplitRealTimeSeconds%`    |  0.9489494                             |
|  `%LS.LastSplitRealTime%`           |  00:00:00.9489494                      |
|  `%LS.SplitTimeDifferenceSeconds%`  |  52.6424225                            |
|  `%LS.SplitTimeDifference%`         |  00:00:52.6424225                      |
|  `%LS.PreviousSplitName%`           |  -Liberty Island                       |
|  `%LS.CurrentSplitName%`            |  -Unatco HQ                            |
|  `%LS.CurrentSplitIndex%`           |  1                                     |
|  `%LS.WasLastSplitGold%`            |  True                                  |

To explain:

<img width="286" height="519" alt="obraz" src="https://github.com/user-attachments/assets/08f4f4d3-ab7f-422f-a7e9-317948da84d8" />

We'll receive results like this splitting on Liberty Island. Thus `%LS.PreviousSplitName%` contains the name of the split we have just finished, while `%LS.CurrentSplitName%` the name of the split we have just started. Not that `%LS.LastSplitTime%` uses a current comparison timer set in LiveSplit under `Compare Against ->` context menu.

Furthermore - worth of note might be `%LS.WasLastSplitGold%` variable which indicates whatever or not the split we have just completed was a best segment or not.

# OnGreenSplit
This is run when you complete the split ahead of _**Personal Best**_ pace - worth of note, we use _**Personal Best**_ loosely in here, as what we compare against is defined under `Compare Against ->` context menu.

As mentioned before there can be additional differentiation made based using `%LS.WasLastSplitGold%` variable to differentiate just Green split from Gold split. There is no variable for whatever whatever a time was lost or not. It will be added in the future depending on whatever this component is used.

# OnRedSplit
This is run when you complete the split behind the _**Personal Best**_ pace. Like mentioned before _**Personal Best**_ is used loosely in here.

`%LS.WasLastSplitGold%` variable can be used as well to figure out whatever despite being behind the PB the player has finished the split with best split or not.

# OnRunFinishedWithPB
This event is identical to [OnGreenSplit](#OnGreenSplit), but used when completing the run.

# OnRunFinishedWithoutPB
This event is identical to [OnRedSplit](#OnRedSplit), but used when completing the run.

# OnSkipSplit
This event is used when the player skips a split. `%LS.WasLastSplitGold%` is always false in here.

# OnUndoSplit
This event is used when the player undoes a split. `%LS.WasLastSplitGold%` is always false in here.