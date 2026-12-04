---
ns: LAW
confidence: rage.tools exe-ghidra-medium
---
## _SHOULD_LAW_SEARCH_POSITION

```c
// 0x6F76FDF36D014BBC
BOOL _SHOULD_LAW_SEARCH_POSITION(Ped p0, Vector3 coords, BOOL useIncidentRadius, BOOL ignoreState);
```

## Parameters
* **p0**:
* **coords**:
* **useIncidentRadius**:
* **ignoreState**:

## Return value

## Research
```json
{
 "rva": "0x03E922E0",
 "calls": 38,
 "arg_cells": 6,
 "return_cells": 1,
 "evidence": "Takes the ped's wanted incident, requires +0xb22c != 0 unless the last bool, and returns whether coords lie within the incident or search radius of its search centre +0x2ad0; scripts test (player, mission coords, 1, 0)."
}
```
