---
ns: MISC
confidence: rage.tools estimate low
---
## _SET_SCRIPT_HASH_STATE

```c
// 0x22975C2F98FC759A
void _SET_SCRIPT_HASH_STATE(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04A91220",
 "calls": 3,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: (hash, byte) inserts the byte as the value for the hash in map 147bd67d0/d8, or erases the hash when 0. shared.cs maps an item category to state 0..3 per hash. Sorts _SET_SCRIPT_HASH_PAIR_FLAG < x < _SET_SCRIPTED_VEHICLE_BEHAVIOUR_FLAG."
}
```
