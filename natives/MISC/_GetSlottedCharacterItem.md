---
ns: MISC
aliases: ["_GET_SELECTED_CHARACTER_ITEM"]
confidence: rage.tools iter2-medium
---
## _GET_SLOTTED_CHARACTER_ITEM

```c
// 0xD8FB6FBC27A4DA76
Hash _GET_SLOTTED_CHARACTER_ITEM(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E87B60",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Same character/slot-hash lookup in perschar table 1478aba10 as 0x0ACC, returns entry +0x8, the item hash; scripts pass _GET_PLAYER_CHARACTER_HASH and compare it with item hashes. Shorter name sorts after the _INDEX twin, before GET_SNOW_LEVEL."
}
```
