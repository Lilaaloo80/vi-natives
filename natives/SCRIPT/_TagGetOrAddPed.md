---
ns: SCRIPT
aliases: ["_TAG_GET_OR_ADD_SCOPE_ENTRY"]
confidence: rage.tools exe-ghidra-medium
---
## _TAG_GET_OR_ADD_PED

```c
// 0x71F7D7BC499601A7
BOOL _TAG_GET_OR_ADD_PED(int tag, int scope, int flags);
```

## Parameters
* **tag**:
* **scope**:
* **flags**:

## Return value

## Research
```json
{
 "rva": "0x04466EE0",
 "calls": 238,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "(tag,scope,flags): 142a05f80 -> generic worker 1429fa0f0 with record type 0x34D90761 (ped), as _TAG_GET_OR_ADD_PROP/_VEHICLE; returns index != -1. Sorts between LOCATION and PERSCHAR; 238 call sites."
}
```
