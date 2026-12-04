---
ns: EVENT
aliases: ["_DOES_INTELLIGENCE_HAVE_EVENT_TRACKER"]
confidence: rage.tools exe-ghidra-medium
---
## _DOES_EVENT_TRACKER_EXIST_FOR_PED

```c
// 0x2AD891B27C2BC0F0
BOOL _DOES_EVENT_TRACKER_EXIST_FOR_PED(Ped p0, int index);
```

## Parameters
* **p0**:
* **index**:

## Return value

## Research
```json
{
 "rva": "0x03C076B0",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "ped intelligence component 144fdf400 qword +0xbf0+index*8 != 0 (the four ped event trackers flushed by _EVENT_FLUSH_*); script: if !this(ped, 3) _EVENT_SET_PED_BLOCKED_RESPONSES"
}
```
