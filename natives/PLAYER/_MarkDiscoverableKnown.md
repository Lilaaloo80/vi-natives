---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _MARK_DISCOVERABLE_KNOWN

```c
// 0xC4ED6B529523720E
void _MARK_DISCOVERABLE_KNOWN(int player, int type, int nameHash);
```

## Parameters
* **player**:
* **type**:
* **nameHash**:

## Research
```json
{
 "rva": "0x04503EF0",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Runs _MARK_DISCOVERABLE_DISCOVERED's add on the discoverable table, then clears byte +5 of that entry and frees it when empty; scripts call it with GET_DISCOVERABLE_NAME_HASH_AND_TYPE_FOR_ENTITY results once the name is discovered."
}
```
