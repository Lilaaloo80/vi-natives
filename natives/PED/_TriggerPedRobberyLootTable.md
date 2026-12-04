---
ns: PED
aliases: ["_TRIGGER_PED_ROBBERY_RESPONSE"]
confidence: rage.tools estimate low
---
## _TRIGGER_PED_ROBBERY_LOOT_TABLE

```c
// 0xD23A06ED14825609
void _TRIGGER_PED_ROBBERY_LOOT_TABLE(Ped p0, Hash p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x0446A5E0",
 "calls": 29,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: ped component +0x148 = hash and +0x130 list filled by loot evaluator 141c0ffa0; 0 clears. Set beside SCRIPT_OVERRIDE_ENTITY_LOOT_TABLE_PERMANENT, Hash(\"empty\") used; robbery block, verb forced by Toggle..Trigger neighbours."
}
```
