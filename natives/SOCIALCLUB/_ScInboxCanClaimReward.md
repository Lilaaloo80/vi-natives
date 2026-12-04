---
ns: SOCIALCLUB
confidence: rage.tools exe-ghidra-medium
---
## _SC_INBOX_CAN_CLAIM_REWARD

```c
// 0x30B517F0D9A361B2
BOOL _SC_INBOX_CAN_CLAIM_REWARD(Entity p0, BOOL p1);
```

## Parameters
* **p0**:
* **p1**:

## Return value

## Research
```json
{
 "rva": "0x04C16550",
 "calls": 4,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Finds the message by Guid, reads its reward and availability, then checks it through 142afe9e0 or 1429314e0(&id, bool); returns a status (3 when missing, 0 when claimable); scripts call it after _SC_INBOX_MESSAGE_HAS_REWARD and compare with 0 and 8."
}
```
