---
ns: VOLUME
confidence: verified-medium
---
## _DOES_VOLUME_EXIST_IN_AREA

```c
// 0xE9287C410F231E23
BOOL _DOES_VOLUME_EXIST_IN_AREA(Vector3 coords, float radius, Any types);
```

Returns true when a world volume of one of the given types lies within a radius of a point.

### Types array
`types` is a pointer to a game array object, not a plain int array. The handler reads a uint32 element count at byte offset 0x08, a uint32 element stride at 0x10, and the type hashes from 0x28 (element i at 0x28 + i * stride). At most 5 hashes are used; extra ones are ignored. Scripts pass `int[]` such as `{ 0x4C35C77A }`. From Lua, build the same layout in a `NativeBuffer(0x40)` as in the example.

### Behaviour seen
- Only volumes of a listed type count: a count of 0 (hashes still stored), a nil array and an unlisted hash all return false even with a large radius.
- With type 0x4C35C77A and the player standing at the test spot, the result was false for radius 10 and true from radius 20 up to 300, and false 2000 m away at radius 10. It could not be checked whether the test is against the volume's centre or against its shape; the radius was not narrowed between 10 and 20.
- The handler only reads the global volume grid (no script thread needed) and returns a byte (0 or 1).

### Uncertain
The meaning of hash 0x4C35C77A (volume type) is not known; the second script call passes a 3-element array filled by a constant initializer.

## Parameters
* **coords**: World position the search is centred on.
* **radius**: Search radius around the position, in metres.
* **types**: Pointer to the game array of volume type hashes to look for: element count at +0x08, stride at +0x10, hashes from +0x28, at most 5 used.

## Return value
True if a volume of one of the listed types is within the radius, false otherwise (also false when the array is empty or nil).

## Examples
Check for a volume of a given type near the player

```lua
local coords = GetEntityCoords(PlayerPedId(), false)
local types = NativeBuffer(0x40)
types:WriteInt(0x08, 1)
types:WriteInt(0x10, 4)
types:WriteInt(0x28, 0x4C35C77A)
local exists = DoesVolumeExistInArea(coords, 20.0, types)
print(exists and 'a volume of that type is within 20 m' or 'no volume of that type within 20 m')
```

## Research
```json
{
 "rva": "0x04A81130",
 "calls": 2,
 "arg_cells": 4,
 "return_cells": 1,
 "evidence": "(coords, float radius, int[] types) -> bool: 141a20ea0 builds the volume query (radius at +0x10, up to 5 type hashes copied by 141a20f20) and runs 141a20fa0(DAT_14a4bbff8) over the volume grid; scripts pass radius 10 and 5 with types {0x4C35C77A}; X_SUFFIX sorts before DOES_VOLUME_EXIST and after _DOES_VEHICLE_MODEL_HAVE_ANY_TAG"
}
```
