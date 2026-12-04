---
ns: SCRIPT
confidence: rage.tools estimate low
---
## _REQUEST_LISTENER_RELEASE

```c
// 0x43DE909335093488
void _REQUEST_LISTENER_RELEASE(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04505910",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: decrements count +8 of the id's 0x18-byte entry in 147bc4e38 (decrement twin of 0x93E7 add-ref, 0x1B4F registers); shared.cs then tests 0x9552 refs and unregisters. Kept REQUEST_ for exec order RequestInteractionPriority<x<RequestPopulate."
}
```
