---
ns: MISC
confidence: verified-high
---
## _ADD_SHAPE_TO_SCRIPT_AREA

```c
// 0x8D0258883745CB4F
BOOL _ADD_SHAPE_TO_SCRIPT_AREA(int area, Any* shape);
```

Adds one more shape (sphere, box, cylinder...) to a script area that was created as a composite, so the area covers the union of all its shapes. Returns true when the shape was added.

### Requirements

The area must exist and must have been created with a composite shape (the `AggregateCreateParams` object that game scripts pass to `_CREATE_SCRIPT_AREA`). On any other area, or an unknown area id, nothing is added and the result is `false`. The composite itself cannot be built with this native: it is only accepted by `_CREATE_SCRIPT_AREA`.

### The shape object

Game scripts pass a script object (`SphereCreateParams`, `BoxCreateParams`, `CylinderCreateParams`...). The game reads it as a pointer to an object whose first 8 bytes point to a class record; the type is the 32-bit hash stored at offset `0x18` of that class record, and the fields follow the object header at offset `0x08`. The native builds its own copy of the shape, so the object only has to live for the duration of the call. The object address plus 8 must be 16-byte aligned.

| Type hash (class + 0x18) | Shape | Fields (object offsets) |
| --- | --- | --- |
| `0xD6B16E1E` | Sphere | `0x08` center (3 floats), `0x18` radius |
| `0x9227B471` | Box | `0x08` center, `0x18` half extents, `0x28` rotation (3 floats), `0x38` byte flag. An all-zero rotation and flag give an axis-aligned box |

Game scripts fill a box from the center, rotation and scale of a world volume (`GET_VOLUME_COORDS`, `GET_VOLUME_ROTATION`, scale times 0.5). The composite type is `0xED547FD8`.

The shapes are combined as a union: a point is inside the area when it is inside any of them (checked with `_IS_POINT_IN_SCRIPT_AREA`).

### Lifetime

The area belongs to the script that created it; there is no native to delete one.

## Parameters
* **area**: Id of the script area, the value `_CREATE_SCRIPT_AREA` returned (the hash it was created with).
* **shape**: Pointer to the shape object to add (sphere, box...), laid out as described in the details.

## Return value
true when the shape was added to the area; false when the area is unknown, is not a composite, or the shape type is not supported.

## Examples
Build a composite area from a sphere and test a point

```lua
local function newObject(typeHash, size, values)
    local class = NativeBuffer(0x20)
    class:WriteInt(0x18, typeHash)
    local buffer = NativeBuffer(size + 16)
    local base = (8 - buffer.address) % 16
    buffer:WriteInt64(base, class.address)
    for offset, value in pairs(values or {}) do buffer:WriteFloat(base + offset, value) end
    return buffer.address + base, buffer, class
end

local compositeAddress, compositeBuffer, compositeClass = newObject(0xED547FD8, 0x10)
local area = CreateScriptArea(joaat('script_area_shape_example'), compositeAddress, 0)
local center = GetEntityCoords(PlayerPedId(), false)
local sphereAddress, sphereBuffer, sphereClass = newObject(0xD6B16E1E, 0x20, {[8] = center.x, [12] = center.y, [16] = center.z, [0x18] = 5.0})
local added = AddShapeToScriptArea(area, sphereAddress)
print(added, IsPointInScriptArea(area, center))
```

## Research
```json
{
 "rva": "0x03C187F0",
 "calls": 76,
 "arg_cells": 2,
 "return_cells": 1,
 "evidence": "(script area id, shape object) -> bool: FUN_1413975d0 finds the area, its shape (+0x18) must be type 0x5B7E886D (composite), FUN_143c1c5d0 builds a shape from the script object by its type hash (a box filled from GET_VOLUME_COORDS/ROTATION/SCALE*0.5) and appends it to the composite list; address run _ADD_MAP_STATE_REQUEST.._ATTACH_SCRIPT_AREA_TO_ENTITY"
}
```
