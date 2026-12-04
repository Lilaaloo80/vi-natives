---
ns: OBJECT
aliases: ["_RESET_DOOR_STATE", "_RESET_DOOR_TUNING"]
confidence: rage.tools estimate low
---
## _RESET_DOOR_ACCESS_TYPE

```c
// 0x3B63083E829E8335
void _RESET_DOOR_ACCESS_TYPE(Any p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03CD61C0",
 "calls": 9,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "LOW: reset twin of 0x0D3F: restores the per-door-type default (data +5 -> table 0x147c22938) into +0x105 and refreshes state bit 7; gangcarfollow sets with 0D3F, resets with this. Noun guessed; must follow 0xA2A6."
}
```
