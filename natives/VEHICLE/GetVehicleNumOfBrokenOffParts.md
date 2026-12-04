---
ns: VEHICLE
aliases: ["_GET_VEHICLE_NUM_DAMAGED_PARTS"]
confidence: rage.tools exe-ghidra-medium-official
---
## GET_VEHICLE_NUM_OF_BROKEN_OFF_PARTS

```c
// 0x0C94A506AA60A6C2
int GET_VEHICLE_NUM_OF_BROKEN_OFF_PARTS(Vehicle p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A97CD0",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "fragment child count (short +0x34 of frag type) minus the intact count (145376d30, shared with BREAK_ENTITY_GLASS); scripts treat > 0 / > 1 as damaged beside HAS_ENTITY_BEEN_DAMAGED_BY_ENTITY; GTA V name, cells fit"
}
```
