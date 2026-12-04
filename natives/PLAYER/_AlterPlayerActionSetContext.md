---
ns: PLAYER
confidence: rage.tools estimate low
---
## _ALTER_PLAYER_ACTION_SET_CONTEXT

```c
// 0x68F80E1C8592CDC2
void _ALTER_PLAYER_ACTION_SET_CONTEXT(Hash p0, Entity p1, Any p2, Vector3 p3, int p4, int p5);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:
* **p5**:

## Research
```json
{
 "rva": "0x044FC530",
 "calls": 1,
 "arg_cells": 8,
 "return_cells": 0,
 "evidence": "LOW: 6-cell action target + 3 packed ints; finds/creates the override record in action library 0x14a9b3e18 and writes +0x54/+0x58/+0x5C (hash-only FUN_1436d85a0). One call. Sorts ClearLinkedEntity<X<SetCoords; noun a guess"
}
```
