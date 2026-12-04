---
ns: POPULATION
confidence: rage.tools exe-ghidra-medium
---
## _CLEAR_AMBIENT_SPAWN_GROUP_ITEM

```c
// 0xD4FAA52DC6CF1944
void _CLEAR_AMBIENT_SPAWN_GROUP_ITEM(int group, int item);
```

## Parameters
* **group**:
* **item**:

## Research
```json
{
 "rva": "0x044FD910",
 "calls": 230,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "(group, item): DAT_14a951d08[group] item; FUN_140572990 + FUN_14025f410 release/delete each spawned 0x1C-byte entry; scripts call it with 0xE8A7/0xA3C8 results after 0x9A55(group,item,0), beside _CLEAR_AMBIENT_SPAWN_GROUP_ENTRY"
}
```
