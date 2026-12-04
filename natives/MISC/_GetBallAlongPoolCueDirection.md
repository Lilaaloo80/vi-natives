---
ns: MISC
aliases: ["_GET_BALL_CLOSEST_TO_POINT_ON_POOL_TABLE"]
confidence: rage.tools iter2-medium
---
## _GET_BALL_ALONG_POOL_CUE_DIRECTION

```c
// 0x6C2973E1EC132C3D
int _GET_BALL_ALONG_POOL_CUE_DIRECTION(int p0, float p1, float p2, float p3, Any* p4);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:
* **p4**:

## Return value

## Research
```json
{
 "rva": "0x03E84CD0",
 "calls": 2,
 "arg_cells": 5,
 "return_cells": 1,
 "evidence": "Pool manager 149dc5d20 (peers _SET_POOL_BALL_POSITION, _HIT_POOL_CUE_BALL): heading deg->rad, sweeps along table transform; script passes cue heading, cue model length*1.2, 0.025 and &dist, accepts index!=-1 && dist<0.2. Window GetBallsHit..<x."
}
```
