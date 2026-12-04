---
ns: ANIMSCRIPT
aliases: ["_ADD_EVENT_LISTENER"]
confidence: rage.tools estimate low
---
## _CREATE_PROPERTY_LISTENER

```c
// 0x972F65B47FA3C102
Any _CREATE_PROPERTY_LISTENER(Any p0, Any* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03ED6EC0",
 "calls": 11,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: 140976e30 calls source vfunc+0x10 with the delegate, registers it in a hash map and returns a pool 0x1498fa980 handle; anim program B407AF85 passes Method_7(p1,&field) values and a change delegate, like _CREATE_BLACKBOARD_*_LISTENER"
}
```
