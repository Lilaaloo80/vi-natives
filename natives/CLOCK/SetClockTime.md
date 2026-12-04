---
ns: CLOCK
confidence: verified-high
---
## SET_CLOCK_TIME

```c
// 0x04D21127C5AD3A60
void SET_CLOCK_TIME(int hour, int minute, int second, BOOL p3);
```

Sets the in-game clock to an hour, minute and second. The time changes at once and keeps running from there.

Lighting follows on the next frames, but the camera's exposure adapts over a few seconds: right after a jump from night to midday the picture is overexposed for a moment.

## Parameters
* **hour**: Hour, 0 to 23.
* **minute**: Minute, 0 to 59.
* **second**: Second, 0 to 59.
* **p3**: Always false in the game's scripts. true also sets the time at once; no difference was seen.

## Examples
Jump to half past three in the morning:

```lua
SetClockTime(3, 30, 0, false)
print(('Clock set to %02d:%02d'):format(GetClockHours(), GetClockMinutes()))
```

## Research
```json
{
 "rva": "0x03CD69A0",
 "calls": 158,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x3A52C59FFB2DEED8 (SET_CLOCK_TIME)"
}
```
