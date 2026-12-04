---
ns: OBJECT
confidence: rage.tools iter2-medium
---
## _REGISTER_ON_DOOR_EVENT

```c
// 0x8D486C72956C89A0
void _REGISTER_ON_DOOR_EVENT(int p0, Any p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03CD59B0",
 "calls": 49,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(door, delegate) bumps door count +0x27 and appends to list 0x147c229d0, the list _UNREGISTER_DOOR_EVENT_HANDLER clears; callbacks switch on an event int 0..10. Sorts after 0xF095 (+0x28) and before _REGISTER_ON_DOOR_FLAG_CHANGED (+0x26)."
}
```
