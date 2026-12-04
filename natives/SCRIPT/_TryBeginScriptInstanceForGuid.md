---
ns: SCRIPT
aliases: ["TRANSITION_SCENARIO_TO_CONDITIONAL_ANIM", "_TRY_BEGIN_GUID_INSTANCE_REQUEST"]
confidence: rage.tools iter2-medium
---
## _TRY_BEGIN_SCRIPT_INSTANCE_FOR_GUID

```c
// 0x03029916C19AE4B1
int _TRY_BEGIN_SCRIPT_INSTANCE_FOR_GUID(Entity p0, Any* p1, Any p2, BOOL p3, BOOL p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Return value

## Research
```json
{
 "rva": "0x04A965A0",
 "calls": 1,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "Unless the guid already has one, allocates a pool 0x14a922ec8 record, binds the content entry and inserts it in instance map 0x14a922d08; returns a state code, writes the pool handle when state >= 5. Twin of _DESTROY_SCRIPT_INSTANCE."
}
```
