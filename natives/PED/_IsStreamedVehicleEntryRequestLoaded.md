---
ns: PED
aliases: ["_IS_SYNCED_PED_ENTRY_READY", "_IS_STREAMED_PED_REQUEST_LOADED"]
confidence: rage.tools iter2-medium
---
## _IS_STREAMED_VEHICLE_ENTRY_REQUEST_LOADED

```c
// 0x80B98DC511564F4E
BOOL _IS_STREAMED_VEHICLE_ENTRY_REQUEST_LOADED(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04BF6B30",
 "calls": 13,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Finds the hash entry (0x2c bytes) in ped comp 10 that 0x8E9A adds; true when all its asset request lists are loaded (140d8a6f0); scripts add it via 0x8E9A when false. Window _IS_SPEECH_UPDATED_* < x < _IS_TRANSPORT_EMPTY."
}
```
