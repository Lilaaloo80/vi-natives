---
ns: OBJECT
confidence: rage.tools iter2-medium
---
## _GET_TOTAL_PATH_LENGTH_OF_OBJECT

```c
// 0xA080DE528DD57632
float _GET_TOTAL_PATH_LENGTH_OF_OBJECT(Object p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04C13DD0",
 "calls": 1,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(object)->float: object path comp 0x1a ring buffer of 0x80-byte points (+0xcb8 data/+0xcc0 start/+0xcc8 count); returns +4 of the last point, fed straight to _COMPUTE_OBJECT_PATH_POINT as the end parameter. Window GetTime..Network"
}
```
