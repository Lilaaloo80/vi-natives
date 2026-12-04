---
ns: MISC
confidence: verified-high
---
## _GET_GAME_TIMER_NON_SCALED_CLIPPED

```c
// 0xDEFC528DB7C473AB
int _GET_GAME_TIMER_NON_SCALED_CLIPPED();
```

Returns a millisecond timer as a signed 32-bit integer that keeps running at real speed when the game's time scale is changed.

### Behaviour

The native takes no argument. At the normal time scale it returns the same value as `GET_GAME_TIMER` (measured: the two differed by exactly the elapsed time between two reads of the same loop). When `SET_TIME_SCALE` slows the game to 0.2, `GET_GAME_TIMER` advanced by about 200 ms over a one second `Wait`, while this timer advanced by about 1000 ms.

### Uncertain

The 'clipped' part of the name was not observed: no clamping or wrap-around was seen in any run, and the handler only reads a 32-bit counter and returns it sign-extended. It stalls together with the frame counter when the game is not rendering.

### Usage

Scripts use it for deadlines that must not stretch with slow motion, for example `_GET_GAME_TIMER_NON_SCALED_CLIPPED() + 5000` stored for a later comparison.

## Return value
The current non-scaled game time in milliseconds (signed 32-bit integer).

## Examples
Wait half a second of unscaled time

```lua
local startTime = GetGameTimerNonScaledClipped()
local deadline = startTime + 500
while GetGameTimerNonScaledClipped() < deadline do
    Wait(0)
end
local elapsed = GetGameTimerNonScaledClipped() - startTime
print(('Waited %d ms of real game time'):format(elapsed))
```

## Research
```json
{
 "rva": "0x03E857D0",
 "calls": 5485,
 "arg_cells": 0,
 "return_cells": 1
}
```
