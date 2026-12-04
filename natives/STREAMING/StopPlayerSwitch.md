---
ns: STREAMING
confidence: verified-descriptive
---
## STOP_PLAYER_SWITCH

```c
// 0xF96536DD12A0B022
void STOP_PLAYER_SWITCH();
```

Ends the player switch that is currently running, if any. It does nothing when no switch is in progress.

### Notes
Scripts always call it inside an `IsPlayerSwitchInProgress()` check. It takes no argument.

The handler tests the in-progress flag first; when it is set, it clears it and lets the active switch object tear down, so `IsPlayerSwitchInProgress()` reads false afterwards (from the code, not observed).

### Not verified
Only the no-op case was run: with no switch in progress, calling it (guarded or not) changed nothing, the screen stayed faded in and the player stayed in place. The effect on a running switch (camera, character, fade state) was not observed, because no switch can be started safely from a test (`StartPlayerSwitch` was not run).

## Examples
Stop a player switch if one is running

```lua
local wasInProgress = IsPlayerSwitchInProgress()
if wasInProgress then
    StopPlayerSwitch()
end
print(('Switch was running: %s, now: %s'):format(tostring(wasInProgress), tostring(IsPlayerSwitchInProgress())))
```

## Research
```json
{
 "rva": "0x04464E70",
 "calls": 13,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0 args, void: 14447bda0 runs 14265ad30 only when 1451ed070() is true; every script call sits inside if (IS_PLAYER_SWITCH_IN_PROGRESS()); GTA V STOP_PLAYER_SWITCH (void, no args) sorts in STAT_ID_SET_INT..SUBMIT_SCRIPT_EVENT after the 0xB42B slot and is not taken"
}
```
