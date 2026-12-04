---
ns: MISC
aliases: ["_GET_GLOBAL_SETTINGS_ID", "_GET_GLOBAL_SETTINGS_SLOT_ID"]
confidence: rage.tools estimate low
---
## _GET_GLOBAL_SETTINGS_ROOT_LOCATION_ID

```c
// 0xD55730B001DAFE90
int _GET_GLOBAL_SETTINGS_ROOT_LOCATION_ID();
```

## Return value

## Research
```json
{
 "rva": "0x044FF6F0",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: returns int +0x18 of location store *0x149E25720 (0 if absent); shared.cs feeds it to _TRY_GET_LOCATION_TEMPLATE as a location id, so not a slot. ROOT is a guess forced by sort: must follow RecordVectorArray, before _GET_HAS_*. Was SLOT_ID."
}
```
