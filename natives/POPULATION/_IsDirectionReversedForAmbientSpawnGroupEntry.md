---
ns: POPULATION
aliases: ["_IS_DIRECTION_REVERSED_FOR_LINK", "_IS_DIRECTION_REVERSED_FOR_SPAWN_GROUP_ENTRY"]
confidence: rage.tools estimate low
---
## _IS_DIRECTION_REVERSED_FOR_AMBIENT_SPAWN_GROUP_ENTRY

```c
// 0x98DD4F2C716723DD
BOOL _IS_DIRECTION_REVERSED_FOR_AMBIENT_SPAWN_GROUP_ENTRY(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04502B70",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: bounds-checks group<DAT_14a951d10 and entry<group u16 count (globals of the _CLEAR_AMBIENT_SPAWN_GROUP* family), returns byte +0x19; shops passes it with entry coords and atan2 heading. Meaning of flag guessed."
}
```
