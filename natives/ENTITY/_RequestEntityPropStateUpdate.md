---
ns: ENTITY
aliases: ["_REQUEST_DYNAMIC_ENTITY_STATE_UPDATE"]
confidence: rage.tools iter2-medium
---
## _REQUEST_ENTITY_PROP_STATE_UPDATE

```c
// 0x78CF3C612952D30F
void _REQUEST_ENTITY_PROP_STATE_UPDATE(Entity p0, BOOL p1, BOOL p2, BOOL p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04C163C0",
 "calls": 126,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "Prop-state comp 144c1cb30: sets +0x298 bit 3, flags 0x20/0x40 of +0x2b8 from two bools, re-evaluates and activates (bit 2), third bool applies at once; called (e,0,0,0) after 0x3C83. Must sort < _REQUEST_OBJECT_*, so not REQUEST_PROP_*."
}
```
