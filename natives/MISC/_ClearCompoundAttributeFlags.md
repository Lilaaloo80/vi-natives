---
ns: MISC
aliases: ["_CLEAR_ALL_EVENT_FLAGS_OF_COMPOUND", "_CLEAR_COMPOUND_EVENT_FLAGS"]
confidence: rage.tools r1-medium
---
## _CLEAR_COMPOUND_ATTRIBUTE_FLAGS

```c
// 0xAFEF6B9511D9DE3A
void _CLEAR_COMPOUND_ATTRIBUTE_FLAGS(int p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x03C06060",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "Zeroes compound record bitset +0x24, the word whose bits 0xE346 _SET_ATTRIBUTE_FLAG_OF_COMPOUND sets; noun shared. Peer's _CLEAR_ATTRIBUTE_FLAGS_OF_COMPOUND breaks _CLEAR_CARRIABLE_ENTITY_SOCKETS < x; this fits it and < _CLEAR_COMPOUND_EVENT_TIMES."
}
```
