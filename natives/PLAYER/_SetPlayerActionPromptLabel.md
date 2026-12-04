---
ns: PLAYER
aliases: ["_SET_INTERACTION_PRESET"]
confidence: rage.tools exe-ghidra-medium
---
## _SET_PLAYER_ACTION_PROMPT_LABEL

```c
// 0x6377BDA09140EF83
void _SET_PLAYER_ACTION_PROMPT_LABEL(int action, Hash label);
```

## Parameters
* **action**:
* **label**:

## Research
```json
{
 "rva": "0x04507870",
 "calls": 3600,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "FUN_144511250 queues command 0x146625a20 {hash} on the class-0xD5CBB7E8 action; 3600 sites, set on every interaction; the hash 0x993633F8 one script gives here another passes to 0xDA93 via CREATE_LOCALIZED_TEXT: a text label by hash"
}
```
