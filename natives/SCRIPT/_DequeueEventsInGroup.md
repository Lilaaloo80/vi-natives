---
ns: SCRIPT
aliases: ["_GET_WATCHED_SCRIPT_ITEMS", "_GET_EVENT_TYPES_AT_INDEX"]
confidence: rage.tools estimate low
---
## _DEQUEUE_EVENTS_IN_GROUP

```c
// 0x5C5835CC943D0D9B
BOOL _DEQUEUE_EVENTS_IN_GROUP(int p0, Any* p1, Any p2, Any* p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x029CC290",
 "calls": 1,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "LOW: group 0..9, copies event types of the list _GET_EVENT_COUNT gathered (thread +0x54c/+0x550) from *cursor into the array, advances cursor, returns more; sorted run puts it between _CREATE_SCRIPT_ARGUMENT_PACKET and _DEQUEUE_SCRIPT_SIGNAL"
}
```
