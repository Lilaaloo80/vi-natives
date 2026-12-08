---
ns: INTERIOR
aliases: ["DISABLE_INTERIOR"]
confidence: verified-descriptive
---
## _DISABLE_INTERIOR_ENTITY_SET

```c
// 0x26FA619ECE2C18F9
void _DISABLE_INTERIOR_ENTITY_SET(int interior, Hash entitySetName);
```

Turns off one entity set of an interior and keeps it off. It works on one entity set, not on the whole interior.

The handler (0x143E824A0) calls 0x142666A70. If the hash is not yet in the interior's disabled-set table (+0x128), that function adds it, then removes the set from the active list (+0x100) through 0x1416703D0. DEACTIVATE_INTERIOR_ENTITY_SET takes that same removal step.

ACTIVATE_INTERIOR_ENTITY_SET (0x141670590) returns early for a hash in the disabled-set table. _IS_INTERIOR_ENTITY_SET_DISABLED (0x143E939D0) reads the same table.

Shipped scripts pass entity-set hashes that they also pass to ACTIVATE_INTERIOR_ENTITY_SET, for example 0xAC4ECDA0 and 0xAF04507F.

## Parameters
* **interior**: The interior.
* **entitySetName**: The entity set's hash.

## Research
```json
{
 "rva": "0x03E824A0",
 "calls": 16,
 "arg_cells": 2,
 "return_cells": 0
}
```
