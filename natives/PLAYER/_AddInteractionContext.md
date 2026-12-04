---
ns: PLAYER
aliases: ["_ADD_INTERACTION_GROUP_CONTEXT"]
confidence: rage.tools iter2-medium
---
## _ADD_INTERACTION_CONTEXT

```c
// 0x916477ADD9DAFE41
void _ADD_INTERACTION_CONTEXT(int p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044FBDD0",
 "calls": 237,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Resolves the interaction group, checks the hash in context table 0x148efdb40 (as _ADD_INTERACTION_ENTITY_CONTEXT) and queues {group,hash,0} on manager +0x7740; 0x19029EC4 queues the same with 1. Sorts AddEntityToInteractionGroup<x<AddInteractionEntityContext."
}
```
