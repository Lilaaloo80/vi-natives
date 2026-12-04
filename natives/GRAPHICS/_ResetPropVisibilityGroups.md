---
ns: GRAPHICS
aliases: ["_RESET_PLAYER_DEAD_EYE_STATE"]
confidence: rage.tools iter2-medium
---
## _RESET_PROP_VISIBILITY_GROUPS

```c
// 0xC1757ADC574E9000
void _RESET_PROP_VISIBILITY_GROUPS();
```

## Research
```json
{
 "rva": "0x03C11F20",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "No args: sets byte +0x2c = 1 in every 0x30-byte group of 147528990 (count 14752898c), the flag _OVERRIDE_PROP_VISIBILITY_GROUP writes from its bool. One call when a bullet-time sequence ends. Sorts after _RESET_PRESET_STATE."
}
```
