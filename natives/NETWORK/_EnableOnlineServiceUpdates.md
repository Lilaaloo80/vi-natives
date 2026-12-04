---
ns: NETWORK
confidence: rage.tools estimate low
---
## _ENABLE_ONLINE_SERVICE_UPDATES

```c
// 0xC3144654613674A9
void _ENABLE_ONLINE_SERVICE_UPDATES(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04C13020",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: stores byte 0x14aad5eaa; on enable with a signed-in local profile sets request 0x4b1 on manager 0x14aad4500 and posts an event to queue 0x149df7870; shared.cs calls (0) on entry and (1) on exit of a subscription UI method."
}
```
