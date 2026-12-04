---
ns: MISC
aliases: ["_GET_SELECTED_CHARACTER_ITEM_VARIANT"]
confidence: rage.tools iter2-medium
---
## _GET_SLOTTED_CHARACTER_ITEM_INDEX

```c
// 0x0ACC0AA2A49B0ABF
int _GET_SLOTTED_CHARACTER_ITEM_INDEX(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E87B00",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Perschar table 1478aba10 (stored character items) by character hash, then sub-table by slot hash, returns entry +0xC: copy number of the item; scripts show it as 'item N+1' and pick the lowest free index. Twin of 0xD8FB (+0x8). Sorts GetSetLocation..GetSnowLevel."
}
```
