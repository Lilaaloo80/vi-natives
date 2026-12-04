---
ns: AUDIO
confidence: rage.tools iter2-medium
---
## _GET_ENTITY_RADIO_LOUDNESS

```c
// 0x93D7D93C96518E53
float _GET_ENTITY_RADIO_LOUDNESS(Entity p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BF4060",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "Returns the entity radio emitter float +0x39C (or the instance value). The radio-device class sets 0.25/0.75/1.0 through the entity radio volume setter 0x3ABE and waits until this is within 0.1. Window forbids VOLUME (IsOn<x<Station)."
}
```
