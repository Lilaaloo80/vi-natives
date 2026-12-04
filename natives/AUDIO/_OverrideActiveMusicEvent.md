---
ns: AUDIO
aliases: ["_OVERRIDE_MUSIC_EVENT_STATE"]
confidence: rage.tools iter1-medium
---
## _OVERRIDE_ACTIVE_MUSIC_EVENT

```c
// 0x002A59EEA87021CF
void _OVERRIDE_ACTIVE_MUSIC_EVENT(Hash p0);
```

## Parameters
* **p0**:

## Research
```json
{
 "rva": "0x04BF6E90",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 0,
 "evidence": "0x04BF6E90/0x04C05D90 (1/0): binary-searches active music object at 0x14ab73228+0x130 for hash and triggers via 0x1458a4db0 (shared with _TRIGGER_MUSIC_EVENT); 0x36E7F7BD.cs passes 0x72370C52/0x6860FEC6; sorts before _OVERRIDE_ENTITY_PRESET; not OVERRIDE_TREVOR_RAGE."
}
```
