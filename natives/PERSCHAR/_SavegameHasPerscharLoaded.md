---
ns: PERSCHAR
confidence: rage.tools exe-ghidra-medium
---
## _SAVEGAME_HAS_PERSCHAR_LOADED

```c
// 0x81AEDAEBE1CCA948
BOOL _SAVEGAME_HAS_PERSCHAR_LOADED(int characterHash);
```

## Parameters
* **characterHash**:

## Return value

## Research
```json
{
 "rva": "0x04461CC0",
 "calls": 5,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "Binary-searches the perschar table 1478aba10 (0x948-byte records keyed by hash) and returns byte +0x28; scripts test it for player_jason/player_lucia within a 5 s timeout"
}
```
