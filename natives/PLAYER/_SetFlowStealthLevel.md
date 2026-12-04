---
ns: PLAYER
confidence: rage.tools estimate low
---
## _SET_FLOW_STEALTH_LEVEL

```c
// 0xA0F0F71565FF603E
void _SET_FLOW_STEALTH_LEVEL(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x044C3120",
 "calls": 6,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: stores byte in global 0x149E24BC0; its reader divides a perception value by (1<<level). shared.cs item-effect dispatcher passes a per-character level reset after a game-timer expiry. Sorts SetFleeingVehicles.. < x < SetFlyingVehicle.."
}
```
