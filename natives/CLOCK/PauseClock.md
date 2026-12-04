---
ns: CLOCK
confidence: corroborated
---
## PAUSE_CLOCK

```c
// 0x6D40C881B2E5A6F3
void PAUSE_CLOCK(BOOL pause, BOOL unused);
```

Pauses or resumes the in-game clock. The first parameter is true to freeze the time of day and false to let it run.

### What the code does
The handler writes the first parameter to a global flag byte (the one `_IS_CLOCK_PAUSED` reads back) and then sets a bit in the object of the currently running game script. The second parameter is always 0 in scripts and is never read.

Scripts call it right after `SET_CLOCK_TIME` to freeze a chosen time during a cutscene or scene (`PAUSE_CLOCK(toggle, 0)`), and call `PAUSE_CLOCK(false, 0)` to resume when `_IS_CLOCK_PAUSED` reports it paused (0x96DB713F.cs:1025).

### Why it cannot be run from a vi-scripting resource
There is no current game script there, so the second step dereferences a null object and the game raises an access violation (read of 0x123). The call was run once and the fault was caught: the flag byte is written first, so the pause flag does change before the fault, but the per-script bit is not set and the call reports an error in Lua. Do not call it from Lua; the effect of the flag on the clock itself was not observed, and what the per-script bit does was not determined.

## Parameters
* **pause**: True to pause the in-game clock, false to resume it.
* **unused**: Always 0 in scripts; the game never reads it.

## Research
```json
{
 "rva": "0x03CD53C0",
 "calls": 185,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "hash identity: GTA VI hash = swapped+inverted rdr3 hash 0x4D1A590C92BF377E (PAUSE_CLOCK)"
}
```
