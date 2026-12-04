---
ns: MISC
aliases: ["_TELEMETRY_ACTIVITY_END", "_TELEMETRY_EVENT_SET_ACTIVE"]
confidence: rage.tools iter2-medium
---
## _TELEMETRY_EVENT_SEND

```c
// 0x629D2BBBEED19861
void _TELEMETRY_EVENT_SEND(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044CABF0",
 "calls": 27,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(eventId,bool) finds the record 0x4B19 (EVENT_CREATE) made, emits it unless already sent (143dd9c70) and, when bool is false, frees and erases it like EVENT_DELETE; scripts send(id,1)+reset field 6 periodically, send(id,0) at the end"
}
```
