---
ns: PLAYER
aliases: ["_SET_PROTAGONIST_RELATIONSHIP_LEVEL"]
confidence: rage.tools r1-high
---
## _SET_RELATIONSHIP_VALUE

```c
// 0xE511D254B392363D
void _SET_RELATIONSHIP_VALUE(int level, Hash reason);
```

## Parameters
* **level**:
* **reason**:

## Research
```json
{
 "rva": "0x04508950",
 "calls": 25,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Unless locked writes +0x17c = value clamped to [+0x18c,+0x188] and 100, clears +0x180, posts a relationship event with reason (default 0xC401B1A5). +0x17c is what _GET_RELATIONSHIP_VALUE reads; sorts after its bound setters as prefix."
}
```
