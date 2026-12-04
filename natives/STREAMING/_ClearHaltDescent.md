---
ns: STREAMING
aliases: ["_CLEAR_HALT_LONG_PLAYER_SWITCH_STAGE", "_CLEAR_HALT_ASCENT"]
confidence: rage.tools iter2-medium
---
## _CLEAR_HALT_DESCENT

```c
// 0xD0C1413D14AC9171
void _CLEAR_HALT_DESCENT();
```

## Research
```json
{
 "rva": "0x0445CB70",
 "calls": 10,
 "arg_cells": 0,
 "return_cells": 0,
 "evidence": "Long switch active: SetControlFlag(0x40,false) on 1476d4a90; 0x40 is the bit official ENABLE_SWITCH_PAUSE_BEFORE_DESCENT sets and IS_SWITCH_READY_FOR_DESCENT tests (V ALLOW_PLAYER_SWITCH_DESCENT); story000 calls it when script flag 512 unset"
}
```
