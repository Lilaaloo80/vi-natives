---
ns: PLAYER
aliases: ["_GET_PLAYER_CHOICE_BY_NAME"]
confidence: rage.tools exe-ghidra-medium
---
## _GET_PLAYER_GROUP_OPTION_BY_NAME

```c
// 0xE6BEECFBD2FD1986
int _GET_PLAYER_GROUP_OPTION_BY_NAME(int group, Hash name);
```

## Parameters
* **group**:
* **name**:

## Return value

## Research
```json
{
 "rva": "0x04500EB0",
 "calls": 1186,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "resolves the group like GET_PLAYER_GROUP, scans its children (+0xFC count/+0x100 handles, pool DAT_14a9b3f48) for name hash +0x24 and returns the child handle +0x248; scripts feed it to _REGISTER_INTERACTION_ON_TRIGGERED and _GET_HAS_INTERACTION_BEEN_COMPLETED"
}
```
