---
ns: LAW
aliases: ["_HAS_LAW_RECORDED_CRIME_IN_INCIDENT", "_HAS_LAW_WANTED_INCIDENT_RECORDED_CRIME"]
confidence: rage.tools iter2-medium
---
## _HAS_LAW_WANTED_INCIDENT_LOCATION

```c
// 0xA63AF79C781BB541
BOOL _HAS_LAW_WANTED_INCIDENT_LOCATION(int p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x03E88FC0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Finds incident by id (map 0x14a02ceb8), scans its 0x110-byte entries (+0x174 count, key +0x108) that _INSERT_INCIDENT_LOCATION appends and _REMOVE_INCIDENT_ENTRY deletes. Caller checks IS_INCIDENT_VALID. Sorts after _HAS_LAW_WANTED_INCIDENT_FOR_PED."
}
```
