---
ns: POPULATION
aliases: ["_CLEAR_AMBIENT_SPAWN_GROUP_TIMER"]
confidence: rage.tools iter2-medium
---
## _CLEAR_AMBIENT_SPAWN_GROUP_DENSITY

```c
// 0xE79FE3E332369F3B
void _CLEAR_AMBIENT_SPAWN_GROUP_DENSITY(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044FD130",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Writes FLT_MAX to spawn group 0x14a951d08[group]+0x10C, the field _SET_AMBIENT_SPAWN_GROUP_DENSITY sets: its reset twin (noun inherited). Scripts pass _FIND_AMBIENT_SPAWN_GROUP_AT_COORDS ids. Sorts after _CLEAR_AMBIENT_SPAWN_GROUP_AT_COORDS."
}
```
