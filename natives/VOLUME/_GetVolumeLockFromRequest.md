---
ns: VOLUME
aliases: ["_GET_VOLUME_LOCK_REQUEST_FAILURE_REASON"]
confidence: rage.tools r1-medium
---
## _GET_VOLUME_LOCK_FROM_REQUEST

```c
// 0x48D47A74CAE28E47
int _GET_VOLUME_LOCK_FROM_REQUEST(int p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A87670",
 "calls": 46,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Returns byte +0x48 of the lock request record; read only when GET_VOLUME_LOCK_REQUEST_STATUS==3 and passed to _RELEASE_LOCK_VOLUME, so it is the granted lock id, not a failure reason. Fits GET_VOLUME_COORDS<x<_GET_VOLUME_LOCK_REQUEST_FOR_ENTITY."
}
```
