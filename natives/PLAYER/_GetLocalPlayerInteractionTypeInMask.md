---
ns: PLAYER
aliases: ["_GET_LOCAL_PLAYER_IS_USING_ANY_ACTION_IN_MASK"]
confidence: rage.tools iter2-medium
---
## _GET_LOCAL_PLAYER_INTERACTION_TYPE_IN_MASK

```c
// 0xAD3F87AD7F34AACB
BOOL _GET_LOCAL_PLAYER_INTERACTION_TYPE_IN_MASK(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x044FFD80",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Bits 1..0x20 of mask each select one of six action hashes; true if that action in the local player's action set (+0xBF4/+0xBF8) is active (vtable +0x4A8). Script passes 63 and bails when true. Noun inferred."
}
```
