---
ns: MISC
aliases: ["_GET_GARMENTS_OF_KIT"]
confidence: rage.tools estimate low
---
## _GET_GARMENT_CATEGORY_AND_CONFLICTS

```c
// 0xE7622B4886266059
BOOL _GET_GARMENT_CATEGORY_AND_CONFLICTS(Any kitAndState, Any* hash, Any* garments);
```

Looks up a kit (packed with a state) and fills two script-side outputs: one hash, and an array of garment hashes appended to a HashString[] the caller already owns. Calling it from vi-scripting faults in the game.

### Arguments

The first argument is a 64-bit cell: the kit hash in the low 32 bits and a state hash in the high 32 bits. Scripts build it from two ints (`kit`, `state`) and pass the pair as one value. Game scripts also pass the entries of a model's included kits straight in.

The second argument receives one hash read from the kit. The third receives the kit's garment hashes: the native appends every non-zero hash of the kit's list to the array it is given, so that array must already exist. The result is true when the kit was found and its list could be read.

### Why it is unsafe from vi-scripting

The native does not create the output array. It reads the count and capacity at the start of the array the third argument points to, then grows it. Game scripts pass a freshly built empty `HashString[]` there. A zeroed `NativeBuffer` holds a null array, and the read of that null array faulted in the game (access violation, read of address 0x8). The fault was caught, but it happened while the native lock was held, so the native is documented without being run again. A vi-scripting script cannot build a script array to pass in.

### Use in game scripts

One script calls it for every included kit of a model and concatenates the arrays into one list of hashes. Another calls it for the kit of a component to be worn, stores the pair (kit, hash, array) in a list, and later tests the result with `IsMetaPedUsingComponent`.

## Parameters
* **kitAndState**: The kit hash in the low 32 bits and a state hash in the high 32 bits, as one 64-bit value.
* **hash**: Output: one hash read from the kit's record. Scripts keep it next to the kit when they store the garments.
* **garments**: In and out: a script array of hashes that already exists and receives the kit's non-zero garment hashes, appended.

## Return value
True when the kit was found and its list could be read, false otherwise.

## Research
```json
{
 "rva": "0x03E85850",
 "calls": 23,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "LOW: IncludedKit (kit,item) -> out hash (item override, else kit +0x18 = _GET_KIT_CATEGORY field) and HashString[] of the unique hashes that category lists; scripts test other items' categories against the list to find clashes."
}
```
