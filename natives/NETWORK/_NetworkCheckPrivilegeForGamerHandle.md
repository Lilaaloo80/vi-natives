---
ns: NETWORK
confidence: rage.tools iter1-medium
---
## _NETWORK_CHECK_PRIVILEGE_FOR_GAMER_HANDLE

```c
// 0x7CA254F9DFD62ED1
int _NETWORK_CHECK_PRIVILEGE_FOR_GAMER_HANDLE(Any* p0, int p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04C149B0",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "0x04C149B0->0x144c1dfb0 imports gamerHandle*, compares to local gamer (0x1412b7e30/0x1407cc8f0), returns 2 if local else 0; shared.cs:296104 & 527718 check 2=allowed/1=pending/0=denied; reversed arg order vs GTA5 NETWORK_CHECK_DATA_MANAGER_FOR_HANDLE(int,handle*)."
}
```
