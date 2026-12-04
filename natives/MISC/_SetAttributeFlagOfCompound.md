---
ns: MISC
aliases: ["_SET_ATTACK_FLAG_OF_COMPOUND"]
confidence: rage.tools iter2-medium
---
## _SET_ATTRIBUTE_FLAG_OF_COMPOUND

```c
// 0xE34666972583A6E1
void _SET_ATTRIBUTE_FLAG_OF_COMPOUND(Hash p0, int p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x03C12700",
 "calls": 7,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "Compound record (142afa5f0) bitset +0x24: sets/clears bit flag; the same word _CLEAR_COMPOUND_EVENT_FLAGS zeroes. Script sets flag 6 on enter, clears on exit. Window/neighbours force SetAt[m..]..SetBeing; noun inferred."
}
```
