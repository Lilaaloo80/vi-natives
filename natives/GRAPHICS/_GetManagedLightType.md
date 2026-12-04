---
ns: GRAPHICS
aliases: ["_GET_LIGHT_TYPE"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_MANAGED_LIGHT_TYPE

```c
// 0x56FE0B2B53CD3EE7
int _GET_MANAGED_LIGHT_TYPE(int light);
```

## Parameters
* **light**:

## Return value

## Research
```json
{
 "rva": "0x04500570",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "light record byte +0x43; gamemodes branches on it (== 2 shows the +0x58/+0x5C size sliders), and _SET_LIGHT_TYPE is the setter family"
}
```
