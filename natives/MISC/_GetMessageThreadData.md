---
ns: MISC
aliases: ["_GET_LOCATION_DATA"]
confidence: rage.tools iter1-high
---
## _GET_MESSAGE_THREAD_DATA

```c
// 0x83680C18D6BD6BBF
Any _GET_MESSAGE_THREAD_DATA(Hash p0, BOOL* p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03CD2490",
 "calls": 29,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x03CD2490->14127a480 binary-searches sorted 0x28B entries at text-message singleton 0x1492dfb80+0x10 (default 0x1492dfe48), sets *found. 29 calls feed record to _GET_TEXT_MESSAGE_DATA and f_8 to _GET_TEXT_THREAD_PARTICIPANTS; fits window before GET_MILLISECONDS_PER_GAME_MINUTE."
}
```
