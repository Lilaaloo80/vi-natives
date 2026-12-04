---
ns: PLAYER
aliases: ["SUPPRESS_CHARACTER_SWITCH", "_REVOKE_TAG_ENTRY_FOR_PLAYER"]
confidence: rage.tools r2-medium
---
## _REVOKE_SCRIPT_TAG_ENTRY

```c
// 0xC29F49177ABF643A
void _REVOKE_SCRIPT_TAG_ENTRY(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044613F0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Was _REVOKE_TAG_ENTRY_FOR_PLAYER. 140a54d90 returns the current script thread's +0x378 handler, not a player; removes the (hash,tag) pair twin _REQUEST_SCRIPT_TAG_ENTRY adds, then refreshes tagged entities. Fits ResetScenarioPointsInVolume<x<Robbery.."
}
```
