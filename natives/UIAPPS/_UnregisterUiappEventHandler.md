---
ns: UIAPPS
aliases: ["_0x9C29E2041DC3644D", "_UNSUBSCRIBE_UI_EVENT_TYPE"]
confidence: rage.tools iter2-medium
---
## _UNREGISTER_UIAPP_EVENT_HANDLER

```c
// 0x9C29E2041DC3644D
void _UNREGISTER_UIAPP_EVENT_HANDLER(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044CE5B0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Twin of _SET_UIAPP_EVENT_HANDLER: same ignored first arg, same eventType<10 check on registry 149e24998, posts message 1466251d0 without a handler; scripts loop every value of the event enum. Sorts after _UNREGISTER_PAGE_HANDLERS."
}
```
