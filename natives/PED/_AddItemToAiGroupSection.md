---
ns: PED
confidence: rage.tools iter2-medium
---
## _ADD_ITEM_TO_AI_GROUP_SECTION

```c
// 0xEC9C32E731043EA8
void _ADD_ITEM_TO_AI_GROUP_SECTION(Entity p0, Any* p1, int p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x04BF0A70",
 "calls": 939,
 "arg_cells": 4,
 "return_cells": 0,
 "evidence": "Resolves the 0x9E92 AI group handle, needs section<4, builds an item from the script object's type hash and appends it to the section (0x290 records +0x1E0). 939 calls. Sorts ADD_ENTITY_TO_AUDIO_MIX_GROUP < x < _ADD_MEMBER_TO_AI_GROUP."
}
```
