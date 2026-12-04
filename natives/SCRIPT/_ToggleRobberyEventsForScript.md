---
ns: SCRIPT
confidence: rage.tools estimate low
---
## _TOGGLE_ROBBERY_EVENTS_FOR_SCRIPT

```c
// 0x3B9D8736CB06CE45
void _TOGGLE_ROBBERY_EVENTS_FOR_SCRIPT(BOOL p0, Ped p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0446A580",
 "calls": 77,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: adds (true) or removes the current script thread id to a set on the ped component (+0x240) or, ped null, to global set 0x14ab76ce0 in the robbery block; scripts call (1,null) at mission start and (0,null) on cleanup. Sorts before _TRIGGER_.."
}
```
