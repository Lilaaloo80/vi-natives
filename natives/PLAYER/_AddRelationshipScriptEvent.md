---
ns: PLAYER
aliases: ["_APPLY_RELATIONSHIP_CHANGE", "_ADD_RELATIONSHIP_MODIFIER"]
confidence: rage.tools iter2-medium
---
## _ADD_RELATIONSHIP_SCRIPT_EVENT

```c
// 0x47843B2F01E68D8C
void _ADD_RELATIONSHIP_SCRIPT_EVENT(Hash p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044FC120",
 "calls": 180,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Same relationship-config event map (+0x140,+0x78/+0x80) as _ADD_RELATIONSHIP_EVENT, plus a source hash gated by stat Relationship.<src> limit before applying; scripts pass (event, activity hash). Sorts after ADD_RELATIONSHIP_EVENT."
}
```
