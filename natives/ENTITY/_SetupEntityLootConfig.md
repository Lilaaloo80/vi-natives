---
ns: ENTITY
aliases: ["_SET_USABLE_ITEM_ON_ENTITY", "_SET_PED_CARRIABLE_ITEM"]
confidence: rage.tools iter1-medium
---
## _SETUP_ENTITY_LOOT_CONFIG

```c
// 0x489EE2373C24DB9B
void _SETUP_ENTITY_LOOT_CONFIG(Entity p0, Hash item);
```

## Parameters
* **p0**:
* **item**:

## Research
```json
{
 "rva": "0x03C16B80",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x03C16B80->1458ce420 resolves dynamic entity, looks up hash in 14a02e2c8, writes comp+0xa90, calls 14194ede0 (shared with SCRIPT_OVERRIDE_ENTITY_LOOT_TABLE_PERMANENT) and spawns/queues loot via 149e408d0; sorts after SET_WAIT.. before START_ENTITY_FIRE."
}
```
