---
ns: PED
aliases: ["DROP_AMBIENT_PROP", "_STOP_PED_SPEECH"]
confidence: rage.tools estimate low
---
## _CLEAR_PED_COMBAT_STANCE

```c
// 0x16949799D9A3FD3A
void _CLEAR_PED_COMBAT_STANCE(Ped p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF3760",
 "calls": 19,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "LOW: clears override bit 0x10 at +0x756 of ped component 0x47, the bit _ENABLE_PED_COMBAT_STANCE (0xD7E6) sets with its value in +0x758. Called after CLEAR_PED_TASKS beside combat attributes. Noun follows siblings."
}
```
