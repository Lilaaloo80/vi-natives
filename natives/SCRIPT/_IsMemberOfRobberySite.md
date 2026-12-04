---
ns: SCRIPT
confidence: rage.tools iter2-medium
---
## _IS_MEMBER_OF_ROBBERY_SITE

```c
// 0x7DE5578A4424564E
BOOL _IS_MEMBER_OF_ROBBERY_SITE(Ped p0, Hash p1, BOOL p2);
```

## Parameters
* **p0**:
* **p1**:
* **p2**:

## Return value

## Research
```json
{
 "rva": "0x04469950",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "Robbery site table 14ab76980 lookup; true if the ped is in the site's +0x160 list or a member list (+0x60), or with the bool inside the site's script area (+0x184). drivethrumeltdown reports crime_robbery. IsIplActiveHash<x<IsModelInCdimage"
}
```
