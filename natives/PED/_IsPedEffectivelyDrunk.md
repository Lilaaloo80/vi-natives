---
ns: PED
aliases: ["_IS_PED_DRUNK", "IS_PED_DRUNK"]
confidence: rage.tools exe-ghidra-medium
---
## _IS_PED_EFFECTIVELY_DRUNK

```c
// 0x10E774DDAF0EDB19
BOOL _IS_PED_EFFECTIVELY_DRUNK(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BD02E0",
 "calls": 44,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "ped -> component slot 0x2d channel 10 value > 0, the channel _SET_PED_DRUNKNESS writes; scripts pick drunk dialogue with it; the window (after IS_PED_DUCKING) rules out _IS_PED_DRUNK [RDR2 same native: _IS_PED_DRUNK] [RDR2 same native: _IS_PED_DRUNK] [RDR2 same native: _IS_PED_DRUNK] [RDR2 same native: _IS_PED_DRUNK]"
}
```
