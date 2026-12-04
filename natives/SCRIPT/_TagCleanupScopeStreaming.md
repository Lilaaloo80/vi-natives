---
ns: SCRIPT
confidence: rage.tools exe-ghidra-medium
---
## _TAG_CLEANUP_SCOPE_STREAMING

```c
// 0xD5CD19991353BE92
void _TAG_CLEANUP_SCOPE_STREAMING(Hash scope);
```

## Parameters
* **scope**:

## Research
```json
{
 "rva": "0x04466160",
 "calls": 1022,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "145993960 -> 141c98ca0: scope job with flags {..,2}, mode 2 only: workers on lists +0x160/+0x190 reset tag state and queue streaming jobs; filterless twin of _TAG_CLEANUP_SCOPE_STREAMING_WITH_FILTER. 1022 sites after _TAG_ACTIVATE_SCOPE."
}
```
