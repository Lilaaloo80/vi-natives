---
ns: PED
aliases: ["_IS_SUBDUED"]
confidence: rage.tools estimate low
---
## _IS_RESPONDING_TO_EVENTS

```c
// 0x6048892F1BEB51B4
BOOL _IS_RESPONDING_TO_EVENTS(Ped p0);
```

## Parameters
* **p0**:

## Return value

## Research
```json
{
 "rva": "0x04BD2290",
 "calls": 5,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "LOW: true when the ped owns component 0x3a, which only _SET_RESPONDS_TO_EVENTS(ped,1) creates; bankheist sets 1 only when false and 0 only when true. Getter twin of that setter; window IS_PED_WANTING_TO_USE_ACTION_MODE..IS_USING_KEYBOARD_AND_MOUSE."
}
```
