---
ns: EVENT
aliases: ["_SET_STATIC_EVENT_FLAG", "_SET_SCRIPT_SUPPRESS_AMBIENT_EVENTS"]
confidence: rage.tools estimate low
---
## _SET_SUPPRESS_AMBIENT_EVENTS

```c
// 0xE2FA57BA011ABD92
void _SET_SUPPRESS_AMBIENT_EVENTS(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C16390",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: leaf storing byte 0x1492c740b, 3 bytes past the flag _DISABLE_SHOCKING_EVENTS writes; arcadegamesurvivor sets 1 right after _DISABLE_SHOCKING_EVENTS(1), heist scripts clear it at cleanup. Exe order conflicts with _SET_STATE_FLAGS_OF_COMPOUND."
}
```
