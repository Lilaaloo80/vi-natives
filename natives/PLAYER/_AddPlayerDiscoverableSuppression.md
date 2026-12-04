---
ns: PLAYER
aliases: ["_ADD_TO_PLAYER_LIST"]
confidence: rage.tools iter1-high
---
## _ADD_PLAYER_DISCOVERABLE_SUPPRESSION

```c
// 0xB18B4F1089F9F7DD
void _ADD_PLAYER_DISCOVERABLE_SUPPRESSION(int player, Any key, int value);
```

## Parameters
* **player**:
* **key**:
* **value**:

## Research
```json
{
 "rva": "0x044FC270",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "14451cd80 resolves local player (1404b0330) and discoverables manager (14161fd90), appending (u64 key,int) to list +0xF8 (1428473e0); pairs directly with PLAYER::_REMOVE_PLAYER_DISCOVERABLE_SUPPRESSION (0xEEDC). Not ADD_PLAYER_TARGETABLE_ENTITY."
}
```
