---
ns: PED
aliases: ["_RESET_PED_AUDIO_LINK", "_REMOVE_TAG_FROM_PED"]
confidence: rage.tools r1-medium
---
## _REMOVE_STREAMED_VEHICLE_ENTRY_REQUEST_FOR_PED

```c
// 0x134DBE063DED7CF7
void _REMOVE_STREAMED_VEHICLE_ENTRY_REQUEST_FOR_PED(Ped p0, Hash tag);
```

## Parameters
* **p0**:
* **tag**:

## Research
```json
{
 "rva": "0x04BF8080",
 "calls": 17,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Removes the 0x2c-byte entry keyed by hash from the ped component that 0x8E9A _ADD_STREAMED_VEHICLE_ENTRY_REQUEST_FOR_PED fills and 0x80B9 _IS_STREAMED_..._LOADED reads; noun matched to the twins. Sorts SCRIPTED_MUSIC < x < REPORT."
}
```
