---
ns: PED
aliases: ["_SET_PED_ALERTED_STATE"]
confidence: rage.tools iter1-medium
---
## _SET_SHOULD_PED_REACT_TO_EVENTS

```c
// 0x560614D4B5362510
void _SET_SHOULD_PED_REACT_TO_EVENTS(Ped p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x04BDB7D0",
 "calls": 93,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04BDB7D0->0x01A47840 toggles bit 14 of +0x6C in ped perception/event comp 0x40 (0x04EF6280); toggled on PLAYER_PED_ID around script area events (beachbumpreacherrant.cs) and on law peds beside _SUPPRESS_PED_EVENT_TYPE; fits SetShould..SetStamina window."
}
```
