---
ns: CLOCK
confidence: verified-high
---
## GET_CLOCK_SECONDS

```c
// 0x9D4A0F7F49EFE541
int GET_CLOCK_SECONDS();
```

Returns the second of the current in-game minute, from 0 to 59.

The in-game clock runs fast: at the default clock rate it advances about 24 in-game seconds per real second (measured with `GET_GAME_TIMER` over one real second), so the value changes by roughly 24 from one second to the next and wraps from 59 to 0 about every 2.5 real seconds. Each wrap increments `GET_CLOCK_MINUTES` by one (checked over 4.5 s of per-frame sampling, 2 wraps, no inconsistency).

Scripts read it together with `GET_CLOCK_MINUTES` and `GET_CLOCK_HOURS` to build a full time of day, for example to store a timestamp. Its behaviour while the clock is paused was not tested.

## Return value
The current second, an integer from 0 to 59.

## Examples
Read the seconds of the in-game clock

```lua
local seconds = GetClockSeconds()
print(('Seconds on the in-game clock: %d'):format(seconds))
```

## Research
```json
{
 "rva": "0x03CD0F00",
 "calls": 192,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xB6101ABE62B5F080 (GET_CLOCK_SECONDS)"
}
```
