---
ns: MISC
aliases: ["SET_HOTWIRE_STATE"]
confidence: rage.tools iter1-medium
---
## _SET_INSTANCE_ATTRIBUTE

```c
// 0x4234BF4A3F9303AB
void _SET_INSTANCE_ATTRIBUTE(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A8FD80",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "0x04A8FD80 (2/0): validates handle (index>>8, gen) in pool 0x14a922ec8, sets record+0x18=value unless state +0==2 (_GET_INSTANCE_ITEM_DATABASE_KEY reads +0x18). gamemodes.cs passes f_50 handle then invokes callback event 3; fits SET_HELI..SET_MISSION_TRAIN."
}
```
