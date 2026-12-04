---
ns: NETWORK
aliases: ["_NETWORK_SPAWN_CONFIG_CLEAR_LIMIT_VOLUMES"]
confidence: rage.tools iter2-high
---
## _NETWORK_SPAWN_CONFIG_CLEAR_LIMIT_VOLUME

```c
// 0x075D4E7737AA2C14
void _NETWORK_SPAWN_CONFIG_CLEAR_LIMIT_VOLUME();
```

## Research
```json
{
 "rva": "0x04C15730",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "0/0; destroys the volume at spawn config +0x28110 and resets +0x28118, the holder at +0x28108 that _NETWORK_SPAWN_CONFIG_SET_LIMIT_VOLUME fills. shared.cs calls it after _RESET and _SPAWN_POINTS_CLEAR. Sorts ADD_VOLUME < x < RESET."
}
```
