---
ns: WATER
aliases: ["_RESET_AMBIENT_DISTURBANCE_AREAS"]
confidence: rage.tools exe-ghidra-medium
---
## _RESET_FISHING_HOTSPOTS

```c
// 0x0E67C0FE03F21411
void _RESET_FISHING_HOTSPOTS();
```

## Research
```json
{
 "rva": "0x04A8D800",
 "calls": 2,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "() frees array 14a4dc030 and zeroes its count 14a4dc038: the hotspot array _ADD_FISHING_HOTSPOT appends to and _REMOVE_FISHING_HOTSPOT removes from; treasurehunterplane cleanup"
}
```
