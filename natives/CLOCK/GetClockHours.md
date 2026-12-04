---
ns: CLOCK
confidence: verified-high
---
## GET_CLOCK_HOURS

```c
// 0x3D4E6E6637D30DF7
int GET_CLOCK_HOURS();
```

Returns the hour of the in-game clock, from 0 to 23.

Scripts often combine it with `GET_CLOCK_MINUTES` as `hours * 60 + minutes` to compare the time of day with a window in minutes since midnight.

## Return value
The current hour, an integer from 0 to 23.

## Examples
Tell whether it is night in game:

```lua
local hour = GetClockHours()
local night = hour >= 21 or hour < 6
print(('%02d:00, %s'):format(hour, night and 'night' or 'day'))
```

## Research
```json
{
 "rva": "0x03CD0E10",
 "calls": 508,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0xC82CF208C2B19199 (GET_CLOCK_HOURS)"
}
```
