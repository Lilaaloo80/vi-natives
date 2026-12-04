---
ns: MISC
aliases: ["_START_ENTITY_SET_CAPTURE"]
confidence: rage.tools estimate low
---
## _START_POOL_TABLE_SIMULATION

```c
// 0x55BA386B4D608246
int _START_POOL_TABLE_SIMULATION();
```

## Return value

## Research
```json
{
 "rva": "0x03E92560",
 "calls": 1,
 "arg_cells": 0,
 "return_cells": 1,
 "evidence": "LOW: allocates a 0xBD0F0 object (identity ball transforms) into list 149dc5d20, the global of the pool natives (_HIT_POOL_CUE_BALL...), returns a rolling id; script passes the id to _SET_POOL_TABLE_OBJECT. Must sort < _START_SCRIPT_TIMER."
}
```
