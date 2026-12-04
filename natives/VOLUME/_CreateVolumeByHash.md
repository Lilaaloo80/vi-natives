---
ns: VOLUME
confidence: rage.tools iter1-high
---
## _CREATE_VOLUME_BY_HASH

```c
// 0xE5062379AFDFDD05
Volume _CREATE_VOLUME_BY_HASH(Hash p0, Vector3 p1, Vector3 p2, Vector3 p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Return value

## Research
```json
{
 "rva": "0x04A80330",
 "calls": 196,
 "arg_cells": 7,
 "return_cells": 1,
 "evidence": "0x04A80330 (impl 0x041b9dbf0->SharedBy2_CreateVolumeByHash): exact RDR3 community match (Hash volumeType + 3x 2-cell Vector3 = 7/1 cells); 196 calls pass volbox (0x9FDE1AC6), coords, rot, scale, checked w/ DOES_VOLUME_EXIST; sorts CREATE_VOLUME_AGGREGATE..DELETE_ALL_TRAINS."
}
```
