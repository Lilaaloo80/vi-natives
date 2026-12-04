---
ns: VEHICLE
aliases: ["_SUPPORTS_VEHICLE_CUSTOMIZATION"]
confidence: rage.tools estimate low
---
## _SUPPORTS_VEHICLE_KEYS

```c
// 0xD7975CEE62DF45D9
BOOL _SUPPORTS_VEHICLE_KEYS(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A95B00",
 "calls": 12,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: returns comp 0x12 flags bit 19 (byte +0x12 bit 3), same flag word as the key/lock bits 12/13; story000 skips the 0x4ED3 key-lock refusal when false; heist checks it with _GET_VEHICLE_PED_WOULD_STEAL. Window STORE..TASK_FOLLOW."
}
```
