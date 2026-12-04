---
ns: AITRANSPORT
aliases: ["_SET_TRANSPORT_ACCESS_STATE", "_SET_TRANSPORT_ACCESSIBLE_SEAT_FLAGS"]
confidence: rage.tools iter1-official
---
## SET_TRANSPORT_ACCESSIBLE_SEAT_FLAGS

```c
// 0x10808EA2BD9E11FA
void SET_TRANSPORT_ACCESSIBLE_SEAT_FLAGS(Vehicle p0, int flags);
```

## Parameters
* **p0**:
* **flags**:

## Research
```json
{
 "rva": "0x04BF9590",
 "calls": 3,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "0x04BF9590/0x04C02B20 (3/0): resolves dynamic entity, checks flags < (1 << numSeats) from seat layout (+0x28), stores bitmask at +0xF38+8; brokendowncarracer.cs calls right after SET_TRANSPORT_CONFIG_FLAG; unique RDR3 match in window before SET_TRANSPORT_CONFIG_FLAG."
}
```
