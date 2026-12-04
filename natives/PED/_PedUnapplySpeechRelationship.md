---
ns: PED
aliases: ["_PED_REMOVE_SPEECH_RELATIONSHIP"]
confidence: rage.tools exe-ghidra-medium
---
## _PED_UNAPPLY_SPEECH_RELATIONSHIP

```c
// 0x21F60CB9D4B31E8F
void _PED_UNAPPLY_SPEECH_RELATIONSHIP(Ped p0, Hash relationship);
```

## Parameters
* **p0**:
* **relationship**:

## Research
```json
{
 "rva": "0x04BD32E0",
 "calls": 335,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "ped comp FUN_144fa1860 +0x1420 hash map: erases the hash, then calls 141fb8190 shared only with _PED_APPLY_SPEECH_RELATIONSHIP; scripts pass (ped, hash) on cleanup after TASK_CLEAR_LOOK_AT; must sort after PED_SET_* neighbours, so not REMOVE [RDR2 same native: _PED_REMOVE_SPEECH_RELATIONSHIP] [RDR2 same native: _PED_RE"
}
```
