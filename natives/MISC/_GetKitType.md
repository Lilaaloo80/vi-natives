---
ns: MISC
confidence: verified-medium
---
## _GET_KIT_TYPE

```c
// 0x8AF34C79C135154E
int _GET_KIT_TYPE(int kit);
```

Returns a small integer that says what kind of garment an outfit kit is: 0 for kits that are not garments (body parts, shoes, hats, jewellery), 1 to 9 for upper-body garments and 2, 10 and 11 for lower-body garments.

The game looks the kit up and returns the first value of a type list it builds from the kind of kit record. The result is 0 when `kit` is 0 or unknown.

### Values seen

Measured on the kits worn by Lucia and Jason and on the kits of their persistent outfits:

| Type | Kit category |
| --- | --- |
| 0 | heads, eyes, teeth, hair, hands, feet, body shapes, `shoes`, `hats`, `bracelets`, `necklaces`, `piercings` |
| 5 | `tankTops` |
| 8 | `jackets`, `gilets` |
| 9 | `bras` |
| 10 | kits of category `0x768BC00A` |
| 11 | `shorts`, `pants` |

The other values (1, 2, 3, 4, 6 and 7) were not met on those characters. The game's scripts treat 1, 3, 5, 6, 7, 8 and 9 as upper-body garments and 2, 10 and 11 as lower-body garments.

### Use

Scripts use it to tell garments from everything else when they walk an outfit or the kits a ped wears, for example to keep only the top and the bottom of an outfit. Shoes and socks give 0 and are recognised by their category instead.

## Parameters
* **kit**: Hash of an outfit kit, as listed by an outfit's elements or by the kits a ped wears.

## Return value
The kit's type: 0 when the kit is not a garment or is unknown, otherwise 1 to 11 (5 for tank tops, 8 for jackets and gilets, 9 for bras, 11 for shorts and pants).

## Examples
List the garments of a persistent outfit

```lua
local handle = GetHandleOfPerscharOutfit('player_lucia', 0x9D26590D)
local buffer = NativeBuffer(16)
GetElementsOfOutfit(handle, buffer, 0)
local count, first, size = Memory.ReadScriptArray(buffer:ReadInt64(0))
local types = {}
for i = 0, (count or 0) - 1 do
    local kit = string.unpack('<I4', Memory.ReadBytes(first + i * size, 4))
    types[kit] = GetKitType(kit)
    print(('kit 0x%08X type %d'):format(kit, types[kit]))
end
```

## Research
```json
{
 "rva": "0x03E863F0",
 "calls": 16,
 "arg_cells": 1,
 "return_cells": 1,
 "evidence": "kit -> 143e4b130: kit lookup then 143e4b1a0 list, returns its first value; callers switch on it as an enum. | blind second reading: _GET_KIT_TYPE"
}
```
