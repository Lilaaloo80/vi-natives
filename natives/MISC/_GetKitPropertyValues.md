---
ns: MISC
aliases: ["_GET_KIT_TAG_VALUES"]
confidence: verified-high
---
## _GET_KIT_PROPERTY_VALUES

```c
// 0xE5F387B05E55867B
BOOL _GET_KIT_PROPERTY_VALUES(int kit, Hash property, Any* values);
```

Reads the values stored under a named property of a kit (for example Style, kitType or pedappearance) into a script array; returns true when the kit has that property.

### Reading the result

The third parameter is a pointer that receives a script array of hash values. In a vi-scripting script pass a `NativeBuffer(8)`, then read the array in the same tick with `Memory.ReadScriptArray(buffer:ReadInt64(0))`: it gives the element count, the address of the first element and the size of one element (4 bytes here). Each element is a 32-bit hash read with `Memory.ReadUInt`. The array is reclaimed by the game after the tick.

When the native returns false the buffer is left untouched, so do not read it.

### Properties seen

| Property | Meaning | Values |
| --- | --- | --- |
| `Style` | Style of the clothing (`sneakers` on shoes, `jeans` on shorts) | One hash; present on clothes, also on heads |
| `kitType` | Kind of kit | One hash; every kit of the player characters has one |
| `pedappearance` | Tags such as high heels or scuba gear | Several hashes (6 to 10 on the clothes tested); absent on heads |

Property names are hashed from the string you pass. A property the kit does not have, an unknown property name and an unknown kit all return false. Two further properties that scripts read (0x40C4800C, 0xCEC8EE68) returned false on all 79 kits worn by the player characters.

## Parameters
* **kit**: The hash of the kit to read.
* **property**: The hash of the property name, such as 'Style', 'kitType' or 'pedappearance'.
* **values**: Receives a pointer to a script array of hash values; pass a NativeBuffer of 8 bytes.

## Return value
true when the kit has the property and the array was filled, false otherwise.

## Examples
Read the style and appearance tags of a pair of shoes

```lua
local function getKitProperty(kit, property)
    local buffer = NativeBuffer(8)
    if not GetKitPropertyValues(kit, property, buffer) then
        return {}
    end
    local count, first, size = Memory.ReadScriptArray(buffer:ReadInt64(0))
    local values = {}
    for i = 0, (count or 0) - 1 do
        values[#values + 1] = Memory.ReadUInt(first + i * size)
    end
    return values
end

local shoes = 0xDC09F658
local style = getKitProperty(shoes, 'Style')
local tags = getKitProperty(shoes, 'pedappearance')
print(('Style is sneakers: %s, %d appearance tags'):format(tostring(style[1] == joaat('sneakers')), #tags))
```

## Research
```json
{
 "rva": "0x03E86390",
 "calls": 86,
 "arg_cells": 3,
 "return_cells": 1,
 "evidence": "Fills a script array with hash values of a kit property keyed by hash; scripts ask Hash(\"Style\") and Hash(\"kitType\") and read element 0. | third blind reading agrees: _GET_KIT_PROPERTY"
}
```
