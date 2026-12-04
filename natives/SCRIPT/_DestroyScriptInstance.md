---
ns: SCRIPT
aliases: ["DESTROY_VOLUME_LOCK_REQUEST", "_DESTROY_GUID_RECORD"]
confidence: rage.tools iter2-medium
---
## _DESTROY_SCRIPT_INSTANCE

```c
// 0x527947B6825C609A
void _DESTROY_SCRIPT_INSTANCE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04A805D0",
 "calls": 2,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Validates pool 0x14a922ec8 handle (as _IS_SCRIPT_INSTANCE_UNAVAILABLE), notifies the content components, erases the guid from instance map 0x14a922d08 and releases its volume locks. gamemodes disposes then drops the id."
}
```
