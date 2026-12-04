---
ns: PED
aliases: ["_ADD_VEHICLE_SPEECH_FOR_PED", "_ADD_VEHICLE_ENTRY_REQUEST_FOR_PED"]
confidence: rage.tools iter2-medium
---
## _ADD_STREAMED_VEHICLE_ENTRY_REQUEST_FOR_PED

```c
// 0x8E9AFE80626AEE27
BOOL _ADD_STREAMED_VEHICLE_ENTRY_REQUEST_FOR_PED(Ped p0, Hash p1, Vehicle p2, int p3, int p4, Any p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Return value

## Research
```json
{
 "rva": "0x04BF10B0",
 "calls": 26,
 "arg_cells": 8,
 "return_cells": 1,
 "evidence": "Gets/adds ped comp 10, false if the hash is listed, else adds (hash, vehicle, flags, seat+1, p5) with its asset requests; 0x80B9 tests loaded, 0x134D removes. STREAMED keeps the trio's noun inside the IS window."
}
```
