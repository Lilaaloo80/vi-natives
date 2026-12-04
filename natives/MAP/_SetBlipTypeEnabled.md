---
ns: MAP
confidence: rage.tools exe-ghidra-medium
---
## _SET_BLIP_TYPE_ENABLED

```c
// 0xF2E464A4CC623307
void _SET_BLIP_TYPE_ENABLED(Hash type, BOOL toggle);
```

## Parameters
* **type**:
* **toggle**:

## Research
```json
{
 "rva": "0x044C2B70",
 "calls": 160,
 "arg_cells": 2,
 "return_cells": 0,
 "evidence": "Swiss-table lookup of the hash in manager 1474f8b28 (0x90-byte groups), sets or clears the entry's enabled bit; 163 calls with hashes such as restrictedarea/wanted and 0/1 around UI contexts"
}
```
