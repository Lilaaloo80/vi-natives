---
ns: SCRIPT
aliases: ["_UNFLAG_ALL_SCRIPT_ACTIVITY", "_UNLOCK_SCRIPTED_ACTIVITY"]
confidence: rage.tools estimate low
---
## _UNLOCK_SCRIPT_MODULE

```c
// 0xEEBFB3D7E307FE5E
void _UNLOCK_SCRIPT_MODULE();
```

## Research
```json
{
 "rva": "0x0450A500",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "LOW: looks up joaat \"flow_routes\" in the resource table and releases it (manager vfunc +0xa8, type 0x37, as _RELEASE_ENVIRONMENT_PRESET). Called when _LOAD_SCRIPT_MODULE_ASYNC fails and in Dispose. UNLOAD impossible after UnlockPlayer."
}
```
