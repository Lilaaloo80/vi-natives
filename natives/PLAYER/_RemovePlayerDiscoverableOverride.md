---
ns: PLAYER
confidence: rage.tools exe-ghidra-medium
---
## _REMOVE_PLAYER_DISCOVERABLE_OVERRIDE

```c
// 0x985271180EE35A67
void _REMOVE_PLAYER_DISCOVERABLE_OVERRIDE(int player, Any key, int value);
```

## Parameters
* **player**:
* **key**:
* **value**:

## Research
```json
{
 "rva": "0x04505680",
 "calls": 2,
 "arg_cells": 3,
 "return_cells": 0,
 "evidence": "FUN_144513230 removes the (i64 key, int) entry from the 16-byte array at discoverables manager +0x108; story000 loops over entries with GET_PLAYER_INDEX, native.cs wraps it beside adder 0xF7C6A5E3507AB2AC."
}
```
