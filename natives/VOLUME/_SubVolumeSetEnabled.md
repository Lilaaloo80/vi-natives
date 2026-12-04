---
ns: VOLUME
confidence: rage.tools estimate low
---
## _SUB_VOLUME_SET_ENABLED

```c
// 0x37B74C570D5DE885
void _SUB_VOLUME_SET_ENABLED(int p0, BOOL p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Research
```json
{
 "rva": "0x044651F0",
 "calls": 5,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "LOW: volume id list in path table 0x14a9e88c0 (0x20-byte entries, max 0x60): enabled=0 adds a block (mode p2+1) and queues a job over the volume, enabled=1 removes it. clubscuffle passes (vol,0,1) then (vol,1,1). Window Stuff..Submit."
}
```
