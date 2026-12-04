---
ns: MISC
aliases: ["_GET_ALL_TAGGED_HASHES"]
confidence: rage.tools estimate low
---
## _GET_ALL_TAGS_OF_KIT

```c
// 0x1BA1123A4512B84D
BOOL _GET_ALL_TAGS_OF_KIT(int kit, Any* outTags);
```

Collects the numeric tags of a clothing kit into a script array and returns true when the kit has any; the output array must already exist as a game script array, so it cannot be called safely from a Lua script.

### Behaviour

The kit hash is looked up in the game's kit table. The native reads the kit's tag set and appends every non-zero tag value to the array that `outTags` points to, then returns `true`. It returns `false` and writes nothing for a kit hash of 0, for kits that have no tags (body-shape and body-shape-override kits, and most of a character's worn kits) and for hashes that are not kits.

### Tag values

Game scripts build the array with `new int[0]` before the call, then read each element as a small integer. Values seen in scripts: 1, 2 and 4 describe which part of the body a garment covers (1 upper body, 2 lower body, 4 both, i.e. a one-piece garment). Scripts use them to decide whether an outfit counts as dressed, together with the `pedappearance` tag lists. Values 5 to 11 are mapped by a script to a pair of indices (a coverage index and a style index); their meaning is not established.

### Why it is unsafe from Lua

The native does not allocate the array: it writes through the array object that `*outTags` already points to. Passing a zeroed `NativeBuffer` works while no tag is found, but as soon as a kit has tags the native dereferences a null array object and faults (access violation reading address 0x8 inside the kit tag copy). A vi-scripting script has no way to create a game script array of the right element type, so the faulting call cannot be avoided for kits that do have tags.

## Parameters
* **kit**: Hash of the kit to read the tags of. 0 returns false.
* **outTags**: Pointer to an existing game script array of integers that receives the kit's non-zero tag values. It must point to an allocated array, not to zeroed memory.

## Return value
true when the kit exists and has tags (they are appended to the output array); false otherwise.

## Research
```json
{
 "rva": "0x03E84A90",
 "calls": 4,
 "arg_cells": 2,
 "return_cells": 1,
 "estimate": "MISC::_GET_ALL_TAGS_OF_KIT",
 "estimate_confidence": "low",
 "estimate_evidence": "Returns false for 0; looks the hash up in the kit table (the _DOES_KIT_EXIST core), checks several tag sets and copies its non-zero hash list into the script array. Scripts iterate the kits of an outfit and then each returned hash."
}
```
