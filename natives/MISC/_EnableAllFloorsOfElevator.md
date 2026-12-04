---
ns: MISC
aliases: ["_ENABLE_ALL_ELEVATOR_FLOORS"]
confidence: rage.tools exe-ghidra-medium
---
## _ENABLE_ALL_FLOORS_OF_ELEVATOR

```c
// 0x4DF095208267EDC3
void _ENABLE_ALL_FLOORS_OF_ELEVATOR(int elevator);
```

## Parameters
* **elevator**:

## Research
```json
{
 "rva": "0x03C18DB0",
 "calls": 15,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Elevator instance +0x80 floor bitset memset to zero, the inverse of 0x9742's per-floor bit set; called in cleanups after _CLEAR_ELEVATOR_QUEUE."
}
```
