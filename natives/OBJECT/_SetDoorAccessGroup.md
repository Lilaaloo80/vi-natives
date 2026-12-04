---
ns: OBJECT
aliases: ["_SET_DOOR_CONFIG"]
confidence: rage.tools estimate low
---
## _SET_DOOR_ACCESS_GROUP

```c
// 0xC42EE9A73E81C1EC
void _SET_DOOR_ACCESS_GROUP(Any p0, Hash p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03CD6C60",
 "calls": 132,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: door id -> record; hash via map 0x147c22960 -> def index in table 0x147c22948 at +0x106, arg3 at +0x107; def byte +0x1c ANDed with 0x105 def into state bit 7. Must sort < _SET_DOOR_AUTOMATIC_DISTANCE; noun guessed."
}
```
