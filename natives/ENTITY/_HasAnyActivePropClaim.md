---
ns: ENTITY
aliases: ["_HAS_ANY_ACTIVE_CARRIED_ITEM"]
confidence: rage.tools estimate low
---
## _HAS_ANY_ACTIVE_PROP_CLAIM

```c
// 0x40685E48ED5D7DE5
BOOL _HAS_ANY_ACTIVE_PROP_CLAIM(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04469460",
 "calls": 12,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: entity component 0x39 (slot byte 0x14abbf421, the component _CLAIM_FORCED_EVENT_PROP adds) list count +0x14/ptrs +0x18; true when any entry byte +0x84 != 1. Window HAS_ANIM_DICT_LOADED..HAS_CLIP_SET_LOADED; noun from that sibling"
}
```
