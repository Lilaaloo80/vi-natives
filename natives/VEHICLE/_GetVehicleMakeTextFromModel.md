---
ns: VEHICLE
confidence: rage.tools iter1-medium
---
## _GET_VEHICLE_MAKE_TEXT_FROM_MODEL

```c
// 0x9226881282A84EA0
Hash _GET_VEHICLE_MAKE_TEXT_FROM_MODEL(Hash p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04A86960",
 "calls": 4,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "0x04A86960 (impl 0x04aab770): DAT_14a922f30 modelHash -> make key +0xb4 -> DAT_14a922f38 make record +0x20 via SharedBy15_TextBlockRequest (1/1 cells); gamemodes.cs:364982/365082 binds result into UI field w/ _EVENTS_UI_NOTIFY_FIELD_CHANGED; sorts cleanly in MAKE_* cluster."
}
```
