---
ns: OBJECT
aliases: ["SET_DRIVE_ARTICULATED_JOINT"]
confidence: rage.tools iter1-medium
---
## _SET_DRIVE_ARTICULATED_JOINT

```c
// 0x40BAB5B3BF4A5426
void _SET_DRIVE_ARTICULATED_JOINT(Entity p0, BOOL toggle, int joint, float target, float speed);
```

## Parameters
* **p0**:
* **toggle**:
* **joint**:
* **target**:
* **speed**:

## Research
```json
{
 "rva": "0x04506760",
 "calls": 153,
 "arg_cells": 6,
 "return_cells": 0,
 "evidence": "0x04506760->FUN_144512600: official GTA5 OBJECT::SET_DRIVE_ARTICULATED_JOINT (+2 float args target/speed); resolves dynamic entity, validates joint, toggles joint in drive map (FUN_1450bb780); 153 calls after 0x2DE7/0xF5D6; sorts cleanly after 4 sibling setters. [skeptic: 6 cells vs GTA V (Object,BOOL,int)=4: two extra"
}
```
