---
ns: SCRIPT
aliases: ["_DATABASE_GET_INSTANCE", "_CREATE_SCRIPT_SINGLETON"]
confidence: rage.tools estimate low
---
## _CREATE_SCRIPT_DATA_MANAGER

```c
// 0x48850716AEC19525
Any _CREATE_SCRIPT_DATA_MANAGER();
```

## Return value

## Research
```json
{
 "rva": "0x03CCFFC0",
 "calls": 5,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: returns (allocating) singleton of class 0x0D17D227B48CFB96; methods decode to Query/Access/Read/ReadInManager/WriteInManager/AddToManager/ResetManager/Load/LoadAsync; queried by typeof(T)+key. Window CREATE_COMBAT_GROUP.."
}
```
