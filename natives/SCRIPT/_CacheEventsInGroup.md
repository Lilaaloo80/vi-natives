---
ns: SCRIPT
aliases: ["_COLLECT_WATCHED_SCRIPT_ITEMS", "_GET_NUMBER_OF_EVENTS"]
confidence: rage.tools r1-medium
---
## _CACHE_EVENTS_IN_GROUP

```c
// 0x4566E7F729CA9638
int _CACHE_EVENTS_IN_GROUP(int eventGroup);
```

## Parameters
* **eventGroup**:

## Return value

## Research
```json
{
 "rva": "0x029CC170",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Group 0..8: filters the group's live events by the thread's registered types (+0x4b8+g*16) into thread list +0x548, returns count +0x54c. First of sorted run before _CLEAR_SCRIPT_SIGNAL; GetEventCount/GET_NUMBER_OF_EVENTS cannot sort there. Noun of 0x5C58."
}
```
