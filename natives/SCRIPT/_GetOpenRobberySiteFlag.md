---
ns: SCRIPT
confidence: rage.tools estimate low
---
## _GET_OPEN_ROBBERY_SITE_FLAG

```c
// 0x46C772BF4E1AA13F
BOOL _GET_OPEN_ROBBERY_SITE_FLAG(Hash p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04469240",
 "calls": 6,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: robbery site binary-searched in 14ab76980, then one of four site checks by index 0..3 (142dd8dc0: role-2 members, flags 0x400084, item counts); bank script tests (site,1). Sits _GET_NEAREST_ROBBERY_SITE < x < _GET_POSITION_BY_SIDE_OF_ROAD_*."
}
```
