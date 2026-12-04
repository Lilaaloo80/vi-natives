---
ns: STREAMING
confidence: verified-descriptive
---
## IS_PLAYER_SWITCH_IN_PROGRESS

```c
// 0xAD6886E212DF34E0
BOOL IS_PLAYER_SWITCH_IN_PROGRESS();
```

Returns true while a player switch (the camera transition that swaps the controlled character) is running, false otherwise.

### Notes
Scripts call it before reading more about the switch (for example `GetPlayerSwitchType()` compared with 1 or 3), before stopping a switch with `StopPlayerSwitch()`, and as a guard that skips logic while a switch is running.

It takes no argument and has no side effect. The value is the in-progress flag byte of the active switch object; `StopPlayerSwitch` clears that byte.

### Not verified
Only the idle state was observed in the game: it returned false and stayed false over 0.5 s while the player was standing in the world. No switch was started (starting one would take over the camera and the character), so the true case is inferred from the code and the script usage, not seen.

## Return value
True while a player switch is in progress, false when none is running.

## Examples
Read whether a player switch is running

```lua
local inProgress = IsPlayerSwitchInProgress()
print(('Player switch in progress: %s'):format(tostring(inProgress)))
```

## Research
```json
{
 "rva": "0x0445FE00",
 "calls": 352,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xED20CB1F5297791D (IS_PLAYER_SWITCH_IN_PROGRESS)"
}
```
