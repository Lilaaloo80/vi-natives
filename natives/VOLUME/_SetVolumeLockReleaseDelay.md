---
ns: VOLUME
aliases: ["_SET_VOLUME_LOCK_PRIORITY", "_SET_VOLUME_LOCK_REQUEST_FAILURE_ARG"]
confidence: rage.tools iter2-medium
---
## _SET_VOLUME_LOCK_RELEASE_DELAY

```c
// 0xD9EA41BA8BC5573A
void _SET_VOLUME_LOCK_RELEASE_DELAY(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A95130",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Writes +0xe4 of the lock request record (flag bit 0 set); _RELEASE_LOCK_VOLUME non-immediate sets expiry +0xf4 = +0xe4 + now. gamemodes passes 120000/240000 ms right after REQUEST_VOLUME_LOCK_WITH_ARGS. Window COORDS<x<OWNER_PED"
}
```
