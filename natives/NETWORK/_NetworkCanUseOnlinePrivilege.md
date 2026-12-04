---
ns: NETWORK
confidence: rage.tools estimate low
---
## _NETWORK_CAN_USE_ONLINE_PRIVILEGE

```c
// 0x5FC24D5E36ADEC2C
BOOL _NETWORK_CAN_USE_ONLINE_PRIVILEGE(BOOL p0, Any* p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04C148F0",
 "calls": 11,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: copies a 16-byte handle, queries privilege type 3 (helpers shared with NETWORK_HAVE_ONLINE_PRIVILEGES), raises a system alert when mode 0 and unresolved, true when granted; gamemodes state machine. Window NETWORK_CAN_BAIL..CHECK_ACCESS (span 1)."
}
```
