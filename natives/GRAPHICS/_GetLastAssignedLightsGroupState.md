---
ns: GRAPHICS
aliases: ["_GET_KEYED_STATE", "_GET_LAST_ASSIGNED_STATE"]
confidence: rage.tools estimate low
---
## _GET_LAST_ASSIGNED_LIGHTS_GROUP_STATE

```c
// 0xC15ACC90F5FD6D94
Hash _GET_LAST_ASSIGNED_LIGHTS_GROUP_STATE(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x03C0B4B0",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "LOW: returns the state hash stored for the key in map 1475289b8/c0 (0 if absent), the key _SET_LIGHTS_GROUP_STATE validates; scripts set it when this is 0/0x922EDF8C. Window GetLastAmount..<x<GetLastCompleted.. forbids GET_LIGHTS_*."
}
```
