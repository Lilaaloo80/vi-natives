---
ns: NETWORK
aliases: ["NETWORK_ACTIVITY_SET_CURRENT"]
confidence: rage.tools iter1-medium
---
## _NETWORK_ACTIVITY_SET_CURRENT

```c
// 0x7C2BA845220BDA2D
void _NETWORK_ACTIVITY_SET_CURRENT(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04C14750",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04C14750->0x144c1e0b0 looks up Hash in SwissTable 0x14aae3810 (shared solely w/ 4-arg finale sibling 0X58BE at 0x04C14700), logs on miss, Xbox body stripped; story000.cs:27442 passes 0x4EF9B888; not promoted to official RDR3 NETWORK_ACTIVITY_SET_CURRENT due to stripped body."
}
```
