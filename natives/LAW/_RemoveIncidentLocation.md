---
ns: LAW
aliases: ["_REMOVE_INCIDENT_PARTICIPANT", "_REMOVE_INCIDENT_ENTRY"]
confidence: rage.tools iter2-high
---
## _REMOVE_INCIDENT_LOCATION

```c
// 0xAEF2ADBC05DF3388
BOOL _REMOVE_INCIDENT_LOCATION(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E8F050",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Remove twin of _INSERT_INCIDENT_LOCATION: finds the incident, the 0x110-byte entry at +0x180 (count +0x174) whose serial (+0x108) matches, compacts the list with the copier only Insert shares, frees it; true if removed. Window REMOVE_FROM_ITEMSET..REMOVE_POP*."
}
```
