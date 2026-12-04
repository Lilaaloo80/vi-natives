---
ns: STREAMING
aliases: ["_FADE_IN_PLAYER_SWITCH"]
confidence: verified-descriptive
---
## ENABLE_SWITCH_PAUSE_BEFORE_DESCENT

```c
// 0x634900612E798E5C
void ENABLE_SWITCH_PAUSE_BEFORE_DESCENT();
```

Sets a flag on the player switch that is running, which by its name makes the switch pause before the camera descends to the new character. It does nothing when no switch is in progress.

### Notes
The only script call sits next to `SET_PLAYER_SWITCH_OUTRO` in the code that prepares the end of a switch. It takes no argument.

The handler tests the switch in-progress flag first. When a switch is running and an internal state byte is 1, it sets bit 0x40 in a switch flag byte (Ghidra reading of 0x14265C1B0).

### Not verified
Only the no-op case was run: with no switch in progress, calling it changed nothing (no switch started, screen still faded in, no fade running). What the flag does during a real switch was not observed, because no switch can be started safely from a test; the pause before the descent comes from the native's name.

## Examples
Call it only while a switch is running

```lua
local wasInProgress = IsPlayerSwitchInProgress()
if wasInProgress then
    EnableSwitchPauseBeforeDescent()
end
print(('Switch running: %s'):format(tostring(wasInProgress)))
```

## Research
```json
{
 "rva": "0x0445D5B0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "(): when a player switch is in progress (same checks as IS_SWITCH_READY_FOR_DESCENT) and the long-range switch flag 1476d4a88 is set, ORs 0x40 into the switch flags; called right after SET_PLAYER_SWITCH_OUTRO; official GTA V name, void() fits",
 "estimate": "STREAMING::_FADE_IN_PLAYER_SWITCH",
 "estimate_confidence": "low",
 "estimate_evidence": "confidence:low: (): when a player switch is in progress and 0x1476d4a88 is set, ORs 0x40 into the switch flags 0x1476d4a90 (14265c1b0); the setter side of the _CLEAR_HANDOFF_FLAG_ group; FADE_IN comes from the model, the order only"
}
```
