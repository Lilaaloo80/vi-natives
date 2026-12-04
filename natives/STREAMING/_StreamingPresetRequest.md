---
ns: STREAMING
confidence: rage.tools exe-ghidra-medium
---
## _STREAMING_PRESET_REQUEST

```c
// 0x50A8836310CB8585
BOOL _STREAMING_PRESET_REQUEST(Hash preset);
```

## Parameters
* **preset**:

## Return value

## Research
```json
{
 "rva": "0x03C17760",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "143c224a0: true if the hash is already the current preset (+0x58); else when state +0x568 is 0 and the hash is in the preset map, starts it; scripts call it with preset_onthefly_render_characters before testing readiness"
}
```
