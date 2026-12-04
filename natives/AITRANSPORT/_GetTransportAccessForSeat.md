---
ns: AITRANSPORT
confidence: rage.tools iter2-medium
---
## _GET_TRANSPORT_ACCESS_FOR_SEAT

```c
// 0xCA9809B20288AFF2
void _GET_TRANSPORT_ACCESS_FOR_SEAT(Vehicle p0, int p1, Any* p2, Any* p3);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:
* **p3**:

## Research
```json
{
 "rva": "0x04BF4F00",
 "calls": 2,
 "arg_cells": 5,
 "return_cells": 0,
 "evidence": "Validates seat+1 on the layout, writes seat-info +0x34 bits15/16 to the two outputs, then occupied seats with bits18/19 clear them. shared.cs proceeds when the first is set. Window GetSeatPedIsUsing..GetTransportConfigFlag."
}
```
