---
ns: MISC
confidence: verified-high
---
## GET_GAME_TIMER

```c
// 0x582C0998B0981713
int GET_GAME_TIMER();
```

Returns the game clock in milliseconds as a signed 32-bit integer. It is scaled by the game's time scale and does not advance while the game is paused.

### Behaviour

The native takes no argument and returns the current value of a signed 32-bit millisecond counter. Two calls made in the same frame return the same value, so it is a per-frame timestamp, not a high-resolution clock. The counter is scaled by `SET_TIME_SCALE`: with a time scale of 0.2, one real second of `Wait(1000)` advanced it by about 200 ms, while `_GET_GAME_TIMER_NON_SCALED_CLIPPED` advanced by about 1000 ms.

### Usage

Scripts use it to build deadlines (`GET_GAME_TIMER() + delay`) and compare against it later; the sum is often clamped with `max(..., 1)` so that 0 can mean 'no deadline' (for example stored in a decorator). Because the value is a signed 32-bit integer it wraps after about 24.8 days of uptime.

### Caveats

The counter stopped advancing (and so did the frame count) while the game window was not rendering; a loop waiting for a deadline would then never end. The unit and the pause behaviour were observed; the exact 32-bit wrap was not observed in game.

## Return value
The current game time in milliseconds (signed 32-bit integer), scaled by the time scale.

## Examples
Wait until a deadline has passed

```lua
local startTime = GetGameTimer()
local deadline = startTime + 500
while GetGameTimer() < deadline do
    Wait(0)
end
local elapsed = GetGameTimer() - startTime
print(('Waited %d ms of game time'):format(elapsed))
```

## Research
```json
{
 "rva": "0x03E85810",
 "calls": 13957,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x4F67E8ECA7D3F667 (GET_GAME_TIMER)"
}
```
