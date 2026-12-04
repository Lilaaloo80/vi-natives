---
ns: PED
confidence: rage.tools estimate low
---
## _SET_BLOCK_PED_REACTIONS

```c
// 0xB60F8316E79B116D
void _SET_BLOCK_PED_REACTIONS(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BD5BE0",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: sets bit 54 of qword +0xE68 in ped component 0x25 (no other writer found); clubvideo sets 1 after _SET_PED_PERSONALITY, billionairepickup clears it with combat attributes; window SetBlockEventsForBuddyPeds..SetBlockingOf"
}
```
