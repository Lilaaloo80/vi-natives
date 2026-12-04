---
ns: PATH
aliases: ["_SYNC_SET_TIMEOUT", "_SYNC_SET_JUNCTION_OVERRIDE_TIME"]
confidence: rage.tools estimate low
---
## _SYNC_SET_JUNCTION_ALL_LIGHTS_RED

```c
// 0x921B8B8F86AFFA74
BOOL _SYNC_SET_JUNCTION_ALL_LIGHTS_RED(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x044658D0",
 "calls": 61,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: junction id: +0xc30=1,+0xc32=1,+0xc38 ms; update sets +0xc48=1 so every entrance tests red; returns found; scripts gate C8F7 on it, clubscuffle uses it when no entrance coords; SYNC_ prefix only for the window between _SYNC_ labels"
}
```
