---
ns: AUDIO
aliases: ["_OVERRIDE_MUSIC_EVENT_STOP"]
confidence: rage.tools iter1-medium
---
## _OVERRIDE_CURRENT_MUSIC_EVENT

```c
// 0x732F3E594FEF9A13
void _OVERRIDE_CURRENT_MUSIC_EVENT(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF6EE0",
 "calls": 1,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04BF6EE0/0x04C05D90 (1/0): ICF twin of 0X002A59EEA87021CF calling identical 0x04C05D90 on music manager 0x14ab73228+0x130; 0x36E7F7BD.cs passes 0x72370C52 in same class; renamed to sort between 0x04BF6E90 and _OVERRIDE_ENTITY_PRESET."
}
```
