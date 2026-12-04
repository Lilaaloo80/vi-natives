---
ns: EVENT
aliases: ["_ADD_OWNED_ENTITIES_IN_VOLUME", "_ADD_OWNED_ENTITY_VOLUME_RESOURCE"]
confidence: rage.tools iter1-medium
---
## _ADD_OBJECT_VOLUME_MONITOR

```c
// 0x3E0305B7E716C140
int _ADD_OBJECT_VOLUME_MONITOR(int volume, BOOL p1, BOOL p2);
```

## Parameters
* **volume**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x03C04B50",
 "calls": 1,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "0x03C04B50(impl 0x03c38790) builds script resource 0x35 (volume,b1,b2)->int handle; volume counterpart of 0x03C04AD0 called on _TAG_GET_VOLUME in targetpracticerednecks.cs right after registering target objects. 0x03C049B0 is C++ bump; true win ..ADD_OWNED_EXPLOSION."
}
```
