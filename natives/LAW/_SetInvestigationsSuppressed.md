---
ns: LAW
aliases: ["_SET_INCIDENT_TRACKING_DISABLED"]
confidence: rage.tools estimate low
---
## _SET_INVESTIGATIONS_SUPPRESSED

```c
// 0x17F3890A33BB0E1C
void _SET_INVESTIGATIONS_SUPPRESSED(BOOL p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03E90930",
 "calls": 82,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: sets bit 6 of law flag byte 14a1e8940 (bit5 _SET_FORCE_SUPPRESS_CRIMES, bit3 _DISABLE_INCIDENTS_THIS_FRAME, bit7 _SET_WANTED_SUPPRESSED); bits 2/4/6 skip incident updates; 79 of 82 calls paired with 0xD41C in cutscenes"
}
```
