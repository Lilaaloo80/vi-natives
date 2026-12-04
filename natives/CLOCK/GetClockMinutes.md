---
ns: CLOCK
confidence: verified-high
---
## GET_CLOCK_MINUTES

```c
// 0x47DC2440B1E9DDCE
int GET_CLOCK_MINUTES();
```

Returns the minute of the current in-game hour, from 0 to 59.

It reads the same clock as `GET_CLOCK_HOURS` and `GET_CLOCK_SECONDS`, so the three form a consistent time of day. Scripts often compute `GET_CLOCK_HOURS() * 60 + GET_CLOCK_MINUTES()` to compare against a window in minutes since midnight.

### Clock speed
Measured over one real second, the clock advanced by 24 in-game seconds, i.e. one in-game minute lasts 2.5 real seconds at the default clock rate. The value only changes when the seconds wrap from 59 to 0 (checked over 4.5 s of per-frame sampling, see `GET_CLOCK_SECONDS`). Its behaviour while the clock is paused was not tested.

## Return value
The current minute, an integer from 0 to 59.

## Examples
Print the in-game time as HH:MM

```lua
local hours = GetClockHours()
local minutes = GetClockMinutes()
print(('Game time is %02d:%02d'):format(hours, minutes))
```

## Research
```json
{
 "rva": "0x03CD0E60",
 "calls": 337,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x4E162231B823DBBF (GET_CLOCK_MINUTES)"
}
```
