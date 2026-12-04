---
ns: VEHICLE
aliases: ["_ARE_ALL_WINGS_OF_PLANE_INTACT", "_ARE_ALL_VEHICLE_WINGS_INTACT"]
confidence: rage.tools r1-medium
---
## _ARE_ALL_WINGS_BROKEN

```c
// 0x203C27638DCA7EED
BOOL _ARE_ALL_WINGS_BROKEN(Vehicle plane);
```

## Parameters
* **plane**:

## Return value

## Research
```json
{
 "rva": "0x04A7EB90",
 "calls": 2,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW noun: plane only (+0xfa==1); true when every part of group +0x70 passes 140a57bc0, the broken test ARE_PLANE_CONTROL_PANELS_INTACT negates and 0x7B70 _IS_ANY_WING_BROKEN ORs on the same group, so INTACT was inverted. Noun of 0x7B70; fits WINDOWS..SEATS."
}
```
