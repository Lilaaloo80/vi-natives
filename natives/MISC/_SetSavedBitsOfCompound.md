---
ns: MISC
aliases: ["_SET_PROPERTY_FLAGS_OF_COMPOUND"]
confidence: rage.tools estimate low
---
## _SET_SAVED_BITS_OF_COMPOUND

```c
// 0x3DC7ED18A4717EB2
void _SET_SAVED_BITS_OF_COMPOUND(Hash p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C15E20",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: compound record bitset +0x60 = -BOOL (all bits set or cleared), the bitset 0x1BBE sets one bit of; scripts clear it in object methods. Sorts before _SET_SCHEDULED_RESET_TIME_OF_COMPOUND."
}
```
