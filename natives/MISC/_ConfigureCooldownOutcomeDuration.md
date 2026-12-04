---
ns: MISC
aliases: ["_CONNECT_ID_TO_PRIMARY_GUID"]
confidence: rage.tools iter2-medium
---
## _CONFIGURE_COOLDOWN_OUTCOME_DURATION

```c
// 0x161F03958F48C2E0
void _CONFIGURE_COOLDOWN_OUTCOME_DURATION(Hash p0, int p1, int p2, int p3, int p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Research
```json
{
 "rva": "0x04A7FF40",
 "calls": 1,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "Same cooldown table 0x14a922f08: inner map outcome -> 3 ints; _RECORD_OUTCOME_FOR_COOLDOWN passes the middle int as the ms duration to 142b26940 (_TRY_START_COOLDOWN map 0x14a922ed0). gamemodes setup loop beside 0x18F2."
}
```
