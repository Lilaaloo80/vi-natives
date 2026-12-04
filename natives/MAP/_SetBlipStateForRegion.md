---
ns: MAP
confidence: rage.tools iter2-medium
---
## _SET_BLIP_STATE_FOR_REGION

```c
// 0xB055034BCD00FCF6
void _SET_BLIP_STATE_FOR_REGION(int p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Research
```json
{
 "rva": "0x044C2A20",
 "calls": 65,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Adds the region id to (true) or erases it from (false) the second id set (+0xb8/+0xc0) of the MAP_ENABLE_REGION_BLIP manager; scripts switch region variants exclusively (yacht/default). Exact state noun inferred; SET_BLIP_SPRITE < name < _SET_BUNDLE"
}
```
