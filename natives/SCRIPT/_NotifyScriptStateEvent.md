---
ns: SCRIPT
confidence: rage.tools estimate low
---
## _NOTIFY_SCRIPT_STATE_EVENT

```c
// 0x5778DF968A72F823
void _NOTIFY_SCRIPT_STATE_EVENT();
```

## Research
```json
{
 "rva": "0x04460980",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: if manager 0x14aad4500 is ready (+0x20==1) sets its request 0x4b2 to 1 (id/value list SET_STREAMING, SET_NO_LOADING_SCREEN and 0xC314's 0x4b1 use) and flags it dirty; one call at the end of a gamemodes flow. Subblock start."
}
```
