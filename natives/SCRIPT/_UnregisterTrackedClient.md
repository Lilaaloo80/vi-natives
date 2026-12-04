---
ns: SCRIPT
aliases: ["UPDATE_PLAYER_OUTFIT", "_UNREGISTER_TRACKED_OBJECT"]
confidence: rage.tools iter2-medium
---
## _UNREGISTER_TRACKED_CLIENT

```c
// 0x49FA947272EDF6CF
void _UNREGISTER_TRACKED_CLIENT(Any p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x0450A9F0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "141ab2840 swap-removes from list 147bc4e28 the entry whose object id matches client+0x10, the list 0xAA91 fills; shared.cs calls it in the Method_5 teardown with the global 0xAA91 returned"
}
```
