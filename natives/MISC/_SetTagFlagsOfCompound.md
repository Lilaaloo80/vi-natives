---
ns: MISC
aliases: ["_SET_STATUS_FLAGS_OF_COMPOUND", "_SET_STATE_FLAGS_OF_COMPOUND"]
confidence: rage.tools estimate low
---
## _SET_TAG_FLAGS_OF_COMPOUND

```c
// 0xA88D9297C4D9358E
void _SET_TAG_FLAGS_OF_COMPOUND(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x03C163E0",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: ORs a mask into compound +0x30 (not the +4 bitset of _SET_STATE_FLAG_OF_COMPOUND), event on change; clear twin 0xED8D. STATE_FLAGS sorted before _SET_SUPPRESS_AMBIENT_EVENTS; TAG fits Suppress<X<TaskOf. Noun a guess."
}
```
