---
ns: STREAMING
confidence: rage.tools exe-ghidra-medium
---
## _STREAMING_PRESET_DOES_EXIST

```c
// 0xECEBA71714785DB6
BOOL _STREAMING_PRESET_DOES_EXIST(Hash preset);
```

## Parameters
* **preset**:

## Return value

## Research
```json
{
 "rva": "0x03C17630",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "143c22550: membership test of the hash in the preset map of DAT_14875b5a0 (0x150-byte groups, 0x14-byte entries); scripts gate the preset_onthefly_render_characters flow on it"
}
```
