---
ns: SCRIPT
aliases: ["_ACKNOWLEDGE_STATE_CHANGE", "_ACKNOWLEDGE_MAIN_STATE_CHANGE"]
confidence: rage.tools iter2-medium
---
## _ACKNOWLEDGE_GLOBAL_SAVE_DATA_REGISTERED

```c
// 0x4D57816AC4DF0CF7
void _ACKNOWLEDGE_GLOBAL_SAVE_DATA_REGISTERED();
```

## Research
```json
{
 "rva": "0x044FBA00",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Clears 149df77c8 and sets byte +0x38 of the global save-data registry 147bc4720, the flag _RESET_GLOBAL_SAVE_DATA_REGISTRATIONS clears; shared.cs calls it after re-registering its global items. Region start, must sort < ACTIVATE_PHYSICS."
}
```
