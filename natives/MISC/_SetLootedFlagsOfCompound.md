---
ns: MISC
aliases: ["_SET_MAP_DISCOVERED_CHARACTERS_OF_COMPOUND"]
confidence: rage.tools r1-medium
---
## _SET_LOOTED_FLAGS_OF_COMPOUND

```c
// 0xBC2126ECAD47C890
void _SET_LOOTED_FLAGS_OF_COMPOUND(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C15830",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Writes byte +0x78 of the compound record, the byte getter _GET_LOOTED_FLAGS_OF_COMPOUND returns (scripts test bit = safe index, then empty_safe). Noun aligned with the getter; sorts LockonPosition<X<MapLocationFlag."
}
```
