---
ns: SCRIPT
aliases: ["_TAG_ASSIGN_REQUEST_CALLBACK"]
confidence: rage.tools exe-ghidra-medium
---
## _TAG_ASSIGN_SCOPE_LOADED_CALLBACK

```c
// 0x272F4B91CAB1B055
void _TAG_ASSIGN_SCOPE_LOADED_CALLBACK(Any* callback);
```

## Parameters
* **callback**:

## Research
```json
{
 "rva": "0x04465CD0",
 "calls": 14,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "141b762b0: stores a delegate on the current script's tag record (+0x20), released by the teardown. Scripts call it then 0x925D then _TAG_REQUEST_SCOPE; pair of _TAG_UNREGISTER_SCOPE_LOADED_CALLBACK."
}
```
