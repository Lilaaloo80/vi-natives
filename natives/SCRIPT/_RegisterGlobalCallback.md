---
ns: SCRIPT
aliases: ["_0xAD59FE9380432403"]
confidence: rage.tools estimate low
---
## _REGISTER_GLOBAL_CALLBACK

```c
// 0xAD59FE9380432403
void _REGISTER_GLOBAL_CALLBACK(Any handle);
```

## Parameters
* **handle**:

## Research
```json
{
 "rva": "0x03CD5780",
 "calls": 0,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: script-heap object (write-barrier marked) added once to the list 0x1492df6b8 using the per-thread pool; 0xF25ED533A8CC8962 removes from the same list. No script calls. Sorts after _REGISTER_GAMEMODE_CALLBACK, before REGISTER_HATED_TARGETS_AROUND_PED."
}
```
